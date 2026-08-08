# L08 — The Pipeline and the Supply Chain Are Attack Surface Too

## Intuition

Every lesson so far has assumed the code running in production is the code your team wrote, reviewed, and shipped through the front door. That assumption is the blind spot. Picture the venue again: front-of-house has a ticket check, a bag search, wristbands for backstage. Around the back there's a loading dock where kegs, produce, and cash-register hardware come in on someone else's truck, on someone else's schedule, and nobody checks ID there — because "that's not the front door, that's just deliveries." Attackers noticed the same asymmetry. Instead of breaching a hardened application at the perimeter, breach the thing that *builds and ships* the application. Compromise a dependency, a build server, or a maintainer's credentials, and the malicious code walks through every layer of defense-in-depth built so far wearing a signed, trusted uniform — because by the time it reaches production, it *is* your code. It just wasn't written by anyone on your team, and nobody re-checked it at the door.

This isn't a hypothetical. SolarWinds' Orion build server was compromised and shipped a backdoor to roughly 18,000 organizations inside a routine, digitally-signed update — the signature was real, the code behind it wasn't trustworthy. The `xz-utils` backdoor was planted by an attacker who spent two years building trust as a co-maintainer before slipping obfuscated malicious code into a compression library that ships in nearly every Linux distribution. `event-stream`, a popular npm package, was handed off by its exhausted original maintainer to a stranger who added a dependency that stole cryptocurrency wallet keys from downstream apps. Codecov's bash uploader script was modified on the vendor's infrastructure to exfiltrate CI secrets from every customer pipeline that ran it. Four different attack shapes, same root cause: the pipeline and the dependency tree were treated as a trusted black box instead of attack surface, and every layer of app-level defense-in-depth was irrelevant because the attacker never had to touch the app at all.

**supply-chain-and-pipeline-integrity** is the concept this lesson teaches: CI/CD, the dependency tree, and build artifacts are attack surface with their own trust boundaries, their own need for boundary-enforcement-at-every-hop, and their own structural-vs-compensating-controls tradeoffs — not a convenience layer you configure once and stop thinking about. The artifact below is a pipeline that pins what it depends on, scans what it can't pin, and proves what it produced.

## What's actually happening

A software supply chain has a shape: **source → dependencies → build → artifact → registry → deploy.** Every arrow in that chain is a place where trust can be forged, and the chain is only as strong as its weakest arrow — which is almost never the arrow teams spend the most time securing (the application code itself).

```mermaid
flowchart TD
    Source["Source repo<br/>reviewable text"] --> Deps["Dependencies<br/>resolved from registry"]
    Deps --> Build["Build<br/>CI runner"]
    Build --> Artifact["Artifact<br/>container image"]
    Artifact --> Registry["Registry"]
    Registry --> Deploy["Deploy<br/>production"]
    Deps -.->|"typosquatting, dependency confusion"| Attack1["wrong package resolved"]
    Deps -.->|"compromised maintainer"| Attack2["legit package, bad update"]
    Build -.->|"build-server compromise"| Attack3["clean inputs, backdoored output"]
```

*Each of the three recurring attack classes exploits a different arrow in the chain, which is why one control never covers all three.*

**The trust boundary that matters here is the build step.** Before the build, you have text in a repository — reviewable, diffable, attributable to a commit and an author. After the build, you have a binary or container image that will run with production privileges. That transformation is a **trust-boundary** exactly like the ones in L03 and L04: the moment something crosses it, it must be re-verified, because what comes out the other side is not self-evidently the same as what went in. A build server that pulls unpinned dependencies, runs unreviewed third-party scripts, and hands its output straight to a registry with no attestation is a trust boundary with no gate on it at all — everything downstream (your app, your data, your customers) inherits whatever crossed that line unchecked.

Three attack classes recur because they exploit three different arrows in the chain:

**1. Typosquatting / dependency confusion.** An attacker publishes a malicious package with a name close enough to a real one (`electorn` vs `electron`, `colors.js` vs a similarly-named look-alike, or a public package matching your private internal package's name so the resolver pulls the attacker's version instead). This exploits the *dependency-selection* arrow: nothing about your build process is compromised, you just asked for the wrong thing, or your resolver did.

