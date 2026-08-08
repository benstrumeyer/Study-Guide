# The Architect: Supply-Chain Security as an Enforced Organizational System

> **The question shifts**: not "can I apply this technique?" but "does this hold across the whole org, under deadline pressure, when something goes wrong at 2 a.m.?"

**Tier:** Master  ·  **Lesson handle:** A one-page supply-chain security architecture for an org — the trust model (allowed sources, provenance-to-deploy, where the verification gate sits and how it fails), how SBOMs are produced and retained, a step-by-step incident-response runbook for a disclosed-compromised shipped dependency, and explicit notes on friction-vs-assurance tradeoffs and which guarantees are aspirational today.

---

## Intuition

Imagine a city that builds well because it has one extraordinarily careful master builder. Every house she touches is done right: the foundations are deep, the wiring is inspected, the load-bearing walls are correctly placed. But when she retires — or when the city doubles in size and she is spread thin — buildings start failing. The knowledge lived in one person's head, and the system depended on her being present.

Now imagine a city with building codes, permit offices, and inspection checkpoints. A new contractor who has never met the master builder still cannot pour a slab without a passing soil test and a signed permit. The electrical work cannot be covered until an inspector signs off. A certificate of occupancy is withheld until the final walkthrough passes. No single person needs to be present at every site. The standard is enforced structurally, not personally.

That is the difference between supply-chain security as a practice you apply and supply-chain security as an organizational system. Every technique on rungs 1 through 9 — lockfile integrity, vulnerability triage, namespace defense, blast-radius bounding, SBOM generation, provenance signing, pipeline hardening — is valuable. But each of these, alone, is the careful master builder. Someone who knows the technique applies it when they remember to, skips it when under pressure, and leaves a gap whenever they move to a different team. The architect's job is to embed those techniques into the system so they run whether or not any individual remembers.

There is also the fire-drill problem. A city that has never run a fire drill will improvise badly when a real fire starts. The suppression equipment may be there, the exits may be correct, but people will freeze, routes will be blocked, and the incident will take three times as long to contain as it should. Supply-chain incidents work the same way. If you have never practiced the response path — from "we just got a disclosure" to "we know exactly which releases are affected, we have rotated the credentials the malicious package could have touched, and we have a clean rebuild running" — you will improvise badly at 2 a.m. with a room full of panicking stakeholders. The runbook and the rehearsal are not optional polish. They are load-bearing.

---

## What's actually happening

### The trust model: which sources are allowed, and what must an artifact carry to deploy

A trust model is a written, enforced statement of what your organization accepts as trustworthy and under what conditions. Without it, trust is implicit and inconsistent: different teams make different calls, often based on convenience, and nobody has a canonical answer to "where are we allowed to pull packages from?"

A minimal trust model for a software organization covers three questions.

**Allowed sources.** Which registries and artifact stores are permitted? Most organizations settle on a private registry proxy — an internal mirror that pulls through to the upstream public registry, applies policy checks, and caches results. Packages that pass policy are cached; packages that fail are blocked. This single chokepoint is far more governable than every developer pulling directly from the public internet. The internal proxy also gives you a place to enforce namespace routing: packages in your private namespace resolve internally and never go to the public registry, which is the primary defense against dependency-confusion attacks (covered in rung 5). The trust model states this explicitly: `registry.internal.example.com` is the allowed source; direct public-registry access from CI is not.

**What provenance an artifact must carry to deploy.** This is where signing and attestations from rung 8 become organizational policy rather than optional practice. An artifact that reaches your deployment gate must have a provenance attestation — a signed record of where it was built, from which source commit, by which pipeline, at which time. The gate verifies this attestation before allowing the deploy to proceed. An artifact without a valid attestation is blocked. This sounds simple but requires two things that organizations often lack: a build system that consistently generates and signs provenance, and a deployment gate that consistently checks it. Both halves must be in place for the policy to have teeth.

**The boundary of internal versus external.** Not all artifacts are packages from a public registry. Your trust model also covers container base images, build tool binaries, internal shared libraries, and third-party SDKs delivered outside the standard package ecosystem. Each category needs an explicit rule: where is the allowed source, what integrity check is required, and what provenance is expected? Leaving categories uncovered leaves gaps that attackers or accidents can walk through.

