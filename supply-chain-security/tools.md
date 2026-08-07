# Supply-Chain Security: Tools

> The staff engineer's instrument panel for the software supply chain — what each instrument answers, how you actually wield it under pressure, the one power move, and the blind spot that will bite you if you trust it too far.

Every rung of the [concepts ladder](./concepts.md) implies an instrument. "You run strangers' code every day" needs a way to *see* the resolved tree, not the declared list. "What you asked for vs what you got" needs the lockfile and its integrity hashes. "Prove where an artifact came from" needs something that verifies a signature and rejects what fails. This page is the panel behind the glass: the tools a staff engineer keeps warm so that when a dependency is disclosed as compromised at 2 a.m., the response is a query against instruments already running, not a scavenger hunt through builds nobody instrumented.

One framing before the panel. Almost none of these tools "secure your supply chain" in the way a junior imagines — there is no button that makes your dependencies trustworthy. Each answers one narrow question about *what you depend on, what changed, what shipped, or where it came from*. The staff skill is knowing **which question you are actually asking** and reaching for the instrument that answers exactly that, instead of running an audit when the real question was "what changed in this bump."

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **The lockfile + strict install** (committed lockfile, integrity hashes, `npm ci`-style install) | "What versions *exactly* resolved, from where, and do the bytes still match what was recorded?" | Every CI build; every install you want reproducible; the moment you suspect a swapped package |
| **The dependency audit** (`npm audit`, `pip-audit`, `osv-scanner`, Dependabot/Renovate alerts) | "Which of my resolved versions match a known published advisory?" | Continuously in CI; the instant a new CVE/GHSA drops; before every release |
| **The lockfile diff** (the diff in a pull request) | "What actually changed in this dependency bump — which versions moved, which *new transitive* packages appeared?" | Every PR that touches the lockfile; reviewing an automated update; hunting a surprise dependency |
| **The SBOM** (CycloneDX / SPDX, generated *from the build*) | "What is actually *inside* this artifact — components, versions, hashes, relationships?" | At build time as an output; when a new vuln drops and you need 'are we affected, where?' in minutes |
| **Provenance & verification** (sigstore-style signing, transparency log, attestations, a verify gate) | "Who built this, from what source and inputs, and can I *prove* it before I trust it?" | Publishing artifacts; the admission gate before deploy; auditing an artifact of unknown origin |
| **Registry / resolver / scope config** (private registry, scope routing, install-script policy) | "Can a private name fall through to a public lookup, and does install execute arbitrary code?" | Setting up a project; hardening against dependency confusion; deciding your stance on lifecycle scripts |
| **The pipeline hardening view** (CI config through the SLSA source→build→distribution lens) | "Where can the build be tampered with, what secrets are in scope, and where can a phone-home reach?" | Every deploy-path review; after any compromise; shrinking blast radius before you need to |

---

## Core tools, deeply

### The lockfile + strict install — the notarized manifest, not the wish list

**What it is.** The committed record from [rung 2](./lessons/L02-reading-the-lockfile.md) that turns loose intent ("version 4-point-something") into an exact resolved fact ("4.3.1, fetched from this URL, and here is its integrity hash"), transitively, for the entire tree. Paired with a *strict* install mode that installs **only** what the lockfile says and fails on any drift between manifest and lock.

**How a staff engineer actually uses it.** Not as a file that gets regenerated and rubber-stamped — as the **integrity boundary of the whole install**. The tutorial usage is "commit the lockfile so builds are reproducible." The staff usage is treating the integrity hash as an active tripwire: on every install the tooling re-fetches each package and checks its bytes hash to the recorded value, so a registry or man-in-the-middle that swapped the contents fails the install *loudly* instead of poisoning you silently. They run strict, lockfile-only installs in CI on purpose, because CI is exactly where an unexpected dependency change should *break the build*, not get silently resolved and shipped. And they treat "the lockfile and manifest disagree" as a signal worth stopping for, not a nuisance to `--force` past.

**The power move.** Make CI's install strict and fail-closed, so drift between what a developer declared and what the lockfile pins can never be papered over by a re-resolve. A build that quietly re-resolves ranges is a build with no integrity boundary at all; a build that refuses to install anything not in the lock is one where a tampered package announces itself.

