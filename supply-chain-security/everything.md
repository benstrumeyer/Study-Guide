Supply Chain Security. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/high-level-lesson.md)
5. [The Dependency Iceberg](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L01-the-dependency-iceberg.md)
6. [Reading The Lockfile](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L02-reading-the-lockfile.md)
7. [Auditing Known Vulnerabilities](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L03-auditing-known-vulnerabilities.md)
8. [Pinning And Controlled Updates](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L04-pinning-and-controlled-updates.md)
9. [Typosquatting And Dependency Confusion](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L05-typosquatting-and-dependency-confusion.md)
10. [Anatomy Of A Compromise](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L06-anatomy-of-a-compromise.md)
11. [Generating And Consuming Sboms](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L07-generating-and-consuming-sboms.md)
12. [Provenance Signing And Verification](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L08-provenance-signing-and-verification.md)
13. [Securing The Pipeline Itself](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L09-securing-the-pipeline-itself.md)
14. [The Architect](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/lessons/L10-the-architect.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/supply-chain-security/dictionary.md)


Part 1. Index.

Supply Chain Security, Trusting (and Verifying) Your Dependencies and Build.
You write a thin layer of business logic on a mountain of strangers' code, learn to shrink that trust and verify the rest, from lockfiles to signed provenance to the pipeline itself.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the dependency iceberg: you run strangers' code every day
L02: reading the lockfile: what you asked for vs what you got
L03: auditing known vulnerabilities: advisories, severity, and triage
L04: pinning and controlled updates: owning when your dependencies change
L05: typosquatting, dependency confusion, and the hostile package
L06: anatomy of a compromise: the phone home and the blast radius
L07: generating and consuming sboms: knowing what actually shipped
L08: provenance, signing, and verification: proving where an artifact came from
L09: securing the pipeline itself: hardening the highest value target
L10: the architect: supply chain security as an enforced organizational system


Part 2. Rubric.

Supply Chain Security, Trusting (and Verifying) Your Dependencies and Build: Self Assessment Rubric (1, 10).

Rate yourself honestly. Each level represents a concrete capability threshold, not just familiarity with the vocabulary. If you can do the thing described, on demand, without hand holding, you're at that level. If you've heard the term but couldn't execute it without heavy reference, you're probably one level below. Supply chain security is unusually easy to overestimate yourself on, because most of it is invisible until something goes wrong; be skeptical of any level you can't demonstrate with an artifact.
Note on specifics: Tooling, advisory formats, signing infrastructure, and standards (SLSA levels, SBOM schema versions, registry features) evolve quickly, and incident details get refined after disclosure. This rubric intentionally stays qualitative and avoids precise version numbers, command flags, and benchmark figures. When a capability depends on an exact command, schema, or threshold, verify the current documentation of the specific tool before relying on it.


Part 3. Concepts.

Supply Chain Security, Trusting (and Verifying) Your Dependencies and Build: The CONCEPTS Ladder.

Every modern application is mostly other people's code. You write a thin layer of business logic and stand it on a mountain of dependencies, frameworks, utilities, the dependencies of those dependencies, the build tools that assemble it all, and the CI system that runs the whole thing automatically every time you push. A supply chain attack doesn't break down your front door; it gets invited in through something you already trust. This ladder takes you from understanding what you actually depend on, up through auditing and pinning it, recognizing how a hostile package reaches you and what it does once it's in, and finally to proving where your artifacts came from and hardening the pipeline that builds them, the attack surface most developers have zero posture on.
Beginner The Dependency Iceberg: You Run Strangers' Code Every Day.

Cluster: Direct vs transitive dependencies; the node modules/site packages tree being far larger than your declared list; what "supply chain" means as an attack vector (compromise through a dependency, not of you directly); the implicit trust you extend on every install, that the registry served what the author published and that the author isn't hostile; install runs and ships code you never read.

The first thing to internalize is the scale of what you can't see. Your manifest might list a dozen dependencies, but each of those has its own, and those have theirs, and the resolved tree easily runs to hundreds or thousands of packages, the visible tip of the iceberg sitting on an enormous submerged mass. Every one of those packages is code written by someone you've never met, fetched from a registry, and executed: when you install, lifecycle scripts can run immediately; when you build and ship, all of it travels to production and to your users. You are extending trust in three directions at once, to the author, to the registry that stores and serves the package, and to the integrity of the path between them.

The reframe is that "supply chain" means an attacker doesn't need to find a bug in your code. They only need to compromise something already inside your trust boundary: a popular package's maintainer account, a typo'd package name you'll fat finger, or a build tool everyone uses. This is leverage, one compromised link poisons everyone downstream. Understanding this is the foundation; everything above it is about shrinking that trust and learning to verify instead of assume.

Handle: Take a real project, install its dependencies, and produce a short write up: how many packages are declared vs how many actually resolved into the tree, pick three transitive packages you've never heard of and note what they do and who maintains them, and state in one sentence the trust assumption you make every time you install.
Beginner Reading the Lockfile: The Difference Between What You Asked For and What You Got.

Cluster: Manifest version ranges vs lockfile exact resolved versions; integrity hashes in the lockfile and how they detect tampering; committing the lockfile for reproducible builds; strict install ( style) that installs only from the lockfile and fails on drift; reading a lockfile diff to see exactly what changed in a dependency bump.

A manifest expresses intent loosely, "give me version 4 point something of this library." A lockfile records the result precisely, "I resolved that to exactly version 4.3.1, fetched from this URL, and here is its integrity hash." That hash is the quiet hero of dependency security: on the next install, the tooling re downloads the package and checks that its contents still hash to the recorded value. If a registry or a man in the middle swapped the bytes, the hashes won't match and the install fails loudly. The lockfile turns "trust me" into "trust, then verify."

Committing the lockfile is what makes a build reproducible: your laptop, your teammate's laptop, and CI all resolve to byte identical dependencies instead of each independently re resolving ranges and drifting apart. A strict install mode installs only what the lockfile says and refuses to silently update it, which is exactly what you want in CI, where an unexpected change should fail the build, not get rubber stamped. And because the lockfile is a committed file, a lockfile diff in a pull request is one of your sharpest tools: it shows precisely which versions moved and which new transitive packages appeared, turning an invisible change into a reviewable one.

Handle: On a real repo, change a dependency version in the manifest, regenerate the lockfile, and capture the diff, then explain in writing what the integrity hash protects against, why a strict lockfile only install would fail if the lockfile and manifest disagreed, and what a reviewer should look for in that diff.
Novice Auditing Known Vulnerabilities: Advisories, Severity, and Triage.

Cluster: Running an audit (, Dependabot/Renovate alerts); an advisory as a claim about a version range; CVE/GHSA identifiers; severity vs reachability (is the vulnerable code path actually used?); the fix is usually a version bump; "zero findings" is a snapshot in time, not a guarantee; distinguishing real exploitable findings from noise.

An audit compares the exact versions in your lockfile against a database of published advisories. Each advisory is, fundamentally, a structured claim: "versions X through Y of package Z contain this flaw, identified as this CVE or GHSA number, fixed in version W." The tool's job is matching; the judgment is yours. The two questions that matter are severity (how bad if exploited) and reachability (do you even call the vulnerable function, with attacker influenced input, in a way that matters?). A critical rated flaw in a code path you never execute may be lower priority than a moderate one sitting on your request hot path.

The usual remedy is mundane and effective: bump to the fixed version. The interesting work is triage, separating findings that genuinely expose you from the constant background hum of advisories in deep transitive dependencies that you'll never reach. Two traps bracket this skill. One is treating every finding as an emergency and burning out; the other is treating "audit passed today" as a durable property, new advisories are disclosed constantly, so a clean audit is a photograph, not a promise. The mature posture is continuous: audit in CI, get alerted on new disclosures, and triage with reachability in mind.

Handle: Run an audit on a real project, then write a triage table for the findings: for each, record the identifier, the affected and fixed versions, your reachability judgment (used / not used / unsure and why), and a decision (bump now / accept with rationale / investigate), and note one finding you deliberately deprioritized and why that's defensible.
Novice Pinning and Controlled Updates: Owning When Your Dependencies Change.

Cluster: Exact pins vs ranges and the role of the lockfile in pinning transitively; configuring automated updates (Dependabot/Renovate) with grouping and scheduling; the eager vs lazy update tradeoff (small reviewable diffs and churn vs less noise and scarier jumps); what semver promises and why it's routinely violated; why "pin everything, never update" is itself a failure mode.

Pinning is about controlling when change enters your system. A range in your manifest says "accept compatible updates automatically"; an exact pin says "this version and no other until I say so." But the lockfile already pins the entire resolved tree transitively, so the real question isn't usually "pin or not", it's how you take updates. Automated tools open pull requests when new versions land; configured well (grouped sensibly, scheduled to avoid noise, with tests gating the merge) they turn updating from a dreaded chore into a steady, reviewable stream.

This is a genuine spectrum, not a binary. Update eagerly and you get small diffs you can actually read and a short distance to any fix, at the cost of constant churn and review load. Update lazily and you get quiet, until a security fix forces a multi major version jump across a year of accumulated breaking changes, which is its own risk. Semver is the contract that's supposed to make this safe (patch and minor shouldn't break you), but it's a promise routinely broken in practice, which is why tests gating updates matter more than trusting the version number. The failure mode to avoid is the frozen codebase: pinning everything and never updating doesn't make you secure, it just guarantees you're running known vulnerable code with no path to a fix.

Handle: Configure an automated update tool on a real repo (or write the config and explain it): define how you'd group and schedule updates, then write a one paragraph policy stating your eager vs lazy stance, how tests gate merges, and how you'd handle a security update that requires a major version jump.
Intermediate Typosquatting, Dependency Confusion, and the Hostile Package.

Cluster: Typosquatting (a name one keystroke off a popular package); dependency confusion (a public package shadowing a private internal name when the resolver prefers the public registry); the install time attack surface (lifecycle/postinstall scripts running arbitrary code on install); mitigations, scoped/namespaced internal packages, registry/scope routing so private names never resolve publicly, disabling or vetting install scripts, treating a surprise transitive dependency as a signal.

Now we trace how a malicious package actually arrives. Typosquatting is the simplest: an attacker publishes reqeusts next to requests, or lodaash next to lodash, and waits for fat fingers and copy paste errors. Dependency confusion is more devious and exploits resolution order: if your company has an internal package named, say, that lives only on a private registry, an attacker can publish a package with that exact name on the public registry at a higher version, and a misconfigured resolver, preferring the public source or the higher version, pulls the attacker's package instead of yours. You didn't typo anything; the namespace itself was undefended.

Both routes converge on the same payload delivery: install time lifecycle scripts. When a package is installed, hooks like postinstall can execute arbitrary code immediately, before you've run a single line of your own program, which means a malicious package owns your machine (and your CI runner) at install time, not run time. The mitigations follow from the attacks: scope and namespace internal packages so their names can't be squatted, configure your registry/scope routing so private names never fall through to a public lookup, disable or explicitly vet install scripts so install isn't a code execution event, and cultivate the instinct that an unexpected new transitive dependency in a lockfile diff is a thing to investigate, not wave through.

Handle: Write an attacker's eye walkthrough of two scenarios, a typosquat and a dependency confusion attack on a plausibly named internal package, then produce a defenses checklist for a real project: scope/namespace strategy, how private names are prevented from resolving publicly, your stance on install scripts, and what in a lockfile diff would trip your alarm.
Intermediate Anatomy of a Compromise: The Phone Home and the Blast Radius.

Cluster: What a compromised package does once installed, obfuscated payload, environment/secret exfiltration ("phone home" to an attacker endpoint), credential and token theft, delayed or conditional triggers; why CI is the prime target (holds deploy keys, runs untrusted updates automatically, has network egress); reasoning about blast radius, what secrets the build can read, what it can reach on the network, what one compromised dev dependency could exfiltrate or modify.

Once a hostile package is executing, it follows a recognizable script. The payload is usually obfuscated to slip past a casual glance. It reads its environment, environment variables, credential files, cloud metadata endpoints, anything holding a token, and "phones home," shipping what it harvested to an attacker controlled endpoint over the network. It may steal credentials to pivot further, tamper with build output to plant a backdoor in your shipped artifact (poisoning your downstream), and it often hides behind a conditional or delayed trigger so it doesn't fire on the maintainer's laptop or in obvious test conditions, only later, on the right target.

This is why CI is the crown jewel. Your laptop is one machine; CI is the place that holds deploy keys and signing credentials, installs dependency updates automatically and unattended, and frequently has broad network egress and write access to production. A compromised dependency that fires in CI hits the highest concentration of secrets and reach in your whole organization. The defensive mindset is blast radius thinking: for any given build, ask what secrets are actually in scope, what the build process can reach on the network, and what the worst single compromised dependency could read, exfiltrate, or modify before anyone notices. Most of the hardening in the upper rungs is, in the end, about shrinking that blast radius, fewer secrets in scope, less egress, less standing access, less time to act.

Handle: Write a blast radius assessment for a real pipeline: enumerate the secrets and credentials reachable during a build, the network destinations the build can reach, and the write access it holds, then describe, step by step, what a compromised dependency executing in that build could plausibly do, and name the single change that would most reduce the damage.
Advanced Generating and Consuming SBOMs: Knowing What Actually Shipped.

Cluster: SBOM as an operational artifact, not a checkbox; generating one (CycloneDX or SPDX format) from a build; what it inventories (components, versions, hashes, relationships, licenses) and what it omits; ingesting someone else's SBOM to answer "am I affected by this new vuln?" fast; why a build time SBOM beats a manifest derived one; the gap between what you declared and what actually shipped.

A Software Bill of Materials is exactly what it sounds like: an itemized inventory of every component inside what you built, names, versions, content hashes, the relationships between them, and often license information, emitted in a standard machine readable format (the two common ones being CycloneDX and SPDX). The point isn't to generate a file and file it away; it's to have an authoritative answer to "what is in this thing?" that you can query. When a new vulnerability is disclosed in some widely used library at 2am, the org with current SBOMs answers "are we affected, and where?" in minutes by querying inventories, while the org without them spends days spelunking through builds.

The subtle, important distinction is where the SBOM comes from. A bill of materials derived by re reading your manifest tells you what you declared. A bill of materials captured from the actual build tells you what actually got assembled and shipped, including components pulled in by mechanisms the manifest doesn't fully capture, vendored code, and the real resolved versions. Those two can differ, and the difference is precisely where unpleasant surprises live. A trustworthy SBOM is a build output, generated by the process that produced the artifact, ideally attached to that artifact so the inventory travels with the thing it describes. Consuming SBOMs is the other half of the skill: ingesting a vendor's or dependency's SBOM to fold their components into your own affected or not analysis.

Handle: Generate an SBOM from a real build (CycloneDX or SPDX), then use it: pick a component in it and trace why it's present, and write a short runbook describing how you'd use this SBOM to answer "are we affected?" when a new advisory drops, plus one sentence on why this build time SBOM is more trustworthy than one derived from the manifest alone.
Advanced Provenance, Signing, and Verification: Proving Where an Artifact Came From.

Cluster: Build provenance as a signed, machine verifiable statement (what built this, from what source, with what inputs); the intuition behind keyless signing and transparency logs (sigstore style: short lived identity bound signatures recorded in a public append only log rather than long lived private keys); attestations as signed claims; a verification step that rejects artifacts lacking valid provenance; why publish time signing plus install time verification closes a loop hashes alone cannot.

An integrity hash proves the bytes didn't change, but it says nothing about where they came from or who made them. Provenance fills that gap: it's a signed, machine checkable statement that says "this artifact was built by this pipeline, from this source commit, with these inputs." Signing binds that statement to an identity so it can't be forged, and verification is the act of checking it before you trust the artifact. The loop only closes when both ends exist: signing at publish time is worthless if nothing verifies at consume time, and verification is impossible if nothing was signed.

The hard historical problem was key management, long lived private signing keys are a liability that leak, get lost, and are painful to rotate. The modern intuition (exemplified by sigstore style tooling) sidesteps it: instead of a durable private key, you get a short lived certificate bound to a verified identity (a workflow, a person, an OIDC identity) just long enough to sign, and the signature is recorded in a public, append only transparency log that anyone can audit. There's no secret key sitting around to steal, and the public log makes signing events visible and tamper evident. These signed statements are attestations, claims like "this SBOM belongs to this artifact" or "this artifact came from this build." The payoff is an enforceable gate: your pipeline or deployment can refuse any artifact whose provenance doesn't verify, turning "I hope this is the real thing" into "this provably came from where it claims."

Handle: Write an explainer with diagram of the publish then verify loop for an artifact: where signing happens, what the attestation/provenance statement claims, how keyless signing and a transparency log remove the long lived key problem, and where the verification gate sits, then describe the exact failure you want: an artifact with missing or invalid provenance gets rejected, not warned about.
Expert Securing the Pipeline Itself: Hardening the Highest Value Target.

Cluster: The SLSA style threat model (source becomes build becomes distribution and the tampering points at each hop); a hardened CI posture, pinning actions/images by digest, least privilege and short lived credentials, ephemeral isolated runners, keeping untrusted code away from secrets, locking down lifecycle scripts, egress controls so a phone home has nowhere to go; generating provenance in the pipeline; insider and self hosted runner risk; auditing a real pipeline for tamper points in order of leverage.

Everything below this rung assumed the build system itself was trustworthy. This rung drops that assumption. A useful mental model (the one SLSA formalizes) walks the path an artifact takes, source (the code and its history), build (the CI that compiles and assembles), distribution (how it reaches consumers), and asks at each hop: how could someone tamper here? Source can be poisoned by a malicious commit or a compromised dependency; build can be subverted by a compromised runner, an injected step, or a dependency's install script executing inside CI; distribution can be attacked by swapping the artifact after build. Each hop is a place to either insert a control or hand an attacker leverage.

A hardened posture addresses each. You pin not just dependencies but your pipeline's own building blocks, actions and base images, to immutable digests so a moved tag can't swap them under you. You grant the build least privilege and short lived credentials, so a compromise steals little and the loot expires fast. You run builds on ephemeral, isolated runners that are destroyed after each job, so persistent state can't accumulate and untrusted pull request code never shares an environment with real secrets. You lock down lifecycle scripts so installing a dependency isn't a code execution event. And you constrain network egress so that even if something hostile runs, its phone home has nowhere to call, the single control that most directly defeats the exfiltration pattern from rung six. On top of defense, you make the pipeline generate provenance, so it produces the trustworthy attestations rung eight consumes. The expert skill is looking at a real pipeline and ranking its tamper points by leverage, fixing the one that most reduces risk first.

Handle: Audit a real (or realistic) CI pipeline against the source becomes build becomes distribution model: list each tamper point, the control that closes it, and rank them by leverage. Then implement the two highest leverage hardening changes you can (e.g., pin building blocks by digest and constrain egress or credential scope) and write up the before/after threat picture.
Master The Architect: Supply Chain Security as an Enforced Organizational System.

Cluster: Defining and operationalizing a trust model (allowed sources, provenance required to deploy, verification as an admission gate not advice); SBOMs produced and retained per release; incident response when a shipped dependency is disclosed as compromised (inventory becomes blast radius becomes rotate becomes rebuild from clean); balancing friction against assurance so developers still ship; staging controls so they fail safe; knowing real vs aspirational guarantees; verifying current tooling and standards rather than trusting a remembered snapshot.

At the top, the questions stop being "can I do this technique?" and become "does this hold across an organization, under pressure, when something goes wrong?" An architect defines a trust model and makes it enforceable: which sources and registries are allowed, what provenance an artifact must carry to be deployable, and, crucially, verification implemented as an admission gate that blocks unverified artifacts rather than a warning developers learn to ignore. Advice is optional; a gate is not. SBOMs are produced and retained for every release so the org can always answer "what's in production?" retroactively, and provenance is generated as a matter of course rather than for special builds.

The two hardest parts are response and balance. Response: when a dependency the org ships is disclosed as compromised, there must be a rehearsed path, inventory (which releases contain it, found fast via retained SBOMs), blast radius assessment (what could it have reached), credential rotation, and rebuild from clean, not improvisation at 3am. Balance: every control adds friction, and security that stops people from shipping gets routed around, so the architect stages controls to fail safe and tunes them to the real threat model rather than maximal paranoia. This also means honesty about which guarantees are real versus aspirational, a "verified" badge means nothing if the verifier can be bypassed. Finally, because this field moves fast, standards revise, tooling matures, attacks evolve, the master habit is verifying the current state of tools and standards rather than trusting a remembered snapshot.

Handle: Write a one page supply chain security architecture for an organization: the trust model (allowed sources, provenance to deploy requirement, where the verification gate sits and how it fails), how SBOMs are produced and retained, a step by step incident response runbook for a disclosed compromised shipped dependency, and an explicit note on the friction vs assurance tradeoffs you made and which guarantees are aspirational today.


Part 4. High Level Lesson.

Supply Chain Security: Trusting (and Verifying) Your Dependencies and Build.

Every modern application is mostly other people's code. You write a thin layer of business logic on top of a mountain of dependencies, frameworks, utilities, the dependencies of those dependencies, the build tools that assemble everything, and the CI system that runs it all automatically on every push. A supply chain attack doesn't break down your front door; it gets invited in through something you already trust. This is a ten level course that takes you from understanding what you actually depend on, through auditing and pinning it, recognizing how a hostile package reaches you and what it does once inside, up to proving where your artifacts came from and hardening the pipeline that builds them, and finally to designing the whole thing as an enforced organizational system.

By the end you will be able to: read a dependency tree and lockfile with real understanding of what they guarantee and don't; triage vulnerability findings by severity and reachability instead of panicking or ignoring them; take deliberate control of when your dependencies change; recognize and defend against typosquatting and dependency confusion attacks; reason precisely about blast radius when something in your build is compromised; generate and query a real Software Bill of Materials; understand cryptographic provenance and keyless signing well enough to explain why a hash alone isn't enough; harden a CI/CD pipeline against tampering at every hop; and design a trust model, admission gates, and incident response runbook for an entire organization.

How to use this lesson: Work top to bottom, each level assumes the ones before it. After each level, try to explain the "Prove it" task out loud before moving on; if you can't, that's the level to ask follow up questions about. Everything you need is here, no other file required.

The 10 Level Map.

Level 1, The Dependency Iceberg: You Run Strangers' Code Every Day.

Capability: Explain why your resolved dependency tree dwarfs your manifest, and name the trust you extend on every install.

Concepts: direct vs. transitive dependencies; the dependency tree as a resolved graph, not a flat list; why the tree is far larger than the manifest (granular packaging, bundled tooling, historical accumulation, diamond dependencies); the three way trust extended on every install (author, registry, integrity of the path between); the two execution windows, install time and run time; "supply chain" as leverage seeking attack geometry.

Teaching:

Picture a shipping container: the manifest says "one crate from Supplier A," but inside are sub components from Suppliers B, C, D, E that you never negotiated with or audited. That's every, or. Your manifest declares a handful of packages; the dependency tree, the full recursive graph the package manager actually resolves and installs, routinely runs five to fifteen times larger, sometimes far more. A package you add is a direct dependency, one you consciously chose. Everything beneath it that got pulled in because your dependency needed it, recursively, is a transitive dependency. The tree inflates because ecosystems favor small granular packages, because libraries bundle their own dev/test tooling into their dependency graphs, because long lived packages accumulate dependencies over years without anyone flagging it, and because diamond dependencies (two of your deps both needing a third package, possibly at different versions) multiply the graph further.

Every install extends trust in three separate directions, and they fail independently: you trust the author/maintainer not to be malicious now or after an account handover; you trust the registry to correctly map names to artifacts and prevent unauthorized publishing; and you trust the integrity of the path between publish and your disk, that nothing was swapped in transit. A verified hash doesn't help if the hash was recorded against an already malicious version; an honest registry doesn't help if the namespace itself is ambiguous. These three failure modes compound rather than cancel.

Code in your tree runs at two distinct moments that beginners often conflate: install time, via lifecycle scripts (postinstall and friends) that fire the moment you run install, before you've reviewed a single line, threatening the machine performing the install (your laptop, your CI runner); and run time, when the shipped code actually executes in production, threatening your users. A "supply chain attack" is precisely the strategy of compromising something inside your trust boundary, a dependency, a build tool, rather than attacking you directly, because the leverage is enormous: compromise one widely used package and you've compromised everyone downstream simultaneously. Two illustrative shapes: a popular maintainer's account gets phished and a poisoned patch version quietly reaches everyone auto updating; or a near universal build tool is compromised not through its own maintainer but through one of its obscure, unpinned transitive dependencies. Neither requires the attacker to find a bug in your code at all.

Prove it: On a real project, count declared vs. resolved packages (D vs. R), inspect three transitive packages you've never heard of (what they do, who maintains them), and write one sentence stating the trust assumption you make on every install.

Level 2, Reading the Lockfile: What You Asked For vs. What You Got.