The trust model is a living document, not a one-time exercise. As your stack evolves, new artifact categories appear. The model needs a review cadence — typically tied to major architecture changes and at least annually — and an owner who is accountable for keeping it current.

### Verification as an admission gate, not advice

This is the load-bearing architectural distinction of the whole ladder, and it is worth stating bluntly: advice gets ignored; gates block.

If your SBOM tooling generates a report that a developer could review before deploying, that review will not happen consistently. Under deadline pressure, under oncall exhaustion, under the assumption that someone else already checked, the review gets skipped. This is not a character flaw; it is how humans behave under pressure, reliably and predictably, across every organization that has ever tried to make security a manual review step.

An admission gate is structurally different. The gate sits in the deployment path — in CI, in the artifact registry, in the Kubernetes admission controller, in the release automation — and it returns a binary result: pass or block. If the artifact lacks a valid provenance attestation, the deploy does not proceed. If the SBOM scan shows a critical-severity, reachable vulnerability in a component with no available patch, the deploy does not proceed without an explicit exception approved through a tracked process. The human decision is required for the exception, not for the common case.

Fail-closed behavior matters here. A gate that fails open on error — that allows a deploy when it cannot reach the attestation verifier — is not a gate; it is a speedbump with a sign that says "ignore me during outages." A gate that fails closed on error blocks the deploy when verification is unavailable. This creates operational friction (a build-system outage blocks deploys), which is why the gate design must be paired with operational reliability for the verification infrastructure. The design choice is explicit: you accept that a verification-system outage blocks deploys, because the alternative is that attackers can always bypass verification by causing the verifier to be unavailable.

There is a spectrum here, and the right point on that spectrum depends on the risk profile of what you are deploying. A team shipping a static marketing site has a different threat model than a team shipping the authentication service. The architect's job is to set the gate to match the actual risk, not to apply a single maximum-security policy everywhere (which will be routed around) or a single permissive policy everywhere (which provides no assurance).

### SBOMs per release, retained

An SBOM produced once and discarded is a compliance checkbox, not a security tool. The security value of an SBOM is retroactive: when a disclosure arrives six months after a release shipped, you need to be able to answer "which of our releases in production contain this component at this version?" in minutes, not days.

The architecture requires that SBOMs are generated at build time — not inferred from manifests, but recorded from the actual resolved dependency tree as the build ran. This matters because the manifest-derived SBOM reflects intent; the build-time SBOM reflects reality. If a developer ran a local build with a different lock than the CI build, or if a transitive dependency was resolved differently due to a registry state change between two builds, the manifest-derived SBOM will not catch it. The build-time SBOM will.

Retention means two things: storage and accessibility. Storage means the SBOM for every release is kept in a content-addressed artifact store, linked to the release it describes by a deterministic reference — typically the artifact digest. Accessibility means the tooling to query "which releases contain component X at version Y" is in place and practiced. A well-stored SBOM that requires custom scripting to query under incident conditions is better than nothing, but the time to build the query tooling is before the incident, not during it.

The SBOM schema — CycloneDX or SPDX — matters less than consistency. Pick one, mandate it across the organization, and build your tooling on top of it. Teams using different schemas create a query problem: to answer "are we affected?" across the fleet, you need either a translation layer or a normalization step. Eliminating that inconsistency is an architectural decision made once rather than a per-incident headache.

Provenance attestations are the complement to SBOMs. Where the SBOM answers "what is in this artifact?", the provenance attestation answers "where did this artifact come from?" — the source repository, the commit SHA, the pipeline run, the build environment. Together, SBOM plus provenance gives you the full picture: a complete inventory of components and a verifiable chain of custody. Generating both by default, for every release, is the baseline the architecture should enforce.

### Incident response: the hard part

Every other section of this lesson is about preventing bad things. This section is about what happens when prevention fails — because it will, eventually. A disclosed vulnerability will affect a component you ship. A package in your supply chain will be compromised. A build artifact will turn out to have come from a tampered source. The question is whether you respond with a practiced, effective plan or with frantic improvisation.

A supply-chain incident response runbook has five phases, and the order matters.

```mermaid
flowchart TD
    P1["Phase 1: Inventory<br/>(SBOM query)"] --> P2["Phase 2: Blast-radius assessment"]
    P2 --> P3["Phase 3: Credential rotation"]
    P3 --> P4["Phase 4: Rebuild from clean"]
    P4 --> P5["Phase 5: Postmortem"]
```
*The five-phase incident-response sequence — rotation happens before or alongside the rebuild, never after.*

