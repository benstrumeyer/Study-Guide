# Lesson 6: Secrets and Gates — Controlling What Flows Through

> **The pipeline is one of the most privileged actors you own**: it can read your source, write to your artifact registry, and deploy to production — and it does all of this automatically, without a human watching every move.

**Tier:** Intermediate  ·  **Lesson handle:** For one pipeline, route a required secret in from a secret store (not the repo), confirm it is masked in logs and scoped to least privilege, then place one automated quality gate and one manual approval gate — with a sentence each on what each blocks and why a human is or isn't in the loop.

---

## Intuition

Imagine the building that houses your production infrastructure has a single master key that opens the server room, the backup vault, the network closet, and the front door. This key is enormously powerful. No reasonable security team would tape a copy of it to the front desk. No contractor brought in for a one-day job would receive it. You would not leave it sitting in a filing cabinet that anyone with a GitHub account can read. And you certainly would not stamp a copy of that key onto every box of equipment that leaves the warehouse, so it travels with every shipment to every customer.

That is precisely what happens when credentials are committed to source code, or baked into a Docker image, or left sitting in a build log for anyone with read access to browse. The pipeline is the front desk — it is the most automated, most trusted, most far-reaching thing in your system. Treat its credentials accordingly.

The second half of this lesson is about gates. A gate is a checkpoint the pipeline must clear before it proceeds. Think of a series of locked doors inside that same building. The first door requires a badge swipe: fast, mechanical, no human judgment involved — the sensor either sees a valid badge or it doesn't. The second door, before the most sensitive room, requires a guard to look at your face and compare it to an approved list. You do not replace the badge-swipe door with a guard just because the second door uses one — the guard would be overwhelmed and slow, and most people who need to pass the first door are not threats. But you also do not replace the guard with a badge swipe just because the first door uses one, because the second room is where the real damage happens if someone sneaks through.

That is the design logic for gates: automated mechanical checks on every change, human judgment reserved for the moments that warrant it.

---

## What's Actually Happening

### The pipeline's surface area of privilege

A pipeline runner executes with credentials. It checks out your source repository (read access to all branches). It builds a container image and pushes it to a registry (write access). It runs tests that might talk to a test database (read/write access to that database). It deploys to staging (write access to staging infrastructure). On a merge to the main branch, it deploys to production (write access to production infrastructure).

Aggregated, that is a credential surface area larger than almost any single engineer on your team possesses. A senior engineer typically cannot deploy to production unilaterally — there is a review process, an approval chain, a second pair of eyes. The pipeline can, and does, on every green build.

This is not a flaw to be fixed by making pipelines less powerful. The whole point is that automation should be trusted to carry changes through. The design response is to treat pipeline credentials with the same respect — or more — than you treat human access credentials.

### Secrets must never be committed to source

Source control history is permanent and public-adjacent in a way that catches teams by surprise. Even if a repository is private today, it might be made public, forked, cloned, or audited. Even if you delete a file that contained a credential, the credential lives forever in the git history and will be retrieved by anyone who runs `git log -p`. Scanning tools routinely scan open-source repositories for committed secrets, and they scan them historically — a credential committed six months ago and "deleted" last week is still a live target.

The failure mode is not always carelessness. Developers commit credentials because it is the path of least resistance: the test needs a database URL, the build needs a signing key, the deployment needs a cloud provider token — the quickest way to make it work is to put the value in the config file and commit it. The discipline of keeping secrets out of source requires building a better path of least resistance, which is what a secret store provides.

### Secrets must never be baked into the artifact

Rung 4 established the principle of build once, promote many: you build the artifact once and promote that identical, immutable artifact through dev, staging, and production. This is a powerful guarantee — what you tested is provably what you ship. But it creates a trap: if you bake a credential into the artifact at build time, that credential is now in every environment simultaneously. The staging artifact contains the production database password. The artifact that gets pushed to a public container registry contains the API key for your payment processor.

Immutability amplifies the blast radius. The very property that makes artifacts trustworthy — that they do not change as they move — means a secret inside them moves with them and cannot be revoked by rotating it in one place.

The correct model is: the artifact contains code and static assets. Configuration, including secrets, is injected at runtime, from outside the artifact, for the specific environment the artifact is running in.

### Inject at runtime from a secret store

A secret store is a dedicated system whose job is to store credentials, control access to them, audit who retrieved them, and rotate them. The pipeline does not own the secrets; it is granted temporary, scoped permission to retrieve the specific secrets it needs for the specific job it is running.

