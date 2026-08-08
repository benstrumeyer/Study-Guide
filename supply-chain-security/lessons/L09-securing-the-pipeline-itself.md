# Lesson 9 — Securing the Pipeline Itself

> **The highest-value target isn't your code**: it's the machine that builds, signs, and ships it — and most teams leave it wide open.

**Tier:** Expert  ·  **Lesson handle:** A pipeline tamper-point audit table (source → build → distribution), with the control that closes each point and two hardening changes implemented, before/after threat picture included.

---

## Intuition

Imagine a car factory. Raw steel arrives at the loading dock, travels through stamping and welding and paint and assembly, and exits as a finished vehicle into a shipping lot where carriers pick it up and deliver it to dealers.

Every lesson up to this point has been about inspecting the steel before it arrives — making sure the supplier didn't send you contaminated sheet metal (the dependency audit), verifying the supplier's certification is real (provenance and signing), knowing exactly which coil of steel went into which car (SBOM). Solid, necessary work.

But now ask: what if someone tampered with the assembly line itself?

They could swap a component at the loading dock before the steel ever reaches your station — a malicious commit slipping through an unreviewed branch, or a dependency install script that runs the moment a package is fetched. They could walk onto the factory floor and reprogram a welding robot — a compromised CI runner that injects a step between your legitimate build stages. Or they could swap a finished car in the shipping lot before the carrier picks it up — an artifact replaced after your build verified it clean.

The assembly line is your CI/CD pipeline. The factory floor is your build environment. The workers and robots are your actions, scripts, and runners. For the first eight rungs of this ladder you assumed — had to assume — that the factory itself was honest. This rung stops making that assumption.

Once you stop assuming the pipeline is trustworthy, you start asking a different set of questions: Who can push to this pipeline's definition? What does each step execute, and where did that code come from? What secrets can any given job see? Can a build step phone home? What happens after the artifact leaves the build machine? These questions have concrete, answerable, actionable forms — and answering them is what separates a team that discovered a compromise in their SBOM from a team that discovered it in a breach notification.

---

## What's actually happening

### The SLSA-style threat model: source → build → distribution

SLSA (Supply-chain Levels for Software Artifacts) gives a name to a threat model that experienced security engineers had been working through informally for years. The core insight is that a software artifact passes through three distinct phases — source, build, and distribution — and at each phase, an attacker can tamper with it in ways that the next phase inherits without knowing.

**Source** is everything that feeds the build: your own code, the pipeline definition itself (the YAML or Groovy or HCL describing what the build does), and the dependencies your code declares. Tamper points at source include a malicious commit merged through a bypassed review process, a branch protection rule that has an exception for a compromised account, a dependency update that looks routine but carries a payload, or — critically — a change to the pipeline definition file itself. That last one is frequently overlooked: a CI configuration file in your repo is code, and it executes with whatever privileges the runner was given. A pull request that adds a single line to a workflow file is a pull request that proposes to execute arbitrary code inside your build environment.

**Build** is the phase most people picture when they think "CI." The runner checks out your source, fetches dependencies, runs tests, compiles, packages. Tamper points at build are numerous and interesting. A compromised runner that has persistent state from a previous job can leak secrets to the current one, or modify the filesystem between steps in ways your build doesn't detect. A pipeline action or container image referenced by a mutable tag (like `ubuntu:latest` or `actions/checkout@v4`) can be silently swapped — the tag now points to different code than it did yesterday. A dependency install during the build executes lifecycle scripts in your build environment, where your secrets are in scope. An injected environment variable or intercepted network request can alter a build step's behavior without touching a single line of your source. And if untrusted code from a public fork is checked out and executed in the same job context that has access to repository secrets, the entire "run only trusted code with secrets" invariant collapses.

**Distribution** is what happens after the artifact is built and before a consumer installs or deploys it. Tamper points here are less about the build system and more about the artifact store: a registry that doesn't enforce immutability on tags, an artifact bucket where access control is broad, a release pipeline that copies artifacts through intermediate storage without re-verifying integrity. This is where a signed artifact provides the most visible value — an artifact whose signature was generated at build time will fail verification if anything was swapped afterward — but the signature only helps if someone is checking it at install or deploy time.