**Its blind spot.** The lockfile proves the bytes are *the same bytes the author published* — it says nothing about whether those bytes are *safe*. A hash matches a malicious package just as faithfully as a benign one. Integrity verification defeats tampering *in transit*; it is completely silent on a hostile maintainer, a typosquat you deliberately installed, or a compromised author account that published the poison as a legitimate release.

### The dependency audit — the advisory matcher, a photograph not a promise

**What it is.** The scanner from [rung 3](./lessons/L03-auditing-known-vulnerabilities.md) that compares the exact versions in your lockfile against a database of published advisories and reports the matches — `npm audit`, `pip-audit`, `osv-scanner`, and the alert side of Dependabot/Renovate. Each advisory is a structured claim: "versions X through Y of package Z contain this flaw, identified as this CVE or GHSA, fixed in W."

**How a staff engineer actually uses it.** The tool does *matching*; the engineer does *triage*, and triage is the whole skill. The tutorial usage is "run the audit and fix everything red." The staff usage brings two questions the tool can't answer: severity (how bad if exploited) and **reachability** (do you actually call the vulnerable path, with attacker-influenced input, in a way that matters?). A critical-rated flaw in code you never execute may rank below a moderate one on your request hot path. They run the audit *continuously in CI and on new-disclosure alerts* rather than as a one-time gate, because a clean audit is a photograph of this instant, not a durable property — new advisories land constantly, so "passed today" says nothing about tomorrow.

**The power move.** When a finding lands, spend your effort on reachability before you spend it on the bump: trace whether the vulnerable function is on any path your code actually reaches. That single judgment separates the handful of findings that genuinely expose you from the constant background hum of advisories in deep transitive dependencies you'll never touch — and it's the difference between a team that triages and a team that burns out treating every alert as an emergency.

**Its blind spot.** An audit only knows what's *already been disclosed and cataloged*. It is structurally blind to the zero-day, to the freshly-published malicious package that no advisory describes yet, and to a compromise delivered as a "clean" new version. It also can't judge reachability for you — it will flag a flaw in a code path you never execute with the same red as one on your hot path. Zero findings is the absence of *known* problems, never evidence of safety.

### The lockfile diff — the change made visible

**What it is.** Not a separate product but a *discipline*: reading the lockfile's diff in a pull request as a first-class security artifact. Because the lockfile is committed, every dependency change becomes a reviewable line-by-line record of which versions moved and which packages entered the tree.

**How a staff engineer actually uses it.** As the single cheapest place to catch a hostile package *before* it's installed anywhere that matters. The tutorial mindset is "the lockfile churned, approve it." The staff mindset reads the diff the way a border agent reads a passport: a version bump you asked for is expected; a **new transitive package you didn't ask for**, appearing because some dependency's dependency pulled it in, is a thing to investigate, not wave through. This is where a dependency-confusion payload or a typosquat first becomes visible as an unfamiliar name in a diff — invisible in the manifest, plain in the lock.

**The power move.** Train the instinct (and ideally the tooling) to flag *newly-appearing package names* in a lockfile diff specifically, not just version changes. The scariest supply-chain events show up first as an unexpected name entering the resolved tree; the reviewer who notices "why is `acme-authh` suddenly in here?" catches the attack at the last cheap moment before install-time code execution.

**Its blind spot.** The diff shows *that* a package appeared and *which version* — it can't tell you the package is hostile. A benign new transitive dependency and a malicious one look identical in a diff. It surfaces the thing worth investigating; the investigation itself needs the audit, the registry, and your own eyes on what the package does at install time.

### The SBOM — the itemized manifest of what actually shipped

**What it is.** The Software Bill of Materials from [rung 7](./lessons/L07-generating-and-consuming-sboms.md): a standard machine-readable inventory (CycloneDX or SPDX) of every component inside what you built — names, versions, content hashes, the relationships between them, often licenses. The staff distinction is that a trustworthy SBOM is a **build output**, captured from the process that actually assembled the artifact, not a document derived by re-reading the manifest.

**How a staff engineer actually uses it.** As an *operational query target*, not a compliance file to generate and forget. The tutorial usage is "produce an SBOM to check a box." The staff usage is standing up SBOMs so that when a vulnerability in some widely-used library is disclosed at 2 a.m., the question "are we affected, and *where*?" is answered in minutes by querying inventories rather than in days by spelunking through builds. They insist the SBOM come from the build precisely because *declared* and *shipped* can diverge — vendored code, components pulled in by mechanisms the manifest doesn't capture, the real resolved versions — and that divergence is exactly where the unpleasant surprises live.

