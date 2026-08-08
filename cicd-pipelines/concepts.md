# CI/CD Pipelines — Continuous Integration & Delivery: The CONCEPTS Ladder

A CI/CD pipeline is the machine that stands between a commit and a user. Its job is to take a change someone just made and carry it — automatically, repeatably, and safely — through building, verifying, and eventually releasing it, so that shipping software is an engineered conveyor belt rather than a manual ceremony performed carefully by hand. This ladder is about pipeline design *as a discipline*, deliberately above any one tool: the same principles hold whether your pipeline is written for GitHub Actions, GitLab CI, Jenkins, or something newer. The organizing insight is that a pipeline produces a single deployable thing — an *artifact* — once, and then everything downstream is about moving that exact artifact toward production with as much speed as you can manage and as much safety as you must keep. We climb from understanding the conveyor belt at all, through stages and pipeline-as-code, to the build-once-promote-many artifact discipline, then speed and caching, secrets and gates, the precise meanings of CI versus continuous delivery versus continuous deployment, environment promotion and GitOps, reproducibility and trust, and finally designing the whole thing as a platform for an organization. Each rung leans on the ones before it: you cannot promote an artifact (rung 4) you haven't learned to build as a stage (rung 2); you cannot reason about continuous deployment (rung 7) without gates (rung 6); you cannot make a pipeline trustworthy (rung 9) without first making it reproducible and fast (rung 5).

---

## 1. [Beginner] The Pipeline as a Conveyor Belt: Automating the Path to Production

**Cluster:** What a CI/CD pipeline is — an automated sequence triggered by a commit that carries a change through build, test, and deploy; the core feedback loop (commit → pipeline runs → red or green); the pipeline as a clean machine that is not your laptop; why "works on my machine" is a different claim than "the pipeline is green"; why automating this path catches problems earlier and makes shipping repeatable rather than a manual ritual.

Before pipelines, shipping software meant a person following a checklist: pull the code, build it by hand, run whatever tests they remembered, copy files to a server, and hope. Every step was a place to forget something, and every release depended on the care of whoever happened to be doing it. A CI/CD pipeline replaces that ritual with a machine: a defined sequence of steps that some event — usually a commit or a pull request — triggers automatically, and that reports a single clear verdict at the end, pass or fail. The deepest thing to internalize at this rung is that the pipeline runs somewhere that is *not your machine* — a fresh, controlled environment with none of your local leftovers — which is exactly why it is trustworthy and exactly why "it worked locally" and "the pipeline is green" are genuinely different statements. The pipeline is the conveyor belt; your commit is the thing placed on it; and the value is that the belt does the same thing every time, no matter who pushed the change.

**Handle:** Take any small project with a build and a test command, set up a pipeline that runs automatically on every push, and push one commit that passes and one that deliberately breaks — then narrate from the pipeline logs which step ran, where it turned red, and why the result is independent of your local machine.

---

## 2. [Beginner] Build, Test, Deploy: The Stages and Why Their Order Matters

**Cluster:** The canonical build→test→deploy spine; each stage as a unit that consumes an input and produces an output; gates between stages where a failure stops the line; ordering cheap/fast checks before expensive ones so the common failure is caught early and cheaply; the rule that a later stage shouldn't redo an earlier stage's work; the seed of "test the thing you ship."

A pipeline is not one undifferentiated blob of automation — it is a sequence of *stages*, each with a clear job. The canonical spine is build, then test, then deploy: turn source into a runnable thing, verify that thing behaves, then put it somewhere. Between each stage sits a gate: if the build fails there is nothing to test, and if the tests fail there is nothing safe to deploy, so a failure stops the conveyor belt rather than letting a broken change roll forward. The ordering is not arbitrary. You arrange stages so the cheapest, fastest checks run first — a thirty-second lint or compile that catches the most common mistake should not wait behind a twenty-minute end-to-end suite — because the whole economy of a pipeline is "fail fast, fail cheap." The other idea planted here, which the rest of the ladder will grow, is that the artifact built in the build stage is the thing tested in the test stage and deployed in the deploy stage: rebuilding between stages quietly breaks the chain of evidence that what you tested is what you ship.