At runtime, the runner contacts the secret store, authenticates (typically via a short-lived identity credential issued by the CI platform itself), retrieves the required secrets, and holds them in memory for the duration of the job. They are never written to disk, never checked into source, never baked into an image layer. When the job ends, the ephemeral credentials expire.

```mermaid
sequenceDiagram
    participant R as Pipeline Runner
    participant CI as CI Platform
    participant S as Secret Store

    R->>CI: Request short-lived identity credential
    CI-->>R: Issue identity token
    R->>S: Authenticate with identity token
    S-->>R: Return scoped secret, in memory
    Note over R: Held in memory only,<br/>never written to disk
    R->>R: Run job using secret
    Note over R,S: Credential expires when job ends
```

*The pipeline never holds a long-lived secret — it exchanges an identity token for one, on the spot, per job.*

The secret store provides several properties you cannot replicate by storing secrets elsewhere:

**Access control.** You can specify that the production deploy job can retrieve the production database credential, but the unit test job cannot — even though both run on the same pipeline.

**Audit log.** Every retrieval is logged. If a credential is ever compromised, you can answer the question "which jobs retrieved this credential, and when?"

**Rotation.** When you rotate a credential in the secret store, every future pipeline run gets the new value automatically, without a code change.

**Expiry.** Credentials can be given short time-to-live values, limiting the window of damage if they are somehow leaked.

### Leak vectors

Even when secrets are properly stored externally, they can escape into places you did not intend. The three most common vectors are logs, caches, and untrusted pull requests.

**Logs.** A secret that is injected as an environment variable can easily end up in a log line. The most common cause is a debug command — `printenv`, `env`, `echo $VARIABLE_NAME` — that a developer added to diagnose a failing step and then left in. Build platforms provide a masking feature: any string that matches a registered secret value is replaced with a placeholder (commonly `***`) in the log output. This should be enabled for every secret, without exception. But masking is a defense-in-depth measure, not a complete solution — it works by exact string match, and a secret that gets transformed (base64-encoded, for example) before being logged will slip through unmasked.

**Caches.** Rung 5 covered caching: storing a snapshot of expensive-to-rebuild artifacts so subsequent pipeline runs can skip rebuilding them. A cache is typically stored in a shared blob store keyed by a cache key. If a secret value ends up written to a file on disk during a job — even transiently — and that directory happens to be inside the cache path, the next cache save will sweep the secret into the shared store. The next cache restore, potentially running in a completely different job context, will unpack it. Cache storage typically has broader access controls than the secret store, and cached content persists far longer than a single job.

**Untrusted pull request runs.** Many CI platforms are configured to run the pipeline on pull requests opened by external contributors to a public repository, so that tests run before the code is reviewed. This is valuable. But it creates a privilege escalation path: an external contributor submits a pull request that modifies the pipeline definition to echo all environment variables, the CI system runs that pipeline with its full set of secrets, and the contributor now has those secrets in the public build log.

```mermaid
sequenceDiagram
    participant C as External Contributor
    participant CI as CI System
    participant L as Public Build Log

    C->>CI: Open PR modifying pipeline to echo env vars
    CI->>CI: Run pipeline with full secret set
    CI->>L: Echo environment variables
    C->>L: Read public build log
    Note over C,L: Secrets now exposed to the contributor
```

*Nothing here requires stolen credentials — the pipeline configuration itself is the attack surface.*

The defense is to differentiate between trusted runs (from maintainers, from branches in the base repository) and untrusted runs (from forks, from contributors without write access). Untrusted runs should not receive access to secrets. They can run with synthetic or read-only credentials that are safe to expose. Some platforms implement this automatically; others require explicit configuration.

### Why least privilege matters especially here

Least privilege is the security principle of granting the minimum access required to perform the job and no more. For human engineers, this is standard practice: a developer does not automatically have production database write access; they request it for a specific task and it is granted, scoped, and time-limited.

For pipeline credentials, the same principle applies with even higher stakes. A pipeline credential that has write access to every resource in your cloud account is a catastrophic blast radius waiting to be realized. If that credential is leaked — through any of the vectors above — an attacker can deploy arbitrary code to production, exfiltrate databases, delete infrastructure, or quietly establish persistence.

The discipline is to create separate credentials for each job's scope:

- The test job gets a read-only credential scoped to the test database.
- The build job gets a write credential scoped to the artifact registry, nothing else.
- The staging deploy job gets a deploy credential scoped to the staging environment.
- The production deploy job gets a deploy credential scoped to production — and that job additionally sits behind a manual approval gate.