**The power move.** Attach the SBOM to the artifact it describes and retain it per release, so the inventory travels with the thing and you can answer "what's in *this* running version?" retroactively, months later, for a release you'd otherwise have to reconstruct. An SBOM you generated but can't map back to a deployed artifact answers the wrong question.

**Its blind spot.** An SBOM inventories *what is present*, not *whether any of it is vulnerable or malicious* — it's the input to that analysis, not the analysis. It's also only as honest as the moment and method of its capture: a manifest-derived SBOM misses what the build actually pulled in, and even a build-time SBOM can't see a payload that a component fetches *at runtime* rather than shipping in the artifact.

### Provenance & verification — proving origin, and the gate that enforces it

**What it is.** The signed, machine-checkable statement from [rung 8](./lessons/L08-provenance-signing-and-verification.md): "this artifact was built by this pipeline, from this source commit, with these inputs." Signing binds the claim to an identity; the sigstore-style modern approach sidesteps long-lived private keys with a *short-lived* certificate bound to a verified identity and records the signature in a public, append-only **transparency log**. These signed claims are *attestations*; verification is the act of *checking* them before you trust.

**How a staff engineer actually uses it.** As a closed loop, not a one-sided ceremony. The tutorial usage is "sign your releases." The staff usage insists both ends exist: signing at publish time is worthless if nothing verifies at consume time, and verification is impossible if nothing was signed. They implement verification as an **admission gate** — the pipeline or deployment *rejects* an artifact whose provenance doesn't verify, rather than logging a warning developers learn to scroll past. They value the transparency log for exactly what a bare hash can't give: a public, tamper-evident record of *who signed what and when*, with no durable private key sitting around to be stolen.

**The power move.** Make the failure mode you actually want explicit and enforced: an artifact with **missing or invalid provenance gets rejected, not warned about**. "Verified" means nothing if the verifier can be bypassed — the entire value is in the gate that says no. Wire it so the default for an unverifiable artifact is *blocked deploy*, and prove the gate can't be skipped.

**Its blind spot.** Provenance proves *where an artifact came from and who built it* — it does not prove the *inputs to that build were themselves clean*. A perfectly-signed artifact built by your legitimate pipeline from your real commit can still be poisoned if a compromised dependency executed inside that build. Provenance closes the "is this the real artifact?" gap; it says nothing about whether the real artifact was assembled from a compromised source or a hostile dependency.

### Registry / resolver / scope config, and the pipeline hardening view

These two share the theme of [rungs 5](./lessons/L05-typosquatting-and-dependency-confusion.md), [6](./lessons/L06-anatomy-of-a-compromise.md), and [9](./lessons/L09-securing-the-pipeline-itself.md): the attack arrives through resolution and detonates in the pipeline, so you need instruments pointed at *how names resolve* and *what the build can reach*.

The **registry / resolver / scope config** answers whether a private name can fall through to a public lookup and whether install is a code-execution event. A staff engineer scopes and namespaces internal packages so their names can't be squatted, configures scope routing so private names resolve *only* against the private registry and never fall through to the public one (the exact hole dependency-confusion exploits), and sets a deliberate stance on lifecycle/`postinstall` scripts so installing a dependency isn't an immediate arbitrary-code-execution event on the machine and the CI runner. *Power move:* close the confusion hole structurally — pin the source for internal scopes so a public package with the same name at a higher version can never win resolution. *Blind spot:* it governs *how names resolve*, not whether a correctly-resolved package is benign; a legitimately-installed typosquat resolves perfectly.

The **pipeline hardening view** is the CI configuration read through the SLSA source→build→distribution model, asking at each hop "how could someone tamper here, and what could a hostile dependency reach if it executed in this build?" The staff engineer pins the pipeline's *own* building blocks — actions and base images — to immutable digests so a moved tag can't swap them, grants the build least privilege and short-lived credentials, runs on ephemeral isolated runners so untrusted pull-request code never shares an environment with real secrets, and constrains network egress so a phone-home has nowhere to call. *Power move:* constrain egress — it's the single control that most directly defeats the exfiltration pattern from [rung 6](./lessons/L06-anatomy-of-a-compromise.md), because even a payload that runs can't ship what it harvested if it can't reach the network. *Blind spot:* it hardens the *build environment*; it can't see a dependency that behaves perfectly in CI and detonates later on a conditional trigger in production.

