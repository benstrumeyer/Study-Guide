# Reproducible, Trustworthy Pipelines — Making Green Mean Something

> **The expert question is not "does it run?" but "do I believe the green checkmark?"**: A pipeline that reliably produces green builds from unreliable, nondeterministic, unattested inputs is not a safety net — it is a false sense of security dressed up in automation.

**Tier:** Expert  ·  **Lesson handle:** Audit one pipeline for reproducibility and trust: pin an uncontrolled input or unpinned dependency, name one source of nondeterminism and one trust-eroder, and add or specify a provenance/signing step — explaining for each what "green" now proves that it didn't before.

---

## Intuition

Imagine a scientific experiment. A researcher runs it, gets a result, and publishes it. A second researcher, at a different institution, following the same recorded procedure, gets a completely different result. The first researcher did not fabricate data — they ran the experiment and measured something real. But the measurement meant nothing, because the result depended on factors not recorded in the procedure: a slightly different reagent lot number, a microscope calibrated differently, a room temperature that varied by four degrees. The paper's conclusion — "this compound is effective" — cannot be trusted, because the procedure as written cannot be reproduced, and an irreproducible result proves nothing durable.

Your CI pipeline is that experiment. Every time a developer pushes a commit, the pipeline runs and produces a verdict: green or red. If that verdict depends on factors not controlled by the commit — the version of a package fetched from the internet that morning, the version of the compiler installed on the runner, a timestamp baked into the binary, an ordering of test output that happens to satisfy an assertion on Tuesdays — then the verdict is evidence of something, but not what you want it to be evidence of. It is evidence that the experiment ran. It is not evidence that the code is correct, safe, and shippable.

The expert's craft at this rung is not building pipelines that run — you mastered that several rungs ago. It is building pipelines where green is *real* evidence. That requires two pillars working together: **reproducibility** (the same commit, run again, yields the same artifact and the same verdict) and **provenance** (you can prove where the artifact came from, what built it, and that it was not tampered with). Neither pillar alone is enough. A build that is perfectly reproducible but unsigned could have been reproduced by an attacker. A build that is signed but nondeterministic cannot be independently verified.

---

## What's actually happening

### Pillar one — Reproducibility

Reproducibility means: if you check out the same commit and run the build again, you get the same artifact, bit for bit, and the same test results. The key word is *same*. Not "similar." Not "it compiled without error." The same.

This sounds obvious. In practice it is surprisingly hard to achieve, because a build is not just your source code. A build is your source code *plus* every input that touches it during the build process. And the number of inputs in a typical pipeline is large, loosely controlled, and often silently drifting.

**Sources of nondeterminism**

*Floated dependencies.* The most common trust-eroder in day-to-day pipelines. A `package.json` that specifies `"lodash": "^4.0.0"` does not pin to a version — it accepts anything from 4.0.0 upward, and what gets installed depends on what version the registry serves at the moment the pipeline runs. `npm install` on Monday and `npm install` on Friday might produce different trees. If a patch release introduces a regression, your Friday pipeline fails. If a patch release fixes a vulnerability, your Monday artifact is still vulnerable even though Monday's pipeline was green. The green checkmark told you about Monday's transitive dependency tree; you probably don't even know what that tree looked like.

*Drifting toolchain versions.* The compiler, the interpreter, the linter, the test framework, the container base image — all of these are part of the build. A runner image tagged `node:20` resolves to whatever the current patch of Node 20 is when the image is pulled. A base image tagged `ubuntu:22.04` is rebuilt by the distribution maintainers when packages are updated. When the tag resolves to a new digest, your pipeline is running a different build, and you did not change a single line of source code. Most of the time, nothing breaks — but "most of the time" is exactly the kind of guarantee that fails at the worst moment.

*Uncontrolled network inputs.* A build that fetches from the internet during the build phase is a build whose output can change based on whatever is at that URL right now. This is distinct from dependency pinning: even with a lockfile, if your build step reaches out to download a binary, a Terraform provider, a font, a dataset, the content of that fetch is a function of the network at that moment, not of your commit.