The value of naming these three phases explicitly is that it forces you to think about handoffs. The transition from source to build is a handoff: the runner fetches source from somewhere, and "somewhere" is a trust boundary. The transition from build to distribution is a handoff: the artifact leaves the build machine and enters a registry, and that transition is also a trust boundary. Hardening means hardening the handoffs, not just the steady-state operations inside each phase.

```mermaid
flowchart TD
    S["Source<br/>(code, pipeline definition, deps)"] -->|"checkout"| B["Build<br/>(runner executes pipeline)"]
    B -->|"publish"| D["Distribution<br/>(registry, artifact store)"]
    D -->|"pull / deploy"| C["Consumer"]

    S -.->|"tamper: malicious commit,<br/>unreviewed workflow change"| S
    B -.->|"tamper: unpinned action,<br/>compromised runner,<br/>install script"| B
    D -.->|"tamper: mutable tag,<br/>overwritten artifact"| D
```
*Each handoff between source, build, and distribution is a trust boundary an attacker can tamper at.*

### Hardening the building blocks: digest pinning for pipeline components

In rung 4 you learned to pin your application dependencies to exact versions. The same logic applies — with even greater force — to the pipeline's own building blocks.

When your workflow file references a GitHub Action by a mutable tag (`uses: actions/checkout@v4`), you are making a runtime dependency on whatever code that tag currently points to. Tags can be moved. The maintainer of that action could be compromised, push new code, and move the tag forward; your next build runs the new code without any change to your workflow file. You would not see it in a diff. You would not be alerted. The action could exfiltrate your secrets, modify your build output, or inject code into your artifact, and the only signal would be a slightly longer build log.

The fix is digest pinning: reference the action by its immutable commit SHA or image digest rather than a mutable tag. The reference `uses: actions/checkout@abc123def456...` (a full commit hash) cannot be moved. If the action maintainer is compromised and pushes new code, the tag moves but your pinned SHA does not — your build continues to run the version you audited and trusted. When you want to update, you do so deliberately, review the diff, and update the SHA.

The same logic applies to container base images. A workflow step that runs `FROM node:20` or `image: python:3.12-slim` is running whatever the registry currently serves for that tag, which can change. Pinning to the image digest (`FROM node@sha256:...`) makes the build deterministic and tamper-resistant at the base-image level.

Digest pinning for pipeline components is one of the highest-leverage hardening changes available because it closes a tamper point that most teams haven't thought about. Your application dependencies might be perfectly locked; your pipeline actions might be running arbitrary updated code on the same runner where those locked dependencies live.

### Least privilege and short-lived credentials

When a CI job runs, it typically has access to credentials — tokens to push to the artifact registry, deploy keys to push to a staging environment, API keys for cloud resources, the repository's own GITHUB_TOKEN. The question is: which credentials does each job actually need, and how long do those credentials live?

The principle of least privilege applied to CI means each job gets exactly the access required to perform its defined task and no more. A job that runs tests needs to read source code. It does not need write access to the registry, deploy permissions to production, or read access to secrets used by the release job. A job that builds and pushes an image needs write access to the registry. It does not need deploy credentials.

When credentials are scoped broadly and live long, a compromise of any one job becomes a compromise of everything that credential can reach. When credentials are scoped narrowly and expire quickly, the blast radius of a compromise is bounded by what that specific job was allowed to do during its short window.

Short-lived credentials come from identity-based issuance rather than stored static secrets. Rung 8 introduced OIDC-based keyless signing; the same mechanism — a CI job presents its OIDC identity token, a cloud provider or registry verifies it and issues a short-lived access token scoped to a specific operation — applies broadly to cloud access. A job that needs to push to a cloud artifact registry can authenticate via OIDC and receive a token that expires within the job's lifetime. There is no stored static API key in your repository's secrets store. There is nothing to rotate, nothing to leak through a mis-scoped secret, and nothing that outlives the job.

For secrets that cannot yet be replaced with OIDC — a third-party API key, a deployment credential — the discipline is: scope the secret to the minimum necessary access, reference it only in the jobs that need it, and never let it be printed to logs.

### Ephemeral isolated runners

A persistent runner is a machine (real or virtual) that runs multiple jobs over its lifetime. Between jobs, it retains state: files left in a workspace directory, environment variables not fully cleared, processes running in the background, cached credentials. A job that runs on a persistent runner inherits the residue of every previous job that ran on the same machine.