A pipeline credential is often more powerful than any individual engineer's credential because it is automated and does not require a human to authorize each individual action. That power demands tighter scoping, not looser.

### Gates — the checkpoint concept

A gate is a condition that must be satisfied before the pipeline advances to the next stage. The concept is simple and the stakes are high: gates are where you exercise control over what reaches production.

Gates exist on a spectrum from fully automated to fully human. The design choice for any given gate is whether the decision to proceed can be made mechanically from objective signals, or whether it requires human judgment, accountability, or organizational policy.

### Automated quality gates

An automated quality gate is a step in the pipeline that runs a check, gets a pass/fail signal, and either allows the pipeline to continue or fails the build. The gate has no opinion — it applies a threshold mechanically.

Common automated quality gates:

**Test suites.** If any test fails, the build fails. The gate is binary: all tests pass, or the build stops. This is the most fundamental automated gate.

**Code coverage thresholds.** The gate checks that the percentage of code exercised by tests is at or above a configured floor. If the coverage drops below the threshold — because a developer added new code without tests — the build fails. This is a proxy for "the tests are actually covering the thing being changed," not a measure of quality in itself, but a useful mechanical check.

**Security scans.** Automated tools scan the codebase or the built artifact for known vulnerability patterns — hardcoded credentials, insecure function calls, dangerous dependencies. A finding above a configured severity threshold fails the build.

**Dependency scans.** A separate class of scan checks the third-party libraries the project depends on against databases of known vulnerabilities. If a dependency has a critical CVE, the gate fails.

The value of automated gates is that they are consistent, tireless, and cheap to run at scale. They do not have bad days. They do not wave something through because they are tired. They do not give a colleague's PR a pass because they do not want the awkward conversation. They apply the same threshold to every change, every time.

The cost is that automated gates can only enforce things that can be expressed as a threshold or a binary check. They cannot evaluate whether the code is doing the right thing, only whether it meets the formal criteria.

### Manual approval gates

A manual approval gate pauses the pipeline and requires a human to explicitly approve advancement before it continues. The pipeline emits a notification — typically an email, a Slack message, or a dashboard item — that says "this build is ready to deploy to production; someone must approve." A designated person reviews whatever context they deem necessary and clicks approve (or deny).

Manual approval gates exist for several reasons:

**Accountability.** For production deployments, many organizations require that a named human be accountable for the decision to deploy. Automated systems cannot be held accountable; humans can. The approval gate creates an audit trail: this person, at this time, decided this build was safe to deploy.

**Non-automated concerns.** Some concerns cannot be codified as automated checks. Is this the right moment to deploy, given that a major customer is on a critical demo right now? Is the on-call engineer ready to respond if something goes wrong? Is there a business reason to hold this release until a coordinated announcement? Automated systems cannot weigh these considerations; humans must.

**Regulatory requirements.** Certain industries and compliance regimes require human sign-off on deployments to production systems. The approval gate is the mechanism that satisfies this requirement.

The cost of manual approval gates is throughput. Every gate that requires a human is a gate that can block the pipeline for minutes, hours, or days if the approver is unavailable. Teams that require approvals from a narrow group of people create a bottleneck. The approval gate should be placed only where the human judgment genuinely cannot be automated away.

### Gate placement as a design choice

Where you place gates determines the speed-versus-control tradeoff of your pipeline.

Automated gates should run as early as possible — failing fast on cheap checks before spending time on expensive ones. Unit tests run before integration tests. A security scan on the source runs before a full end-to-end test suite. If the code does not compile, there is no point running tests.

Manual approval gates should be placed at the boundaries between environments that have meaningfully different risk profiles. A typical pattern: no manual gate between commit and staging (automation handles it), but a manual gate between staging and production (a human signs off). Some organizations also place an approval gate between dev and staging if staging is customer-adjacent or contains sensitive data.

Gates should not be doubled up without purpose. A manual approval gate at every environment boundary — commit, dev, staging, production — creates a four-stage bottleneck for every change and trains reviewers to approve reflexively because they are asked to approve too often. Gate inflation produces rubber-stamping, which is discussed in the pitfalls below.

```mermaid
flowchart TD
    A[Commit] --> B["Automated gates<br/>(tests, coverage, scans)"]
    B -->|pass| C[Staging]
    B -->|fail| X[Build stops]
    C --> D{"Manual approval gate<br/>(human sign-off)"}
    D -->|approved| E[Production]
    D -->|denied| Y[Deployment blocked]
```

