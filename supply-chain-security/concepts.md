# Supply-Chain Security — Trusting (and Verifying) Your Dependencies and Build: The CONCEPTS Ladder

Every modern application is mostly other people's code. You write a thin layer of business logic and stand it on a mountain of dependencies — frameworks, utilities, the dependencies of those dependencies, the build tools that assemble it all, and the CI system that runs the whole thing automatically every time you push. A supply-chain attack doesn't break down your front door; it gets invited in through something you already trust. This ladder takes you from understanding *what* you actually depend on, up through auditing and pinning it, recognizing how a hostile package reaches you and what it does once it's in, and finally to proving where your artifacts came from and hardening the pipeline that builds them — the attack surface most developers have zero posture on.

---

## 1. [Beginner] The Dependency Iceberg: You Run Strangers' Code Every Day

**Cluster:** Direct vs transitive dependencies; the `node_modules`/site-packages tree being far larger than your declared list; what "supply chain" means as an attack vector (compromise *through* a dependency, not *of* you directly); the implicit trust you extend on every install — that the registry served what the author published and that the author isn't hostile; install runs and ships code you never read.

The first thing to internalize is the scale of what you can't see. Your manifest might list a dozen dependencies, but each of those has its own, and those have theirs, and the resolved tree easily runs to hundreds or thousands of packages — the visible tip of the iceberg sitting on an enormous submerged mass. Every one of those packages is code written by someone you've never met, fetched from a registry, and executed: when you `install`, lifecycle scripts can run immediately; when you build and ship, all of it travels to production and to your users. You are extending trust in three directions at once — to the author, to the registry that stores and serves the package, and to the integrity of the path between them.

The reframe is that "supply chain" means an attacker doesn't need to find a bug in *your* code. They only need to compromise something already inside your trust boundary: a popular package's maintainer account, a typo'd package name you'll fat-finger, or a build tool everyone uses. This is leverage — one compromised link poisons everyone downstream. Understanding this is the foundation; everything above it is about shrinking that trust and learning to verify instead of assume.

**Handle:** Take a real project, install its dependencies, and produce a short write-up: how many packages are *declared* vs how many actually resolved into the tree, pick three transitive packages you've never heard of and note what they do and who maintains them, and state in one sentence the trust assumption you make every time you install.

---

## 2. [Beginner] Reading the Lockfile: The Difference Between What You Asked For and What You Got

**Cluster:** Manifest version *ranges* vs lockfile *exact resolved versions*; integrity hashes in the lockfile and how they detect tampering; committing the lockfile for reproducible builds; strict install (`npm ci`-style) that installs only from the lockfile and fails on drift; reading a lockfile diff to see exactly what changed in a dependency bump.

A manifest expresses intent loosely — "give me version 4-point-something of this library." A lockfile records the result precisely — "I resolved that to exactly version 4.3.1, fetched from this URL, and here is its integrity hash." That hash is the quiet hero of dependency security: on the next install, the tooling re-downloads the package and checks that its contents still hash to the recorded value. If a registry or a man-in-the-middle swapped the bytes, the hashes won't match and the install fails loudly. The lockfile turns "trust me" into "trust, then verify."

Committing the lockfile is what makes a build reproducible: your laptop, your teammate's laptop, and CI all resolve to byte-identical dependencies instead of each independently re-resolving ranges and drifting apart. A strict install mode installs *only* what the lockfile says and refuses to silently update it — which is exactly what you want in CI, where an unexpected change should fail the build, not get rubber-stamped. And because the lockfile is a committed file, a lockfile *diff* in a pull request is one of your sharpest tools: it shows precisely which versions moved and which new transitive packages appeared, turning an invisible change into a reviewable one.

**Handle:** On a real repo, change a dependency version in the manifest, regenerate the lockfile, and capture the diff — then explain in writing what the integrity hash protects against, why a strict lockfile-only install would fail if the lockfile and manifest disagreed, and what a reviewer should look for in that diff.