The attack scenario is straightforward: a malicious build step — whether injected through a compromised action, a dependency install script, or a tampered workflow — writes something to the persistent runner's state. The next job that runs on that runner, possibly from a different repository or a different branch, picks up that state. If that subsequent job has secrets in scope, those secrets are now exposed.

Ephemeral runners solve this by destroying and rebuilding the runner environment for each job. A fresh virtual machine (or container) is created, the job runs, and the environment is destroyed — full stop. Nothing persists between jobs. There is no residue to exploit.

The isolation dimension is equally important: each job runs in an environment that cannot see the memory, filesystem, or network state of any other concurrently running job. This matters most when you are running jobs for multiple repositories or multiple branches on the same infrastructure.

The tradeoff is cost and startup time. Ephemeral runners are slower to start and more expensive per job than a pool of persistent runners. This is a real tradeoff, not a hypothetical one. The right answer is not "always ephemeral everywhere" but "ephemeral for any job that has access to secrets or produces artifacts that will be signed or deployed." Test jobs that run on isolated branches without secrets can afford more risk; release jobs that push to production cannot.

### Lock down lifecycle scripts

Rung 5 covered the lifecycle script attack surface in the context of a hostile package arriving at a developer machine. The same surface exists inside CI — and it is often more dangerous there, because the CI environment has credentials in scope that a developer machine might not.

When your build runs `npm install` (or the equivalent in any ecosystem that supports install-time scripts), it executes the `postinstall` scripts of every package in the tree. Those scripts run with the same permissions as the CI job. They can read environment variables, write to disk, make network requests. A package that slips a malicious `postinstall` into a CI build has everything it needs to exfiltrate secrets.

The practical hardening steps: use a strict install command that respects the lockfile and does not fetch unexpected packages (`npm ci` in npm, `pip install --require-hashes` with a locked requirements file in Python). Disable lifecycle scripts where the ecosystem allows it — npm supports `--ignore-scripts` for cases where no package in your tree actually needs a postinstall. Run the install step in a container or job that has access only to the secrets it needs, not to the full set of deploy credentials. Treat the install step as a trust boundary, not a transparent preamble to the real build.

The broader point is that a build job is a sequence of code-execution events, not all of which are visible in your workflow file. Fetching dependencies, running tests, and invoking a build tool all involve executing code you did not write and may not have reviewed. The threat model needs to account for all of them.

### Egress control

Rung 6 named the phone-home as the primary mechanism of exfiltration: a malicious package makes an outbound network connection to an attacker-controlled endpoint, carrying secrets it found in the environment. Every control discussed in rung 6 — bounding the secrets exposed to a job, treating secrets as short-lived — reduces the value of a successful phone-home. Egress control tries to prevent the call from connecting at all.

A CI runner with unrestricted outbound internet access can reach any endpoint an attacker registers. A CI runner whose network egress is constrained to a known allowlist cannot. This is a strong control because it is largely decoupled from what the malicious code tries to do: it doesn't matter how clever the obfuscation is, how the payload was staged, or how many layers of indirection the exfiltration uses — if the runner cannot reach the attacker's endpoint, the call fails.

Implementing egress control for CI typically involves running jobs in a network environment where outbound traffic passes through a proxy or firewall. The allowlist needs to include your dependency registries, your artifact stores, your cloud provider's APIs, and not much else. Unknown outbound connections can be logged and alerted on even if they are not blocked, providing visibility without the operational friction of a hard block. A minimal allowlist config is nothing more than a short, named list:

```yaml
egress-policy:
  mode: allowlist
  allowed-endpoints:
    - registry.npmjs.org:443
    - github.com:443
    - api.internal-registry.example.com:443
```

The friction of implementing egress control is real and organization-specific. The allowlist management requires ongoing work as your build's legitimate network needs change. Some organizations start with logging-only and move to blocking over time as the allowlist stabilizes. The key is directional: movement from "unrestricted" toward "constrained" reduces the attack surface at every increment, even if a full strict allowlist is a future state rather than day-one reality.

Egress control and secret scoping are the two controls that most directly defeat the exfiltration scenario. If a malicious package runs in a build environment and finds nothing worth exfiltrating, or finds something worth stealing but cannot reach any external endpoint, the attack fails even if the malicious code executes. This is defense in depth working as intended.

### Generate provenance in-pipeline

