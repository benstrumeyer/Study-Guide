# L04 — The Artifact: Build Once, Promote Many

> **The most important sentence in delivery**: build the deployable artifact exactly once, then move that identical object through every environment — so what you tested is provably what you ship.

**Tier:** Novice  ·  **Lesson handle:** A promotion flow doc naming your service's artifact, its commit-derived version and digest, and a written handoff showing staging and production consuming that exact same artifact — plus one sentence on the risk that returns if you rebuild instead.

---

## Intuition

Picture a factory that makes pharmaceutical tablets. Each batch is manufactured under controlled conditions: specific raw materials, a calibrated press, a documented temperature, a quality-control check at the end. When the batch passes QC, it gets a serial number stamped on every bottle and the bottles go into a sealed crate. That crate travels from the factory floor to a regional warehouse, then to a hospital pharmacy, then to a ward's medicine cabinet.

At no point does anyone open the crate and re-manufacture the tablets. The regional warehouse does not say "I'll make a fresh batch just to be safe." The hospital pharmacy does not reformulate the drug because "production deserves something cleaner." Every stop in the supply chain receives **that crate** — the one stamped at the factory, the one whose serial number you can trace back to the batch record that documents exactly which chemicals, which press, which QC inspector signed off.

Your deployable artifact is that sealed crate. Your pipeline's build stage is the factory floor. The commit SHA is the batch record. The artifact registry is the regional warehouse. Staging and production are the hospital and the ward. The entire discipline of **build once, promote many** is a simple rule: once the factory stamps the crate, no one manufactures a new one downstream.

When you violate this rule — when staging builds from source and production builds from source again — you are not shipping the same drug. You are re-manufacturing it at every stop, with slightly different air humidity, slightly different raw-material lots, slightly different batch numbers. Statistically most batches come out the same. But when one does not, the patient finds out the hard way.

Keep the analogy in mind throughout this lesson. The mechanics below are just the engineering version of the same principle the pharmaceutical industry worked out decades ago.

---

## What's actually happening

### What an artifact is, concretely

The word "artifact" is used broadly in software, but in a CI/CD context it has a precise meaning: **the deployable output of a build step** — the thing a runtime or platform can execute, serve, or install. What that looks like depends on your stack:

- **Container image** (Docker, OCI): the most common form today. A layered, content-addressed filesystem plus metadata. The build step runs `docker build` (or an equivalent); the output is an image pushed to a registry. The production system pulls the image by name and tag or by digest.

- **Versioned package** (npm, pip, Maven, NuGet, RubyGems, Go module): a language-ecosystem archive with a declared version. The build step produces a `.tgz`, `.whl`, `.jar`, or `.nupkg` and publishes it to a package registry. Downstream environments install exactly that version.

- **Compiled binary or archive** (Go binary, Rust binary, C++ executable, JVM fat-jar, .NET single-file): the build step compiles source into a self-contained executable or archive. The output is stored in an artifact store (GitHub Actions artifacts, S3, Artifactory, Nexus). Deploy stages pull it by name and version.

- **Frontend bundle** (webpack, Vite, esbuild output): a directory of hashed `.js`, `.css`, and asset files. The build step emits these files; they get zipped or uploaded to a CDN/object-store bucket. A promotion just flips which versioned prefix the CDN serves.

In every case the shape is the same: **source code goes in, one well-defined object comes out, that object gets a version, it gets stored somewhere accessible, and every later stage of the pipeline fetches that exact stored object rather than building from source again.**

### The cardinal rule and why it seems obvious but is routinely violated

"Build once" sounds trivially obvious. Yet teams violate it constantly, for understandable reasons:

- "Our staging pipeline is separate from the prod pipeline, and each runs `docker build`." This is a rebuild. They are separate artifacts.
- "We build the image in CI but then we `docker build` again in the deployment repo for prod, just to make sure the Dockerfile is clean." Two builds, two artifacts.
- "The staging deploy uses `npm run build && npm start` on the server." The build is happening on the server, at deploy time, on the server's machine, with whatever dependencies happen to be installed there.
- "We build and push a `latest` tag in CI; staging pulls `latest`; then we retag `latest` as `v1.4.2` for prod." This only works if nothing pushed to `latest` between staging's pull and prod's pull — a race condition that will eventually bite you.