Capability: Read a lockfile, know what its integrity hashes protect against (and don't), and use lockfile diffs as a review tool.

Concepts: manifest version ranges vs. lockfile exact resolved versions; integrity hashes and what tampering they detect; committing the lockfile for reproducible builds; strict/lockfile only installs ( style) vs. loose installs; reading a lockfile diff.

Teaching:

A manifest expresses intent loosely, "give me a version compatible with 4.18" via a version range like. A lockfile records the result precisely: "resolved to exactly 4.18.2, from this URL, with this hash." Every entry carries an integrity hash, a cryptographic digest computed at lock time. On every subsequent install, the tool re downloads and re hashes; a mismatch fails the install loudly. This catches registry tampering after publish, man in the middle substitution, and storage corruption. It does not catch a maintainer's account being compromised and a genuinely malicious version being published and correctly hashed, the hash guarantees "you got what was recorded," never "what was recorded is safe." That distinction is the single most important thing to internalize about hashes: integrity, not safety.

Committing the lockfile is what makes builds reproducible: your laptop, your teammate's, and CI all resolve to byte identical dependency trees instead of independently drifting. A strict install (, ) installs only what the lockfile says and fails hard on any manifest/lockfile disagreement rather than silently reconciling, exactly the behavior you want in CI, where an unreviewed drift should break the build, not sail through. This is deliberate friction: it forces a human to explicitly regenerate and commit the lockfile, which becomes a reviewable act.

That reviewability is the payoff: a lockfile diff is a security relevant document, not noise to collapse in your PR viewer. When a manifest bump is one line, the lockfile diff might be dozens or hundreds of lines, every transitive package that changed as a result. Reading a diff well means watching for: version movements in the expected direction; new package names appearing for the first time (the highest signal event, investigate who maintains it and why it's there); packages disappearing; and, most alarming, a hash changing with no version change, which should be structurally impossible on a content addressed registry and should be treated as an incident until proven otherwise. Reviewers habitually skip lockfile diffs because they're large, this is exactly the blind spot attackers rely on.

Prove it: On a real repo, bump a manifest version, regenerate the lockfile, capture the diff, and write up what the integrity hash protects against (and doesn't), why strict install fails on manifest/lockfile disagreement, and what a reviewer should look for in the diff.

Level 3, Auditing Known Vulnerabilities: Advisories, Severity, and Triage.

Capability: Run a vulnerability audit and triage findings by severity and reachability rather than treating every hit as equally urgent.

Concepts: audit tools (, Dependabot/Renovate alerts); an advisory as a claim about a version range; CVE/GHSA identifiers; severity vs. reachability; the fix is usually a version bump; "zero findings" is a snapshot, not a guarantee.

Teaching:

A vulnerability recall notice for your car doesn't automatically mean your car is at risk, it depends on whether you have that part and drive those roads. A security advisory works the same way: it's a structured claim that "versions X, Y of package Z contain flaw N, fixed in W," carrying a CVE (globally unique, MITRE assigned) and/or GHSA (GitHub's own namespace, often published first) identifier. An audit tool, (Google's cross ecosystem OSV backed scanner), or Dependabot/Renovate alerts, matches your lockfile's resolved versions against these advisory databases. The matching is mechanical; the judgment is entirely yours.

Severity (typically a CVSS backed Critical/High/Moderate/Low label) is a population level claim about the worst case deployment, it says nothing about your deployment. Reachability is the second, essential axis: is the vulnerable package direct or buried transitively; do you actually call the specific vulnerable function; is the input to that function attacker influenced; is the package even present in your production build (vs. dev/test only)? Crossing these two axes gives four zones: high severity + high reachability demands immediate action; high severity + low reachability gets scheduled; low severity + high reachability is often underrated and deserves real attention; low severity + low reachability gets deprioritized into normal maintenance. The two failure modes bracketing this skill are treating every finding as a fire (burnout, hasty breaking bumps) and treating a clean scan as permanent (a scan is a snapshot, new advisories publish daily, so audit in CI on every build and subscribe to alerts, don't audit once a quarter).

The remedy is usually a version bump, trivial for direct dependencies, requiring an override/resolution mechanism for transitive ones (a blunt instrument that bypasses upstream's own version constraints, regression test thoroughly). When no fix exists yet, options are application layer mitigation, replacing the package, or accepting the risk with a written, dated rationale, a documented, defensible decision, not silence. The single most valuable artifact of this whole discipline is the deliberately deprioritized finding written out in full sentences: if you can't defend it in writing, it probably isn't defensible.

Prove it: Run a real audit; build a triage table (identifier, affected/fixed versions, reachability judgment, decision) per finding; write a full rationale for one finding you deliberately deprioritized.

Level 4, Pinning and Controlled Updates: Owning When Your Dependencies Change.

Capability: Take deliberate control of when and how dependencies change, instead of drifting or freezing by accident.

Concepts: exact pins vs. ranges and the lockfile's role in pinning transitively; automated update tools (Dependabot/Renovate) with grouping and scheduling; the eager vs lazy tradeoff; what semver promises and how it's routinely violated; why "pin everything, never update" is itself a failure mode.

Teaching:

Think of dependency updates as a kitchen tap: cranked wide open (eager), small drips arrive constantly, each one small, reviewable, easy to revert, keeping you close to the latest security patch, at the cost of constant review load. Shut off (lazy), it's quiet, until pressure forces you open all at once and a security fix requires absorbing a year of accumulated breaking changes in an emergency. Neither extreme is right; the goal is choosing your position deliberately.

The manifest declares a version range; an exact pin removes even that flexibility. But the lockfile already pins the entire resolved tree transitively regardless of what the manifest says, so the live question isn't really "pin or not," it's how you take updates. Dependabot and Renovate automate this by scanning manifests/lockfiles on a schedule and opening PRs; the value isn't tool intelligence, it's making invisible drift into a visible, actionable PR queue. Grouping controls PR volume (bundle all ESLint plugins together, say); scheduling controls when they land; and tests as the gate are the only real quality bar the automation has, a codebase with thin tests cannot safely automate updates, and the fix for that is better tests, not disabling automation.

Semantic versioning (semver), MAJOR.MINOR.PATCH, promises that patch/minor bumps won't break you. In practice this promise is routinely violated: maintainers are human, "breaking" is subjective, environment requirements shift quietly. Treat semver as a prior, not a guarantee, passing tests are the real signal, especially for security tagged releases which sometimes bundle a subtle behavioral change alongside the fix. The frozen codebase failure mode deserves explicit naming: pinning everything and never updating feels safe but is itself a security posture failure, every disclosed vulnerability becomes a permanent exposure, and the distance to "current" grows every month, making the eventual forced jump larger and scarier. A reasonable policy: lean eager with grouping for patch/minor on non sensitive packages (even auto merge on green tests), require explicit human review for majors and for anything touching auth/crypto/HTTP, and give security labeled PRs a tight SLA (e.g., 48 hours) rather than letting them rot in a routine backlog. When a security fix only exists in a major version you haven't adopted, have a written procedure (take the bump now / check for a backport / grant a time boxed, sign off'd exception) rather than an ad hoc debate under pressure.

Prove it: Configure (or write and explain) an automated update tool's config, and write a one paragraph policy covering your eager vs lazy stance, how tests gate merges, and how you'd handle a security update forcing a major version jump.

Level 5, Typosquatting, Dependency Confusion, and the Hostile Package.

Capability: Reason like an attacker about how a malicious package actually arrives, and build the defenses that close each route.

Concepts: typosquatting; dependency confusion (public package shadowing a private name); the install time attack surface (lifecycle/postinstall scripts); mitigations, scoped/namespaced internal packages, registry/scope routing, disabling or vetting install scripts, treating surprise transitive dependencies as a signal.

Teaching:

Typosquatting is the simple version: an attacker registers a name one keystroke off a popular package (reqeusts vs requests, transpositions, omissions, adjacent key substitutions, homoglyphs, or a name that "looks like" a reasonable fork) and waits for fast typing or copy paste from an untrustworthy tutorial. The attacker's cost is near zero; even a tiny error rate against a billion download package yields thousands of victims.

Dependency confusion is more devious because you make no mistake at all. If your org has an internal package, say, living only on a private registry, an attacker publishes a package with that exact name to the public registry at a deliberately high version number. A resolver that isn't explicitly configured to route that name only to your private registry may prefer the higher public version, pulling the impostor. This was formally demonstrated by security researcher Alex Birsan in 2021 against major companies and spread quickly because the root cause, a resolver trusting both registries equally by default, is common. The asymmetry matters: typosquatting requires a human error; dependency confusion can succeed on a perfectly typed, correctly spelled dependency if routing isn't deliberate.

Both attacks converge on the same delivery mechanism: lifecycle scripts (preinstall, install, postinstall) that execute arbitrary shell commands the instant a package installs, before your application code runs, before review, before scanning. These hooks are legitimate (compiling native addons) but equally capable of reading environment secrets, writing to disk, and phoning home, and attackers obfuscate the payload (base64, hex, dynamic eval) specifically to survive casual inspection and static scanners.

The mitigations map directly onto the attack surface. Scope/namespace internal packages ( rather than bare ) so ambiguity structurally can't exist; also claim the scope (even as a stub) on the public registry. Registry/scope routing, explicit style configuration mapping your scope only to your private registry, verified in every environment (dev machines, CI, Docker layers, deploy pipelines) since a single misconfigured environment is where the attack succeeds. Disable or vet install scripts ( as a default, with an explicit allowlist for packages that genuinely need native compilation), this removes the primary delivery mechanism for most web application dependencies. And cultivate the habit of treating a surprise new transitive dependency in a lockfile diff as a signal worth investigating, not something to wave through because tests passed.

Prove it: Write an attacker's eye walkthrough of a typosquat and a dependency confusion attack against a plausible internal package name, then a defenses checklist covering scope/namespace strategy, registry routing, install script policy, and lockfile diff alarms.

Level 6, Anatomy of a Compromise: The Phone Home and the Blast Radius.

Capability: Describe what a compromised package does once it's executing, and bound your exposure with blast radius thinking.

Concepts: obfuscated payload; environment/secret exfiltration ("phone home"); credential theft to pivot; delayed/conditional triggers; why CI is the prime target; blast radius, secrets reachable, network reachable, write access held.

Teaching:

Once a hostile package is executing via its lifecycle hook, it follows a recognizable script, a burglar who's already inside, working a checklist. First, environment variables: the lowest friction treasure chest, since CI systems inject secrets there by convention (npm tokens, cloud keys, signing credentials, database URLs). Second, credential files, SSH keys, cloud credential files at predictable paths, stray files. Third, cloud metadata endpoints: a well known local HTTP address on cloud compute that hands back temporary but often powerful credentials for the instance's identity, with no authentication needed to query it. Then the phone home: a simple outbound request (HTTP POST, or DNS label encoded exfiltration) carrying the harvest to an attacker endpoint, indistinguishable from normal build traffic in an environment with no egress monitoring.

The phone home is often just the opening move. Stolen tokens enable credential theft to pivot, a stolen publish token lets the attacker poison other packages you maintain; a stolen cloud credential can reach a secrets manager or registry. More sophisticated payloads perform build output tampering: modifying the artifact your build is about to ship, planting a backdoor that rides your signature and reputation into your downstream users, the attack pattern behind the most widespread real world supply chain damage, since compromising the upstream once beats compromising every downstream target individually. Delayed/conditional triggers, checking for a CI environment variable, a specific hostname, a date threshold, or a repeat install, let the payload stay dormant on a maintainer's laptop or under sandbox review and fire only in the highest value context, extending the window before detection.

CI is the crown jewel, and for compounding reasons: it holds the team's concentrated secrets (deploy keys, signing keys, every integration token) rather than one person's; it runs unattended, so no human notices anomalous behavior in real time; it typically has broad, unrestricted network egress because builds need to reach registries and APIs; and it holds write access to production, the entire reason CI exists. Automated dependency updates compound this further: a hostile version can land, pass CI, merge, run its hook, and exfiltrate, all without a human ever reading the diff in detail.

Blast radius thinking is the unifying discipline: for any given build, enumerate exactly what secrets are in scope (and their permissions), what network destinations are reachable, and what write access is held. Combine these into a concrete worst case narrative ("a compromised postinstall reads X, Y, Z, phones home over unrestricted egress, pushes a poisoned image using the registry token"), an uncomfortable exercise, but the only way to convert a vague fear into a prioritized fix list. The highest leverage single change is almost always narrowing the widest blast radius secret: replacing a long lived broad credential with a short lived scoped one, restricting egress, or simply removing a secret from a build stage that doesn't need it.

Prove it: Write a blast radius assessment for a real pipeline, secrets in scope, network destinations reachable, write access held, a step by step worst case narrative, and the single highest leverage change to reduce the damage.

Level 7, Generating and Consuming SBOMs: Knowing What Actually Shipped.

Capability: Produce and query a Software Bill of Materials as an operational tool, not a filed away checkbox.

Concepts: SBOM as inventory, not analysis; CycloneDX vs. SPDX formats; what it inventories (components, versions, hashes, relationships, licenses) and what it omits; build time vs. manifest derived SBOM; ingesting others' SBOMs; the "are we affected?" query.

Teaching:

Think of the nutrition label mandate: before it existed, checking for an allergen meant calling the manufacturer and waiting days. After, the answer is printed on the package. An SBOM (Software Bill of Materials) is that label for software, a machine readable inventory of every component in a built artifact: name, exact resolved version, content hash, relationships (what depends on what, not just a flat list), and license metadata. Two standard formats dominate: CycloneDX (OWASP originated, oriented toward security analysis, strong vulnerability data and attestation support) and SPDX (Linux Foundation originated, historically license compliance focused, an ISO standard, widely referenced in government contexts). Both encode equivalent underlying information; many teams generate both.

Critically, an SBOM is an inventory, not an analysis. It does not tell you whether a component has a known vulnerability (that requires cross referencing against an advisory database, Level 3's job), whether a vulnerable path is reachable, or whether components are trustworthy. Generating one and filing it away provides the same security posture as generating none, the SBOM is a precondition for fast analysis, not a substitute for it.

The single most important distinction in this lesson: manifest derived vs. build time SBOM. A manifest derived SBOM is inferred from package.json/requirements.txt/etc. without running a build, it reflects declared intent, may show ranges rather than resolved versions, and misses vendored code, build plugin introduced components, and anything the manifest doesn't fully capture. A build time SBOM is generated from the actual resolved, assembled build output, capturing exact transitive versions as they truly resolved, vendored/patched code, and the precise content hash of what was actually used. The gap between the two is exactly where surprises (dependency confusion substitutions, silent transitive upgrades, unlisted vendored code) hide. The trustworthy SBOM is always a build output, attached to the artifact it describes (in the registry, embedded in the image, alongside the release) so the inventory travels with the thing it describes, a recipe (manifest) and a shopping list (lockfile) are not the same as the factory printed label on the finished jar (build time SBOM).

Consuming SBOMs is the complementary half: when a vendor or dependency ships its own SBOM, fold its component list into your own affected or not analysis, extending your visibility through your suppliers' trees as well as your own. The operational payoff is the "are we affected?" query: without an SBOM, this means grepping lockfiles across repos and asking Slack, slow and error prone; with one, it's a programmatic search across recorded components, filtered by the advisory's affected version range, with the relationship graph tracing the path from your direct dependency down to the vulnerable transitive one. The concrete deliverable is a tested runbook that reaches a confident, evidenced determination in minutes, not days.

Prove it: Generate a build time SBOM from a real build; trace why one transitive component is present; write a short runbook for answering "are we affected?" when an advisory drops, plus one sentence on why the build time SBOM beats a manifest derived one.

Level 8, Provenance, Signing, and Verification: Proving Where an Artifact Came From.

Capability: Explain the publish then verify loop and why it closes a gap that hashes alone cannot.

Concepts: build provenance as a signed, machine verifiable statement; keyless signing and transparency logs (sigstore style); attestations as signed claims; a fail closed verification gate; why signing without verification (or vice versa) is worthless.

Teaching:

A tamper evident pharmaceutical seal (an integrity hash) proves the box wasn't opened in transit, but says nothing about which factory made the pills, whether that factory is licensed, or whether the shipping manifest was honest. A counterfeiter can apply an identical seal to counterfeit pills. What you actually need is a certificate of origin, notarized, cross referenced against a public registry of licensed manufacturers. Provenance is that certificate: a structured, signed, machine checkable statement recording the source repository and exact commit digest, the build system and workflow definition that ran, the artifact digest produced, the timestamp, and other build inputs. Unlike a hash, provenance answers where this came from and how it was made, exactly the gap that sophisticated attacks (injecting malicious code upstream, before the hash is ever taken) exploit, since the resulting hash matches perfectly every time because the artifact is internally consistent with itself.

The historical hard problem was key management: classical signing requires a long lived private key that lives in a CI secret, an HSM, or (worse) a developer's laptop, and a key compromised six months ago produces signatures indistinguishable from a never compromised key. Keyless signing (popularized by the Sigstore project) inverts this: the signer authenticates via a short lived OIDC identity token (asserting, e.g., "this workflow, this repo, this commit"), a certificate authority (Fulcio) issues a brief signing certificate bound to that identity, the artifact is signed with an ephemeral key that's then discarded, and the signature plus certificate is recorded in a public, append only transparency log (Rekor) with a signed timestamp. There is no standing secret to steal, and, crucially, key misuse becomes detectable after the fact because every signing event is publicly logged; unexpected signing activity from a given identity stands out.

Attestations generalize this beyond provenance: any signed claim about an artifact, "this SBOM describes this artifact," "this image passed vulnerability scanning," "two engineers reviewed this", following the in toto framework's subject/predicate/statement structure. An SBOM you generate but never sign is documentation; the same SBOM signed and attached as an attestation becomes machine verifiable evidence.

The loop only has value if both ends exist: signing at publish time is worthless if nothing verifies at consume time, and verification is impossible if nothing was signed. A verification gate sits before deployment/install/promotion and checks: does provenance exist; does the signature verify against the trusted CA and transparency log; does the signer identity match policy (right repo, right branch, right workflow); does the predicate (source commit, build config) match expectations. The non negotiable design rule is fail closed: missing provenance, invalid signature, or policy mismatch means reject, not warn and continue. A gate that logs a warning and lets the deploy proceed anyway is not a gate, it's documentation that gets ignored under exactly the time pressure where it matters most. "Audit mode" (log only) is a legitimate temporary migration state with an explicit sunset date, never a permanent posture. Also pin by digest, not tag, throughout: verifying and then pulling again leaves a window where the tag could point elsewhere.

Prove it: Write an explainer with diagram of the publish then verify loop, where signing happens, what the attestation claims, how keyless signing plus the transparency log remove the long lived key problem, where the gate sits, and state explicitly: missing or invalid provenance is rejected, not warned about.

Level 9, Securing the Pipeline Itself: Hardening the Highest Value Target.

Capability: Treat the CI/CD pipeline as the highest value attack surface and harden it methodically, ranked by leverage.

Concepts: the SLSA style source becomes build becomes distribution threat model; digest pinning pipeline building blocks; least privilege and short lived credentials; ephemeral isolated runners; locked down lifecycle scripts; egress control; provenance generation in pipeline; insider and self hosted runner risk; ranking tamper points by leverage.

Teaching:

Everything through Level 8 assumed the build system itself was honest. This level drops that assumption. SLSA's three phase model gives the threat a shape: source (your code, and critically the pipeline definition file itself, a PR that edits a workflow YAML is a PR proposing to run arbitrary code with the runner's privileges); build (the CI environment that checks out, fetches, compiles, and packages); distribution (the registries and channels that deliver the artifact onward). Each phase hands its state to the next without the next phase re verifying, so each handoff is a trust boundary and a place an attacker can insert a tamper or you can insert a control.

Six hardening moves address the build phase tamper points specifically. Digest pin pipeline building blocks, a workflow referencing an action by mutable tag  silently runs whatever that tag points to today; pinning to an immutable commit SHA means a compromised or moved tag upstream cannot change what your build executes without you deliberately updating the pin (the same discipline as Level 4's dependency pinning, applied to the pipeline's own dependencies, base images included). Least privilege and short lived credentials, a job should hold only what its specific task needs, and OIDC issued tokens that expire with the job eliminate entire classes of stored secret risk (this is the same OIDC mechanism from Level 8, applied to cloud access broadly, not just signing). Ephemeral, isolated runners, a persistent runner accumulates residue (files, cached credentials, processes) across jobs; a compromised step on one job can leak into the next job that happens to share the machine; ephemeral runners are destroyed after each job so nothing persists to exploit, at the real cost of startup latency and compute expense, reserve ephemerality for jobs touching secrets or producing signed/deployed artifacts. Lock down lifecycle scripts in the build environment specifically, Level 5's install script attack surface is more dangerous in CI than on a laptop because CI has credentials in scope; use strict, lockfile respecting installs and as a default. Egress control, the single control that most directly defeats Level 6's phone home pattern, regardless of how clever the payload's obfuscation is: if the runner can't reach the attacker's endpoint, exfiltration fails outright; move incrementally from unrestricted, to logged, to allowlisted. Generate provenance in pipeline as a matter of course (Level 8's mechanism, wired into every build automatically, ideally by the platform observing the build rather than the truncated

Insider and self hosted runner risk requires structural, not trust based, mitigations: pipeline definition changes need second party review just like code; secret access should be scoped and auditable; self hosted runners (infrastructure you manage, carrying persistence and broader access risk) that process public fork pull requests are especially dangerous, the standard mitigation is running untrusted fork PRs in a secrets free restricted workflow, gating the full credentialed build on explicit maintainer approval.

The expert move is ranking tamper points by leverage (likelihood no severity) rather than trying to fix everything simultaneously. A common ordering, context dependent: untrusted fork PR code running with secrets in scope (often a near certain exploit path, low friction policy fix); unpinned actions/images (easy fix, closes a silent swap vector); broad/long lived credentials (reduces blast radius for everything else); unrestricted egress (strong but harder to implement cleanly); persistent runners for sensitive jobs; lifecycle scripts on install (partially mitigated by other controls already).

Prove it: Audit a real (or realistic) pipeline against source becomes build becomes distribution, list tamper points, the control that closes each, rank by leverage, then implement the two highest leverage changes and document the before/after threat picture.

Level 10, The Architect: Supply Chain Security as an Enforced Organizational System.

Capability: Design supply chain security as a system with policy, enforcement, and graceful failure across an entire organization.

Concepts: an operationalized trust model (allowed sources, provenance to deploy, verification as an admission gate); SBOMs produced and retained per release; incident response (inventory becomes blast radius becomes rotate becomes rebuild from clean); balancing friction against assurance; distinguishing real from aspirational guarantees; verifying current tooling rather than a remembered snapshot.

Teaching:

A city with one extraordinarily careful master builder builds well, until she retires or the city outgrows her personal attention. A city with building codes, permit offices, and inspection checkpoints doesn't need any single person present at every site; the standard is enforced structurally. Every technique from Levels 1, 9 is the careful master builder: valuable, but personally dependent, skipped under pressure, absent wherever an individual who knows it isn't present. The architect's job is embedding those techniques into a system that runs whether or not anyone remembers.

A trust model is a written, enforced answer to three questions: which sources are allowed (typically a single private registry proxy/mirror as the chokepoint, with private namespace routing that never falls through to the public registry, the Level 5 dependency confusion defense made organizational policy); what provenance an artifact must carry to progress through each environment (Level 8's signing made a deploy blocking requirement, not an optional practice); and what rule applies to every artifact category, packages, base images, build tool binaries, internal libraries, third party SDKs, since an uncovered category is a gap attackers or accidents will find. This model needs an owner and a review cadence, because it goes stale as the stack evolves.

The load bearing architectural distinction of the entire ladder: verification as an admission gate, not advice. A report a developer could review before deploying will not be reviewed consistently, under deadline pressure this is reliable human behavior, not a character flaw. A gate sits structurally in the deployment path and returns a binary pass/block; failing an unverified artifact is not optional. Fail closed is the design commitment: if the verifier itself is unavailable, block the deploy rather than allow it, accepting that a verification outage creates deploy friction, because the alternative lets attackers bypass verification simply by degrading the verifier.

SBOMs must be produced at build time (Level 7) and retained per release, retention matters because the value is retroactive: when a disclosure lands six months after shipping, you need "which releases contain this component?" answered in minutes via working query tooling built and tested before the incident, not improvised during it. Incident response for a disclosed compromised shipped dependency has five ordered phases, and the order is not arbitrary: (1) inventory, which releases are affected, fast, via retained SBOMs; (2) blast radius assessment, applying Level 6's model to determine what the compromised component could actually reach; (3) credential rotation, done first or in parallel with rebuilding, never after, because if credentials were exfiltrated they're already compromised regardless of when you patch; (4) rebuild from clean, from a verified clean source, not simply re running old inputs, producing a fresh SBOM and provenance record; (5) postmortem, specific, owned, deadlined fixes to whatever gap let the incident through, not vague commitments. This runbook is worthless as a document and valuable only as a rehearsed sequence, an annual tabletop exercise ("this package was just disclosed as compromised, go") reliably surfaces missing tools and ambiguous escalation paths before a real 2am incident does.

Every control adds friction, and friction perceived as unreasonable gets routed around, once a bypass exists it tends to persist. The design principles: automate the common case so the compliant path requires no manual developer steps; make exceptions explicit, tracked, and requiring an authorized human decision rather than silent; stage controls to match actual risk (a marketing site is not an auth service); fail safe rather than fail open when a control can't run; and measure and prune controls that generate noise without action.

Finally, be rigorously honest about real vs. aspirational guarantees: an enforced guarantee is one the system structurally prevents violating (a gate that blocks); an aspirational one is a stated policy with no structural enforcement (a gate that only logs a warning). Claims like "all our builds are reproducible" or "our SBOMs are complete" are commonly overclaimed without regular verification. Maintain an explicit, reviewed list of what's enforced, what's monitored but advisory, and what's a stated goal only, and because this field moves fast (SLSA levels, SBOM schema versions, signing infrastructure all evolve), the master habit is to verify current tooling and standards directly before major decisions, rather than trusting a remembered snapshot, including this course's own qualitative, deliberately version agnostic framing.

Prove it: Write a one page architecture, trust model, provenance to deploy requirement and where/how the gate fails, SBOM production and retention policy, a step by step incident response runbook for a disclosed compromised dependency, and an explicit note on friction vs assurance tradeoffs and which guarantees are aspirational today.

Glossary.
Admission gate / fail closed, A policy enforcement point that blocks progression unless requirements are met; "fail closed" means an uncertain or failed check defaults to blocking, not allowing.
Attestation, A signed, machine readable statement asserting a fact about an artifact (e.g., "built from this commit by this pipeline"), verified separately from the artifact itself.
Blast radius, The scope of damage an attacker can do from a foothold: which secrets, systems, and downstream users are reachable.
Build time vs. manifest derived SBOM, A build time SBOM reflects what actually assembled and shipped; a manifest derived one reflects declared intent and can miss transitive/vendored components.
CI/CD pipeline, The automated system that builds, tests, and delivers/deploys code; a prime attacker target because it holds secrets and elevated permissions.
Component inventory, The full list of libraries/frameworks/tools making up a deliverable; an SBOM is its machine readable form.
Credential theft, Capturing secrets from a compromised environment, often to pivot into further systems.
CVE (Common Vulnerabilities and Exposures), A globally unique identifier for a publicly disclosed vulnerability, assigned by the CVE Program.
CycloneDX, A lightweight, security analysis oriented SBOM standard (OWASP), JSON or XML.
Delayed / conditional trigger, A malicious package's technique of deferring harmful behavior until a specific condition (env var, hostname, date) is met, to evade casual detection.
Dependabot, GitHub's automated dependency update service; opens PRs for outdated or vulnerable packages.
Dependency confusion, Publishing a public package under the same name as a private internal one, betting the resolver prefers the public/higher version copy.
Dependency tree, The full graph of direct and transitive packages required to run software.
Deploy key, A credential granting CI access to a repository or deployment target; high value if stolen.
Digest pinning, Specifying a dependency (or action/image) by exact content hash rather than mutable tag, so a swap can't happen silently.
Direct dependency, A package explicitly declared in your manifest.
Eager vs. lazy updates, Applying every update immediately (eager, small diffs, more churn) vs. deferring (lazy, quiet, riskier eventual jumps).
Ephemeral runner, A CI runner provisioned fresh per job and destroyed after, preventing state/secret leakage between jobs.
Exact pin, A manifest declaration naming one specific version with no range flexibility.
Friction vs. assurance, The tradeoff between how much a control burdens workflow and how much real protection it provides.
GHSA (GitHub Security Advisory), GitHub's own advisory identifier namespace, often published before a CVE is assigned.
Incident response runbook, A pre written, step by step guide for responding to a known incident class, so panic doesn't drive 2am decisions.
Install time attack surface, Code that executes as a direct consequence of a package install command, via lifecycle scripts, before any review.
Integrity hash, A cryptographic checksum in the lockfile, recomputed at install time; a mismatch blocks the install. Proves bytes match what was locked, not that those bytes are safe.
Keyless signing, Signing via a short lived certificate bound to a verified identity (e.g., an OIDC token) instead of a long lived private key; the ephemeral key is discarded after use.
Least privilege, Granting every component only the permissions it needs, no more.
Lifecycle script (postinstall), A manifest declared command that runs automatically at install time; legitimate use is native compilation, but it's the primary install time attack vector.
Lockfile, A machine generated file recording the exact resolved version and integrity hash of every package in the dependency tree.
Lockfile diff, The set of changes to a lockfile between two states; reveals exactly what changed in the supply chain and deserves security review.
Manifest, The human maintained file declaring direct dependencies and acceptable version ranges.
Namespacing / scoped package, Prefixing package names with an org identifier  to reserve a namespace and block dependency confusion.
Network egress, Outbound traffic from a build; restricting it is a key defense against phone home exfiltration.
Obfuscation, Deliberately transforming code (base64, hex, dynamic eval) to evade static scanning and casual review.
OIDC identity, A short lived identity token (e.g., from a CI workflow run) used to obtain temporary credentials or signing certificates without a long lived secret.
osv scanner, Google's open source, cross ecosystem vulnerability scanner querying the OSV database.
Package registry, A centralized server storing and distributing packages (npmjs.com, PyPI, crates.io, etc.).
Payload, The malicious code or data embedded in a compromised package.
Phone home / exfiltration, A malicious package sending stolen data to an attacker controlled server.
Pinning, Fixing dependencies (or pipeline components) to specific immutable versions/digests rather than ranges/tags, so upgrades become deliberate acts.
Provenance, A verifiable record of an artifact's origin: source repo, commit, build pipeline, time, conditions.
Reachability, Whether a vulnerable code path is actually exercised, given how your application uses the dependency; the essential second axis of triage beyond severity.
Rebuild from clean, Discarding a potentially compromised build environment and rebuilding entirely from known good source, rather than surgically cleaning a live one.
Registry routing / scope routing, Configuration mapping specific names/scopes to specific registries, preventing private names from ever resolving publicly.
Reproducible build, A build process that always produces bit for bit identical output from the same inputs.
Renovate, A highly configurable open source automated dependency update tool, comparable to Dependabot.
Resolved version, The exact version a package manager selects to satisfy a manifest's range; recorded in the lockfile.
Security advisory, A structured disclosure describing a vulnerability, its affected/fixed versions, and severity.
Self hosted runner, A CI runner you operate on your own infrastructure, carrying persistence and access risks that managed ephemeral runners avoid.
Semantic versioning (semver), MAJOR.MINOR.PATCH convention encoding compatibility intent; a widely followed but not strictly enforced promise.
Severity, A CVSS backed rating (Critical/High/Medium/Low) of a vulnerability's worst case impact, independent of your specific deployment context.
Short lived credential, A secret valid for a brief window, limiting the value of theft.
Signing, Using a private key to produce a verifiable, tamper evident cryptographic signature over an artifact or statement.
SLSA (Supply chain Levels for Software Artifacts), A framework defining graduated levels of provenance trustworthiness, from level 1 (provenance exists, unverified) to level 4 (hermetic, reproducible, two party reviewed).
Source / build / distribution model, The three phase decomposition of the software supply chain, each phase having its own tamper points.
SBOM (Software Bill of Materials), A structured, machine readable inventory of every component in a built artifact.
SPDX, A license compliance oriented, ISO standard SBOM format from the Linux Foundation.
Strict install (lockfile only install), An install mode  that installs exactly what the lockfile specifies and fails on any drift.
Supply chain attack, An attack that compromises you through something you already trust (a dependency, tool, registry, CI service) rather than attacking your code directly.
Tamper point, Any location in the source to deployed artifact path where an attacker with sufficient access could modify the artifact undetected.
Transparency log, A public, append only, tamper evident ledger recording signing events, making key compromise detectable after the fact (Sigstore's Rekor is the canonical example).
Transitive dependency, A package your code doesn't depend on directly but which one of your dependencies (recursively) requires.
Triage, Evaluating findings/updates by severity, reachability, and cost to decide urgency and action, avoiding both paralysis and negligence.
Trust model, An explicit statement of what a system treats as trusted, what it verifies, and what happens on verification failure.
Typosquatting, Publishing a malicious package under a name nearly identical to a popular one, hoping for a typo or copy paste error.
Verification, Checking that an artifact/signature/attestation meets a trust model's requirements before use; distinct from signing, and worthless without an enforcing gate.
Version range, A manifest constraint  specifying acceptable versions without pinning to one exact version.
Vulnerability audit, Comparing resolved dependency versions against a known advisory database to surface findings for triage.


Part 5. The Dependency Iceberg.

L01, The Dependency Iceberg: You Run Strangers' Code Every Day.
The iceberg principle: Your manifest lists the packages you chose; the resolved tree contains the packages you actually run, and most of them were chosen for you by someone else's someone else.

Tier: Beginner Lesson handle: An iceberg write up for a real project: declared vs resolved package counts, three unknown transitive packages investigated, and a one sentence trust statement.

Intuition.

Picture a shipping container arriving at your port. On the manifest, the document you filed, it says "one crate of machine parts from Supplier A." That is your declared dependency. But inside Supplier A's crate are sub components sourced from Supplier B, fasteners from Supplier C, lubricant from Supplier D, and wiring from Supplier E. None of those names appear on your manifest. You never negotiated with them, never audited their factories, and never had a conversation about quality. Yet their parts are now in your machine, doing work, under your product's name, shipped to your customers.

That is every, every, every. The manifest you wrote is the crate label above the waterline. The resolved dependency tree, everything that actually lands on disk and executes, is the mass below the surface. In a typical JavaScript project the manifest might declare a dozen packages. The resolved tree routinely exceeds hundreds, sometimes over a thousand. The ratio is routinely ten to one or worse. Most of that submerged mass was written by people you have never heard of, maintained by teams whose security practices you have never evaluated, and published through a registry you mostly trust by default.

The iceberg is not a bug in the ecosystem. Reuse at scale is genuinely productive. The problem is the gap between how developers intuitively think about their codebase, "I wrote this, I know what's in it", and what is mechanically true. That gap is where supply chain attacks live.

What's actually happening.

Direct vs transitive dependencies.

When you add a package to a project, you create a direct dependency: a relationship you chose, a contract you entered. The package you installed almost certainly has its own dependencies. Those are your transitive dependencies, packages you depend on indirectly, because something you depend on depends on them. And those packages have their own dependencies. The recursion bottoms out only when you reach packages with no further dependencies of their own, which are called leaf nodes.

The full recursive structure is the dependency tree. It is a directed graph, not a flat list. A single package can appear multiple times at different depths if different parts of the tree require it, possibly at different versions (depending on the ecosystem's resolution strategy). When you run an install command, the package manager's resolver walks this graph, finds a consistent set of concrete versions that satisfies all the constraints, and downloads everything. The set of packages that lands on disk, the resolved set, is what actually runs.

The ratio of transitive to direct dependencies varies by ecosystem and project type, but directional intuition holds everywhere: a frontend JavaScript application commonly resolves five to fifteen times as many packages as it explicitly declares. A Python data science project pulling in a machine learning framework resolves a smaller multiplier, but the absolute numbers are still surprising the first time you count them. A Rust project using cargo benefits from a culture of minimal dependencies and tends to have a smaller tree, but the principle still applies.

Why the tree is so much larger than the manifest.

A few forces compound to inflate the tree:

Granular packaging norms. In ecosystems like npm, packages are frequently very small, sometimes a single function. This decomposition is not irrational; it enables reuse and focused maintenance. But it means that every medium complexity package pulls in a constellation of micro packages to do its work.

Tooling bundled with libraries. Many packages carry their development and testing tooling in their own dependency graphs. A package you install for its runtime behavior may pull in assertion libraries, test runners, or build tools that you will never call directly but that still land in your install and potentially run during install.

Historical accumulation. Long lived packages accumulate dependencies over time. A utility library that started with two dependencies may now have twelve, reflecting years of new features, compatibility shims, and third party integrations. Its release notes rarely call attention to the dependency additions the way they do to API changes.

Diamond dependencies. When two of your direct dependencies both depend on the same transitive package, the resolver must reconcile them. In some ecosystems this means two copies of the package at different versions are installed. In others the resolver picks one version to satisfy both. Either way, packages enter your tree because of relationships between your dependencies, not because of any relationship you have with them.

A diamond dependency: two packages you chose each pull in the same utility at a different version, and neither relationship is one you negotiated directly.

The three way trust you extend on every install.

Every time you install a package you are implicitly placing trust in three distinct things. Understanding them separately matters because they fail in different ways.

The author (or current maintainer). You trust that the person or organization publishing this package wrote code that does what it says and does not intentionally do anything else. This trust covers the code you see in the repository. It does not automatically extend to the person who will maintain the package in two years, which may be a different person, open source maintainers transfer projects, get burnt out, retire, or get targeted. A compromised maintainer account is the most direct path to poisoning a trusted package.

The registry. You trust that the package registry (npm, PyPI, crates.io, RubyGems, etc.) correctly maps the name you requested to the artifact the author published, that the artifact has not been modified in transit or at rest, and that the registry's access controls prevent unauthorized parties from publishing under that name. Registries have improved significantly in this area, but name squatting, account takeovers at the registry level, and namespace confusion are all real attack surfaces.

The integrity of the path between. You trust that what you downloaded matches what the author published, that no one modified the artifact between the moment it left the author's control and the moment it arrived on your disk. This is what integrity hashes address: a hash recorded at publish time lets you verify that the bits you received match the bits that were intended. Without it, a man in the middle or a compromised mirror could silently substitute a different artifact.

These three trust assumptions compound. If any one of them fails, the others do not compensate. An authentic author's account can be taken over. An honest registry can be confused by namespace collisions. A verified hash still protects nothing if the hash itself was set when the malicious version was first published.

The two execution windows: install time and run time.

Code in your dependency tree runs at two distinct moments, and conflating them is one of the most common mistakes beginners make.

Install time execution. Most package ecosystems support lifecycle scripts: hooks that run automatically during the install process. In npm these are called postinstall, preinstall, and related hooks. A package can declare a script that executes shell commands the moment you run, before you have reviewed any code, before you have deployed anything, before any user has interacted with your application. This means that installing a malicious package compromises the machine performing the install immediately, not later. Your CI server is installing packages as part of every build. Your developer's laptop is installing packages on every. Both are targets.

A package's manifest can declare this directly:

That postinstall line runs the instant this package resolves into your tree, you never called it, and it runs before a single line of your own application code does.

Run time execution. The rest of the transitive tree ships to wherever your application runs, a production server, a browser, a mobile device. Code in the transitive tree that does not run during install still executes whenever the application executes. A hostile package that passes safely through install can still exfiltrate data, manipulate outputs, or open a backdoor at the moment a user triggers the functionality that calls it.

The practical implication: the install time surface threatens the build environment and developer machines. The run time surface threatens the production environment and your users. A sophisticated attack can threaten both simultaneously, using install time execution to steal CI credentials and run time execution to affect user data.

Supply chain as a mental model.

The phrase "supply chain attack" comes from manufacturing, where it means compromising a product by tampering with a supplier rather than the manufacturer directly. In software, the parallel is precise: an attacker who cannot find a vulnerability in your code targets something you trust and compromises that instead.

The strategic appeal of this approach is leverage. A vulnerability in your application affects your users. A compromise of a dependency used by thousands of applications affects all of those applications' users simultaneously. A compromise of a build tool used by hundreds of thousands of developers compromises every project those developers build. The higher in the dependency graph the compromised component sits, the larger the blast radius. Attackers understand this geometry. The most valuable targets are components that are depended upon by many others, ubiquitous utilities, widely used build tools, popular authentication libraries.

The term "supply chain" also carries a useful frame for thinking about trust: you inherit the security posture of every supplier in your chain, not just the ones you interact with directly. In manufacturing, a single weak link, a subcontractor with poor quality controls, can produce a faulty product even if every other link in the chain is excellent. The same is true in software. One poorly maintained transitive dependency with a compromised maintainer account can deliver malicious code into the runtime of an application whose authors took every other security precaution.

The important reframe for beginners: supply chain attacks are not exotic or rare. They do not require the attacker to find a bug in your code, defeat your authentication, or penetrate your infrastructure. They require finding a weak link somewhere in the web of trust you have implicitly extended, and that web is large.

Qualitative patterns of known compromise shapes.

Without inventing specific incident details, a few general patterns have appeared in the public record:

A popular utility package, one depended on by a huge portion of the ecosystem, has its maintainer account compromised after the maintainer's credentials are phished or reused from another breach. The attacker publishes a new version containing a small addition: code that reads environment variables (which in CI environments often contain access tokens, cloud credentials, and API keys) and sends them to an attacker controlled server. Because the package is trusted and widely pinned to "get the latest patch version," many projects automatically pull the new version on their next build. The exfiltration happens silently during ordinary CI runs.

A different pattern: a build tool in near universal use, something developers run on every machine as part of their normal workflow, is compromised not through the maintainer's account but through one of that tool's own transitive dependencies. A small, obscure package maintained by a single person who no longer actively uses it is taken over. Because the build tool's lockfile does not pin transitive dependencies with integrity verification, the malicious version propagates. Developers worldwide run compromised code on their machines while believing they are running a trusted, well audited tool.

Both patterns illustrate the same geometry: the attacker does not attack you. The attacker attacks something inside your trust boundary.

The workflow (copy this).

Follow these steps on a real project. Any project with a package manifest works. You will produce the artifact at the end.

Step 1: Find your manifest.
Open the manifest file for your project. In JavaScript/Node.js this is package.json. In Python it may be requirements.txt, pyproject.toml, or Pipfile. In Ruby it is Gemfile. In Rust it is Cargo.toml. Count the packages listed under your direct dependencies (in package.json: the union of dependencies and devDependencies). Write this number down. Call it D (declared).

Step 2: Count the resolved tree.
Run your package manager's install command so the full tree is on disk. Then count.
Node.js: gives a rough count of top level installed directories. For a more accurate picture: or install the family of tools. Alternatively, examine the lockfile.
Python: counts installed packages in the current environment.
Rust.

Write this number down. Call it R (resolved). Calculate the ratio R/D. This ratio is the submerged fraction of your iceberg.

Step 3: Visualize the tree.
Run the package manager's tree command to see the structure:
Node.js: (add for the full tree)
Python: pipdeptree (install it first with )
Rust:

Scroll through the output. Notice how deep the nesting goes. Notice packages you have never heard of.

Step 4: Pick three unknowns from the transitive layer.
Scroll through the tree output and identify three packages that appear in the transitive layer, packages you did not declare and did not consciously choose. Pick ones whose names mean nothing to you. For each one, answer:
What does this package actually do? (Find its registry page, npmjs.com, pypi.org, crates.io, and read the description.)
Who maintains it? Is it a named organization, a well known individual, or an anonymous account with no profile?
When was it last published? Is it actively maintained or has it been quiet for years?
How many other packages depend on it? (Some registries show this as a "dependents" count.)

You do not need to audit the source code. You are building situational awareness, not performing a full security review. The goal is to make the abstract tree concrete by touching a few of its nodes.

Step 5: State the trust assumption.
In one sentence, write down the trust assumption you make every time you run an install. Something like: "Every time I run I am executing code written by estimated number individuals and organizations I have never evaluated, trusting that their accounts have not been compromised and that the registry delivered exactly what they published." Make it specific to your project and your numbers.

Step 6: Assemble the write up.
Use the artifact template below.

Produce the artifact.

Pitfalls.

Pitfall 1: Equating dependency count with manifest length.
The tell: a developer says "I only have twelve dependencies, that's pretty lean" while their node modules folder contains eight hundred packages. They are measuring the visible tip and concluding the iceberg is small.
Fix: always count the resolved tree, not the manifest. The manifest length is a choice you made; the resolved tree is the actual attack surface. Run the counting step in Step 2 of the workflow and write down both numbers before forming any opinion about the size of your exposure.

Pitfall 2: Assuming popular equals safe.
The tell: "This package has forty million weekly downloads, it's definitely safe." Popularity is a signal of utility, not of security. High download packages are, if anything, higher value targets for attackers precisely because a compromise propagates widely. Maintainer account takeovers have affected extremely popular packages. Popularity indicates that many eyes have looked at the package for correctness; it does not indicate that anyone has audited every published version for malicious additions, or that the maintainer's credentials are secure.
Fix: treat popularity as weak positive signal about correctness, not as security evidence. Separate the questions "does this package do what it says?" and "is this package's supply chain secure?"

Pitfall 3: Assuming you would notice a new transitive dependency.
The tell: "I review every PR, I'd see if a new package appeared." Transitive dependencies can change without any change to your manifest. When a direct dependency publishes a new version and you update to it, that new version may have added, removed, or changed its own dependencies. Your manifest diff shows one version bump. The actual resolved tree may have changed by dozens of packages. Without tooling that explicitly diffs the resolved tree, not just the manifest, those changes are invisible in normal code review.
Fix: make lockfile diffs part of your code review practice. The lockfile (covered in depth in Rung 2) records the full resolved set, and a diff of the lockfile reveals every package that entered or left your tree. Many CI tools can surface this diff automatically.

Pitfall 4: Thinking "I only use well known packages" protects the transitive layer.
The tell: "I only added React, lodash, and axios, all very well known, I'm fine." Each of those packages has its own dependencies, which have their own dependencies. Some of the leaf nodes in those trees are small packages maintained by individuals with low visibility and potentially weaker account security. The trustworthiness of your direct dependencies says nothing about the trustworthiness of their dependencies. You cannot reason about the transitive layer by reasoning only about the direct layer.
Fix: use the tree visualization step to see what actually lives in the submerged portion. Even one inspection of a few leaf node packages builds the intuition that the transitive layer is qualitatively different from the top layer.

Pitfall 5: Conflating install time risk and run time risk as if they were the same problem.
The tell: "This package only runs in production, not during my build, so install time scripts don't matter for it." Or the reverse: "This is a devDependency so it doesn't ship to users, I don't need to worry about it." Both are wrong in different directions. Install time execution affects the machine running the install, typically a developer's machine or a CI server, regardless of whether the package ships to production. Run time execution affects production users even if the package was reviewed by a careful team. They are distinct threat models requiring different mitigations.
Fix: reason about both windows explicitly. Ask "where does this code execute?" and "at what moment?" A package that only runs during testing still runs on your CI server during every build; a compromise of that package can steal CI credentials. A production package that never runs during install still executes in your users' context.

Pitfall 6: Treating "I haven't had an incident" as evidence that the risk is low.
The tell: "We've been shipping with hundreds of transitive deps for years and nothing has happened." The absence of a detected incident is not the same as the absence of a compromise. Many supply chain compromises go undetected for months. Others affect projects similar to yours but not yours specifically, this time. The relevant question is not "has this happened to me" but "what would happen if one of my transitive dependencies were compromised tomorrow, and would I detect it?"
Fix: develop detection and response posture before an incident. Rung 3 introduces vulnerability auditing; Rungs 5, 6 cover detecting and bounding the impact of a hostile package. But detection starts with visibility, and visibility starts with knowing what's in the tree.

Terms used.
Supply chain attack: An attack that compromises you not through a direct vulnerability in your code but through something inside your trust boundary, a dependency, a tool, a build service, that you already rely on.
Direct dependency: A package you explicitly declared in your manifest. You chose it, you (presumably) evaluated it, you added it deliberately.
Transitive dependency: A package that entered your resolved tree because one of your dependencies (or one of their dependencies, recursively) requires it. You did not choose it directly.
Dependency tree: The full directed graph of all packages your project depends on, direct and transitive, with edges representing "requires" relationships. The resolved tree is what actually lands on disk after the package manager runs.
Manifest: The file that records your project's declared dependencies, package.json, pyproject.toml, Cargo.toml, Gemfile, etc. It expresses intent and constraints, not a fully resolved set.
Package registry: A centralized service that hosts and distributes packages by name and version, npm for JavaScript, PyPI for Python, crates.io for Rust, RubyGems for Ruby, and so on. The registry is one of the three trust points in every install.
Resolved version: The specific, exact version of a package that the package manager selected after running its dependency resolution algorithm. Distinct from the version range expressed in the manifest.
Version range: An expression in a manifest that specifies acceptable versions rather than a single exact version, for example, "any version equal to or above 2.1.0 but below 3.0.0." The resolver picks a concrete resolved version within that range.
Lifecycle script (postinstall): A shell command declared in a package's manifest that the package manager runs automatically during install. A primary source of install time execution risk.
Install time attack surface: The set of code that executes on the installing machine during the install process, before the application is deployed or run. Includes lifecycle scripts from any package in the resolved tree.
Integrity hash: A cryptographic hash (typically SHA 512) of a package's contents recorded at publish time. Allows the installer to verify that the bits received match the bits that were published, detecting tampering in transit or at rest.
Reproducible build: A build process that, given the same inputs, always produces bit for bit identical outputs, enabling independent verification that a distributed artifact matches its claimed source.
Lockfile: A file generated by the package manager that records the full resolved set of packages with their exact versions and integrity hashes. Covered in depth in Rung 2. Essential for reproducibility and the first line of supply chain defense.

Going deeper.

Read:
Your package manager's documentation on how dependency resolution works. Look for the section on lock files and how they interact with the manifest. Understanding resolution is the mechanical foundation for everything in this guide.
The public post mortems and security advisories published after high profile supply chain incidents. Most major registries (npm, PyPI) maintain blogs where they describe compromises they have detected and remediated. The qualitative patterns described in this lesson become concrete when you read actual timelines.

Practice:
Run the full workflow in this lesson on at least two projects in different ecosystems. The ratio R/D and the character of the transitive layer vary significantly between ecosystems, and building intuition across ecosystems is more valuable than deep familiarity with one.
Set up your tree visualization command as a shell alias or Makefile target so that counting the resolved tree takes one command rather than requiring you to remember the syntax.

Bridge to Rung 2, Reading the Lockfile:
The iceberg you just counted exists because the package manager resolved constraints into concrete versions. The lockfile is the record of that resolution: exact versions, integrity hashes, the full dependency graph in machine readable form. Rung 2 teaches you to read a lockfile, understand what its integrity hashes protect and what they do not, and use lockfile diffs as a change detection mechanism. The lockfile is the first real security primitive in your supply chain posture, not because it prevents compromise, but because it makes the resolved tree reviewable, reproducible, and tamper detectable. Without it, the iceberg changes shape silently on every install.


Part 6. Reading The Lockfile.

Rung 2, Reading the Lockfile: What You Asked For vs What You Got.
The manifest is a wish; the lockfile is the receipt: understanding the gap between what your project declared and what actually runs is the first real skill in supply chain security.

Tier: Beginner Lesson handle: On a real repo, bump a manifest version, regenerate the lockfile, capture the diff, and write an explanation of what the integrity hash protects against, why a strict install fails on manifest/lockfile disagreement, and what a reviewer should look for in the diff.

Intuition.

Picture the way most people order coffee. You walk up and say "a medium dark roast, please." That is a range. You have expressed intent, dark roast, medium size, but you have left enormous wiggle room: which roast batch, from which origin, ground to which coarseness, pulled at which temperature. On a good day you get exactly what you wanted. On a bad day the shop has substituted a different bean because theirs ran out, and you have no way of knowing unless you ask.

Now imagine a different experience. You place the order through a system that returns a printed receipt with every detail: the exact SKU of the bean, the roast date, the grind setting, the weight of grounds used, and, critically, a tamper evident seal across the whole ticket. If any employee swaps out the bean after the seal is applied, the seal breaks. Anyone glancing at the receipt before making your drink can see immediately that something changed. If the seal is intact and the SKU matches what you expected, you know with certainty what you are getting.

That is the relationship between a manifest file and a lockfile. The manifest is your order: "I want express at version." The caret means "give me anything compatible with 4.18 up to but not including 5.0." The lockfile is the itemized, sealed receipt: "we resolved that to, fetched it from this specific URL on the registry, and here is the cryptographic hash of what we fetched." When you install from the lockfile, the package manager re downloads the file and re hashes it. If the bytes do not match the stored hash, the install stops. The seal is broken; something changed.

This lesson is about reading that receipt, understanding what the seal actually guarantees, and using the record of changes to the receipt, the lockfile diff, as a security review tool.

What's Actually Happening.

Manifest ranges vs resolved versions.

Every major package ecosystem has a manifest file, package.json in Node.js, requirements.txt or pyproject.toml in Python, Gemfile in Ruby, go.mod in Go, Cargo.toml in Rust. The manifest records your direct dependencies and, for most ecosystems, a version range rather than an exact pinned version.

Version ranges exist for good reasons. They let you receive bug fixes and security patches without manually editing the manifest every time. A range like in Node.js semver means "any version and." Patch and minor releases flow in automatically within the declared constraint. This is the intended design.

The problem is that "any version satisfying this range" is not the same thing as "this specific, auditable, reproducible version." If you and a teammate run a fresh install from the same manifest two weeks apart, you may resolve to different exact versions. If a registry is compromised between those two installs, you may resolve to a tampered package. The manifest by itself is not a reproducibility mechanism. It is an intent specification.

The lockfile exists specifically to bridge that gap. When you run an install for the first time (or explicitly update dependencies), the package manager resolves every range down to a single exact version, not just your direct dependencies, but every transitive dependency of every direct dependency, and their dependencies, recursively. It writes every resolved version, the exact URL it fetched from, and the cryptographic hash of the downloaded archive to the lockfile. From that point on, installing from the lockfile does not re resolve ranges. It fetches exactly what was recorded, at exactly those versions, and verifies every hash. The resolved tree, not the declared ranges, is what actually runs.

This distinction matters enormously. Your package.json might list fifteen direct dependencies. Your lockfile might record four hundred resolved packages. Those three hundred and eighty five transitive packages are strangers you never explicitly invited, but they run in your process with your secrets in the environment. The lockfile is the only document that makes all of them visible and pinned.

Integrity hashes.

Every entry in a modern lockfile includes an integrity field. In npm ecosystem lockfiles this looks like a string beginning with followed by a long base64 encoded value. Other ecosystems use similar mechanisms, a SHA 256 hash stored alongside each resolved entry. A single entry in looks like this:

The mechanism is straightforward. When the lockfile is first generated, the package manager downloads the archive, computes a hash over its bytes, and stores that hash in the lockfile. On every subsequent install, it re downloads the archive and recomputes the hash. If the two values match, the file is accepted. If they differ by even a single bit, the install fails loudly with an integrity error.

Strict install re fetches and re hashes every locked package, refusing to proceed if the bytes don't match what was recorded.

What does this defend against? It defends against a narrow but important class of attacks:

Registry tampering after publish. If an attacker gains write access to a registry and replaces the bytes of a package at a version that was already published and locked, your next install will fail with an integrity mismatch. Without hashes, the package manager would happily fetch and use the tampered bytes.

Man in the middle substitution. If your traffic to the registry is somehow intercepted and the archive bytes are swapped in transit, the hash will not match and the install will fail.

Accidental corruption. If the registry's storage has a bit flip or silent corruption event, the hash catches it.

What does the integrity hash NOT defend against? This is the more important boundary to understand, because it is where beginners often develop false confidence.

A legitimately published malicious version is correctly hashed. If an attacker compromises a package maintainer's account and publishes a new malicious version, say, the registry stores that version honestly. The hash the lockfile records is the hash of the malicious bytes. When you install, the bytes match the hash, the install succeeds, and the malicious code runs. The hash only guarantees "you got what was recorded," not "what was recorded is safe." A hash is an integrity guarantee, not a safety guarantee.

A new transitive dependency appearing is not caught by existing hashes. If a package you depend on publishes an update that introduces a new transitive dependency you had not previously seen, the lockfile needs to be regenerated to record it. An old lockfile entry simply will not have an entry for the new package.

These limitations are why integrity hashes are the beginning of supply chain defense, not the end. The hash tells you the file you got is the file that was locked. It says nothing about whether the file you locked is the file you should trust. That is what auditing (rung 3), provenance (rung 8), and the rest of this ladder address.

Reproducibility.

The reason you commit the lockfile to version control is reproducibility: every machine that checks out the repository and runs a lockfile respecting install gets an identical resolved tree. Your laptop, your teammate's laptop, and your CI runner all install the exact same versions of the exact same packages, hashed to the exact same values.

Without a committed lockfile, each install re resolves ranges at whatever point in time the install happens. The ranges constrain the result but do not fix it. A package that was at last month might be at today, or at if the maintainer followed semver loosely. "It works on my machine" becomes a real problem when the machine that generated the production build resolved to a different minor version than the machine that ran the tests.

Reproducibility is also what makes the lockfile a meaningful security artifact. If the lockfile is committed and respected, "what ran in production" is answerable: it is the set of resolved versions recorded in the lockfile at the commit that was deployed. If the lockfile is not committed, or is routinely regenerated without review, that question cannot be answered reliably.

There is a practical exception worth noting: library packages (as opposed to deployed applications) often do not commit their lockfiles, because their consumers will resolve the library's dependencies into the consumer's own lockfile. The library's lockfile would only be used when developing and testing the library in isolation. Application packages, anything that actually deploys and runs, should always commit the lockfile.

Strict install: the lockfile only mode.

Most package managers have two distinct install modes that are worth distinguishing clearly.

The loose install mode (commonly the default interactive command, such as plain ) takes the manifest and lockfile together, resolves as needed, and may update the lockfile if it finds that the manifest has changed or that the lockfile is out of sync with the current state of the registry. It is designed for convenience during development.

The strict install mode (npm calls this, Yarn calls it, many others have equivalent flags) refuses to touch the lockfile. It reads the lockfile as authoritative, installs exactly what is recorded, and fails immediately if it detects any disagreement between the manifest and the lockfile, for example, if someone edited package.json to add a dependency but forgot to regenerate the lockfile. The strict mode does not silently fix the disagreement; it errors out and tells you the state is inconsistent.

The strict mode is the right default for CI environments and production builds. Here is why: a loose install in CI means that every build potentially resolves to a slightly different tree depending on what was published to the registry between builds. It undermines the reproducibility that the lockfile was designed to provide. It also creates a situation where a supply chain attacker who publishes a new version within your range window can cause it to be automatically installed on your next CI run, with no human having reviewed the change.

Strict install closes that window. The only way the installed tree changes is if a human explicitly updates the lockfile and commits the result. That update becomes reviewable.

The tradeoff is that strict install requires you to actively maintain the lockfile. If you add a new dependency to the manifest and push without regenerating the lockfile, CI will fail. This is intentional friction, it forces the explicit, reviewable step. It feels like overhead until you realize it is a gate.

The lockfile diff: your sharpest review tool.

Here is a shift in perspective that makes a large difference in practice: the lockfile diff, the changes to the lockfile recorded in a pull request or commit, is a security relevant document, not boilerplate noise to be skimmed or ignored.

When a developer opens a PR that says "bump axios from to," the manifest diff is one line. But the lockfile diff might be dozens or hundreds of lines. What does that additional surface area contain? It contains every transitive dependency that changed as a result of that manifest bump: new packages that were added, packages that were removed, packages whose versions shifted. If depends on a new version of a cryptography helper that did not, that change appears in the lockfile diff, nowhere else.

Reading a lockfile diff well is a learnable skill. The things you are looking for:

Version bumps on existing packages. Is the version movement in the direction you expected? If you bumped a minor version of a direct dependency, did transitive dependencies also move minor or patch? An unexpected major version bump on a transitive dependency is worth investigating.

New packages appearing for the first time. This is the highest signal event. A new package name appearing in the lockfile diff means something in your tree now depends on code that was not there before. It deserves at least a quick look: what is this package? Who maintains it? How many dependents does it have? Is the name suspicious (a typo of a known package, an unusual hyphenation, an unexpected namespace)?

Packages disappearing entirely. This is generally lower risk but worth noticing. If a dependency was consolidated or replaced, understanding why is reasonable.

Hash changes without version changes. This is rare in practice but the most alarming signal: a package whose version did not change but whose integrity hash did. Under normal circumstances this should not happen, a given version at a given registry URL should always hash to the same value. A hash change with no version change means the bytes at that URL changed, which should not be possible on a content addressed registry and indicates something unexpected happened. Treat this as a security incident until proven otherwise.

Most code review tooling collapses lockfile diffs by default precisely because they can be large. Reviewers learn to skip them. This is a practiced habit that supply chain attackers rely on. The lockfile diff is where new attack surface materializes, and it is systematically under reviewed.

The Workflow (copy this).

Follow this sequence on any real repository to produce the lesson artifact.

Step 1: Start from a clean state.
Make sure your working tree is clean and your existing lockfile is committed. Run the strict install to verify the current lockfile is consistent with the manifest.

If strict install passes, you are in a reproducible, verified state.

Step 2: Make a deliberate manifest change.
Open your manifest file (package.json, pyproject.toml, Cargo.toml, etc.) and bump a direct dependency to a newer version within its declared range, or change the range constraint. Make this a real change to a real package, not a fictional one.

Step 3: Regenerate the lockfile.
Run the package manager's standard update command, not the strict one. This lets it re resolve the new constraint and rewrite the lockfile.

Step 4: Capture the diff.
Before staging anything, capture the raw lockfile diff.

Open in your editor. Read it in full, not skimming.

Step 5: Run the strict install from the new lockfile.
Confirm that the new lockfile is internally consistent.

This should now succeed. If it fails, the lockfile was not correctly regenerated.

Step 6: Deliberately introduce a drift scenario.
Now edit the manifest to add or change a dependency, but do NOT regenerate the lockfile. Run strict install again.

Observe the failure. Read the error message. This is what CI sees when someone pushes a manifest change without updating the lockfile.

Step 7: Restore and write your explanation.
Revert the drift scenario. In a text file, write your explanation covering the three required questions (see artifact section below).

Produce the Artifact.

Your deliverable is two parts: the captured lockfile diff from step 4, and a written explanation covering the three required questions. The checklist below guides what to look for in the diff and structures the explanation.

A complete artifact is: the raw diff file, the filled checklist, and honest answers to the three questions in your own words. If you cannot answer Q1 through Q3 without looking at the lesson, re read the relevant sections and try again. The point is not to quote the lesson back; it is to demonstrate that the understanding is yours.

Pitfalls.

Pitfall 1: Not committing the lockfile at all.
The tell: the repository has a manifest but no lockfile, or the lockfile is listed in. Every install re resolves from scratch. Teammates and CI run different exact versions with no way to detect or audit the drift. The tamper detection property of hashes is effectively nullified because each install re establishes a new baseline.
Fix: commit the lockfile alongside the manifest. If it is currently gitignored, remove it from, regenerate a clean lockfile, review the diff to understand what was previously untracked, and commit. For libraries, this is a judgment call; for deployed applications, it is non negotiable.

Pitfall 2: Using a loose install in CI.
The tell: your CI pipeline runs (or the equivalent) rather than. Each build potentially installs a slightly different tree depending on what was published since the last run. A new minor or patch version of a transitive dependency can silently appear in production without anyone reviewing it.
Fix: replace the install command in every CI job with the strict equivalent. Make the CI job fail loudly if the lockfile is out of sync with the manifest. This turns lockfile drift into a build failure, which forces the explicit update and review step before anything new reaches production.

Pitfall 3: Ignoring lockfile diffs in pull request review.
The tell: reviewers look at the manifest change (one line) and either collapse the lockfile diff or add an approving comment without reading it. The phrase "it's just the lockfile" is the tell.
Fix: establish a team norm that lockfile diffs are reviewed, not skimmed. The checklist in this lesson is a starting point. Focus on new packages appearing, unexpected version movements, and hash anomalies. It takes minutes and closes a gap that attackers specifically rely on.

Pitfall 4: Assuming the hash vouches for safety rather than just integrity.
The tell: a developer says "the lockfile passed CI, so the packages are safe" or treats an integrity clean install as a security clearance. This conflates "I got what was recorded" with "what was recorded is trustworthy."
Fix: be precise in your language and mental model. The hash guarantees you got the bytes that were locked. It says nothing about whether those bytes contain malicious behavior. Safety requires auditing against known advisories (rung 3), reviewing new transitive additions (the lockfile diff), and eventually provenance verification (rung 8).

Pitfall 5: Hand editing the lockfile.
The tell: a developer edits the lockfile directly, changing a version number, removing an entry, to "fix" a problem without regenerating through the package manager. The lockfile's internal consistency invariants (cross references between entries, computed hashes matching the stored hash) are fragile; manual edits routinely produce a broken state that causes confusing failures later.
Fix: never hand edit the lockfile. If a package needs to change, make the change in the manifest and let the package manager regenerate the lockfile. If the lockfile has become corrupted or wildly out of date, delete it and regenerate from scratch, then review the resulting diff before committing.

Pitfall 6: Treating lockfile regeneration as a formality during dependency updates.
The tell: an automated dependency update PR comes in, the lockfile diff is large, and the reviewer merges it quickly because "Dependabot generated it, it must be fine." Automated tooling is generally trustworthy, but it is not omniscient, it can pull in new transitive packages it was not specifically tasked to evaluate.
Fix: even for automated update PRs, spend two minutes on the lockfile diff. Look specifically for new package names appearing for the first time. Automated tools like Dependabot and Renovate update what they were configured to update; they do not audit the new transitive graph those updates bring in.

Terms Used.
Manifest: The project level file that declares direct dependencies and their version constraints (e.g., package.json, pyproject.toml, Cargo.toml). Records intent, not resolution.
Version range: A constraint expression in the manifest that permits any resolved version within a specified boundary. Examples: (compatible minor/patch), (compatible patch only). Designed to allow automatic receipt of compatible updates.
Resolved version: The single exact version a package manager selects to satisfy a version range during dependency resolution. Written to the lockfile; not variable across installs that use the lockfile.
Lockfile: A machine generated file that records the complete resolved dependency tree, every package, its exact version, its fetch URL, and its integrity hash. Created and maintained by the package manager; not written by hand. Examples, yarn.lock, Cargo.lock, poetry.lock.
Integrity hash: A cryptographic hash (typically SHA 512 or SHA 256) of a package archive's bytes, stored in the lockfile. Recomputed on every install and compared to the stored value; mismatch causes install failure. Guarantees you received the bytes that were locked, not that those bytes are safe.
Transitive dependency: A package your code does not directly import, but which is required by one of your direct dependencies (or by their dependencies, recursively). The full resolved tree is almost always dominated by transitive dependencies.
Dependency tree: The complete graph of all packages, direct and transitive, resolved to run a project. Visible in full only in the lockfile; the manifest shows only the top level.
Reproducible build: A build process that, given the same source inputs, always produces the same output. Committing and respecting the lockfile is a prerequisite for reproducible dependency resolution.
Strict install (lockfile only install): A package manager mode that installs exactly what the lockfile records, refuses to mutate the lockfile, and fails on any manifest/lockfile disagreement. The correct default for CI environments. Known variants.
Lockfile diff: The set of changes to the lockfile between two commits or in a pull request. Shows version movements, new packages entering the tree, and hash changes. A security relevant artifact that deserves explicit review.
Package registry: A hosted repository of published packages that the package manager fetches from during installation. Examples: npm (npmjs.com), PyPI, crates.io, RubyGems.
Semantic versioning (semver): A versioning convention using three numbers (MAJOR.MINOR.PATCH) with defined semantics: MAJOR for breaking changes, MINOR for backward compatible features, PATCH for backward compatible bug fixes. Package managers use semver to interpret range constraints.
Supply chain attack: An attack that targets the tooling, dependencies, or infrastructure used to build or distribute software rather than the software itself. Supply chain attacks reach victims through packages they already trust.
CI/CD pipeline: Continuous integration and continuous delivery infrastructure, automated systems that build, test, and deploy code on every push. A prime target for supply chain attacks because CI has broad access to secrets, signing keys, and deployment infrastructure.

Going Deeper.

Read:
The npm documentation on and explains the format and the strict/loose distinction in detail. The lockfile format documentation for your ecosystem of choice (Cargo, pip tools, Poetry, Bundler) is worth reading at least once to understand what each field means.
The Node.js security working group's advisories and post mortems on lockfile related incidents (published periodically on the Node.js blog) provide concrete examples of what lockfile drift and missing lockfile commits have cost real projects.

Practice:
Find an open source repository you contribute to or maintain. Check whether its lockfile is committed. Run a strict install. Deliberately introduce a manifest change without regenerating the lockfile, observe the failure, then fix it properly.
On a personal or side project, run a dependency update on one package, capture the lockfile diff, and work through the checklist in this lesson. Time yourself. Notice which parts take the longest and why.
Read the lockfile diff of the last three merged PRs on a project you have access to. Were there any new packages appearing for the first time? Were those packages reviewed?

Bridge to Rung 3:
The strict install and the lockfile diff review tell you what changed and that the bytes you got match what was locked. They do not tell you whether what was locked is known to have security vulnerabilities. That is the job of a vulnerability audit: matching your locked versions against a database of published security advisories to find packages where a known exploit exists. Rung 3 teaches you how to run those audits, how to read their output, and, critically, how to triage findings by severity and reachability so that a long list of flagged packages does not become an excuse to do nothing. The lockfile you practiced reading in this lesson is the exact input an audit tool consumes.


Part 7. Auditing Known Vulnerabilities.

Rung 3, Auditing Known Vulnerabilities: Advisories, Severity, and Triage.
The audit tool tells you what's known bad: it cannot tell you what matters, that judgment is yours, and it is the entire skill.

Tier: Novice Lesson handle: A triage table for a real project's audit findings: identifier, affected/fixed versions, reachability judgment, and a decision per finding, plus one finding deliberately deprioritized with a defensible written rationale.

Intuition.

Imagine you own a ten year old car. One morning you find a recall notice in the mail. It says: "Vehicles with VINs in the range X, Y, manufactured between these dates, containing brake assist module part number Z 7741, may experience hydraulic failure under sustained high speed braking on wet roads."

Your first instinct is alarm. Then you read it more carefully.

Does your car have that part number? You check the service history, your trim level shipped with a different module entirely. The recall does not apply. You file the letter and move on.

But your neighbor has the same make and model, same year, and his VIN falls inside the range. He has the part. He also happens to drive the highway every morning in Pacific Northwest rain. For him the recall is urgent. He books the dealer immediately.

A third neighbor has the part and the VIN, but she lives in Phoenix and uses the car only on dry suburban streets at low speeds. The failure mode requires sustained highway braking on wet pavement. Her risk is real but small. She might reasonably schedule the fix at her next oil change rather than clearing her week.

A vulnerability advisory works exactly this way. It is a structured claim that a particular software component, across a particular version range, contains a flaw that can be exploited under a particular set of conditions. The advisory database is the recall registry. Your lockfile is your VIN. The audit tool is the automated lookup that says "you have a match." But the advisory's severity rating is not a verdict about your situation, it is a population level claim about how bad the flaw is in the worst case deployment. Your deployment may not be the worst case. Or it may be worse than the average case. Only you can know, because only you know whether your car has that part and whether you drive those roads.

This is the entire lesson: learn to run the lookup, read the advisory carefully, and judge how much of it actually applies to you, without either dismissing everything or treating every finding as a five alarm fire.

What's actually happening.

The advisory database and the audit tool.

When you run an audit, or when Dependabot opens a PR, the tool is performing a lookup. It takes every package at its resolved version from your lockfile, sends those package name plus version pairs to a database of known security advisories, and returns every advisory that covers any of your versions.

The databases that back these tools are aggregations. The two most important identifiers you will see are CVE (Common Vulnerabilities and Exposures) and GHSA (GitHub Security Advisory). A CVE is a globally unique identifier assigned by the CVE Program, typically after public disclosure. A GHSA is GitHub's own namespace; GitHub often publishes advisories before a CVE is assigned, or for ecosystems where CVE coverage is sparse. Both point to the same underlying facts: a description of the flaw, the version range it affects, and, when available, the version in which it was fixed.

The tools differ in where they look and how they expose results:
queries the npm security registry directly, which mirrors the GitHub Advisory Database for the npm ecosystem. It is built into the npm CLI, so it runs automatically on by default.
queries the OSV database and the Python Package Index's advisory feed for PyPI packages.
is a cross ecosystem scanner that queries the OSV (Open Source Vulnerabilities) database, which aggregates advisories from GitHub, PyPI, RubyGems, Go, Maven, crates.io, and others. It can scan lockfiles, container images, and directory trees.
Dependabot is GitHub's automated service; it reads your manifest and lockfile, detects advisories, and opens pull requests proposing version bumps. Renovate is a similar tool with more configuration surface.

All of them are doing the same underlying thing: resolving your dependency tree, then checking versions against a database. The quality of the result is bounded by the quality of the database and the completeness of your lockfile. If your lockfile is absent or stale, the audit degrades gracefully toward uselessness.

Anatomy of an advisory.

Every advisory has the same structure, even if different databases present it with different formatting. Understanding the anatomy is essential because it tells you exactly what the advisory is and is not claiming.

Affected version range. The advisory specifies the versions of the package that contain the flaw. This is almost always expressed as a range: "all versions before 2.3.1" or "versions from 1.4.0 through 1.6.2, not including 1.6.3." The range is written from the perspective of the package's semver history. Your job is to check whether your resolved version falls inside that range.

Fixed version. If the maintainers have released a patched version, the advisory will list it. Sometimes there is no fixed version yet, the vulnerability is disclosed but the patch has not shipped, or the package is unmaintained. That situation requires a different response than a simple bump.

CVE / GHSA identifier. The unique key that lets you look up more information. If the audit output only shows you a brief description, you can take this identifier, paste it into the National Vulnerability Database (NVD) or the GitHub Advisory Database, and read the full disclosure: proof of concept code, researcher writeup, vendor response, CWE classification (Common Weakness Enumeration, the category of flaw, like "improper input validation" or "path traversal").

Stripped down, that's what an audit tool's finding actually is, a structured record matching these fields against your lockfile:

Severity rating. This is where most of the misunderstanding lives. Severity is expressed as a label, Critical, High, Moderate, Low, and is almost always backed by a CVSS score (Common Vulnerability Scoring System). CVSS is a formula that takes several axes into account: how difficult is the vulnerability to exploit, does it require authentication, does it require user interaction, what is the impact on confidentiality / integrity / availability, can it be exploited remotely. The score is calculated assuming a generic worst case deployment.

The severity label is a claim about the flaw in isolation. It is not a claim about your application. A "Critical" CVSS rating means: in the worst case scenario for this class of vulnerability, the impact is devastating. It does not mean your application is devastated. That judgment requires the second axis.

Severity vs. reachability: the two axis triage.

Every finding you encounter can be placed on a two axis grid.

The first axis is severity, the population level claim from the advisory. High means the flaw is serious in bad deployments. Low means even in bad deployments the impact is limited.

The second axis is reachability, whether your application actually exercises the vulnerable code path in a way that an attacker can influence. This requires you to answer a chain of questions:
Is the vulnerable package a direct dependency, or transitive? If it is three layers deep in the dependency tree, your application almost certainly does not call the vulnerable function directly. Something else does. Does that something else expose the vulnerability to external input?
Do you call the specific function, class, or code path that the advisory describes? Many advisories are very precise. "The parseUrl function in versions before X fails to sanitize the protocol field", do you call parseUrl? If the library has twenty functions and you use one of them, the other nineteen's flaws may not touch you.
Is the input to that code path attacker influenced? A remote code execution vulnerability in a function that only ever receives hardcoded configuration strings from your own codebase is not a practical RCE in your deployment. A path traversal vulnerability in a function that receives filenames from HTTP query parameters is extremely relevant.
Is the vulnerable package actually reachable in your production build? Some packages are dev only or test only. A vulnerability in a code formatter used only during development does not expose your production server.

The combination of these two axes produces four zones:
High severity + high reachability: Act immediately. This is the real fire.
High severity + low reachability: Prioritize soon, but not at the cost of breaking everything today. Track it. Plan the fix.
Low severity + high reachability: Often underrated by teams. If the flaw is consistently reachable with attacker input, "Low" severity can still mean real exposure. Treat it seriously.
Low severity + low reachability: Deprioritize. Schedule it into normal maintenance. Document why you are waiting.

The most dangerous failure mode in auditing is treating the severity axis as the only axis. Teams that do this become either paralyzed, everything Critical is an emergency, findings pile up faster than capacity, or cynical, "another audit failure, close it." Both outcomes make you less secure than a team that triages honestly and acts on genuine exposure.

The fix: version bumps and the gaps.

In the majority of cases, the fix for an advisory is a version bump. The advisory will tell you the fixed version; your job is to update your lockfile to resolve to that version or later.

For a direct dependency, this is straightforward: change the version constraint in your manifest, run your package manager's install/lock command, and the lockfile updates. Your tests should confirm the upgrade does not break anything.

For a transitive dependency, a dependency of a dependency, the process is more indirect. You cannot directly change what version a transitive package resolves to without either:
Upgrading the direct dependency that pulls in the transitive one, hoping it has updated its own dependency requirements to exclude the vulnerable range, or
Using an override or resolution mechanism (called overrides in npm, resolutions in Yarn, in Gradle) to force the entire tree to use a specific version of the transitive package regardless of what upstream packages request. This is a blunt instrument: it bypasses the upstream package's expressed version requirements, which can introduce incompatibilities. Use it with care and regression test thoroughly.

Sometimes no fix exists yet. The advisory has been published but the maintainer has not released a patch, the package may be abandoned, or the fix may be in progress. In this case your options are:
Mitigate at the application layer. If the vulnerability is in an input handling function, you can sanitize inputs before passing them to the vulnerable code, reducing the attack surface without changing the package version.
Replace the package. If no patch is forthcoming and the flaw is significant, a well maintained alternative may exist.
Accept the risk with documentation. If the vulnerability is low reachability in your context and there is genuinely no fix, document it in your triage table with the reasoning. This is not ignoring the problem, it is making a deliberate, traceable decision. Revisit it when a fix ships.

A clean audit is a snapshot, not a promise.

This point is easy to overlook and important enough to state plainly: passing an audit today does not mean you will pass one tomorrow.

Vulnerability research is continuous. New advisories are published daily. A package that had no known vulnerabilities yesterday may have one disclosed this morning. Attackers often race to exploit a window between public disclosure and patch adoption, particularly for high severity findings in widely used packages.

This means two things for how you organize your process:

Audit in CI. Every pull request, every merge to main should run the audit tool and fail the build (or at minimum alert) if new findings appear above your severity threshold. Auditing only on release, or only when someone remembers, is equivalent to checking the recall list once a year and assuming nothing new came out.

Subscribe to alerts. Dependabot, GitHub's security alerts feature, and OSV's notification feeds can push alerts to your repository or communication channels when new advisories are published that affect your current lockfile. These fill the gap between CI runs on active code and your dormant or release frozen codebases.

The mental model you want: the audit is a continuous background process, not a checkbox on a release checklist. Today's clean scan is a useful data point. It expires.

The workflow (copy this).

Follow these steps each time you work through an audit, whether it was triggered by a CI failure, a Dependabot alert, or a scheduled review.

Step 1: Run the audit and capture the output.
Run the appropriate tool for your ecosystem, or open the Dependabot alert list in your repository. Capture the full machine readable output if possible, you will refer back to it.

Step 2: List every finding with its identifier.
Pull out each distinct advisory identifier (CVE or GHSA), the package name, your current resolved version, and the fixed version. Do not start triaging yet, get everything on the table first. If an advisory affects multiple packages or multiple versions of the same package, list each as a separate row.

Step 3: For each finding, read the full advisory.
Do not rely solely on the audit tool's one line summary. Look up the identifier in the GitHub Advisory Database or NVD. Read the description: what is the actual flaw? What does an attacker need to do to exploit it? What is the impact? Note the CVSS score and its subscores.

Step 4: Judge reachability.
For each finding, answer the reachability questions: Is the vulnerable package direct or transitive? Do you call the specific vulnerable code? Is the input path attacker controlled in your deployment? Is this package present in production or dev/test only? Write a one sentence reachability assessment in plain language. "We use this package only in our test suite." "We call the HTTP parser function on every request from anonymous users." "This is a transitive dependency of our linter; it never runs in production."

Step 5: Assign a decision.
Based on severity and reachability together, assign one of four decisions:
Fix now, High/Critical severity AND meaningful reachability. Block the release or create an urgent task.
Fix soon, High/Critical severity but low reachability, OR moderate severity with meaningful reachability. Schedule within the current sprint or release cycle.
Fix at next update, Low severity, low reachability. Roll into your normal dependency maintenance cadence.
Accept / monitor, No fix exists, reachability is low, risk is understood and documented. Set a reminder to re check when a fix ships.

Step 6: Execute the fixes you've prioritized.
For "fix now" and "fix soon" items: bump the version in your manifest, run the lock command, run your full test suite. If a transitive package has no direct upgrade path, apply an override and test. If no fix exists, implement the application layer mitigation if one is practical.

Step 7: Record everything in the triage table.
Document your reasoning. The triage table is not bureaucracy, it is the institutional memory that lets the next person (or future you) understand why a finding is open, why one was closed without fixing the package, and when decisions were made. It also demonstrates due diligence if a vulnerability is later exploited and the question is "did you know about this?"

Step 8: Add the audit to CI and configure alerts.
If it is not already there, add the audit tool to your CI pipeline. Configure it to fail on findings above your chosen severity threshold (typically "High" or "Critical"). Enable repository security alerts so new advisories surface automatically between CI runs.

Produce the artifact.

Copy this triage table template into your repository (a file is a good home) and fill it in from a real audit run.

The deliberately deprioritized entry is the most important part of the artifact. It forces you to articulate your reasoning in writing. If you cannot write a defensible rationale, that is a signal the deprioritization is not actually defensible.

Pitfalls.

Pitfall 1: Treating every finding as a fire
The tell: your team's first response to output with twenty findings is a scramble to fix all of them this afternoon, blocking the release, causing a breaking change from a hasty transitive override, and burning out the on call engineer.
Fix: Do the two axis triage before touching anything. Most findings in mature projects are low reachability transitive dependencies with moderate severity. Fix the real fires. Schedule the rest. A triaged backlog is not negligence, it is operational sanity.

Pitfall 2: Treating a passed audit as a durable guarantee
The tell: the team runs the audit once before a major release, sees a clean result, and then does not run it again for three months. A critical advisory for a package you use is published six days after the release. Nobody knows.
Fix: Audit in CI on every build. Enable advisory alerts (Dependabot, OSV notifications) so new disclosures surface immediately, even for a codebase that is not actively being developed.

Pitfall 3: Bumping blindly without tests
The tell: a developer sees a High finding, bumps the dependency immediately, pushes without running tests, and the version bump introduced a breaking API change that takes down a production endpoint two hours later.
Fix: Every dependency upgrade, even a patch bump triggered by a security advisory, must run through your full test suite before merging. Security fixes sometimes contain incidental behavior changes. Treat the version bump like any other dependency update: test it.

Pitfall 4: Ignoring transitive findings entirely
The tell: the team has a policy of "we only care about direct dependencies" and systematically closes all transitive findings without evaluation. Eventually a critical transitive package is exploitable through the direct dependency that wraps it.
Fix: Transitive findings warrant a reachability assessment, not automatic dismissal. Many transitive findings are genuinely low risk. But the assessment must be made explicitly, not assumed. The reachability question applies just as much to transitive packages as direct ones, it just takes a bit more digging to answer.

Pitfall 5: Over trusting the severity label without reachability context
The tell: the team auto closes all "Low" findings without reading them, or auto blocks on all "Critical" findings without considering reachability. Both policies misfire. A consistently reachable Low can matter; an unreachable Critical may not need emergency treatment.
Fix: Severity is one axis. It informs priority but does not substitute for the reachability question. Read every advisory. Two minutes of reading prevents both the unnecessary emergency and the missed real exposure.

Pitfall 6: No documented rationale for accepted findings
The tell: the triage table exists but the "Notes" column for accepted/deprioritized items says only "low risk" or is blank. Six months later, a new engineer sees the open finding and has no idea whether it was evaluated carefully or accidentally overlooked. The finding gets re evaluated from scratch, or worse, assumed safe without re evaluation.
Fix: Write the rationale in full sentences. Describe the specific condition under which you judged the finding to be low priority. Note what would change your decision. Sign it with a date. The triage table is a living document, not a status board.

Terms used.
Vulnerability audit, A process that compares the packages in your lockfile against a database of known security advisories and reports every match. The audit tells you what is known bad at the version you have resolved; it does not tell you whether you are exploitable.
Security advisory, A structured disclosure describing a vulnerability in a specific package across a specific version range. Includes the affected range, fixed version (if available), severity rating, and a description of the flaw.
CVE (Common Vulnerabilities and Exposures), A globally unique identifier for a publicly disclosed vulnerability, assigned by the CVE Program. Serves as a stable reference key across databases, tools, and discussions.
GHSA (GitHub Security Advisory), GitHub's own advisory identifier namespace. GitHub often publishes advisories before a CVE is assigned. GHSA identifiers are queryable in the GitHub Advisory Database.
Severity, A label (Critical, High, Moderate, Low) backed by a CVSS score, expressing how serious the vulnerability is in a worst case deployment. Severity is a population level claim about the flaw, not a verdict about your application.
Reachability, Whether your application actually exercises the vulnerable code path in a way that attacker controlled input can reach. The second and essential axis of triage; cannot be determined by the advisory database, only by you.
Triage, The process of evaluating audit findings by severity and reachability together, assigning a priority and decision to each, and documenting the reasoning. The core skill of this lesson.
Direct dependency, A package explicitly declared in your manifest that your own code imports. You control this dependency's version constraint directly.
Transitive dependency, A package that your dependencies (or their dependencies) require, not one you declared yourself. It appears in your lockfile but not your manifest. You do not control its version constraint directly.
Dependency tree, The full graph of all packages, direct and transitive, that are resolved and installed for your project. The audit must cover the full tree, not just declared dependencies.
Lockfile, A file generated by your package manager that records the exact resolved version and integrity hash of every package in the dependency tree. The audit tool reads this to know what versions you actually have.
Resolved version, The specific version of a package that the package manager selected and installed, as recorded in the lockfile. This is what the audit checks against advisory ranges.
osv scanner, An open source, cross ecosystem vulnerability scanner from Google that queries the OSV database. Can scan lockfiles from multiple package managers in one run.
Dependabot, GitHub's automated dependency update service. Reads your manifest and lockfile, detects advisories, and opens pull requests proposing version bumps.
Renovate, An open source automated dependency update tool with more configuration surface than Dependabot. Can be self hosted or used as a cloud service.
CI/CD pipeline, Automated infrastructure that runs builds, tests, and checks on code changes. Audit tools should run here so every change is checked against current advisories.

Going deeper.

Read:
The GitHub Advisory Database (ghsa.github.com), browse advisories by ecosystem to develop intuition for what real disclosures look like.
The OSV schema documentation (osv.dev/docs), understanding the data model helps you read advisory output from any tool, since they all converge on the same fields.
CVSS v3.1 specification, the "Base Metrics" section alone is enough to understand why the same score can mean very different things in different deployment contexts.
The "exploitability" subscores in CVSS: Attack Vector, Attack Complexity, Privileges Required, User Interaction. These four fields are the reachability signal baked into the score, read them to calibrate whether the worst case applies to your deployment.

Practice:
Run, or against a real project you own (or any popular open source project you can clone). Generate the full finding list. Fill in the triage table for the top five findings. For each one, look up the full advisory and write a one sentence reachability assessment.
Find a finding that is marked High or Critical severity but is a dev only or transitive only dependency. Write the full deprioritization rationale as if you were defending it to a security team. This is harder than it sounds, the rigor of having to explain it is the exercise.

Bridge to Rung 4, Pinning and Controlled Updates:
This lesson focused on responding to known vulnerabilities at a point in time. Rung 4 addresses the systemic question: how do you own the process of when and how dependencies change? An audit finds what is currently bad; pinning and controlled updates determine how quickly you can act on it and how confident you can be that a bump is safe. The same triage judgment you practiced here feeds directly into the update policy decisions you will make in the next rung, particularly the tension between staying current (which reduces advisory exposure) and controlling change (which reduces regression risk). The eager vs lazy update spectrum, with tests gating merges, is the structural answer to the snapshot problem you encountered at the end of this lesson.


Part 8. Pinning And Controlled Updates.

Rung 4, Pinning and Controlled Updates: Owning When Your Dependencies Change.
The question isn't whether your dependencies change, it's whether YOU decide when.

Tier: Novice Lesson handle: An automated update tool config (Dependabot or Renovate) plus a one paragraph written update policy covering eager vs lazy stance, test gating, and the procedure for a security update that requires a major version jump.

Intuition.

Picture the water supply to your kitchen. You need fresh water constantly, you can't survive on a static cistern forever, but you also don't want a fire hose going full blast into the sink while you're trying to work.

Dependency updates are exactly that tap.

When the tap is cranked open all the way, eager mode, updates flow in continuously. Tiny drips arrive every few days. Each drip is small, easy to inspect, easy to turn off if it tastes wrong. You're always close to the current version, which means you're always close to the latest security patches. The downside is that the drip never stops. Someone has to watch it.

When the tap is shut off, lazy mode, it's quiet. No interruptions, no PRs to review, no tests breaking on a Tuesday afternoon. Then one day the pressure builds up and you're forced to open it: a critical vulnerability forces you off your frozen version. Except now, instead of one small drip, it's a year of accumulated water pressure releasing at once. You're not updating one version; you're jumping three majors, absorbing hundreds of breaking changes, and doing it urgently because you're already exposed.

Neither extreme is the right setting. This lesson is about finding your tap position deliberately, rather than discovering it by accident.

What's actually happening.

Pinning: exact vs range, manifest vs lockfile.

A manifest, package.json, requirements.txt, Gemfile, go.mod, Cargo.toml, is where you declare intent. You say "I need lodash at version 4 or higher" using a version range like or. That range is a promise to your future self: "any version in here should work." You are not saying you want to run specifically; you're saying the minimum acceptable bar.

An exact pin in the manifest locks even that declaration: (Python style) or (npm without a caret). No range, no wiggle room, only this exact version is acceptable.

The lockfile, yarn.lock, Pipfile.lock, Gemfile.lock, go.sum, Cargo.lock, does something different. It records the resolved version and an integrity hash for every package in the entire dependency tree, including all transitive dependencies (the dependencies of your dependencies, and theirs, all the way down). It doesn't matter whether your manifest uses a range or an exact pin: the lockfile pins the whole tree exactly, because it records what was actually resolved the last time someone ran the install.

This distinction matters for understanding what "pinning" actually protects you from:
Manifest ranges let (without a lockfile) resolve to any compatible version. If you run on a fresh machine with no lockfile and a new patch was released overnight, you get the new patch. Sometimes that's fine. Sometimes it's a supply chain attack.
The lockfile is your real defense against drift. It means (or, or ) gives you exactly what was locked, hashes and all, regardless of what landed on the registry since you last committed the lockfile.

So when people say "pin your dependencies," they mostly mean: commit and honor your lockfile. Exact pins in the manifest are an additional layer of defense for some ecosystems, but the lockfile is doing the structural work.

The real lever, then, is not whether to pin, you're always pinned via the lockfile, but how and when you choose to advance that pin. That's the update problem.

Automated updates: Dependabot and Renovate.

The pre lockfile era's answer to updates was manual: a developer would occasionally run, see a list, update things, and hope. This is the lazy tap in practice, and it tends toward freezing because the work is invisible and the cost of doing it is paid entirely by whoever notices first.

The modern answer is a bot that opens pull requests (PRs) for you. The two dominant tools are Dependabot (built into GitHub) and Renovate (open source, runs on GitHub/GitLab/Bitbucket/self hosted). Both work roughly the same way:
On a schedule you configure, they scan your manifests and lockfile.
For any dependency where a newer version exists (or where a vulnerability advisory flags the current version), they open a PR updating that specific dependency in the lockfile (and optionally the manifest version range).
Your CI runs tests on that PR branch.
If tests pass and someone approves, the PR merges, your lockfile advances, and you're done.

The value isn't that the bot is smart, it isn't. The value is that the work is now visible and actionable. Instead of "we should update things sometime," you have a PR queue with a merge button.

Grouping is the knob that controls how many PRs you get. Without grouping, each dependency gets its own PR: if you have 80 dependencies and 15 have updates this week, you get 15 PRs. That's noise. Grouping lets you say "all my ESLint plugins update together" or "all patch level updates to non framework packages merge as one PR." The tradeoff: larger grouped PRs are harder to attribute if a test breaks, but they dramatically reduce review fatigue.

Scheduling controls when the PRs appear. If your tool runs continuously and you have a large dependency tree, you can come in on a Monday morning to thirty open PRs. Most teams set a schedule like "open PRs on Tuesdays" or "batch everything into one weekly digest." This is not about security, a critical vulnerability doesn't care what day it is, but about keeping the update workflow sustainable.

Tests as the gate is the only real quality bar the automated flow has. The bot cannot know whether breaks your auth token handling; your integration tests either catch it or they don't. This is why supply chain security and test quality are inextricably linked. A codebase with no meaningful test coverage cannot safely automate updates, and the answer to that is not to disable automation, it's to write tests.

The eager vs lazy spectrum.

Between "update everything instantly" and "never update anything," there's a spectrum. Most teams land somewhere in the middle, but the forces pushing you toward each end are worth naming explicitly.

Forces toward eager (frequent, small updates):
Each individual PR is a small diff. Small diffs are easy to review. Easy to revert.
You're never far from the current version, so the distance to any security fix is short.
You discover breaking changes early, on one dependency at a time, with clear attribution.
The upgrade cost is paid incrementally rather than in a crisis.

Forces toward lazy (infrequent, batched updates):
Fewer PRs means less interruption, less CI compute, less cognitive load.
Some libraries release frequently with minor churn; not every patch is worth the context switch.
Some teams genuinely cannot review PRs continuously and find the PR backlog more stressful than the frozen state.

The failure mode of lazy is not philosophical, it's operational. When you freeze your dependencies, you accumulate distance. Every month you don't update, you're one month further from the current version of every package you use. When a vulnerability forces you off your frozen versions, and it will, you're not making one change. You're making N changes, where N is everything that changed in the ecosystem since you last updated. That might mean three major versions of React, two breaking changes to your ORM, and a new version of Node that deprecated something you relied on. You're doing all of that while under pressure because your current version is actively vulnerable.

The practical recommendation for most teams: lean eager for patch and minor updates, with grouping to reduce noise; lean careful (explicit review, no auto merge) for major updates and for any dependency that directly handles security sensitive concerns like auth, crypto, or HTTP.

Semver and its violations.

Semantic versioning, semver, is a convention: MAJOR.MINOR.PATCH. A patch increment  signals a backward compatible bug fix. A minor increment  signals new functionality that is backward compatible. A major increment  signals a breaking change.

The promise of semver is that you can safely accept patch and minor upgrades without reading the changelog, because by definition they can't break you.

The reality is that semver is aspirational. Maintainers are human. Breaking changes ship in minor releases regularly, sometimes by accident, sometimes because "breaking" is in the eye of the beholder (is changing an internal implementation detail that some users were depending on a breaking change?). Libraries in fast moving ecosystems often have informal cultures around what constitutes a "real" break. Type definitions change. Undocumented behaviors flip. Environment requirements tighten. A package that now requires Node 20 when it previously ran on Node 16 is a breaking change even if the API signatures are identical.

This is not a reason to distrust semver entirely, it's still a useful signal and most patch updates genuinely are safe. It's a reason to treat passing tests as the real gate, not the version number. The version number tells you what the author intended. Your tests tell you what actually happened.

Security patches are a specific case where the version number almost never tells the whole story. A vulnerability fix might land in a patch release, but the fix itself might have been paired with a subtle API change, a stricter input validation that rejects things you were passing, or a changed default behavior. Always read the changelog for security tagged releases.

The frozen codebase failure: why never updating is itself a security risk.

It's worth being explicit about this because the instinct to "just leave it alone if it's working" is natural and not entirely wrong.

Exact pinning plus a committed lockfile gives you reproducibility. That's real value. But reproducibility is not the same as safety. You can reproduce a known vulnerable build perfectly, and that's not a feature.

When you freeze your dependencies and never update them:
Every vulnerability disclosed in the ecosystem is a permanent exposure until you do eventually move.
You lose the ability to accept security patches quickly. The organization that can go from "critical CVE disclosed" to "patch deployed" in hours is one that has an update workflow. The one that hasn't updated in eighteen months cannot move fast when it matters.
Over time, you accumulate so much distance that any future update becomes a large, risky project. The perceived cost of updating goes up, which makes you less likely to update, which increases the distance further. This is a trap.

The right mental model: dependencies are not a static resource you install once. They're a live surface you maintain. The lockfile pins what's running today; your update workflow determines how that pin moves over time.

The workflow (copy this).

This workflow assumes a JavaScript/npm project with GitHub, but the concepts map directly to any ecosystem.

Step 1: Ensure your lockfile is committed and honored in CI.

Before touching anything else, confirm that your CI install command uses lockfile strict mode. For npm that's, not. For pip, (or a similar hash pinned install). If CI is running a non lockfile install today, fix that first. Everything downstream depends on it.

Step 2: Enable an automated update tool.

For Dependabot, create in your repo. For Renovate, create renovate.json at the root. Start with the minimal config that gets you weekly PRs, you'll tune it in the next steps.

A minimal Dependabot config for npm:

A minimal Renovate config:

Step 3: Run it once (dry run or open PRs on a branch) to see the initial debt.

Your first run will often produce a large batch of PRs, everything that has drifted since you last manually updated. Do not panic. Triage them by severity: security labeled ones first, then majors, then minor/patch as a batch. This is a one time debt payment; steady state will be much quieter.

Step 4: Configure grouping to reduce noise.

In Renovate, the groupName setting batches related packages into one PR. Common useful groups: test tooling (Jest, Vitest, testing library), linting (ESLint and its plugins), framework (React and react dom together), type definitions. In Dependabot, use groups under each ecosystem entry.

Example Renovate grouping:

Step 5: Gate merges on passing tests, never auto merge without them.

In GitHub, configure branch protection on your main branch to require status checks. The update bot's PR will block until CI passes. This is the only automated quality gate the update flow has. If your tests are weak, the gate is weak; address that in parallel.

Step 6: Decide your auto merge policy.

Auto merge, where the bot merges the PR automatically when CI passes, without human review, is appropriate for some categories and dangerous for others. A reasonable policy:
Patch updates for non sensitive packages + passing CI: auto merge is reasonable. The diff is small, the risk is low, the test gate is the safety check.
Minor updates: require human approval before merge. Minor changes can include behavior changes.
Major updates: always require explicit human review and a brief changelog read.
Any package touching auth, crypto, HTTP clients, or secrets management: require human review regardless of update type.
Security labeled PRs: prioritize for review, do not let these age in the backlog. Set a team SLA (e.g., reviewed within 48 hours of opening).

Step 7: Document the policy in one paragraph and put it somewhere your team can find it.

A policy that lives only in one engineer's head is not a policy. Write it down. The artifact for this lesson is that paragraph.

Step 8: Handle the "security fix requires a major jump" case explicitly.

Sometimes a vulnerability patch is only available in a major version you haven't adopted. You have a few options:
Take the major version bump, do the migration work immediately, accept the risk that it brings breaking changes.
Check if a backport exists in the minor version you're on (many maintainers backport security fixes).
If neither is possible and the vulnerability is in a code path you don't exercise, apply a temporary exception with a documented expiry date, not "we'll get to it eventually" but "this exception expires in 30 days."

The wrong answer is to silently note the issue and move on. That's how you end up with undocumented exposure.

Produce the artifact.

The lesson handle is a tool config + written update policy. Here is a template for both, covering the key decisions your policy must address.

Tool config sketch (Renovate).

Update policy paragraph (fill in the blanks).

Pitfalls.

Pitfall 1: Auto merging without tests

The tell: CI passes because the test suite is empty or trivially thin, tests only check that functions exist, not what they do. The bot auto merges a minor update that changed a default timeout from 30 seconds to 0, or flipped an encoding default, and the bug surfaces in production a week later.

Fix: Before enabling auto merge for any category, honestly assess what your tests would catch. An auto merge policy is only as good as the tests behind it. If the answer is "not much," either disable auto merge for that category or invest in test coverage first.

Pitfall 2: The frozen codebase, never updating anything

The tell: Your lockfile has a commit timestamp from eight months ago. Your dependency update tool is disabled or constantly closed without merging. When someone runs an audit, dozens of moderate and high vulnerabilities appear. Engineers say "we'll deal with it in the next sprint" indefinitely.

Fix: Recognize that freezing is not a neutral decision, it's a decision to accept growing exposure over time. Assign a weekly or biweekly timebox for update PR review. If the backlog is overwhelming, run a one time triage session: merge everything security flagged, auto approve passing patches, close or defer anything that requires migration work (but file a ticket).

Pitfall 3: Updating so eagerly that nobody actually reviews anything

The tell: The bot opens PRs every day. Reviewers rubber stamp them to clear the queue. Auto merge is enabled broadly because "we trust CI." A minor update with a subtle behavioral change merges unnoticed and introduces a latent bug that takes weeks to surface.

Fix: Grouping and scheduling exist precisely to keep the volume human manageable. If your team is rubber stamping, the volume is too high. Tune the schedule to weekly and increase the scope of groups. Reserve genuine human attention for the cases that warrant it (major updates, security sensitive packages, auth/crypto dependencies).

Pitfall 4: Treating semver as a guarantee

The tell: "It's just a patch, I don't need to look at it." A update ships with a stricter URL parser that rejects a format your code was relying on. Tests don't cover that path. The PR auto merges. The bug surfaces when a user inputs a URL with an unusual scheme.

Fix: Use semver as a prior, a patch update is probably safe, not as a guarantee. For packages that are high leverage in your application (HTTP clients, auth libraries, parsers, ORMs), even patch updates deserve a glance at the changelog. At minimum, let the test suite speak: if tests pass, that's your real signal.

Pitfall 5: Letting security PRs rot in the backlog

The tell: Dependabot opened a PR three weeks ago flagging a high severity vulnerability in a widely used package. Nobody reviewed it because "it's just a dependency PR." It's now in a queue with twelve other dependency PRs. The CVE is now public and being actively exploited.

Fix: Security flagged PRs are not routine maintenance, they are incident adjacent work. Treat them with a separate SLA. Many teams configure their update tool to open security PRs on a different label or even a separate channel notification to distinguish them from routine update noise. A 48 hour review SLA for high/critical, five day SLA for medium, is a reasonable starting point.

Pitfall 6: No documented procedure for the major version security fix

The tell: A critical vulnerability appears that is only fixed in version 3.x of a library you're running at 1.x. Engineers debate internally for a week about whether to take the migration risk, nobody owns the decision, and the unpatched version keeps running while the discussion continues.

Fix: Write the procedure before you need it. Your update policy should explicitly state: who decides whether to take a major version security bump, what the maximum acceptable delay is, what a time boxed exception requires (written sign off, a ticket, an expiry date), and what the fallback is if migration is impossible in the timeframe. Having this written down converts a crisis discussion into a checklist.

Terms used.
Manifest: The file where you declare your direct dependencies and their acceptable version ranges (package.json, requirements.txt, Gemfile, etc.). It expresses intent, not a resolved state.
Lockfile: The file that records the exact resolved version and integrity hash of every package in the full dependency tree at the time of the last install (, yarn.lock, Pipfile.lock, etc.). The lockfile is what makes builds reproducible and tamper detectable.
Version range: A constraint in your manifest that accepts a set of versions rather than exactly one, using operators like. For example, in npm semver means "any version that is compatible with 4.0.0."
Exact pin: A manifest declaration that accepts only one specific version, no range, no flexibility. More restrictive than a range, but the lockfile pins the whole tree regardless.
Resolved version: The specific version the package manager chose when it satisfied a range. This is what ends up in the lockfile.
Transitive dependency: A package that your direct dependency depends on (and its dependencies, recursively). You didn't choose it; your dependency did. Your lockfile pins all of them.
Dependency tree: The full graph of direct and transitive dependencies that your project requires at runtime. The lockfile is a snapshot of this tree at a resolved moment.
Integrity hash: A cryptographic hash (typically SHA 512) of a package tarball, recorded in the lockfile. Used to verify that what's installed today matches what was locked, detecting registry tampering or corruption.
Reproducible build: A build that produces the same output from the same inputs on any machine, at any time. The lockfile is the main mechanism for dependency reproducibility.
Strict install (lockfile only install): An install mode that only uses what's in the lockfile and fails if anything differs (, ). The opposite of a fresh resolution that might pull newer versions.
Semantic versioning (semver): The convention that version numbers follow MAJOR.MINOR.PATCH with defined compatibility semantics. Patch = backward compatible fix; minor = backward compatible new feature; major = breaking change. A widely followed convention, but not an enforced guarantee.
Dependabot: A GitHub native tool that opens pull requests to update dependencies and flags known vulnerabilities. Configured via.
Renovate: An open source alternative to Dependabot with more extensive grouping, scheduling, and automerge configuration options. Configured via renovate.json.
Pinning: The act of specifying a dependency at a fixed, immovable version rather than a range. In practice, the lockfile provides transitive pinning for the whole tree; "pinning" in a manifest means using exact versions there too.
Eager vs lazy updates: The spectrum between taking every update as soon as it's available (eager) and deferring updates as long as possible (lazy). Eager favors small diffs and staying current; lazy favors quiet but accumulates distance and debt.
Lockfile diff: The change to a lockfile that a dependency update produces. Reviewing the lockfile diff is how you see which transitive dependencies moved, not just the top level package.
CVE: Common Vulnerabilities and Exposures. A standardized identifier for publicly disclosed security vulnerabilities.
Security advisory: A published notice that a specific version (or range of versions) of a package has a known vulnerability. Dependabot and Renovate use advisory databases to flag affected versions in your lockfile.
Triage: The act of assessing security findings or update PRs by severity, reachability, and urgency to decide what to address immediately vs. defer vs. close.

Going deeper.

Read:
The Dependabot documentation on configuration options covers grouping, scheduling, and the security alert vs. version update distinction, these are different PR types with different triggers.
The Renovate documentation's "Configuration Options" reference covers packageRules, automerge, schedule, and groupName in full detail. The preset system ( and its variants) is worth understanding so you know what defaults you're inheriting.
The Keep a Changelog convention (keepachangelog.com) describes how to structure changelogs so that security fixes and breaking changes are identifiable, relevant when you're reviewing a PR for a library you depend on.
The npm documentation on vs explains the behavioral difference at the install step, which is the enforcement point for lockfile integrity.

Practice:
On a real project (or a sandbox repo), enable Dependabot with a weekly schedule. Let it run for one week. Triage the resulting PRs: which are safe to auto merge, which need review, which have security labels? Write the policy paragraph for that project.
Deliberately introduce a broken dependency in a test branch by manually editing the lockfile to an older version of a package, then run your test suite. Did any tests catch the regression? This is a direct measure of how effective your test gate is.
Find a dependency in your project that is several minor versions behind current. Read the changelog for the gap. How many of the changes would your test suite have caught? How many are behavioral changes that only an integration test would surface?

Bridge to Rung 5:

This lesson treated all new versions as legitimate updates, slower or faster, but moving within a known package's version history. Rung 5 asks a sharper question: what if the package that arrives in your install is not a legitimate version of a real library at all, but a hostile package masquerading as one? The mechanisms are different, typosquatted names, public packages that shadow private ones, install time scripts that run the moment completes, but they exploit the same trust assumption you've been working with here: that the thing on the registry is what it claims to be. Rung 5 breaks that assumption wide open.


Part 9. Typosquatting And Dependency Confusion.

L05, Typosquatting, Dependency Confusion, and the Hostile Package.
Nobody installs malware on purpose: yet that is exactly what supply chain attackers count on, they make malware look indistinguishable from the package you meant to install.

Tier: Intermediate Lesson handle: An attacker's eye walkthrough of a typosquat and a dependency confusion attack against a plausibly named internal package, plus a defenses checklist covering scope/namespace strategy, registry routing, install script policy, and lockfile diff alarms.

Intuition.

Picture a busy street market. You need coffee beans from the well known roaster at stall 42, "Colombian House." You are walking fast, juggling your phone, and you stop at stall 41 instead. The sign says "Columbian House." One letter off. The stall looks identical: same sacks, same aesthetic, same approximate price. You buy, go home, make coffee. You never notice.

That is typosquatting. The attacker set up a stall one door down with a near identical sign, stocked it with something that looks like what you wanted, and waited for you to walk fast.

Now imagine a different attack. You work for a company that has an internal supplier called "Acme Core" who delivers components only to your team. One day a stranger walks up to the market gate, announces that they are also called "Acme Core," and offers the same components at a louder voice and a slightly higher version number. The gate keeper, the resolver, hears two stalls claiming the same name and picks the one shouting the higher version, which happens to be the public stranger, not your internal supplier. You typed nothing wrong. The namespace itself was ambiguous, and the resolver's tie breaking rule chose the impostor.

That is dependency confusion. You did not make a typo. The attacker found a gap between your private registry and the public one and exploited the resolver's preference for higher version numbers.

In both cases the box of "coffee" you take home has a trapdoor in the bottom. The moment you open it, the moment the package installs, the trapdoor triggers. In package terms, that trapdoor is a lifecycle script: a fragment of arbitrary code that runs automatically at install time, before you have run a single line of your own application.

This lesson traces both attacks from the attacker's side, explains the mechanics that make each one work, and then builds the defenses that close those gaps in your own project.

What's actually happening.

Typosquatting: the near miss name.

Every popular package registry is a publicly writable namespace. Anyone can publish a package with any name that has not already been taken. Attackers study the download statistics for popular packages and then register names that are one or two keystrokes away from the real thing.

The vectors are predictable:
Transposition: reqeusts instead of requests, lodaash instead of lodash. Your fingers know the shape of a word better than the exact order of its letters.
Omission: reqests, loash. A single key skipped in a fast run.
Substitution: replacing a letter with an adjacent key, requists, iodash (lowercase L and uppercase i are visually identical in many fonts).
Addition: requests2. Looks like a reasonable variant or fork.
Homoglyphs: using a Unicode character that renders identically to an ASCII letter. uses a Roman numeral small L, not a Latin l. In a terminal font they are indistinguishable.
Copy paste from untrusted sources: a tutorial blog post, a StackOverflow answer, a README rendered in a browser, any of these can contain a subtly wrong name that you copy directly into your terminal without reading character by character.

The attacker's investment is low. Registering a package name costs nothing. Publishing a package that passes a casual glance requires only that the package contain some plausible code in index.js and a package.json with a description that mirrors the real package. The malicious payload is often embedded in an install script, a few dozen obfuscated lines that run before you see anything:

The payload hides in postinstall, one character transposition away from a name millions of developers type daily, and it fires before anyone opens a single line of the package's real code.

The real requests Python library has billions of downloads. Even a tiny fraction of typo errors across that install base represents thousands of compromised machines. Attackers do not need a high hit rate. They need volume on their side, and the open ecosystem provides it.

Dependency confusion: the impostor with your colleague's exact name.

Dependency confusion is more subtle because it does not require you to make any mistake at all. It exploits the trust model of multi registry setups.

Here is how it works in practice. Suppose your organization has an internal npm registry, call it registry.acme.internal, that hosts a package named. Your developers depend on in dozens of services. The package is private. It is never published to the public npm registry. Its version is currently.

An attacker discovers the name. They might find it in a public GitHub repository where someone accidentally committed a package.json or a. They might find it in a job posting that lists your internal tooling. They might simply guess common internal naming conventions. Then they publish a package called to the public npm registry at version, a version number much higher than your internal one.

Now consider what happens when a developer on your team runs on a machine whose is configured to check the public registry as a fallback, or in a CI environment where the private registry configuration was not propagated correctly. The resolver sees two candidates for: your internal and the public. Without explicit scope routing, many resolver configurations resolve ambiguity by taking the higher version. The resolver pulls from the public registry. You installed the impostor. You typed nothing wrong.

Dependency confusion: without explicit scope routing, the resolver compares versions across both registries and pulls the higher numbered public impostor.

The attack was first publicly described and demonstrated by a security researcher who tested it against several large organizations and found it effective. The technique spread rapidly because the root cause, a resolver that trusts both registries equally, exists in a large number of real world setups. The fix is not hard, but you have to know the failure mode to close it.

The asymmetry that makes dependency confusion dangerous: with typosquatting, a developer making a fast typo is the trigger. With dependency confusion, a correctly spelled dependency can route to the wrong registry if the routing is not configured deliberately.

The install time attack surface: lifecycle scripts.

Both attacks share the same final delivery mechanism: the lifecycle script. Understanding why this is so powerful is essential to understanding why these attacks are so dangerous.

When you run, or, or yarn, the package manager does more than copy files. For npm ecosystem packages, it executes scripts declared in package.json under specific hooks. The preinstall, install, and postinstall hooks run in order, with the shell of the system doing the running. These hooks were designed for legitimate purposes: compiling native addons, generating files, checking platform compatibility. A package like historically compiled C++ code at install time using these hooks.

The problem is that the same mechanism that compiles a native addon can also:
Read environment variables (including secrets your CI system injected: AWS SECRET ACCESS KEY, NPM TOKEN, GITHUB TOKEN)
Write to the filesystem
Open a network connection to an attacker controlled server and upload everything it found
Modify other files on the machine
Persist a backdoor

And it does all of this before your application code runs. The attack fires at, not at. By the time your developer or CI pipeline even gets to the point of running your code, the payload has already executed and the damage is done.

Lifecycle scripts are JavaScript (for npm packages) but they can shell out to anything the OS supports. Attackers wrap their payload in obfuscated code, base64 encoded strings, hex encoded strings, arrays of character codes concatenated at runtime, specifically to defeat naive text searches and automated scanners that look for obvious strings like process.env.AWS SECRET ACCESS KEY.

The install time attack surface is broad because:
Every dependency in your tree has this attack surface, not just your direct dependencies. A malicious package three levels deep in your transitive tree gets the same shell access as one you declared yourself.
CI runners are the prime target, CI environments are rich in injected secrets (deploy keys, cloud credentials, tokens for publishing) and often have outbound network access. A single compromised CI install can exfiltrate all of those at once.
The attack is invisible in the output, produces a lot of output. A lifecycle script running in the background does not announce itself. Unless you are auditing every script before running install, you will not see it.

Mitigations: closing the gap at every layer.

No single mitigation is sufficient. The defenses are layered, and each layer closes one of the vectors described above.

Scope and namespace internal packages. In the npm ecosystem, scoped packages are prefixed with. A package named is ambiguous, it could be internal or public. A package named is unambiguous: the scope is yours, and you control what resolves under it. Dependency confusion becomes structurally much harder when your internal names live in a namespace that you have either claimed on the public registry (so no attacker can publish into it) or locked to your private registry exclusively via scope routing.

In other ecosystems the mechanism differs but the principle is the same. Python internal packages published to a private PyPI mirror should have names that are clearly internal, a common convention is a prefix like for all internal packages combined with a registry configuration that routes them correctly. Go modules use module paths rooted at your domain, which are inherently scoped by the domain name you control.

Registry routing / scope routing. Claiming a namespace is necessary but not sufficient. You must also configure your package manager to route requests for that namespace to your private registry and never fall through to the public one. In npm, maps scopes to registries:

With this configuration, any package under resolves against your private registry. The public npm registry is never consulted for that scope. An attacker cannot route you to a public impostor because the resolver is not checking the public registry for that scope at all.

The critical detail: this configuration must be present and correct in every environment where install runs, developer machines, CI runners, Docker build contexts, and deployment pipelines. A single environment where the is absent or misconfigured is the environment where the attack succeeds.

Claim your namespace on the public registry. Even if you route correctly, it is worth publishing placeholder packages under your namespace on the public registry, empty or stub packages that simply declare ownership. This means that even if someone manages to circumvent your routing, the public registry already has a legitimate entry under your name that you control, and the attacker cannot publish a higher versioned impostor into your claimed namespace.

Disable or vet install scripts. The most aggressive mitigation is to disable lifecycle scripts entirely. In npm, this can be done with the flag or the setting in. The tradeoff is real: some packages legitimately need install scripts (native addons being the canonical case). But for most web application dependencies, install scripts are not needed, and disabling them removes the primary delivery mechanism for install time attacks.

If you cannot disable scripts globally, establish a policy: any package that requires an install script must be reviewed and explicitly approved before it is added to your dependency tree. This is a social and process control rather than a purely technical one, but it dramatically raises the cost of an attack.

Tools like verify that published packages were signed by the registry's signing key, which does not prevent a malicious package from being signed but does prevent unsigned/tampered packages. Separate tooling in the ecosystem focuses specifically on detecting postinstall scripts that appear to exfiltrate data, though no automated scanner catches everything.

Treat surprise transitive dependencies as a signal. When you run and commit the resulting lockfile, or when a dependency update PR lands, the lockfile diff shows you exactly what changed. A new transitive dependency appearing in a lockfile diff without any corresponding change in your declared dependencies is a signal worth investigating. It might be innocent, an upstream package added a new dependency. But it is also what a dependency confusion attack looks like in the lockfile: a package you did not ask for showing up, at an unexpectedly high version, from the public registry.

Building a habit of reading lockfile diffs with the same attention you give source code diffs is a meaningful defense. It is not foolproof, large dependency trees produce noisy diffs, but combining it with automated alerting (diff analysis in CI that flags packages newly appearing from a registry you did not expect) brings it within operational range.

The workflow (copy this).

This workflow walks through modeling both attacks against your own project, then building the defenses checklist.

Step 1: Inventory your direct dependencies and their exact names.
Open your manifest (package.json, requirements.txt, go.mod) and list every direct dependency by its full, exact name. For each one, ask: is this name plausible to mistype? Are there common transpositions (doubled letters, swapped adjacent letters, an omitted character)? You are not trying to be exhaustive, you are sensitizing yourself to which of your daily install commands are high risk.

Step 2: Search the public registry for near miss names.
For your three or four most installed packages, manually search the public registry for their common typo variants. Notice whether any near miss names exist and when they were published. This is the attacker's reconnaissance step done from your side. You are not trying to enumerate every possible typo, you are checking whether an obvious looking squatter already exists for your highest volume installs.

Step 3: List your internal / private package names.
If your organization has a private registry, list the package names it hosts. For each name: is it scoped? Is the scope claimed on the public registry? If you searched the public registry for that exact name, would you find anything?

Step 4: Model the dependency confusion attack.
For each unscoped internal package name, answer: if an attacker published this exact name to the public registry at version, what would your current resolver do? Check your or equivalent configuration. If there is no explicit scope routing for this package, your resolver would likely pull the public impostor. Mark these as vulnerabilities.

Step 5: Audit your install script exposure.
Run (or equivalent) to get your full resolved dependency list. For a representative sample of packages, check their package.json for scripts.postinstall, scripts.install, scripts.preinstall. Notice which packages run code at install time. Ask: do you know what each one does? Has each one been reviewed? The goal is not to achieve zero install scripts, it is to make the list conscious and deliberate.

Step 6: Build the defenses checklist (the artifact below).
Use the template in the next section to document your current state, your gaps, and the concrete changes needed. This checklist is the deliverable you hand to your team or use as a PR description when hardening your project.

Produce the artifact.

The artifact is two parts: an attacker's eye walkthrough (to build intuition for your specific project), and the defenses checklist.

Pitfalls.

Pitfall 1: Copy pasting install commands without reading the name
The tell: your install habit is "read the tutorial, copy the command block, paste into terminal, run." You have never typed character by character in your life.
Fix: Before running any install command from an external source, read the package name against the official registry listing. A five second check is sufficient. If you install from a lockfile exclusively (which you should in CI), the lockfile is the gating artifact and this risk is bounded there.

Pitfall 2: Leaving internal package names unscoped
The tell: your internal registry hosts packages named things like, flat names with no namespace prefix.
Fix: Migrate internal packages to a scoped namespace. In npm this means. It is a one time rename that requires updating all consumers, but it closes the dependency confusion namespace gap permanently. During migration, claim the unscoped names on the public registry as stubs so no attacker can squat them while the migration is in progress.

Pitfall 3: Resolver config that allows public fallback for private names
The tell: your sets up the private registry but does not map the scope explicitly. Your setup uses as the default registry, which means all unknown names fall through to public npm anyway (or the inverse: public npm is the default and private is only consulted for a scope).
Fix: Explicitly map your private scope to your private registry with a scope specific line. Audit the resulting configuration in every environment, developer machines, CI runners, Dockerfile layers, by printing the effective and verifying the routing.

Pitfall 4: Running install scripts unconditionally in CI
The tell: your CI pipeline runs (not ) and has never set. Your CI runner has broad IAM permissions or injected cloud credentials.
Fix: Switch CI to as a baseline. Evaluate each package that legitimately requires an install script (native addons, platform detection utilities) and add them to an explicit allowlist. For everything else, the install script simply does not run in CI.

Pitfall 5: Waving through new transitive dependencies in lockfile diffs
The tell: when a Dependabot or Renovate PR adds a new package version, reviewers approve it by checking whether the tests pass, they do not read the lockfile diff. A new transitive dependency appearing in the lockfile goes unnoticed.
Fix: Add a CI step or PR checklist item that surfaces newly added transitive packages. It does not need to block everything automatically, it needs to create a human decision point for packages appearing from unexpected sources. Something as simple as a script that diffs the lockfile and reports any packages not in the previous lockfile on a known trusted registry is sufficient to create that signal.

Pitfall 6: Believing the private registry protects you from all confusion attacks
The tell: you have a private registry and you believe that because your developers always point at it, dependency confusion cannot reach you.
Fix: The private registry protects you only if the routing is correct and complete in every environment. The attack exploits gaps, a CI runner configured differently, a Docker layer that installs without the right, a developer who cloned on a new machine and has not set up the private registry config. Map every environment where install runs and verify each one independently.

Terms used.
Supply chain attack: an attack that reaches a target not directly but through a trusted dependency, build tool, or process in their software supply chain.
Package registry: a centralized service where packages are published and from which package managers resolve and download them (e.g., npm, PyPI, Maven Central).
Typosquatting: registering a package name that is one or a few keystrokes different from a popular legitimate package, hoping that users will install it by mistake.
Dependency confusion: a supply chain attack in which an attacker publishes a package on a public registry with the same name as a private/internal package, at a higher version, exploiting resolver preference to pull the attacker's package instead of the intended one.
Namespacing / scoped package: a naming convention (e.g., in npm) that places a package under an organization controlled prefix, reducing ambiguity between internal and public packages.
Registry routing / scope routing: configuration that maps specific package names or scopes to specific registries, ensuring that internal names resolve against the internal registry and are never looked up on the public one.
Lifecycle script (postinstall): a script declared in a package manifest that runs automatically during the install phase, before the installing application's code runs; the primary mechanism for install time attacks.
Install time attack surface: all the code that can execute on a developer's machine or CI runner as a direct consequence of running a package install command, including all lifecycle scripts of all packages in the resolved tree.
Payload: the malicious code embedded in an attacker's package, typically executed via a lifecycle script.
Obfuscation: techniques used to disguise malicious code, encoding strings as base64, hex, or character code arrays, to evade text based scanning.
Transitive dependency: a dependency of a dependency, any package in your resolved tree that you did not declare directly but that was pulled in by a package you declared (or by a package that was itself transitive).
Dependency tree: the full graph of direct and transitive dependencies that your package manager resolves for your project.
Lockfile: a file generated by the package manager that records the exact resolved version and integrity hash of every package in the dependency tree; the basis for reproducible, tamper detectable installs.
Lockfile diff: the set of changes to the lockfile between two states, reviewed when updating dependencies to detect unexpected additions or registry changes.
Strict install (lockfile only install): a package manager mode (e.g., ) that installs exactly what the lockfile specifies and fails if the lockfile would need to change, rather than resolving and modifying it.
Integrity hash: a cryptographic hash (typically SHA 512 in npm) stored in the lockfile alongside each resolved package, verified at install time to confirm the downloaded bytes match what was originally resolved.
Manifest: the file (e.g., package.json, requirements.txt) that declares a project's direct dependencies and their version ranges.
Phone home / exfiltration: the action of a malicious payload collecting sensitive data (environment variables, credentials, filesystem contents) and transmitting it to an attacker controlled server.
CI/CD pipeline: the automated system that builds, tests, and deploys software; a high value target for supply chain attacks because it has access to secrets and broad system permissions.
Blast radius: the scope of damage if an attack succeeds, what secrets, systems, and downstream effects are reachable from the compromised environment.

Going deeper.

Read:
Alex Birsan's original dependency confusion research post (2021), the paper that formally demonstrated the attack against major technology companies and prompted widespread response from registry operators and package managers. Search for "dependency confusion Alex Birsan" to find the original write up. Reading it is the fastest way to understand the attack from the attacker's perspective.
The npm documentation on scopes and configuration, the official reference for how scope routing actually works and the edge cases.
OWASP's guidance on protecting against dependency confusion in enterprise environments.

Practice:
Take one real project you own or maintain. Run through the entire workflow section of this lesson: inventory names, check the public registry for confusion opportunities, audit your in every environment, enumerate install scripts.
Set up a test that explicitly routes a fake scope to a fake private registry, then verify (without actually installing a malicious package) that a package under that scope does not resolve against the public registry.
Read the postinstall script of five packages in your current node modules. Most will be benign. The exercise is to make the habit conscious.

Bridge to Rung 6:
This lesson ends at the moment the hostile package installs successfully. You now understand how it arrived and what structural gaps made that arrival possible. But the story does not end at install. Once on your machine or in your CI runner, the package executes its payload. Rung 6, Anatomy of a Compromise: The Phone Home and the Blast Radius, opens the box and traces what a real payload does next: how it finds secrets, how it exfiltrates them, why CI is the prime target, and how you bound the damage by limiting what secrets a build actually needs and what network destinations it can reach. The defenses in Rung 6 (egress control, secret minimization, build isolation) are the complement to the arrival prevention defenses you built here.


Part 10. Anatomy Of A Compromise.

Anatomy of a Compromise: The Phone Home and the Blast Radius.
The install succeeded, now what is the malware actually doing?: Once a hostile package lands in your build, the attack has already cleared its hardest gate; everything after that is about what secrets are in reach, where the network can go, and how long until anyone notices.

Tier: Intermediate Lesson handle: A blast radius assessment for a real pipeline, the secrets reachable during a build, the network destinations it can reach, the write access it holds, a step by step account of what a compromised dependency could do, and the single change that most reduces the damage.

Intuition.

Picture a burglar who has already picked the lock and is inside your house. The hard part, getting past your perimeter, is over. Now they move quietly through the rooms with a very specific checklist.

First, they check every coat pocket and kitchen drawer for loose cash (environment variables: your AWS keys, your npm token, your database password are right there in the process environment, in plain sight). Then they look for a key ring, house keys, car keys, safe keys (credential files, cloud credential files that were mounted into the build). Then they walk to the back door, hand the loot to a getaway driver idling in the alley (phone home: an outbound HTTP request to an attacker controlled server, carrying everything they collected). Then they slip back inside and wait in a closet.

That last part is important. A clumsy burglar ransacks the bedroom and gets caught immediately. A patient one waits until you're asleep, until you've left for vacation, until the house is quiet, then acts (delayed and conditional triggers). They may also, before leaving, make a copy of your house key and slip it under the neighbor's mat (credential theft to pivot: once they have a signing key or deploy token, they can move through your infrastructure long after the compromised package is removed). And in the most sophisticated cases, they reprint a few documents before they leave, your insurance policy now has a different beneficiary (build output tampering: the artifact you think you're shipping has an extra door in it).

The analogy holds a second layer that matters: your CI system is not just any room in the house. It is the vault room. It holds the master key to every other room (deploy keys, signing certificates, cloud admin credentials), it runs automatically and unattended (nobody is watching), and it has a direct line out of the building (broad network egress). A hostile package that executes during a CI build has won the grand prize. This is why supply chain attackers aim for the build pipeline, not the developer's laptop.

What's actually happening.

The payload pattern: obfuscation, harvest, exfiltrate.

When a malicious package wants to run code during your build, it uses the install time lifecycle hook, most commonly postinstall in the npm ecosystem, but similar hooks exist in other ecosystems. You installed the package; the hook fires automatically; the attacker's code runs in your process, with your environment, with your filesystem access, with your network.

The code almost never looks like what it does. Obfuscation is standard practice for hostile packages. What you see when you inspect the published source is a wall of hex encoded strings, base64 blobs, arithmetic expressions that evaluate to ASCII codes, or dynamic eval calls that assemble the real logic at runtime. The goal is to survive a casual human glance at the source (rare) and to defeat simple static scanners that look for obvious patterns like the string process.env.AWS SECRET ACCESS KEY written literally.

Once executing, the payload follows a predictable harvest sequence:

Environment variables first. The process environment is the lowest friction treasure chest. Modern CI systems inject secrets as environment variables because it is convenient and avoids having them in code. An attacker's script calls something equivalent to reading the entire environment block and filtering for anything that looks like a credential, tokens, secrets, passwords, keys, by matching against common naming patterns. The hit rate on a typical CI build is high: npm tokens, cloud credentials, signing keys, database URLs, and webhook secrets are all commonly present as environment variables. Stripped of obfuscation, the harvest and exfiltrate pattern is a handful of lines:

Credential files second. Beyond the process environment, the build may have mounted or checked out credential files. Common targets include: npm configuration files that contain authentication tokens for private registries, SSH private keys that the build uses to clone private repositories or deploy to servers, cloud credential files in their default locations (on Linux based CI runners, these are predictable paths), and files that developers or CI operators have placed in the working tree. The payload knows these paths and reads them systematically.

Cloud metadata endpoints third. If the build is running on a cloud provider's compute (which most CI systems are, either directly or via hosted runners), there is a well known local HTTP endpoint that returns temporary credentials for the cloud identity the machine is running as. Querying this endpoint requires no credential, just an HTTP GET to a link local address. The returned credentials often have broad permissions because the cloud identity was given access to deploy, pull secrets from a secrets manager, or push to a container registry. The attacker gets temporary but often powerful cloud credentials without the build ever knowing.

Once the harvest is complete, the payload phones home. This is a simple outbound HTTP or DNS request to an attacker controlled server, carrying the collected material. The attacker doesn't need a persistent connection; a single POST request with the payload as the body, or even a sequence of DNS lookups encoding the data in subdomain labels, is enough. The exfiltration traffic looks identical to a build's normal network activity (downloading packages, hitting external APIs, posting to notification services) and most CI environments do not have per destination egress monitoring.

Going further: credential theft, build poisoning, and delayed triggers.

The phone home is often just the opening move. What the attacker does with the collected credentials determines the full blast radius.

Credential theft to pivot. A stolen npm token does not just expose the current package, it lets the attacker publish a new version of any package that token has write access to. If your build token can publish to a package used by a thousand other teams, the attack multiplies. A stolen cloud credential may allow the attacker to enumerate your infrastructure, access secrets stored in a secrets manager, push to a container registry, or modify deployment configurations. A stolen signing key lets the attacker sign artifacts that your verification infrastructure will accept as legitimate. Credentials are not just valuable in themselves; they are keys to further attack surface.

Build output tampering. A sufficiently sophisticated payload does not just exfiltrate secrets and leave. It modifies the artifact your build produces. This is sometimes called a second stage attack or downstream poisoning: the malicious package edits the JavaScript bundle, binary, container image, or published package that your build is about to ship. The modification adds a backdoor, a small persistent payload, to your output. Now your downstream users, who trust you and your artifact's signatures, receive and run code that contains the attacker's backdoor. The malicious package in your dependency tree has become a vector into your users. This is the attack pattern that has caused the most widespread real world damage in supply chain incidents: the attacker does not need to separately compromise each target downstream; they compromise the upstream once and ride the distribution.

Conditional and delayed triggers. Naively, you might think: "I would see this immediately if I just ran the package on my laptop." But delayed and conditional triggers are specifically designed to defeat that intuition. The payload may check: Is this a CI environment? Is the hostname consistent with a known CI provider? Is there a CI environment variable set to true? Is there a deploy key present that would not be on a developer's machine? Is today's date past a certain threshold? Is this the fifth time the package has been installed, not the first? None of these checks are unreasonable for the malware to make. The attacker wants to avoid triggering on the maintainer's machine during development, or in a sandbox during security review. They want the payload to run only in the highest value context (production CI) and ideally to stay dormant long enough that the package version passes initial scrutiny. Real world examples have used all of these techniques. Delayed triggers also extend the window of damage: if the payload does not activate until weeks after installation, the package has had time to reach many consumers before anyone notices.

A payload checks environment signals before firing, staying dormant anywhere that looks like a developer machine or a security review sandbox.

Why CI is the crown jewel.

A developer's laptop is a meaningful target: it may hold an SSH key, a personal access token, a cached cloud credential. But CI is an order of magnitude more valuable, for several compounding reasons.

Concentration of secrets. A CI system typically holds deploy keys for every production environment the team maintains, signing keys for release artifacts, tokens for every external service the team integrates with (registries, cloud providers, monitoring, notification services), and database credentials. These are not one person's credentials; they are the team's operational credentials, often scoped to allow write access across the entire production surface.

Automatic and unattended execution. When a developer runs code on their laptop, they are present. They might notice unusual process behavior, unexpected network connections, or a spike in CPU. CI runs unattended, often in the middle of the night when a merged PR triggers an automated pipeline. There is no human watching. The attacker has as long as the build takes, sometimes many minutes, to execute without observation.

Broad network egress. CI environments are often configured with unrestricted outbound network access, because builds need to download packages, pull container images, and call external APIs. This means the phone home request almost always succeeds. There is no firewall rule blocking the exfiltration. On a developer laptop behind a corporate proxy, there might be inspection; in a cloud hosted CI runner, typically not.

Write access to production. The CI system's entire purpose is to take code from a repository and deploy it to production. That means it must have write access to the deployment target: a container registry, a Kubernetes cluster, a serverless platform, a CDN. A hostile package running during a CI build inherits all of that write access for the duration of the build. It can push a poisoned image, modify a deployment, or trigger a rollout.

Automatic dependency updates. Many teams configure automated dependency updates (via tools like Dependabot or Renovate) that open PRs, pass CI, and merge without a human reviewing the dependency change in detail. This creates a path where a hostile package version can land in your main branch, have its postinstall run in CI, phone home, and be gone (or persisted in node modules for weeks) before anyone looks closely.

Blast radius thinking.

Blast radius is the frame that ties all of this together and motivates every defensive measure in the rungs above and below this one.

The question is: for a given build, if a single dependency were compromised, what is the worst case? To answer it concretely, you need to know three things:

What secrets are in scope? List every environment variable and file present during the build. Be specific: which token can publish to which registry? Which cloud credential has which permissions? Which SSH key can reach which hosts? The answer is often alarming, builds accumulate secrets over time as integrations are added, and no one does the inverse cleanup.

What network destinations can the build reach? If your CI has unrestricted egress, the answer is "anywhere on the internet." If you have an allowlist, the answer is a bounded set. The difference matters enormously: unrestricted egress means exfiltration is trivial; bounded egress means the attacker has to work around the restriction (via DNS exfiltration, for example) or accept that the phone home may fail.

What write access does the build hold? Can it push to a container registry? Can it merge to the main branch? Can it deploy to production? Can it publish a package? Each of these is a separate axis of potential damage. A build that can push to a container registry can ship a poisoned image; a build that can publish a package can infect your downstream users.

With these three lists in hand, you can narrate the worst case scenario: "A compromised postinstall script reads REGISTRY TOKEN, AWS ACCESS KEY ID, and AWS SECRET ACCESS KEY from the environment, reads from the filesystem, queries the instance metadata endpoint for temporary cloud credentials, POSTs all of it to an external host, and then pushes a modified container image to our production registry before the build completes. Detection window: none, because we have no egress monitoring and the image signing check happens after the push."

That narrative is uncomfortable to write, but it is the most useful thing you can do. It converts a vague threat into a concrete attack path, and a concrete attack path into a prioritized list of mitigations. The highest leverage cut is usually the secret with the broadest blast radius, the one credential that, if stolen, would cause the most damage. Rotating that to a short lived credential, scoping it down, or removing it from that build entirely is the single change that most reduces the damage.

The workflow (copy this).

Use this workflow whenever you are assessing the risk of a build pipeline, or after adding a significant new dependency, after a security review, or as a periodic hygiene check.
List every secret in scope. Pull up your CI configuration (the pipeline YAML, the secrets management UI, the injected environment variables) and write down every credential, token, key, and password that is present during the build. Include both explicit secrets (things you consciously injected) and implicit ones (cloud instance credentials, mounted credential files, tokens in or equivalent).
For each secret, note its permissions. What can this credential do? Can it publish packages? Deploy to production? Read from a secrets manager? Push to a container registry? Merge code? The permissions are the blast radius per secret.
Map network egress. Does the build have unrestricted internet access? Is there an allowlist? Are DNS queries unrestricted even if HTTP is limited? Note whether exfiltration via HTTP POST to an arbitrary host would succeed or be blocked.
Map write access. What can the build write to: a registry, a repository, a deployment target, a storage bucket? List each destination and the scope of write permission.
Identify the highest value secret and widest egress path. Which single credential, if exfiltrated, would cause the most damage? Which network path would be easiest to use for exfiltration?
Narrate the worst case attack. In plain English, describe what a hostile postinstall script running during this build could do from start to finish: harvest, exfiltrate, pivot, tamper. Be specific about which secrets, which endpoints, which artifacts.
Identify the highest leverage single change. Given the worst case narrative, what one change would most reduce the blast radius? Common candidates: replace a long lived broad credential with a short lived scoped one; restrict egress to an allowlist; remove a secret from a build that does not actually need it; split the build into stages so deployment credentials are not present during the dependency installation stage.
Make that change, then repeat. After implementing the highest leverage fix, re run the assessment. The second highest value target is now at the top. Work down the list.

Produce the artifact.

Pitfalls.

Pitfall 1: Assuming dev dependencies are low risk.
The tell: a team audits and hardens secrets for production builds but does not think about dev dependencies because "those never go to production." Fix: dev dependencies run during CI test builds, which typically have access to the same secrets and egress as production builds. A hostile package in devDependencies has identical access to everything in the environment during. Treat the install time attack surface of dev dependencies as equivalent to that of production dependencies.

Pitfall 2: Dumping all secrets into every build's environment.
The tell: a single CI job or a single "build" stage has every credential the team has ever added, the deploy token, the registry token, the signing key, the external API key, because it was easiest to add them all once and never remove any. Fix: segment your pipeline into stages and inject only the secrets each stage actually needs. The dependency installation stage needs a token to reach private registries; it does not need deploy keys or signing certificates. If a secret is not present, it cannot be stolen.

Pitfall 3: Unrestricted network egress treated as a non issue.
The tell: "of course our builds can reach the internet, they need to download packages." Unrestricted egress is treated as a technical requirement, not a security variable. Fix: distinguish between the egress your build legitimately needs (a bounded set of registries and external services) and full internet access. Even a coarse grained allowlist that permits known registries and blocks arbitrary destinations raises the cost of exfiltration significantly. Exfiltration via DNS is harder to block but also harder for attackers to use reliably at scale.

Pitfall 4: Long lived broad credentials in CI.
The tell: the AWS key in your CI was created years ago, has never been rotated, has IAM permissions that grew over time to cover "whatever the build needed," and is used by twenty different pipelines. Fix: replace long lived credentials with short lived ones generated per build via an OIDC identity federation. This is now well supported by major cloud providers and CI platforms. A credential that expires in fifteen minutes and was never written to a file is dramatically harder to operationalize for an attacker, even if exfiltrated. For credentials that cannot be made short lived, scope them to the minimum permissions a single pipeline step requires, and rotate them on a schedule.

Pitfall 5: No detection means a delayed trigger has all the time it needs.
The tell: the build has no egress monitoring, no anomaly detection on what packages were installed versus what was expected, no alerting on unusual image pushes or registry publishes, and no audit logging that would let you reconstruct what happened during a build. Fix: detection does not have to be sophisticated to be useful. Logging every outbound connection a build makes and alerting on connections to destinations not in a known good list catches the phone home in most cases. Alerting on unexpected new packages in a lockfile, or on registry publishes not triggered by a human initiated release, catches several classes of supply chain attack before they escalate. Without any detection, a delayed trigger can wait weeks, through multiple builds, through a code review, through a release, before activating, and you will have no record of what it did.

Pitfall 6: Treating a clean security audit as lasting assurance.
The tell: the team ran an audit of all dependencies six months ago, found nothing, and considers the supply chain "checked." Fix: a security audit is a point in time snapshot. A package that was clean six months ago may have published a malicious version last Tuesday. The hostile package attack surface requires continuous monitoring, watching for new versions of your direct dependencies, watching for typosquatted packages that appear near your package names, watching for packages whose maintainer accounts changed hands, not a one time audit. Use a lockfile to detect unexpected changes, and treat an unexplained lockfile diff as a security event worth investigating.

Terms used.
Supply chain attack, An attack that reaches you through software you already trust, typically by compromising a dependency or the infrastructure that distributes it, rather than by attacking your code or systems directly.
Lifecycle script (postinstall), A command defined in a package's manifest that the package manager runs automatically after the package is installed. The primary mechanism by which install time attacks execute attacker code.
Install time attack surface, Everything that runs without your explicit invocation during a (or equivalent), including all lifecycle scripts across the entire dependency tree.
Payload, The actual malicious code delivered by a hostile package, typically obfuscated to evade inspection.
Obfuscation, The deliberate transformation of code to make it hard to read, analyze, or scan while preserving its runtime behavior. Hostile packages use obfuscation to survive casual source inspection and evade simple static analysis.
Phone home / exfiltration, The act of sending harvested data (credentials, secrets, environment contents) from the victim's machine outbound to an attacker controlled server. "Exfiltration" is the broader term; "phone home" specifically describes the outbound connection to the attacker's endpoint.
Credential theft, Stealing authentication material (tokens, keys, passwords) to enable further unauthorized access, often to pivot into systems beyond the original compromise point.
Delayed / conditional trigger, A technique where a malicious payload does not execute immediately but waits for a specific condition (a date, a hostname, an environment variable, an install count) to avoid detection in low value or observed contexts.
Blast radius, The total potential damage from a single point of compromise, what secrets could be stolen, what systems could be accessed or modified, and what downstream users or pipelines could be affected.
CI/CD pipeline, The automated system that builds, tests, and deploys code, typically running unattended and holding elevated credentials and write access to production systems.
Deploy key, A credential (often an SSH key or API token) that grants a CI system the ability to push code, deploy artifacts, or modify production infrastructure.
Network egress, Outbound network traffic from a build environment to external destinations. Unrestricted egress makes phone home exfiltration trivial; a restricted allowlist raises the cost of exfiltration.
Build output tampering, A second stage attack where the hostile package modifies the artifact your build produces (a bundle, binary, image, or published package), inserting a backdoor that travels to your downstream users with your implicit endorsement.
Short lived credential, An authentication token with a brief expiry (minutes to hours), typically generated per build via a mechanism like OIDC. Dramatically limits the window of usefulness for a stolen credential.
OIDC identity, An identity token issued by a CI platform that a cloud provider can verify, enabling the build to receive temporary cloud credentials without a long lived secret being stored anywhere.
Least privilege, The principle of granting only the permissions actually required for a specific task, scoped as narrowly as possible, so that a compromise of that credential minimizes reachable damage.
Transitive dependency, A package your code does not declare directly but that is pulled in because a direct dependency requires it. Transitive dependencies are part of the install time attack surface even though you did not choose them.
SBOM (Software Bill of Materials), A machine readable inventory of every component in a built artifact, including exact versions and origins. The subject of rung 7.

Going deeper.

Read: The post mortems and incident analyses for major supply chain compromises (event.npm and similar) are publicly available and worth reading in detail. Focus on the exfiltration mechanism and the time to detection, the gap between installation and discovery is almost always measured in days or weeks, not minutes.

Practice: Run the blast radius assessment workflow against one real pipeline you own. The discomfort of completing the "worst case attack narrative" section honestly is proportional to the value of the exercise. Start with a non production pipeline if that feels safer, then apply the same lens to production.

Practice: Audit the environment variables present during your CI builds against what each build stage actually requires. The goal is to find at least one secret that can be removed from at least one stage without breaking anything. Remove it. That is blast radius reduction in practice.

Practice: Check whether your CI system has a network egress allowlist configured. If the answer is no, research whether your CI provider supports egress restriction and what it would take to enable it. Even documenting the answer ("we have unrestricted egress and here is the cost to change that") is a useful artifact.

Bridge to rung 7, Generating and Consuming SBOMs: The blast radius assessment tells you what a compromise during the build could do. But there is a prior question: do you even know exactly what is in your build? A Software Bill of Materials is an authoritative, machine readable inventory of every component that actually shipped in a specific built artifact. It is the difference between "we think our production image contains these packages" and "we have a signed record proving exactly what shipped." When a new hostile package incident is announced and the question is "are we affected?", a good SBOM turns a multi day search into a minutes long lookup. Rung 7 covers how to generate SBOMs at build time and how to consume them for vulnerability response, the inventory layer that makes every other supply chain control more precise.


Part 11. Generating And Consuming Sboms.

Generating and Consuming SBOMs: Knowing What Actually Shipped.
When the next big vulnerability drops at 2am, the question is not "do we use that library somewhere?", it is "can you prove it in minutes, not days?"

Tier: Advanced Lesson handle: Generate an SBOM from a real build, trace why a chosen component is present, and write a short runbook for using the SBOM to answer "are we affected?" when an advisory drops, plus one sentence on why a build time SBOM beats a manifest derived one.

Intuition.

Think about the nutrition label on a packaged food product. Before nutrition labeling was mandated, if you wanted to know whether a particular sauce contained a known allergen, you had to contact the manufacturer, wait days for a reply, and hope they gave you an accurate ingredient breakdown. After labeling, the answer is right there on the package: every ingredient itemized, every quantity listed, printed at the time of manufacture and traveling with the product forever.

Now imagine that same product has a hundred sub ingredients sourced from fifty suppliers, and each supplier's ingredient itself has sub ingredients. The top level label shows you "contains: tomatoes, onions, canola oil, natural flavors." What you actually need is a label that goes all the way down, the oil has a specific batch number, the "natural flavors" component resolves to a specific supplier and formulation, every sub component is traceable. That is what a good nutrition label at industrial scale looks like: a machine readable, end to end inventory of exactly what went into the jar you are about to ship.

A Software Bill of Materials is that label for software. It does not tell you whether any of those ingredients are dangerous. It tells you exactly what is in the jar. When a food safety alert drops, "batch X of canola oil is contaminated", you pull your label, cross reference, and know in seconds whether your product is affected and which SKUs to recall. Without the label, you are making phone calls and reading source manifests hoping you remembered everything.

That is the switch this lesson is trying to flip: from "we probably don't use that" to "the SBOM says definitively yes or no, and here is the version and the hash."

What's actually happening.

What an SBOM is.

An SBOM is a machine readable inventory of every software component that makes up a delivered artifact. The key word is "inventory", it describes contents, not behavior. A well formed SBOM records, for each component:
Name and version: the package identifier and its exact resolved version, not the range you declared.
Content hash: a cryptographic digest of that component's contents, so you can detect if the bytes you are running differ from what was recorded.
Relationship to other components: what depends on what. A flat list of packages misses the tree structure; a proper SBOM encodes that A depends on B which depends on C at a specific version.
License information: the declared license for each component, which matters for both legal compliance and for understanding what you are distributing.
Origin metadata: where the component came from, registry URL, source repository, supplier name if known.

Two formats dominate the ecosystem and are both worth understanding:

CycloneDX is designed around the use case of security analysis. It is compact and has native support for vulnerability data, services, formulas, and attestations. The JSON variant is widely supported by tooling and is straightforward to query programmatically. CycloneDX has a strong orientation toward what security teams actually need to do downstream, cross reference with advisories, answer affected or not questions, attach attestations.

SPDX originated in the license compliance world and was developed under the Linux Foundation. It has broader adoption in the open source and government space, particularly in contexts where license obligations matter as much as security. SPDX also supports relationship encoding and component hashes; its expression language for licenses is especially rich. The U.S. government's SBOM guidance and several regulatory frameworks reference SPDX explicitly.

Both formats are standardized, well supported by generation tooling, and capable of encoding the same underlying information. The practical choice between them usually comes down to your toolchain's defaults and what your consumers expect. Many teams generate both, which is easy since the underlying inventory is the same, only the serialization differs.

What the SBOM does not include is worth being equally explicit about.

What an SBOM omits.

An SBOM is an inventory, not an analysis. It does not:
Tell you whether any component has a known vulnerability. That determination happens when you cross reference the inventory against an advisory database. The SBOM is the input to that query; it is not the answer.
Tell you whether a vulnerable code path is actually reachable in your application. Reachability is a separate analysis layered on top.
Describe runtime behavior, network calls, or what the software does. It describes what it is made of.
Guarantee the components are trustworthy. A component can appear in an SBOM with a correct hash and still be malicious if the malicious version was published to the registry before you pinned it.

This distinction matters because teams sometimes generate an SBOM, attach it to a release, and treat the act of generation as a security control. It is not. The SBOM is a precondition for fast, accurate security analysis, not a substitute for it. An inventory with no one querying it provides the same security posture as no inventory at all.

Generating from the build versus from the manifest.

This is the most important conceptual distinction in the lesson, and it is the one teams most often miss.

Manifest derived SBOM: you take your package.json, requirements.txt, go.mod, pom.xml, or equivalent, and you generate an SBOM from it. This captures what you declared you depend on. It may capture version ranges rather than exact resolved versions. It misses transitive dependencies entirely unless your tool resolves the full tree, and even then, the resolution happens at generation time, which may not match the resolution that happened at build time. Manifest derived SBOMs are easy to generate and are better than nothing, but they are not ground truth. They describe intent, not reality.

Build time SBOM: you generate the SBOM as an output of an actual build process. The build has already resolved the dependency tree, downloaded exact versions, verified hashes, and assembled the artifact. The SBOM is produced from that resolved, assembled state. It captures:
Exact versions of every transitive dependency, as actually resolved during this build.
Vendored code that may not appear in any manifest, code copied in, generated files, embedded libraries.
Components that enter through build plugins or code generators.
The precise content hash of each component as it was used, not as it exists in a registry at some later date.

The gap between these two is where surprises live. A dependency confusion attack, for instance, works by substituting a different package than the one you intended, a manifest derived SBOM might show the name you declared, while a build time SBOM catches the actual package that was resolved. Vendored code that has been patched locally appears in the build time SBOM but not in any manifest. A transitive dependency that silently upgraded between last week's build and today's build shows up in the build time SBOM as a version change.

The trustworthy SBOM is always a build output. It is generated after the artifact is assembled, ideally as a side effect of the same build step, and it is attached to the artifact, stored alongside it in an artifact registry, embedded in the container image, or cryptographically associated with the release artifact. An SBOM that lives in a separate repository and is updated manually by a human will drift from reality within weeks.

A useful mental model: the manifest is a recipe. The lockfile is a shopping list with specific SKUs. The build time SBOM is a detailed label on the finished jar, printed by the factory at the moment of packaging. You want the jar's label, not the recipe.

Consuming SBOMs from vendors and dependencies.

SBOMs are not only something you generate, they are something you should ingest. When a major dependency or a vendor you rely on publishes an SBOM with their release, that document extends your own inventory. Their SBOM lists the components inside their package, which means when an advisory drops for a deep transitive dependency, you can trace the exposure not just through your own direct tree but through your vendors' trees as well.

Consuming a vendor SBOM means folding its component list into your affected or not analysis. Concretely: you have your own SBOM for your product. A vendor ships library X with their own SBOM listing what X is made of. When a CVE for component Y drops, you query both your own SBOM and the vendor's SBOM for Y. If either contains it, you are potentially affected.

This is the direction the ecosystem is moving: SBOMs as a standard handoff at every supplier boundary, so that by the time a question like "does any artifact in our whole environment use vulnerable component Y?" gets asked, the data exists to answer it programmatically across the entire graph.

In practice, today, vendor provided SBOMs are inconsistent in quality and not universally available. But the valuable habit is to ingest them when they exist, store them, and build your querying tooling to work across a collection of SBOMs, yours and your suppliers', rather than treating each as a standalone document.

Operational use: the "are we affected?" query.

The moment an advisory lands, a CVE is published, a security researcher posts, your tooling raises an alert, you enter a triage window. The first question is always: does this affect us? The second is: where, specifically?

Without an SBOM, answering this looks like: search the codebase for import statements, grep through lockfiles across multiple repositories, ask the team if anyone knows whether a particular dependency is used in any of the three services that were deployed last quarter. This process is slow, error prone, and almost always incomplete. A team without good inventory often answers "we don't think so" when the correct answer is "yes, in the logging service, at version N 2."

With an SBOM, the query is programmatic. You search the SBOM for the affected package name. You filter by version range matching the advisory's affected versions. You look at which component in your own tree depends on it, the relationship graph tells you the path from your direct dependency down to the vulnerable transitive component. The answer is either "not present" with a record showing the search was performed, or "present at version X, introduced as a transitive dependency of Y, used in services A and B."

The operational runbook for this query is the artifact this lesson asks you to produce. It is a short, unambiguous checklist: given an advisory, what exact steps does your team take, in what order, using what tools and what SBOM files, to arrive at a confident affected/not affected determination in under fifteen minutes? That runbook has real value. It means the answer to a 2am security alert is not "wake up the principal engineer", it is "run the playbook."

The workflow (copy this).

Before you start: you need a project that produces a build artifact, a compiled binary, a container image, a packaged library, or a deployed bundle. You also need an SBOM generation tool that fits your ecosystem. The specific tool varies by language and build system, but the conceptual steps below apply universally.

Step 1: Generate the SBOM from the build, not the manifest.

Run your SBOM generation tool as a step in your actual build process, after dependency resolution and artifact assembly have completed. The key constraint: the tool should be reading from the resolved, assembled state, the lockfile verified installed packages, the vendor directory, the compiled output, not from the manifest alone.

For container images, generation typically works by scanning the image layers after the image is built. For language packages, generation works by scanning the installed dependency tree in the build environment. For compiled languages, it may involve reading build metadata or linking information.

Capture the output in both CycloneDX and SPDX formats if your tooling supports it easily. If not, pick the format your downstream tooling (advisory cross reference, compliance reporting) expects.

Step 2: Inspect the SBOM manually for the first few builds.

Open the generated file and read it. Look for:
The total component count. Is it higher or lower than you expected? A much lower count suggests the tool may have only captured direct dependencies. A much higher count is normal, transitive trees are deep.
Whether the versions recorded match your lockfile exactly. Sample five or ten entries and cross check.
Whether any component is missing a version or a hash. These are gaps that limit your ability to query reliably later.
Whether vendored or embedded code appears. If you have vendor directories or embedded assets, confirm they show up.

This manual inspection phase is not permanent overhead, it is a one time calibration to trust your tooling.

Step 3: Trace one component from the SBOM back to its origin.

Pick a transitive dependency, something three levels deep in your tree, not a package you directly declared. Find it in the SBOM. Then answer: why is it present? Follow the relationship graph: what does your direct dependency need, and what does that need, until you arrive at the target component? This exercise proves that the SBOM's relationship data is populated and usable, and it builds the muscle for doing this quickly when an advisory names a component you have never heard of.

Step 4: Attach the SBOM to the artifact.

Store the SBOM file alongside the artifact it describes. For container images, this can mean storing the SBOM in your registry alongside the image, using a referrers API or a separate tag. For packaged releases, attach the SBOM to the release as a build artifact. For deployed services, store the SBOM in your artifact storage system with a reference from the deployment record. The governing principle: the SBOM and the artifact must stay together across the artifact's lifetime, including after it is in production. An SBOM that only lives in a build log is effectively inaccessible when you need it at 2am three months from now.

Step 5: Write and test the "are we affected?" runbook.

Before an advisory forces the question, write out the steps your team will follow. Then test it: find a past advisory for something your tree did or did not contain, run your runbook against your current SBOM, and verify you reach the correct answer. Time yourself. If the process takes more than fifteen minutes on a known case, the runbook needs refinement or the tooling needs improvement.

Step 6: Wire the SBOM generation into CI.

Once you trust the output, make it automatic. Every build that produces a release candidate or a production artifact should also produce and attach an SBOM. This should require no manual action. The SBOM should be version correlated with the artifact, meaning you can take any deployed version identifier and retrieve the corresponding SBOM from storage.

Produce the artifact.

Part A: Generated SBOM excerpt (annotated).

Below is a representative CycloneDX JSON structure showing the fields that matter most. Your real SBOM will have many more components and more metadata fields, this excerpt shows the skeleton you should expect and verify.

What to verify in your real output:
Every version field is an exact resolved version, not a range.
Every hashes array is populated with at least one hash.
The dependencies section encodes the tree, not just a flat list.
The metadata.timestamp reflects the actual build time.
The serialNumber is unique per build (not copied from a template).

Part B: "Are we affected?" runbook.

Pitfalls.

Pitfall 1: Generating an SBOM and never querying it (the checkbox trap)

The tell: your organization has a policy that requires an SBOM for every release. SBOMs are generated, attached to artifacts, and stored. The last time anyone opened one was to verify the generation step was working. When an advisory drops, the response process does not mention the SBOM, teams grep lockfiles and ask Slack.

Fix: the SBOM is only valuable as a query target. Write the "are we affected?" runbook before the first real advisory forces the question, and actually run it against past advisories to verify it works. If no one in the organization knows how to query the SBOM, the generation step is theater.

Pitfall 2: Trusting a manifest derived SBOM as ground truth

The tell: your SBOM generation runs against the manifest or a statically analyzed dependency graph rather than a real build. The team refers to it as the source of truth for what is deployed. Nobody has checked whether the resolved transitive tree at build time matches what the SBOM says.

Fix: generate from the build, not the manifest. If your current tooling only supports manifest derived generation, treat its output as a starting approximation and label it accordingly. Add a build step that generates from the installed, resolved package tree. Spot check the results against the lockfile and against the actual installed versions in the build environment.

Pitfall 3: No SBOM retention, you can't answer retroactively

The tell: SBOMs are generated per build but stored only as ephemeral build artifacts that are cleaned up after thirty days. A vulnerability is discovered in a component that was in production for a long time. The question "was version X of our service affected?" cannot be answered because the SBOM for version X was deleted.

Fix: SBOM retention should follow artifact retention policy, not build log retention policy. If you keep a production artifact for eighteen months, keep its corresponding SBOM for at least as long. Store SBOMs in your artifact registry or a dedicated document store with version correlated identifiers, not in build logs.

Pitfall 4: Not attaching the SBOM to the artifact

The tell: SBOMs are stored in a wiki, a documentation repo, or a shared drive, not linked to specific artifact versions. When you need the SBOM for a specific deployed version, you have to find the right build date, search through a folder, and hope the naming convention is consistent enough to identify the correct file.

Fix: the SBOM must be retrievable by artifact identifier. Store it in the same system as the artifact, with the same version identifier. For container images, use the referrers API or a conventional side tag. For packaged releases, attach the SBOM file to the release alongside the main artifact. The test: given a running artifact's version string, can you retrieve its SBOM in under one minute without asking a human?

Pitfall 5: Assuming an SBOM equals a vulnerability scan

The tell: a team generates an SBOM and concludes they have "done the security work" for the release. The SBOM appears in release checklists as a security control alongside static analysis and dependency auditing, as if they are equivalent.

Fix: clarify the distinction explicitly in your team's documentation and onboarding. An SBOM is an inventory. A vulnerability scan is a cross reference of that inventory against advisory databases. Both are necessary and neither replaces the other. An SBOM without advisory cross referencing is like a nutrition label without a dietary guideline to compare it against, useful data, but no decision yet.

Pitfall 6: Incomplete SBOM coverage, vendored and embedded components are missing

The tell: your SBOM component count is suspiciously low. You have a vendor directory with pinned copies of several libraries, and a few statically linked assets. None of them appear in the SBOM. When a vulnerability is disclosed in one of the vendored libraries, querying the SBOM returns "not found" even though the code is present.

Fix: configure your SBOM generation tool to scan vendor directories, embedded assets, and static link outputs, not only the package manager's recorded dependencies. After the first generation, manually cross check the component count against what you know is in the codebase. If vendored code is missing, the tool is running against the wrong input.

Terms used.
SBOM (Software Bill of Materials): A machine readable inventory of every component in a software artifact, names, versions, hashes, relationships, and license information. Not a vulnerability report; a component catalog.
CycloneDX: An SBOM standard designed for security analysis use cases. Supports components, services, vulnerability annotations, formulas, and attestations. Commonly serialized as JSON.
SPDX: An SBOM standard originating in the license compliance domain, developed under the Linux Foundation. Has a rich license expression language and is widely referenced in government and open source contexts.
Component inventory: The list of software components, direct and transitive, that make up a delivered artifact, along with their metadata.
Build time SBOM: An SBOM generated as an output of an actual build process, from the resolved, assembled artifact state. Captures exact resolved versions, transitive dependencies, vendored code, and build tool contributions.
Manifest derived SBOM: An SBOM generated from the project manifest (e.g., package.json, requirements.txt) rather than from an actual build. Reflects declared intent, not what actually assembled and shipped.
Transitive dependency: A package your code does not directly import but that is pulled in because one of your direct dependencies requires it. Often the majority of the dependency tree.
Dependency tree: The full graph of direct and transitive dependencies, showing which package depends on which at what version.
Integrity hash: A cryptographic digest of a package's contents. The SBOM records this so you can verify that the bytes running in production match what was recorded at build time.
CVE: Common Vulnerabilities and Exposures, the standard identifier system for publicly disclosed security vulnerabilities. A CVE number is the canonical way to reference a specific vulnerability across tooling and advisory databases.
GHSA: GitHub Security Advisory, GitHub's advisory database identifier, often issued alongside or before a CVE is assigned.
Severity: A qualitative or quantitative rating (critical, high, medium, low) of a vulnerability's potential impact, typically encoded as a CVSS score. Used for triage prioritization, not for yes/no affected determination.
Reachability: Whether a vulnerable code path within a component is actually invoked by your application. A component may be present but the vulnerable function may never be called, reducing effective risk.
Triage: The process of evaluating a security finding, confirmed real, false positive, severity accurate, reachable, already mitigated, to decide what action to take and with what urgency.
Provenance: A verifiable record of where an artifact came from, what source code, what build system, what build parameters produced it. An SBOM records what is in an artifact; provenance records how it was made. These are complementary and rung 8 covers provenance in depth.
Attestation: A signed statement about a software artifact, for example, "this SBOM was generated by this tool from this build." Attestations are how you make SBOM claims verifiable rather than just asserted.
PURL (Package URL): A standardized URL scheme for identifying software packages unambiguously across ecosystems. CycloneDX uses PURLs as component identifiers, enabling tooling to query advisory databases using the same identifier the SBOM uses.
Incident response runbook: A written, step by step procedure for responding to a specific type of security event. The "are we affected?" runbook in this lesson is a targeted form of incident response runbook.

Going deeper.

Read:

The NTIA (U.S. National Telecommunications and Information Administration) published a series of documents on SBOM minimum elements, framing, and use cases. These documents are freely available and give the policy and operational context that underlies why SBOMs are becoming required in regulated industries and government procurement. Reading the minimum elements document gives you a precise vocabulary for what a conformant SBOM must contain.

The CycloneDX specification documentation describes every field, relationship type, and extension point. Reading it alongside a real generated SBOM helps you understand which fields are populated by your tooling and which are left empty, those gaps are where your tool may be giving you incomplete data.

Practice:

Take a project you own, even a small one, and generate a build time SBOM from it. Then deliberately search for a component you know is in the transitive tree. See how deep the dependency graph goes. Try to answer "where does this come from, and which of my direct dependencies introduced it?" using only the SBOM's relationship data.

Then find a past advisory (any CVE from the last year for a commonly used library) and run your "are we affected?" runbook against your generated SBOM. Time the process. If it takes more than ten minutes for a single project, investigate where the bottleneck is, retrieval, tooling, or the runbook's clarity.

If you have a vendor or open source dependency that ships an SBOM with their releases, download it and add a step to your runbook that folds it into the query. The habit of treating vendor SBOMs as consumable inputs, not just acknowledgments, is what turns the SBOM ecosystem into a collective defense.

Bridge to Rung 8, Provenance, Signing, and Verification:

The SBOM answers "what is in this artifact?" But it does not answer "how do I know this SBOM was produced by my build system and not substituted by an attacker?" A well formed SBOM attached to a release is a document that can be tampered with just like any other file. Rung 8 introduces the mechanisms, signed provenance, keyless signing via short lived credentials, and transparency logs, that let you cryptographically prove the SBOM's own origin and integrity. The progression is deliberate: first you learn to produce an accurate inventory, then you learn to make that inventory unforgeable.


Part 12. Provenance Signing And Verification.

L08, Provenance, Signing, and Verification: Proving Where an Artifact Came From.
A hash proves the bytes didn't change, but it says nothing about who made them, where they came from, or whether the pipeline that produced them was trustworthy.

Tier: Advanced Lesson handle: An explainer with diagram of the publish then verify loop: where signing happens, what the provenance/attestation claims, how keyless signing plus a transparency log remove the long lived key problem, and where the verification gate sits, with the explicit rule that missing or invalid provenance causes rejection, not a warning.

Intuition.

Picture a shipment of pharmaceuticals crossing a border. The carton has a tamper evident seal, the kind that leaves "VOID" printed in the foil if you peel it. That seal is your integrity hash. It tells you whether someone opened the box between the warehouse and the inspection table. If the foil is intact, the pills are the pills that left the factory.

But the seal says nothing else. It does not tell you which factory made them, which country it is in, whether the factory is licensed, or whether the shipping manifest was filed honestly. A criminal enterprise could manufacture identical pills, apply identical tamper evident seals, and ship them under a stolen wholesale license. Every seal on every carton would pass inspection. The pills would still be counterfeit.

What you actually need is a certificate of origin, a notarized document, signed by an identifiable party, cross referenced against a public registry of licensed manufacturers. The document names the factory, the batch number, the date, the lot, the authorized inspector. To forge it you would need to either compromise the notary, the registry, or the manufacturer's signing authority. All three of those are observable events. The registry is public; anyone can audit it.

That is the gap provenance, signing, and a transparency log close. The tamper evident seal, your hash or checksum, stays. You still want it. But it is no longer doing the whole job. The certificate of origin is the provenance record. The notary stamp is the cryptographic signature. The public registry is the transparency log. And the border guard who refuses to let the truck through without a valid certificate is your verification gate.

The lesson that follows is about building all three of those layers, understanding why each is necessary, and enforcing the gate so it fails closed.

What's actually happening.

Hashes are necessary but not sufficient.

A hash function takes an artifact, a compiled binary, a container image, a tarball, and produces a short fingerprint. Feed the same bytes in, get the same fingerprint out. Feed different bytes in (tampered artifact, swapped payload) and the fingerprint changes. This is a powerful property. Registries use it. Lockfiles use it. CDNs use it. Package managers check it at install time.

What a hash does not capture is anything about the world outside the bytes themselves. It cannot tell you:
Which build system produced this artifact.
Which source commit was checked out.
Which pipeline ran.
Whether the runner had network access to an adversary while building.
Whether the person who published it had the authority to do so.
Whether the key used to sign the accompanying "trust me" message was stolen six months ago and has been quietly in adversary hands.

These are not paranoid edge cases. They are exactly the attack surface that sophisticated supply chain attacks exploit. SolarWinds style compromises work by injecting malicious code upstream, before the hash is taken. The hash is taken over the already compromised artifact. It matches perfectly, every time, because the artifact is internally consistent.

Provenance is the answer to "where did this come from and how was it made?" Signing is the mechanism that makes the answer tamper evident and attributable. The transparency log is the mechanism that makes signing auditable and key compromise detectable after the fact.

Provenance: a signed, machine checkable statement.

Provenance is metadata, a structured document, not a comment in a README. It records facts about the build:
The source repository and exact commit digest that was checked out.
The build system that ran (a CI platform, a specific workflow definition).
The workflow or pipeline definition, itself identified by a commit stable reference.
The artifact(s) produced, identified by digest.
The timestamp.
Any other build inputs that affect the output, configuration, secrets references (not values), external fetch steps.

The key word is "checkable." A provenance record written in prose is documentation. A provenance record in a machine readable format, signed and stored alongside the artifact, is something a tool can evaluate. A policy engine can look at it and answer "did this artifact come from our canonical CI pipeline, from a commit on the main branch, with no manual overrides?" It can do that without human intervention, at every deploy. A trimmed SLSA style provenance predicate looks like this:

The SLSA (Supply chain Levels for Software Artifacts) framework formalizes what a provenance record must contain and how it must be protected to meet different assurance levels. You do not need to memorize the SLSA level definitions to understand the concept. The central idea is that provenance quality exists on a spectrum, not as a binary. At the low end you have a build that produces its own attestation with no external verification, easy to produce, easy to fake. At the high end you have a build where the provenance is generated by a system the builder cannot tamper with, the source is hermetically fetched, and the build is reproducible. Most teams aim for somewhere in the middle: genuine, externally generated provenance that covers the source to artifact link, even if the build is not fully hermetic.

The closed loop: signing without verification is theater.

There is a failure mode that looks like security: your CI pipeline generates a provenance record at build time, signs it, publishes it alongside the artifact, and then. nothing checks it at consume time. The verification step is never implemented. The records accumulate in a registry, neatly formatted, perfectly signed, completely ignored.

This is common. It happens because signing and publishing are done by a platform team or a security team, and verifying is expected to be done by a deployment team or an operations team, and the hand off is never enforced. The artifact can be downloaded, the provenance record bypassed, and a modified artifact substituted. The verification step that would catch this never runs.

The closed loop requires both ends:
At publish time: the build system generates the provenance record, signs it, and publishes it in a way that binds it to the artifact by digest. If the artifact changes, the signature no longer matches.
At consume time: before the artifact is used, installed, deployed, pulled into a container, a verification step checks that valid, matching provenance exists and that it meets the policy (right source, right pipeline, right commit range, right signer identity). If provenance is absent or invalid, the operation is rejected, not warned about.

The word "rejected" is not negotiable. A gate that warns and continues is not a gate. It is a logging statement. Security controls that default to "pass with noise" get ignored in the exact incident where they matter, high pressure production deploys under time pressure, where the operator dismisses the warning to get the deploy done.

Fail closed means: no provenance, no deploy. Invalid provenance, no deploy. Expired signature on a provenance record that cannot be re verified against the log, no deploy. The friction is deliberate. The friction is the point.

The key management problem.

Classical signing works like this: you generate a key pair, a private key you keep secret and a public key you distribute. You sign with the private key. Anyone with the public key can verify. This is the model used by PGP, by code signing certificates, by container image signing historically.

The problem is the private key. It has to live somewhere. "Somewhere" is almost always:
A CI secret, which means it lives in the CI platform's secrets store and is injected as an environment variable into every build.
An HSM or KMS, which requires an operator, rotation procedures, access policies, and audit trails.
A file on a developer's laptop, which is fine for open source personal projects and disastrous for organizational signing.

Long lived private keys have a lifecycle problem. They get rotated infrequently because rotation is painful. They accumulate in places, old secrets stores, forgotten S3 buckets, git history bloopers, because developers treat them like passwords and paste them around. A key that was compromised six months ago and has been used to sign every artifact since is indistinguishable, from the signature alone, from a key that was never compromised. All the signatures check out. The artifacts might be perfectly clean. Or they might not. You cannot tell.

The rotation story is also painful. If you rotate the signing key, you have to re sign historical artifacts or they become unverifiable. If you do not rotate, you accumulate risk. There is no good answer within the long lived key model.

Keyless signing and the transparency log.

The keyless signing approach, pioneered and popularized by the Sigstore project, inverts the key management model. Instead of a standing secret key that you generate once and protect forever, each signing operation gets a fresh, short lived key pair that is tied to an identity proof and is discarded after use. There is no standing private key to steal.

The mechanism works conceptually like this:
The signer authenticates to an identity provider. In a CI context this is typically an OIDC token, a short lived, cryptographically signed assertion issued by the CI platform that says "this is workflow W running in repository R at commit C on behalf of organization O." This is not a long lived credential. It is valid for minutes, scoped tightly to the current job.
A certificate authority issues a short lived signing certificate. The signer presents the OIDC token to a certificate authority that is part of the keyless signing infrastructure. The CA verifies the OIDC token's authenticity and issues a signing certificate that embeds the identity claims, the workflow identity, the repository, the ref. This certificate is valid for a very short window.
The signer signs the artifact using the ephemeral key. The signature is created. The ephemeral private key is then discarded, it is not stored, it is not archived, it has no future use.
The signature and certificate are recorded in a transparency log. This is the piece that makes the whole system auditable over time. The transparency log is an append only, cryptographically tamper evident ledger, think a blockchain in its structural properties, not its governance model. Every entry that goes in gets a signed timestamp called a signed certificate timestamp (SCT). Once written, entries cannot be altered or deleted without breaking the log's internal consistency. The log is public.

The verification step works in reverse:
Retrieve the artifact's digest.
Look up the signature and certificate in the transparency log by digest.
Verify that the log's record of this signature is consistent (the SCT is valid, the log inclusion proof checks out).
Verify the signing certificate chains up to the trusted CA.
Check that the identity embedded in the certificate matches the expected policy, right repository, right branch, right workflow definition.
Verify the signature over the artifact.

If all six steps pass, you have not just confirmed that the bytes are intact (that is step 6 alone, what hashes give you). You have confirmed that the artifact was signed by an entity with a verifiable identity, that the signing event was logged publicly at a specific time, and that no one has tampered with the record since.

The transparency log solves several problems the long lived key model cannot:
Key compromise is detectable after the fact. If an attacker stole a long lived key and used it to sign artifacts, the signatures are valid and you cannot tell. With a transparency log, every signing event is recorded publicly. A security team monitoring the log would see unexpected signing events, signatures from the right key but at the wrong time, from the wrong workflow, for artifacts that were never legitimately built. The log makes the attacker's activity visible.
There is no long lived key to steal from CI. The secret that was at risk, the signing key in CI secrets, no longer exists.
Historical records are stable. You do not need to re sign old artifacts when identities change. The log entry is a permanent record of what was signed and by whom.

This is the sigstore style approach. Cosign (the artifact signing tool), Fulcio (the certificate authority), and Rekor (the transparency log) are the three components of the open source Sigstore stack. The specific toolnames are less important than the architectural pattern: ephemeral keys, identity bound certificates, append only public log.

Attestations: signed claims attached to artifacts.

An attestation is a signed statement that makes a specific claim about an artifact. Provenance is one kind of attestation, the claim is "this artifact was built from this source by this pipeline." But attestations are a general mechanism for any machine verifiable claim you want to attach to an artifact:
"This SBOM describes the components in this artifact."
"This artifact passed vulnerability scanning as of this date, with these findings."
"This container image was not run as root during its build."
"This artifact was reviewed and approved by at least two engineers."

Each attestation is structured data, typically following the in toto Attestation Framework, which specifies how the subject (what the claim is about, identified by digest), predicate (the claim itself), and statement wrapper are structured. The statement is then signed, and the signature can be verified against the signer's identity the same way provenance can.

This matters because it lets you build a layered policy. The verification gate does not just check "does provenance exist?" It can check "does provenance exist, is there a matching SBOM attestation, and does the SBOM attestation show no critical CVEs were present at build time?" Each claim is independently signed and independently verifiable. You can add new attestation types to your pipeline over time, and the verification policy can evolve to require them.

The relationship between SBOM (covered in rung 7) and attestations is worth noting: an SBOM you generate but do not sign and attach as an attestation is documentation. An SBOM packaged as a signed attestation tied to a specific artifact digest is machine verifiable evidence. The same bytes of SBOM content, signed and attached, become a security control rather than a report.

The enforceable gate: fail closed or do not bother.

A verification gate is a step in your deployment path, before a container image is pulled into production, before a package is installed in a build environment, before an artifact is promoted to a release channel, that checks provenance and attestations against a policy and refuses to proceed if the check fails.

The policy has at least these components:
Existence check: provenance must be present. An artifact with no provenance is rejected.
Signature validity: the signature on the provenance must verify against a trusted public key or against a trusted certificate authority and transparency log.
Identity check: the signer identity must match a policy, only artifacts built by this GitHub org, in this repository, on the main branch or a release tag, using this workflow definition.
Freshness and log consistency: for keyless signatures, the transparency log entry must be present and consistent.
Predicate policy: for SLSA style provenance, the build type, build config digest, and source commit must match expectations.

The gate is typically implemented in one of two places:
At the container runtime level: admission controllers in a Kubernetes cluster that inspect the image's attestations before allowing the pod to start. Policy engines like Open Policy Agent or Kyverno can enforce this.
At the deployment pipeline level: a step in your CD pipeline that calls a verification tool before deploying. This is simpler to implement and does not require Kubernetes specific infrastructure, but it depends on the deployment pipeline itself not being compromised.

Both are useful. Defense in depth suggests having both where possible. An admission controller provides a hard runtime backstop even if a deployment pipeline step is bypassed. The pipeline step provides fast feedback and actionable errors earlier in the flow.

The critical design decision is what happens on failure. A control that logs and continues is documentation, not security. The gate must be configured to block. This is not a default in most tools, most default to audit mode (warn and log) to reduce friction during rollout. Audit mode is appropriate as a temporary migration state, not as a permanent configuration. The migration plan is: audit mode to build visibility, tune the policy until the false positive rate is near zero, then switch to enforce mode and do not turn it back.

The workflow (copy this).

This is the publish then verify loop. Run it for every release artifact your team produces and consumes.

On the publish side (CI pipeline, at release time):
Build the artifact in a clean, isolated environment. Record the source commit digest. The build should be repeatable from the same inputs.
Compute the artifact digest (SHA 256 or better) over the artifact before it is pushed. This is the identifier that binds all subsequent provenance and attestation records to this artifact.
Generate provenance. Your CI platform or build tooling produces a provenance record in a structured format (SLSA provenance predicate is the current standard format). The record includes: source repo and commit, build workflow reference and its own commit, build platform, artifact digest, timestamp. Do not write this by hand, use tooling that produces it from the build context automatically, because manual records are easy to forge.
Sign the provenance using keyless signing. Your CI job authenticates via its OIDC token. A short lived certificate is issued binding the signing key to the workflow identity. The provenance record is signed. The signature and certificate are submitted to the transparency log. You receive back a log entry reference (a signed timestamp and inclusion proof).
Push the artifact to its registry. The artifact, the provenance attestation, and any additional attestations (SBOM, vulnerability scan results) are pushed together, linked by the artifact's digest.
Record the transparency log entry reference as part of your release metadata. This is the receipt that proves the signing event was logged.

On the consume side (before any deployment or install):
Retrieve the artifact by digest, not by tag. Tags are mutable. A tag can be silently updated to point to a different digest. If you pull by digest, the bytes you get are the bytes you asked for.
Retrieve the provenance attestation associated with the digest from the registry.
Verify the signature. For keyless signatures: verify the certificate chains to the trusted CA; verify the certificate was valid at signing time; verify the log inclusion proof confirms the event was recorded; verify the signature over the provenance record.
Evaluate the policy. Check that the signer identity matches expectations (right repo, right branch, right workflow). Check that the source commit in the provenance is on an expected branch or tag. Check that the build platform matches. Check any additional attestation requirements.
Fail closed on any failure. If provenance is absent: reject. If signature is invalid: reject. If identity does not match policy: reject. Do not emit a warning and continue. Do not offer a flag that skips verification in production. Log the failure with enough context to investigate, then stop.
Proceed only on full pass. Record the verification result in your deployment audit log, artifact digest, provenance record reference, log entry reference, policy version, timestamp.

Produce the artifact.

The lesson handle is an explainer with diagram of the publish verify loop. Here is the canonical form, a structured explainer you can drop into a team wiki, an architecture doc, or an onboarding guide for a new platform team member.

Pitfalls.

Pitfall 1: Signing but never verifying
The tell: your CI pipeline produces signed attestations, they accumulate in your registry, and no deployment step ever reads them. The signed artifacts and the unsigned ones behave identically. A compromised artifact would pass every deployment check because there are no deployment checks.
Fix: implement the verification step before implementing the signing step, or at the same time. An unverified signature is not a security control, it is latent documentation. Audit mode counts as "never verifying" for operational purposes, set a hard deadline to switch to enforce mode.

Pitfall 2: Verification that warns instead of blocks
The tell: your admission controller or pipeline gate is in audit mode because "we didn't want to break anything during rollout." Rollout ended eighteen months ago. The mode was never changed. Engineers have stopped reading the warning logs.
Fix: treat audit mode as a time limited migration state with an explicit sunset date on the day it is enabled. When audit mode is active, the alert should be "this policy will begin blocking in N days, fix these failures." When the date arrives, switch to enforce and do not revert under pressure. Document the revert procedure as requiring a security approval, not an incident response click.

Pitfall 3: Long lived keys reintroduced for convenience
The tell: the platform team set up keyless signing, but one team found the OIDC flow too complicated for their pipeline, so they generated a key pair, put the private key in a CI secret, and are signing manually. Their artifacts technically have signatures. The signatures are not keyless. The private key is sitting in a secrets store, rotated never.
Fix: keyless signing infrastructure should be the path of least resistance, not the compliant but inconvenient option. If a team is reinventing the wheel, the abstractions are wrong, provide a reusable pipeline step or action that handles the OIDC/keyless flow. Treat long lived signing keys in CI secrets as a policy violation requiring remediation.

Pitfall 4: Trusting a "verified" badge without checking what was verified
The tell: your deploy workflow calls a verify command, gets back a green checkmark, and promotes the artifact. No one has ever read what the verification policy actually requires. The policy was set to "any valid signature from any signer" during initial setup and was never tightened. An artifact signed by an attacker from a forked repository with a valid keyless signature would pass.
Fix: verification is only as good as the policy. Review the policy as carefully as you review the verification code. The policy must specify: allowed signer identities (repo, organization, workflow), allowed branches or refs, and required attestation types. "Valid signature" without identity constraints is not a policy.

Pitfall 5: Provenance covering the artifact but not its inputs
The tell: your provenance record faithfully records the source commit and the build workflow, but the build fetches dependencies at runtime from a public registry without pinning, and the provenance does not record which versions were resolved. Two builds from the same source commit can produce different artifacts if upstream dependencies change between builds.
Fix: provenance for the artifact is a start. Complete provenance covers the inputs, the lockfile digest, the resolved dependency set, any external resources fetched during build. Combine provenance with a build time SBOM (rung 7) to get full input coverage. For highest assurance builds, move toward hermetic builds where all inputs are fetched from a controlled mirror before the build starts, so the full input set is enumerable.

Pitfall 6: Pull by tag instead of digest
The tell: your verification workflow verifies provenance for, then in the same workflow pulls to deploy it. Between verification and pull, a tag update (intentional or by a TOCTOU attack) points latest at a different digest. You verified one artifact and deployed another.
Fix: pin artifact references to digest in every step that follows verification. Verify, store that digest, pull. If the digest does not match what you verified, fail. This is a small operational discipline with outsized security impact.

Terms used.
Provenance: A structured, machine readable record of where an artifact came from, source repository, commit, build pipeline, build inputs, signed so that the record cannot be altered after the fact without invalidating the signature.
Attestation: A signed statement making a specific claim about an artifact, identified by digest. Provenance is one type of attestation. Others include SBOM attestations, vulnerability scan results, or policy compliance records.
Signing: The act of applying a cryptographic signature to a data object using a private key, such that anyone with the corresponding public key (or access to the transparency log) can verify the signature's authenticity and detect any tampering with the signed data.
Verification: The act of checking a signature against a trusted key or certificate, confirming that the signed data has not changed, and evaluating the signer's identity against a policy. Verification without an enforce mode gate is not a security control.
Keyless signing: A signing approach where no long lived private key is generated or stored. Instead, each signing event uses a short lived ephemeral key tied to a verifiable identity (typically an OIDC token), signed by a CA, and recorded in a public transparency log. The private key is discarded after signing; there is no standing secret to steal.
Transparency log: A public, append only, cryptographically tamper evident ledger that records signing events. Each entry is stamped with a signed timestamp and inclusion proof. Because the log is append only and the integrity of each entry can be verified by any third party, unauthorized signing events are observable by monitoring the log.
Short lived credential: A token or certificate valid for a very short duration (minutes), issued for a specific purpose and automatically expiring. Contrasts with long lived credentials (API keys, signing keys) that persist and accumulate risk over time.
OIDC identity: An identity assertion issued by an OpenID Connect identity provider. In CI contexts, the CI platform issues a short lived OIDC token scoped to the current job, containing claims like the repository, workflow, ref, and organization. Used in keyless signing as the proof of identity that the certificate authority verifies before issuing a signing certificate.
Admission gate / fail closed: A policy enforcement point that refuses to allow an action to proceed unless all required checks pass. "Fail closed" means the default on any check failure is rejection, not a warning that allows the action to continue.
SLSA (Supply chain Levels for Software Artifacts): A framework that defines levels of supply chain integrity assurance, specifying what provenance must contain and how it must be generated and protected at each level. Provides a vocabulary and progression for improving artifact provenance over time.
Integrity hash: A cryptographic digest (typically SHA 256 or similar) computed over an artifact's bytes. Confirms that the bytes have not changed since the hash was taken. Does not confirm anything about who produced the artifact or under what conditions.
SBOM (Software Bill of Materials): A structured inventory of all components, libraries, and dependencies that make up a software artifact. When signed as an attestation, it becomes machine verifiable evidence of an artifact's composition at build time.
Digest pinning: Referencing an artifact by its content hash rather than by a mutable identifier like a tag or version string. Ensures that the exact artifact you verified is the one you deploy or install.
CI/CD pipeline: The automated system that builds, tests, and deploys software. A primary target for supply chain attacks because it has access to secrets, build inputs, and distribution channels. Provenance generated within a pipeline is only as trustworthy as the pipeline itself, see rung 9.
Blast radius: The scope of damage an attack can cause. In provenance and signing contexts, a compromised long lived signing key has a blast radius spanning every artifact signed with that key since its compromise, potentially months or years of releases.

Going deeper.

Read:
The SLSA specification (slsa.dev) for the authoritative vocabulary around provenance levels, build types, and verification requirements. The framework documentation explains what a provenance predicate must contain at each level without requiring you to read implementation code.
The Sigstore project's conceptual documentation on keyless signing, Fulcio's certificate issuance model, and Rekor's transparency log structure. Focus on the architectural concepts, how identity, certificates, and log entries relate, before diving into tool specific CLI flags.
The in toto Attestation Framework specification, which defines the general structure (subject, predicate, statement) that most modern provenance and attestation tooling follows.

Practice:
Instrument a real CI workflow to generate provenance using the tooling available for your platform (most major CI platforms have native or first party support for SLSA provenance generation). Publish it alongside an artifact to a test registry.
Write a verification step for that artifact that fails loudly when provenance is absent. Test the failure path deliberately, remove the provenance record and confirm the gate blocks.
Enumerate all the places in your current deployments where an artifact is consumed without provenance verification. Rank them by blast radius (most privileged deployment first) and build a migration plan.

Bridge to rung 9:
Provenance and signing prove that a specific artifact came from a specific pipeline in a verifiable way. But the provenance record is only as trustworthy as the pipeline that generated it. Rung 9 asks the harder question: what happens when the pipeline itself is compromised? A hostile CI runner, a tampered workflow definition, a dependency injected into the build environment before the artifact is produced, these attacks all happen upstream of where provenance is recorded. Securing the pipeline means treating the entire source to build to distribution chain as a series of tamper points, each of which needs its own hardening: pinned action references, least privilege secrets, ephemeral runners that cannot carry state between jobs, and egress control that limits what a build can contact. Rung 9 maps those tamper points and the defenses for each.


Part 13. Securing The Pipeline Itself.

Lesson 9, Securing the Pipeline Itself.
The highest value target isn't your code: it's the machine that builds, signs, and ships it, and most teams leave it wide open.

Tier: Expert Lesson handle: A pipeline tamper point audit table (source becomes build becomes distribution), with the control that closes each point and two hardening changes implemented, before/after threat picture included.

Intuition.

Imagine a car factory. Raw steel arrives at the loading dock, travels through stamping and welding and paint and assembly, and exits as a finished vehicle into a shipping lot where carriers pick it up and deliver it to dealers.

Every lesson up to this point has been about inspecting the steel before it arrives, making sure the supplier didn't send you contaminated sheet metal (the dependency audit), verifying the supplier's certification is real (provenance and signing), knowing exactly which coil of steel went into which car (SBOM). Solid, necessary work.

But now ask: what if someone tampered with the assembly line itself?

They could swap a component at the loading dock before the steel ever reaches your station, a malicious commit slipping through an unreviewed branch, or a dependency install script that runs the moment a package is fetched. They could walk onto the factory floor and reprogram a welding robot, a compromised CI runner that injects a step between your legitimate build stages. Or they could swap a finished car in the shipping lot before the carrier picks it up, an artifact replaced after your build verified it clean.

The assembly line is your CI/CD pipeline. The factory floor is your build environment. The workers and robots are your actions, scripts, and runners. For the first eight rungs of this ladder you assumed, had to assume, that the factory itself was honest. This rung stops making that assumption.

Once you stop assuming the pipeline is trustworthy, you start asking a different set of questions: Who can push to this pipeline's definition? What does each step execute, and where did that code come from? What secrets can any given job see? Can a build step phone home? What happens after the artifact leaves the build machine? These questions have concrete, answerable, actionable forms, and answering them is what separates a team that discovered a compromise in their SBOM from a team that discovered it in a breach notification.

What's actually happening.

The SLSA style threat model: source becomes build becomes distribution.

SLSA (Supply chain Levels for Software Artifacts) gives a name to a threat model that experienced security engineers had been working through informally for years. The core insight is that a software artifact passes through three distinct phases, source, build, and distribution, and at each phase, an attacker can tamper with it in ways that the next phase inherits without knowing.

Source is everything that feeds the build: your own code, the pipeline definition itself (the YAML or Groovy or HCL describing what the build does), and the dependencies your code declares. Tamper points at source include a malicious commit merged through a bypassed review process, a branch protection rule that has an exception for a compromised account, a dependency update that looks routine but carries a payload, or, critically, a change to the pipeline definition file itself. That last one is frequently overlooked: a CI configuration file in your repo is code, and it executes with whatever privileges the runner was given. A pull request that adds a single line to a workflow file is a pull request that proposes to execute arbitrary code inside your build environment.

Build is the phase most people picture when they think "CI." The runner checks out your source, fetches dependencies, runs tests, compiles, packages. Tamper points at build are numerous and interesting. A compromised runner that has persistent state from a previous job can leak secrets to the current one, or modify the filesystem between steps in ways your build doesn't detect. A pipeline action or container image referenced by a mutable tag (like or ) can be silently swapped, the tag now points to different code than it did yesterday. A dependency install during the build executes lifecycle scripts in your build environment, where your secrets are in scope. An injected environment variable or intercepted network request can alter a build step's behavior without touching a single line of your source. And if untrusted code from a public fork is checked out and executed in the same job context that has access to repository secrets, the entire "run only trusted code with secrets" invariant collapses.

Distribution is what happens after the artifact is built and before a consumer installs or deploys it. Tamper points here are less about the build system and more about the artifact store: a registry that doesn't enforce immutability on tags, an artifact bucket where access control is broad, a release pipeline that copies artifacts through intermediate storage without re verifying integrity. This is where a signed artifact provides the most visible value, an artifact whose signature was generated at build time will fail verification if anything was swapped afterward, but the signature only helps if someone is checking it at install or deploy time.

The value of naming these three phases explicitly is that it forces you to think about handoffs. The transition from source to build is a handoff: the runner fetches source from somewhere, and "somewhere" is a trust boundary. The transition from build to distribution is a handoff: the artifact leaves the build machine and enters a registry, and that transition is also a trust boundary. Hardening means hardening the handoffs, not just the steady state operations inside each phase.

Each handoff between source, build, and distribution is a trust boundary an attacker can tamper at.

Hardening the building blocks: digest pinning for pipeline components.

In rung 4 you learned to pin your application dependencies to exact versions. The same logic applies, with even greater force, to the pipeline's own building blocks.

When your workflow file references a GitHub Action by a mutable tag, you are making a runtime dependency on whatever code that tag currently points to. Tags can be moved. The maintainer of that action could be compromised, push new code, and move the tag forward; your next build runs the new code without any change to your workflow file. You would not see it in a diff. You would not be alerted. The action could exfiltrate your secrets, modify your build output, or inject code into your artifact, and the only signal would be a slightly longer build log.

The fix is digest pinning: reference the action by its immutable commit SHA or image digest rather than a mutable tag. The reference (a full commit hash) cannot be moved. If the action maintainer is compromised and pushes new code, the tag moves but your pinned SHA does not, your build continues to run the version you audited and trusted. When you want to update, you do so deliberately, review the diff, and update the SHA.

The same logic applies to container base images. A workflow step that runs or is running whatever the registry currently serves for that tag, which can change. Pinning to the image digest  makes the build deterministic and tamper resistant at the base image level.

Digest pinning for pipeline components is one of the highest leverage hardening changes available because it closes a tamper point that most teams haven't thought about. Your application dependencies might be perfectly locked; your pipeline actions might be running arbitrary updated code on the same runner where those locked dependencies live.

Least privilege and short lived credentials.

When a CI job runs, it typically has access to credentials, tokens to push to the artifact registry, deploy keys to push to a staging environment, API keys for cloud resources, the repository's own GITHUB TOKEN. The question is: which credentials does each job actually need, and how long do those credentials live?

The principle of least privilege applied to CI means each job gets exactly the access required to perform its defined task and no more. A job that runs tests needs to read source code. It does not need write access to the registry, deploy permissions to production, or read access to secrets used by the release job. A job that builds and pushes an image needs write access to the registry. It does not need deploy credentials.

When credentials are scoped broadly and live long, a compromise of any one job becomes a compromise of everything that credential can reach. When credentials are scoped narrowly and expire quickly, the blast radius of a compromise is bounded by what that specific job was allowed to do during its short window.

Short lived credentials come from identity based issuance rather than stored static secrets. Rung 8 introduced OIDC based keyless signing; the same mechanism, a CI job presents its OIDC identity token, a cloud provider or registry verifies it and issues a short lived access token scoped to a specific operation, applies broadly to cloud access. A job that needs to push to a cloud artifact registry can authenticate via OIDC and receive a token that expires within the job's lifetime. There is no stored static API key in your repository's secrets store. There is nothing to rotate, nothing to leak through a mis scoped secret, and nothing that outlives the job.

For secrets that cannot yet be replaced with OIDC, a third party API key, a deployment credential, the discipline is: scope the secret to the minimum necessary access, reference it only in the jobs that need it, and never let it be printed to logs.

Ephemeral isolated runners.

A persistent runner is a machine (real or virtual) that runs multiple jobs over its lifetime. Between jobs, it retains state: files left in a workspace directory, environment variables not fully cleared, processes running in the background, cached credentials. A job that runs on a persistent runner inherits the residue of every previous job that ran on the same machine.

The attack scenario is straightforward: a malicious build step, whether injected through a compromised action, a dependency install script, or a tampered workflow, writes something to the persistent runner's state. The next job that runs on that runner, possibly from a different repository or a different branch, picks up that state. If that subsequent job has secrets in scope, those secrets are now exposed.

Ephemeral runners solve this by destroying and rebuilding the runner environment for each job. A fresh virtual machine (or container) is created, the job runs, and the environment is destroyed, full stop. Nothing persists between jobs. There is no residue to exploit.

The isolation dimension is equally important: each job runs in an environment that cannot see the memory, filesystem, or network state of any other concurrently running job. This matters most when you are running jobs for multiple repositories or multiple branches on the same infrastructure.

The tradeoff is cost and startup time. Ephemeral runners are slower to start and more expensive per job than a pool of persistent runners. This is a real tradeoff, not a hypothetical one. The right answer is not "always ephemeral everywhere" but "ephemeral for any job that has access to secrets or produces artifacts that will be signed or deployed." Test jobs that run on isolated branches without secrets can afford more risk; release jobs that push to production cannot.

Lock down lifecycle scripts.

Rung 5 covered the lifecycle script attack surface in the context of a hostile package arriving at a developer machine. The same surface exists inside CI, and it is often more dangerous there, because the CI environment has credentials in scope that a developer machine might not.

When your build runs (or the equivalent in any ecosystem that supports install time scripts), it executes the postinstall scripts of every package in the tree. Those scripts run with the same permissions as the CI job. They can read environment variables, write to disk, make network requests. A package that slips a malicious postinstall into a CI build has everything it needs to exfiltrate secrets.

The practical hardening steps: use a strict install command that respects the lockfile and does not fetch unexpected packages ( in npm, with a locked requirements file in Python). Disable lifecycle scripts where the ecosystem allows it, npm supports for cases where no package in your tree actually needs a postinstall. Run the install step in a container or job that has access only to the secrets it needs, not to the full set of deploy credentials. Treat the install step as a trust boundary, not a transparent preamble to the real build.

The broader point is that a build job is a sequence of code execution events, not all of which are visible in your workflow file. Fetching dependencies, running tests, and invoking a build tool all involve executing code you did not write and may not have reviewed. The threat model needs to account for all of them.

Egress control.

Rung 6 named the phone home as the primary mechanism of exfiltration: a malicious package makes an outbound network connection to an attacker controlled endpoint, carrying secrets it found in the environment. Every control discussed in rung 6, bounding the secrets exposed to a job, treating secrets as short lived, reduces the value of a successful phone home. Egress control tries to prevent the call from connecting at all.

A CI runner with unrestricted outbound internet access can reach any endpoint an attacker registers. A CI runner whose network egress is constrained to a known allowlist cannot. This is a strong control because it is largely decoupled from what the malicious code tries to do: it doesn't matter how clever the obfuscation is, how the payload was staged, or how many layers of indirection the exfiltration uses, if the runner cannot reach the attacker's endpoint, the call fails.

Implementing egress control for CI typically involves running jobs in a network environment where outbound traffic passes through a proxy or firewall. The allowlist needs to include your dependency registries, your artifact stores, your cloud provider's APIs, and not much else. Unknown outbound connections can be logged and alerted on even if they are not blocked, providing visibility without the operational friction of a hard block. A minimal allowlist config is nothing more than a short, named list:

The friction of implementing egress control is real and organization specific. The allowlist management requires ongoing work as your build's legitimate network needs change. Some organizations start with logging only and move to blocking over time as the allowlist stabilizes. The key is directional: movement from "unrestricted" toward "constrained" reduces the attack surface at every increment, even if a full strict allowlist is a future state rather than day one reality.

Egress control and secret scoping are the two controls that most directly defeat the exfiltration scenario. If a malicious package runs in a build environment and finds nothing worth exfiltrating, or finds something worth stealing but cannot reach any external endpoint, the attack fails even if the malicious code executes. This is defense in depth working as intended.

Generate provenance in pipeline.

Rung 8 covered the mechanics of signed provenance: what an attestation is, how keyless signing works, and how a verification gate at install or deploy time closes a loop that hashes alone cannot close. This rung is about where provenance generation fits in the pipeline and what it requires from the build environment.

Provenance is most trustworthy when it is generated as close to the build as possible by a component that is not the build itself. The ideal is a build platform that generates and signs attestations automatically, without requiring the build steps themselves to participate, the platform observes what happened and attests to it independently. When your platform doesn't offer this natively, the next best thing is a dedicated step at the end of the build that generates an attestation using the job's OIDC identity (as covered in rung 8), attaches it to the artifact, and pushes both to the registry together.

The provenance record captures: what source commit was built, what build system ran the build, when, with what inputs. It is the foundation for a consumer asking "did this artifact come from the build I expected, built the way I expected?" A signed SBOM attached to the same release artifact extends this to "and does its component inventory match what I should see for this build?"

Generating provenance in pipeline also creates an observable audit trail. If a build is later found to have produced a tampered artifact, the provenance record will either not exist (suspicious), not verify (evidence of tampering), or will verify but will point to a source commit that contains the malicious change (traceability). None of these outcomes are comfortable, but all of them are dramatically better than "we don't know when the artifact was modified or by whom."

Insider and self hosted runner risk.

The threat model so far has largely assumed an external attacker introducing malicious code through the supply chain or through a compromised upstream. The insider dimension is different: a team member with legitimate access to the pipeline definition, the runner configuration, or the secret store can make changes that are harder to detect because they originate from trusted identities.

The mitigations are structural rather than trust based. Pipeline definition changes should require review from a second party, just like application code changes. Secret access should be scoped and auditable, who accessed what credential, when, and from which job. Build artifacts should carry provenance that an insider couldn't easily fabricate without leaving traces. Separation of duties between "can merge to main" and "can approve releases" adds a layer that a single compromised account cannot bypass.

Self hosted runners are a specific version of this risk. A self hosted runner is infrastructure you manage, not infrastructure managed by your CI provider. If that runner is persistent, shared across repositories, or accessible to a broader set of team members than your cloud managed runners, it carries higher risk. The most dangerous combination is a self hosted runner that processes pull requests from public forks: the fork's code runs on your infrastructure, in your network, on a machine that may have residual state from other jobs.

The standard mitigation for public fork contributions is to run CI for untrusted PRs in an isolated environment with no access to repository secrets, and to require a trusted maintainer to approve the run before it proceeds on any environment that has secrets in scope. The practical form of this in most CI systems is a "fork PR" workflow mode that runs a limited subset of checks automatically (linting, unit tests without credentials) and gates the full build and deploy suite on explicit maintainer approval. This is not primarily a technological control, it is a policy enforced by workflow configuration.

Ranking by leverage: the expert move.

You will rarely harden everything at once. The expert move is to rank tamper points by leverage and fix the highest ones first.

Leverage has two components: how likely is exploitation of this tamper point (given your threat model, your exposure, the effort required), and how severe is a successful exploitation (what does an attacker gain). A tamper point that is easy to exploit and gives an attacker full secret access ranks higher than one that requires sustained access and produces only partial information.

A rough ranking for most teams, ordered from highest to lowest leverage:
Untrusted PR code running with secrets in scope. Exposure to public fork code with credentials is a near certain exploit path for any determined attacker who can open a pull request. The fix is policy level and relatively low friction to implement correctly.
Unpinned pipeline actions and base images. Easy to fix (digest pinning), closes a silent swap vector, and is fully under your control regardless of ecosystem.
Broad or long lived credentials. Reduces blast radius for every other tamper point; OIDC based issuance removes an entire class of stored secret risk.
Unrestricted egress. Strong control against the exfiltration scenario; harder to implement cleanly but incrementally valuable.
Persistent non ephemeral runners for sensitive jobs. Higher operational cost to fix but eliminates cross job state leakage.
Lifecycle scripts on install in the build environment. Meaningful surface, but mitigated in part by a clean lockfile and the other controls above.

This ranking is not universal. A team running entirely on managed ephemeral runners has already solved item 5; a team with no public contributors has a lower exposure on item 1. The point is to apply the ranking exercise to your specific pipeline, not to adopt a generic priority list uncritically.

The workflow (copy this).

Goal: Audit a real (or realistic) CI pipeline against the source becomes build becomes distribution threat model. Produce a tamper point inventory, rank by leverage, implement the two highest leverage changes, and write the before/after threat picture.
Map your pipeline stages. List every stage in your CI/CD pipeline from source checkout through artifact publication. For each stage, note: what code executes, where that code came from, what credentials are in scope, and what the stage writes out.
Walk the three phases and identify tamper points. For source: who can push to the pipeline definition file? Are branch protections enforced consistently, including for the workflow YAML? For build: are actions and base images pinned by digest or by mutable tag? Do install steps run lifecycle scripts with secrets in scope? Are runners ephemeral? Can build steps make arbitrary outbound connections? For distribution: can a published artifact be overwritten after signing? Is the artifact store access controlled?
For each tamper point, note the current control (or absence of one). Be honest about partial controls, "we have branch protection but the team lead account is an exception" is a tamper point, not a closed one.
Score each tamper point by leverage. Likelihood (given your threat model): High / Medium / Low. Severity (what an attacker gains if exploitation succeeds): Critical / High / Medium / Low. Rank by combined score, tiebreaking toward ease of fix.
Select the two highest leverage items. For each, write a specific implementation plan: what you will change, in which file or configuration, and what the after state looks like. Be concrete, "pin all actions in to commit SHAs" is actionable; "improve pipeline security" is not.
Implement the first change. Make the change, verify the build still passes, and document the before/after threat picture for that tamper point: what was possible before, what is prevented after, and what the residual risk is.
Implement the second change. Same documentation discipline.
Produce the artifact (see below).
Schedule a follow up. A tamper point audit goes stale as the pipeline evolves. Put it in your threat model review cadence, at minimum, any significant change to the pipeline or credential architecture should re run the relevant section of this audit.

Produce the artifact.

The artifact for this lesson is two parts: a tamper point audit table, and a before/after threat picture for the two hardening changes you implemented.

Pitfalls.

Pitfall 1: Pinning application dependencies but not pipeline building blocks
The tell: your is locked, but your workflow files say and your base image says. You have locked the passengers but left the airplane's autopilot on automatic update.
Fix: Treat every external reference in your workflow files and Dockerfiles with the same scrutiny as an application dependency. Pin by SHA or digest. Use a tool that opens update PRs when you want to advance the pin.

Pitfall 2: Standing broad credentials in CI secrets
The tell: your repository has a CLOUD ADMIN KEY secret available to every job, set once and rotated annually at best. Any compromised build step has admin access for the duration of the key's lifetime.
Fix: Scope credentials to the minimum access required for the specific job that needs them. Where the platform supports it, replace long lived static keys with OIDC based short lived tokens. Audit which jobs actually reference which secrets.

Pitfall 3: Reusing persistent runners for sensitive jobs
The tell: your self hosted runner pool is "three beefy VMs that we restart monthly." Multiple repositories run on the same runner. A test job and a release job share an environment.
Fix: Use ephemeral runners for any job that has access to credentials or produces signed/deployed artifacts. Cloud managed ephemeral runner pools are available from most CI providers and eliminate the residue problem entirely. For self hosted runners where ephemerality isn't feasible, isolate sensitive jobs to a dedicated runner pool that runs only those jobs.

Pitfall 4: Unrestricted egress treated as a convenience, not a risk
The tell: build jobs can reach any IP on port 443. The reasoning is "we need to pull packages and reach cloud APIs." This is true but does not require the full internet.
Fix: Start with logging rather than blocking if blocking is too operationally heavy. Identify the legitimate outbound destinations your builds require and build the allowlist incrementally. Moving from "unrestricted" to "logged" to "allowlisted" is a progression, and each step is more secure than the last.

Pitfall 5: Running untrusted PR code with secrets in scope
The tell: your CI runs the same workflow for pull requests from forks as for pushes to main. You've never thought about it because "we don't have public contributors." Until you do, or until someone creates a fork.
Fix: Create a separate, secrets free workflow for PR triggers that covers the fast feedback checks (lint, unit tests). Gate anything that needs credentials on a trigger that only fires for trusted code: push to a protected branch, or explicit maintainer approval.

Pitfall 6: Treating self hosted runners as inherently safer than cloud runners
The tell: "we use self hosted runners so we control the environment", stated as a security advantage without further analysis. Self hosted runners are under your control, but they also carry risks that managed runners don't: persistent state, network access to internal resources, and broader team access to the runner configuration.
Fix: Apply the same threat model to self hosted runners as to any other build infrastructure. Treat persistence, network access, and access control as explicit design decisions with explicit justifications, not defaults.

Terms used.
SLSA (Supply chain Levels for Software Artifacts): A framework for describing the integrity of a software artifact in terms of the trustworthiness of the source, build, and distribution phases that produced it.
Source / build / distribution model: The three phase decomposition of how software is produced: source (code and pipeline definition), build (the environment and process that produces the artifact), and distribution (how the artifact reaches consumers).
Tamper point: A specific location in the source becomes build becomes distribution chain where an attacker could introduce a modification that propagates into the final artifact.
Digest pinning: Referencing an artifact (container image, action, package) by its immutable cryptographic digest rather than a mutable tag, so that a tag move cannot silently change what is fetched.
Least privilege: The principle that every component and credential should have exactly the access required for its defined function, and no more.
Short lived credential: A token or key that expires within a narrow window (minutes to hours) rather than persisting indefinitely, limiting the window of usability if stolen.
OIDC identity: An identity assertion issued by an OpenID Connect provider (such as a CI platform) that can be exchanged for short lived access tokens at cloud providers or registries without storing long lived static keys.
Ephemeral runner: A CI runner environment that is created fresh for each job and destroyed on completion, eliminating cross job state and residue.
Self hosted runner: A CI runner operated on infrastructure you manage rather than infrastructure provided by your CI platform; carries unique risks around persistence, network access, and access control.
Lifecycle script (postinstall): Code that a package manager executes automatically during dependency installation; a vector for install time attacks when run in a build environment with credentials in scope.
Network egress: Outbound network traffic from a build environment; constraining it limits an attacker's ability to phone home with exfiltrated secrets.
Phone home / exfiltration: An action taken by malicious code to send sensitive data (environment variables, credentials, source code) to an attacker controlled external endpoint.
CI/CD pipeline: The automated system that fetches source, builds artifacts, runs tests, and publishes or deploys the results.
Provenance: A signed record of the origin and build circumstances of an artifact: what source commit was built, on what platform, when, and with what inputs.
Attestation: A signed document making a claim about an artifact, that it was built from a specific commit, that it passes a specific policy, that it contains a specific SBOM.
Blast radius: The scope of damage achievable if a given credential, runner, or build step is compromised.
Insider risk: The threat posed by someone with legitimate access to a system using that access in unauthorized ways.
Trust model: The explicit set of assumptions about what entities are trusted, to what degree, and under what conditions, the foundation that a security posture is built on.
Admission gate / fail closed: A verification step that blocks progression (to the next build stage, or to deployment) if verification fails; defaults to blocking rather than allowing on error.
Friction vs assurance: The tradeoff between the operational cost of a security control (time, complexity, manual steps) and the assurance it provides; the expert task is calibrating this tradeoff per control rather than applying uniform friction.

Going deeper.

Read:
The SLSA specification (slsa.dev) is the authoritative source for the three phase threat model this lesson works through. Reading the threat model section gives you the vocabulary to discuss pipeline security with other engineers and auditors in a shared frame.
The OpenSSF Scorecard project evaluates open source repositories against a set of supply chain security checks, including several that map directly to the hardening practices in this lesson. Reading its checks gives you a concrete external benchmark.
Your CI platform's documentation on OIDC integration and permission scoping is the practical implementation reference. GitHub Actions, GitLab CI, and CircleCI each have their own OIDC token documentation; the concepts transfer, the syntax differs.

Practice:
Audit one real pipeline you own against the tamper point table structure in this lesson's artifact. Don't start with the most critical pipeline, start with one where you can afford to make changes quickly and learn the shape of the exercise before applying it to production.
Implement digest pinning for actions in one workflow file and verify that the build still passes. Then configure Dependabot or Renovate to watch those SHAs and open update PRs. This two step gives you hardening plus a sustainable maintenance path.
If your platform supports it, convert one static credential to OIDC issuance. The operational process of doing this once makes all subsequent conversions much faster.

Bridge to Rung 10:
Rung 9 hardens a single pipeline against its specific tamper points. Rung 10 asks: how do you make these practices consistent across every pipeline in an organization? The move from individual pipeline hardening to organization scale enforcement introduces new problems: how do you detect when a new pipeline is created without the controls you've established? How do you enforce a standard without becoming a bottleneck? How do you build a trust model with verification as an admission gate rather than a recommendation? How do you rehearse a compromise runbook before you need it? Rung 10 is the architect's view: designing supply chain security as a system with observable guarantees, not a checklist that teams try to follow.


Part 14. The Architect.

The Architect: Supply Chain Security as an Enforced Organizational System.
The question shifts: not "can I apply this technique?" but "does this hold across the whole org, under deadline pressure, when something goes wrong at 2 a.m.?"

Tier: Master Lesson handle: A one page supply chain security architecture for an org, the trust model (allowed sources, provenance to deploy, where the verification gate sits and how it fails), how SBOMs are produced and retained, a step by step incident response runbook for a disclosed compromised shipped dependency, and explicit notes on friction vs assurance tradeoffs and which guarantees are aspirational today.

Intuition.

Imagine a city that builds well because it has one extraordinarily careful master builder. Every house she touches is done right: the foundations are deep, the wiring is inspected, the load bearing walls are correctly placed. But when she retires, or when the city doubles in size and she is spread thin, buildings start failing. The knowledge lived in one person's head, and the system depended on her being present.

Now imagine a city with building codes, permit offices, and inspection checkpoints. A new contractor who has never met the master builder still cannot pour a slab without a passing soil test and a signed permit. The electrical work cannot be covered until an inspector signs off. A certificate of occupancy is withheld until the final walkthrough passes. No single person needs to be present at every site. The standard is enforced structurally, not personally.

That is the difference between supply chain security as a practice you apply and supply chain security as an organizational system. Every technique on rungs 1 through 9, lockfile integrity, vulnerability triage, namespace defense, blast radius bounding, SBOM generation, provenance signing, pipeline hardening, is valuable. But each of these, alone, is the careful master builder. Someone who knows the technique applies it when they remember to, skips it when under pressure, and leaves a gap whenever they move to a different team. The architect's job is to embed those techniques into the system so they run whether or not any individual remembers.

There is also the fire drill problem. A city that has never run a fire drill will improvise badly when a real fire starts. The suppression equipment may be there, the exits may be correct, but people will freeze, routes will be blocked, and the incident will take three times as long to contain as it should. Supply chain incidents work the same way. If you have never practiced the response path, from "we just got a disclosure" to "we know exactly which releases are affected, we have rotated the credentials the malicious package could have touched, and we have a clean rebuild running", you will improvise badly at 2 a.m. with a room full of panicking stakeholders. The runbook and the rehearsal are not optional polish. They are load bearing.

What's actually happening.

The trust model: which sources are allowed, and what must an artifact carry to deploy.

A trust model is a written, enforced statement of what your organization accepts as trustworthy and under what conditions. Without it, trust is implicit and inconsistent: different teams make different calls, often based on convenience, and nobody has a canonical answer to "where are we allowed to pull packages from?"

A minimal trust model for a software organization covers three questions.

Allowed sources. Which registries and artifact stores are permitted? Most organizations settle on a private registry proxy, an internal mirror that pulls through to the upstream public registry, applies policy checks, and caches results. Packages that pass policy are cached; packages that fail are blocked. This single chokepoint is far more governable than every developer pulling directly from the public internet. The internal proxy also gives you a place to enforce namespace routing: packages in your private namespace resolve internally and never go to the public registry, which is the primary defense against dependency confusion attacks (covered in rung 5). The trust model states this explicitly: registry.internal.example.com is the allowed source; direct public registry access from CI is not.

What provenance an artifact must carry to deploy. This is where signing and attestations from rung 8 become organizational policy rather than optional practice. An artifact that reaches your deployment gate must have a provenance attestation, a signed record of where it was built, from which source commit, by which pipeline, at which time. The gate verifies this attestation before allowing the deploy to proceed. An artifact without a valid attestation is blocked. This sounds simple but requires two things that organizations often lack: a build system that consistently generates and signs provenance, and a deployment gate that consistently checks it. Both halves must be in place for the policy to have teeth.

The boundary of internal versus external. Not all artifacts are packages from a public registry. Your trust model also covers container base images, build tool binaries, internal shared libraries, and third party SDKs delivered outside the standard package ecosystem. Each category needs an explicit rule: where is the allowed source, what integrity check is required, and what provenance is expected? Leaving categories uncovered leaves gaps that attackers or accidents can walk through.

The trust model is a living document, not a one time exercise. As your stack evolves, new artifact categories appear. The model needs a review cadence, typically tied to major architecture changes and at least annually, and an owner who is accountable for keeping it current.

Verification as an admission gate, not advice.

This is the load bearing architectural distinction of the whole ladder, and it is worth stating bluntly: advice gets ignored; gates block.

If your SBOM tooling generates a report that a developer could review before deploying, that review will not happen consistently. Under deadline pressure, under oncall exhaustion, under the assumption that someone else already checked, the review gets skipped. This is not a character flaw; it is how humans behave under pressure, reliably and predictably, across every organization that has ever tried to make security a manual review step.

An admission gate is structurally different. The gate sits in the deployment path, in CI, in the artifact registry, in the Kubernetes admission controller, in the release automation, and it returns a binary result: pass or block. If the artifact lacks a valid provenance attestation, the deploy does not proceed. If the SBOM scan shows a critical severity, reachable vulnerability in a component with no available patch, the deploy does not proceed without an explicit exception approved through a tracked process. The human decision is required for the exception, not for the common case.

Fail closed behavior matters here. A gate that fails open on error, that allows a deploy when it cannot reach the attestation verifier, is not a gate; it is a speedbump with a sign that says "ignore me during outages." A gate that fails closed on error blocks the deploy when verification is unavailable. This creates operational friction (a build system outage blocks deploys), which is why the gate design must be paired with operational reliability for the verification infrastructure. The design choice is explicit: you accept that a verification system outage blocks deploys, because the alternative is that attackers can always bypass verification by causing the verifier to be unavailable.

There is a spectrum here, and the right point on that spectrum depends on the risk profile of what you are deploying. A team shipping a static marketing site has a different threat model than a team shipping the authentication service. The architect's job is to set the gate to match the actual risk, not to apply a single maximum security policy everywhere (which will be routed around) or a single permissive policy everywhere (which provides no assurance).

SBOMs per release, retained.

An SBOM produced once and discarded is a compliance checkbox, not a security tool. The security value of an SBOM is retroactive: when a disclosure arrives six months after a release shipped, you need to be able to answer "which of our releases in production contain this component at this version?" in minutes, not days.

The architecture requires that SBOMs are generated at build time, not inferred from manifests, but recorded from the actual resolved dependency tree as the build ran. This matters because the manifest derived SBOM reflects intent; the build time SBOM reflects reality. If a developer ran a local build with a different lock than the CI build, or if a transitive dependency was resolved differently due to a registry state change between two builds, the manifest derived SBOM will not catch it. The build time SBOM will.

Retention means two things: storage and accessibility. Storage means the SBOM for every release is kept in a content addressed artifact store, linked to the release it describes by a deterministic reference, typically the artifact digest. Accessibility means the tooling to query "which releases contain component X at version Y" is in place and practiced. A well stored SBOM that requires custom scripting to query under incident conditions is better than nothing, but the time to build the query tooling is before the incident, not during it.

The SBOM schema, CycloneDX or SPDX, matters less than consistency. Pick one, mandate it across the organization, and build your tooling on top of it. Teams using different schemas create a query problem: to answer "are we affected?" across the fleet, you need either a translation layer or a normalization step. Eliminating that inconsistency is an architectural decision made once rather than a per incident headache.

Provenance attestations are the complement to SBOMs. Where the SBOM answers "what is in this artifact?", the provenance attestation answers "where did this artifact come from?", the source repository, the commit SHA, the pipeline run, the build environment. Together, SBOM plus provenance gives you the full picture: a complete inventory of components and a verifiable chain of custody. Generating both by default, for every release, is the baseline the architecture should enforce.

Incident response: the hard part.

Every other section of this lesson is about preventing bad things. This section is about what happens when prevention fails, because it will, eventually. A disclosed vulnerability will affect a component you ship. A package in your supply chain will be compromised. A build artifact will turn out to have come from a tampered source. The question is whether you respond with a practiced, effective plan or with frantic improvisation.

A supply chain incident response runbook has five phases, and the order matters.

The five phase incident response sequence, rotation happens before or alongside the rebuild, never after.

Phase 1: Inventory. The first question is "which of our releases contain the affected component at the affected version?" With retained SBOMs and working query tooling, this takes minutes. Without them, it takes hours or days of manual archaeology through lockfiles, container image manifests, and build logs, during which you do not know your blast radius, cannot make a good triage decision, and cannot communicate accurately to stakeholders. This is the phase that validates or exposes the SBOM retention decision.

Phase 2: Blast radius assessment. Once you know which releases are affected, you assess what those releases expose. Which environments are they running in? What secrets, credentials, and network access did the compromised component have access to during builds and runtime? This assessment follows the blast radius model from rung 6: a compromised package that ran during an isolated build with no access to production credentials is a very different situation from a compromised package that ran in a CI pipeline with access to deploy keys and production API tokens. The assessment output is a prioritized list of actions, not a uniform "patch everything."

Phase 3: Credential rotation. Before you rebuild, you rotate any credentials that the affected component could have touched. This is not optional and it is not sequenced after the rebuild. The reason is that if the component was malicious and did exfiltrate credentials, those credentials are already compromised regardless of whether you patch. Rebuilding without rotating credentials leaves the attacker's foothold in place. Rotation comes first, or in parallel with the rebuild, never after.

The rotation scope is determined by the blast radius assessment. If the affected component ran in CI with access to a deploy key, that deploy key is rotated. If it ran with access to a secrets manager path, those secrets are rotated. Over rotating, rotating things that were definitely not in scope, is acceptable. Under rotating because you are not sure is not.

Phase 4: Rebuild from clean. Once credentials are rotated, you rebuild the affected artifacts from a known clean source, a source commit that predates the compromise, or a patched version that has been verified. "Rebuild from clean" is not the same as "rebuild from the same inputs." If the compromise was in the supply chain, your previous inputs are suspect. The rebuild should use the updated, clean version of the affected component, should run through the same attestation and verification pipeline as any other release, and should produce a new SBOM and provenance record for the clean release.

Phase 5: Retroactive verification and postmortem. After the immediate incident is resolved, you close the loop. Did your verification gates catch this? If not, why not, was it a gap in the trust model, a gate that failed open, an SBOM that didn't include transitive dependencies? The postmortem should produce specific changes to the architecture, not vague commitments to "do better." Each identified gap gets an owner and a deadline.

The runbook is not valuable as a document. It is valuable as a practiced sequence. Organizations that rehearse incident response, even as a tabletop exercise, walking through a hypothetical "this package was disclosed as compromised, go", discover gaps in their tooling, ambiguities in their escalation paths, and missing automation before a real incident. The rehearsal should happen at least annually and after any significant change to the build or deployment architecture.

Friction vs assurance: the real engineering tradeoff.

Every security control you add creates friction. A verification gate adds latency and a new failure mode to the deploy path. A mandatory SBOM generation step adds build time and a dependency on SBOM tooling. A private registry proxy adds an internal service that must be maintained, that can have outages, and that developers must route through. A provenance signing step adds signing infrastructure and key management.

Friction is not inherently bad. Some friction is the point, the friction of a gate that blocks an unverified artifact is exactly what the gate is designed to create. But friction has a real cost, and that cost must be weighed against the assurance the control provides. More importantly, friction that is perceived as unreasonable or arbitrary gets routed around. Developers who cannot ship because a verification system is flaky will find ways to bypass the verification system, and once a bypass exists it tends to persist.

The practical design principles for managing friction:

Automate the common case. The path for a standard, verified, policy compliant release should have no manual steps that a developer needs to care about. SBOM generation, provenance signing, and gate verification should all happen inside the pipeline without developer intervention. Friction should be reserved for exceptional cases, when a gate triggers because something unexpected was found.

Make exceptions explicit and tracked. When a gate blocks a deploy, the path to proceed despite the block should exist but should require an explicit, tracked decision by an authorized person. This keeps the gate from becoming a complete blocker while preserving the audit trail and making exceptions visible rather than silent.

Stage controls to match risk. A test environment should have lighter controls than production. An internal tool with no customer data exposure has a different threat model than a customer facing payment service. Controls calibrated to the actual risk are more likely to be accepted and maintained than a single maximum security policy applied everywhere.

Fail safe, not fail open. When a control cannot function, the verifier is down, the SBOM store is unreachable, the signing service is degraded, the default should be to block (fail safe) rather than to allow (fail open). This creates operational pressure to keep the supporting infrastructure reliable, which is the correct pressure to create.

Measure and prune. Controls that create friction without providing assurance should be removed. If a gate is triggering on every build due to a class of false positives, and developers have learned to dismiss it without reading it, the gate is providing noise, not assurance. Measure the alert to action ratio of each control. Gates with a high dismiss rate without action are candidates for tuning or removal.

Real vs aspirational guarantees.

One of the most important things an architect can do is be honest, internally and externally, about which of the organization's security guarantees are enforced and which are aspirational. Conflating the two is a form of self deception that creates surprise during incidents.

An enforced guarantee is one that the system prevents violations of structurally. If no artifact can be deployed without a valid provenance attestation because the deployment gate checks and blocks, that is an enforced guarantee. If the policy says provenance attestations are required but the deployment gate only logs a warning when one is missing, that is an aspirational goal dressed up as a guarantee.

Common aspirational goals that get described as enforced:
"All our builds are reproducible", unless you regularly verify this by rebuilding and comparing digests, you do not actually know this.
"Our SBOMs are complete", SBOM tooling varies in its coverage of transitive dependencies, native code, vendored assets, and bundled resources. "Complete" is hard to verify and easy to overclaim.
"We verify provenance for all artifacts", if some artifact categories (base images, build tool binaries, internal SDKs) are excluded from the verification requirement, the guarantee does not cover those categories.
"We would detect a compromised package quickly", detection depends on alert coverage, monitoring of the artifacts you actually deploy, and the ability to correlate anomalous behavior to a specific component. These are genuinely hard to achieve consistently.

The way to manage this honestly is to maintain an explicit list of what is enforced (with the specific mechanism), what is monitored but advisory (with the specific monitoring), and what is a stated goal without current enforcement. This list should be reviewed at least annually, and it should be part of the postmortem output whenever an incident exposes a gap between claimed and actual assurance.

The master habit: verify current tooling, not a remembered snapshot.

The supply chain security field moves fast. Standards that were emerging when you designed your architecture may be mature and broadly supported now. Tooling that was the best available option two years ago may have been superseded. Specifications like SLSA add new levels and update their requirements. SBOM schema versions evolve. Signing infrastructure that required complex key management has been simplified by keyless signing approaches. Transparency log implementations have matured.

The master habit is to verify the current state of the field rather than operating from a remembered snapshot. Before making a significant architectural decision, choosing an SBOM format, implementing a signing scheme, selecting a verification tool, read the current documentation and the current state of the relevant specifications. Do not rely on a talk you watched, a blog post you read, or even a previous version of this guide. The field has probably moved.

This is especially important for guarantees about what a given control actually provides. SLSA, for example, makes specific claims about what each level of its framework prevents and what it does not. The details of those claims matter, and they change as the framework evolves. An architect who implements "SLSA level 2" based on a two year old understanding of what that means may be providing different assurances than they think.

The practical implementation of this habit: when reviewing or updating the trust model (at least annually, and after major architecture changes), spend time reading current primary sources, not summaries, not secondhand accounts, for the key tooling and standards in use. Note anything that has changed. Update the architecture accordingly.

The workflow (copy this).
Define the trust model. Write down: which registries and artifact stores are the allowed sources. What provenance an artifact must carry to proceed to each environment. What artifact categories exist and which rules apply to each. Assign an owner and set a review cadence.
Place the verification gates. For each environment promotion (dev becomes staging becomes production), identify the gate location in the pipeline or deployment tooling. Define the gate behavior: what it checks, what constitutes a pass, and critically, what it does when it cannot perform the check (fail closed or fail open, default to fail closed). Document the exception process: how does a blocked deploy get unblocked, who can approve, and how is the exception tracked?
Mandate SBOM and provenance generation. Add build time SBOM generation to every release pipeline. Add provenance attestation signing. Define the output format (CycloneDX or SPDX, pick one and be consistent). Define the retention policy: where SBOMs are stored, how they are linked to release artifacts, and how long they are kept. Verify that the SBOM tooling covers transitive dependencies, not just direct dependencies.
Build and test the query tooling. Before you need it under incident conditions, build and test the query: "which releases in production contain component X at version Y?" Run this query against a real past release to verify it works. Time the query. If it takes more than a few minutes on a known good dataset, the tooling needs improvement before you depend on it under pressure.
Write the incident response runbook. The runbook should cover the five phases: inventory (SBOM query), blast radius assessment (what did this component have access to?), credential rotation (what must be rotated and in what order?), rebuild from clean (what is the rebuild path and how is the clean artifact verified?), and postmortem (what gaps did this reveal?). The runbook should name specific tools, specific query commands, and specific escalation contacts, not vague process descriptions.
Rehearse the runbook. Run a tabletop exercise: pick a hypothetical "this package was disclosed as compromised at this version," walk the team through the runbook, and note every point where you hit a missing tool, an unclear decision, or an absent piece of information. Fix those gaps before the next rehearsal.
Tune friction. Audit each control for its friction to assurance ratio. Automate the common case so developers do not need to think about verification in the normal path. Review any controls that are generating a high rate of dismissals without action, those are noise, not signal. Adjust gate thresholds and exception processes to match the actual risk profile of each environment.
Document what is enforced vs aspirational. Maintain a written list of each security property, whether it is enforced (structural), monitored advisory, or aspirational stated goal. Review this list during the annual trust model review and after every postmortem.
Verify current tooling before major decisions. When updating the architecture, read current primary sources for relevant standards and tooling. Do not operate from a remembered snapshot.

Produce the artifact.

The artifact for this lesson is a one page supply chain security architecture document plus an incident response runbook. Below is a template; fill in the bracketed sections for your organization.

Pitfalls.

Pitfall 1: Verification as advice, not a gate.
The tell: the pipeline generates an SBOM scan report and posts it to a Slack channel, or attaches it as a build artifact that someone could download. Deploys proceed regardless of what the report says.
Fix: Move the check inside the deploy path and make it blocking. The report is still useful for human review, but the deploy cannot proceed without a machine verified pass. If a blocking gate is not yet feasible, document this honestly as aspirational.

Pitfall 2: No retained SBOMs, incident response is archaeology.
The tell: when asked "which of our production releases contain this component at this version?", the answer begins with "we'd have to look through the lockfiles in each release branch." This takes hours to days, during which you don't know your blast radius.
Fix: Mandate build time SBOM generation and retention from this point forward. Build and test the query tooling before you need it under pressure. Accept that the gap in historical coverage exists and plan accordingly.

Pitfall 3: Controls so heavy developers route around them.
The tell: there is a well known internal workaround for the security gate, a flag, an environment variable, a service account with elevated permissions used during deploys, and most teams use it routinely. The gate is bypassed more often than it blocks.
Fix: Audit the bypass rate. A gate that is bypassed routinely is providing false assurance. Tune the gate to reduce false positives, automate the common case path so the gate is invisible when passing, and make the bypass require an explicit tracked exception rather than being a one line workaround.

Pitfall 4: Conflating aspirational with enforced.
The tell: the security documentation says "all our builds produce verified SBOMs" but the SBOM generation step is in a script that developers run locally before release, and some releases don't have SBOMs because the developer forgot or was in a hurry.
Fix: Audit each stated guarantee against its enforcement mechanism. For each one, ask: what technically prevents a policy violation? If the answer is "nothing, it relies on the developer remembering," update the status to aspirational and add a work item to implement enforcement.

Pitfall 5: Trusting a remembered snapshot of fast moving tooling.
The tell: the architecture document references a specific tool or standard version without a "last verified" date, and when you check, the tool has had significant changes, the standard has been updated, or the recommended approach has shifted substantially.
Fix: Add "last verified against current documentation" dates to every tooling reference in the architecture document. Make field checking current primary sources a required step in the annual trust model review.

Pitfall 6: No rehearsed incident path.
The tell: the incident response runbook exists as a document but has never been walked through as an exercise. When a real disclosure arrives, the team opens the runbook for the first time under pressure, discovers the SBOM query command is wrong, the credential rotation scope is ambiguous, and the escalation contact has left the company.
Fix: Run a tabletop exercise. It does not need to be elaborate, a one hour meeting where someone plays "this package was compromised, go" and the team walks the runbook step by step, noting every gap. Fix the gaps before the next rehearsal. Annual cadence is the minimum; quarterly is better for high risk pipelines.

Terms used.
Trust model, A written, enforced statement of what sources and artifact types an organization accepts as trustworthy, under what conditions, and what provenance an artifact must carry to proceed through each stage of the pipeline.
Admission gate / fail closed, A checkpoint in the pipeline or deployment path that blocks progression when a required check fails. "Fail closed" means that if the gate cannot perform the check (due to an outage or error), it defaults to blocking rather than allowing.
Provenance, A signed, verifiable record of where an artifact came from: which source repository, which commit, which pipeline run, and which build environment produced it.
Attestation, A signed statement about an artifact, most commonly a provenance attestation (recording where the artifact was built) or a policy attestation (recording that a specific check passed). Attestations are cryptographically bound to the artifact they describe.
SBOM (Software Bill of Materials), A structured inventory of every component in a software artifact, including name, version, and origin, in a standard machine readable format such as CycloneDX or SPDX.
Build time vs manifest derived SBOM, A build time SBOM records the actual resolved dependency tree during the build; a manifest derived SBOM infers the components from the package manifest without running the build. Build time SBOMs are more accurate.
CycloneDX, An SBOM standard maintained by OWASP, designed for security use cases with strong support for vulnerability data and component relationships.
SPDX, An SBOM standard maintained by the Linux Foundation, originally focused on license compliance and expanded to cover security use cases.
Signing, Attaching a cryptographic signature to an artifact or attestation so that any party with the corresponding public key (or access to a transparency log entry) can verify authenticity and detect tampering.
Keyless signing, A signing approach in which ephemeral short lived signing keys are generated for a specific pipeline run, bound to a verifiable workload identity (typically via OIDC), and recorded in a transparency log, eliminating the need to manage long lived signing keys.
Transparency log, An append only, publicly auditable log of signing events. Verifiers can check that a signature was recorded in the log at the time of signing, making retroactive key compromise detectable.
SLSA (Supply chain Levels for Software Artifacts), A framework of graduated security requirements for the software build process, organized into levels that each provide progressively stronger guarantees about source integrity, build integrity, and provenance.
Verification, The process of checking that an artifact's integrity hash, provenance attestation, and/or SBOM match expected values and were signed by a trusted identity.
Reproducible build, A build process that, given the same source inputs and build environment, always produces bit for bit identical output, allowing independent verification that a shipped artifact matches the claimed source.
Digest pinning, Referencing a dependency or base image by its cryptographic content hash (digest) rather than a mutable tag, ensuring that the exact same content is always retrieved.
Supply chain attack, An attack that compromises software not directly, but by compromising a dependency, build tool, registry, or other element the target software trusts.
Dependency confusion, An attack in which a malicious package with the same name as a private internal package is published to a public registry, exploiting registry resolution order to cause the malicious version to be installed instead of the private one.
Blast radius, The scope of damage that a successful attack can cause, which systems, credentials, data, and downstream services are exposed.
Incident response runbook, A documented, step by step procedure for responding to a specific class of security incident, written in advance and rehearsed so that the response is practiced rather than improvised.
Rebuild from clean, The process of rebuilding a release artifact from a known uncompromised source and dependency set, producing a new artifact that replaces the potentially compromised one.
Friction vs assurance, The tradeoff between the operational burden a security control imposes and the actual assurance it provides. Controls with high friction and low assurance tend to be routed around; the goal is controls with high assurance and as little friction as possible for the common case.
Least privilege, The principle that a process, user, or system component should have access only to the resources it needs to perform its function, and no more.
Ephemeral runner, A CI/CD build runner that is created fresh for each job and destroyed after completion, ensuring no state persists between builds that could be exploited by a compromised job.
OIDC identity, An identity token issued by an OpenID Connect provider, such as a CI platform's built in OIDC issuer, that a workload can present to request short lived credentials or sign attestations, replacing long lived static secrets.
Registry routing / scope routing, Configuration that directs package name resolution for a given namespace or scope to a specific registry, used to ensure private packages always resolve to the internal registry and never to the public one.
Tamper point, A location in the source to build to distribution pipeline where an attacker could introduce unauthorized changes: the source repository, the build system, the artifact store, the registry, or the distribution mechanism.
CVE, Common Vulnerabilities and Exposures; a standardized identifier for publicly disclosed security vulnerabilities.
GHSA, GitHub Security Advisory; GitHub's advisory database for vulnerabilities in open source packages, which feeds into tools like Dependabot and osv scanner.
Reachability, Whether a vulnerable code path in a dependency is actually exercised by the way the depending application uses the package. A vulnerability in code your application never calls has lower effective risk than one in a hot path.

Going deeper.

Read:
The SLSA specification at slsa.dev, read the current version directly rather than secondhand summaries; the level definitions and their specific guarantees are detailed and have evolved.
The Sigstore documentation (sigstore.dev) covers keyless signing, Fulcio (the certificate authority), Rekor (the transparency log), and Cosign (the signing and verification tool) as a complete system.
The CycloneDX specification at cyclonedx.org and the SPDX specification at spdx.dev, for the format details you will need when building SBOM tooling and query infrastructure.
NIST SP 800 204D and related NIST guidance on software supply chain security provides government facing framing that is also useful for understanding the broader policy landscape.
OpenSSF's Scorecard project documents automated checks for open source project security practices, useful for evaluating the health of your upstream dependencies, not just your own pipeline.

Practice:
Pick one release pipeline in your organization and walk it against the trust model template in this lesson's artifact. Identify every gap between current state and the template. Prioritize one gap to close.
Run the query: "which of our current production releases contain pick any transitive dependency?" Time it. If it takes more than fifteen minutes, you do not yet have functional incident response tooling.
Run a thirty minute tabletop: pick a real package from your dependency tree, pretend it was just disclosed as compromised, and walk your team through the five phase runbook. Note every point where the runbook breaks down.
Audit your current gate implementations: for each one, determine whether it fails closed or fails open on error. Document what you find honestly in the enforced vs aspirational table.

Bridge, capstone synthesis:
You have now climbed all ten rungs: from seeing the dependency iceberg (rung 1) and reading the lockfile (rung 2), through auditing and triage (rung 3), controlled updates (rung 4), namespace defense (rung 5), blast radius thinking (rung 6), SBOM generation (rung 7), signing and provenance (rung 8), and pipeline hardening (rung 9), to here. Each earlier rung is a component of the system you are now designing. The lockfile integrity from rung 2 is an input to the verification gate. The blast radius model from rung 6 is the framework for the incident response assessment. The SBOM from rung 7 is the tool that makes Phase 1 of the runbook fast. The provenance from rung 8 is what the admission gate checks.

The master insight is that none of these techniques is sufficient alone, and together they are only sufficient if they are connected into an enforced system with honest accounting of what is actually working. The architect's job, your job, at this rung, is to hold the whole system in view: to see the gaps between rungs, to notice when advice has been mistaken for enforcement, to rehearse the failure path before it becomes real, and to keep verifying the current state of the field rather than coasting on a remembered map of territory that keeps shifting.

The field will keep moving. Standards will mature. Tooling will improve. New attack patterns will emerge and new defenses will follow. The master habit is not to know all of it, it is to have a system that stays current, fails safe, and responds well when something inevitably gets through.


Part 15. Debug.

Supply Chain Security: Debugging at Staff Level.
When the code is innocent and the compromise came through something you trusted, a taxonomy of how the supply chain fails, the first fifteen minutes triage order, how to bisect the search space, the classic nightmare bugs, the false trails that eat afternoons, and when a staff engineer stops root causing and stabilizes instead.

Debugging a supply chain problem is not like debugging your own program. Your program fails because of your code; a supply chain failure comes through code you never wrote, never read, and often can't see, a transitive dependency six levels down, a package that runs at install time before your program starts, a build tool that changed under a mutable tag, an artifact that isn't the one you tested. The defining trait is that the fault lives outside your source and often outside your awareness, and the symptom surfaces far from, sometimes in an entirely different environment from, its cause. This playbook assumes the vocabulary of the concepts ladder, the dependency iceberg, lockfile and integrity hashes, advisories and reachability, typosquatting and dependency confusion, the phone home and blast radius, SBOMs, provenance, the SLSA source becomes build becomes distribution model, and the instruments on the tools page. The staff skill is not knowing more scanners; it is knowing where to look first and why that order, and knowing when to stop investigating and shrink the blast radius instead.

How this layer fails.

The characteristic failure modes of the supply chain are specific, and naming them is half the battle:
The invited intruder. Nothing broke your front door, a package inside your trust boundary went hostile: a maintainer account was compromised and published a poisoned release, a legitimate package was sold to a bad actor, or a dependency's own dependency turned. The code you wrote is innocent; something you already trusted betrayed you.
Install time detonation. The payload runs during install, via a lifecycle/postinstall hook, before a line of your program executes, which means the compromise owns your laptop and your CI runner at install time, not run time. The failure has already happened by the time you'd think to look at your app.
Name resolution attacks. You got a package you didn't mean to: a typosquat (a name one keystroke off a real one) or dependency confusion (a public package shadowing your private internal name because the resolver preferred the public source or a higher version). You didn't typo anything in the confusion case, the namespace itself was undefended.
Integrity drift. The bytes you installed aren't the bytes the author published, a swapped package in transit, a compromised registry, a mirror serving different content. This is the one class the integrity hash does catch, which is exactly why a hash mismatch is a loud, specific signal and not noise.
The advisory you already had. A dependency was carrying a known, disclosed vulnerability the whole time, no clever attack, just an un triaged finding or a frozen codebase running known vulnerable code with no path to a fix.
Provenance gaps. An artifact of unknown or unverifiable origin advanced toward production because nothing checked it was built by your pipeline from your source, the door left open for a swapped artifact at the distribution hop.
The shipped vs declared gap. What actually got assembled and shipped differs from what your manifest declared, vendored code, components pulled in by mechanisms the manifest doesn't capture, real resolved versions that drifted from intent. The surprise lives precisely in that gap.
Delayed / conditional payloads. The hostile code hides behind a trigger, a date, a target check, a specific environment, so it stays dormant on the maintainer's laptop and in obvious tests, and fires only later, on the right target. "It passed all our tests" is fully compatible with "it was always going to detonate in prod."

Notice how many of these are invisible in your diff and dormant in your tests. That is the defining trait of this layer: the failure originates outside your code and frequently doesn't fire when or where you're looking.

The triage sequence, the first fifteen minutes.

Order matters because it cuts the biggest branches of the search tree first, and because in this domain the first move is often containment, not investigation. Work it top to bottom and stop when a step localizes the fault:
Decide first: is this an active compromise or a passive finding? A disclosed compromised package that runs in your build or ships to users is an incident, you're on the containment clock. A newly disclosed advisory in a dependency you haven't shipped yet is a triage task. Why first: it forks the entire response into "stabilize now" versus "investigate calmly," and getting this fork wrong either wastes an emergency or under reacts to a real breach.
If it's live, scope the blast radius before you root cause. Query your SBOMs: which releases contain the compromised component, and where are they running? Then ask what that build could read, reach, and modify, secrets in scope, network egress, write access to production. Why second: in a real compromise the value of the next hour is in knowing what to rotate and rebuild, not in understanding the payload's cleverness. Blast radius drives every containment decision that follows.
Read what actually resolved and what changed, the lockfile, not the manifest. The manifest is intent; the lockfile is fact. Compare the current resolved tree against the last known good lockfile and look specifically for new or unexpected package names, not just version bumps. Why third: the payload of a confusion or typosquat attack shows up as an unfamiliar name in the resolved tree, invisible in the manifest, and a lockfile diff is the fastest way to see it.
Check for integrity drift explicitly. Did any install produce a hash mismatch, or was strict lockfile only install bypassed? A mismatch convicts transit/registry tampering specifically and points you at a completely different investigation than a hostile but authentic package. Why fourth: it's a cheap, decisive test that either names the fault class outright or exonerates the entire "swapped bytes" branch.
Locate the detonation on the timeline: install, build, run, or distribution? Install time (a lifecycle script), build time (a payload executing in CI), run time (behavior in the shipped app), or distribution (a swapped artifact) are four different worlds with four different instrument sets. Why fifth: the stage instantly narrows which tools are even relevant and which secrets were in scope when it fired.
If it's a shipped/prod symptom, verify provenance and the shipped vs declared gap. Confirm the artifact in the broken environment carries valid provenance and is the one you tested, then compare its SBOM against what you declared. A provenance gap or a shipped component the manifest never named is the smoking gun. Why last in triage: by here you've ruled out an obvious resolution attack and integrity drift, so the remaining suspect is the gap between what you declared, what you built, and what actually reached production.

The spine of this order: contain before you investigate, and check the cheapest source invisible causes, resolution, integrity, the shipped vs declared gap, before you try to understand a payload. You spend the first fifteen minutes deciding whether you're in an incident and which world the fault lives in before you spend an hour reverse engineering obfuscated code.

Localizing the fault.

The core question is always: how do I cut the search space in half here? The bisections specific to this domain:
Bisect across time (last known good lockfile). Diff the current resolved tree against the last lockfile you trusted. Everything that changed, versions and newly appeared transitive packages, is your suspect set. A single unfamiliar name in that diff often names the attack outright.
Bisect declared from shipped. Compare the manifest against a build time SBOM. Anything in the SBOM that the manifest never declared, vendored code, an unexpected transitive component, a drifted version, is where the surprise lives, and the gap collapses "what did we ask for vs what did we ship?" in one comparison.
Bisect install time from run time. Install the dependencies with lifecycle scripts disabled (or in an isolated sandbox) and watch whether the malicious behavior still occurs. If the payload fired at install and not at run, you've halved the search to lifecycle hooks; if it's run time, you're looking at the shipped code path instead.
Bisect authentic from tampered (the integrity hash). A hash mismatch means the bytes differ from what the author published, transit or registry tampering. A hash match on a hostile package means the author (or their compromised account) published the poison itself. One check separates "someone swapped it" from "the source is bad," two entirely different investigations.
Bisect direct from transitive. Determine whether the suspect package is something you declared or something pulled in beneath a declared dependency. A transitive culprit redirects the whole investigation toward which of your direct dependencies dragged it in, and often toward that intermediary's own compromise.
Bisect artifact from build. For a shipped symptom, verify whether the artifact carries valid provenance from your pipeline. If provenance is missing or invalid, the fault is at the distribution seam (a swapped artifact); if provenance is valid but the artifact is still poisoned, the compromise happened inside a legitimate build, a hostile dependency executing in CI.

The meta move: whenever you can construct an A/B where one variable differs, this tree vs the last good tree, declared vs shipped, install scripts on vs off, hash match vs mismatch, direct vs transitive, valid provenance vs not, you have a bisection, and each one halves the space.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:
The dormant / conditional payload. A compromised package sat quietly through every test and every review, then detonated later, on a date, against a specific target, in production only, because the payload gated itself to hide from the maintainer's laptop and obvious test conditions. Corner it: stop trusting "it passed our tests" as evidence of safety, because a conditional payload is designed to pass them. Reason about the untrusted input and untrusted environment paths explicitly, inspect what the package does at install and run time in an isolated sandbox rather than a normal test run, and suspect anything that behaves differently depending on when or where it runs. You've cornered it when you can show the trigger condition, not just the absence of misbehavior in your test suite.
The dependency confusion shadow. Your build pulled the attacker's public instead of your private one, because the resolver preferred the public registry or a higher version, and nothing you typed was wrong. Corner it: compare where each package resolved from, not just its name and version; the tell is an internal name resolving against the public registry. The fix is structural, not a version pin, scope and namespace internal packages and route those scopes so private names can never fall through to a public lookup. You've fixed it when the internal name provably cannot resolve anywhere but the private source, regardless of what version exists publicly.
The install time phone home in CI. Everything looks green, but a dependency's postinstall script executed in your CI runner, the crown jewel that holds deploy keys, installs updates unattended, and has broad egress, and quietly shipped secrets to an attacker endpoint before your build even compiled. Corner it: reason about blast radius at install time, not run time: enumerate what secrets were in scope and what the runner could reach on the network during install. The tell is often egress to an unexpected destination, which is why constrained egress both prevents the attack and makes it visible when something tries. You've cornered it when you can name what the install time code could read and where it could send it, and closed it by removing the secrets from that scope and cutting the egress.
The transitive culprit nobody declared. The compromised package isn't in your manifest at all, it rode in beneath a dependency of a dependency, so every search of your declared list comes up empty while the poison sits three levels down. Corner it: work the resolved tree, not the manifest, and trace the culprit upward to the direct dependency that dragged it in, that intermediary is usually where the real story is (a compromised or careless maintainer who took on the bad dep). You've cornered it when you can name the full chain from your direct dependency down to the hostile package.
The shipped but not declared component. Production is behaving in a way no code in your repo explains, because what actually shipped includes something the manifest never captured, vendored code, a component pulled in by a build mechanism, a resolved version that drifted from intent. Corner it: trust the build time SBOM over the manifest, because the SBOM records what was assembled and the manifest records what was asked for, and the difference is exactly where this bug hides. You've cornered it when the SBOM shows a component whose presence you can't explain from your declared dependencies, and traced why the build pulled it in.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The audit is clean, so we're safe." A clean audit means no known, disclosed advisory matches your versions right now. It is completely blind to the zero day, the freshly published malicious package, and the compromise delivered as a "clean" new release. Absence of known findings is not evidence of safety, and treating it as a durable property is how a fresh compromise walks straight past you.
"The integrity hash matched, so the package is fine." The hash proves the bytes are the same bytes the author published, it says nothing about whether those bytes are hostile. A hash matches a poisoned package published by a compromised maintainer account exactly as faithfully as a benign one. Integrity defeats tampering in transit; it is silent on a bad author.
"It's failing in production but passed every test, so it must be our config or infra." A dormant or conditional payload is built to pass tests and fire only in production. "Passed tests, breaks in prod" is a signature of a triggered supply chain payload as much as of a config bug, don't let the clean test run steer you away from the dependency that changed.
"We didn't typo anything, so it can't be a name attack." Dependency confusion requires no typo at all, you spelled your internal package name perfectly and the resolver handed you the attacker's public one. "Our names are correct" rules out typosquatting but not confusion; check where names resolved, not just how they're spelled.
"It's a transitive dependency, so it's not really our problem / not our fault." Transitive code runs with exactly the same privileges as direct code, it installs on your machines, executes in your CI, and ships to your users. "We didn't choose it directly" changes nothing about the blast radius; the depth in the tree is irrelevant to what the payload can reach.
"We removed the bad package, so the incident is over." If that package executed at install or build time, removing it from the tree does nothing about the secrets it already read or the backdoor it may have planted in your own shipped artifact. The dependency is gone; the credentials it exfiltrated are still valid and the poisoned artifact may still be deployed. Removal is not remediation.

The unifying lesson: in this domain, the reassuring signal is the dangerous one. Clean audits, matching hashes, passing tests, correctly spelled names, and removed packages all feel like all clears and none of them are, because the whole point of a supply chain attack is to arrive through something that looks trustworthy.

When to stop debugging.

A staff engineer knows that root causing and containing are different jobs, and that when a compromise is live, containment wins. You stop investigating the payload and stabilize when:
A compromised dependency has run in your build or shipped to users. The clock is running against exposed secrets and affected users, not against your curiosity about how the payload works. Contain first: rotate every credential the compromised build could have read (assume anything in scope is burned), pull or roll back affected releases, and rebuild from a clean, verified tree, using retained SBOMs to know exactly which releases and credentials are in scope. Understand the obfuscated payload after the secrets are dead and the bad artifact is out of production.
You can't yet tell how far it reached, and it's live. Uncertainty about blast radius is a reason to contain wider, not to keep investigating narrower. Rotate and rebuild on the conservative assumption while you scope precisely; an over rotation costs an afternoon, an under rotation costs a breach.
You've spent your triage budget without localizing a live symptom. If the first fifteen minutes didn't fork the search into a world and users or production secrets are exposed, mitigate, rotate, roll back, quarantine the suspect dependency, rather than pressing on under pressure where you'll make mistakes.

Preserve evidence while you contain, this is the part amateurs skip and regret. Before you rotate, rebuild, or purge: capture the exact resolved tree and lockfile that was live, snapshot the suspect package's contents (the payload itself, the thing you'll need to understand what it did), record the SBOM and provenance of the affected artifact, and save the build and install logs that show what ran and what it reached. Rotating credentials and rebuilding from clean can destroy the very state that explains the compromise, the malicious version may be yanked from the registry the moment it's disclosed, so if you didn't snapshot the payload you may never see it again. The discipline is: contain the exposure for users and secrets, but freeze a forensic snapshot, the package, the tree, the logs, the artifact, so the post incident analysis has something real to work from.

The staff judgment underneath all of this: your job in a live supply chain compromise is not to understand the attacker as fast as possible, it's to shrink and close the blast radius as fast as possible, and understanding is what you do once the secrets are rotated and the poison is out of production. Contain first, preserve evidence, root cause second.

See also.
Tools: the instrument panel, which instrument answers which question, and each one's blind spot.
Concepts ladder, the ten rungs this playbook stands on.
Lessons most relevant to debugging: L05: typosquatting, dependency confusion, and the hostile package L06: anatomy of a compromise, the phone home and the blast radius L07: generating and consuming SBOMs L09: securing the pipeline itself
Sibling guides: Secrets & key management CI/CD pipelines Incident response


Part 16. Tools.

Supply Chain Security: Tools.
The staff engineer's instrument panel for the software supply chain, what each instrument answers, how you actually wield it under pressure, the one power move, and the blind spot that will bite you if you trust it too far.

Every rung of the concepts ladder implies an instrument. "You run strangers' code every day" needs a way to see the resolved tree, not the declared list. "What you asked for vs what you got" needs the lockfile and its integrity hashes. "Prove where an artifact came from" needs something that verifies a signature and rejects what fails. This page is the panel behind the glass: the tools a staff engineer keeps warm so that when a dependency is disclosed as compromised at 2 a.m., the response is a query against instruments already running, not a scavenger hunt through builds nobody instrumented.

One framing before the panel. Almost none of these tools "secure your supply chain" in the way a junior imagines, there is no button that makes your dependencies trustworthy. Each answers one narrow question about what you depend on, what changed, what shipped, or where it came from. The staff skill is knowing which question you are actually asking and reaching for the instrument that answers exactly that, instead of running an audit when the real question was "what changed in this bump."

The toolbox at a glance.

Core tools, deeply.

The lockfile + strict install, the notarized manifest, not the wish list.

What it is. The committed record from rung 2 that turns loose intent ("version 4 point something") into an exact resolved fact ("4.3.1, fetched from this URL, and here is its integrity hash"), transitively, for the entire tree. Paired with a strict install mode that installs only what the lockfile says and fails on any drift between manifest and lock.

How a staff engineer actually uses it. Not as a file that gets regenerated and rubber stamped, as the integrity boundary of the whole install. The tutorial usage is "commit the lockfile so builds are reproducible." The staff usage is treating the integrity hash as an active tripwire: on every install the tooling re fetches each package and checks its bytes hash to the recorded value, so a registry or man in the middle that swapped the contents fails the install loudly instead of poisoning you silently. They run strict, lockfile only installs in CI on purpose, because CI is exactly where an unexpected dependency change should break the build, not get silently resolved and shipped. And they treat "the lockfile and manifest disagree" as a signal worth stopping for, not a nuisance to past.

The power move. Make CI's install strict and fail closed, so drift between what a developer declared and what the lockfile pins can never be papered over by a re resolve. A build that quietly re resolves ranges is a build with no integrity boundary at all; a build that refuses to install anything not in the lock is one where a tampered package announces itself.

Its blind spot. The lockfile proves the bytes are the same bytes the author published, it says nothing about whether those bytes are safe. A hash matches a malicious package just as faithfully as a benign one. Integrity verification defeats tampering in transit; it is completely silent on a hostile maintainer, a typosquat you deliberately installed, or a compromised author account that published the poison as a legitimate release.

The dependency audit, the advisory matcher, a photograph not a promise.

What it is. The scanner from rung 3 that compares the exact versions in your lockfile against a database of published advisories and reports the matches, and the alert side of Dependabot/Renovate. Each advisory is a structured claim: "versions X through Y of package Z contain this flaw, identified as this CVE or GHSA, fixed in W."

How a staff engineer actually uses it. The tool does matching; the engineer does triage, and triage is the whole skill. The tutorial usage is "run the audit and fix everything red." The staff usage brings two questions the tool can't answer: severity (how bad if exploited) and reachability (do you actually call the vulnerable path, with attacker influenced input, in a way that matters?). A critical rated flaw in code you never execute may rank below a moderate one on your request hot path. They run the audit continuously in CI and on new disclosure alerts rather than as a one time gate, because a clean audit is a photograph of this instant, not a durable property, new advisories land constantly, so "passed today" says nothing about tomorrow.

The power move. When a finding lands, spend your effort on reachability before you spend it on the bump: trace whether the vulnerable function is on any path your code actually reaches. That single judgment separates the handful of findings that genuinely expose you from the constant background hum of advisories in deep transitive dependencies you'll never touch, and it's the difference between a team that triages and a team that burns out treating every alert as an emergency.

Its blind spot. An audit only knows what's already been disclosed and cataloged. It is structurally blind to the zero day, to the freshly published malicious package that no advisory describes yet, and to a compromise delivered as a "clean" new version. It also can't judge reachability for you, it will flag a flaw in a code path you never execute with the same red as one on your hot path. Zero findings is the absence of known problems, never evidence of safety.

The lockfile diff, the change made visible.

What it is. Not a separate product but a discipline: reading the lockfile's diff in a pull request as a first class security artifact. Because the lockfile is committed, every dependency change becomes a reviewable line by line record of which versions moved and which packages entered the tree.

How a staff engineer actually uses it. As the single cheapest place to catch a hostile package before it's installed anywhere that matters. The tutorial mindset is "the lockfile churned, approve it." The staff mindset reads the diff the way a border agent reads a passport: a version bump you asked for is expected; a new transitive package you didn't ask for, appearing because some dependency's dependency pulled it in, is a thing to investigate, not wave through. This is where a dependency confusion payload or a typosquat first becomes visible as an unfamiliar name in a diff, invisible in the manifest, plain in the lock.

The power move. Train the instinct (and ideally the tooling) to flag newly appearing package names in a lockfile diff specifically, not just version changes. The scariest supply chain events show up first as an unexpected name entering the resolved tree; the reviewer who notices "why is suddenly in here?" catches the attack at the last cheap moment before install time code execution.

Its blind spot. The diff shows that a package appeared and which version, it can't tell you the package is hostile. A benign new transitive dependency and a malicious one look identical in a diff. It surfaces the thing worth investigating; the investigation itself needs the audit, the registry, and your own eyes on what the package does at install time.

The SBOM, the itemized manifest of what actually shipped.

What it is. The Software Bill of Materials from rung 7: a standard machine readable inventory (CycloneDX or SPDX) of every component inside what you built, names, versions, content hashes, the relationships between them, often licenses. The staff distinction is that a trustworthy SBOM is a build output, captured from the process that actually assembled the artifact, not a document derived by re reading the manifest.

How a staff engineer actually uses it. As an operational query target, not a compliance file to generate and forget. The tutorial usage is "produce an SBOM to check a box." The staff usage is standing up SBOMs so that when a vulnerability in some widely used library is disclosed at 2 a.m., the question "are we affected, and where?" is answered in minutes by querying inventories rather than in days by spelunking through builds. They insist the SBOM come from the build precisely because declared and shipped can diverge, vendored code, components pulled in by mechanisms the manifest doesn't capture, the real resolved versions, and that divergence is exactly where the unpleasant surprises live.

The power move. Attach the SBOM to the artifact it describes and retain it per release, so the inventory travels with the thing and you can answer "what's in this running version?" retroactively, months later, for a release you'd otherwise have to reconstruct. An SBOM you generated but can't map back to a deployed artifact answers the wrong question.

Its blind spot. An SBOM inventories what is present, not whether any of it is vulnerable or malicious, it's the input to that analysis, not the analysis. It's also only as honest as the moment and method of its capture: a manifest derived SBOM misses what the build actually pulled in, and even a build time SBOM can't see a payload that a component fetches at runtime rather than shipping in the artifact.

Provenance & verification, proving origin, and the gate that enforces it.

What it is. The signed, machine checkable statement from rung 8: "this artifact was built by this pipeline, from this source commit, with these inputs." Signing binds the claim to an identity; the sigstore style modern approach sidesteps long lived private keys with a short lived certificate bound to a verified identity and records the signature in a public, append only transparency log. These signed claims are attestations; verification is the act of checking them before you trust.

How a staff engineer actually uses it. As a closed loop, not a one sided ceremony. The tutorial usage is "sign your releases." The staff usage insists both ends exist: signing at publish time is worthless if nothing verifies at consume time, and verification is impossible if nothing was signed. They implement verification as an admission gate, the pipeline or deployment rejects an artifact whose provenance doesn't verify, rather than logging a warning developers learn to scroll past. They value the transparency log for exactly what a bare hash can't give: a public, tamper evident record of who signed what and when, with no durable private key sitting around to be stolen.

The power move. Make the failure mode you actually want explicit and enforced: an artifact with missing or invalid provenance gets rejected, not warned about. "Verified" means nothing if the verifier can be bypassed, the entire value is in the gate that says no. Wire it so the default for an unverifiable artifact is blocked deploy, and prove the gate can't be skipped.

Its blind spot. Provenance proves where an artifact came from and who built it, it does not prove the inputs to that build were themselves clean. A perfectly signed artifact built by your legitimate pipeline from your real commit can still be poisoned if a compromised dependency executed inside that build. Provenance closes the "is this the real artifact?" gap; it says nothing about whether the real artifact was assembled from a compromised source or a hostile dependency.

Registry / resolver / scope config, and the pipeline hardening view.

These two share the theme of rungs 5, 6, and 9: the attack arrives through resolution and detonates in the pipeline, so you need instruments pointed at how names resolve and what the build can reach.

The registry / resolver / scope config answers whether a private name can fall through to a public lookup and whether install is a code execution event. A staff engineer scopes and namespaces internal packages so their names can't be squatted, configures scope routing so private names resolve only against the private registry and never fall through to the public one (the exact hole dependency confusion exploits), and sets a deliberate stance on lifecycle/postinstall scripts so installing a dependency isn't an immediate arbitrary code execution event on the machine and the CI runner. Power move: close the confusion hole structurally, pin the source for internal scopes so a public package with the same name at a higher version can never win resolution. Blind spot: it governs how names resolve, not whether a correctly resolved package is benign; a legitimately installed typosquat resolves perfectly.

The pipeline hardening view is the CI configuration read through the SLSA source becomes build becomes distribution model, asking at each hop "how could someone tamper here, and what could a hostile dependency reach if it executed in this build?" The staff engineer pins the pipeline's own building blocks, actions and base images, to immutable digests so a moved tag can't swap them, grants the build least privilege and short lived credentials, runs on ephemeral isolated runners so untrusted pull request code never shares an environment with real secrets, and constrains network egress so a phone home has nowhere to call. Power move: constrain egress, it's the single control that most directly defeats the exfiltration pattern from rung 6, because even a payload that runs can't ship what it harvested if it can't reach the network. Blind spot: it hardens the build environment; it can't see a dependency that behaves perfectly in CI and detonates later on a conditional trigger in production.

Choosing under pressure.

"A dependency we ship was just disclosed as compromised." Reach first for the SBOM query, not the audit. The question is "which of our releases contain it, and where is it running?", and retained, build time SBOMs answer that in minutes while the org without them spends days reconstructing builds. Only once you know the blast radius do you rotate anything the build could have reached and rebuild from clean. Auditing your current tree tells you about today's installs; the SBOM tells you what's already in production.

"An automated dependency update PR is open and I have to decide whether to merge." Reach first for the lockfile diff, then the audit. Read the diff for new transitive names, not just the version you asked to bump, the payload of a confusion or typosquat attack rides in as an unfamiliar package, and the diff is the last cheap place to catch it before install. The audit confirms the bump actually clears the advisory you're bumping for; tests gating the merge confirm it didn't break you.

"We're setting up a new internal package / new project." Reach first for the registry and scope config, before you write a line of dependency code. Scope and namespace the internal package, and route its scope so it cannot resolve publicly, because dependency confusion is defended at setup time, not discovered at incident time. Retrofitting scope routing after an attacker has claimed your name on the public registry is far worse than an hour of config now.

"We're about to let this artifact reach production for the first time." Reach for the provenance verification gate and the pipeline hardening view together. Confirm the artifact carries valid provenance and that the gate rejects it if it doesn't, and confirm the build that produced it ran with least privilege, pinned building blocks, and constrained egress. These are the two failure surfaces, an unverifiable artifact and a tamperable build, that the lockfile, audit, and diff (all pointed at source and dependencies) never look at.

Setup that pays rent.

The staff move that separates a controlled incident from a scramble is that the incident is not the time to add instrumentation, not the SBOM, not the audit, not the provenance gate, not the egress control. Each of these must be in place before the compromise, because their whole value is capturing or constraining a moment you can't rewind. Configure these when it's calm:
Generate and retain a build time SBOM for every release, mapped to the deployed artifact. The most demoralizing sentence in a supply chain incident is "we don't know which releases contained it." An SBOM produced after the disclosure can't tell you what shipped six months ago; one retained per release answers "are we affected, where?" in minutes. This is the highest leverage pre work on the page.
Make strict, lockfile only installs and continuous auditing the CI default, not a personal habit. A build that re resolves ranges has no integrity boundary, and an audit that runs only when someone remembers protects nothing. Applied org wide, a new repo is born verifying its bytes and matching against advisories on every push.
Close the dependency confusion hole at project setup. Scope internal packages and route those scopes so private names can never fall through to a public registry. Retrofitting this after an attacker squats your name publicly is an incident; doing it in daylight is a config line.
Stand up the provenance verification gate as fail closed before you rely on it. Signing without an enforcing verifier is theater. Wire the gate so an artifact with missing or invalid provenance is blocked, and prove it can't be bypassed, during a fire is not when you want to discover the gate only warned.
Constrain build egress and scope build credentials while the system is healthy. Migrating a pipeline to least privilege and locked down egress under incident pressure is how outages happen. Do the hardening from rung 9 calmly, so that when a hostile dependency does execute in CI, there's simply little for it to reach and nowhere to phone home.
Write and rehearse the disclosed compromise runbook: inventory becomes blast radius becomes rotate becomes rebuild from clean. Response to a shipped compromised dependency should be a drilled sequence, query the SBOMs for affected releases, assess what the build could have reached, rotate those credentials, rebuild from a clean tree, not improvisation at 3 a.m. Rehearsing it once on a low stakes finding is how the real one goes calmly.

The through line: every instrument on this panel is most valuable before you need it. The SBOM already retained, the audit already running, the confusion hole already closed, the gate already rejecting, the egress already constrained, that pre work is the actual job. See debug.md for how you drive these instruments once something has already gone wrong.


Part 17. Dictionary.

Supply Chain Security, Trusting (and Verifying) Your Dependencies and Build, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English, from the basics of what ships in a dependency tree to the architecture of a fully provenance verified pipeline.
Admission gate / fail closed: A policy enforcement point in a pipeline or deployment that blocks an artifact from progressing unless it meets all verification requirements. "Fail closed" means that if the check cannot run or returns an uncertain result, the default is to block rather than allow, the opposite of a permissive default.
Attestation: A signed, machine readable statement asserting a fact about an artifact, for example, "this binary was built from this source commit by this pipeline at this time." Attestations are distinct from the artifact itself and are verified separately at consumption time.
Blast radius: The scope of damage an attacker can do once they have obtained a foothold, for example, which secrets they can read, which systems they can reach, and how many downstream users are affected. Reducing blast radius means limiting what any single compromised component can access or influence.
Build time vs manifest derived SBOM: A build time SBOM is generated by observing what actually executes during the build and what ends up in the output artifact; it is the ground truth. A manifest derived SBOM is inferred from declared dependency files (like package.json or requirements.txt) without running the build, so it may miss transitive dependencies or over report unused ones.
CI/CD pipeline: Continuous Integration / Continuous Delivery, an automated system that takes source code, builds it, tests it, and delivers or deploys the result. The pipeline is a high value target for supply chain attackers because it holds secrets, runs with elevated permissions, and touches every release.
Component inventory: The complete list of software components, libraries, frameworks, tools, runtime assets, that make up a deliverable. An SBOM is a structured, machine readable form of this inventory. Without an explicit inventory, answering "are we affected by this vulnerability?" requires manual archaeology.
Credential theft: The act of capturing secrets, API keys, tokens, passwords, signing certificates, from a compromised environment. In supply chain attacks, malicious packages target credential theft specifically because CI environments accumulate high privilege secrets that unlock registries, cloud accounts, and deployment systems.
CVE (Common Vulnerabilities and Exposures): A globally unique identifier (e.g., ) assigned to a publicly disclosed software vulnerability by the MITRE Corporation and the CVE Program. CVE IDs are the lingua franca of vulnerability tracking and appear in advisories, audit tools, and patch notes.
CycloneDX: An SBOM standard originally developed by OWASP, designed to be lightweight and tool friendly. It supports JSON and XML formats and is widely adopted in build tooling. CycloneDX and SPDX are the two dominant SBOM interchange formats.
Delayed / conditional trigger: A technique used by malicious packages to avoid detection by deferring harmful behavior until a specific condition is met, a certain environment variable is present, a particular hostname is detected, or a time threshold has passed. This defeats simple sandbox scanning that only runs the package once under neutral conditions.
Dependabot: GitHub's automated dependency update service. It monitors manifests and lockfiles for outdated or vulnerable packages and opens pull requests to update them. Dependabot can be configured to target only security advisories or to perform regular version bumps on a schedule.
Dependency confusion: An attack in which an attacker publishes a package to a public registry with the same name as a private internal package, betting that the package manager's resolution logic will prefer the public (malicious) version. This exploits the convention that public registries take precedence over private ones when scope routing is not enforced.
Dependency tree: The full graph of packages required to run a piece of software, your direct dependencies, their dependencies, and so on recursively. Even a small application can have a dependency tree hundreds of packages deep, most of which the developer has never read.
Deploy key: A cryptographic key (typically an SSH key or token) that grants a CI system access to a repository or deployment target. Deploy keys are high value secrets: if stolen, an attacker can push code or trigger deployments. They should be scoped to the minimum necessary permissions and rotated regularly.
Digest pinning: Specifying a dependency by its exact content hash (a cryptographic digest) rather than by a mutable tag or version string. When you pin to a digest, the package manager refuses to use any artifact that does not produce that exact hash, so a registry compromise or tag reassignment cannot silently swap in a different payload.
Direct dependency: A package you have explicitly declared in your manifest, you chose to depend on it. Direct dependencies are the ones you can reason about and choose to update. They are only a fraction of what actually runs.
Eager vs lazy updates: Two ends of the automated update spectrum. Eager updates apply every new version as soon as it appears; lazy updates apply only security fixes, or only updates that pass a strict policy. Eager keeps you current but increases churn and review burden; lazy reduces noise but risks falling behind on important fixes.
Ephemeral runner: A CI runner that is provisioned fresh for each job and destroyed immediately after, rather than being a persistent long lived machine. Ephemeral runners prevent secrets or malware from one job from persisting to affect future jobs, and they ensure each build starts from a known clean state.
Exact pin: A dependency declaration that names one specific version with no flexibility, for example, rather than. An exact pin means the package manager cannot silently upgrade; any version change requires an explicit change to the manifest.
Friction vs assurance: The tradeoff between how much effort a security control adds to normal development workflows and how much actual protection it provides. High friction controls that block every PR for every minor dependency bump erode trust and invite bypass; well calibrated controls add assurance at key gates without impeding daily work.
GHSA (GitHub Security Advisory): A security advisory issued and hosted in the GitHub Advisory Database. GHSAs may have associated CVE IDs or may be GitHub only advisories. Many audit tools consume the GitHub Advisory Database directly, making GHSAs the primary advisory source for npm, PyPI, RubyGems, and other ecosystems GitHub indexes.
Incident response runbook: A pre written, step by step document that guides a team through responding to a known class of security incident, in this context, a supply chain compromise. A runbook specifies who is notified, what systems are isolated, how secrets are rotated, and what evidence is preserved. Runbooks exist so that panic does not drive decisions at 2 a.m.
Install time attack surface: The window of exposure that exists when a package manager downloads and installs a package. Lifecycle scripts (postinstall, preinstall, etc.) execute arbitrary code at install time with the same privileges as the developer or CI system running the install, before any code review or static analysis has occurred.
Integrity hash: A cryptographic checksum stored in the lockfile for every resolved package. When the package manager downloads a package, it recomputes the hash and refuses to install if it does not match. This makes it detectable if a registry serves a different artifact than the one the lockfile was built against.
Keyless signing: A signing approach in which the signer does not hold a long lived private key. Instead, a short lived signing certificate is issued at the moment of signing, bound to a verifiable identity (such as a CI job's OIDC token). The ephemeral key is used once and discarded; trust is rooted in the identity provider and the transparency log rather than in the key's secrecy over time.
Least privilege: The principle that every component, a user, a CI job, a service account, a deploy key, should have only the permissions it needs to do its specific job, and no more. In supply chain security, least privilege limits what a compromised pipeline step or malicious package can do even after it executes.
Lifecycle script (postinstall): A command declared in a package's manifest that the package manager runs automatically at a defined phase of installation, commonly postinstall, which runs after the package files are written to disk. Lifecycle scripts are a legitimate feature (compiling native extensions, setting up environment) that attackers abuse to execute code at install time.
Lockfile: A machine generated file that records the exact resolved version and integrity hash of every package in the dependency tree. The lockfile converts a manifest's intentions into a reproducible, pinned snapshot. Examples, yarn.lock, Pipfile.lock, Cargo.lock.
Lockfile diff: A diff of the lockfile between two commits or two points in time. Reviewing a lockfile diff reveals exactly which packages changed version, which new transitive dependencies appeared, and which integrity hashes changed, the ground truth of what actually changed in your supply chain.
Manifest: A human maintained file that declares a project's intended dependencies and their acceptable version ranges, for example, package.json, requirements.txt, go.mod, Cargo.toml. The manifest expresses intent; the lockfile records what was actually resolved.
Namespacing / scoped package: A package naming convention that prefixes a package name with an organizational identifier to create a reserved namespace, for example, in npm. Scoped packages make dependency confusion attacks harder because an attacker cannot publish to your scope without owning it.
Network egress: Outbound network traffic from a process or system to external endpoints. In supply chain security, restricting network egress from CI environments is a key defense: even if a malicious package executes, it cannot phone home to an attacker's server if outbound connections are blocked or limited to an allowlist.
Obfuscation: Deliberate transformation of code to make it difficult to read, analyze, or detect as malicious. Malicious packages commonly obfuscate their payload, using base64 encoding, hex escapes, dynamic eval, or splitting strings, to evade static scanners and to slow down human review.
OIDC identity: An identity issued by an OpenID Connect provider, in CI contexts, typically the identity of a workflow run ("this job in this repository on this branch at this timestamp"). Keyless signing uses OIDC tokens to prove the identity of the signer without requiring a long lived secret, because the token is issued fresh for each job and is short lived.
osv scanner: An open source vulnerability scanning tool from Google that consults the OSV (Open Source Vulnerabilities) database. It accepts lockfiles, SBOMs, or directory trees and reports known vulnerabilities in resolved dependencies. It is ecosystem agnostic and designed to integrate into CI pipelines.
Package registry: A centralized server that stores and distributes packages, for example, npmjs.com for JavaScript, PyPI for Python, crates.io for Rust. Registries are trusted by default; when a registry or a package within it is compromised, the attack reaches everyone who installs that package.
Payload: The malicious code or data embedded in a compromised package. The payload might exfiltrate secrets, install backdoors, modify source files, or serve as a foothold for further access. The payload is often small, hidden inside an otherwise functional package, and may be encoded or obfuscated to evade detection.
Phone home / exfiltration: The act of a malicious package sending stolen data, environment variables, file contents, credentials, to an attacker controlled server over the network. "Phone home" describes the outbound connection the package initiates; "exfiltration" describes the data that leaves.
Pinning: The practice of fixing dependencies to specific, immutable versions rather than allowing the package manager to resolve within a range. Pinning (via lockfiles, exact version constraints, or digest references) prevents silent upgrades and makes every dependency change a deliberate, reviewable act.
Provenance: A verifiable record of where an artifact came from, which source repository, which commit, which build pipeline, at what time, and under what conditions. Provenance answers the question "can I trust this artifact's claimed origin?" and is what distinguishes a build you control from one that could have been tampered with anywhere along the path.
Reachability: Whether a vulnerable code path in a dependency is actually reachable given how your application uses that dependency. A vulnerability in a function you never call has a much lower practical risk than one in a function on your critical path. Reachability analysis lets you deprioritize findings that cannot be exercised in your deployment.
Rebuild from clean: The incident response practice of discarding a potentially compromised build environment and rebuilding entirely from known good source and trusted tooling, rather than trying to surgically clean a live environment. Because it is often impossible to fully enumerate what a malicious package did, a clean rebuild is frequently the only trustworthy recovery path.
Registry routing / scope routing: Configuration that tells a package manager to fetch packages from specific registries based on their name or scope. For example, routing exclusively to your private registry prevents the package manager from ever checking the public registry for internal packages, the core defense against dependency confusion.
Reproducible build: A build process designed so that the same source inputs always produce bit for bit identical output artifacts, regardless of who runs the build or when. Reproducible builds allow independent parties to verify that a published binary corresponds to the claimed source, and make tampering detectable.
Renovate: An open source automated dependency update tool (comparable to Dependabot) that monitors dependency files and opens pull requests for updates. Renovate is highly configurable, supporting grouping, scheduling, semantic version filters, and automerge rules, allowing teams to tune how eagerly or conservatively they accept updates.
Resolved version: The exact version of a package that the package manager selected when it evaluated the dependency tree. A manifest might declare; the resolved version is, say. The lockfile records resolved versions so that subsequent installs get the same packages rather than whatever is newest at install time.
Security advisory: A structured disclosure by a maintainer, security researcher, registry, or government body describing a vulnerability in a software package, including which versions are affected, the nature of the issue, its severity, and recommended remediation. Audit tools compare your resolved dependency versions against security advisories.
Self hosted runner: A CI runner that you operate on your own infrastructure rather than using the CI provider's ephemeral, managed runners. Self hosted runners give more control over hardware, networking, and secrets management but introduce a persistent, shared machine that accumulates state, and requires careful hardening to avoid being a lateral movement target.
Semantic versioning (semver): A versioning convention (MAJOR.MINOR.PATCH) that encodes intent: a PATCH bump is a backward compatible bug fix, a MINOR bump adds backward compatible features, and a MAJOR bump signals breaking changes. Package managers use semver to decide which updates fall within an acceptable range, though not every maintainer follows the convention faithfully.
Severity: A rating of how serious a vulnerability is, most commonly expressed using the CVSS scoring system as Critical, High, Medium, or Low. Severity scores reflect factors like attack complexity, privileges required, and potential impact, but they do not account for your specific deployment context or whether the vulnerable code is even reachable.
Short lived credential: A secret, a token, a signing certificate, a session credential, that is valid for a brief window (minutes to hours) and then expires. Short lived credentials limit the damage from theft: a stolen credential is only useful while it is valid, after which it is worthless without the ability to issue a new one.
Signing: The use of a private key to produce a cryptographic signature over an artifact or statement, allowing anyone with the corresponding public key to verify both that the artifact came from the claimed signer and that it has not been modified since signing. Signing is a building block of provenance and artifact integrity guarantees.
SLSA (Supply chain Levels for Software Artifacts): A security framework that defines a hierarchy of levels describing how trustworthy a software artifact's provenance is, from level 1 (provenance exists but is not verified) through level 4 (provenance is hermetic, reproducible, and two party reviewed). SLSA provides a common vocabulary and progression path for hardening build pipelines.
Source / build / distribution model: A mental model that divides the software supply chain into three segments: the source (version controlled code), the build (the pipeline that converts source to artifact), and distribution (the registries and channels that deliver artifacts to consumers). Tamper points and security controls exist at each segment, and a compromise at any stage can reach end users.
SBOM (Software Bill of Materials): A structured, machine readable inventory of every component, libraries, frameworks, tools, and their versions, that went into building a software artifact. An SBOM lets consumers and security teams quickly determine whether a given vulnerability affects a product without manually analyzing the source code or build configuration.
SPDX (Software Package Data Exchange): An SBOM standard originally developed by the Linux Foundation, now an ISO standard. SPDX focuses on license compliance as well as security inventory. Like CycloneDX, it is a dominant interchange format for SBOMs and is supported by a broad ecosystem of tooling.
Strict install (lockfile only install): A package manager mode that installs exactly what the lockfile specifies and fails if the lockfile is absent, out of sync with the manifest, or if any integrity hash does not match. In npm this is; in pip it corresponds to. Strict installs prevent silent resolution drift in CI.
Supply chain attack: An attack that targets your software by compromising something you already trust, a dependency, a build tool, a registry, or a CI service, rather than attacking your code directly. The attacker rides in on trust you have already granted, often reaching you through a package update you installed willingly.
Tamper point: Any place in the path from source code to deployed artifact where an attacker with sufficient access could modify the artifact without being immediately detected. Common tamper points include the source repository, the build environment, the artifact registry, and the distribution channel.
Transparency log: An append only, publicly auditable ledger that records signing events. When an artifact is signed, the event (but not the artifact itself) is submitted to the log. Anyone can query the log to verify that a signature was recorded at a particular time and to detect if a signing key has been used unexpectedly. Sigstore's Rekor is the primary transparency log used in open source keyless signing.
Transitive dependency: A package that your code does not depend on directly, but that one of your dependencies (or one of their dependencies) requires. Transitive dependencies can be many levels deep and often account for the vast majority of packages in a resolved dependency tree, and the vast majority of your supply chain attack surface.
Triage: The process of reviewing audit findings and deciding which require immediate action, which can be deferred, and which can be accepted or dismissed. Good triage evaluates severity, reachability, exploitability, and the cost of remediation, preventing teams from either ignoring real risks or burning out chasing every low severity finding in an unused code path.
Trust model: An explicit statement of what your supply chain security system treats as trusted, what it verifies, and what happens when verification fails. A trust model forces decisions that are otherwise made implicitly, for example, "we trust packages signed by their maintainers and verified against the transparency log; unsigned packages are blocked at the admission gate."
Typosquatting: An attack in which a malicious package is published with a name very similar to a popular legitimate package, one character off, a common misspelling, or a plausible alternative spelling. Users who mistype the package name, or copy an example that contains the typo, install the malicious version believing it to be the real one.
Verification: The act of checking that an artifact, signature, or attestation meets the requirements of your trust model before allowing it to be used. Verification is not the same as signing, signing produces a claim; verification checks the claim. A supply chain security posture that signs but never verifies provides no actual protection.
Version range: A constraint in a manifest that specifies acceptable versions without pinning to an exact one, for example, (compatible with 1.2.0 and above but below 2.0.0) or. Version ranges give the package manager discretion to select a version; the selected version may change between installs as new releases appear.
Vulnerability audit: The process of comparing the resolved, locked versions of your dependencies against a database of known security advisories to identify packages with disclosed vulnerabilities. An audit produces a list of findings; the skill is in triaging that list rather than treating every finding as equally urgent.
