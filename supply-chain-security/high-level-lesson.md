# Supply-Chain Security: Trusting (and Verifying) Your Dependencies and Build

Every modern application is mostly other people's code. You write a thin layer of business logic on top of a mountain of dependencies — frameworks, utilities, the dependencies of those dependencies, the build tools that assemble everything, and the CI system that runs it all automatically on every push. A supply-chain attack doesn't break down your front door; it gets invited in through something you already trust. This is a ten-level course that takes you from understanding what you actually depend on, through auditing and pinning it, recognizing how a hostile package reaches you and what it does once inside, up to proving where your artifacts came from and hardening the pipeline that builds them, and finally to designing the whole thing as an enforced organizational system.

By the end you will be able to: read a dependency tree and lockfile with real understanding of what they guarantee and don't; triage vulnerability findings by severity *and* reachability instead of panicking or ignoring them; take deliberate control of when your dependencies change; recognize and defend against typosquatting and dependency-confusion attacks; reason precisely about blast radius when something in your build is compromised; generate and query a real Software Bill of Materials; understand cryptographic provenance and keyless signing well enough to explain why a hash alone isn't enough; harden a CI/CD pipeline against tampering at every hop; and design a trust model, admission gates, and incident-response runbook for an entire organization.

**How to use this lesson:** Work top to bottom — each level assumes the ones before it. After each level, try to explain the "Prove it" task out loud before moving on; if you can't, that's the level to ask follow-up questions about. Everything you need is here — no other file required.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | See the true size of your dependency tree and the trust you extend on every install |
| 2 | Beginner | Read a lockfile: exact versions, integrity hashes, reproducibility, strict installs |
| 3 | Novice | Run and triage a vulnerability audit by severity *and* reachability |
| 4 | Novice | Own *when* dependencies change: pinning, automated updates, eager vs lazy |
| 5 | Intermediate | Recognize typosquatting, dependency confusion, and the install-script attack surface |
| 6 | Intermediate | Trace what a compromised package does, and reason about blast radius |
| 7 | Advanced | Generate and query a Software Bill of Materials (SBOM) |
| 8 | Advanced | Understand provenance, keyless signing, transparency logs, and verification gates |
| 9 | Expert | Harden the CI/CD pipeline itself against tampering at every hop |
| 10 | Master | Design supply-chain security as an enforced, organization-wide system |

---

## Level 1 — The Dependency Iceberg: You Run Strangers' Code Every Day

**Capability:** Explain why your resolved dependency tree dwarfs your manifest, and name the trust you extend on every install.

**Concepts:** direct vs. transitive dependencies; the dependency tree as a resolved graph, not a flat list; why the tree is far larger than the manifest (granular packaging, bundled tooling, historical accumulation, diamond dependencies); the three-way trust extended on every install (author, registry, integrity of the path between); the two execution windows — install-time and run-time; "supply chain" as leverage-seeking attack geometry.

**Teaching:**

Picture a shipping container: the manifest says "one crate from Supplier A," but inside are sub-components from Suppliers B, C, D, E that you never negotiated with or audited. That's every `npm install`, `pip install`, or `cargo build`. Your manifest declares a handful of packages; the **dependency tree** — the full recursive graph the package manager actually resolves and installs — routinely runs five to fifteen times larger, sometimes far more. A package you add is a **direct dependency**, one you consciously chose. Everything beneath it that got pulled in because your dependency needed it — recursively — is a **transitive dependency**. The tree inflates because ecosystems favor small granular packages, because libraries bundle their own dev/test tooling into their dependency graphs, because long-lived packages accumulate dependencies over years without anyone flagging it, and because **diamond dependencies** (two of your deps both needing a third package, possibly at different versions) multiply the graph further.

Every install extends trust in three separate directions, and they fail independently: you trust the **author/maintainer** not to be malicious now or after an account handover; you trust the **registry** to correctly map names to artifacts and prevent unauthorized publishing; and you trust the **integrity of the path** between publish and your disk — that nothing was swapped in transit. A verified hash doesn't help if the hash was recorded against an already-malicious version; an honest registry doesn't help if the namespace itself is ambiguous. These three failure modes compound rather than cancel.

Code in your tree runs at two distinct moments that beginners often conflate: **install-time**, via lifecycle scripts (`postinstall` and friends) that fire the moment you run install — before you've reviewed a single line — threatening the machine performing the install (your laptop, your CI runner); and **run-time**, when the shipped code actually executes in production, threatening your users. A "supply-chain attack" is precisely the strategy of compromising something *inside* your trust boundary — a dependency, a build tool — rather than attacking you directly, because the leverage is enormous: compromise one widely-used package and you've compromised everyone downstream simultaneously. Two illustrative shapes: a popular maintainer's account gets phished and a poisoned patch version quietly reaches everyone auto-updating; or a near-universal build tool is compromised not through its own maintainer but through one of *its* obscure, unpinned transitive dependencies. Neither requires the attacker to find a bug in your code at all.

**Prove it:** On a real project, count declared vs. resolved packages (D vs. R), inspect three transitive packages you've never heard of (what they do, who maintains them), and write one sentence stating the trust assumption you make on every install.

---

## Level 2 — Reading the Lockfile: What You Asked For vs. What You Got

