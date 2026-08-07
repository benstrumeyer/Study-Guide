# Supply-Chain Security: Debugging at Staff Level

> When the code is innocent and the compromise came through something you trusted — a taxonomy of how the supply chain fails, the first-fifteen-minutes triage order, how to bisect the search space, the classic nightmare bugs, the false trails that eat afternoons, and when a staff engineer stops root-causing and stabilizes instead.

Debugging a supply-chain problem is not like debugging your own program. Your program fails because of *your* code; a supply-chain failure comes through code you never wrote, never read, and often can't see — a transitive dependency six levels down, a package that runs at install time before your program starts, a build tool that changed under a mutable tag, an artifact that isn't the one you tested. The defining trait is that **the fault lives outside your source and often outside your awareness**, and the symptom surfaces far from — sometimes in an entirely different environment from — its cause. This playbook assumes the vocabulary of [the concepts ladder](./concepts.md) — the dependency iceberg, lockfile and integrity hashes, advisories and reachability, typosquatting and dependency confusion, the phone-home and blast radius, SBOMs, provenance, the SLSA source→build→distribution model — and the instruments on [the tools page](./tools.md). The staff skill is not knowing more scanners; it is knowing *where to look first and why that order*, and knowing when to stop investigating and shrink the blast radius instead.

---

## How this layer fails

The characteristic failure modes of the supply chain are specific, and naming them is half the battle:

- **The invited intruder.** Nothing broke *your* front door — a package inside your trust boundary went hostile: a maintainer account was compromised and published a poisoned release, a legitimate package was sold to a bad actor, or a dependency's own dependency turned. The code you wrote is innocent; something you already trusted betrayed you.
- **Install-time detonation.** The payload runs during `install`, via a lifecycle/`postinstall` hook, *before a line of your program executes* — which means the compromise owns your laptop and your CI runner at install time, not run time. The failure has already happened by the time you'd think to look at your app.
- **Name-resolution attacks.** You got a package you didn't mean to: a **typosquat** (a name one keystroke off a real one) or **dependency confusion** (a public package shadowing your private internal name because the resolver preferred the public source or a higher version). You didn't typo anything in the confusion case — the namespace itself was undefended.
- **Integrity drift.** The bytes you installed aren't the bytes the author published — a swapped package in transit, a compromised registry, a mirror serving different content. This is the one class the integrity hash *does* catch, which is exactly why a hash *mismatch* is a loud, specific signal and not noise.
- **The advisory you already had.** A dependency was carrying a known, disclosed vulnerability the whole time — no clever attack, just an un-triaged finding or a frozen codebase running known-vulnerable code with no path to a fix.
- **Provenance gaps.** An artifact of unknown or unverifiable origin advanced toward production because nothing checked it was built by your pipeline from your source — the door left open for a swapped artifact at the distribution hop.
- **The shipped-vs-declared gap.** What actually got assembled and shipped differs from what your manifest declared — vendored code, components pulled in by mechanisms the manifest doesn't capture, real resolved versions that drifted from intent. The surprise lives precisely in that gap.
- **Delayed / conditional payloads.** The hostile code hides behind a trigger — a date, a target check, a specific environment — so it stays dormant on the maintainer's laptop and in obvious tests, and fires only later, on the right target. "It passed all our tests" is fully compatible with "it was always going to detonate in prod."

Notice how many of these are *invisible in your diff and dormant in your tests*. That is the defining trait of this layer: the failure originates outside your code and frequently doesn't fire when or where you're looking.

---

## The triage sequence — the first fifteen minutes

Order matters because it cuts the biggest branches of the search tree first, and because in this domain the *first move is often containment, not investigation*. Work it top to bottom and stop when a step localizes the fault:

1. **Decide first: is this an active compromise or a passive finding?** A disclosed-compromised package that *runs in your build or ships to users* is an incident — you're on the containment clock. A newly-disclosed advisory in a dependency you haven't shipped yet is a triage task. *Why first:* it forks the entire response into "stabilize now" versus "investigate calmly," and getting this fork wrong either wastes an emergency or under-reacts to a real breach.
2. **If it's live, scope the blast radius before you root-cause.** Query your SBOMs: which releases contain the compromised component, and where are they running? Then ask what that build could *read, reach, and modify* — secrets in scope, network egress, write access to production. *Why second:* in a real compromise the value of the next hour is in knowing what to rotate and rebuild, not in understanding the payload's cleverness. Blast radius drives every containment decision that follows.
3. **Read what actually resolved and what changed — the lockfile, not the manifest.** The manifest is intent; the lockfile is fact. Compare the current resolved tree against the last-known-good lockfile and look specifically for **new or unexpected package names**, not just version bumps. *Why third:* the payload of a confusion or typosquat attack shows up as an unfamiliar name in the resolved tree, invisible in the manifest — and a lockfile diff is the fastest way to see it.
4. **Check for integrity drift explicitly.** Did any install produce a hash mismatch, or was strict lockfile-only install bypassed? A mismatch convicts *transit/registry tampering* specifically and points you at a completely different investigation than a hostile-but-authentic package. *Why fourth:* it's a cheap, decisive test that either names the fault class outright or exonerates the entire "swapped bytes" branch.
5. **Locate the detonation on the timeline: install, build, run, or distribution?** Install-time (a lifecycle script), build-time (a payload executing in CI), run-time (behavior in the shipped app), or distribution (a swapped artifact) are four different worlds with four different instrument sets. *Why fifth:* the stage instantly narrows which tools are even relevant and which secrets were in scope when it fired.
6. **If it's a shipped/prod symptom, verify provenance and the shipped-vs-declared gap.** Confirm the artifact in the broken environment carries valid provenance and is the one you tested, then compare its SBOM against what you declared. A provenance gap or a shipped component the manifest never named is the smoking gun. *Why last in triage:* by here you've ruled out an obvious resolution attack and integrity drift, so the remaining suspect is the gap between what you declared, what you built, and what actually reached production.

The spine of this order: **contain before you investigate, and check the cheapest source-invisible causes — resolution, integrity, the shipped-vs-declared gap — before you try to understand a payload.** You spend the first fifteen minutes deciding *whether you're in an incident* and *which world the fault lives in* before you spend an hour reverse-engineering obfuscated code.

---

## Localizing the fault

The core question is always: *how do I cut the search space in half here?* The bisections specific to this domain:

- **Bisect across time (last-known-good lockfile).** Diff the current resolved tree against the last lockfile you trusted. Everything that changed — versions *and* newly-appeared transitive packages — is your suspect set. A single unfamiliar name in that diff often names the attack outright.
- **Bisect declared from shipped.** Compare the manifest against a build-time SBOM. Anything in the SBOM that the manifest never declared — vendored code, an unexpected transitive component, a drifted version — is where the surprise lives, and the gap collapses "what did we ask for vs what did we ship?" in one comparison.
- **Bisect install-time from run-time.** Install the dependencies with lifecycle scripts disabled (or in an isolated sandbox) and watch whether the malicious behavior still occurs. If the payload fired at install and not at run, you've halved the search to lifecycle hooks; if it's run-time, you're looking at the shipped code path instead.
- **Bisect authentic from tampered (the integrity hash).** A hash mismatch means the bytes differ from what the author published — transit or registry tampering. A hash *match* on a hostile package means the author (or their compromised account) published the poison itself. One check separates "someone swapped it" from "the source is bad," two entirely different investigations.
- **Bisect direct from transitive.** Determine whether the suspect package is something you declared or something pulled in beneath a declared dependency. A transitive culprit redirects the whole investigation toward *which of your direct dependencies dragged it in*, and often toward that intermediary's own compromise.
- **Bisect artifact from build.** For a shipped symptom, verify whether the artifact carries valid provenance from your pipeline. If provenance is missing or invalid, the fault is at the distribution seam (a swapped artifact); if provenance is valid but the artifact is still poisoned, the compromise happened *inside* a legitimate build — a hostile dependency executing in CI.