```mermaid
flowchart TD
    A[Commit] --> B[Build]
    B -->|pass| C[Test]
    B -->|fail| X["Stop, nothing to test"]
    C -->|pass| D[Deploy]
    C -->|fail| Y["Stop, nothing safe to deploy"]
```
*A failure at any gate stops the belt rather than letting a broken change roll forward.*

**Handle:** Take a pipeline and draw its stages as an ordered diagram, labeling for each stage what it consumes and what it produces, where the gate is, and one reason its position in the order is correct (e.g., "this fast check runs before that slow one so the common failure is caught in seconds").

---

## 3. [Novice] Pipeline as Code: The Pipeline Lives in the Repo

**Cluster:** Defining the pipeline in a version-controlled file beside the application code rather than clicking through a UI; why that makes it reviewable, diffable, revertible, and branch-aware; structuring into stages and steps and parameterizing sensibly; avoiding copy-paste duplication of job logic; what belongs in the file (structure, commands) versus what does not (secrets, environment specifics); reproducing the pipeline from the repository alone.

There are two ways a pipeline can exist. One is as settings configured by clicking around in a web console — invisible, unversioned, and changeable by anyone with access, with no record of who changed what or why. The other is *pipeline-as-code*: the pipeline is a file in the repository, right next to the code it builds. This is not a stylistic preference; it changes what the pipeline *is*. A pipeline-as-code is reviewed in the same pull request as the change it serves, so a reviewer sees both the code and how it will be built and shipped. It is diffable, so you can see exactly what changed. It is revertible, so a bad pipeline change rolls back like any other commit. And it is branch-aware, so the pipeline that runs on a branch is the pipeline that branch's author intended, which makes experiments safe. The discipline at this rung is structural: break the file into clear stages and steps, parameterize the things that legitimately vary, refuse to copy-paste the same job logic into ten places, and keep the things that must not live in source — secrets, per-environment URLs and credentials — out of the file, injected from elsewhere at run time.

**Handle:** Convert a pipeline (or author a new one) as a version-controlled file structured into named stages and steps, then make and review a one-line change to it through a pull request — demonstrating that the change is diffable and revertible — and list which things you deliberately kept out of the file and why.

---

## 4. [Novice] The Artifact: Build Once, Promote Many

**Cluster:** The deployable artifact as the pipeline's central output (container image, versioned package, tarball, compiled bundle); build-once-promote-many — build the artifact a single time, then move that identical artifact through every environment; why rebuilding per environment reintroduces "is it the same thing we tested?" risk; immutability and content addressing (digest); a simple promotion flow where staging and production pull the same artifact by version or digest.

This is the rung the whole delivery half of CI/CD turns on. When the build stage finishes, it has produced one concrete thing — a container image, a versioned package, a compiled bundle, a tarball — and that thing is the *artifact*: the unit you actually deploy. The cardinal discipline is **build once, promote many**: you build that artifact a single time, and then every environment downstream — testing, staging, production — receives the *exact same* artifact, byte for byte, rather than rebuilding from source at each stage. The reason is brutal and simple. If you rebuild for production, production is running something that was never tested, because even small differences (a dependency that floated to a new version, a different build machine, a clock-dependent step) mean the production build is not the staging build. Building once and promoting closes that gap: what you tested is provably what you ship. This is why artifacts should be *immutable* — never modified after creation — and why content-addressing them by a digest (a hash of their contents) lets every environment assert "I am running exactly this, and I can prove it." Promotion then becomes a matter of pointing the next environment at the same version or digest, not kicking off a new build.

```mermaid
flowchart LR
    S[Source commit] --> B[Build once]
    B --> A["Artifact<br/>(immutable, digest-addressed)"]
    A --> T[Testing]
    A --> St[Staging]
    A --> P[Production]
```
*One build, one artifact, promoted unchanged into every environment — never rebuilt per stage.*

**Handle:** For one service, identify its deployable artifact, build it exactly once with a version tied to its commit, and write the promotion flow showing staging and production both consuming that identical artifact by version or digest — with a sentence on what risk would return if you rebuilt instead of promoted.

---

## 5. [Intermediate] Versioning, Caching, and a Fast Pipeline

