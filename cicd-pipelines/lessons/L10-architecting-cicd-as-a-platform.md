# Rung 10 — The Architect: CI/CD as an Organizational Platform

> **The highest compliment you can pay a delivery system is that shipping is boring**: the architect's job is to make the safe, fast path so obviously easy that no team ever needs to reinvent it — and so well-engineered that nothing surprising happens on deploy day.

**Tier:** Master  ·  **Lesson handle:** An architect's blueprint for one organization: the platform components (pipeline template, artifact registry, secrets integration, gate/approval policy, declared CI-CD-GitOps posture), the explicit trade-offs you chose and why, and a concrete diagnosis-and-cure for one existing slow, flaky, or distrusted pipeline.

---

## Intuition

Picture the difference between a city and a frontier settlement.

In a frontier settlement, each household digs its own well, lays its own road from the door to the market, strings its own power line, and figures out its own trash collection. Some households do it well. Most do it adequately. A few do it dangerously — the well is too close to the septic tank, the road floods every spring, the wiring is a fire hazard. Every household has to rediscover the same hard lessons. There is no economy of expertise.

A city solves this differently. Municipal water and sewage eliminate the well-and-septic problem for everyone simultaneously. Roads are built to a shared standard so that any vehicle can travel any road. Building codes capture decades of learned failure and encode them as the floor every builder starts from. The individual household still makes its own choices — floor plan, finishes, furniture — but the dangerous decisions have been made safe by default, and the expensive infrastructure is shared.

CI/CD in a growing engineering organization follows the same arc. Early on, every team builds its own pipeline from scratch. Some teams have a thoughtful engineer who has seen this problem before; their pipeline is good. Other teams copy-paste from a blog post; their pipeline works until it doesn't. Still others discover in the worst moment — a Friday night incident — that their deploy process had a quiet flaw baked in from day one. The organization accumulates as many CI/CD philosophies as it has teams, with no way to raise the floor.

The architect's job at rung 10 is to build the city infrastructure. Not to dictate every choice, but to handle the shared hard problems once — a pipeline template teams adopt, an artifact registry with enforced immutability, a secrets-management integration so no credential ever touches YAML, a gate-and-approval policy written down and enforced by tooling, and a declared organizational posture on where the automation stops and where a human steps in. Get the infrastructure right and the default outcome for any new team is a good pipeline, not a bespoke one.

---

## What's actually happening

### The golden path is not a constraint, it is a gift

The term "golden path" or "paved road" describes the well-lit, well-maintained route through your tooling that teams are encouraged — not necessarily required — to follow. The word "encouraged" is doing real work here. A golden path that teams are forced to follow regardless of fit quickly becomes a bureaucratic obstacle, and smart engineers route around it. A golden path that genuinely solves the common case cheaper and safer than rolling your own becomes self-adopting: teams choose it because it's the better deal.

Practically, this means the golden path has to stay opinionated only where opinions matter. The pipeline template should enforce immutability of the built artifact, inject secrets from the approved store, run the required security scans, and enforce the gate policy. It should not dictate the specific test framework, the exact linting rules, or the folder structure of the source repo. Reach too far and you've built a cage. Reach far enough and you've built a road.

This is the callback to rung 3 (pipeline-as-code): because the pipeline lives in version control, the platform team maintains the template in the same way the app teams maintain their code — it is reviewable, diffable, testable, and improvable. Teams that extend the template by overriding specific jobs do so in a reviewable way, not by reaching behind the scenes.

### The artifact registry is the backbone of build-once-promote-many

Rung 4 established the principle: build the deployable artifact exactly once, promote that identical immutable artifact through dev, staging, and production. At the organization level, making this work reliably requires an artifact registry that is not an afterthought.

A production-grade registry enforces several properties simultaneously. First, immutability: once an artifact is pushed under a given digest, nothing can overwrite it. Mutable tags — a tag like `latest` that can be silently updated to point to a different image — are a quiet trust-eroder (from rung 9). The registry should either forbid mutable re-tags on stable release images or at minimum give you an alarm when a tag moves. Second, content addressing: the artifact is referred to by its cryptographic digest, not just a human-readable name. The name is a convenience; the digest is the identity. Promotion moves the tag; the digest does not change. Third, provenance: the registry stores the attestation that links the artifact back to the exact commit, the exact toolchain, and the exact pipeline run that produced it. If a security incident surfaces, you can answer the question "every artifact that touched this dependency" by querying the registry, not by trying to remember.

This is the intersection of rung 4 and rung 9: the registry is where build-once-promote-many and provenance meet. The platform architect's job is to ensure the registry enforces these properties by policy so that individual teams cannot accidentally violate them.