Rung 8 covered the mechanics of signed provenance: what an attestation is, how keyless signing works, and how a verification gate at install or deploy time closes a loop that hashes alone cannot close. This rung is about where provenance generation fits in the pipeline and what it requires from the build environment.

Provenance is most trustworthy when it is generated as close to the build as possible by a component that is not the build itself. The ideal is a build platform that generates and signs attestations automatically, without requiring the build steps themselves to participate — the platform observes what happened and attests to it independently. When your platform doesn't offer this natively, the next best thing is a dedicated step at the end of the build that generates an attestation using the job's OIDC identity (as covered in rung 8), attaches it to the artifact, and pushes both to the registry together.

The provenance record captures: what source commit was built, what build system ran the build, when, with what inputs. It is the foundation for a consumer asking "did this artifact come from the build I expected, built the way I expected?" A signed SBOM attached to the same release artifact extends this to "and does its component inventory match what I should see for this build?"

Generating provenance in-pipeline also creates an observable audit trail. If a build is later found to have produced a tampered artifact, the provenance record will either not exist (suspicious), not verify (evidence of tampering), or will verify but will point to a source commit that contains the malicious change (traceability). None of these outcomes are comfortable, but all of them are dramatically better than "we don't know when the artifact was modified or by whom."

### Insider and self-hosted runner risk

The threat model so far has largely assumed an external attacker introducing malicious code through the supply chain or through a compromised upstream. The insider dimension is different: a team member with legitimate access to the pipeline definition, the runner configuration, or the secret store can make changes that are harder to detect because they originate from trusted identities.

The mitigations are structural rather than trust-based. Pipeline definition changes should require review from a second party, just like application code changes. Secret access should be scoped and auditable — who accessed what credential, when, and from which job. Build artifacts should carry provenance that an insider couldn't easily fabricate without leaving traces. Separation of duties between "can merge to main" and "can approve releases" adds a layer that a single compromised account cannot bypass.

Self-hosted runners are a specific version of this risk. A self-hosted runner is infrastructure you manage, not infrastructure managed by your CI provider. If that runner is persistent, shared across repositories, or accessible to a broader set of team members than your cloud-managed runners, it carries higher risk. The most dangerous combination is a self-hosted runner that processes pull requests from public forks: the fork's code runs on your infrastructure, in your network, on a machine that may have residual state from other jobs.

The standard mitigation for public-fork contributions is to run CI for untrusted PRs in an isolated environment with no access to repository secrets, and to require a trusted maintainer to approve the run before it proceeds on any environment that has secrets in scope. The practical form of this in most CI systems is a "fork PR" workflow mode that runs a limited subset of checks automatically (linting, unit tests without credentials) and gates the full build-and-deploy suite on explicit maintainer approval. This is not primarily a technological control — it is a policy enforced by workflow configuration.

### Ranking by leverage: the expert move

You will rarely harden everything at once. The expert move is to rank tamper points by leverage and fix the highest ones first.

Leverage has two components: how likely is exploitation of this tamper point (given your threat model, your exposure, the effort required), and how severe is a successful exploitation (what does an attacker gain). A tamper point that is easy to exploit and gives an attacker full secret access ranks higher than one that requires sustained access and produces only partial information.

A rough ranking for most teams, ordered from highest to lowest leverage:

1. **Untrusted PR code running with secrets in scope.** Exposure to public fork code with credentials is a near-certain exploit path for any determined attacker who can open a pull request. The fix is policy-level and relatively low friction to implement correctly.

2. **Unpinned pipeline actions and base images.** Easy to fix (digest pinning), closes a silent swap vector, and is fully under your control regardless of ecosystem.

3. **Broad or long-lived credentials.** Reduces blast radius for every other tamper point; OIDC-based issuance removes an entire class of stored-secret risk.

4. **Unrestricted egress.** Strong control against the exfiltration scenario; harder to implement cleanly but incrementally valuable.

5. **Persistent non-ephemeral runners for sensitive jobs.** Higher operational cost to fix but eliminates cross-job state leakage.

6. **Lifecycle scripts on install in the build environment.** Meaningful surface, but mitigated in part by a clean lockfile and the other controls above.

This ranking is not universal. A team running entirely on managed ephemeral runners has already solved item 5; a team with no public contributors has a lower exposure on item 1. The point is to apply the ranking exercise to your specific pipeline, not to adopt a generic priority list uncritically.