**Cluster:** Deterministic artifact versioning tied to a commit so any build is traceable to its source; caching to speed dependency installs and incremental builds; a cache as a best-effort, regenerable shortcut — not a source of truth — and poisoned/stale caches as a real failure mode; finding the critical path; parallelizing independent work and splitting slow stages; the cache-vs-artifact distinction (disposable vs durable/deliverable); the fan-out-cost vs wall-clock trade-off.

A correct pipeline that nobody waits for gets bypassed, so speed is a first-class concern — but speed pursued carelessly destroys trust, so this rung is about going faster *without lying*. Two tools dominate. First, **versioning**: every artifact gets a version deterministically derived from its source (typically tied to the commit), so that any running build can be traced back to the exact code that produced it — a non-negotiable foundation for promotion and for debugging "what's actually deployed?" Second, **caching**: dependency installs and incremental compilation are often the slowest, most repetitive parts of a build, and a cache lets a run reuse work a previous run already did. The essential mental model is that a cache is a *best-effort, disposable shortcut* — it can be empty, it can be wrong, and a poisoned or stale cache that silently feeds bad inputs into a build is one of the nastiest failure modes in CI precisely because it makes a broken build look fine. This is why a cache must never be confused with an artifact: the artifact is the durable deliverable you intend to keep and ship; the cache is scratch space you could delete at any moment and regenerate. Beyond caching, you make a pipeline fast by finding its *critical path* — the longest dependency chain of stages — and attacking it: parallelize independent jobs, split a monolithic slow stage, and weigh the cost of fanning out across many runners against the wall-clock time you save.

**Handle:** Take a slow pipeline, give its artifact a commit-derived version, add a dependency cache keyed so it invalidates correctly, and identify the critical path — then parallelize or split at least one stage and record the before/after wall-clock time, noting one way the cache could have gone stale and how your key prevents it.

---

## 6. [Intermediate] Secrets and Gates: Controlling What Flows Through

**Cluster:** Secrets in pipelines — never committed, injected at run time from a secret store, never baked into the artifact; how secrets leak (echoed to logs, captured in caches, exposed to untrusted pull-request runs) and masking/scoping to prevent it; least-privilege pipeline credentials and why a pipeline often holds more power than any person; gates — automated quality gates (tests, coverage, security scans) that must pass, and manual approval gates where a human signs off before a protected deploy.