**2. Compromised maintainer / malicious package update.** The real, legitimate package you depend on gets a new version pushed by an account that's been phished, coerced, or has simply gone rogue (`event-stream`, `xz-utils`). This exploits the *trust-in-identity* arrow — you correctly identified the package, but the human or account behind it is no longer trustworthy, and nothing about the package name or signature changed to tell you that.

**3. Build-server compromise.** The attacker doesn't touch your dependencies or your source code at all — they compromise the CI runner, the build pipeline's credentials, or a build-time script, and inject malicious code (or swap the output artifact) during the build itself (SolarWinds, Codecov). This exploits the *build-environment* arrow: your source code was clean, your dependencies were clean, and the artifact that shipped was still backdoored, because the thing doing the assembling was the thing that got popped.

**no-single-point-of-trust** applies to all three: you cannot rely on the registry alone (typosquats get published to real registries), you cannot rely on the lockfile alone (a lockfile faithfully pins a package that was malicious *before* you pinned it), and you cannot rely on the build server alone (it's a single machine with broad privileges and, historically, some of the weakest monitoring in the whole stack). The controls in this lesson map one-to-one onto these three classes, and the "Produce the artifact" note below states that mapping explicitly — because a pipeline that only does dependency scanning (catches typosquats, mostly misses build-server compromise) can look "done" while leaving the SolarWinds-shaped hole wide open.

This also reframes **structural-vs-compensating-controls** for the pipeline specifically. A lockfile with enforced, verified installs is *structural* — it makes it impossible, by construction, for the build to silently resolve a different package version than the one that was reviewed. Dependency scanning is *compensating* — it catches known-bad packages *after* they're already in your dependency tree, on a best-effort basis, dependent on someone else having already discovered and reported the badness. Both are necessary. Neither is sufficient alone, which is the same lesson as every layer before this one, applied one arrow earlier in the chain than most teams think to look.

## The workflow

**Step 1 — Pin every dependency, and enforce that the pin is actually honored.** A lockfile (`package-lock.json`, `poetry.lock`, `Gemfile.lock`, `go.sum`) records exact versions and integrity hashes. That's necessary but not sufficient — the build must be configured to *fail* rather than silently drift if the lockfile and the manifest disagree, or if a fresh install would resolve something different. `npm install` will happily update the lockfile to satisfy a range; `npm ci` refuses to run unless the lockfile and `package.json` already agree, and installs exactly what's pinned, byte for byte.

**Step 2 — Scan the dependency tree for known-bad and known-vulnerable packages, on every change.** This is a compensating control layered on top of pinning — it catches the case where something you already pinned turns out to be malicious or vulnerable *after the fact* (a CVE gets disclosed, a package gets flagged for takeover). Run it in CI as a required check, not a dashboard nobody opens.

**Step 3 — Harden the build environment itself.** Ephemeral, single-use runners (not long-lived build boxes with accumulated state and credentials). Least-privilege CI tokens scoped to exactly what the job needs, not a god-mode credential shared across every workflow. Every third-party CI action pinned to a full commit SHA, never a mutable tag — a tag like `@v4` can be repointed by whoever controls that repository, silently changing what runs in your pipeline with no diff for you to review.

**Step 4 — Generate a Software Bill of Materials (SBOM) and sign the artifact.** An SBOM is the itemized ingredient list — every direct and transitive dependency that went into this specific build. Signing (via Sigstore/cosign, or a private key pair) and provenance attestation (SLSA-style: "this artifact was built by this pipeline, from this commit, using these inputs") turn "trust the registry" into "verify the proof," which is the structural fix for build-server-swap attacks.

**Step 5 — Verify the signature and provenance at deploy time, not just at build time.** Signing something you never check is theater. The deploy step (or an admission controller in Kubernetes) should refuse to run an artifact that isn't signed by the expected identity, closing the loop.

## Produce the artifact

Two files: a Dependabot config for continuous dependency scanning, and a GitHub Actions workflow that enforces lockfile-pinned installs, runs a vulnerability/typosquat-adjacent audit, builds a container image from a digest-pinned base, generates an SBOM, and signs the artifact with build provenance.

```yaml
# .github/dependabot.yml
# Continuous dependency scanning + update PRs — the compensating control
# that catches known-bad packages *after* they're already pinned.
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "daily"
    open-pull-requests-limit: 10
    # Security updates get their own, tighter-scoped PRs so they're
    # never blocked behind unrelated version-bump review backlog.
    groups:
      security-patches:
        applies-to: security-updates
        patterns: ["*"]

  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "daily"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    # Yes, your CI actions are dependencies too — an unpinned or
    # outdated action is exactly the "build-server compromise" arrow.
```

```yaml
# .github/workflows/build-and-sign.yml
name: build-and-sign

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  id-token: write      # required for keyless Sigstore signing
  packages: write
  attestations: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      # Pin third-party actions to a full commit SHA, not a mutable tag.
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2

      - uses: actions/setup-node@1a4442cacd436585916779262731d5b162bc6ec # v4.1.0
        with:
          node-version: "20"

      # npm ci refuses to run if package.json and package-lock.json
      # disagree, and installs exactly what's pinned — no silent drift.
      - name: Install (lockfile-pinned, no drift allowed)
        run: npm ci

      # Known-vulnerability scan against the resolved dependency tree.
      # This is a required, blocking check — not advisory.
      - name: Dependency vulnerability scan
        run: npm audit --audit-level=high

      # Broader OSV-format scan that also flags suspicious/typosquat-
      # adjacent package metadata that npm audit's CVE feed misses.
      - uses: google/osv-scanner-action@0c33165ba5c6a2f981d1f52ecc3af62eecaf4a9c # v1.9.2
        with:
          scan-args: "--lockfile=./package-lock.json"

  build-sign-attest:
    needs: scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@c47758b77c9736f4b2ef4073d4f74a1b96e2e8ee # v3.7.1

      # Build from a base image pinned by digest, not tag — "node:20-slim"
      # can silently point at different bytes tomorrow; the digest can't.
      - name: Build image
        run: |
          docker buildx build \
            --build-arg BASE_IMAGE=node@sha256:8f4c1e9c... \
            -t registry.example.com/app:${{ github.sha }} \
            --load .

      # SBOM: the itemized ingredient list for this exact build.
      - name: Generate SBOM
        uses: anchore/sbom-action@78fc58e266e87a38d4194b2137a3d4e9bcaf7c05 # v0.17.9
        with:
          image: registry.example.com/app:${{ github.sha }}
          format: spdx-json
          output-file: sbom.spdx.json

      - name: Push image
        run: docker push registry.example.com/app:${{ github.sha }}

      # Keyless signing (Sigstore/cosign) — ties the signature to this
      # workflow's OIDC identity, no long-lived private key to leak.
      - uses: sigstore/cosign-installer@d7d6bc7722e3daa8354c50bcb52f4837da5e9b6a # v3.7.0

      - name: Sign image (keyless)
        run: cosign sign --yes registry.example.com/app:${{ github.sha }}

      # Build provenance attestation (SLSA-style): a signed statement
      # of "this artifact came from this commit, built by this workflow,
      # from these inputs" — the thing a consumer verifies before running it.
      - uses: actions/attest-build-provenance@1c608d11d69870c2092266b3f9a6f3abbf17002c # v2.1.0
        with:
          subject-name: registry.example.com/app
          subject-digest: ${{ steps.build.outputs.digest }}
```

**The written note (the artifact's second half).** Each control defeats a specific attack class — none of them defeats all three, which is exactly why the pipeline needs all of them at once (**no-single-point-of-trust**, applied to the build chain):

| Control | Attack class defeated | What it does NOT defeat |
|---|---|---|
| Lockfile + `npm ci` (enforced, no drift) | Nothing on its own defeats an attack — but it makes the *set of packages that will be installed* an exact, reviewable, diffable fact, which every other control depends on | A malicious version that was already pinned *before* anyone noticed it was malicious — pinning locks in whatever was true at pin time, good or bad |
| Dependency/OSV scanning (Dependabot, `npm audit`, osv-scanner) | **Typosquatting** and known-CVE packages — catches suspicious names, known-malicious package IDs, and disclosed vulnerabilities | Zero-day supply-chain compromises not yet reported to any feed, and anything in the build environment itself — scanning only looks at declared dependencies |
| Pinned CI actions (full SHA, not tag) + least-privilege CI tokens + ephemeral runners | **Build-server compromise** — removes the "a maintainer of some action I depend on pushed something new to a tag I trust" attack path, and limits blast radius if a runner is popped anyway | A compromise of the SHA-pinned commit's *content itself* before you pinned it, or a compromise of the package registry/mirror serving that SHA |
| SBOM generation | Nothing directly — it's a detection/response enabler, not a preventive control. Lets you answer "are we affected by [newly-disclosed malicious package X]" in minutes instead of days when the next `event-stream` happens | Doesn't stop anything from getting into the build in the first place |
| Image/artifact signing + provenance attestation (Sigstore/cosign + SLSA attestation) | **Build-server / registry compromise** and **compromised maintainer at the distribution step** — an attacker who compromises the registry and swaps the image can't produce a valid signature/attestation without also compromising the signing identity itself | A compromise *upstream* of signing — if the build environment itself was already compromised when it signed, the signature is valid and worthless; signing proves *what* built it, not that *what built it* was trustworthy |

The blunt summary: pinning and enforcement are structural (they remove ambiguity about what's installed), scanning is compensating (it catches known-bad after the fact, on someone else's timeline), and signing/provenance is the structural fix specifically for the "the artifact isn't what the source claims it is" gap — which is the gap that made SolarWinds and Codecov possible even though, in both cases, the *source code repositories themselves* were never touched.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **The Floating Tag** | A third-party GitHub Action pinned as `@v4` silently starts running different code next month, with no diff in your repo to review | Tags are mutable pointers, not content hashes — pinning to a tag is pinning to whoever currently controls that tag, not to any specific code |
| **`npm install` in CI** | Lockfile says one thing, CI resolves and installs something slightly different because a semver range was satisfiable by a newer (possibly compromised) version | `npm install` will update the lockfile to satisfy ranges instead of failing on mismatch; only `npm ci` (or the ecosystem equivalent) refuses to drift |
| **Curl-Pipe-Bash in the Build** | A Dockerfile or CI step runs `curl https://get.example.com/install.sh \| bash` with no hash check, no pin, nothing | Convenient, common in "getting started" docs, and completely unauditable — the script's content can change on the vendor's server between the day you wrote the step and the day it runs |
| **The God-Mode CI Token** | A single CI credential can deploy to prod, read every secret, and push to every registry — used for a job that only needed to run unit tests | Provisioning one broad token is faster than scoping ten narrow ones, until a single compromised job (or a malicious PR from a fork) has the keys to everything |
| **Fork PR With Secrets (`pull_request_target` misuse)** | A workflow triggered by `pull_request_target` checks out and runs code from an untrusted fork PR while still carrying the repo's real secrets | `pull_request_target` runs with the base repo's permissions/secrets by design (useful for some workflows), but combining it with checking out and executing the *PR's* code hands secrets straight to whoever opened the PR |
| **Auto-Merge on Green** | A Dependabot version-bump PR auto-merges because CI passed, shipping a compromised transitive dependency straight to production with zero human eyes on the diff | "CI passed" (tests, lint) was never designed to detect a maintainer-compromise attack — auto-merge treats a compensating control's silence as proof of safety |
| **Signed, But Signed By What** | An artifact has a valid signature, so it's treated as trustworthy — but the signing step ran inside the same compromised build environment that injected the backdoor | Signing proves *what produced the artifact claims to be the pipeline you expect* — it doesn't independently verify the pipeline's own integrity; if the build environment is compromised, it signs the malicious output just as happily as clean output |
| **The SBOM Nobody Reads** | An SBOM gets generated and archived every build, and when a critical package is disclosed as compromised, nobody has a process to grep every SBOM and find out which running services are affected | SBOM generation was treated as a compliance checkbox instead of an incident-response tool — the artifact exists but there's no workflow that uses it under pressure |
| **Typosquat by One Character** | `npm install` pulls `electorn` instead of `electron` because of a fat-fingered install command in a script or Dockerfile that nobody reviewed closely | Package names are just strings; nothing in the registry or the install tooling flags "this is one edit-distance away from a much more popular package" by default |

## Terms used

- **supply-chain-and-pipeline-integrity** — treating CI/CD, dependencies, and build artifacts as attack surface, not a trusted black box. The core concept of this lesson: the build chain has its own trust boundaries, its own layers, and needs its own defense-in-depth independent of how well the application itself is defended.
- **trust-boundary** — reused from L03/L04, applied one step earlier: the build step is the point where reviewable source text becomes a running artifact with production privileges, and that transformation must be re-verified (signed, attested) rather than assumed safe because the source was clean.
- **no-single-point-of-trust** — no one control (pinning, scanning, or signing) defeats all three supply-chain attack classes; each defeats a different one, and all three have to run together, same as the perimeter/API-boundary/app-logic layering in L03–L05.
- **structural-vs-compensating-controls** — lockfile pinning + enforced installs are structural (they make drift impossible by construction); dependency scanning is compensating (it catches known-bad after the fact, dependent on external disclosure); signing/provenance is structural specifically against artifact-swap at the build or registry step.
- **boundary-enforcement-at-every-hop** — the pipeline itself is a sequence of hops (checkout → install → build → package → sign → deploy), and each hop is a place a check can be skipped; a pipeline that verifies the lockfile but never verifies the signature at deploy time has enforced the boundary at one hop and left the last one open.
- **blast-radius-and-network-segmentation** (previewed, full treatment in L07) — least-privilege CI tokens and ephemeral, isolated runners exist so that a single compromised build job can't reach every secret and every deploy target the org has; the same containment logic as network segmentation, applied to build infrastructure.
- **assume-breach-and-observability** (previewed, full treatment in L09) — an SBOM and build provenance log are only useful as detection tools if something actually watches them; the pipeline needs the same "assume a layer fails silently, make that failure visible" posture as every other layer in this guide.

## Going deeper

- **Sibling lessons**: [L01 — One Control, One Breach](./L01-one-control-one-breach.md) for why a green CI pipeline and a passing security scan are each, individually, exactly the kind of single control this whole guide warns against. [L03 — The Perimeter](./L03-the-perimeter-tls-edge.md) and [L04 — The API Boundary](./L04-the-api-boundary.md) for the trust-boundary and boundary-enforcement-at-every-hop concepts this lesson applies one step earlier in the lifecycle — to the pipeline that produces the app, not just the app itself. [L07 — Infra and the Network](./L07-infra-network-blast-radius.md) for the segmentation and least-privilege logic that CI runner isolation and scoped tokens are a direct application of. [L09 — Assume Breach](./L09-assume-breach-observability.md) for what has to happen after this lesson's SBOM and provenance data exist — someone/something has to actually watch it. [L10 — The Architect](./L10-architect-budgeting-layers-by-risk.md) for deciding how much of this a given pipeline earns: a public-facing payments service's build chain and an internal admin tool's build chain do not warrant the same signing/attestation investment.
- **Corpus guides**: `../cicd-pipelines/_index.md` and `../github-actions/_index.md` for the platform mechanics behind the workflow above. `../secrets-management/_index.md` for scoping and rotating the CI credentials this lesson insists on least-privileging. `../docker/_index.md` and `../kubernetes/_index.md` for digest-pinning base images and, on the deploy side, admission controllers that can refuse to run unsigned images. `../terraform/_index.md` for treating pipeline and registry configuration itself as reviewed, versioned infrastructure rather than a set of clicks in a CI dashboard. `../threat-modeling/_index.md` for working through which of the three attack classes (typosquat, compromised maintainer, build-server compromise) matters most for a *specific* system before deciding how much of this lesson to implement.