---

## The workflow (copy this)

**Goal:** Audit a real (or realistic) CI pipeline against the source → build → distribution threat model. Produce a tamper-point inventory, rank by leverage, implement the two highest-leverage changes, and write the before/after threat picture.

1. **Map your pipeline stages.** List every stage in your CI/CD pipeline from source checkout through artifact publication. For each stage, note: what code executes, where that code came from, what credentials are in scope, and what the stage writes out.

2. **Walk the three phases and identify tamper points.** For source: who can push to the pipeline definition file? Are branch protections enforced consistently, including for the workflow YAML? For build: are actions and base images pinned by digest or by mutable tag? Do install steps run lifecycle scripts with secrets in scope? Are runners ephemeral? Can build steps make arbitrary outbound connections? For distribution: can a published artifact be overwritten after signing? Is the artifact store access-controlled?

3. **For each tamper point, note the current control (or absence of one).** Be honest about partial controls — "we have branch protection but the team lead account is an exception" is a tamper point, not a closed one.

4. **Score each tamper point by leverage.** Likelihood (given your threat model): High / Medium / Low. Severity (what an attacker gains if exploitation succeeds): Critical / High / Medium / Low. Rank by combined score, tiebreaking toward ease of fix.

5. **Select the two highest-leverage items.** For each, write a specific implementation plan: what you will change, in which file or configuration, and what the after-state looks like. Be concrete — "pin all actions in `.github/workflows/` to commit SHAs" is actionable; "improve pipeline security" is not.

6. **Implement the first change.** Make the change, verify the build still passes, and document the before/after threat picture for that tamper point: what was possible before, what is prevented after, and what the residual risk is.

7. **Implement the second change.** Same documentation discipline.

8. **Produce the artifact** (see below).

9. **Schedule a follow-up.** A tamper-point audit goes stale as the pipeline evolves. Put it in your threat model review cadence — at minimum, any significant change to the pipeline or credential architecture should re-run the relevant section of this audit.

---

## Produce the artifact

The artifact for this lesson is two parts: a tamper-point audit table, and a before/after threat picture for the two hardening changes you implemented.

```markdown
# Pipeline Tamper-Point Audit

**Pipeline:** [name and URL]
**Audit date:** [date]
**Auditor:** [you]

## Phase: Source

| Tamper Point | Current Control | Likelihood | Severity | Leverage Rank |
|---|---|---|---|---|
| Workflow YAML modified in PR without secondary review | Branch protection requires 1 reviewer, but owner accounts bypass | High | Critical | 1 |
| Malicious commit merged via compromised account | CODEOWNERS enforced; MFA required | Low | Critical | 3 |
| Dependency update carrying a payload | Renovate PRs gated on CI pass; no manual SBOM diff | Medium | High | 4 |

## Phase: Build

| Tamper Point | Current Control | Likelihood | Severity | Leverage Rank |
|---|---|---|---|---|
| Unpinned action tag swapped upstream | No pinning; uses @v3 style references | High | High | 2 |
| Lifecycle scripts executing with secrets in scope | npm ci used; --ignore-scripts not set | Medium | Critical | 1 |
| Untrusted fork PR code runs full build with secrets | No fork isolation; all PRs run same workflow | High | Critical | 1 |
| Persistent runner retains cross-job state | Self-hosted persistent runner shared across repos | Medium | High | 3 |
| Unrestricted egress from build runner | No egress control | High | High | 2 |

## Phase: Distribution

| Tamper Point | Current Control | Likelihood | Severity | Leverage Rank |
|---|---|---|---|---|
| Artifact overwritten in registry after build | Registry allows tag overwrite | Medium | High | 2 |
| No provenance attached; no verification gate | No signing or attestation in pipeline | High | High | 1 |

---

## Implemented Hardening Changes

### Change 1: Digest-pin all GitHub Actions

**Before:**
- All workflow files referenced actions by mutable version tags (e.g., `actions/checkout@v4`)
- A tag move on any referenced action would silently change the code executing in every future build
- No diff would appear in our repository; no alert would fire

**After:**
- All `uses:` references in `.github/workflows/` updated to full commit SHAs
- Tag aliases (e.g., `@v4`) added as inline comments for human readability
- Dependabot or equivalent configured to open PRs for action SHA updates with visible diffs

**Residual risk:**
- The actions themselves still run in our build environment with the permissions of the workflow job
- We are trusting the commit at the pinned SHA; if that commit was itself compromised before we pinned, we inherit the compromise
- Ongoing: SHAs need to be updated deliberately; a stale SHA may pin to a version with a known vulnerability

---

### Change 2: Isolate fork PRs from secrets

**Before:**
- All pull requests, including those from public forks, ran the full build workflow
- The full build workflow had REGISTRY_TOKEN and DEPLOY_KEY available as environment variables
- Any contributor could open a PR adding a line to a test file that printed environment variables to the build log

**After:**
- Fork PRs trigger a restricted workflow that runs linting and unit tests only, with no secrets in scope
- The full build workflow (with credentials) is triggered only on pushes to branches in the main repository, or on explicit maintainer approval via a workflow_run or environment approval gate
- The approval gate creates an audit log entry: who approved, when, for which commit

**Residual risk:**
- A maintainer with approval access is still a trust boundary; approval process doesn't verify the PR content
- The restricted workflow for forks still executes untrusted code; it just does so without credentials in scope
- A sophisticated attacker could attempt to exfiltrate information through timing side-channels or public CI logs
```