A pipeline needs power — it can read source, push artifacts, and deploy to production — which makes it one of the most privileged actors in your whole system and therefore one of the most attractive to attack and most dangerous to get wrong. Two intertwined concerns live here. **Secrets**: the pipeline needs credentials, but those must never be committed to source, never baked into the immutable artifact (where they'd ship to every environment and persist forever), and never allowed to leak. They leak in predictable ways — echoed into a build log, swept up into a cache, or exposed to a pull request from an untrusted fork that can run arbitrary code — so the defenses are equally predictable: inject secrets at run time from a real secret store, mask them in logs, and scope each credential to the minimum it needs (least privilege), because a pipeline credential is often more powerful than any single engineer's. **Gates**: a gate is a checkpoint that something must clear to proceed. Some gates are *automated quality gates* — the test suite, a coverage threshold, a security scan — that mechanically pass or fail. Others are *manual approval gates* — a human must explicitly sign off before, say, a deploy to production — and deciding which gates to place where, and which require a person, is a core design choice that trades speed against control.

```mermaid
flowchart TD
    Build --> Q1{"Automated quality gate<br/>(tests, coverage, scans)"}
    Q1 -->|fail| Stop1["Pipeline stops"]
    Q1 -->|pass| Q2{"Manual approval gate<br/>(human sign-off)"}
    Q2 -->|rejected| Stop2["Deploy blocked"]
    Q2 -->|approved| Deploy["Deploy to production"]
```
*An automated gate fails mechanically; a manual gate waits for a human decision before a protected deploy.*

**Handle:** For one pipeline, route a required secret in from a secret store (not the repo), confirm it is masked in logs and scoped to least privilege, then place one automated quality gate and one manual approval gate — and write a sentence each on what each gate blocks and why a human is or isn't in the loop.

---

## 7. [Advanced] CI vs Continuous Delivery vs Continuous Deployment: Saying What You Actually Do

**Cluster:** Continuous integration (frequent merges to a shared branch, each verified by the pipeline) and its preconditions (trunk-based development, fast feedback); continuous delivery (every green build is releasable; deploy is a one-click human decision); continuous deployment (every green build is automatically released, no human in the loop); the preconditions each demands (test maturity, safe-deploy machinery, rollback); advising which rung fits an org's risk tolerance and blast radius; the gap between what orgs claim and what they practice.

These three terms get used interchangeably and they are not interchangeable; an advanced practitioner says exactly which one is meant. **Continuous integration** is about the *merge*: everyone integrates their work into a shared branch frequently — at least daily — and every integration is verified by the pipeline, so divergence and integration pain stay small. Its preconditions are trunk-based development and feedback fast enough that people merge often instead of hoarding long-lived branches. **Continuous delivery** is about *readiness*: every green build is in a releasable state and could be deployed to production at the push of a button — but a human still chooses when to push it. Its precondition is a verification suite trustworthy enough that "green" really means "shippable," plus the safe-deploy machinery to act on the decision. **Continuous deployment** goes one step further: every green build is released *automatically*, with no human in the loop — which demands a very high bar of automated confidence and fast, automatic rollback, because there is no human gate to catch what the tests missed. The advanced skill is twofold: knowing the preconditions each rung demands, and honestly diagnosing where an organization actually sits versus where it claims to sit, then advising which rung fits given its test maturity, risk tolerance, and how much damage a bad change could do.

**Handle:** For one organization or service, write a one-paragraph diagnosis stating which of the three it actually practices today (with evidence from how changes reach production), which it could reach next, and the specific precondition — test maturity, deploy safety, or rollback — that currently blocks the jump.

---

## 8. [Advanced] Environment Promotion and GitOps: Declaring Where Things Should Be

**Cluster:** Promotion across environments (dev→staging→production) as a deliberate, auditable event moving the same artifact with environment-specific config injected at deploy time; promotion vs rebuild; GitOps — desired state declared in a Git repo, a reconciler continuously converging the live system toward it; the repo as source of truth, deploys as merges, rollbacks as reverts; push-based deploys vs pull-based reconciliation and when each fits.

Once you build once and promote (rung 4) and you understand gates (rung 6), you can design the full flow of an artifact across environments. **Promotion** is moving a specific artifact version from one environment to the next — dev to staging to production — as a deliberate, recorded event, with the artifact held constant and only the *environment-specific configuration* (URLs, scaling, feature targeting) injected at deploy time. Promotion is emphatically not a rebuild; it is a decision to advance something already built and already tested. **GitOps** is the modern way to make this auditable and self-correcting: instead of a pipeline imperatively pushing changes into an environment, you *declare* the desired state of each environment — which artifact version, which config — in a Git repository, and a *reconciler* running near the environment continuously compares the live state to the declared state and converges the live system toward what the repo says. The consequences are elegant: the repository becomes the single source of truth for what should be running, a deploy becomes a merge (change the declared version, the reconciler rolls it out), a rollback becomes a revert, and drift (someone changing production by hand) gets detected and corrected. This is *pull-based* reconciliation, and it contrasts with *push-based* deploys where the pipeline reaches into the environment directly; each fits different situations, and knowing when to use which is the judgment this rung builds.

```mermaid
flowchart LR
    subgraph Push-based
        P1[Pipeline] -->|pushes deploy| E1[Environment]
    end
    subgraph "Pull-based, GitOps"
        G["Git repo<br/>(desired state)"] --> R[Reconciler]
        R -->|converges| E2[Environment]
    end
```
*Push-based deploys reach into the environment directly; GitOps has a reconciler continuously pull the environment toward what the repo declares.*

**Handle:** Design a promotion flow for one service that advances a single artifact version dev→staging→production with config injected per environment, then express the production environment's desired state declaratively as it would live in a GitOps repo — and write one sentence each on how a deploy, a rollback, and a detected drift would play out.

---

## 9. [Expert] Reproducible, Trustworthy Pipelines: Making Green Mean Something

**Cluster:** Determinism — pinned dependencies and toolchains, hermetic or near-hermetic builds, controlled inputs — so the same commit yields the same artifact and a pass stays a pass for the same reasons; provenance and supply-chain integrity (where the artifact came from, what produced it, signing and attestation); the liability of an unsigned artifact of unknown origin; diagnosing trust-eroders — flaky steps gating releases, nondeterministic builds, caches that hide breakage, pipelines that pass for reasons unrelated to correctness.

At the expert level the question stops being "does the pipeline run?" and becomes "do I believe its green checkmark?" Trust rests on two pillars. The first is **reproducibility**: if the same commit can produce different artifacts on different days — because a dependency floated, a toolchain version drifted, or the build pulled an uncontrolled input from the network — then a passing build is not evidence of anything durable, because tomorrow's build of the same code might fail or ship something subtly different. The defenses are pinning (lock dependency and toolchain versions exactly), hermeticity (control the build's inputs so it doesn't reach out to a changing world), and determinism in general, so that "the same commit yields the same artifact" is a guarantee rather than a hope. The second pillar is **provenance**: knowing where an artifact came from and what produced it, captured as signed attestations, so that you can verify an artifact was built by your pipeline from your source and was not tampered with afterward — because an unsigned artifact of unknown origin is exactly the gap a supply-chain attack drives through. The expert's daily work is hunting the things that quietly erode trust: a flaky step that fails one run in twenty and trains everyone to "just re-run it," a nondeterministic build, a cache that serves a stale dependency and hides a real break, a test suite that passes for reasons unrelated to whether the code is correct. Each of these turns a green build into a comforting lie, and the expert designs them out.

**Handle:** Audit one pipeline for reproducibility and trust: identify an uncontrolled input or unpinned dependency and pin it, name one source of nondeterminism and one trust-eroder (flaky step, trust-hiding cache, irrelevant-but-passing check), and add or specify a provenance/signing step — explaining for each what "green" now proves that it didn't before.

---

## 10. [Master] The Architect: CI/CD as an Organizational Platform

**Cluster:** Designing CI/CD as a platform/golden path for many teams rather than per-team bespoke pipelines; the standards — pipeline-as-code templates, build-once-promote-many with a real artifact registry, secrets-management integration, gate-and-approval policy, an explicit CI/CD/GitOps posture; codifying trade-offs (speed vs thoroughness, automation vs human gates, central control vs team autonomy, reproducibility cost vs mystery-failure cost); diagnosing slow/flaky/distrusted pipelines and re-engineering until shipping is boring; verifying current docs before betting a release on a remembered detail.

The architect's job is to make the safe, fast path the *default* for an entire organization, so that a new team gets a good pipeline by following a paved road rather than by reinventing build-once-promote-many, secret handling, and gates from scratch (and getting some of them wrong). This means building a **platform**: a pipeline-as-code template or golden path teams adopt; a real artifact registry that enforces the build-once-promote-many discipline; a secrets-management integration so no team is tempted to paste a credential into a YAML file; a written gate-and-approval policy that says what must pass automatically and who may approve a protected deploy; and a declared organizational posture on CI versus continuous delivery versus continuous deployment and on whether deploys are push-based or GitOps-reconciled. Equally, the architect makes the **trade-offs explicit** instead of leaving them as tribal folklore: speed versus thoroughness, how much to automate versus where to keep a human gate, central control versus team autonomy, and the up-front cost of reproducibility versus the recurring cost of mystery failures. The capstone is diagnostic and cultural: an organization whose pipelines are slow, flaky, and distrusted has a *systems* problem, and the architect re-engineers it — templates, caching, parallelism, determinism, provenance, sane gates — until shipping is boring, which is the highest compliment a delivery system can earn. And because every CI system, registry, secret store, and reconciler shifts its defaults and limits over time, the architect treats a remembered detail as a hypothesis and verifies the current documentation before betting a release on it.

**Handle:** Produce an architect's blueprint for one organization: the platform components (pipeline template, artifact registry, secrets integration, gate/approval policy, declared CI-CD-GitOps posture), the explicit trade-offs you chose and why, and a concrete diagnosis-and-cure for one existing instance of a slow, flaky, or distrusted pipeline.
