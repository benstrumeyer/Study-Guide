# L08 — Provenance, Signing, and Verification: Proving Where an Artifact Came From

> **A hash proves the bytes didn't change — but it says nothing about who made them, where they came from, or whether the pipeline that produced them was trustworthy.**

**Tier:** Advanced  ·  **Lesson handle:** An explainer-with-diagram of the publish-then-verify loop: where signing happens, what the provenance/attestation claims, how keyless signing plus a transparency log remove the long-lived-key problem, and where the verification gate sits — with the explicit rule that missing or invalid provenance causes rejection, not a warning.

---

## Intuition

Picture a shipment of pharmaceuticals crossing a border. The carton has a tamper-evident seal — the kind that leaves "VOID" printed in the foil if you peel it. That seal is your integrity hash. It tells you whether someone opened the box between the warehouse and the inspection table. If the foil is intact, the pills are the pills that left the factory.

But the seal says nothing else. It does not tell you which factory made them, which country it is in, whether the factory is licensed, or whether the shipping manifest was filed honestly. A criminal enterprise could manufacture identical pills, apply identical tamper-evident seals, and ship them under a stolen wholesale license. Every seal on every carton would pass inspection. The pills would still be counterfeit.

What you actually need is a certificate of origin — a notarized document, signed by an identifiable party, cross-referenced against a public registry of licensed manufacturers. The document names the factory, the batch number, the date, the lot, the authorized inspector. To forge it you would need to either compromise the notary, the registry, or the manufacturer's signing authority. All three of those are observable events. The registry is public; anyone can audit it.

That is the gap provenance, signing, and a transparency log close. The tamper-evident seal — your hash or checksum — stays. You still want it. But it is no longer doing the whole job. The certificate of origin is the provenance record. The notary stamp is the cryptographic signature. The public registry is the transparency log. And the border guard who refuses to let the truck through without a valid certificate is your verification gate.

The lesson that follows is about building all three of those layers, understanding why each is necessary, and enforcing the gate so it fails closed.

---

## What's actually happening

### Hashes are necessary but not sufficient

A hash function takes an artifact — a compiled binary, a container image, a tarball — and produces a short fingerprint. Feed the same bytes in, get the same fingerprint out. Feed different bytes in (tampered artifact, swapped payload) and the fingerprint changes. This is a powerful property. Registries use it. Lockfiles use it. CDNs use it. Package managers check it at install time.

What a hash does not capture is anything about the world outside the bytes themselves. It cannot tell you:

- Which build system produced this artifact.
- Which source commit was checked out.
- Which pipeline ran.
- Whether the runner had network access to an adversary while building.
- Whether the person who published it had the authority to do so.
- Whether the key used to sign the accompanying "trust me" message was stolen six months ago and has been quietly in adversary hands.

These are not paranoid edge cases. They are exactly the attack surface that sophisticated supply-chain attacks exploit. SolarWinds-style compromises work by injecting malicious code upstream, before the hash is taken. The hash is taken over the already-compromised artifact. It matches perfectly, every time, because the artifact is internally consistent.

Provenance is the answer to "where did this come from and how was it made?" Signing is the mechanism that makes the answer tamper-evident and attributable. The transparency log is the mechanism that makes signing auditable and key-compromise detectable after the fact.

---

### Provenance: a signed, machine-checkable statement

Provenance is metadata — a structured document, not a comment in a README. It records facts about the build:

- The source repository and exact commit digest that was checked out.
- The build system that ran (a CI platform, a specific workflow definition).
- The workflow or pipeline definition, itself identified by a commit-stable reference.
- The artifact(s) produced, identified by digest.
- The timestamp.
- Any other build inputs that affect the output — configuration, secrets references (not values), external fetch steps.

The key word is "checkable." A provenance record written in prose is documentation. A provenance record in a machine-readable format, signed and stored alongside the artifact, is something a tool can evaluate. A policy engine can look at it and answer "did this artifact come from our canonical CI pipeline, from a commit on the main branch, with no manual overrides?" It can do that without human intervention, at every deploy. A trimmed SLSA-style provenance predicate looks like this:

```json
{
  "predicateType": "https://slsa.dev/provenance/v1",
  "subject": [{ "name": "myapp", "digest": { "sha256": "abc123..." } }],
  "predicate": {
    "buildDefinition": {
      "buildType": "https://actions.github.io/buildtypes/workflow/v1",
      "externalParameters": { "repository": "org/myapp", "ref": "refs/heads/main" },
      "resolvedDependencies": [{ "digest": { "gitCommit": "def456..." } }]
    },
    "runDetails": {
      "builder": { "id": "https://github.com/actions/runner" }
    }
  }
}
```

The SLSA (Supply-chain Levels for Software Artifacts) framework formalizes what a provenance record must contain and how it must be protected to meet different assurance levels. You do not need to memorize the SLSA level definitions to understand the concept. The central idea is that provenance quality exists on a spectrum, not as a binary. At the low end you have a build that produces its own attestation with no external verification — easy to produce, easy to fake. At the high end you have a build where the provenance is generated by a system the builder cannot tamper with, the source is hermetically fetched, and the build is reproducible. Most teams aim for somewhere in the middle: genuine, externally-generated provenance that covers the source-to-artifact link, even if the build is not fully hermetic.

---

### The closed loop: signing without verification is theater

There is a failure mode that looks like security: your CI pipeline generates a provenance record at build time, signs it, publishes it alongside the artifact, and then... nothing checks it at consume time. The verification step is never implemented. The records accumulate in a registry, neatly formatted, perfectly signed, completely ignored.

This is common. It happens because signing and publishing are done by a platform team or a security team, and verifying is expected to be done by a deployment team or an operations team — and the hand-off is never enforced. The artifact can be downloaded, the provenance record bypassed, and a modified artifact substituted. The verification step that would catch this never runs.

The closed loop requires both ends:

1. **At publish time:** the build system generates the provenance record, signs it, and publishes it in a way that binds it to the artifact by digest. If the artifact changes, the signature no longer matches.
2. **At consume time:** before the artifact is used — installed, deployed, pulled into a container — a verification step checks that valid, matching provenance exists and that it meets the policy (right source, right pipeline, right commit range, right signer identity). If provenance is absent or invalid, the operation is rejected, not warned about.

The word "rejected" is not negotiable. A gate that warns and continues is not a gate. It is a logging statement. Security controls that default to "pass with noise" get ignored in the exact incident where they matter — high-pressure production deploys under time pressure, where the operator dismisses the warning to get the deploy done.

Fail closed means: no provenance, no deploy. Invalid provenance, no deploy. Expired signature on a provenance record that cannot be re-verified against the log, no deploy. The friction is deliberate. The friction is the point.

---

### The key-management problem

Classical signing works like this: you generate a key pair — a private key you keep secret and a public key you distribute. You sign with the private key. Anyone with the public key can verify. This is the model used by PGP, by code-signing certificates, by container image signing historically.

The problem is the private key. It has to live somewhere. "Somewhere" is almost always:

- A CI secret, which means it lives in the CI platform's secrets store and is injected as an environment variable into every build.
- An HSM or KMS, which requires an operator, rotation procedures, access policies, and audit trails.
- A file on a developer's laptop, which is fine for open-source personal projects and disastrous for organizational signing.

Long-lived private keys have a lifecycle problem. They get rotated infrequently because rotation is painful. They accumulate in places — old secrets stores, forgotten S3 buckets, git history bloopers — because developers treat them like passwords and paste them around. A key that was compromised six months ago and has been used to sign every artifact since is indistinguishable, from the signature alone, from a key that was never compromised. All the signatures check out. The artifacts might be perfectly clean. Or they might not. You cannot tell.

The rotation story is also painful. If you rotate the signing key, you have to re-sign historical artifacts or they become unverifiable. If you do not rotate, you accumulate risk. There is no good answer within the long-lived-key model.

---

### Keyless signing and the transparency log

The keyless signing approach — pioneered and popularized by the Sigstore project — inverts the key-management model. Instead of a standing secret key that you generate once and protect forever, each signing operation gets a fresh, short-lived key pair that is tied to an identity proof and is discarded after use. There is no standing private key to steal.

The mechanism works conceptually like this:

1. **The signer authenticates to an identity provider.** In a CI context this is typically an OIDC token — a short-lived, cryptographically-signed assertion issued by the CI platform that says "this is workflow W running in repository R at commit C on behalf of organization O." This is not a long-lived credential. It is valid for minutes, scoped tightly to the current job.

2. **A certificate authority issues a short-lived signing certificate.** The signer presents the OIDC token to a certificate authority that is part of the keyless signing infrastructure. The CA verifies the OIDC token's authenticity and issues a signing certificate that embeds the identity claims — the workflow identity, the repository, the ref. This certificate is valid for a very short window.

3. **The signer signs the artifact using the ephemeral key.** The signature is created. The ephemeral private key is then discarded — it is not stored, it is not archived, it has no future use.

4. **The signature and certificate are recorded in a transparency log.** This is the piece that makes the whole system auditable over time. The transparency log is an append-only, cryptographically tamper-evident ledger — think a blockchain in its structural properties, not its governance model. Every entry that goes in gets a signed timestamp called a signed certificate timestamp (SCT). Once written, entries cannot be altered or deleted without breaking the log's internal consistency. The log is public.

The verification step works in reverse:

1. Retrieve the artifact's digest.
2. Look up the signature and certificate in the transparency log by digest.
3. Verify that the log's record of this signature is consistent (the SCT is valid, the log inclusion proof checks out).
4. Verify the signing certificate chains up to the trusted CA.
5. Check that the identity embedded in the certificate matches the expected policy — right repository, right branch, right workflow definition.
6. Verify the signature over the artifact.

If all six steps pass, you have not just confirmed that the bytes are intact (that is step 6 alone, what hashes give you). You have confirmed that the artifact was signed by an entity with a verifiable identity, that the signing event was logged publicly at a specific time, and that no one has tampered with the record since.

The transparency log solves several problems the long-lived-key model cannot:

- **Key compromise is detectable after the fact.** If an attacker stole a long-lived key and used it to sign artifacts, the signatures are valid and you cannot tell. With a transparency log, every signing event is recorded publicly. A security team monitoring the log would see unexpected signing events — signatures from the right key but at the wrong time, from the wrong workflow, for artifacts that were never legitimately built. The log makes the attacker's activity visible.
- **There is no long-lived key to steal from CI.** The secret that was at risk — the signing key in CI secrets — no longer exists.
- **Historical records are stable.** You do not need to re-sign old artifacts when identities change. The log entry is a permanent record of what was signed and by whom.

This is the sigstore-style approach. Cosign (the artifact signing tool), Fulcio (the certificate authority), and Rekor (the transparency log) are the three components of the open-source Sigstore stack. The specific toolnames are less important than the architectural pattern: ephemeral keys, identity-bound certificates, append-only public log.

---

### Attestations: signed claims attached to artifacts

An attestation is a signed statement that makes a specific claim about an artifact. Provenance is one kind of attestation — the claim is "this artifact was built from this source by this pipeline." But attestations are a general mechanism for any machine-verifiable claim you want to attach to an artifact:

- "This SBOM describes the components in this artifact."
- "This artifact passed vulnerability scanning as of this date, with these findings."
- "This container image was not run as root during its build."
- "This artifact was reviewed and approved by at least two engineers."

Each attestation is structured data — typically following the in-toto Attestation Framework, which specifies how the subject (what the claim is about, identified by digest), predicate (the claim itself), and statement wrapper are structured. The statement is then signed, and the signature can be verified against the signer's identity the same way provenance can.

This matters because it lets you build a layered policy. The verification gate does not just check "does provenance exist?" It can check "does provenance exist, is there a matching SBOM attestation, and does the SBOM attestation show no critical CVEs were present at build time?" Each claim is independently signed and independently verifiable. You can add new attestation types to your pipeline over time, and the verification policy can evolve to require them.

The relationship between SBOM (covered in rung 7) and attestations is worth noting: an SBOM you generate but do not sign and attach as an attestation is documentation. An SBOM packaged as a signed attestation tied to a specific artifact digest is machine-verifiable evidence. The same bytes of SBOM content, signed and attached, become a security control rather than a report.