**Phase 1: Inventory.** The first question is "which of our releases contain the affected component at the affected version?" With retained SBOMs and working query tooling, this takes minutes. Without them, it takes hours or days of manual archaeology through lockfiles, container image manifests, and build logs — during which you do not know your blast radius, cannot make a good triage decision, and cannot communicate accurately to stakeholders. This is the phase that validates or exposes the SBOM retention decision.

**Phase 2: Blast-radius assessment.** Once you know which releases are affected, you assess what those releases expose. Which environments are they running in? What secrets, credentials, and network access did the compromised component have access to during builds and runtime? This assessment follows the blast-radius model from rung 6: a compromised package that ran during an isolated build with no access to production credentials is a very different situation from a compromised package that ran in a CI pipeline with access to deploy keys and production API tokens. The assessment output is a prioritized list of actions, not a uniform "patch everything."

**Phase 3: Credential rotation.** Before you rebuild, you rotate any credentials that the affected component could have touched. This is not optional and it is not sequenced after the rebuild. The reason is that if the component was malicious and did exfiltrate credentials, those credentials are already compromised regardless of whether you patch. Rebuilding without rotating credentials leaves the attacker's foothold in place. Rotation comes first, or in parallel with the rebuild — never after.

The rotation scope is determined by the blast-radius assessment. If the affected component ran in CI with access to a deploy key, that deploy key is rotated. If it ran with access to a secrets manager path, those secrets are rotated. Over-rotating — rotating things that were definitely not in scope — is acceptable. Under-rotating because you are not sure is not.

**Phase 4: Rebuild from clean.** Once credentials are rotated, you rebuild the affected artifacts from a known-clean source — a source commit that predates the compromise, or a patched version that has been verified. "Rebuild from clean" is not the same as "rebuild from the same inputs." If the compromise was in the supply chain, your previous inputs are suspect. The rebuild should use the updated, clean version of the affected component, should run through the same attestation and verification pipeline as any other release, and should produce a new SBOM and provenance record for the clean release.

**Phase 5: Retroactive verification and postmortem.** After the immediate incident is resolved, you close the loop. Did your verification gates catch this? If not, why not — was it a gap in the trust model, a gate that failed open, an SBOM that didn't include transitive dependencies? The postmortem should produce specific changes to the architecture, not vague commitments to "do better." Each identified gap gets an owner and a deadline.

The runbook is not valuable as a document. It is valuable as a practiced sequence. Organizations that rehearse incident response — even as a tabletop exercise, walking through a hypothetical "this package was disclosed as compromised, go" — discover gaps in their tooling, ambiguities in their escalation paths, and missing automation before a real incident. The rehearsal should happen at least annually and after any significant change to the build or deployment architecture.

### Friction vs assurance: the real engineering tradeoff

Every security control you add creates friction. A verification gate adds latency and a new failure mode to the deploy path. A mandatory SBOM generation step adds build time and a dependency on SBOM tooling. A private registry proxy adds an internal service that must be maintained, that can have outages, and that developers must route through. A provenance signing step adds signing infrastructure and key management.

Friction is not inherently bad. Some friction is the point — the friction of a gate that blocks an unverified artifact is exactly what the gate is designed to create. But friction has a real cost, and that cost must be weighed against the assurance the control provides. More importantly, friction that is perceived as unreasonable or arbitrary gets routed around. Developers who cannot ship because a verification system is flaky will find ways to bypass the verification system, and once a bypass exists it tends to persist.

The practical design principles for managing friction:

**Automate the common case.** The path for a standard, verified, policy-compliant release should have no manual steps that a developer needs to care about. SBOM generation, provenance signing, and gate verification should all happen inside the pipeline without developer intervention. Friction should be reserved for exceptional cases — when a gate triggers because something unexpected was found.

**Make exceptions explicit and tracked.** When a gate blocks a deploy, the path to proceed despite the block should exist but should require an explicit, tracked decision by an authorized person. This keeps the gate from becoming a complete blocker while preserving the audit trail and making exceptions visible rather than silent.

**Stage controls to match risk.** A test environment should have lighter controls than production. An internal tool with no customer data exposure has a different threat model than a customer-facing payment service. Controls calibrated to the actual risk are more likely to be accepted and maintained than a single maximum-security policy applied everywhere.