---

## 3. [Novice] Auditing Known Vulnerabilities: Advisories, Severity, and Triage

**Cluster:** Running an audit (`npm audit`, `pip-audit`, `osv-scanner`, Dependabot/Renovate alerts); an advisory as a claim about a version range; CVE/GHSA identifiers; severity vs *reachability* (is the vulnerable code path actually used?); the fix is usually a version bump; "zero findings" is a snapshot in time, not a guarantee; distinguishing real exploitable findings from noise.

An audit compares the exact versions in your lockfile against a database of published advisories. Each advisory is, fundamentally, a structured claim: "versions X through Y of package Z contain this flaw, identified as this CVE or GHSA number, fixed in version W." The tool's job is matching; the judgment is yours. The two questions that matter are severity (how bad if exploited) and *reachability* (do you even call the vulnerable function, with attacker-influenced input, in a way that matters?). A critical-rated flaw in a code path you never execute may be lower priority than a moderate one sitting on your request hot path.

The usual remedy is mundane and effective: bump to the fixed version. The interesting work is triage — separating findings that genuinely expose you from the constant background hum of advisories in deep transitive dependencies that you'll never reach. Two traps bracket this skill. One is treating every finding as an emergency and burning out; the other is treating "audit passed today" as a durable property — new advisories are disclosed constantly, so a clean audit is a photograph, not a promise. The mature posture is continuous: audit in CI, get alerted on new disclosures, and triage with reachability in mind.

**Handle:** Run an audit on a real project, then write a triage table for the findings: for each, record the identifier, the affected and fixed versions, your reachability judgment (used / not used / unsure and why), and a decision (bump now / accept with rationale / investigate) — and note one finding you deliberately deprioritized and why that's defensible.

---

## 4. [Novice] Pinning and Controlled Updates: Owning When Your Dependencies Change

**Cluster:** Exact pins vs ranges and the role of the lockfile in pinning transitively; configuring automated updates (Dependabot/Renovate) with grouping and scheduling; the eager-vs-lazy update tradeoff (small reviewable diffs and churn vs less noise and scarier jumps); what semver promises and why it's routinely violated; why "pin everything, never update" is itself a failure mode.

Pinning is about controlling *when* change enters your system. A range in your manifest says "accept compatible updates automatically"; an exact pin says "this version and no other until I say so." But the lockfile already pins the entire resolved tree transitively, so the real question isn't usually "pin or not" — it's *how you take updates*. Automated tools open pull requests when new versions land; configured well (grouped sensibly, scheduled to avoid noise, with tests gating the merge) they turn updating from a dreaded chore into a steady, reviewable stream.

This is a genuine spectrum, not a binary. Update eagerly and you get small diffs you can actually read and a short distance to any fix, at the cost of constant churn and review load. Update lazily and you get quiet — until a security fix forces a multi-major-version jump across a year of accumulated breaking changes, which is its own risk. Semver is the contract that's *supposed* to make this safe (patch and minor shouldn't break you), but it's a promise routinely broken in practice, which is why tests gating updates matter more than trusting the version number. The failure mode to avoid is the frozen codebase: pinning everything and never updating doesn't make you secure, it just guarantees you're running known-vulnerable code with no path to a fix.

**Handle:** Configure an automated update tool on a real repo (or write the config and explain it): define how you'd group and schedule updates, then write a one-paragraph policy stating your eager-vs-lazy stance, how tests gate merges, and how you'd handle a security update that requires a major-version jump.

---

## 5. [Intermediate] Typosquatting, Dependency Confusion, and the Hostile Package

**Cluster:** Typosquatting (a name one keystroke off a popular package); dependency confusion (a public package shadowing a private internal name when the resolver prefers the public registry); the install-time attack surface (lifecycle/`postinstall` scripts running arbitrary code on install); mitigations — scoped/namespaced internal packages, registry/scope routing so private names never resolve publicly, disabling or vetting install scripts, treating a surprise transitive dependency as a signal.