```mermaid
flowchart TD
    A[Commit merged to main] --> B[Build artifact exactly once]
    B --> C["Push to registry under digest<br/>(immutable, content-addressed)"]
    C --> D{Promote to dev}
    D --> E{Promote to staging}
    E --> F{Promote to production}
    F --> G["Same digest deployed everywhere<br/>(no rebuild)"]
    C -.-> H["Mutable tag, e.g. latest<br/>(re-pointed, trust-eroder)"]
```
*The digest is the identity that gets promoted; a mutable tag is a name that can quietly point somewhere else.*

### Secrets management: the platform solves it once so teams never touch it

Rung 6 covered secrets injection in detail. At the organizational level the problem recurs across dozens of pipelines, and the risk is multiplicative: each team that is left to handle its own secrets is another team that might paste a credential into a YAML file, commit it to a branch, and have it live in git history indefinitely.

The platform's answer is to provide a single approved secret store (or a federated set of stores with consistent access patterns) and to build the pipeline template so that the secret injection pattern is pre-wired. A team using the golden path does not have to think about secrets: the template already configures the OIDC-based short-lived token exchange with the cloud provider's secret manager, already masks sensitive values in log output, and already enforces that production credentials are available only to production-tagged pipeline runs, not to any branch.

The critical design decision is least privilege at the pipeline level. Each pipeline identity should have the minimum access needed for its specific deploy target and nothing else. The platform team codifies this as a role-per-environment pattern: the dev pipeline identity can read from the dev secret store and deploy to dev infrastructure; it cannot touch the staging or production namespaces. This is not a statement of distrust toward the engineers; it is blast-radius control. A compromised dev pipeline can do limited damage if it was never granted production access in the first place.

### The gate-and-approval policy: written down and enforced

In most organizations, the gate-and-approval policy exists as tribal knowledge. "Oh, you need to get sign-off from security before you deploy that." "There's supposed to be a change ticket." "I think you need the release manager to approve on Fridays." This folklore is fragile: it transfers poorly across teams, it is forgotten under pressure, and it creates inconsistency that erodes trust in the process.

The architect writes the policy down. Not in a shared document that nobody reads — in a file in the platform repository, enforced by tooling. The written policy answers a small set of questions clearly:

- What automated checks must pass before any deploy to staging? (Unit tests, integration tests, security scan, coverage threshold — whatever the organization has agreed is the minimum.)
- What automated checks must pass before any deploy to production?
- Who is authorized to approve a manual promotion gate to production? Is it any engineer? Any engineer on the owning team? A designated release manager? Does it vary by service tier?
- Are there blackout windows when no automated deployment to production is permitted, and how are they enforced?
- What happens when a gate is bypassed? Is there an audit log? Who is alerted?

Automated gates enforce the "must pass" requirements without human intervention. Manual approval gates block progress until an authorized person acts. The key discipline is deliberate placement: a gate in front of staging catches problems before they affect the staging environment; a gate in front of production is the last human checkpoint before real users are affected. Gates placed thoughtlessly — blocking every minor deploy on a low-risk service — create friction that teams learn to resent and then to circumvent.

```mermaid
flowchart TD
    A[Change ready to promote] --> B{"Automated checks<br/>(tests, security scan, coverage)"}
    B -- fail --> Z[Blocked]
    B -- pass --> C[Deploy to staging]
    C --> D{Additional production checks pass?}
    D -- fail --> Z
    D -- pass --> E{Blackout window active?}
    E -- yes --> Z2[Blocked until window ends]
    E -- no --> F{Manual approval by authorized person}
    F -- denied --> Z
    F -- approved --> G[Deploy to production]
    G --> H["Logged: actor, timestamp, digest"]
```
*Automated gates enforce the must-pass requirements; the manual gate is the last human checkpoint before production.*

### Declaring the organizational posture: CI, delivery, or deployment — chosen, not accidental

Rung 7 drew the distinctions clearly. Continuous integration means the team merges frequently to trunk, and every merge is verified automatically — the codebase is always in a known state, but a human decides when to ship. Continuous delivery means every build that passes all automated gates is releasable by a deliberate human action — a button push, a deployment approval. Continuous deployment means every build that passes all automated gates is released to production automatically, with no human step in the path.

These are not a progression where every organization should aspire to continuous deployment. They are deliberate choices, each with genuine costs and benefits. Continuous deployment demands a very mature, very trustworthy automated test suite, robust rollback capability, and a culture comfortable with frequent small releases. Many organizations are not there, and choosing continuous deployment before the supporting discipline exists is a recipe for preventable incidents. Continuous delivery is often the right answer for production systems that require careful coordination, compliance review, or blast-radius awareness.