**Fail safe, not fail open.** When a control cannot function — the verifier is down, the SBOM store is unreachable, the signing service is degraded — the default should be to block (fail safe) rather than to allow (fail open). This creates operational pressure to keep the supporting infrastructure reliable, which is the correct pressure to create.

**Measure and prune.** Controls that create friction without providing assurance should be removed. If a gate is triggering on every build due to a class of false positives, and developers have learned to dismiss it without reading it, the gate is providing noise, not assurance. Measure the alert-to-action ratio of each control. Gates with a high dismiss rate without action are candidates for tuning or removal.

### Real vs aspirational guarantees

One of the most important things an architect can do is be honest, internally and externally, about which of the organization's security guarantees are enforced and which are aspirational. Conflating the two is a form of self-deception that creates surprise during incidents.

An enforced guarantee is one that the system prevents violations of structurally. If no artifact can be deployed without a valid provenance attestation because the deployment gate checks and blocks, that is an enforced guarantee. If the policy says provenance attestations are required but the deployment gate only logs a warning when one is missing, that is an aspirational goal dressed up as a guarantee.

Common aspirational goals that get described as enforced:

- "All our builds are reproducible" — unless you regularly verify this by rebuilding and comparing digests, you do not actually know this.
- "Our SBOMs are complete" — SBOM tooling varies in its coverage of transitive dependencies, native code, vendored assets, and bundled resources. "Complete" is hard to verify and easy to overclaim.
- "We verify provenance for all artifacts" — if some artifact categories (base images, build tool binaries, internal SDKs) are excluded from the verification requirement, the guarantee does not cover those categories.
- "We would detect a compromised package quickly" — detection depends on alert coverage, monitoring of the artifacts you actually deploy, and the ability to correlate anomalous behavior to a specific component. These are genuinely hard to achieve consistently.

The way to manage this honestly is to maintain an explicit list of what is enforced (with the specific mechanism), what is monitored-but-advisory (with the specific monitoring), and what is a stated goal without current enforcement. This list should be reviewed at least annually, and it should be part of the postmortem output whenever an incident exposes a gap between claimed and actual assurance.

### The master habit: verify current tooling, not a remembered snapshot

The supply-chain security field moves fast. Standards that were emerging when you designed your architecture may be mature and broadly supported now. Tooling that was the best available option two years ago may have been superseded. Specifications like SLSA add new levels and update their requirements. SBOM schema versions evolve. Signing infrastructure that required complex key management has been simplified by keyless signing approaches. Transparency log implementations have matured.

The master habit is to verify the current state of the field rather than operating from a remembered snapshot. Before making a significant architectural decision — choosing an SBOM format, implementing a signing scheme, selecting a verification tool — read the current documentation and the current state of the relevant specifications. Do not rely on a talk you watched, a blog post you read, or even a previous version of this guide. The field has probably moved.

This is especially important for guarantees about what a given control actually provides. SLSA, for example, makes specific claims about what each level of its framework prevents and what it does not. The details of those claims matter, and they change as the framework evolves. An architect who implements "SLSA level 2" based on a two-year-old understanding of what that means may be providing different assurances than they think.

The practical implementation of this habit: when reviewing or updating the trust model (at least annually, and after major architecture changes), spend time reading current primary sources — not summaries, not secondhand accounts — for the key tooling and standards in use. Note anything that has changed. Update the architecture accordingly.

---

## The workflow (copy this)

1. **Define the trust model.** Write down: which registries and artifact stores are the allowed sources. What provenance an artifact must carry to proceed to each environment. What artifact categories exist and which rules apply to each. Assign an owner and set a review cadence.

2. **Place the verification gates.** For each environment promotion (dev → staging → production), identify the gate location in the pipeline or deployment tooling. Define the gate behavior: what it checks, what constitutes a pass, and critically, what it does when it cannot perform the check (fail closed or fail open — default to fail closed). Document the exception process: how does a blocked deploy get unblocked, who can approve, and how is the exception tracked?

3. **Mandate SBOM and provenance generation.** Add build-time SBOM generation to every release pipeline. Add provenance attestation signing. Define the output format (CycloneDX or SPDX — pick one and be consistent). Define the retention policy: where SBOMs are stored, how they are linked to release artifacts, and how long they are kept. Verify that the SBOM tooling covers transitive dependencies, not just direct dependencies.