Now we trace how a malicious package actually arrives. Typosquatting is the simplest: an attacker publishes `reqeusts` next to `requests`, or `lodaash` next to `lodash`, and waits for fat fingers and copy-paste errors. Dependency confusion is more devious and exploits resolution order: if your company has an internal package named, say, `acme-auth` that lives only on a private registry, an attacker can publish a package with that exact name on the *public* registry at a higher version — and a misconfigured resolver, preferring the public source or the higher version, pulls the attacker's package instead of yours. You didn't typo anything; the namespace itself was undefended.

Both routes converge on the same payload delivery: install-time lifecycle scripts. When a package is installed, hooks like `postinstall` can execute arbitrary code *immediately*, before you've run a single line of your own program — which means a malicious package owns your machine (and your CI runner) at install time, not run time. The mitigations follow from the attacks: scope and namespace internal packages so their names can't be squatted, configure your registry/scope routing so private names *never* fall through to a public lookup, disable or explicitly vet install scripts so install isn't a code-execution event, and cultivate the instinct that an unexpected new transitive dependency in a lockfile diff is a thing to investigate, not wave through.

**Handle:** Write an attacker's-eye walkthrough of two scenarios — a typosquat and a dependency-confusion attack on a plausibly-named internal package — then produce a defenses checklist for a real project: scope/namespace strategy, how private names are prevented from resolving publicly, your stance on install scripts, and what in a lockfile diff would trip your alarm.

---

## 6. [Intermediate] Anatomy of a Compromise: The Phone-Home and the Blast Radius

**Cluster:** What a compromised package *does* once installed — obfuscated payload, environment/secret exfiltration ("phone-home" to an attacker endpoint), credential and token theft, delayed or conditional triggers; why CI is the prime target (holds deploy keys, runs untrusted updates automatically, has network egress); reasoning about blast radius — what secrets the build can read, what it can reach on the network, what one compromised dev dependency could exfiltrate or modify.

Once a hostile package is executing, it follows a recognizable script. The payload is usually obfuscated to slip past a casual glance. It reads its environment — environment variables, credential files, cloud metadata endpoints, anything holding a token — and "phones home," shipping what it harvested to an attacker-controlled endpoint over the network. It may steal credentials to pivot further, tamper with build output to plant a backdoor in *your* shipped artifact (poisoning *your* downstream), and it often hides behind a conditional or delayed trigger so it doesn't fire on the maintainer's laptop or in obvious test conditions — only later, on the right target.

This is why CI is the crown jewel. Your laptop is one machine; CI is the place that holds deploy keys and signing credentials, installs dependency updates *automatically and unattended*, and frequently has broad network egress and write access to production. A compromised dependency that fires in CI hits the highest concentration of secrets and reach in your whole organization. The defensive mindset is blast-radius thinking: for any given build, ask what secrets are actually in scope, what the build process can reach on the network, and what the worst single compromised dependency could read, exfiltrate, or modify before anyone notices. Most of the hardening in the upper rungs is, in the end, about shrinking that blast radius — fewer secrets in scope, less egress, less standing access, less time to act.

**Handle:** Write a blast-radius assessment for a real pipeline: enumerate the secrets and credentials reachable during a build, the network destinations the build can reach, and the write access it holds — then describe, step by step, what a compromised dependency executing in that build could plausibly do, and name the single change that would most reduce the damage.

---

## 7. [Advanced] Generating and Consuming SBOMs: Knowing What Actually Shipped

**Cluster:** SBOM as an operational artifact, not a checkbox; generating one (CycloneDX or SPDX format) from a build; what it inventories (components, versions, hashes, relationships, licenses) and what it omits; ingesting someone else's SBOM to answer "am I affected by this new vuln?" fast; why a build-time SBOM beats a manifest-derived one; the gap between what you *declared* and what actually *shipped*.