*Automated checks run early and often; the one human gate sits only where risk profile actually changes.*

---

## The Workflow (copy this)

This workflow takes a pipeline that is currently using a secret incorrectly (hardcoded or committed) and brings it into compliance with runtime injection, masking, scoping, and gating.

**Step 1: Audit the current secret usage.**
Find where the secret is currently defined. Is it in a committed config file? Hardcoded in a build script? Set as a plaintext environment variable in the CI platform's settings? Document what it is, what it does, and which jobs currently use it.

**Step 2: Rotate the secret.**
Before moving it to the correct location, rotate it. The old value may already be compromised via commit history, build logs, or a cache. Rotation ensures you are starting with a clean credential.

**Step 3: Register the secret in the secret store.**
Add the new credential to your secret store. Give it a name that encodes its scope — something that communicates the environment, the service, and the permission level it represents. Avoid generic names like `DB_PASSWORD` that give no signal about which database, which environment, or what permission is granted.

**Step 4: Configure store-to-runner injection for the specific jobs that need it.**
In your pipeline definition, configure the secret to be injected only into the jobs that actually require it. The unit test job does not need the production deploy credential. The build job does not need the database password. Injecting secrets only where required is the mechanical implementation of least privilege.

**Step 5: Confirm masking is active.**
Most CI platforms automatically mask any string registered as a secret from appearing in log output. Verify this is configured and active. Add a deliberate — but safe — verification step: a step that would have logged the secret previously should now log the mask placeholder. Do not add a step that actually attempts to print the secret value; verify masking through a negative test, not a positive one.

**Step 6: Verify fork PR isolation.**
Review your platform's settings for how pull requests from forks are handled. Confirm that fork PRs run without access to the secrets registered for trusted runs. If your platform requires explicit configuration to restrict this, make that configuration change now.

**Step 7: Add the automated quality gate.**
Identify the mechanical check that is most valuable for your pipeline right now — typically the full test suite with a coverage threshold, or a dependency vulnerability scan. Configure this as a required check: if it fails, the pipeline stops and the change cannot advance to deployment. Place it before the first deploy stage.

**Step 8: Add the manual approval gate on the production environment.**
In your pipeline definition, add a deployment protection rule on the production environment that requires approval from a designated reviewer or group. Confirm that the approval sends a notification. Document what the approver is expected to review before clicking approve — the default should not be "click approve when you see the notification."

**Step 9: Produce the artifact (the checklist).**
Fill out the checklist described in the next section. This is the deliverable for this lesson.

---

## Produce the Artifact

The artifact for this lesson is a gate-and-secret checklist. For the pipeline you worked on in the workflow above, fill in each cell honestly.

```
PIPELINE SECRETS AND GATES CHECKLIST
=====================================

Pipeline: [name of pipeline / repository]
Date reviewed: [date]
Reviewer: [your name]

--- SECRETS ---

Secret: [name as registered in the secret store]
  Source:        [ ] Secret store   [ ] Committed to repo (FAIL)   [ ] CI platform plaintext env
  Injected into: [list the specific jobs that receive this secret]
  Scope/privilege: [what can this credential do? be specific]
  Least-privilege check: [is this the minimum permission needed? yes/no/explain]
  Masking active: [ ] Yes   [ ] Not confirmed (investigate)
  Fork PR isolation: [ ] Blocked from fork PRs   [ ] Not configured (FAIL)
  Rotation status: [ ] Rotated before moving to store   [ ] Not yet rotated

[Repeat the block above for each secret the pipeline uses]

--- AUTOMATED QUALITY GATE ---

Gate name/type: [e.g., "full test suite + coverage threshold" or "dependency vulnerability scan"]
What it blocks:
  [One sentence: what class of problem does this gate catch before it reaches the deploy stage?]
Why no human is in the loop:
  [One sentence: why is this check mechanical rather than judgment-based?]
Placement in pipeline: [which stage does this gate guard the entry to?]
Current status: [ ] Active and required   [ ] Passing reliably   [ ] Has known flakiness (see pitfalls)

--- MANUAL APPROVAL GATE ---

Protected environment: [e.g., production]
Approver(s): [role or individual]
What it blocks:
  [One sentence: what class of concern does a human review here that automation cannot?]
Why a human is in the loop:
  [One sentence: accountability, non-automated judgment, or regulatory requirement?]
Notification channel: [how does the approver learn approval is needed?]
Documented review criteria: [ ] Yes, written down   [ ] No (approvers are guessing — fix this)
Rubber-stamp risk: [ ] Low (approvers understand the stakes)   [ ] High (too frequent, too easy)
```