*Timestamps.* Many build tools embed the current time into the artifact — compilation timestamps, `BUILD_DATE` environment variables, generated file headers. Two builds of the same commit ten minutes apart produce byte-for-byte different artifacts. You cannot hash the artifact to verify identity. You cannot cache it by content. You cannot diff two binaries to confirm only the intended change was made.

*Ordering and randomness.* Test suites that rely on the order of map iteration, pseudo-random data that is not seeded from the commit, output that arrives from parallel workers in non-deterministic order — all of these can make a test that passes on one run fail on the next, without any change to the code under test.

**Defenses: how you build reproducibility**

*Pin dependencies exactly.* Use lockfiles — `package-lock.json`, `yarn.lock`, `Pipfile.lock`, `go.sum`, `Cargo.lock`. Commit them. Treat an unlocked dependency as a broken build input. The lockfile is your record of what the experiment used; without it, you cannot reproduce the procedure.

*Pin toolchain versions.* Specify the exact digest (not just the tag) of base images. Specify the exact version of the language runtime, the build tool, the test runner. In containerized builds this often means pinning the `FROM` line in the Dockerfile to an image digest rather than a mutable tag. Some ecosystems have first-class support for toolchain pinning: `.tool-versions` files, `.nvmrc`, `.python-version`, `rust-toolchain.toml`.

*Hermetic or near-hermetic builds.* A fully hermetic build has no outbound network access during the build phase. All inputs are fetched once, verified, and made available as local artifacts before the build begins. The build itself sees only what you gave it. This is the gold standard — it eliminates the "uncontrolled network input" class of problems entirely — but it requires tooling investment and is not free. Near-hermetic builds are more common in practice: dependencies are pre-fetched and cached, the build runs against that cache, and any new fetches that happen are failures (either hard-failing the build or alerting). The important mental model is that "the build" and "the dependency fetch" are distinct phases, and only the latter should touch the network.

*Control or strip timestamps.* Some build tools support a `SOURCE_DATE_EPOCH` environment variable that causes them to use the commit timestamp rather than the wall-clock time for any embedded dates, making the artifact byte-for-byte reproducible across runs. Where that is not available, post-process or strip timestamps from artifacts. The goal is that the artifact's hash is a function of the source, not of when you ran the build.

*Seed randomness deterministically.* If your test suite or build generates random values, seed the random number generator from a deterministic value derived from the commit. This does not eliminate all ordering issues but removes one large class of them.

Reproducibility does not require perfection on day one. The practical goal is: *find your worst uncontrolled input, control it, and restate what green now proves.* Then find the next one.

---

### Pillar two — Provenance and supply-chain integrity

Reproducibility establishes that the *same inputs produce the same output*. Provenance establishes *what the inputs were and who built it*. These are complementary: without provenance, you cannot verify that the artifact you are about to deploy was actually built by your pipeline from your source — even if your pipeline is perfectly reproducible.

**What provenance means in practice**

When an artifact lands in your registry, you want to be able to answer: Which commit produced this artifact? Which pipeline run built it? Which runner executed the steps? What inputs were used? Did the artifact change between when it was built and when it arrived here?

Without a deliberate provenance story, the answers to all of these questions are "I assume so" or "the tag says so" — and tags are mutable. An artifact tagged `v1.4.2` could be anything someone pushed under that tag.

**Signing and attestation**

Signing is the cryptographic step that creates a verifiable link between the artifact and the system that produced it. An artifact signature proves two things: *origin* (the artifact was signed by a specific key or identity) and *integrity* (the artifact has not been modified since it was signed). When a deployment system verifies the signature before deploying, an attacker who compromises the registry and swaps an artifact cannot get a tampered image deployed — the signature will not verify.

Attestation is richer than signing. An attestation is a signed statement about an artifact: not just "I signed this" but "I, pipeline run X, built this artifact from commit Y, using these inputs, at this time, and here is the SBOM listing every dependency." The attestation is machine-readable and can be verified by policy engines at deploy time.