---

## Pitfalls

**Pitfall 1: Pinning application dependencies but not pipeline building blocks**
The tell: your `package-lock.json` is locked, but your workflow files say `uses: actions/setup-node@v4` and your base image says `FROM node:20`. You have locked the passengers but left the airplane's autopilot on automatic update.
Fix: Treat every external reference in your workflow files and Dockerfiles with the same scrutiny as an application dependency. Pin by SHA or digest. Use a tool that opens update PRs when you want to advance the pin.

**Pitfall 2: Standing broad credentials in CI secrets**
The tell: your repository has a `CLOUD_ADMIN_KEY` secret available to every job, set once and rotated annually at best. Any compromised build step has admin access for the duration of the key's lifetime.
Fix: Scope credentials to the minimum access required for the specific job that needs them. Where the platform supports it, replace long-lived static keys with OIDC-based short-lived tokens. Audit which jobs actually reference which secrets.

**Pitfall 3: Reusing persistent runners for sensitive jobs**
The tell: your self-hosted runner pool is "three beefy VMs that we restart monthly." Multiple repositories run on the same runner. A test job and a release job share an environment.
Fix: Use ephemeral runners for any job that has access to credentials or produces signed/deployed artifacts. Cloud-managed ephemeral runner pools are available from most CI providers and eliminate the residue problem entirely. For self-hosted runners where ephemerality isn't feasible, isolate sensitive jobs to a dedicated runner pool that runs only those jobs.

**Pitfall 4: Unrestricted egress treated as a convenience, not a risk**
The tell: build jobs can reach any IP on port 443. The reasoning is "we need to pull packages and reach cloud APIs." This is true but does not require the full internet.
Fix: Start with logging rather than blocking if blocking is too operationally heavy. Identify the legitimate outbound destinations your builds require and build the allowlist incrementally. Moving from "unrestricted" to "logged" to "allowlisted" is a progression, and each step is more secure than the last.

**Pitfall 5: Running untrusted PR code with secrets in scope**
The tell: your CI runs the same workflow for pull requests from forks as for pushes to main. You've never thought about it because "we don't have public contributors." Until you do, or until someone creates a fork.
Fix: Create a separate, secrets-free workflow for PR triggers that covers the fast-feedback checks (lint, unit tests). Gate anything that needs credentials on a trigger that only fires for trusted code: push to a protected branch, or explicit maintainer approval.

**Pitfall 6: Treating self-hosted runners as inherently safer than cloud runners**
The tell: "we use self-hosted runners so we control the environment" — stated as a security advantage without further analysis. Self-hosted runners are under your control, but they also carry risks that managed runners don't: persistent state, network access to internal resources, and broader team access to the runner configuration.
Fix: Apply the same threat model to self-hosted runners as to any other build infrastructure. Treat persistence, network access, and access control as explicit design decisions with explicit justifications, not defaults.

---

## Terms used