4. **Build and test the query tooling.** Before you need it under incident conditions, build and test the query: "which releases in production contain component X at version Y?" Run this query against a real past release to verify it works. Time the query. If it takes more than a few minutes on a known-good dataset, the tooling needs improvement before you depend on it under pressure.

5. **Write the incident response runbook.** The runbook should cover the five phases: inventory (SBOM query), blast-radius assessment (what did this component have access to?), credential rotation (what must be rotated and in what order?), rebuild from clean (what is the rebuild path and how is the clean artifact verified?), and postmortem (what gaps did this reveal?). The runbook should name specific tools, specific query commands, and specific escalation contacts — not vague process descriptions.

6. **Rehearse the runbook.** Run a tabletop exercise: pick a hypothetical "this package was disclosed as compromised at this version," walk the team through the runbook, and note every point where you hit a missing tool, an unclear decision, or an absent piece of information. Fix those gaps before the next rehearsal.

7. **Tune friction.** Audit each control for its friction-to-assurance ratio. Automate the common case so developers do not need to think about verification in the normal path. Review any controls that are generating a high rate of dismissals without action — those are noise, not signal. Adjust gate thresholds and exception processes to match the actual risk profile of each environment.

8. **Document what is enforced vs aspirational.** Maintain a written list of each security property, whether it is enforced (structural), monitored-advisory, or aspirational-stated-goal. Review this list during the annual trust-model review and after every postmortem.

9. **Verify current tooling before major decisions.** When updating the architecture, read current primary sources for relevant standards and tooling. Do not operate from a remembered snapshot.

---

## Produce the artifact

The artifact for this lesson is a one-page supply-chain security architecture document plus an incident response runbook. Below is a template; fill in the bracketed sections for your organization.