---

### The enforceable gate: fail closed or do not bother

A verification gate is a step in your deployment path — before a container image is pulled into production, before a package is installed in a build environment, before an artifact is promoted to a release channel — that checks provenance and attestations against a policy and refuses to proceed if the check fails.

The policy has at least these components:

1. **Existence check:** provenance must be present. An artifact with no provenance is rejected.
2. **Signature validity:** the signature on the provenance must verify against a trusted public key or against a trusted certificate authority and transparency log.
3. **Identity check:** the signer identity must match a policy — only artifacts built by this GitHub org, in this repository, on the main branch or a release tag, using this workflow definition.
4. **Freshness and log consistency:** for keyless signatures, the transparency log entry must be present and consistent.
5. **Predicate policy:** for SLSA-style provenance, the build type, build config digest, and source commit must match expectations.

The gate is typically implemented in one of two places:

- **At the container runtime level:** admission controllers in a Kubernetes cluster that inspect the image's attestations before allowing the pod to start. Policy engines like Open Policy Agent or Kyverno can enforce this.
- **At the deployment pipeline level:** a step in your CD pipeline that calls a verification tool before deploying. This is simpler to implement and does not require Kubernetes-specific infrastructure, but it depends on the deployment pipeline itself not being compromised.

Both are useful. Defense in depth suggests having both where possible. An admission controller provides a hard runtime backstop even if a deployment pipeline step is bypassed. The pipeline step provides fast feedback and actionable errors earlier in the flow.

The critical design decision is what happens on failure. A control that logs and continues is documentation, not security. The gate must be configured to block. This is not a default in most tools — most default to audit mode (warn and log) to reduce friction during rollout. Audit mode is appropriate as a temporary migration state, not as a permanent configuration. The migration plan is: audit mode to build visibility, tune the policy until the false-positive rate is near zero, then switch to enforce mode and do not turn it back.

---

## The workflow (copy this)

This is the publish-then-verify loop. Run it for every release artifact your team produces and consumes.

**On the publish side (CI pipeline, at release time):**

1. **Build the artifact in a clean, isolated environment.** Record the source commit digest. The build should be repeatable from the same inputs.

2. **Compute the artifact digest** (SHA-256 or better) over the artifact before it is pushed. This is the identifier that binds all subsequent provenance and attestation records to this artifact.

3. **Generate provenance.** Your CI platform or build tooling produces a provenance record in a structured format (SLSA provenance predicate is the current standard format). The record includes: source repo and commit, build workflow reference and its own commit, build platform, artifact digest, timestamp. Do not write this by hand — use tooling that produces it from the build context automatically, because manual records are easy to forge.

4. **Sign the provenance using keyless signing.** Your CI job authenticates via its OIDC token. A short-lived certificate is issued binding the signing key to the workflow identity. The provenance record is signed. The signature and certificate are submitted to the transparency log. You receive back a log entry reference (a signed timestamp and inclusion proof).

5. **Push the artifact to its registry.** The artifact, the provenance attestation, and any additional attestations (SBOM, vulnerability scan results) are pushed together, linked by the artifact's digest.

6. **Record the transparency log entry reference** as part of your release metadata. This is the receipt that proves the signing event was logged.

**On the consume side (before any deployment or install):**

7. **Retrieve the artifact by digest**, not by tag. Tags are mutable. A tag can be silently updated to point to a different digest. If you pull by digest, the bytes you get are the bytes you asked for.

8. **Retrieve the provenance attestation** associated with the digest from the registry.

9. **Verify the signature.** For keyless signatures: verify the certificate chains to the trusted CA; verify the certificate was valid at signing time; verify the log inclusion proof confirms the event was recorded; verify the signature over the provenance record.

10. **Evaluate the policy.** Check that the signer identity matches expectations (right repo, right branch, right workflow). Check that the source commit in the provenance is on an expected branch or tag. Check that the build platform matches. Check any additional attestation requirements.

11. **Fail closed on any failure.** If provenance is absent: reject. If signature is invalid: reject. If identity does not match policy: reject. Do not emit a warning and continue. Do not offer a flag that skips verification in production. Log the failure with enough context to investigate, then stop.