**Capability:** Read a lockfile, know what its integrity hashes protect against (and don't), and use lockfile diffs as a review tool.

**Concepts:** manifest version *ranges* vs. lockfile *exact resolved versions*; integrity hashes and what tampering they detect; committing the lockfile for reproducible builds; strict/lockfile-only installs (`npm ci`-style) vs. loose installs; reading a lockfile diff.

**Teaching:**

A **manifest** expresses intent loosely — "give me a version compatible with 4.18" via a **version range** like `^4.18.0`. A **lockfile** records the result precisely: "resolved to exactly 4.18.2, from this URL, with this hash." Every entry carries an **integrity hash** — a cryptographic digest computed at lock time. On every subsequent install, the tool re-downloads and re-hashes; a mismatch fails the install loudly. This catches registry tampering after publish, man-in-the-middle substitution, and storage corruption. It does **not** catch a maintainer's account being compromised and a genuinely malicious version being published and correctly hashed — the hash guarantees "you got what was recorded," never "what was recorded is safe." That distinction is the single most important thing to internalize about hashes: integrity, not safety.

Committing the lockfile is what makes builds **reproducible**: your laptop, your teammate's, and CI all resolve to byte-identical dependency trees instead of independently drifting. A **strict install** (`npm ci`, `yarn install --frozen-lockfile`, `pip install --require-hashes`) installs *only* what the lockfile says and fails hard on any manifest/lockfile disagreement rather than silently reconciling — exactly the behavior you want in CI, where an unreviewed drift should break the build, not sail through. This is deliberate friction: it forces a human to explicitly regenerate and commit the lockfile, which becomes a reviewable act.

That reviewability is the payoff: a **lockfile diff** is a security-relevant document, not noise to collapse in your PR viewer. When a manifest bump is one line, the lockfile diff might be dozens or hundreds of lines — every transitive package that changed as a result. Reading a diff well means watching for: version movements in the expected direction; **new package names appearing for the first time** (the highest-signal event — investigate who maintains it and why it's there); packages disappearing; and, most alarming, a hash changing with *no* version change, which should be structurally impossible on a content-addressed registry and should be treated as an incident until proven otherwise. Reviewers habitually skip lockfile diffs because they're large — this is exactly the blind spot attackers rely on.

**Prove it:** On a real repo, bump a manifest version, regenerate the lockfile, capture the diff, and write up what the integrity hash protects against (and doesn't), why strict install fails on manifest/lockfile disagreement, and what a reviewer should look for in the diff.

---

## Level 3 — Auditing Known Vulnerabilities: Advisories, Severity, and Triage

**Capability:** Run a vulnerability audit and triage findings by severity *and* reachability rather than treating every hit as equally urgent.

**Concepts:** audit tools (`npm audit`, `pip-audit`, `osv-scanner`, Dependabot/Renovate alerts); an advisory as a claim about a version range; CVE/GHSA identifiers; severity vs. reachability; the fix is usually a version bump; "zero findings" is a snapshot, not a guarantee.

**Teaching:**

A vulnerability recall notice for your car doesn't automatically mean *your* car is at risk — it depends on whether you have that part and drive those roads. A **security advisory** works the same way: it's a structured claim that "versions X–Y of package Z contain flaw N, fixed in W," carrying a **CVE** (globally unique, MITRE-assigned) and/or **GHSA** (GitHub's own namespace, often published first) identifier. An **audit tool** — `npm audit`, `pip-audit`, `osv-scanner` (Google's cross-ecosystem OSV-backed scanner), or Dependabot/Renovate alerts — matches your lockfile's resolved versions against these advisory databases. The matching is mechanical; the judgment is entirely yours.

**Severity** (typically a CVSS-backed Critical/High/Moderate/Low label) is a population-level claim about the worst-case deployment — it says nothing about *your* deployment. **Reachability** is the second, essential axis: is the vulnerable package direct or buried transitively; do you actually call the specific vulnerable function; is the input to that function attacker-influenced; is the package even present in your production build (vs. dev/test only)? Crossing these two axes gives four zones: high severity + high reachability demands immediate action; high severity + low reachability gets scheduled; low severity + high reachability is often underrated and deserves real attention; low severity + low reachability gets deprioritized into normal maintenance. The two failure modes bracketing this skill are treating every finding as a fire (burnout, hasty breaking bumps) and treating a clean scan as permanent (a scan is a snapshot — new advisories publish daily, so **audit in CI on every build** and subscribe to alerts, don't audit once a quarter).

The remedy is usually a version bump — trivial for direct dependencies, requiring an **override/resolution** mechanism for transitive ones (a blunt instrument that bypasses upstream's own version constraints — regression-test thoroughly). When no fix exists yet, options are application-layer mitigation, replacing the package, or accepting the risk **with a written, dated rationale** — a documented, defensible decision, not silence. The single most valuable artifact of this whole discipline is the deliberately deprioritized finding written out in full sentences: if you can't defend it in writing, it probably isn't defensible.

**Prove it:** Run a real audit; build a triage table (identifier, affected/fixed versions, reachability judgment, decision) per finding; write a full rationale for one finding you deliberately deprioritized.

---

## Level 4 — Pinning and Controlled Updates: Owning When Your Dependencies Change

**Capability:** Take deliberate control of when and how dependencies change, instead of drifting or freezing by accident.

**Concepts:** exact pins vs. ranges and the lockfile's role in pinning transitively; automated update tools (Dependabot/Renovate) with grouping and scheduling; the eager-vs-lazy tradeoff; what semver promises and how it's routinely violated; why "pin everything, never update" is itself a failure mode.

**Teaching:**

Think of dependency updates as a kitchen tap: cranked wide open (**eager**), small drips arrive constantly — each one small, reviewable, easy to revert, keeping you close to the latest security patch, at the cost of constant review load. Shut off (**lazy**), it's quiet — until pressure forces you open all at once and a security fix requires absorbing a year of accumulated breaking changes in an emergency. Neither extreme is right; the goal is choosing your position deliberately.

The **manifest** declares a **version range**; an **exact pin** removes even that flexibility. But the **lockfile already pins the entire resolved tree transitively** regardless of what the manifest says — so the live question isn't really "pin or not," it's *how you take updates*. **Dependabot** and **Renovate** automate this by scanning manifests/lockfiles on a schedule and opening PRs; the value isn't tool intelligence, it's making invisible drift into a visible, actionable PR queue. **Grouping** controls PR volume (bundle all ESLint plugins together, say); **scheduling** controls when they land; and **tests as the gate** are the only real quality bar the automation has — a codebase with thin tests cannot safely automate updates, and the fix for that is better tests, not disabling automation.

**Semantic versioning (semver)** — MAJOR.MINOR.PATCH — promises that patch/minor bumps won't break you. In practice this promise is routinely violated: maintainers are human, "breaking" is subjective, environment requirements shift quietly. Treat semver as a *prior*, not a guarantee — passing tests are the real signal, especially for security-tagged releases which sometimes bundle a subtle behavioral change alongside the fix. The frozen-codebase failure mode deserves explicit naming: pinning everything and never updating feels safe but is itself a security posture failure — every disclosed vulnerability becomes a permanent exposure, and the distance to "current" grows every month, making the eventual forced jump larger and scarier. A reasonable policy: lean eager with grouping for patch/minor on non-sensitive packages (even auto-merge on green tests), require explicit human review for majors and for anything touching auth/crypto/HTTP, and give security-labeled PRs a tight SLA (e.g., 48 hours) rather than letting them rot in a routine backlog. When a security fix only exists in a major version you haven't adopted, have a written procedure (take the bump now / check for a backport / grant a time-boxed, sign-off'd exception) rather than an ad hoc debate under pressure.

**Prove it:** Configure (or write and explain) an automated update tool's config, and write a one-paragraph policy covering your eager-vs-lazy stance, how tests gate merges, and how you'd handle a security update forcing a major-version jump.

---

## Level 5 — Typosquatting, Dependency Confusion, and the Hostile Package

**Capability:** Reason like an attacker about how a malicious package actually arrives, and build the defenses that close each route.

**Concepts:** typosquatting; dependency confusion (public package shadowing a private name); the install-time attack surface (lifecycle/`postinstall` scripts); mitigations — scoped/namespaced internal packages, registry/scope routing, disabling or vetting install scripts, treating surprise transitive dependencies as a signal.

**Teaching:**

**Typosquatting** is the simple version: an attacker registers a name one keystroke off a popular package (`reqeusts` vs `requests`, transpositions, omissions, adjacent-key substitutions, homoglyphs, or a name that "looks like" a reasonable fork) and waits for fast typing or copy-paste from an untrustworthy tutorial. The attacker's cost is near zero; even a tiny error rate against a billion-download package yields thousands of victims.

**Dependency confusion** is more devious because *you* make no mistake at all. If your org has an internal package — say `acme-auth` — living only on a private registry, an attacker publishes a package with that *exact* name to the *public* registry at a deliberately high version number. A resolver that isn't explicitly configured to route that name only to your private registry may prefer the higher public version, pulling the impostor. This was formally demonstrated by security researcher Alex Birsan in 2021 against major companies and spread quickly because the root cause — a resolver trusting both registries equally by default — is common. The asymmetry matters: typosquatting requires a human error; dependency confusion can succeed on a perfectly-typed, correctly-spelled dependency if routing isn't deliberate.

Both attacks converge on the same delivery mechanism: **lifecycle scripts** (`preinstall`, `install`, `postinstall`) that execute arbitrary shell commands the instant a package installs — before your application code runs, before review, before scanning. These hooks are legitimate (compiling native addons) but equally capable of reading environment secrets, writing to disk, and phoning home, and attackers obfuscate the payload (base64, hex, dynamic `eval`) specifically to survive casual inspection and static scanners.

The mitigations map directly onto the attack surface. **Scope/namespace internal packages** (`@acme/auth` rather than bare `acme-auth`) so ambiguity structurally can't exist; also claim the scope (even as a stub) on the public registry. **Registry/scope routing** — explicit `.npmrc`-style configuration mapping your scope only to your private registry, verified in *every* environment (dev machines, CI, Docker layers, deploy pipelines) since a single misconfigured environment is where the attack succeeds. **Disable or vet install scripts** (`--ignore-scripts` as a default, with an explicit allowlist for packages that genuinely need native compilation) — this removes the primary delivery mechanism for most web application dependencies. And cultivate the habit of **treating a surprise new transitive dependency in a lockfile diff as a signal worth investigating**, not something to wave through because tests passed.

**Prove it:** Write an attacker's-eye walkthrough of a typosquat and a dependency-confusion attack against a plausible internal package name, then a defenses checklist covering scope/namespace strategy, registry routing, install-script policy, and lockfile-diff alarms.

---

## Level 6 — Anatomy of a Compromise: The Phone-Home and the Blast Radius

**Capability:** Describe what a compromised package does once it's executing, and bound your exposure with blast-radius thinking.

**Concepts:** obfuscated payload; environment/secret exfiltration ("phone-home"); credential theft to pivot; delayed/conditional triggers; why CI is the prime target; blast radius — secrets reachable, network reachable, write access held.

**Teaching:**

Once a hostile package is executing via its lifecycle hook, it follows a recognizable script — a burglar who's already inside, working a checklist. First, **environment variables**: the lowest-friction treasure chest, since CI systems inject secrets there by convention (npm tokens, cloud keys, signing credentials, database URLs). Second, **credential files**: `.npmrc`, SSH keys, cloud credential files at predictable paths, stray `.env` files. Third, **cloud metadata endpoints**: a well-known local HTTP address on cloud compute that hands back temporary but often powerful credentials for the instance's identity, with no authentication needed to query it. Then the **phone-home**: a simple outbound request (HTTP POST, or DNS-label-encoded exfiltration) carrying the harvest to an attacker endpoint, indistinguishable from normal build traffic in an environment with no egress monitoring.

The phone-home is often just the opening move. Stolen tokens enable **credential theft to pivot** — a stolen publish token lets the attacker poison *other* packages you maintain; a stolen cloud credential can reach a secrets manager or registry. More sophisticated payloads perform **build-output tampering**: modifying the artifact your build is about to ship, planting a backdoor that rides your signature and reputation into your downstream users — the attack pattern behind the most widespread real-world supply-chain damage, since compromising the upstream once beats compromising every downstream target individually. **Delayed/conditional triggers** — checking for a `CI` environment variable, a specific hostname, a date threshold, or a repeat install — let the payload stay dormant on a maintainer's laptop or under sandbox review and fire only in the highest-value context, extending the window before detection.

**CI is the crown jewel**, and for compounding reasons: it holds the *team's* concentrated secrets (deploy keys, signing keys, every integration token) rather than one person's; it runs **unattended**, so no human notices anomalous behavior in real time; it typically has **broad, unrestricted network egress** because builds need to reach registries and APIs; and it holds **write access to production** — the entire reason CI exists. Automated dependency updates compound this further: a hostile version can land, pass CI, merge, run its hook, and exfiltrate — all without a human ever reading the diff in detail.

**Blast-radius thinking** is the unifying discipline: for any given build, enumerate exactly what secrets are in scope (and their permissions), what network destinations are reachable, and what write access is held. Combine these into a concrete worst-case narrative ("a compromised postinstall reads X, Y, Z, phones home over unrestricted egress, pushes a poisoned image using the registry token") — an uncomfortable exercise, but the only way to convert a vague fear into a prioritized fix list. The highest-leverage single change is almost always narrowing the widest-blast-radius secret: replacing a long-lived broad credential with a short-lived scoped one, restricting egress, or simply removing a secret from a build stage that doesn't need it.

**Prove it:** Write a blast-radius assessment for a real pipeline — secrets in scope, network destinations reachable, write access held, a step-by-step worst-case narrative, and the single highest-leverage change to reduce the damage.

---

## Level 7 — Generating and Consuming SBOMs: Knowing What Actually Shipped

**Capability:** Produce and query a Software Bill of Materials as an operational tool, not a filed-away checkbox.

**Concepts:** SBOM as inventory, not analysis; CycloneDX vs. SPDX formats; what it inventories (components, versions, hashes, relationships, licenses) and what it omits; build-time vs. manifest-derived SBOM; ingesting others' SBOMs; the "are we affected?" query.

**Teaching:**

Think of the nutrition label mandate: before it existed, checking for an allergen meant calling the manufacturer and waiting days. After, the answer is printed on the package. An **SBOM (Software Bill of Materials)** is that label for software — a machine-readable inventory of every component in a built artifact: name, exact resolved version, content hash, relationships (what depends on what — not just a flat list), and license metadata. Two standard formats dominate: **CycloneDX** (OWASP-originated, oriented toward security analysis, strong vulnerability-data and attestation support) and **SPDX** (Linux Foundation-originated, historically license-compliance-focused, an ISO standard, widely referenced in government contexts). Both encode equivalent underlying information; many teams generate both.

Critically, an SBOM is an **inventory, not an analysis**. It does not tell you whether a component has a known vulnerability (that requires cross-referencing against an advisory database — Level 3's job), whether a vulnerable path is reachable, or whether components are trustworthy. Generating one and filing it away provides the same security posture as generating none — the SBOM is a precondition for fast analysis, not a substitute for it.

The single most important distinction in this lesson: **manifest-derived vs. build-time SBOM**. A manifest-derived SBOM is inferred from `package.json`/`requirements.txt`/etc. without running a build — it reflects *declared intent*, may show ranges rather than resolved versions, and misses vendored code, build-plugin-introduced components, and anything the manifest doesn't fully capture. A **build-time SBOM** is generated from the actual resolved, assembled build output — capturing exact transitive versions as they truly resolved, vendored/patched code, and the precise content hash of what was actually used. The gap between the two is exactly where surprises (dependency confusion substitutions, silent transitive upgrades, unlisted vendored code) hide. The trustworthy SBOM is always a build *output*, attached to the artifact it describes (in the registry, embedded in the image, alongside the release) so the inventory travels with the thing it describes — a recipe (manifest) and a shopping list (lockfile) are not the same as the factory-printed label on the finished jar (build-time SBOM).

Consuming SBOMs is the complementary half: when a vendor or dependency ships its own SBOM, fold its component list into your own affected-or-not analysis, extending your visibility through your suppliers' trees as well as your own. The operational payoff is the "**are we affected?**" query: without an SBOM, this means grepping lockfiles across repos and asking Slack, slow and error-prone; with one, it's a programmatic search across recorded components, filtered by the advisory's affected-version range, with the relationship graph tracing the path from your direct dependency down to the vulnerable transitive one. The concrete deliverable is a tested runbook that reaches a confident, evidenced determination in minutes, not days.

**Prove it:** Generate a build-time SBOM from a real build; trace why one transitive component is present; write a short runbook for answering "are we affected?" when an advisory drops, plus one sentence on why the build-time SBOM beats a manifest-derived one.

---

## Level 8 — Provenance, Signing, and Verification: Proving Where an Artifact Came From

**Capability:** Explain the publish-then-verify loop and why it closes a gap that hashes alone cannot.

**Concepts:** build provenance as a signed, machine-verifiable statement; keyless signing and transparency logs (sigstore-style); attestations as signed claims; a fail-closed verification gate; why signing without verification (or vice versa) is worthless.

**Teaching:**

A tamper-evident pharmaceutical seal (an integrity hash) proves the box wasn't opened in transit — but says nothing about which factory made the pills, whether that factory is licensed, or whether the shipping manifest was honest. A counterfeiter can apply an identical seal to counterfeit pills. What you actually need is a certificate of origin, notarized, cross-referenced against a public registry of licensed manufacturers. **Provenance** is that certificate: a structured, signed, machine-checkable statement recording the source repository and exact commit digest, the build system and workflow definition that ran, the artifact digest produced, the timestamp, and other build inputs. Unlike a hash, provenance answers *where this came from and how it was made* — exactly the gap that sophisticated attacks (injecting malicious code upstream, before the hash is ever taken) exploit, since the resulting hash matches perfectly every time because the artifact is internally consistent with itself.

The historical hard problem was **key management**: classical signing requires a long-lived private key that lives in a CI secret, an HSM, or (worse) a developer's laptop — and a key compromised six months ago produces signatures indistinguishable from a never-compromised key. **Keyless signing** (popularized by the Sigstore project) inverts this: the signer authenticates via a short-lived **OIDC identity** token (asserting, e.g., "this workflow, this repo, this commit"), a certificate authority (Fulcio) issues a brief signing certificate bound to that identity, the artifact is signed with an ephemeral key that's then discarded, and the signature-plus-certificate is recorded in a public, append-only **transparency log** (Rekor) with a signed timestamp. There is no standing secret to steal, and — crucially — key misuse becomes *detectable after the fact* because every signing event is publicly logged; unexpected signing activity from a given identity stands out.

**Attestations** generalize this beyond provenance: any signed claim about an artifact — "this SBOM describes this artifact," "this image passed vulnerability scanning," "two engineers reviewed this" — following the in-toto framework's subject/predicate/statement structure. An SBOM you generate but never sign is documentation; the same SBOM signed and attached as an attestation becomes machine-verifiable evidence.

The loop only has value if **both ends exist**: signing at publish time is worthless if nothing verifies at consume time, and verification is impossible if nothing was signed. A **verification gate** sits before deployment/install/promotion and checks: does provenance exist; does the signature verify against the trusted CA and transparency log; does the signer identity match policy (right repo, right branch, right workflow); does the predicate (source commit, build config) match expectations. The non-negotiable design rule is **fail closed**: missing provenance, invalid signature, or policy mismatch means **reject**, not warn-and-continue. A gate that logs a warning and lets the deploy proceed anyway is not a gate — it's documentation that gets ignored under exactly the time pressure where it matters most. "Audit mode" (log-only) is a legitimate temporary migration state with an explicit sunset date, never a permanent posture. Also pin by digest, not tag, throughout: verifying `myimage:latest` and then pulling `myimage:latest` again leaves a window where the tag could point elsewhere.

**Prove it:** Write an explainer-with-diagram of the publish-then-verify loop — where signing happens, what the attestation claims, how keyless signing plus the transparency log remove the long-lived-key problem, where the gate sits — and state explicitly: missing or invalid provenance is rejected, not warned about.

---

## Level 9 — Securing the Pipeline Itself: Hardening the Highest-Value Target

**Capability:** Treat the CI/CD pipeline as the highest-value attack surface and harden it methodically, ranked by leverage.

**Concepts:** the SLSA-style source → build → distribution threat model; digest-pinning pipeline building blocks; least privilege and short-lived credentials; ephemeral isolated runners; locked-down lifecycle scripts; egress control; provenance generation in-pipeline; insider and self-hosted-runner risk; ranking tamper points by leverage.

**Teaching:**

Everything through Level 8 assumed the build system itself was honest. This level drops that assumption. **SLSA's** three-phase model gives the threat a shape: **source** (your code, and critically the pipeline definition file itself — a PR that edits a workflow YAML is a PR proposing to run arbitrary code with the runner's privileges); **build** (the CI environment that checks out, fetches, compiles, and packages); **distribution** (the registries and channels that deliver the artifact onward). Each phase hands its state to the next without the next phase re-verifying, so each handoff is a trust boundary and a place an attacker can insert a tamper or you can insert a control.

Six hardening moves address the build-phase tamper points specifically. **Digest-pin pipeline building blocks** — a workflow referencing an action by mutable tag (`actions/checkout@v4`) silently runs whatever that tag points to *today*; pinning to an immutable commit SHA means a compromised or moved tag upstream cannot change what your build executes without you deliberately updating the pin (the same discipline as Level 4's dependency pinning, applied to the pipeline's own dependencies — base images included). **Least privilege and short-lived credentials** — a job should hold only what its specific task needs, and OIDC-issued tokens that expire with the job eliminate entire classes of stored-secret risk (this is the same OIDC mechanism from Level 8, applied to cloud access broadly, not just signing). **Ephemeral, isolated runners** — a persistent runner accumulates residue (files, cached credentials, processes) across jobs; a compromised step on one job can leak into the next job that happens to share the machine; ephemeral runners are destroyed after each job so nothing persists to exploit, at the real cost of startup latency and compute expense — reserve ephemerality for jobs touching secrets or producing signed/deployed artifacts. **Lock down lifecycle scripts** in the build environment specifically — Level 5's install-script attack surface is *more* dangerous in CI than on a laptop because CI has credentials in scope; use strict, lockfile-respecting installs and `--ignore-scripts` as a default. **Egress control** — the single control that most directly defeats Level 6's phone-home pattern, regardless of how clever the payload's obfuscation is: if the runner can't reach the attacker's endpoint, exfiltration fails outright; move incrementally from unrestricted, to logged, to allowlisted. **Generate provenance in-pipeline** as a matter of course (Level 8's mechanism, wired into every build automatically, ideally by the platform observing the build rather than the[truncated]

**Insider and self-hosted-runner risk** requires structural, not trust-based, mitigations: pipeline-definition changes need second-party review just like code; secret access should be scoped and auditable; self-hosted runners (infrastructure you manage, carrying persistence and broader access risk) that process public-fork pull requests are especially dangerous — the standard mitigation is running untrusted-fork PRs in a secrets-free restricted workflow, gating the full credentialed build on explicit maintainer approval.

The expert move is **ranking tamper points by leverage** (likelihood × severity) rather than trying to fix everything simultaneously. A common ordering, context-dependent: untrusted fork PR code running with secrets in scope (often a near-certain exploit path, low-friction policy fix); unpinned actions/images (easy fix, closes a silent-swap vector); broad/long-lived credentials (reduces blast radius for everything else); unrestricted egress (strong but harder to implement cleanly); persistent runners for sensitive jobs; lifecycle scripts on install (partially mitigated by other controls already).

**Prove it:** Audit a real (or realistic) pipeline against source→build→distribution — list tamper points, the control that closes each, rank by leverage — then implement the two highest-leverage changes and document the before/after threat picture.

---

## Level 10 — The Architect: Supply-Chain Security as an Enforced Organizational System

**Capability:** Design supply-chain security as a system with policy, enforcement, and graceful failure across an entire organization.

**Concepts:** an operationalized trust model (allowed sources, provenance-to-deploy, verification as an admission *gate*); SBOMs produced and retained per release; incident response (inventory → blast-radius → rotate → rebuild-from-clean); balancing friction against assurance; distinguishing real from aspirational guarantees; verifying current tooling rather than a remembered snapshot.

**Teaching:**

A city with one extraordinarily careful master builder builds well — until she retires or the city outgrows her personal attention. A city with building codes, permit offices, and inspection checkpoints doesn't need any single person present at every site; the standard is enforced structurally. Every technique from Levels 1–9 is the careful master builder: valuable, but personally dependent, skipped under pressure, absent wherever an individual who knows it isn't present. The architect's job is embedding those techniques into a system that runs whether or not anyone remembers.

A **trust model** is a written, enforced answer to three questions: which sources are allowed (typically a single private registry proxy/mirror as the chokepoint, with private-namespace routing that never falls through to the public registry — the Level 5 dependency-confusion defense made organizational policy); what provenance an artifact must carry to progress through each environment (Level 8's signing made a deploy-blocking requirement, not an optional practice); and what rule applies to every artifact category — packages, base images, build-tool binaries, internal libraries, third-party SDKs — since an uncovered category is a gap attackers or accidents will find. This model needs an owner and a review cadence, because it goes stale as the stack evolves.

The load-bearing architectural distinction of the entire ladder: **verification as an admission gate, not advice**. A report a developer could review before deploying will not be reviewed consistently — under deadline pressure this is reliable human behavior, not a character flaw. A **gate** sits structurally in the deployment path and returns a binary pass/block; failing an unverified artifact is not optional. **Fail-closed** is the design commitment: if the verifier itself is unavailable, block the deploy rather than allow it — accepting that a verification outage creates deploy friction, because the alternative lets attackers bypass verification simply by degrading the verifier.

**SBOMs must be produced at build time (Level 7) and retained per release** — retention matters because the value is retroactive: when a disclosure lands six months after shipping, you need "which releases contain this component?" answered in minutes via working query tooling built and tested *before* the incident, not improvised during it. **Incident response** for a disclosed-compromised shipped dependency has five ordered phases, and the order is not arbitrary: (1) **inventory** — which releases are affected, fast, via retained SBOMs; (2) **blast-radius assessment** — applying Level 6's model to determine what the compromised component could actually reach; (3) **credential rotation** — done first or in parallel with rebuilding, never after, because if credentials were exfiltrated they're already compromised regardless of when you patch; (4) **rebuild from clean** — from a verified-clean source, not simply re-running old inputs, producing a fresh SBOM and provenance record; (5) **postmortem** — specific, owned, deadlined fixes to whatever gap let the incident through, not vague commitments. This runbook is worthless as a document and valuable only as a rehearsed sequence — an annual tabletop exercise ("this package was just disclosed as compromised, go") reliably surfaces missing tools and ambiguous escalation paths before a real 2am incident does.

Every control adds **friction**, and friction perceived as unreasonable gets routed around — once a bypass exists it tends to persist. The design principles: automate the common case so the compliant path requires no manual developer steps; make exceptions explicit, tracked, and requiring an authorized human decision rather than silent; stage controls to match actual risk (a marketing site is not an auth service); fail safe rather than fail open when a control can't run; and measure and prune controls that generate noise without action.

Finally, be rigorously honest about **real vs. aspirational guarantees**: an *enforced* guarantee is one the system structurally prevents violating (a gate that blocks); an *aspirational* one is a stated policy with no structural enforcement (a gate that only logs a warning). Claims like "all our builds are reproducible" or "our SBOMs are complete" are commonly overclaimed without regular verification. Maintain an explicit, reviewed list of what's enforced, what's monitored-but-advisory, and what's a stated goal only — and because this field moves fast (SLSA levels, SBOM schema versions, signing infrastructure all evolve), the master habit is to **verify current tooling and standards directly before major decisions**, rather than trusting a remembered snapshot — including this course's own qualitative, deliberately version-agnostic framing.

**Prove it:** Write a one-page architecture — trust model, provenance-to-deploy requirement and where/how the gate fails, SBOM production and retention policy, a step-by-step incident-response runbook for a disclosed-compromised dependency, and an explicit note on friction-vs-assurance tradeoffs and which guarantees are aspirational today.

---

## Glossary

- **Admission gate / fail closed** — A policy enforcement point that blocks progression unless requirements are met; "fail closed" means an uncertain or failed check defaults to blocking, not allowing.
- **Attestation** — A signed, machine-readable statement asserting a fact about an artifact (e.g., "built from this commit by this pipeline"), verified separately from the artifact itself.
- **Blast radius** — The scope of damage an attacker can do from a foothold: which secrets, systems, and downstream users are reachable.
- **Build-time vs. manifest-derived SBOM** — A build-time SBOM reflects what actually assembled and shipped; a manifest-derived one reflects declared intent and can miss transitive/vendored components.
- **CI/CD pipeline** — The automated system that builds, tests, and delivers/deploys code; a prime attacker target because it holds secrets and elevated permissions.
- **Component inventory** — The full list of libraries/frameworks/tools making up a deliverable; an SBOM is its machine-readable form.
- **Credential theft** — Capturing secrets from a compromised environment, often to pivot into further systems.
- **CVE (Common Vulnerabilities and Exposures)** — A globally unique identifier for a publicly disclosed vulnerability, assigned by the CVE Program.
- **CycloneDX** — A lightweight, security-analysis-oriented SBOM standard (OWASP), JSON or XML.
- **Delayed / conditional trigger** — A malicious package's technique of deferring harmful behavior until a specific condition (env var, hostname, date) is met, to evade casual detection.
- **Dependabot** — GitHub's automated dependency update service; opens PRs for outdated or vulnerable packages.
- **Dependency confusion** — Publishing a public package under the same name as a private internal one, betting the resolver prefers the public/higher-version copy.
- **Dependency tree** — The full graph of direct and transitive packages required to run software.
- **Deploy key** — A credential granting CI access to a repository or deployment target; high-value if stolen.
- **Digest pinning** — Specifying a dependency (or action/image) by exact content hash rather than mutable tag, so a swap can't happen silently.
- **Direct dependency** — A package explicitly declared in your manifest.
- **Eager vs. lazy updates** — Applying every update immediately (eager, small diffs, more churn) vs. deferring (lazy, quiet, riskier eventual jumps).
- **Ephemeral runner** — A CI runner provisioned fresh per job and destroyed after, preventing state/secret leakage between jobs.
- **Exact pin** — A manifest declaration naming one specific version with no range flexibility.
- **Friction vs. assurance** — The tradeoff between how much a control burdens workflow and how much real protection it provides.
- **GHSA (GitHub Security Advisory)** — GitHub's own advisory identifier namespace, often published before a CVE is assigned.
- **Incident response runbook** — A pre-written, step-by-step guide for responding to a known incident class, so panic doesn't drive 2am decisions.
- **Install-time attack surface** — Code that executes as a direct consequence of a package install command, via lifecycle scripts, before any review.
- **Integrity hash** — A cryptographic checksum in the lockfile, recomputed at install time; a mismatch blocks the install. Proves bytes match what was locked, not that those bytes are safe.
- **Keyless signing** — Signing via a short-lived certificate bound to a verified identity (e.g., an OIDC token) instead of a long-lived private key; the ephemeral key is discarded after use.
- **Least privilege** — Granting every component only the permissions it needs, no more.
- **Lifecycle script (postinstall)** — A manifest-declared command that runs automatically at install time; legitimate use is native compilation, but it's the primary install-time attack vector.
- **Lockfile** — A machine-generated file recording the exact resolved version and integrity hash of every package in the dependency tree.
- **Lockfile diff** — The set of changes to a lockfile between two states; reveals exactly what changed in the supply chain and deserves security review.
- **Manifest** — The human-maintained file declaring direct dependencies and acceptable version ranges.
- **Namespacing / scoped package** — Prefixing package names with an org identifier (`@mycompany/utils`) to reserve a namespace and block dependency confusion.
- **Network egress** — Outbound traffic from a build; restricting it is a key defense against phone-home exfiltration.
- **Obfuscation** — Deliberately transforming code (base64, hex, dynamic eval) to evade static scanning and casual review.
- **OIDC identity** — A short-lived identity token (e.g., from a CI workflow run) used to obtain temporary credentials or signing certificates without a long-lived secret.
- **osv-scanner** — Google's open-source, cross-ecosystem vulnerability scanner querying the OSV database.
- **Package registry** — A centralized server storing and distributing packages (npmjs.com, PyPI, crates.io, etc.).
- **Payload** — The malicious code or data embedded in a compromised package.
- **Phone-home / exfiltration** — A malicious package sending stolen data to an attacker-controlled server.
- **Pinning** — Fixing dependencies (or pipeline components) to specific immutable versions/digests rather than ranges/tags, so upgrades become deliberate acts.
- **Provenance** — A verifiable record of an artifact's origin: source repo, commit, build pipeline, time, conditions.
- **Reachability** — Whether a vulnerable code path is actually exercised, given how your application uses the dependency; the essential second axis of triage beyond severity.
- **Rebuild-from-clean** — Discarding a potentially compromised build environment and rebuilding entirely from known-good source, rather than surgically cleaning a live one.
- **Registry routing / scope routing** — Configuration mapping specific names/scopes to specific registries, preventing private names from ever resolving publicly.
- **Reproducible build** — A build process that always produces bit-for-bit identical output from the same inputs.
- **Renovate** — A highly configurable open-source automated dependency update tool, comparable to Dependabot.
- **Resolved version** — The exact version a package manager selects to satisfy a manifest's range; recorded in the lockfile.
- **Security advisory** — A structured disclosure describing a vulnerability, its affected/fixed versions, and severity.
- **Self-hosted runner** — A CI runner you operate on your own infrastructure, carrying persistence and access risks that managed ephemeral runners avoid.
- **Semantic versioning (semver)** — MAJOR.MINOR.PATCH convention encoding compatibility intent; a widely followed but not strictly enforced promise.
- **Severity** — A CVSS-backed rating (Critical/High/Medium/Low) of a vulnerability's worst-case impact, independent of your specific deployment context.
- **Short-lived credential** — A secret valid for a brief window, limiting the value of theft.
- **Signing** — Using a private key to produce a verifiable, tamper-evident cryptographic signature over an artifact or statement.
- **SLSA (Supply-chain Levels for Software Artifacts)** — A framework defining graduated levels of provenance trustworthiness, from level 1 (provenance exists, unverified) to level 4 (hermetic, reproducible, two-party reviewed).
- **Source / build / distribution model** — The three-phase decomposition of the software supply chain, each phase having its own tamper points.
- **SBOM (Software Bill of Materials)** — A structured, machine-readable inventory of every component in a built artifact.
- **SPDX** — A license-compliance-oriented, ISO-standard SBOM format from the Linux Foundation.
- **Strict install (lockfile-only install)** — An install mode (`npm ci`, `pip install --require-hashes`) that installs exactly what the lockfile specifies and fails on any drift.
- **Supply-chain attack** — An attack that compromises you through something you already trust (a dependency, tool, registry, CI service) rather than attacking your code directly.
- **Tamper point** — Any location in the source-to-deployed-artifact path where an attacker with sufficient access could modify the artifact undetected.
- **Transparency log** — A public, append-only, tamper-evident ledger recording signing events, making key compromise detectable after the fact (Sigstore's Rekor is the canonical example).
- **Transitive dependency** — A package your code doesn't depend on directly but which one of your dependencies (recursively) requires.
- **Triage** — Evaluating findings/updates by severity, reachability, and cost to decide urgency and action, avoiding both paralysis and negligence.
- **Trust model** — An explicit statement of what a system treats as trusted, what it verifies, and what happens on verification failure.
- **Typosquatting** — Publishing a malicious package under a name nearly identical to a popular one, hoping for a typo or copy-paste error.
- **Verification** — Checking that an artifact/signature/attestation meets a trust model's requirements before use; distinct from signing, and worthless without an enforcing gate.
- **Version range** — A manifest constraint (`^1.2.0`, `>=2,<3`) specifying acceptable versions without pinning to one exact version.
- **Vulnerability audit** — Comparing resolved dependency versions against a known-advisory database to surface findings for triage.