```markdown
# Supply-Chain Security Architecture — [Org/Team Name]
**Last reviewed:** [date]  **Owner:** [name/team]

---

## 1. Trust Model

### Allowed Sources
| Artifact category       | Allowed source(s)                    | Verification required          |
|-------------------------|--------------------------------------|-------------------------------|
| NPM / PyPI / etc.       | [internal.registry.example.com]      | Integrity hash via lockfile    |
| Container base images   | [internal.registry.example.com/base] | Digest pin + provenance attest.|
| Build tool binaries     | [pinned release, digest-verified]    | Digest verification at install |
| Internal libraries      | [internal artifact store]            | Provenance attestation         |
| [Other category]        | [source]                             | [check]                        |

### Provenance-to-Deploy Requirement
- **Staging:** Build-time SBOM present; provenance attestation signed by CI identity.
- **Production:** As staging, plus gate verification must pass (fail-closed).
- Exception process: [tracked in issue tracker / approval from security lead / logged with justification].

---

## 2. Verification Gate

| Gate location              | Checks                                  | Fail behavior  | Exception path                    |
|----------------------------|-----------------------------------------|----------------|------------------------------------|
| [CI pipeline, pre-staging] | Lockfile integrity, SBOM present        | Block pipeline | [tracked exception process]        |
| [Deploy gate, pre-prod]    | Provenance attestation valid, SBOM scan | Block deploy   | [security-lead approval, logged]   |

**Fail-closed confirmed:** Yes / No (aspirational if No)

---

## 3. SBOM + Provenance

- **Generation:** Build-time, using [tool], format [CycloneDX / SPDX], covering transitive deps.
- **Storage:** [artifact store], linked to release by digest.
- **Retention:** [duration, e.g., 7 years or lifetime of supported releases].
- **Query tooling:** [command or tool to answer "which releases contain X@version?"].
- **Provenance signing:** Keyless / key-based; signing identity: [CI OIDC issuer / key reference].

---

## 4. Enforced vs Aspirational Guarantees

| Property                              | Status          | Mechanism / gap                              |
|---------------------------------------|-----------------|----------------------------------------------|
| All production artifacts have SBOM    | [Enforced]      | Gate blocks if absent                        |
| All production artifacts have provenance | [Enforced]   | Gate blocks if attestation invalid           |
| SBOM covers all transitive deps       | [Aspirational]  | Tooling coverage not fully verified          |
| Builds are reproducible               | [Aspirational]  | Not regularly re-verified by rebuild+compare |
| [Other property]                      | [Status]        | [Mechanism / gap]                            |

---

## 5. Incident Response Runbook: Disclosed Compromised Shipped Dependency

**Trigger:** A dependency in the public advisory database is disclosed as compromised or critically vulnerable, and it may be present in one or more of our shipped releases.

### Phase 1 — Inventory (target: < 15 minutes)
1. Run SBOM query: `[command] --component "[package name]" --version "[affected range]"`.
2. Output: list of release artifacts containing the affected component.
3. Identify which of those releases are currently deployed to which environments.
4. Escalate to: [security lead, oncall rotation].

### Phase 2 — Blast-Radius Assessment (target: < 30 minutes)
1. For each affected release, identify: what secrets/credentials the build had access to; what network access the build had; what the component's runtime access is.
2. Use the blast-radius matrix: [link to internal matrix or define inline].
3. Output: prioritized list of environments and credentials at risk.

### Phase 3 — Credential Rotation (before or parallel to rebuild)
1. Rotate all credentials in scope from the blast-radius assessment.
2. Rotation checklist: [ ] Deploy keys. [ ] CI service account tokens. [ ] Secrets manager paths accessible during affected builds. [ ] Any tokens or API keys the affected component had runtime access to.
3. Confirm rotation with: [tool/command to verify old credentials are revoked].

### Phase 4 — Rebuild from Clean
1. Identify the patched version or the last known-clean version of the affected component.
2. Update lockfile / dependency manifest to reference the clean version.
3. Run the standard release pipeline (SBOM generation + provenance signing must pass).
4. Verify the gate passes on the rebuilt artifact before promoting to production.
5. Retain the new SBOM and provenance record for the clean release.

### Phase 5 — Postmortem
1. Was this caught by an existing gate? If not: what gap allowed it through?
2. Were the SBOMs complete enough to answer Phase 1 quickly? If not: what tooling gap?
3. Was credential rotation scope clear? If not: what documentation gap?
4. Assign owners and deadlines to each identified gap.
5. Update the Enforced vs Aspirational table if the incident revealed a status discrepancy.

---

## 6. Friction Notes

- Common-case developer path: [describe — developer commits, CI runs, SBOM + attestation generated automatically, gate runs automatically, deploy proceeds if pass].
- Known friction points: [list any manual steps or frequent false-positive sources].
- Controls under review for tuning: [list any controls with high dismiss-without-action rates].

---

*Next review: [date]. Field-check current SLSA level definitions, SBOM schema versions, and signing tooling documentation before review.*
```

---

## Pitfalls

**Pitfall 1: Verification as advice, not a gate.**
The tell: the pipeline generates an SBOM scan report and posts it to a Slack channel, or attaches it as a build artifact that someone could download. Deploys proceed regardless of what the report says.
Fix: Move the check inside the deploy path and make it blocking. The report is still useful for human review, but the deploy cannot proceed without a machine-verified pass. If a blocking gate is not yet feasible, document this honestly as aspirational.

**Pitfall 2: No retained SBOMs — incident response is archaeology.**
The tell: when asked "which of our production releases contain this component at this version?", the answer begins with "we'd have to look through the lockfiles in each release branch..." This takes hours to days, during which you don't know your blast radius.
Fix: Mandate build-time SBOM generation and retention from this point forward. Build and test the query tooling before you need it under pressure. Accept that the gap in historical coverage exists and plan accordingly.

**Pitfall 3: Controls so heavy developers route around them.**
The tell: there is a well-known internal workaround for the security gate — a flag, an environment variable, a service account with elevated permissions used during deploys — and most teams use it routinely. The gate is bypassed more often than it blocks.
Fix: Audit the bypass rate. A gate that is bypassed routinely is providing false assurance. Tune the gate to reduce false positives, automate the common-case path so the gate is invisible when passing, and make the bypass require an explicit tracked exception rather than being a one-line workaround.

**Pitfall 4: Conflating aspirational with enforced.**
The tell: the security documentation says "all our builds produce verified SBOMs" but the SBOM generation step is in a script that developers run locally before release, and some releases don't have SBOMs because the developer forgot or was in a hurry.
Fix: Audit each stated guarantee against its enforcement mechanism. For each one, ask: what technically prevents a policy violation? If the answer is "nothing — it relies on the developer remembering," update the status to aspirational and add a work item to implement enforcement.