The architect makes the choice explicit and writes it down. The reason this matters at the organizational level is that different teams in the same organization will sometimes arrive at different answers — and that is fine as long as the choices are deliberate and the rationale is recorded. What is not fine is when different teams end up with different postures by accident, because nobody ever asked the question.

The same logic applies to the push-versus-GitOps dimension from rung 8. A push-based deploy is simpler to set up and reason about for small teams. A GitOps reconciler adds complexity — you now have a reconciler process running continuously, and you need to understand its failure modes — but gains declarative desired state, automatic drift correction, and the ability to roll back by reverting a commit in the config repository. The architect chooses one pattern (or explicitly decides which teams use which, and why) rather than allowing both to proliferate by inertia, creating a mixed system where the "desired state" is unclear.

### Codifying trade-offs instead of leaving them as folklore

Every significant architectural decision in a CI/CD platform involves a genuine trade-off where both sides have legitimate weight. The instinct of many architects is to make the decision and move on, leaving the reasoning undocumented. This is a mistake. When the people who made the original decision leave, the reasoning goes with them. The next engineer sees only the decision — and either accepts it without understanding it or reverses it without understanding what it was protecting.

The four trade-offs worth writing down for a CI/CD platform:

**Speed versus thoroughness.** A fast pipeline that skips slow integration tests ships changes quickly but discovers integration failures late, often in production. A thorough pipeline that runs everything catches failures early but slows down the feedback loop. The resolution is not binary — you can parallelize, run a fast smoke suite first and slow integration suites after, and use test impact analysis to skip tests that provably cannot be affected by a given change. But whatever you choose, write down the reasoning, so the next team that wants to extend the pipeline knows what the speed-thoroughness dial is currently set to and why.

**Automation versus human gates.** More automation means faster flow and fewer human bottlenecks. More human gates mean more opportunities to catch the judgment-call failures that automated tests miss — an API with the right behavior but terrible ergonomics, a database migration that is technically correct but will run for forty minutes on the production dataset. Write down: which stages have human gates, what specific judgment those gates are exercising, and what would have to be true about your automated coverage to eliminate each gate.

**Central control versus team autonomy.** A highly centralized platform team that controls the pipeline template, the registry, and the gate policy can ensure consistency and raise the floor for everyone — but it can also become a bottleneck, a bureaucratic checkpoint that slows down teams that have legitimate needs the template doesn't accommodate. The answer is almost always a layered model: the platform enforces a non-negotiable floor (secrets handling, security scan, provenance, gate policy) and gives teams extension points for everything above that floor. Write down where the floor is and why those specific items are non-negotiable.

**Reproducibility cost versus mystery-failure cost.** Pinning every dependency, locking every toolchain version, building hermetically — this work costs time upfront and ongoing maintenance as pins need to be refreshed. The alternative, floating dependencies, is cheaper upfront and pays for itself in "it worked yesterday" failures that are expensive and demoralizing to debug. Rung 9 covered this in depth. At the platform level, the architect decides the pinning and hermeticity standard for the organization and writes it down, so teams don't make the decision independently and inconsistently.

### Verify the docs discipline

Every CI system, every artifact registry, every secret store, every GitOps reconciler has defaults, limits, and behaviors that change as the software evolves. A pipeline built on a remembered default — "I think the artifact retention policy is ninety days" — is a pipeline that will silently fail when that default changes, when the organization's registry configuration diverges from the default, or when the remembered number was simply wrong. The architect treats every detail that matters operationally as a hypothesis to verify against current documentation before building policy around it. This is not a statement that your memory is unreliable; it is a recognition that the software environment changes continuously and that a release-critical assumption should be verified, not remembered.

### The diagnostic mindset: a slow, flaky, or distrusted pipeline is a systems problem

When a pipeline is slow, the temptation is to throw hardware at it — more runners, more parallelism. When it is flaky, the temptation is to retry-on-failure and move on. When it is distrusted, the temptation is to add more gates and more reviews. All three of these responses treat symptoms. The architect's job is to diagnose root causes.

A slow pipeline is almost always one of: a long critical path with no parallelism, cache misses on expensive dependency downloads, a bloated artifact that takes forever to build, or a test suite with no parallelization strategy. The fix is measurement first — a flamegraph of where wall-clock time actually goes — and then targeted engineering: parallelize the critical path, fix the cache key so it stops missing, split the artifact, shard the tests.