12. **Proceed only on full pass.** Record the verification result in your deployment audit log — artifact digest, provenance record reference, log entry reference, policy version, timestamp.

---

## Produce the artifact

The lesson handle is an explainer-with-diagram of the publish-verify loop. Here is the canonical form — a structured explainer you can drop into a team wiki, an architecture doc, or an onboarding guide for a new platform team member.

```
PUBLISH-THEN-VERIFY LOOP — SUPPLY-CHAIN PROVENANCE

═══════════════════════════════════════════════════════════════════════
  SOURCE                                                        REGISTRY
═══════════════════════════════════════════════════════════════════════

  [Source Repo]                                           [Artifact Registry]
  commit: abc123  ──────┐                                       │
                        ▼                                       │
               [CI Build Pipeline]                              │
               ┌─────────────────────────────────────┐         │
               │ 1. Checkout commit abc123            │         │
               │ 2. Build artifact → digest: sha:xyz  │         │
               │ 3. Generate provenance record:       │         │
               │    - source: repo + commit abc123    │         │
               │    - builder: this workflow @ def456 │         │
               │    - artifact: sha:xyz               │         │
               │ 4. Authenticate via OIDC token       │         │
               └───────────────┬─────────────────────┘         │
                               │                                │
               ┌───────────────▼─────────────────────┐         │
               │  [Keyless Signing Infrastructure]   │         │
               │  Fulcio CA issues short-lived cert  │         │
               │  bound to workflow OIDC identity    │         │
               │  Sign provenance with ephemeral key │         │
               │  Submit to transparency log (Rekor) │         │
               │  Receive: log entry + SCT            │         │
               └───────────────┬─────────────────────┘         │
                               │                                │
                               └──── Push artifact + ──────────►
                                     attestation(s)
                                     [provenance, SBOM, ...]
                                     (all linked by sha:xyz)

═══════════════════════════════════════════════════════════════════════
  CONSUME                                                    GATE / DEPLOY
═══════════════════════════════════════════════════════════════════════

  [Artifact Registry]                              [Deployment Pipeline / Admission Controller]
       │                                                         │
       │  Pull by DIGEST (not tag):                             │
       │  artifact sha:xyz                ─────────────────────►│
       │  attestation bundle              ─────────────────────►│
       │                                                         │
       │                                            ┌────────────▼───────────────┐
       │                                            │ VERIFY:                    │
       │                                            │ 1. Cert chains to CA ✓     │
       │                                            │ 2. Log entry present ✓     │
       │                                            │ 3. Inclusion proof valid ✓ │
       │                                            │ 4. Signature over prov ✓   │
       │                                            │ 5. POLICY CHECK:           │
       │                                            │    signer = org/repo ✓     │
       │                                            │    branch = main ✓         │
       │                                            │    build = workflow ✓      │
       │                                            └────────────┬───────────────┘
       │                                                         │
       │                                            ┌────────────▼───────────────┐
       │                                            │  PASS → proceed to deploy  │
       │                                            │  FAIL → REJECT (not warn)  │
       │                                            └────────────────────────────┘

═══════════════════════════════════════════════════════════════════════
WHAT A HASH ALONE CANNOT PROVIDE:
  - Identity of builder (who/what pipeline made this)
  - Source commit that was checked out
  - Whether the build was tampered with before hashing
  - Whether the signer's key was compromised
  - An auditable, public record of signing events

WHAT THE FULL LOOP ADDS:
  - Machine-checkable origin claim (provenance)
  - Identity-bound signature (keyless cert)
  - Public tamper-evident log of every signing event (transparency log)
  - Fail-closed policy gate (admission controller or pipeline step)

THE REJECTION RULE (non-negotiable):
  Missing provenance  → REJECT
  Invalid signature   → REJECT
  Policy mismatch     → REJECT
  Warn-and-continue   → NOT a gate
```

---

## Pitfalls

**Pitfall 1: Signing but never verifying**
The tell: your CI pipeline produces signed attestations, they accumulate in your registry, and no deployment step ever reads them. The signed artifacts and the unsigned ones behave identically. A compromised artifact would pass every deployment check because there are no deployment checks.
Fix: implement the verification step before implementing the signing step, or at the same time. An unverified signature is not a security control, it is latent documentation. Audit mode counts as "never verifying" for operational purposes — set a hard deadline to switch to enforce mode.