**Pitfall 5: Trusting a remembered snapshot of fast-moving tooling.**
The tell: the architecture document references a specific tool or standard version without a "last verified" date, and when you check, the tool has had significant changes, the standard has been updated, or the recommended approach has shifted substantially.
Fix: Add "last verified against current documentation" dates to every tooling reference in the architecture document. Make field-checking current primary sources a required step in the annual trust-model review.

**Pitfall 6: No rehearsed incident path.**
The tell: the incident response runbook exists as a document but has never been walked through as an exercise. When a real disclosure arrives, the team opens the runbook for the first time under pressure, discovers the SBOM query command is wrong, the credential rotation scope is ambiguous, and the escalation contact has left the company.
Fix: Run a tabletop exercise. It does not need to be elaborate — a one-hour meeting where someone plays "this package was compromised, go" and the team walks the runbook step by step, noting every gap. Fix the gaps before the next rehearsal. Annual cadence is the minimum; quarterly is better for high-risk pipelines.

---

## Terms used

- **Trust model** — A written, enforced statement of what sources and artifact types an organization accepts as trustworthy, under what conditions, and what provenance an artifact must carry to proceed through each stage of the pipeline.

- **Admission gate / fail closed** — A checkpoint in the pipeline or deployment path that blocks progression when a required check fails. "Fail closed" means that if the gate cannot perform the check (due to an outage or error), it defaults to blocking rather than allowing.

- **Provenance** — A signed, verifiable record of where an artifact came from: which source repository, which commit, which pipeline run, and which build environment produced it.

- **Attestation** — A signed statement about an artifact — most commonly a provenance attestation (recording where the artifact was built) or a policy attestation (recording that a specific check passed). Attestations are cryptographically bound to the artifact they describe.

- **SBOM (Software Bill of Materials)** — A structured inventory of every component in a software artifact, including name, version, and origin, in a standard machine-readable format such as CycloneDX or SPDX.

- **Build-time vs manifest-derived SBOM** — A build-time SBOM records the actual resolved dependency tree during the build; a manifest-derived SBOM infers the components from the package manifest without running the build. Build-time SBOMs are more accurate.

- **CycloneDX** — An SBOM standard maintained by OWASP, designed for security use cases with strong support for vulnerability data and component relationships.

- **SPDX** — An SBOM standard maintained by the Linux Foundation, originally focused on license compliance and expanded to cover security use cases.

- **Signing** — Attaching a cryptographic signature to an artifact or attestation so that any party with the corresponding public key (or access to a transparency log entry) can verify authenticity and detect tampering.

- **Keyless signing** — A signing approach in which ephemeral short-lived signing keys are generated for a specific pipeline run, bound to a verifiable workload identity (typically via OIDC), and recorded in a transparency log — eliminating the need to manage long-lived signing keys.

- **Transparency log** — An append-only, publicly auditable log of signing events. Verifiers can check that a signature was recorded in the log at the time of signing, making retroactive key compromise detectable.

- **SLSA (Supply-chain Levels for Software Artifacts)** — A framework of graduated security requirements for the software build process, organized into levels that each provide progressively stronger guarantees about source integrity, build integrity, and provenance.

- **Verification** — The process of checking that an artifact's integrity hash, provenance attestation, and/or SBOM match expected values and were signed by a trusted identity.

- **Reproducible build** — A build process that, given the same source inputs and build environment, always produces bit-for-bit identical output, allowing independent verification that a shipped artifact matches the claimed source.

- **Digest pinning** — Referencing a dependency or base image by its cryptographic content hash (digest) rather than a mutable tag, ensuring that the exact same content is always retrieved.

- **Supply-chain attack** — An attack that compromises software not directly, but by compromising a dependency, build tool, registry, or other element the target software trusts.

- **Dependency confusion** — An attack in which a malicious package with the same name as a private internal package is published to a public registry, exploiting registry resolution order to cause the malicious version to be installed instead of the private one.

- **Blast radius** — The scope of damage that a successful attack can cause — which systems, credentials, data, and downstream services are exposed.

- **Incident response runbook** — A documented, step-by-step procedure for responding to a specific class of security incident, written in advance and rehearsed so that the response is practiced rather than improvised.

- **Rebuild-from-clean** — The process of rebuilding a release artifact from a known-uncompromised source and dependency set, producing a new artifact that replaces the potentially compromised one.