This checklist should be version-controlled alongside the pipeline definition. It is not a one-time document — revisit it when credentials are rotated, when new jobs are added, or when the pipeline's scope of access changes.

---

## Pitfalls

**Pitfall 1: Secret echoed by a debug command.**
The tell: a build log shows the literal value of a secret, or a step that was added to debug a failing job contains `echo $SECRET_NAME` or `printenv`. This is extremely common — developers add debug output under time pressure and forget to remove it, or do not realize the variable contains a sensitive value.
Fix: remove debug print commands before merging. Enable masking as defense-in-depth. Audit build logs periodically. Treat any log containing a secret value as a compromise event: rotate the secret immediately, then fix the source.

**Pitfall 2: Over-broad credential (the god-mode token).**
The tell: one credential is used across every job in the pipeline, or the credential has administrative access to a resource far broader than the job requires. Often recognized by a single `API_KEY` or `SERVICE_ACCOUNT_JSON` that appears in every job's environment.
Fix: decompose the credential into scoped credentials per job. A credential that can only push to the artifact registry cannot be used to deploy to production even if it leaks. The blast radius of any individual credential leak should be bounded.

**Pitfall 3: Secret swept into the cache.**
The tell: a job writes a credential to a config file on disk (to satisfy a tool that reads credentials from a file, for example), and that config file is inside a directory that gets cached. The next cache save persists the file; future runs restore it, even in contexts where the secret should not be available.
Fix: explicitly exclude credential files from the cache path. Review cache path configuration before enabling caching on any job that handles secrets. Prefer tools that accept secrets as environment variables over tools that require credential files on disk. If a credential file is unavoidable, write it to a path outside the cache path and confirm the exclusion.

**Pitfall 4: Approval gate that is rubber-stamped (security theater).**
The tell: every approval is granted within seconds of the request, regardless of what is being deployed or when. The approval gate nominally exists but provides no actual review. Often caused by approval requests being too frequent, too low-stakes to feel worth scrutinizing, or with no documented criteria for what the approver should actually check.
Fix: reduce the frequency of approval requests by ensuring only production deployments (not staging) require approval. Write explicit review criteria that tell the approver what to look for. Accept that the occasional approval should be denied — if approvals are never denied, the gate has no discriminating power. If your organization's approval culture is entirely rubber-stamp, investigate whether the gate is providing real value or just compliance theater.

**Pitfall 5: Quality gate so flaky that people bypass it.**
The tell: a test or scan step fails intermittently for reasons unrelated to the change being tested — network timeouts, race conditions in the test, a dependency on external state. Developers learn to re-run the pipeline until it passes, or the team disables the gate to unblock a deadline.
Fix: flaky automated gates are worse than no gates, because they train teams to ignore gate failures. Flakiness is a quality problem that must be fixed at the source, not tolerated. Identify which specific tests or checks are flaky, quarantine them (exclude from the required gate while tracked as a known issue), and fix them before re-enabling. A gate people bypass is not a gate.

**Pitfall 6: Exposing secrets to untrusted fork pull requests.**
The tell: the pipeline runs on pull requests from external contributors with the full set of production credentials available. This is often the default configuration on platforms where secrets are set globally rather than per-environment. A contributor who knows this is the case can extract secrets by adding a step that sends environment variables to an external endpoint.
Fix: configure the pipeline to run fork PRs in a restricted mode. On most platforms, this means explicitly restricting which events trigger a run with secrets, or using a separate secret scope that applies only to trusted contexts. Run fork PRs with synthetic credentials that are safe to expose, or with no credentials at all if the checks do not require them.

---

## Terms Used

- **Secret**: a credential, API key, password, or token that grants access to a protected resource. It must be kept confidential because possession is equivalent to authorization.

- **Secret store**: a dedicated service for storing, controlling access to, and auditing retrieval of secrets. The pipeline retrieves secrets from the store at runtime rather than reading them from committed config or environment variables.

- **Secret injection**: the process of making a secret available to a pipeline job at runtime without committing it to source. The runner contacts the secret store, authenticates, and receives the secret value ephemerally for the duration of the job.

- **Secret masking**: a feature of CI platforms that replaces any log output matching a registered secret value with a placeholder (typically `***`), preventing the raw secret from appearing in build logs.