The supply-chain security ecosystem has coalesced around frameworks that formalize this — specifying what metadata a provenance attestation should contain, how it is stored, and how it can be verified. At the pipeline level, what this means practically is:

1. Your pipeline produces an artifact.
2. The pipeline signs the artifact with a key or an identity bound to the pipeline's execution context (OIDC-based keyless signing approaches eliminate the problem of managing long-lived signing keys in the pipeline).
3. The pipeline produces an attestation — a signed document recording the build inputs, the commit, the build steps — and stores it alongside the artifact.
4. Before deployment, a policy check verifies: is this artifact signed by the expected signer? Does the attestation confirm it came from the expected commit and pipeline? If either check fails, deployment is blocked.

**The liability of skipping this**

An unsigned artifact of unknown origin is the gap that supply-chain attacks drive through. The attack surface is real: a dependency is compromised upstream; a build tool is hijacked; a registry account is taken over; a tag is silently overwritten. Without signing and attestation, you have no automated check that catches any of these. The deployment will succeed. The green build told you nothing about the integrity of the artifact — it only told you the pipeline ran without error, at a time before the artifact was tampered with.

The expert does not wait for a supply-chain incident to implement provenance. The absence of signing is a design debt with a specific liability profile. Naming that liability explicitly — "if an attacker can push to our registry, we will deploy their artifact" — is the first step toward closing it.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant R as Registry
    participant S as Signer (OIDC identity)
    participant G as Deploy Gate

    P->>R: Push artifact
    P->>S: Sign artifact with pipeline's OIDC identity
    S-->>P: Signature + attestation (commit, build inputs, SBOM)
    P->>R: Store attestation alongside artifact
    Note over G: Before deployment
    G->>R: Fetch artifact, signature, attestation
    G->>G: Verify signer identity and attestation contents
    alt Signature and attestation verify
        G->>G: Allow deployment
    else Verification fails
        G->>G: Block deployment
    end
```

*Signing without a verifying deploy gate is paperwork; the gate is what turns the signature into an enforced guarantee.*

---

### Trust-eroders: the expert hunts these

Even a pipeline with good pinning and a provenance story can train its users to disbelieve it. Trust-eroders are patterns that cause "green" to gradually lose its meaning — not by making the pipeline fail when it should fail, but by training people to ignore or retry failures, or by making passes happen for reasons unrelated to correctness.

**The "re-run until green" culture**

This is perhaps the most insidious trust-eroder. A step fails. No one investigates. Someone clicks the re-run button. It passes. The change is merged. This is not malicious — it is rational behavior in response to a flaky step. But the pipeline has taught everyone in the organization that "green" does not mean "the code is correct"; it means "we got lucky on this run." Once that learning takes hold, a green build carries almost no information. People stop trusting it, and the signal degrades.

The mechanism is usually a flaky step: a test that fails roughly one-in-twenty runs due to a race condition, a timing dependency, or reliance on an external service. Each individual failure looks like noise. The aggregate effect is that the team's mental model of the pipeline shifts from "green means passing" to "green means we ran it enough times." The expert's response is: find the flaky step, fix or quarantine it with intent to fix, and treat re-running without investigation as a process failure, not a solution.

```mermaid
flowchart TD
    Fail["Step fails intermittently"] --> Q{"Investigated?"}
    Q -->|No| Rerun["Click re-run"]
    Rerun --> Pass{"Passes this run?"}
    Pass -->|No| Rerun
    Pass -->|Yes| Merge["Change merged"]
    Merge --> Belief["Team's model shifts:<br/>green means we ran it enough times,<br/>not the code is correct"]