**Pitfall 2: Verification that warns instead of blocks**
The tell: your admission controller or pipeline gate is in audit mode because "we didn't want to break anything during rollout." Rollout ended eighteen months ago. The mode was never changed. Engineers have stopped reading the warning logs.
Fix: treat audit mode as a time-limited migration state with an explicit sunset date on the day it is enabled. When audit mode is active, the alert should be "this policy will begin blocking in N days — fix these failures." When the date arrives, switch to enforce and do not revert under pressure. Document the revert procedure as requiring a security approval, not an incident-response click.

**Pitfall 3: Long-lived keys reintroduced for convenience**
The tell: the platform team set up keyless signing, but one team found the OIDC flow too complicated for their pipeline, so they generated a key pair, put the private key in a CI secret, and are signing manually. Their artifacts technically have signatures. The signatures are not keyless. The private key is sitting in a secrets store, rotated never.
Fix: keyless signing infrastructure should be the path of least resistance, not the compliant but inconvenient option. If a team is reinventing the wheel, the abstractions are wrong — provide a reusable pipeline step or action that handles the OIDC/keyless flow. Treat long-lived signing keys in CI secrets as a policy violation requiring remediation.

**Pitfall 4: Trusting a "verified" badge without checking what was verified**
The tell: your deploy workflow calls a verify command, gets back a green checkmark, and promotes the artifact. No one has ever read what the verification policy actually requires. The policy was set to "any valid signature from any signer" during initial setup and was never tightened. An artifact signed by an attacker from a forked repository with a valid keyless signature would pass.
Fix: verification is only as good as the policy. Review the policy as carefully as you review the verification code. The policy must specify: allowed signer identities (repo, organization, workflow), allowed branches or refs, and required attestation types. "Valid signature" without identity constraints is not a policy.

**Pitfall 5: Provenance covering the artifact but not its inputs**
The tell: your provenance record faithfully records the source commit and the build workflow, but the build fetches dependencies at runtime from a public registry without pinning, and the provenance does not record which versions were resolved. Two builds from the same source commit can produce different artifacts if upstream dependencies change between builds.
Fix: provenance for the artifact is a start. Complete provenance covers the inputs — the lockfile digest, the resolved dependency set, any external resources fetched during build. Combine provenance with a build-time SBOM (rung 7) to get full input coverage. For highest-assurance builds, move toward hermetic builds where all inputs are fetched from a controlled mirror before the build starts, so the full input set is enumerable.

**Pitfall 6: Pull by tag instead of digest**
The tell: your verification workflow verifies provenance for `myimage:latest`, then in the same workflow pulls `myimage:latest` to deploy it. Between verification and pull, a tag update (intentional or by a TOCTOU attack) points `latest` at a different digest. You verified one artifact and deployed another.
Fix: pin artifact references to digest in every step that follows verification. Verify `sha256:abc…`, store that digest, pull `myimage@sha256:abc…`. If the digest does not match what you verified, fail. This is a small operational discipline with outsized security impact.

---

## Terms used

- **Provenance:** A structured, machine-readable record of where an artifact came from — source repository, commit, build pipeline, build inputs — signed so that the record cannot be altered after the fact without invalidating the signature.

- **Attestation:** A signed statement making a specific claim about an artifact, identified by digest. Provenance is one type of attestation. Others include SBOM attestations, vulnerability scan results, or policy compliance records.

- **Signing:** The act of applying a cryptographic signature to a data object using a private key, such that anyone with the corresponding public key (or access to the transparency log) can verify the signature's authenticity and detect any tampering with the signed data.

- **Verification:** The act of checking a signature against a trusted key or certificate, confirming that the signed data has not changed, and evaluating the signer's identity against a policy. Verification without an enforce-mode gate is not a security control.

- **Keyless signing:** A signing approach where no long-lived private key is generated or stored. Instead, each signing event uses a short-lived ephemeral key tied to a verifiable identity (typically an OIDC token), signed by a CA, and recorded in a public transparency log. The private key is discarded after signing; there is no standing secret to steal.