The meta-move: whenever you can construct an A/B where *one variable differs* — this tree vs the last-good tree, declared vs shipped, install-scripts-on vs off, hash-match vs mismatch, direct vs transitive, valid-provenance vs not — you have a bisection, and each one halves the space.

---

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

- **The dormant / conditional payload.** A compromised package sat quietly through every test and every review, then detonated later — on a date, against a specific target, in production only — because the payload gated itself to hide from the maintainer's laptop and obvious test conditions. **Corner it:** stop trusting "it passed our tests" as evidence of safety, because a conditional payload is *designed* to pass them. Reason about the untrusted-input and untrusted-environment paths explicitly, inspect what the package does at install and run time in an isolated sandbox rather than a normal test run, and suspect anything that behaves differently depending on *when* or *where* it runs. You've cornered it when you can show the trigger condition, not just the absence of misbehavior in your test suite.
- **The dependency-confusion shadow.** Your build pulled the attacker's public `acme-auth` instead of your private one, because the resolver preferred the public registry or a higher version — and nothing you typed was wrong. **Corner it:** compare *where each package resolved from*, not just its name and version; the tell is an internal name resolving against the public registry. The fix is structural, not a version pin — scope and namespace internal packages and route those scopes so private names can *never* fall through to a public lookup. You've fixed it when the internal name provably cannot resolve anywhere but the private source, regardless of what version exists publicly.
- **The install-time phone-home in CI.** Everything looks green, but a dependency's `postinstall` script executed in your CI runner — the crown jewel that holds deploy keys, installs updates unattended, and has broad egress — and quietly shipped secrets to an attacker endpoint before your build even compiled. **Corner it:** reason about *blast radius at install time*, not run time: enumerate what secrets were in scope and what the runner could reach on the network *during install*. The tell is often egress to an unexpected destination, which is why constrained egress both prevents the attack and makes it visible when something tries. You've cornered it when you can name what the install-time code could read and where it could send it — and closed it by removing the secrets from that scope and cutting the egress.
- **The transitive culprit nobody declared.** The compromised package isn't in your manifest at all — it rode in beneath a dependency of a dependency, so every search of *your* declared list comes up empty while the poison sits three levels down. **Corner it:** work the resolved tree, not the manifest, and trace the culprit *upward* to the direct dependency that dragged it in — that intermediary is usually where the real story is (a compromised or careless maintainer who took on the bad dep). You've cornered it when you can name the full chain from your direct dependency down to the hostile package.
- **The shipped-but-not-declared component.** Production is behaving in a way no code in your repo explains, because what actually shipped includes something the manifest never captured — vendored code, a component pulled in by a build mechanism, a resolved version that drifted from intent. **Corner it:** trust the build-time SBOM over the manifest, because the SBOM records what was *assembled* and the manifest records what was *asked for*, and the difference is exactly where this bug hides. You've cornered it when the SBOM shows a component whose presence you can't explain from your declared dependencies — and traced why the build pulled it in.

---

## False trails

Symptoms in this domain that reliably point people at the *wrong* cause:

- **"The audit is clean, so we're safe."** A clean audit means no *known, disclosed* advisory matches your versions right now. It is completely blind to the zero-day, the freshly-published malicious package, and the compromise delivered as a "clean" new release. Absence of known findings is not evidence of safety, and treating it as a durable property is how a fresh compromise walks straight past you.
- **"The integrity hash matched, so the package is fine."** The hash proves the bytes are the same bytes the author published — it says nothing about whether those bytes are hostile. A hash matches a poisoned package published by a compromised maintainer account exactly as faithfully as a benign one. Integrity defeats tampering *in transit*; it is silent on a bad author.
- **"It's failing in production but passed every test, so it must be our config or infra."** A dormant or conditional payload is *built* to pass tests and fire only in production. "Passed tests, breaks in prod" is a signature of a triggered supply-chain payload as much as of a config bug — don't let the clean test run steer you away from the dependency that changed.
- **"We didn't typo anything, so it can't be a name attack."** Dependency confusion requires no typo at all — you spelled your internal package name perfectly and the resolver handed you the attacker's public one. "Our names are correct" rules out typosquatting but not confusion; check *where* names resolved, not just how they're spelled.
- **"It's a transitive dependency, so it's not really our problem / not our fault."** Transitive code runs with exactly the same privileges as direct code — it installs on your machines, executes in your CI, and ships to your users. "We didn't choose it directly" changes nothing about the blast radius; the depth in the tree is irrelevant to what the payload can reach.
- **"We removed the bad package, so the incident is over."** If that package executed at install or build time, removing it from the tree does nothing about the secrets it already read or the backdoor it may have planted in your *own* shipped artifact. The dependency is gone; the credentials it exfiltrated are still valid and the poisoned artifact may still be deployed. Removal is not remediation.