```

*Each individual re-run looks harmless; the cumulative effect is a team that no longer believes the checkmark.*

**Nondeterministic builds**

A build that produces different artifacts on different runs (due to timestamps, unsorted maps, or random IDs) cannot be verified by hash. You cannot cache it efficiently by content. You cannot compare two artifacts to confirm only the intended change was made. More subtly: if the artifact hash changes on every run, signed attestations become difficult to verify, because the artifact you are verifying is not byte-for-byte what was built.

Nondeterminism is often invisible until you look for it. The tell is: hash the output of two consecutive builds of the same commit and compare. If they differ, you have nondeterminism somewhere. `diffoscope` and similar tools can dig into binary differences and tell you where they originate.

**Stale cache serving a hidden break**

At rung 5, you learned to cache aggressively and invalidate correctly. The trust-eroding failure mode here is specific: the cache is a build input that is not controlled by the commit. If the cache for a dependency was populated when a vulnerable version of a library was current, and the cache key has not changed, the pipeline will happily serve the vulnerable library — and pass — even if the lockfile has been updated to require the fixed version. The green build "tested" a build that did not reflect the intended dependency tree.

The fix is cache key discipline: the cache key must incorporate every input that should invalidate the cache. For a dependency cache, the lockfile hash should be part of the key. If the lockfile changes, the cache misses, the correct dependencies are fetched, and the build reflects the intent of the code. (This was covered at rung 5; the rung-9 framing is that a stale cache is not just a performance problem — it is a trust problem.)

```mermaid
flowchart TD
    Update["Lockfile updated<br/>(vulnerable dependency fixed)"] --> Key{"Does the cache key<br/>incorporate the lockfile hash?"}
    Key -->|"No"| Stale["Cache hit on stale entry<br/>(old vulnerable dependency)"]
    Stale --> GreenBad["Build passes,<br/>tested the wrong dependency tree"]
    Key -->|"Yes"| Miss["Cache miss"]
    Miss --> Fetch["Correct dependencies fetched"]
    Fetch --> GreenGood["Build passes,<br/>reflects the intended dependency tree"]
```

*Same green checkmark, opposite meaning — the difference is whether the cache key actually tracks the input that changed.*

**A test suite that passes for reasons unrelated to correctness**

This is the most subtle trust-eroder. The tests pass. The coverage percentage is high. And yet the test suite does not actually verify that the code does what it is supposed to do — because the assertions are wrong, because the important behavior is mocked out entirely, because the tests are running against the wrong target, or because coverage is measured but not correlated with the paths that matter.

Common symptoms: a test that asserts the mock was called, rather than asserting the outcome; a test that imports the module and calls a function but asserts only that no exception was raised; an integration test that runs against a local stub instead of a real downstream service, where the stub's contract has silently drifted from the actual service. The coverage number is real. The tests are running. The green checkmark reflects that the test runner exited zero. But the underlying behavior has not been tested.

The expert does not treat coverage as a proxy for correctness. The question to ask is not "what percent of lines were executed?" but "what behaviors are verified by this suite, and what behaviors are not?" The latter question is harder to answer from a number — it requires reading the tests.

---

## The workflow (copy this)

This is a structured audit of one pipeline. The goal is not to achieve perfect reproducibility in a single session — it is to identify the highest-value gaps and close one in each category, then restate precisely what "green" now proves.

**Step 1: List the pipeline's inputs.**
Go through the pipeline definition and list every external input: base images (tags or digests?), language runtime version (pinned or floating?), package manifests (lockfiles committed?), network fetches during build, toolchain version, secrets (out of scope for this audit but note them). Be explicit. Write the list down.

**Step 2: Find the worst unpinned or floating input.**
Look for anything specified by a mutable tag rather than a content digest, any manifest without a lockfile, any step that fetches from the network without a version pin. Pick the one most likely to cause silent drift. Pin it. For a base image, replace the mutable tag with the current digest and note the date. For a package manager, add or verify the lockfile is committed and the install step uses `--frozen-lockfile` or equivalent (which fails if the lockfile is out of date, rather than silently updating it). Restate: "green now proves the build used exactly this toolchain/dependency version, not whatever was current when the runner happened to execute."

**Step 3: Find one source of nondeterminism and address it.**
Either run two consecutive builds of the same commit and hash the outputs, or audit the build configuration for known nondeterminism sources (timestamps, map iteration, unseeded random). Find one. Either fix it (strip timestamps, seed the random number generator, sort map outputs) or document it as a known gap. Restate: "green now produces the same artifact hash for the same commit" (or "we have identified the following source of nondeterminism that we have not yet addressed").

**Step 4: Identify one trust-eroder and name its effect.**
Look at your retry rate. If anyone has re-run a failing job in the last sprint without filing an issue, you have a flaky step — find it. Or look at the test suite for the patterns described above: mocks-all-the-way-down, asserts-only-no-exception, wrong target. Or audit the cache keys against the inputs they are supposed to invalidate. Pick one eroder. Name it precisely: "the `integration-test` job flakes roughly one-in-fifteen due to a race in the database teardown; re-running is the current response." Name the corrective intent: quarantine with an issue filed, or fix immediately.

**Step 5: Add or specify a provenance/signing step.**
If the pipeline has no signing or attestation step, identify where one would go. At minimum: after the artifact is built and pushed to the registry, add a step that signs the artifact using the pipeline's OIDC identity. Specify what the attestation would record: commit SHA, pipeline run ID, build inputs. If signing is already in place, verify that deployment gates actually check the signature — signing a artifact that no one verifies is paperwork, not security.

**Step 6: Write the audit note.**
Summarize what changed and what "green" now proves that it did not before. The audit note is the lesson handle — it is the artifact you produce.

---

## Produce the artifact

The artifact for this lesson is a short audit note. It has exactly five sections, each answering a precise question. Here is the template:

```
# Pipeline Reproducibility and Trust Audit
Date: <date>
Pipeline: <name or URL>
Auditor: <you>