A Software Bill of Materials is exactly what it sounds like: an itemized inventory of every component inside what you built — names, versions, content hashes, the relationships between them, and often license information — emitted in a standard machine-readable format (the two common ones being CycloneDX and SPDX). The point isn't to generate a file and file it away; it's to have an authoritative answer to "what is *in* this thing?" that you can query. When a new vulnerability is disclosed in some widely-used library at 2am, the org with current SBOMs answers "are we affected, and where?" in minutes by querying inventories, while the org without them spends days spelunking through builds.

The subtle, important distinction is *where the SBOM comes from*. A bill of materials derived by re-reading your manifest tells you what you *declared*. A bill of materials captured *from the actual build* tells you what actually got assembled and shipped — including components pulled in by mechanisms the manifest doesn't fully capture, vendored code, and the real resolved versions. Those two can differ, and the difference is precisely where unpleasant surprises live. A trustworthy SBOM is a build *output*, generated by the process that produced the artifact, ideally attached to that artifact so the inventory travels with the thing it describes. Consuming SBOMs is the other half of the skill: ingesting a vendor's or dependency's SBOM to fold their components into your own affected-or-not analysis.

**Handle:** Generate an SBOM from a real build (CycloneDX or SPDX), then use it: pick a component in it and trace why it's present, and write a short runbook describing how you'd use this SBOM to answer "are we affected?" when a new advisory drops — plus one sentence on why this build-time SBOM is more trustworthy than one derived from the manifest alone.

---

## 8. [Advanced] Provenance, Signing, and Verification: Proving Where an Artifact Came From

**Cluster:** Build provenance as a signed, machine-verifiable statement (what built this, from what source, with what inputs); the intuition behind keyless signing and transparency logs (sigstore-style: short-lived identity-bound signatures recorded in a public append-only log rather than long-lived private keys); attestations as signed claims; a verification step that rejects artifacts lacking valid provenance; why publish-time signing plus install-time verification closes a loop hashes alone cannot.

An integrity hash proves the bytes didn't change — but it says nothing about *where they came from* or *who made them*. Provenance fills that gap: it's a signed, machine-checkable statement that says "this artifact was built by this pipeline, from this source commit, with these inputs." Signing binds that statement to an identity so it can't be forged, and verification is the act of *checking* it before you trust the artifact. The loop only closes when both ends exist: signing at publish time is worthless if nothing verifies at consume time, and verification is impossible if nothing was signed.

The hard historical problem was key management — long-lived private signing keys are a liability that leak, get lost, and are painful to rotate. The modern intuition (exemplified by sigstore-style tooling) sidesteps it: instead of a durable private key, you get a *short-lived* certificate bound to a verified identity (a workflow, a person, an OIDC identity) just long enough to sign, and the signature is recorded in a public, append-only *transparency log* that anyone can audit. There's no secret key sitting around to steal, and the public log makes signing events visible and tamper-evident. These signed statements are *attestations* — claims like "this SBOM belongs to this artifact" or "this artifact came from this build." The payoff is an enforceable gate: your pipeline or deployment can refuse any artifact whose provenance doesn't verify, turning "I hope this is the real thing" into "this provably came from where it claims."

**Handle:** Write an explainer-with-diagram of the publish-then-verify loop for an artifact: where signing happens, what the attestation/provenance statement claims, how keyless signing and a transparency log remove the long-lived-key problem, and where the verification gate sits — then describe the exact failure you want: an artifact with missing or invalid provenance gets *rejected*, not warned about.

---

## 9. [Expert] Securing the Pipeline Itself: Hardening the Highest-Value Target

**Cluster:** The SLSA-style threat model (source → build → distribution and the tampering points at each hop); a hardened CI posture — pinning actions/images by digest, least-privilege and short-lived credentials, ephemeral isolated runners, keeping untrusted code away from secrets, locking down lifecycle scripts, egress controls so a phone-home has nowhere to go; generating provenance in the pipeline; insider and self-hosted-runner risk; auditing a real pipeline for tamper points in order of leverage.