---

## Choosing under pressure

**"A dependency we ship was just disclosed as compromised."** Reach first for the **SBOM query**, not the audit. The question is "which of our releases contain it, and where is it running?" — and retained, build-time SBOMs answer that in minutes while the org without them spends days reconstructing builds. Only once you know the blast radius do you rotate anything the build could have reached and rebuild from clean. Auditing your current tree tells you about *today's* installs; the SBOM tells you what's already *in production*.

**"An automated dependency-update PR is open and I have to decide whether to merge."** Reach first for the **lockfile diff**, then the **audit**. Read the diff for *new transitive names*, not just the version you asked to bump — the payload of a confusion or typosquat attack rides in as an unfamiliar package, and the diff is the last cheap place to catch it before install. The audit confirms the bump actually clears the advisory you're bumping for; tests gating the merge confirm it didn't break you.

**"We're setting up a new internal package / new project."** Reach first for the **registry and scope config**, before you write a line of dependency code. Scope and namespace the internal package, and route its scope so it *cannot* resolve publicly — because dependency confusion is defended at setup time, not discovered at incident time. Retrofitting scope routing after an attacker has claimed your name on the public registry is far worse than an hour of config now.

**"We're about to let this artifact reach production for the first time."** Reach for the **provenance verification gate and the pipeline hardening view together**. Confirm the artifact carries valid provenance and that the gate *rejects* it if it doesn't, and confirm the build that produced it ran with least privilege, pinned building blocks, and constrained egress. These are the two failure surfaces — an unverifiable artifact and a tamperable build — that the lockfile, audit, and diff (all pointed at source and dependencies) never look at.

---

## Setup that pays rent

The staff move that separates a controlled incident from a scramble is that **the incident is not the time to add instrumentation** — not the SBOM, not the audit, not the provenance gate, not the egress control. Each of these must be in place *before* the compromise, because their whole value is capturing or constraining a moment you can't rewind. Configure these when it's calm:

- **Generate and retain a build-time SBOM for every release, mapped to the deployed artifact.** The most demoralizing sentence in a supply-chain incident is "we don't know which releases contained it." An SBOM produced after the disclosure can't tell you what shipped six months ago; one retained per release answers "are we affected, where?" in minutes. This is the highest-leverage pre-work on the page.
- **Make strict, lockfile-only installs and continuous auditing the CI default, not a personal habit.** A build that re-resolves ranges has no integrity boundary, and an audit that runs only when someone remembers protects nothing. Applied org-wide, a new repo is born verifying its bytes and matching against advisories on every push.
- **Close the dependency-confusion hole at project setup.** Scope internal packages and route those scopes so private names can *never* fall through to a public registry. Retrofitting this after an attacker squats your name publicly is an incident; doing it in daylight is a config line.
- **Stand up the provenance verification gate as fail-closed before you rely on it.** Signing without an enforcing verifier is theater. Wire the gate so an artifact with missing or invalid provenance is *blocked*, and prove it can't be bypassed — during a fire is not when you want to discover the gate only warned.
- **Constrain build egress and scope build credentials while the system is healthy.** Migrating a pipeline to least privilege and locked-down egress under incident pressure is how outages happen. Do the hardening from rung 9 calmly, so that when a hostile dependency does execute in CI, there's simply little for it to reach and nowhere to phone home.
- **Write and rehearse the disclosed-compromise runbook: inventory → blast-radius → rotate → rebuild-from-clean.** Response to a shipped compromised dependency should be a drilled sequence — query the SBOMs for affected releases, assess what the build could have reached, rotate those credentials, rebuild from a clean tree — not improvisation at 3 a.m. Rehearsing it once on a low-stakes finding is how the real one goes calmly.

The through-line: every instrument on this panel is most valuable *before* you need it. The SBOM already retained, the audit already running, the confusion hole already closed, the gate already rejecting, the egress already constrained — that pre-work is the actual job. See [debug.md](./debug.md) for how you drive these instruments once something has already gone wrong.