- **Friction vs assurance** — The tradeoff between the operational burden a security control imposes and the actual assurance it provides. Controls with high friction and low assurance tend to be routed around; the goal is controls with high assurance and as little friction as possible for the common case.

- **Least privilege** — The principle that a process, user, or system component should have access only to the resources it needs to perform its function, and no more.

- **Ephemeral runner** — A CI/CD build runner that is created fresh for each job and destroyed after completion, ensuring no state persists between builds that could be exploited by a compromised job.

- **OIDC identity** — An identity token issued by an OpenID Connect provider — such as a CI platform's built-in OIDC issuer — that a workload can present to request short-lived credentials or sign attestations, replacing long-lived static secrets.

- **Registry routing / scope routing** — Configuration that directs package name resolution for a given namespace or scope to a specific registry — used to ensure private packages always resolve to the internal registry and never to the public one.

- **Tamper point** — A location in the source-to-build-to-distribution pipeline where an attacker could introduce unauthorized changes: the source repository, the build system, the artifact store, the registry, or the distribution mechanism.

- **CVE** — Common Vulnerabilities and Exposures; a standardized identifier for publicly disclosed security vulnerabilities.

- **GHSA** — GitHub Security Advisory; GitHub's advisory database for vulnerabilities in open-source packages, which feeds into tools like Dependabot and osv-scanner.

- **Reachability** — Whether a vulnerable code path in a dependency is actually exercised by the way the depending application uses the package. A vulnerability in code your application never calls has lower effective risk than one in a hot path.

---

## Going deeper

**Read:**
- The SLSA specification at slsa.dev — read the current version directly rather than secondhand summaries; the level definitions and their specific guarantees are detailed and have evolved.
- The Sigstore documentation (sigstore.dev) covers keyless signing, Fulcio (the certificate authority), Rekor (the transparency log), and Cosign (the signing and verification tool) as a complete system.
- The CycloneDX specification at cyclonedx.org and the SPDX specification at spdx.dev — for the format details you will need when building SBOM tooling and query infrastructure.
- NIST SP 800-204D and related NIST guidance on software supply-chain security provides government-facing framing that is also useful for understanding the broader policy landscape.
- OpenSSF's Scorecard project documents automated checks for open-source project security practices — useful for evaluating the health of your upstream dependencies, not just your own pipeline.

**Practice:**
- Pick one release pipeline in your organization and walk it against the trust-model template in this lesson's artifact. Identify every gap between current state and the template. Prioritize one gap to close.
- Run the query: "which of our current production releases contain [pick any transitive dependency]?" Time it. If it takes more than fifteen minutes, you do not yet have functional incident-response tooling.
- Run a thirty-minute tabletop: pick a real package from your dependency tree, pretend it was just disclosed as compromised, and walk your team through the five-phase runbook. Note every point where the runbook breaks down.
- Audit your current gate implementations: for each one, determine whether it fails closed or fails open on error. Document what you find honestly in the enforced-vs-aspirational table.

**Bridge — capstone synthesis:**
You have now climbed all ten rungs: from seeing the dependency iceberg (rung 1) and reading the lockfile (rung 2), through auditing and triage (rung 3), controlled updates (rung 4), namespace defense (rung 5), blast-radius thinking (rung 6), SBOM generation (rung 7), signing and provenance (rung 8), and pipeline hardening (rung 9) — to here. Each earlier rung is a component of the system you are now designing. The lockfile integrity from rung 2 is an input to the verification gate. The blast-radius model from rung 6 is the framework for the incident-response assessment. The SBOM from rung 7 is the tool that makes Phase 1 of the runbook fast. The provenance from rung 8 is what the admission gate checks.

The master insight is that none of these techniques is sufficient alone, and together they are only sufficient if they are connected into an enforced system with honest accounting of what is actually working. The architect's job — your job, at this rung — is to hold the whole system in view: to see the gaps between rungs, to notice when advice has been mistaken for enforcement, to rehearse the failure path before it becomes real, and to keep verifying the current state of the field rather than coasting on a remembered map of territory that keeps shifting.

The field will keep moving. Standards will mature. Tooling will improve. New attack patterns will emerge and new defenses will follow. The master habit is not to know all of it — it is to have a system that stays current, fails safe, and responds well when something inevitably gets through.