Everything below this rung assumed the build system itself was trustworthy. This rung drops that assumption. A useful mental model (the one SLSA formalizes) walks the path an artifact takes — *source* (the code and its history), *build* (the CI that compiles and assembles), *distribution* (how it reaches consumers) — and asks at each hop: how could someone tamper here? Source can be poisoned by a malicious commit or a compromised dependency; build can be subverted by a compromised runner, an injected step, or a dependency's install script executing inside CI; distribution can be attacked by swapping the artifact after build. Each hop is a place to either insert a control or hand an attacker leverage.

A hardened posture addresses each. You pin not just dependencies but your *pipeline's own* building blocks — actions and base images — to immutable digests so a moved tag can't swap them under you. You grant the build least privilege and short-lived credentials, so a compromise steals little and the loot expires fast. You run builds on ephemeral, isolated runners that are destroyed after each job, so persistent state can't accumulate and untrusted pull-request code never shares an environment with real secrets. You lock down lifecycle scripts so installing a dependency isn't a code-execution event. And you constrain network egress so that even if something hostile runs, its phone-home has nowhere to call — the single control that most directly defeats the exfiltration pattern from rung six. On top of defense, you make the pipeline *generate* provenance, so it produces the trustworthy attestations rung eight consumes. The expert skill is looking at a real pipeline and ranking its tamper points by leverage — fixing the one that most reduces risk first.

**Handle:** Audit a real (or realistic) CI pipeline against the source→build→distribution model: list each tamper point, the control that closes it, and rank them by leverage. Then implement the two highest-leverage hardening changes you can (e.g., pin building blocks by digest and constrain egress or credential scope) and write up the before/after threat picture.

---

## 10. [Master] The Architect: Supply-Chain Security as an Enforced Organizational System

**Cluster:** Defining and operationalizing a trust model (allowed sources, provenance required to deploy, verification as an admission *gate* not advice); SBOMs produced and retained per release; incident response when a shipped dependency is disclosed as compromised (inventory → blast-radius → rotate → rebuild-from-clean); balancing friction against assurance so developers still ship; staging controls so they fail safe; knowing real vs aspirational guarantees; verifying current tooling and standards rather than trusting a remembered snapshot.

At the top, the questions stop being "can I do this technique?" and become "does this hold across an organization, under pressure, when something goes wrong?" An architect defines a *trust model* and makes it enforceable: which sources and registries are allowed, what provenance an artifact must carry to be deployable, and — crucially — verification implemented as an *admission gate* that blocks unverified artifacts rather than a warning developers learn to ignore. Advice is optional; a gate is not. SBOMs are produced and retained for every release so the org can always answer "what's in production?" retroactively, and provenance is generated as a matter of course rather than for special builds.

The two hardest parts are response and balance. Response: when a dependency the org ships is disclosed as compromised, there must be a rehearsed path — inventory (which releases contain it, found fast via retained SBOMs), blast-radius assessment (what could it have reached), credential rotation, and rebuild-from-clean — not improvisation at 3am. Balance: every control adds friction, and security that stops people from shipping gets routed around, so the architect stages controls to *fail safe* and tunes them to the real threat model rather than maximal paranoia. This also means honesty about which guarantees are real versus aspirational — a "verified" badge means nothing if the verifier can be bypassed. Finally, because this field moves fast — standards revise, tooling matures, attacks evolve — the master habit is verifying the *current* state of tools and standards rather than trusting a remembered snapshot.

**Handle:** Write a one-page supply-chain security architecture for an organization: the trust model (allowed sources, provenance-to-deploy requirement, where the verification gate sits and how it fails), how SBOMs are produced and retained, a step-by-step incident-response runbook for a disclosed-compromised shipped dependency, and an explicit note on the friction-vs-assurance tradeoffs you made and which guarantees are aspirational today.