A flaky pipeline is almost always one of: tests with hidden ordering dependencies, tests that reach outside the sandbox to shared resources (a shared database, a network endpoint, a time-dependent assertion), or a build that has a floating dependency that changes behavior unpredictably. The fix is not retries — retries hide the problem and erode trust. The fix is isolation: make each test own its own state, pin the dependency, replace the time-dependent assertion with an injected clock.

A distrusted pipeline is the most subtle failure mode. Engineers who don't trust the pipeline bypass it: they deploy directly, they silence a failing gate, they treat a red build as a yellow build. The root cause is usually that the pipeline has been wrong before — it reported green when the system was actually broken, or it reported red on failures that turned out not to matter. Re-earning trust requires addressing both sources of dishonesty: eliminating the false greens (rung 9's work on reproducibility and provenance) and eliminating the false reds (fixing or retiring tests that have been failing on unrelated issues for months).

```mermaid
flowchart TD
    A[Pipeline complaint] --> B{Slow, flaky, or distrusted?}
    B -- Slow --> C["Long critical path, cache misses,<br/>bloated artifact, unparallelized tests"]
    C --> C2["Measure wall-clock time,<br/>parallelize, fix the cache key"]
    B -- Flaky --> D["Hidden test ordering, shared resources,<br/>floating dependency"]
    D --> D2["Isolate test state,<br/>pin dependency, inject clock"]
    B -- Distrusted --> E["False greens or false reds"]
    E --> E2["Fix reproducibility and provenance,<br/>retire broken tests"]
```
*Each symptom traces to a different root cause, so the fix is diagnosis first, not more hardware, retries, or gates.*

The highest compliment in this business is that shipping is boring. Not that it is fast, not that it is fully automated, but that it is predictable, reliable, and uneventful. Boring deploys mean the system is working as designed. Exciting deploys mean something is wrong with the system.

---

## The workflow (copy this)

**Step 1: Inventory the current state.**
Before designing anything, understand what exists. For each team in the organization, answer: Does their pipeline exist as code in version control? Is there a single artifact built once and promoted, or is it rebuilt per environment? Where are secrets stored, and how are they injected? What gates exist, and are they consistently enforced? Is there a declared posture (CI vs delivery vs deployment, push vs GitOps), or did the current state just accumulate? Document the answers without judgment — this is a baseline, not an audit.

**Step 2: Identify the platform components you are responsible for.**
The platform team typically owns: the pipeline template (the golden path), the artifact registry and its policies, the secrets-management integration, the gate-and-approval policy, and the declared organizational posture. Each of these is a product with users (the app teams). Name an owner for each component.

**Step 3: Design the pipeline template.**
Start from the simplest pipeline that satisfies the non-negotiable requirements: artifact built once, secrets injected from the approved store, security scan runs, provenance attestation is generated, artifact is pushed to the registry. Identify the extension points where teams can add their own stages (integration tests, performance tests, custom deploy steps) without modifying the non-negotiable core. Write the template as actual pipeline-as-code that teams can adopt directly.

**Step 4: Configure the artifact registry.**
Enable immutability enforcement for release tags. Verify (from current documentation, not memory) what the registry's behavior is for re-pushing an existing digest — this is your security surface for content-addressable storage. Configure retention policies. Integrate attestation storage so provenance data is co-located with the artifact. Document the registry's URL, authentication pattern, and retention policy in the platform documentation.

**Step 5: Wire in secrets management.**
Document the approved secret store. Write the pipeline template integration so that secrets are fetched at runtime using the minimum-privilege identity. Define the role-per-environment pattern: which pipeline identity gets which access. Test the integration in a staging pipeline before rolling it out. Document the procedure for rotating a credential without downtime.

**Step 6: Write the gate-and-approval policy.**
Answer the questions from the earlier section (what must pass before staging, what must pass before production, who may approve, what are the blackout windows, what is the audit trail) and write the answers as a policy document in the platform repository. Enforce the automated portions in the pipeline template. Enforce the approval portions via protected environments or deployment approvals in your CI system. Verify from current documentation what your CI platform's enforcement mechanism is — the names and behaviors shift across versions.

**Step 7: Declare the organizational posture.**
Make a deliberate, documented choice: continuous integration, continuous delivery, or continuous deployment? Push-based deploy or GitOps reconciliation? For organizations with heterogeneous needs, document the criteria for which posture is appropriate for which class of service. Write the reasoning, not just the conclusion.

**Step 8: Write the trade-off document.**
For each of the four trade-offs (speed vs thoroughness, automation vs human gates, central control vs team autonomy, reproducibility cost vs mystery-failure cost), write a one-paragraph statement of the current position and why. This document exists so that future engineers understand what the decisions are protecting and can make informed proposals to change them.