- **SLSA (Supply-chain Levels for Software Artifacts):** A framework for describing the integrity of a software artifact in terms of the trustworthiness of the source, build, and distribution phases that produced it.
- **Source / build / distribution model:** The three-phase decomposition of how software is produced: source (code and pipeline definition), build (the environment and process that produces the artifact), and distribution (how the artifact reaches consumers).
- **Tamper point:** A specific location in the source → build → distribution chain where an attacker could introduce a modification that propagates into the final artifact.
- **Digest pinning:** Referencing an artifact (container image, action, package) by its immutable cryptographic digest rather than a mutable tag, so that a tag move cannot silently change what is fetched.
- **Least privilege:** The principle that every component and credential should have exactly the access required for its defined function, and no more.
- **Short-lived credential:** A token or key that expires within a narrow window (minutes to hours) rather than persisting indefinitely, limiting the window of usability if stolen.
- **OIDC identity:** An identity assertion issued by an OpenID Connect provider (such as a CI platform) that can be exchanged for short-lived access tokens at cloud providers or registries without storing long-lived static keys.
- **Ephemeral runner:** A CI runner environment that is created fresh for each job and destroyed on completion, eliminating cross-job state and residue.
- **Self-hosted runner:** A CI runner operated on infrastructure you manage rather than infrastructure provided by your CI platform; carries unique risks around persistence, network access, and access control.
- **Lifecycle script (postinstall):** Code that a package manager executes automatically during dependency installation; a vector for install-time attacks when run in a build environment with credentials in scope.
- **Network egress:** Outbound network traffic from a build environment; constraining it limits an attacker's ability to phone home with exfiltrated secrets.
- **Phone-home / exfiltration:** An action taken by malicious code to send sensitive data (environment variables, credentials, source code) to an attacker-controlled external endpoint.
- **CI/CD pipeline:** The automated system that fetches source, builds artifacts, runs tests, and publishes or deploys the results.
- **Provenance:** A signed record of the origin and build circumstances of an artifact: what source commit was built, on what platform, when, and with what inputs.
- **Attestation:** A signed document making a claim about an artifact — that it was built from a specific commit, that it passes a specific policy, that it contains a specific SBOM.
- **Blast radius:** The scope of damage achievable if a given credential, runner, or build step is compromised.
- **Insider risk:** The threat posed by someone with legitimate access to a system using that access in unauthorized ways.
- **Trust model:** The explicit set of assumptions about what entities are trusted, to what degree, and under what conditions — the foundation that a security posture is built on.
- **Admission gate / fail closed:** A verification step that blocks progression (to the next build stage, or to deployment) if verification fails; defaults to blocking rather than allowing on error.
- **Friction vs assurance:** The tradeoff between the operational cost of a security control (time, complexity, manual steps) and the assurance it provides; the expert task is calibrating this tradeoff per control rather than applying uniform friction.

---

## Going deeper

**Read:**
- The SLSA specification (slsa.dev) is the authoritative source for the three-phase threat model this lesson works through. Reading the threat model section gives you the vocabulary to discuss pipeline security with other engineers and auditors in a shared frame.
- The OpenSSF Scorecard project evaluates open-source repositories against a set of supply-chain security checks, including several that map directly to the hardening practices in this lesson. Reading its checks gives you a concrete external benchmark.
- Your CI platform's documentation on OIDC integration and permission scoping is the practical implementation reference. GitHub Actions, GitLab CI, and CircleCI each have their own OIDC token documentation; the concepts transfer, the syntax differs.

**Practice:**
- Audit one real pipeline you own against the tamper-point table structure in this lesson's artifact. Don't start with the most critical pipeline — start with one where you can afford to make changes quickly and learn the shape of the exercise before applying it to production.
- Implement digest pinning for actions in one workflow file and verify that the build still passes. Then configure Dependabot or Renovate to watch those SHAs and open update PRs. This two-step gives you hardening plus a sustainable maintenance path.
- If your platform supports it, convert one static credential to OIDC issuance. The operational process of doing this once makes all subsequent conversions much faster.

**Bridge to Rung 10:**
Rung 9 hardens a single pipeline against its specific tamper points. Rung 10 asks: how do you make these practices consistent across every pipeline in an organization? The move from individual pipeline hardening to organization-scale enforcement introduces new problems: how do you detect when a new pipeline is created without the controls you've established? How do you enforce a standard without becoming a bottleneck? How do you build a trust model with verification as an admission gate rather than a recommendation? How do you rehearse a compromise runbook before you need it? Rung 10 is the architect's view: designing supply-chain security as a system with observable guarantees, not a checklist that teams try to follow.