## 1. Unpinned input addressed
Input: <what was floating — base image tag, package manifest without lockfile, etc.>
Before: <how it was specified>
After: <how it is now pinned — image digest, lockfile committed, frozen install flag, etc.>
What green now proves that it didn't before:
  Green now proves the build used <exact version>, not whatever the registry served today.

## 2. Nondeterminism source found
Source: <timestamps in binary / unseeded random / sorted-map order / other>
Evidence: <how you found it — diff of artifact hashes, build log, code inspection>
Action: <fixed by X / documented as known gap with issue #N>
What green now proves (or still doesn't):
  Green now produces the same artifact hash for the same commit (or: we have identified
  but not yet resolved the following source of nondeterminism: <description>).

## 3. Trust-eroder identified
Eroder: <flaky step / stale cache / passes-for-wrong-reason test suite / other>
Mechanism: <how it causes green to be misleading>
Evidence: <retry rate / specific failing test / cache key analysis>
Corrective intent: <quarantine + issue filed / fix in progress / test rewrite scoped>
What green still doesn't prove here:
  Until <action is complete>, a green build does not prove <specific thing>.

## 4. Provenance / signing step
Current state: <none / partial — artifacts not signed / signed but deployment doesn't verify>
Proposed or added step: <sign artifact with OIDC identity after push / add attestation recording
  commit SHA and build inputs / add deploy-gate that verifies signature>
What green now proves:
  A green build that passes the deploy gate proves this artifact was produced by our pipeline
  from commit X and has not been modified since signing. It does not prove [remaining gap].

## 5. Net meaning of green (before vs. after this audit)
Before: "Green meant the pipeline ran to completion on some set of inputs that we do not
  fully control and that may differ from the next run."
After: "Green now proves: (a) the build used exactly <toolchain version and dependency lock>;
  (b) the artifact hash is reproducible for this commit; (c) [if provenance added] the artifact
  is signed by our pipeline identity and has not been tampered with. It still does not prove:
  <remaining gaps named explicitly>."
```

Fill every field. The fields that say "what green now proves" are the most important — they force you to be specific about the evidential value of the checkmark rather than treating it as binary pass/fail.

---

## Pitfalls

**Pitfall 1: "Re-run until green" as a team culture.**
*The tell:* Your retry rate is nonzero and no one files an issue when they retry. People say "it's just flaky, it's fine." The concept of "it passed eventually" is treated as equivalent to "it passed."
*Fix:* Make retry-without-investigation a process violation. Add a rule: any re-run requires an issue filed within 24 hours explaining what was investigated. This will surface the flaky steps. Fix the actual source of flakiness — race condition, external dependency, resource leak — rather than quarantining indefinitely. "Quarantine" is not a fix; it is a temporary holding state with an expiry.

**Pitfall 2: Pinning some but not all inputs.**
*The tell:* You added a lockfile (good) but the base image is still a mutable tag. Or you pinned the base image digest but the toolchain version in the runner's environment is not specified. One pinned input gives false confidence that the build is reproducible when the unpinned input is silently drifting.
*Fix:* Treat the unpinned input audit as a checklist, not a one-time fix. Go through every external input systematically. The unpinned one you didn't get to is the one that drifts at the worst moment.

**Pitfall 3: Trusting a cache as a build input.**
*The tell:* The dependency cache key does not include the lockfile hash. Or you have a "restore on miss, skip verification on hit" policy that means a poisoned cache entry would be used indefinitely.
*Fix:* The cache key must incorporate every input that should invalidate it. For dependency caches, this means the lockfile hash. For build caches, this means the set of source files that affect the output. Run with `--frozen-lockfile` or equivalent so that a lockfile/manifest mismatch is a hard failure, not a silent upgrade.

**Pitfall 4: Signing artifacts but not verifying signatures at deploy time.**
*The tell:* The pipeline has a signing step. The deployment step does not have a corresponding signature verification step. The signing produces records that no system ever queries.
*Fix:* Signing and verification are a pair. The security value of signing is in the verification — specifically, in a deployment system that *refuses to deploy* an artifact that is unsigned or whose signature does not verify. Implement the verify step; gate deployment on it. Otherwise you have invested in paperwork.

**Pitfall 5: Flaky-test quarantine becoming permanent.**
*The tell:* Your test suite has a quarantine or skip list that was added "temporarily" six months ago. The issues filed when tests were quarantined are open and unassigned. The skipped tests cover real behavior.
*Fix:* Quarantine is a holding pattern, not a destination. Set a time limit — two weeks is reasonable — and enforce it. If a test cannot be fixed in that window, either delete it (accepting the coverage loss consciously, with a decision recorded) or fix the underlying race/dependency that causes flakiness. A permanent quarantine is a permanent hole in your test coverage that the coverage number does not reveal.

**Pitfall 6: Treating coverage percentage as proof of correctness.**
*The tell:* The pipeline enforces a coverage threshold (say, 80%) and the team treats meeting that threshold as evidence the code is well-tested. Tests are written to maximize line coverage rather than to verify behavior. Mocks are used so heavily that the code under test never exercises a real code path.
*Fix:* Coverage is a lower bound on what is untested, not an upper bound on what is tested. A line being executed by a test does not mean the test asserts anything about what that line does. Periodically audit a sample of tests for assertion quality: does this test verify the behavior I care about, or does it just invoke code and check that it did not throw? The answer to that question is not a number.

---

## Terms used

- **Reproducibility:** The property of a build whereby the same commit, built with the same inputs, produces byte-for-byte the same artifact regardless of when or where the build runs.

- **Determinism:** The mathematical basis of reproducibility — a function is deterministic if it always produces the same output for the same input. A build is deterministic when all inputs are controlled.

- **Nondeterminism:** Any source of variation in build output or test results that is not a function of the source commit — timestamps, floating dependencies, unseeded randomness, uncontrolled ordering, network fetches during build.

- **Pinning / Pinned dependency:** Specifying an exact, immutable version of a dependency (or toolchain) so that every build uses exactly that version rather than whatever is current.

- **Lockfile:** A generated file (e.g., `package-lock.json`, `go.sum`, `Cargo.lock`) that records the exact resolved version of every dependency in the dependency tree. Committing the lockfile is the primary mechanism for pinning transitive dependencies.

- **Toolchain pinning:** Specifying the exact version of the compiler, runtime, build tool, or linter used to build the project, so that the toolchain does not silently upgrade between runs.

- **Hermetic build:** A build that has no outbound network access during the build phase; all inputs are provided locally before the build begins. Eliminates the "uncontrolled network input" class of nondeterminism.

- **Controlled inputs:** The practice of identifying every external input to a build and placing it under explicit version control or content-addressing, so the build's output is a pure function of the source commit.

- **Provenance:** A verifiable record of where an artifact came from: which commit, which pipeline run, which inputs, which builder — sufficient to reconstruct and verify the artifact's origin.

- **Attestation:** A signed, machine-readable document asserting facts about an artifact — typically its build provenance, input sources, and SBOM. Richer than a signature alone.

- **Artifact signing:** Cryptographically signing an artifact (or its hash) with a key bound to the pipeline's identity, so that origin and integrity can be verified independently of the registry or transport layer.

- **Supply-chain integrity:** The assurance that every component in the software supply chain — source, dependency, build tool, artifact — has not been tampered with between creation and deployment.

- **Flaky step:** A pipeline step that fails intermittently for reasons unrelated to code correctness — race conditions, external service availability, resource exhaustion — training teams to dismiss failures rather than investigate them.

- **Trust-eroder:** Any pipeline pattern that causes the green checkmark to carry less real evidential value — by training teams to ignore it, producing it for reasons unrelated to correctness, or allowing tampered artifacts to pass.

- **Green build:** A pipeline run in which all steps exited successfully. The expert question is: what does a green build *prove*, and under what conditions does that proof hold?

- **Red build:** A pipeline run in which one or more steps exited with a non-zero exit code, signaling a failure the pipeline was designed to catch.

- **Stale cache:** A cache entry that no longer reflects the correct content for the given cache key — because the inputs that should have invalidated it changed without the key changing. See rung 5.

- **Cache key:** The identifier used to look up a cache entry. For dependency caches, the key must incorporate the lockfile hash so that lockfile changes invalidate the cache.

- **Digest:** A cryptographic hash (typically SHA-256) of an artifact's content. Unlike a mutable tag, a digest is content-addressed — the same digest always refers to the same bytes.

- **Immutability:** The property of an artifact or reference that cannot be changed after creation. Content-addressed references (digests) are immutable; tags are not.

---

## Going deeper

**Read:**
The SLSA (Supply-chain Levels for Software Artifacts) framework is the canonical reference for formalizing the concepts in this lesson — it defines levels of build provenance requirements and what each level proves. Reading the SLSA specification will give you the vocabulary and the audit framework that the pipeline-level concepts here map onto.

Sigstore is the open-source project that provides the keyless signing and attestation infrastructure referenced in the provenance section — specifically Cosign (for container image signing) and Fulcio/Rekor (the CA and transparency log that make keyless signing auditable). The Sigstore documentation is the right place to understand how OIDC-based keyless signing works in practice.

The reproducible-builds.org project is the reference for the reproducibility pillar — it catalogs tools, techniques, and the `SOURCE_DATE_EPOCH` convention, with worked examples in many ecosystems.

**Practice:**
Take one real pipeline and run the five-step audit from the workflow section above. Produce the audit note as the lesson handle. Specifically: hash the output of two consecutive builds of the same commit and compare. If they differ, use `diffoscope` (or an equivalent binary diff tool for your artifact type) to find where the nondeterminism originates.

Implement one signing step in a test pipeline — even if it is not production — so you have direct experience with the tooling. The gap between "I understand what signing does" and "I have run a pipeline that signs an artifact and a step that verifies it before deploying" is large, and the second state is what the expert needs.

**Bridge to rung 10 — The Architect:**
At rung 9, you have learned to make a *single pipeline* trustworthy and reproducible. At rung 10, the scope expands: you are designing the platform that *all* pipelines in an organization run on — the golden path, the shared templates, the gate-and-approval policy that encodes the organization's risk posture, the secrets infrastructure, the artifact registry with provenance requirements built in. The architect's question is not "how do I make this pipeline trustworthy?" but "how do I make it easy for any team in this organization to build a trustworthy pipeline without having to rediscover every lesson in this guide from scratch?" The concepts from rung 9 — pinning, hermetic builds, signing, attestation, trust-eroder patterns — become policy that the platform enforces by default, so the right behavior is the path of least resistance rather than an expert-only practice.