The unifying lesson: in this domain, *the reassuring signal is the dangerous one*. Clean audits, matching hashes, passing tests, correctly-spelled names, and removed packages all feel like all-clears and none of them are — because the whole point of a supply-chain attack is to arrive through something that looks trustworthy.

---

## When to stop debugging

A staff engineer knows that root-causing and containing are different jobs, and that *when a compromise is live, containment wins.* You stop investigating the payload and stabilize when:

- **A compromised dependency has run in your build or shipped to users.** The clock is running against exposed secrets and affected users, not against your curiosity about how the payload works. **Contain first:** rotate every credential the compromised build could have read (assume anything in scope is burned), pull or roll back affected releases, and rebuild from a clean, verified tree — using retained SBOMs to know exactly which releases and credentials are in scope. Understand the obfuscated payload *after* the secrets are dead and the bad artifact is out of production.
- **You can't yet tell how far it reached, and it's live.** Uncertainty about blast radius is a reason to contain *wider*, not to keep investigating narrower. Rotate and rebuild on the conservative assumption while you scope precisely; an over-rotation costs an afternoon, an under-rotation costs a breach.
- **You've spent your triage budget without localizing a live symptom.** If the first fifteen minutes didn't fork the search into a world and users or production secrets are exposed, mitigate — rotate, roll back, quarantine the suspect dependency — rather than pressing on under pressure where you'll make mistakes.

**Preserve evidence while you contain** — this is the part amateurs skip and regret. Before you rotate, rebuild, or purge: capture the exact *resolved tree and lockfile* that was live, snapshot the *suspect package's contents* (the payload itself — the thing you'll need to understand what it did), record the *SBOM and provenance* of the affected artifact, and save the *build and install logs* that show what ran and what it reached. Rotating credentials and rebuilding from clean can *destroy the very state that explains the compromise* — the malicious version may be yanked from the registry the moment it's disclosed, so if you didn't snapshot the payload you may never see it again. The discipline is: contain the exposure for users and secrets, but freeze a forensic snapshot — the package, the tree, the logs, the artifact — so the post-incident analysis has something real to work from.

The staff judgment underneath all of this: your job in a live supply-chain compromise is not to *understand the attacker* as fast as possible — it's to *shrink and close the blast radius* as fast as possible, and understanding is what you do once the secrets are rotated and the poison is out of production. Contain first, preserve evidence, root-cause second.

---

## See also

- [Tools: the instrument panel](./tools.md) — which instrument answers which question, and each one's blind spot.
- [Concepts ladder](./concepts.md) — the ten rungs this playbook stands on.
- Lessons most relevant to debugging: [L05: typosquatting, dependency confusion, and the hostile package](./lessons/L05-typosquatting-and-dependency-confusion.md) · [L06: anatomy of a compromise — the phone-home and the blast radius](./lessons/L06-anatomy-of-a-compromise.md) · [L07: generating and consuming SBOMs](./lessons/L07-generating-and-consuming-sboms.md) · [L09: securing the pipeline itself](./lessons/L09-securing-the-pipeline-itself.md)
- Sibling guides: [Secrets & key management](../secrets-management/_index.md) · [CI/CD pipelines](../cicd-pipelines/_index.md) · [Incident response](../incident-response/_index.md)