**Step 9: Pick one painful pipeline and re-engineer it.**
Choose the pipeline in the organization with the worst reputation — the slowest, the most flaky, or the most distrusted. Apply the diagnostic mindset from this lesson. Measure wall-clock time, categorize flaky failures by root cause, identify what the "trust-eroding" events have been. Produce a concrete plan: which caching changes, which parallelism changes, which test fixes, which hermeticity improvements. Execute the plan. Document what changed and why. This becomes the demonstration that the platform approach works — and the model for every subsequent pipeline re-engineering.

**Step 10: Launch the golden path for new teams.**
With the template, registry, secrets integration, gate policy, and posture all documented, create a self-service onboarding experience for new teams. Ideally this is a template repository, a runbook, and a platform-team office hours. Track adoption. When teams route around the golden path, treat it as a signal that the path has a gap — investigate and fix the path, not the team.

---

## Produce the artifact

Below is the architect's blueprint document. Copy it, fill in the bracketed sections for your organization, and store it in your platform repository.

```markdown
# CI/CD Platform Blueprint — [Organization Name]
_Version: [date]   Owner: [platform team]_

---

## 1. Platform Components

### 1.1 Pipeline Template (Golden Path)
- **Location:** [link to template repo or file]
- **What it enforces (non-negotiable floor):**
  - [ ] Artifact built exactly once per commit
  - [ ] Secrets injected from [secret store name], never from YAML
  - [ ] Security/dependency scan runs before any promote-to-staging gate
  - [ ] Provenance attestation generated and pushed to registry
  - [ ] Artifact pushed to registry under content-addressed digest
- **Extension points teams may customize:**
  - Additional test stages (after the core test stage)
  - Custom deploy steps (after the registry push)
  - Additional environment-specific config injection
- **How to adopt:** [link to onboarding runbook]

### 1.2 Artifact Registry
- **Registry:** [name/URL]
- **Immutability policy:** Release tags (tags matching `v*.*.*`) are immutable once pushed. Mutable tags (e.g., `latest`) are permitted only in dev environments.
- **Content addressing:** All promotions reference the artifact by digest, not by tag.
- **Provenance / attestation:** Stored as [attestation format] alongside each artifact.
- **Retention policy:** [verified from current registry documentation — state what it is and when you last verified]
- **Authentication pattern:** [OIDC / service account / etc.]

### 1.3 Secrets Management Integration
- **Approved store:** [secret store name and region/instance]
- **Injection pattern:** OIDC token exchange at pipeline runtime; no static credentials in pipeline definitions.
- **Role-per-environment:**
  - Dev pipeline identity: read from `secrets/dev/*`, deploy to dev namespace only
  - Staging pipeline identity: read from `secrets/staging/*`, deploy to staging namespace only
  - Production pipeline identity: read from `secrets/prod/*`, deploy to prod namespace only; requires manual approval gate (see §1.4)
- **Rotation procedure:** [link to runbook]
- **Audit log:** [where secret access is logged]

### 1.4 Gate-and-Approval Policy
- **To promote to staging, all of the following must pass automatically:**
  - [ ] All unit tests (exit code 0)
  - [ ] All integration tests (exit code 0)
  - [ ] Coverage at or above [threshold]%
  - [ ] Security scan with no findings above severity [threshold]
  - [ ] Dependency scan with no known-critical CVEs unresolved
- **To promote to production, all staging gates must pass, PLUS:**
  - [ ] Manual approval from [authorized roles — e.g., "any engineer with production-deploy permission on the owning team"]
  - [ ] No active blackout window in effect (blackout calendar: [link])
- **Bypass policy:** No automated bypass. Any manual bypass requires a post-incident entry in [audit log location]. Repeated bypasses trigger a platform review.
- **Audit trail:** All gate results and approval actions are logged to [log location] with actor, timestamp, and artifact digest.

### 1.5 Declared Organizational Posture
- **CI model:** Trunk-based development; all merges to `main` run the full pipeline automatically.
- **Delivery posture:** **Continuous delivery** — every build that passes all gates is releasable by a single approval action. Continuous deployment is available for services that meet the criteria in Appendix A.
- **Deploy mechanism:** Push-based for [class of services]; GitOps reconciliation (via [reconciler name]) for [class of services]. Criteria for choosing: [written criteria].

---

## 2. Explicit Trade-offs

### Speed vs. Thoroughness
_Current position:_ [e.g., "The core pipeline targets a wall-clock time under [N] minutes for the fast feedback loop. Integration tests run in parallel after unit tests. Slow end-to-end tests run on a scheduled nightly build, not on every commit."]
_Reasoning:_ [why this balance was chosen]
_What would change this:_ [e.g., "If flake rates in the nightly suite exceed X%, we revisit parallelism budget."]

### Automation vs. Human Gates
_Current position:_ [e.g., "All stages through staging are fully automated. A single manual approval gate exists before production. The approval is exercising judgment on: release timing, downstream dependency coordination, and known operational context not captured by tests."]
_Reasoning:_ [why this gate exists and what it catches that automation cannot]
_What would eliminate this gate:_ [e.g., "Full automated canary analysis with automatic rollback would make the human gate redundant for low-blast-radius services."]

### Central Control vs. Team Autonomy
_Current position:_ [e.g., "The platform team owns and enforces the non-negotiable floor (§1.1). Teams own everything above the floor. Teams may not override secrets handling, security scan, or provenance generation."]
_Reasoning:_ [why these specific items are non-negotiable]
_Escalation path:_ [how a team requests a change to the floor]

### Reproducibility Cost vs. Mystery-Failure Cost
_Current position:_ [e.g., "All dependencies are pinned via lockfile. Toolchain versions are pinned via the pipeline template's container image tag. Builds are hermetic: no outbound network access at build time."]
_Reasoning:_ [why the reproducibility investment was made]
_Refresh cadence:_ [how pins are kept current without floating]

---

## 3. Pipeline Diagnosis-and-Cure (Example)

**Pipeline:** [team name or service name] — [pipeline URL]

**Presenting symptoms:** [e.g., "Average run time 47 minutes; engineering team treats a red build as yellow and retries automatically; three undocumented bypasses of the production gate in the past quarter."]

**Diagnosis:**
- _Slow:_ [root cause, e.g., "Dependency download step runs on every build; cache key includes a timestamp so it never hits."]
- _Flaky:_ [root cause, e.g., "Integration tests share a single database instance; test ordering affects data state."]
- _Distrusted:_ [root cause, e.g., "A flaky test in the security scan stage has been failing intermittently for six months with a known false-positive; engineers learned to ignore reds."]

**Cure:**
1. Fix cache key to be based on the lockfile hash; target: cache hit rate above 80% within one week.
2. Provision a database instance per test run using a container; eliminate shared state.
3. Fix or retire the false-positive security finding; re-enable automatic gate enforcement.
4. After each fix, measure and document the change in wall-clock time and flake rate.

**Target state:** Pipeline run time under [N] minutes; flake rate under [Y]%; zero bypasses in 30 days; team treats a red build as a real signal.

---

## Appendix A: Criteria for Continuous Deployment Eligibility
A service is eligible for continuous deployment (no manual approval gate to production) when all of the following are true:
- [ ] Automated test coverage is sufficient to detect the class of failures historically caught by manual review (document specific coverage criteria)
- [ ] Automated canary analysis or progressive rollout with automatic rollback is in place
- [ ] The service's blast radius in a bad deploy is bounded and recovery is automated
- [ ] The service has operated under continuous delivery for at least [N] weeks without a production incident caused by a gate bypass

_Last reviewed: [date]   Next review: [date]_
```

---

## Pitfalls

**Pitfall 1: The golden path becomes a cage.**
The tell: teams stop using the template and maintain bespoke pipelines. When asked, they describe the template as "too opinionated" or "impossible to extend." Fix: audit what the template enforces and why. Distinguish the non-negotiable floor (security scan, provenance, secrets handling) from the preferences that got encoded as requirements. Move preferences to configurable defaults, enforce only the floor. Then ask a team that routed around it: what specifically did not work? Treat their answer as a product bug.

**Pitfall 2: The platform team becomes a bottleneck.**
The tell: teams wait days for a platform team response to add an extension, update a dependency, or get an exception to a gate. The platform team has become a gate in the deploy path rather than an enabler of it. Fix: the platform's job is to design the system so that teams can move independently above the enforced floor. Clarify the extension model, document it thoroughly, and create a self-service path for the common requests. Reserve the human review for changes to the floor itself.

**Pitfall 3: Trade-offs left implicit get relitigated by every team.**
The tell: different teams have made opposite decisions on the same trade-off — some run nightly integration tests, some run them on every commit; some have manual production gates, some don't; nobody can say why. The same debate happens in every architecture review. Fix: write the trade-off document (section 2 of the blueprint). Not every decision needs to be uniform across the organization, but the reasoning should be written down so the next team doesn't start from zero.

**Pitfall 4: The registry allows mutable tags and somebody relies on them.**
The tell: an incident postmortem reveals that the artifact deployed to production was not the artifact that passed staging, because a mutable tag was reused between the staging gate and the production deploy. Fix: enforce immutability on release tags at the registry level. Require promotions to reference the artifact by digest. If your registry does not support immutable tags natively, verify this from current documentation — many registries have added this as a configurable policy.

**Pitfall 5: The gate policy exists as a document but is not enforced by tooling.**
The tell: the policy says production deploys require manual approval, but the pipeline does not have a protected environment configured, and several recent deploys went straight to production. Fix: every requirement in the written policy needs a corresponding enforcement mechanism in the pipeline or registry. A policy that depends on human compliance rather than tooling enforcement is a policy that will be violated under deadline pressure.

**Pitfall 6: A release-critical assumption is based on a remembered default.**
The tell: a deploy fails or behaves unexpectedly, and the postmortem reveals that the engineer who designed the relevant pipeline step was working from a remembered detail — a default retention period, a maximum artifact size, a timeout value — that had changed since the pipeline was built, or was simply misremembered. Fix: apply the verify-the-docs discipline before any release-critical pipeline decision. Treat remembered details about CI systems, registries, and secret stores as hypotheses to verify against current documentation. Defaults and limits shift; your memory doesn't update automatically.

---

## Terms used

- **Artifact registry:** A versioned, content-addressed store for deployable artifacts (container images, binaries, packages) that enforces immutability and stores provenance alongside each artifact.
- **Artifact signing:** Cryptographic signing of a built artifact so that any consumer can verify it came from a trusted source and has not been altered.
- **Attestation:** A signed, machine-readable statement that records the inputs (commit, toolchain, dependencies) and process (pipeline run, runner environment) that produced a specific artifact.
- **Blast radius:** The scope of damage a failure or compromised component can cause — used to reason about least-privilege design and the value of staged promotion.
- **Build once, promote many:** The principle that a deployable artifact is built exactly once from a specific commit, and that identical artifact — not a rebuild — is promoted through dev, staging, and production.
- **Cache key:** A deterministic string derived from the inputs to a cacheable step; a cache hit restores the previous output rather than recomputing it.
- **CI/CD pipeline:** An automated, version-controlled sequence of stages that carries a code change through build, test, and deploy on a clean, reproducible environment.
- **Continuous delivery:** A posture where every build that passes all automated gates is releasable to production by a deliberate human action — the option to ship is always available; the timing is a human choice.
- **Continuous deployment:** A posture where every build that passes all automated gates is automatically released to production without a human step.
- **Continuous integration:** A practice where every engineer merges to trunk frequently and every merge is automatically verified, keeping the codebase in a known, buildable, tested state.
- **Content addressing:** Identifying an artifact by the cryptographic digest of its contents rather than a mutable name or tag; the digest changes if and only if the contents change.
- **Declarative configuration:** Describing desired state (what the system should look like) rather than imperative steps (how to get there); a reconciler handles convergence.
- **Desired state:** The intended configuration of a system as declared in a source-controlled file; a GitOps reconciler continuously converges the live system toward the desired state.
- **Determinism:** The property of a build or pipeline step where identical inputs always produce identical outputs; a prerequisite for reproducibility and meaningful artifact comparison.
- **Digest:** The cryptographic hash (e.g., SHA-256) of an artifact's contents; used to uniquely and immutably identify the artifact.
- **Drift:** Divergence between the desired state declared in configuration and the actual state of a running system.
- **Flaky step:** A pipeline step that passes on some runs and fails on others with identical inputs; a trust-eroder that causes engineers to dismiss legitimate failures.
- **Gate:** A checkpoint in the pipeline that blocks further progress unless a condition is met; gates may be automated (pass/fail based on a tool's exit code) or manual (require a human approval action).
- **Gate-and-approval policy:** A written, tool-enforced document stating which automated checks must pass before each promotion and which humans may authorize manual approval gates.
- **GitOps:** A delivery posture where the desired state of deployed infrastructure and applications is declared in a Git repository, and a reconciler continuously converges the live system to match.
- **Golden path:** The well-maintained, opinionated, self-service route through an organization's tooling that makes the safe, fast default easy for teams to adopt.
- **Hermetic build:** A build that runs with fully controlled inputs and no outbound network access; all dependencies are pre-fetched and pinned, eliminating external variability.
- **Immutability:** The property of an artifact or artifact tag that once written under a given identifier, it cannot be overwritten; guarantees that what you tested is provably what you deploy.
- **Least privilege:** The security principle that a pipeline identity, service account, or human role is granted the minimum access needed for its specific task — no more.
- **Pipeline-as-code:** The practice of expressing a CI/CD pipeline as a version-controlled file that lives alongside the application code; makes pipelines reviewable, diffable, testable, and branch-aware.
- **Pipeline credential:** An identity (service account, OIDC token, API key) granted to a pipeline run to authenticate against external services; should follow least privilege per environment.
- **Pipeline template:** A reusable, parameterizable pipeline definition maintained by a platform team that encodes organizational standards teams adopt rather than reinvent.
- **Pinned dependency:** A dependency locked to an exact version (or digest) rather than a floating range; eliminates the class of failures where behavior changes because a transitive dependency updated.
- **Provenance:** A record of the origin and production process of an artifact — which commit, which toolchain, which pipeline run — used to reason about supply-chain integrity.
- **Pull-based reconciliation:** A GitOps pattern where the reconciler (running inside the cluster or environment) reads desired state from Git and converges the live system; the pipeline does not push changes directly.
- **Push-based deploy:** A deploy pattern where the pipeline directly writes the new state to the target environment rather than declaring desired state and waiting for a reconciler.
- **Quality gate:** An automated gate enforced by a measurable threshold — test coverage percentage, static analysis findings count, known CVE severity — that must be satisfied before promotion.
- **Reconciler:** A continuously-running process in a GitOps system that reads declared desired state from a Git repository and applies changes to the live environment to converge toward it.
- **Reproducibility:** The property of a build where any party can independently reproduce the identical output artifact from the same declared inputs; requires determinism, hermeticity, and pinning.
- **Rollback:** Reverting a system to a previously known-good state, either by redeploying an earlier artifact (push-based) or by reverting a commit in the config repository (GitOps).
- **Secret:** A credential, token, key, or other value that must not appear in plaintext in version control, pipeline logs, or any unprotected storage.
- **Secret injection:** The pattern of fetching a secret from an approved store at pipeline runtime and making it available to the step that needs it — never storing it in the pipeline definition.
- **Secret store:** A dedicated, access-controlled system for storing and auditing access to secrets; provides runtime injection, access logging, and rotation support.
- **Supply-chain integrity:** The property that every artifact in the delivery path can be traced to its declared source and verified to have been produced by an uncompromised process.
- **Trust-eroder:** Any recurring pipeline behavior — false positives, flaky steps, gates that are routinely bypassed — that trains engineers to distrust the pipeline's verdicts.
- **Verify the docs:** The discipline of confirming operational assumptions against current documentation for each tool rather than relying on remembered defaults or behaviors that may have changed.

---

## Going deeper

**Read:**
- The supply-chain security depth started in rung 9 continues into SLSA (Supply-chain Levels for Software Artifacts), a framework that defines increasingly stringent requirements for provenance, hermeticity, and isolation. The SLSA specification (slsa.dev) is the primary reference; read it for the specific technical requirements at each level rather than relying on summaries.
- For GitOps reconciler mechanics and the nuances of push-vs-pull, the OpenGitOps principles document is the foundation. For a specific reconciler, verify current documentation — the operational model, supported resource types, and health-check mechanisms shift meaningfully across major versions.
- For secrets management, your cloud provider's documentation on workload identity and OIDC federation is the starting point. The specific token lifetimes, audience claims, and federation configuration are details that must be verified, not remembered.

**Practice:**
- Take a real pipeline in your organization and apply the diagnostic sequence from this lesson: measure where wall-clock time goes, categorize flaky failures by root cause, identify what trust-eroding events have occurred in the last quarter. Produce a written diagnosis-and-cure. Implement one fix at a time and measure its effect before the next.
- Write a gate-and-approval policy for a real service. Have the engineers who own the service review it for accuracy. Identify which requirements are enforced by tooling today and which exist only as documentation. Close each gap.
- Build a minimal pipeline template that enforces one non-negotiable (secrets injection, or provenance attestation) and exposes one extension point. Have a second team attempt to adopt it without your assistance and observe where they get stuck.

**Bridge to capstone synthesis:**
Rung 10 is the integration point. Every previous rung is a component of what the architect assembles: the conveyor belt (rung 1), the staged gates (rung 2), pipeline-as-code (rung 3), build-once-promote-many (rung 4), caching and versioning (rung 5), secrets and deliberate gates (rung 6), the posture distinctions (rung 7), environment promotion and GitOps (rung 8), reproducibility and provenance (rung 9). The architect does not invent new primitives — the architect assembles these primitives into a coherent, documented, maintained system that a new team can walk into and use well on day one.

The capstone question to hold: given your current organization's size, culture, and risk profile, what is the minimum platform you could build that would raise the floor for every team without becoming a ceiling for any of them? Start smaller than you think. A two-page policy, a one-file template, and a registry with immutability enabled is already more than most organizations have. Ship the platform the way you ship software: incrementally, measurably, with a feedback loop.