- **Least privilege**: the security principle of granting the minimum access required to perform a job, and no more. Applied to pipeline credentials: each job's credential should only have permission to perform that job's specific actions, nothing broader.

- **Pipeline credential**: a credential used by the CI/CD pipeline to authenticate against external systems — registries, cloud providers, databases, deployment targets. Often more powerful than individual engineer credentials because the pipeline acts autonomously.

- **Untrusted pull-request run**: a pipeline run triggered by a pull request from a fork or from a contributor without write access to the base repository. These runs should not receive access to secrets because the contributed code is not yet trusted.

- **Fork PR**: a pull request opened from a fork of the repository. Common in open-source workflows. The submitted pipeline code may be modified to exfiltrate secrets if the run is granted access to them.

- **Gate**: a checkpoint in the pipeline that must be cleared before the pipeline advances to the next stage. Gates enforce quality, security, and organizational policy.

- **Quality gate**: an automated gate that runs a mechanical check — tests, coverage threshold, security scan, dependency scan — and passes or fails the build based on the outcome. No human is involved.

- **Approval gate**: a gate that pauses the pipeline and requires a human to explicitly authorize advancement. Used at boundaries where human judgment, accountability, or organizational policy requires sign-off.

- **Manual approval**: the act of a human reviewer explicitly authorizing a pipeline to proceed past an approval gate, typically for a production deployment.

- **Coverage threshold**: a configured minimum percentage of code that must be exercised by automated tests. If a change drops coverage below the threshold, the quality gate fails.

- **Security scan**: an automated check that inspects source code or a built artifact for known vulnerability patterns, dangerous constructs, or hardcoded credentials.

- **Dependency scan**: an automated check that compares the project's third-party dependencies against a database of known vulnerabilities and fails the build if a dependency has a finding above a configured severity level.

- **Blast radius**: the scope of damage if a security incident occurs. A credential with narrow permissions has a small blast radius; a credential with administrative access has a large one.

- **Artifact**: the deployable output of the build stage — a container image, a compiled binary, a zip archive. It is immutable and should contain no secrets.

- **Immutability**: the property of an artifact that it does not change after it is built. What was tested is provably what is deployed. Secrets cannot be baked in because they would travel with the artifact to every environment.

- **Cache poisoning**: a scenario in which malicious or unintended content — including secrets — ends up stored in a cache and is later restored into a context where it should not be present.

- **Rubber-stamping**: approving a request without meaningful review. An approval gate that is systematically rubber-stamped provides no real control, only the appearance of control.

- **Flaky step**: a pipeline step that produces inconsistent results across runs for the same input — passing sometimes and failing other times due to non-determinism, external dependencies, or timing issues. Flaky gates erode trust and train teams to ignore failures.

---

## Going Deeper

**Read:**
The OWASP CI/CD Security Cheat Sheet documents the major attack categories against CI/CD pipelines, including the untrusted fork PR vector and credential exfiltration paths, in a structured threat-model format. It pairs well with the practical orientation of this lesson by giving you the attacker's perspective.

The concept of ephemeral credentials and workload identity — where the pipeline runner receives a short-lived identity token from the platform, which it exchanges for scoped cloud credentials, rather than receiving a long-lived API key — is the direction most cloud-native pipelines are moving. Understanding the general shape of this pattern (even before implementing it) reinforces why long-lived god-mode tokens are being superseded.

**Practice:**
Take a pipeline you own. Walk it with this lesson's checklist in hand, not as a rubber-stamp exercise but as an actual audit. For each secret: where does it come from? what can it do? which jobs see it? is it masked? For each stage boundary: is there a gate? is it automated or human? is it actually providing value, or is it bypassed or rubber-stamped?

If you find a secret in the source history — even a deleted one — treat it as live until rotated. Rotation is not optional.

**Bridge to Rung 7:**
Rung 6 handles the mechanics of privilege and control within a pipeline. Rung 7 asks the deeper question of what the pipeline is for — what deployment model it is trying to achieve. The next lesson distinguishes three related but meaningfully different practices: continuous integration (every developer merges frequently and the build is always verified), continuous delivery (every successful build is releasable with a click, but release is a human decision), and continuous deployment (every successful build is released automatically with no human gate on the final step). Each model makes different demands on the gates you have built here — particularly on where and whether manual approval gates belong. The groundwork you have laid in this lesson is the prerequisite for thinking clearly about that spectrum.