- **Transparency log:** A public, append-only, cryptographically tamper-evident ledger that records signing events. Each entry is stamped with a signed timestamp and inclusion proof. Because the log is append-only and the integrity of each entry can be verified by any third party, unauthorized signing events are observable by monitoring the log.

- **Short-lived credential:** A token or certificate valid for a very short duration (minutes), issued for a specific purpose and automatically expiring. Contrasts with long-lived credentials (API keys, signing keys) that persist and accumulate risk over time.

- **OIDC identity:** An identity assertion issued by an OpenID Connect identity provider. In CI contexts, the CI platform issues a short-lived OIDC token scoped to the current job, containing claims like the repository, workflow, ref, and organization. Used in keyless signing as the proof of identity that the certificate authority verifies before issuing a signing certificate.

- **Admission gate / fail closed:** A policy enforcement point that refuses to allow an action to proceed unless all required checks pass. "Fail closed" means the default on any check failure is rejection, not a warning that allows the action to continue.

- **SLSA (Supply-chain Levels for Software Artifacts):** A framework that defines levels of supply-chain integrity assurance, specifying what provenance must contain and how it must be generated and protected at each level. Provides a vocabulary and progression for improving artifact provenance over time.

- **Integrity hash:** A cryptographic digest (typically SHA-256 or similar) computed over an artifact's bytes. Confirms that the bytes have not changed since the hash was taken. Does not confirm anything about who produced the artifact or under what conditions.

- **SBOM (Software Bill of Materials):** A structured inventory of all components, libraries, and dependencies that make up a software artifact. When signed as an attestation, it becomes machine-verifiable evidence of an artifact's composition at build time.

- **Digest pinning:** Referencing an artifact by its content hash rather than by a mutable identifier like a tag or version string. Ensures that the exact artifact you verified is the one you deploy or install.

- **CI/CD pipeline:** The automated system that builds, tests, and deploys software. A primary target for supply-chain attacks because it has access to secrets, build inputs, and distribution channels. Provenance generated within a pipeline is only as trustworthy as the pipeline itself — see rung 9.

- **Blast radius:** The scope of damage an attack can cause. In provenance and signing contexts, a compromised long-lived signing key has a blast radius spanning every artifact signed with that key since its compromise — potentially months or years of releases.

---

## Going deeper

**Read:**
- The SLSA specification (slsa.dev) for the authoritative vocabulary around provenance levels, build types, and verification requirements. The framework documentation explains what a provenance predicate must contain at each level without requiring you to read implementation code.
- The Sigstore project's conceptual documentation on keyless signing, Fulcio's certificate issuance model, and Rekor's transparency log structure. Focus on the architectural concepts — how identity, certificates, and log entries relate — before diving into tool-specific CLI flags.
- The in-toto Attestation Framework specification, which defines the general structure (subject, predicate, statement) that most modern provenance and attestation tooling follows.

**Practice:**
- Instrument a real CI workflow to generate provenance using the tooling available for your platform (most major CI platforms have native or first-party support for SLSA provenance generation). Publish it alongside an artifact to a test registry.
- Write a verification step for that artifact that fails loudly when provenance is absent. Test the failure path deliberately — remove the provenance record and confirm the gate blocks.
- Enumerate all the places in your current deployments where an artifact is consumed without provenance verification. Rank them by blast radius (most privileged deployment first) and build a migration plan.

**Bridge to rung 9:**
Provenance and signing prove that a specific artifact came from a specific pipeline in a verifiable way. But the provenance record is only as trustworthy as the pipeline that generated it. Rung 9 asks the harder question: what happens when the pipeline itself is compromised? A hostile CI runner, a tampered workflow definition, a dependency injected into the build environment before the artifact is produced — these attacks all happen upstream of where provenance is recorded. Securing the pipeline means treating the entire source-to-build-to-distribution chain as a series of tamper points, each of which needs its own hardening: pinned action references, least-privilege secrets, ephemeral runners that cannot carry state between jobs, and egress control that limits what a build can contact. Rung 9 maps those tamper points and the defenses for each.