The violation is easy to stumble into because each step seems reasonable in isolation. The discipline requires explicitly designing the pipeline so a single build step emits a versioned artifact and every subsequent stage references that artifact by its fixed version.

### Why rebuilding per environment is dangerous

This is the heart of the lesson, so let's be specific about the failure modes.

**Floated dependencies.** A `Dockerfile` that runs `apt-get install some-library` without a pinned version, or a `package.json` that has `"^1.4.0"` in it and no lockfile enforced, or a pip install that resolves the latest compatible wheel — any of these means "rebuild from scratch" and "rebuild twelve hours later" can produce different binaries. A CVE patch might have landed. A minor version might have changed behavior. The staging artifact and the production artifact are not the same object. The test results from staging are evidence about an artifact that production never runs.

**Different build machine state.** Even with perfectly pinned dependencies, a rebuild on a different runner, or the same runner after an OS update, or a runner where a global tool was upgraded, can produce different output. Compilers have versions. Bundlers have versions. Container base images have floating tags. "We run the same build command" is not the same as "we produce the same artifact."

**Clock-dependent steps.** Some builds bake a timestamp into the binary, the bundle, or the container metadata. Run the build at 2 PM for staging, run it again at 2 AM for production: you have two artifacts with different embedded timestamps. They will likely behave identically in production — until you are debugging a subtle issue and the version metadata sends you looking at the wrong commit.

**Environment variable leakage.** If the build command reads `NODE_ENV` or `APP_ENV` to produce different output for staging vs production, you are baking the environment into the artifact. Now you have two artifacts that are definitionally different. The staging artifact cannot be used to validate production behavior. We will return to this point when discussing config injection.

The compounding problem is that none of these failures announce themselves loudly. A floated dependency usually produces identical behavior. A different build machine usually produces an identical binary. The failure is a silent divergence that only manifests in production, in production's specific load, with production's specific data, sometimes weeks later. Build-once closes this gap entirely: there is no opportunity for divergence because there is only one build.

### Build-once closes the chain of evidence

When you build the artifact once and promote that artifact through environments, you establish what security engineers call a **chain of custody** and what delivery engineers call a **chain of evidence**.

Here is what the chain looks like in the passing case:

1. Commit `abc1234` is pushed to the main branch.
2. The build stage runs against `abc1234` and produces image `my-service:1.4.2-abc1234` (we'll talk about version naming at rung 5).
3. The test stage runs the integration test suite against that image and it passes.
4. The staging deploy stage pulls `my-service:1.4.2-abc1234` from the registry — the exact image that was tested — and deploys it.
5. Staging smoke tests pass.
6. The production deploy stage pulls `my-service:1.4.2-abc1234` — the same image — and deploys it.

At every stage, the artifact is identifiable, traceable to its commit, and verifiably the same object. When something goes wrong in production, you can ask: "Is this the same image staging ran?" and get a definitive answer. If you rebuild at every stage, that question has no clean answer.

```mermaid
sequenceDiagram
    participant Dev as Commit abc1234
    participant CI as Build Stage
    participant Reg as Registry
    participant Test as Test Stage
    participant Stg as Staging
    participant Prod as Production

    Dev->>CI: push to main
    CI->>Reg: push my-service:1.4.2-abc1234
    Test->>Reg: pull my-service:1.4.2-abc1234
    Test->>Test: run integration suite, pass
    Stg->>Reg: pull my-service:1.4.2-abc1234
    Stg->>Stg: smoke tests pass
    Prod->>Reg: pull my-service:1.4.2-abc1234
    Note over Prod: same digest staging ran
```

*Every stage references the same pushed artifact, so "is this what staging ran?" always has a definitive answer.*

This chain of evidence matters beyond debugging. It matters for compliance audits ("show me that what runs in production was tested"), for incident response ("show me exactly what code was running when this happened"), and for supply-chain security (covered more at rung 9). But even at the novice level, the chain of evidence is the reason you care about build-once: it is the only way to make "tested" mean something.

### Immutability: a changed artifact is a new artifact

Immutability in this context means that once an artifact is created and assigned a version, that artifact is never modified. Its contents do not change. Its version does not get reused to mean something different.

The opposite of immutability is a mutable tag. The most common example is the `latest` container tag. When you push a new build, you push it as `latest`. Staging pulls `latest` on Monday. You push another build as `latest` on Tuesday. Production pulls `latest` on Wednesday. Production is running something different from what staging tested, with no obvious indication that anything changed. The `latest` tag has silently moved.

```mermaid
sequenceDiagram
    participant CI as Build Stage
    participant Reg as Registry latest tag
    participant Stg as Staging
    participant Prod as Production

    CI->>Reg: push build A as latest, Mon
    Stg->>Reg: pull latest, gets build A
    Stg->>Stg: validate build A
    CI->>Reg: push build B as latest, Tue
    Note over Reg: latest now points to build B
    Prod->>Reg: pull latest, Wed
    Prod->>Prod: runs build B, never validated
```

*The `latest` tag moved between staging's pull and production's pull, so production runs code staging never saw.*

This is not a hypothetical. It is the single most common source of "it worked in staging" incidents for teams using container registries without version discipline. The tag is a pointer, and mutable tags are pointers that move without announcement.

The fix is conceptually simple: **treat the tagged version as immutable.** Once `my-service:1.4.2-abc1234` is pushed, nothing should push to that tag again. If you need to change the artifact, you build a new one with a new version. In practice, most artifact registries allow you to configure immutability at the repository level — enabling this is one of the first hygiene steps worth taking when setting up a registry.

### Content addressing: digests as ground truth

A version tag like `1.4.2-abc1234` is a human-readable name. It is useful and you should use it. But it is also a pointer that, if your registry or tooling is misconfigured, could theoretically be overwritten. The deeper form of identity for a container image (and many other artifact formats) is the **digest**: a cryptographic hash of the artifact's content.

For a container image, the digest looks something like `sha256:4a3b9f...` (a long hex string). It is computed from the image manifest and layers. If even a single byte of the image changes, the digest changes. If two images have the same digest, they are the same image, byte for byte, with no exceptions.

When a deployment stage references an image by digest rather than by tag, it is making an unforgeable claim: "I am running exactly this content." No mutable tag can interfere. No registry misconfiguration can silently substitute a different image. The digest is a content address, not a name.

In practice most teams use a version tag for readability and a digest for verification. The pipeline records the digest at build time and either passes it to downstream stages or the downstream stages re-verify the digest after pulling. At rung 9 this becomes a formal provenance and attestation story; at rung 4, the important habit is to know the digest exists, to understand what it guarantees, and to prefer referencing it (at minimum, storing it) rather than relying solely on a mutable tag.

### Promotion is not a build, it is a pointer update

With immutable, content-addressed artifacts in hand, promotion becomes a much simpler concept than it sounds. To promote an artifact from staging to production, you are not copying bytes, not rebuilding, not re-running a Dockerfile. You are updating a pointer — telling the production deploy stage "fetch this version, which we have already fetched and tested in staging."

In a container workflow this might look like:

- Staging deploys: `kubectl set image deployment/my-service my-service=registry.example.com/my-service@sha256:4a3b9f...`
- Production deploys: the exact same command, to the production cluster.

The image bytes are already in the registry. Production pulls them from the same registry. The only thing that changed between the staging deploy and the production deploy is the Kubernetes cluster being targeted. Everything else — the image, its contents, the tests it passed — is identical.

In a GitOps workflow (covered at rung 8), promotion looks like opening a pull request that updates `staging/values.yaml` to reference `image.tag: 1.4.2-abc1234`, merging it, watching the reconciler converge, running smoke tests, then opening another PR updating `production/values.yaml` to the same tag. The PR is reviewable, diffable, and revertible. The history shows exactly when production received this artifact.

In either case, the concept is the same: promotion is a declaration that "this artifact, which we have already validated at the previous environment, is now authorized to run at the next environment." It requires no new build and produces no new artifact.

### Where configuration lives — and where it emphatically does not

One of the most important corollaries of build-once is that **the artifact must be environment-agnostic**. It cannot contain staging database URLs. It cannot have production API keys baked in. It cannot behave differently based on a `NODE_ENV=production` flag that was set at build time and compiled into the binary.

If the artifact contains environment-specific config, then by definition you need a different artifact per environment, and the promotion model breaks. You end up back at "build for staging, build again for production."

The clean solution — which gets a thorough treatment at rung 6 (secrets and gates) and rung 8 (environment promotion and GitOps) — is **config injection at deploy time**. The artifact is built with no environment knowledge; it reads its configuration from environment variables, a mounted config file, or a secrets manager at startup. The pipeline's deploy stage is responsible for providing the right config for the right environment.

At this rung, the key concept to internalize is just the separation: artifact = what the code does, config = where it does it. They are different concerns, managed differently, versioned differently. An artifact that embeds its environment is a symptom of a design that will resist promotion.

---

## The workflow (copy this)

This workflow describes the build-once, promote-many pipeline for a service that produces a container image. Adapt the artifact type and registry commands for your stack; the logic is the same.

**Prerequisites:** You have a service with a Dockerfile (or equivalent build file), a CI/CD system capable of running stages, and an artifact registry (container registry, package registry, or artifact store).

1. **Identify your artifact type.** Decide what the build step produces: container image, versioned npm package, compiled binary, frontend bundle. Write this down explicitly. "Our deployable artifact is a Docker image pushed to our container registry."

2. **Design a commit-derived version.** Before writing pipeline code, decide how you will version the artifact. A reliable starting point is `<service-name>:<short-git-sha>`. At rung 5 you will refine this with semantic versions and build numbers; for now, a commit-derived version is sufficient to make the artifact uniquely identifiable and traceable back to source.

3. **Write a single build stage.** In your pipeline file, create exactly one build job. This job:
   - Checks out the source at the exact commit that triggered the pipeline.
   - Runs the build command with the commit-derived version as the tag or version identifier.
   - Pushes the artifact to the registry.
   - Records the digest (for container images, capture the digest from the push output or by inspecting the registry after push) and exports it as a pipeline variable or writes it to a small metadata file.

4. **Make all downstream stages consume, not build.** Every stage after the build stage — integration tests, staging deploy, production deploy — must fetch the artifact from the registry using the version or digest recorded in step 3. None of these stages run a build command. They run a pull, install, or fetch command.

5. **Deploy to staging by referencing the version/digest.** The staging deploy stage takes the version identifier from step 3, pulls the artifact from the registry, and deploys it to the staging environment. At this point, the staging environment is running the artifact whose exact provenance you know.

6. **Run validation against staging.** Smoke tests, integration tests, manual review — whatever your team requires — run against staging. When these pass, you have evidence that this specific artifact behaves correctly.

7. **Promote to production by referencing the same version/digest.** The production deploy stage takes the same version identifier and deploys the same artifact to the production environment. No new build. No new registry push. The same image that staging validated is now running in production.

8. **Verify the deployed version.** After each deploy, verify that the running service reports the expected version. Many services expose a `/healthz` or `/version` endpoint; alternatively, inspect the running container or process. This step closes the loop: you asserted "deploy version X" and you confirmed "version X is running."

```mermaid
flowchart TD
    A["Commit triggers pipeline"] --> B["Build stage: one build,<br/>tag + digest recorded"]
    B --> C["Registry"]
    C --> D["Staging deploy pulls by version/digest"]
    D --> E["Validation passes"]
    E --> F["Production deploy pulls same version/digest"]
    F --> G["Verify running version matches"]
```

*One build feeds both deploys; staging and production differ only in which cluster pulls the artifact.*

The total build count across this workflow is **one**. All evidence gathering (tests, smoke tests, manual review) accumulates against that single artifact. The promotion steps are pointer updates, not new manufacturing runs.

---

## Produce the artifact

Write a **promotion flow document** for one of your services. This is a short, concrete record — not a diagram, just a text document — that makes the build-once, promote-many contract explicit and legible to anyone on your team.

```
## Promotion Flow — <Service Name>

### Artifact
- Type: <container image | npm package | compiled binary | frontend bundle>
- Registry: <where it lives, e.g. "GitHub Container Registry (ghcr.io/org/my-service)">
- Version scheme: <how it is versioned, e.g. "short git SHA from triggering commit">
- Immutability: <whether the registry enforces immutable tags, or our policy if not>

### Build step
- Triggered by: <what triggers the build, e.g. "push to main or PR merge">
- Build command: <the command that produces the artifact, e.g. "docker build -t ...">
- Output: <the version tag and digest recorded at build time>

### Promotion chain

1. BUILD (pipeline build stage)
   Artifact produced: my-service:<commit-sha>
   Digest recorded:   sha256:<digest>
   Pushed to:         <registry URL>

2. STAGING
   Artifact consumed: my-service:<commit-sha> @ sha256:<digest>
   Pulled from:       <registry URL>
   Validation:        <what tests or checks run against staging>

3. PRODUCTION
   Artifact consumed: my-service:<commit-sha> @ sha256:<digest>  ← same as staging
   Pulled from:       <registry URL>
   Gate before deploy: <manual approval? automated smoke test threshold?>

### Why we never rebuild
If we were to rebuild for production rather than promote, we would risk:
<Write one sentence specific to your service: which floated dependency, which
build-time variable, or which non-determinism in your build could cause staging
and production to run different code.>
```

Fill this in for a real service. The version and digest fields will be placeholders until you run the pipeline, but write the scheme down now so it is a design decision rather than an accident. The last section — the one sentence on risk — is the most important part: it forces you to think concretely about what could diverge in your specific build, not in the abstract.

---

## Pitfalls

**Pitfall 1: Rebuilding for production "to be safe"**
The tell: the production deploy job contains a `docker build` or `npm run build` command. Someone added it thinking "a fresh build is always cleaner." In fact it is always more dangerous, because it introduces a new opportunity for divergence. The production build has not been tested; the staging build has.
Fix: Audit every deploy stage and remove all build commands. Deploy stages should contain only pull/fetch/install commands referencing a fixed version.

**Pitfall 2: Baking environment config or secrets into the artifact**
The tell: the Dockerfile has `ARG DATABASE_URL` and `ENV DATABASE_URL=$DATABASE_URL`, or the build script reads `process.env.API_KEY` and compiles it into the bundle. The artifact now contains environment-specific values.
Fix: Separate the artifact from its configuration entirely. The artifact should start up and read configuration from its runtime environment (environment variables, mounted secrets, a config server). The build step should receive no environment-specific inputs. If your build system requires some env vars at build time, ensure they are environment-agnostic (like `NODE_ENV=production` as a bundler optimization hint, not a secrets carrier).

**Pitfall 3: Mutable tags moving underfoot**
The tell: the pipeline pushes to `latest` or to a branch name (`main`, `develop`). Staging and production reference one of these mutable tags. A new build lands, the tag moves, and the next pod restart or deployment in production pulls something that was never validated for production.
Fix: Version every artifact with an immutable identifier tied to the build (a commit SHA, a build number, or a semantic version). Retire `latest` as a deployment target; use it only as a convenience for local development if at all. Enable immutable tags in your registry if supported.

**Pitfall 4: Losing traceability from artifact back to commit**
The tell: you can find the running container image tag, but you cannot trace it back to a specific commit or to the test run that validated it. When an incident occurs, you cannot determine what code is running.
Fix: Store the commit SHA in the artifact version, in a label on the container image, or in a metadata file alongside the artifact. Make the build stage emit this mapping explicitly — a small JSON file, a pipeline variable, a registry label — so that any stage downstream can reconstruct "this artifact came from commit X and passed test run Y."

**Pitfall 5: Treating a cache layer as the deliverable**
The tell: the pipeline uses a layer cache or a build cache to speed up the image build, and someone assumes the cached layer IS the artifact, skipping the push to the registry. Or: the "artifact" is a local Docker image on the build runner, and the deploy stage SSHs into the runner to pull it.
Fix: The artifact must live in a registry that every environment can independently access. A local image, a runner's local cache, or a temp file on a build agent is not an artifact — it is a side effect. Always push to a registry, always pull from that registry in deploy stages.

**Pitfall 6: One pipeline, multiple `docker build` calls for "each environment's image"**
The tell: the pipeline has a `build-staging` job and a `build-production` job, each running `docker build` with different build args. The team believes this is fine because "the source is the same." In practice, the build args differ, the timing differs, and the resulting images have different digests.
Fix: One build job, one artifact, zero environment-specific build args. If staging and production need different runtime behavior, implement it via runtime config, not build-time args.

---

## Terms used

- **Artifact** — the deployable output of a build step; the specific, versioned, storable object that a runtime or platform executes or installs.

- **Deployable artifact** — an artifact intended to be deployed to an environment; synonymous with artifact in most pipeline contexts, but emphasizes that it is the specific output of the build stage.

- **Build once, promote many** — the discipline of building the artifact exactly one time and moving that identical object through every environment; no environment triggers a new build.

- **Promotion** — the act of authorizing and moving an artifact to the next environment in the chain; conceptually a pointer update, not a new build.

- **Immutability** — the property that an artifact, once created and versioned, is never modified; a changed artifact is a new artifact with a new version.

- **Content addressing** — identifying an artifact by a cryptographic hash of its contents rather than (or in addition to) a human-readable name; if two objects share a digest, they are byte-for-byte identical.

- **Digest** — the cryptographic hash of an artifact's content; for container images, expressed as `sha256:<hex>`. The digest changes if any byte of the artifact changes.

- **Version tag** — a human-readable label attached to an artifact (e.g., `1.4.2-abc1234`); useful for readability, but only as trustworthy as the registry's tag-immutability policy.

- **Commit-derived version** — an artifact version that encodes the source commit identifier, making the artifact traceable back to a specific point in version control history.

- **Artifact registry** — the service that stores and serves built artifacts; a container registry (for images), a package registry (for language packages), or a generic artifact store (for binaries and bundles).

- **Config injection** — the practice of supplying environment-specific configuration to an artifact at deploy time rather than baking it in at build time; keeps the artifact environment-agnostic and promotable.

- **Mutable tag** — a version tag that can be updated to point at a different artifact (e.g., `latest`); dangerous in deployment because the referenced artifact can change without the deployment declaration changing.

- **Chain of evidence** — the unbroken link from source commit → build → test result → deployed artifact, established when the same artifact flows through every stage without rebuilding.

- **Environment** — a distinct deployment target (dev, staging, production) with its own infrastructure, config, and access controls; artifacts are promoted across environments, config is injected per environment.

- **Staging environment** — a pre-production environment that receives the artifact before production, used to validate behavior with production-like config.

- **Production environment** — the live environment serving real users; receives the same artifact that staging validated.

---

## Going deeper

**Read:**
The concept of immutable infrastructure and content-addressable artifacts is covered well in general DevOps literature, particularly in the context of container registries. Look for documentation on your specific registry's immutable tag feature — it is usually a single toggle at the repository level and one of the highest-value hygiene settings you can enable. The OCI (Open Container Initiative) image specification describes how image manifests and digests work if you want the precise content-addressing model.

**Practice:**
Take one existing service and trace its current pipeline. Answer: is the artifact built once, or is it rebuilt per environment? If rebuilt, identify the specific build command in each deploy stage and replace it with a fetch-by-version step. Run the refactored pipeline and verify that staging and production both report the same image digest. Write the promotion flow document from the "Produce the artifact" section above with real values filled in after the pipeline runs.

**Bridge to Rung 5 — Versioning, Caching, and a Fast Pipeline:**
This lesson established that artifacts need a version tied to their commit, but it left the version scheme deliberately simple (`<name>:<sha>`). Rung 5 goes deeper: how do you construct a version that is both human-readable and unambiguous? How do semantic versions, build numbers, and branch names interact? And once you have a disciplined versioning scheme, how do you keep the pipeline fast — because a build that takes 20 minutes will be bypassed, special-cased, or skipped, all of which erode the discipline you built here? Rung 5 covers caching (what it is, why it is emphatically not the artifact, and how to do it without poisoning your builds) and parallelism (how to reduce wall-clock time by running independent checks concurrently). The underlying tension is: speed and rigor are not opposites, but they require deliberate design to coexist.
