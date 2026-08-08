Cicd Pipelines. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/high-level-lesson.md)
5. [Pipeline As Conveyor Belt](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L01-pipeline-as-conveyor-belt.md)
6. [Build Test Deploy Stages](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L02-build-test-deploy-stages.md)
7. [Pipeline As Code](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L03-pipeline-as-code.md)
8. [Artifact Build Once Promote Many](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L04-artifact-build-once-promote-many.md)
9. [Versioning Caching Fast Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L05-versioning-caching-fast-pipeline.md)
10. [Secrets And Gates](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L06-secrets-and-gates.md)
11. [Ci Vs Delivery Vs Deployment](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L07-ci-vs-delivery-vs-deployment.md)
12. [Environment Promotion And Gitops](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L08-environment-promotion-and-gitops.md)
13. [Reproducible Trustworthy Pipelines](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L09-reproducible-trustworthy-pipelines.md)
14. [Architecting Cicd As A Platform](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/lessons/L10-architecting-cicd-as-a-platform.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/cicd-pipelines/dictionary.md)


Part 1. Index.

CI/CD Pipelines, Continuous Integration & Delivery.
From a commit to a user, safely: pipeline design as a discipline, build once, promote many, and make the green checkmark mean something.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the pipeline as a conveyor belt: automating the path to production
L02: build, test, deploy: the stages and why their order matters
L03: pipeline as code: the pipeline lives in the repo
L04: the artifact: build once, promote many
L05: versioning, caching, and a fast pipeline
L06: secrets and gates: controlling what flows through
L07: ci vs continuous delivery vs continuous deployment: saying what you actually do
L08: environment promotion and gitops: declaring where things should be
L09: reproducible, trustworthy pipelines: making green mean something
L10: the architect: ci/cd as an organizational platform


Part 2. Rubric.

CI/CD Pipelines, Continuous Integration & Delivery: Self Assessment Rubric (1, 10).

Rate yourself honestly. Each level is a concrete capability threshold, not a measure of how many tool names you recognize. The test is whether you could do the thing on a real pipeline, under time pressure, with a teammate watching, not whether you have read about it. A pipeline is judged by what it does on a bad day: when the build is slow, when a flaky step blocks a release, when a secret leaks into a log, when an artifact that passed staging behaves differently in production. If you can only describe a capability rather than execute it when the pipeline is on fire, you are one level below where you'd like to place yourself. This guide is deliberately vendor agnostic: it tests whether you understand pipeline design, the stages, the artifact, the promotion, the gates, above any particular CI system, so a level claimed here should hold whether the YAML says Actions, GitLab, Jenkins, or something else.
Note on specifics: CI/CD systems, artifact registries, secret stores, and GitOps reconcilers change their syntax, defaults, limits, and security models frequently. This rubric stays deliberately qualitative, it names patterns (build once promote many, pipeline as code, quality gates, pull based reconciliation) rather than specific product flags, runner limits, or version numbers. When a decision hinges on a precise detail (a particular system's secret masking behavior, a registry's immutability guarantees, a reconciler's drift detection interval), verify the current documentation before relying on it.


Part 3. Concepts.

CI/CD Pipelines, Continuous Integration & Delivery: The CONCEPTS Ladder.

A CI/CD pipeline is the machine that stands between a commit and a user. Its job is to take a change someone just made and carry it, automatically, repeatably, and safely, through building, verifying, and eventually releasing it, so that shipping software is an engineered conveyor belt rather than a manual ceremony performed carefully by hand. This ladder is about pipeline design as a discipline, deliberately above any one tool: the same principles hold whether your pipeline is written for GitHub Actions, GitLab CI, Jenkins, or something newer. The organizing insight is that a pipeline produces a single deployable thing, an artifact, once, and then everything downstream is about moving that exact artifact toward production with as much speed as you can manage and as much safety as you must keep. We climb from understanding the conveyor belt at all, through stages and pipeline as code, to the build once promote many artifact discipline, then speed and caching, secrets and gates, the precise meanings of CI versus continuous delivery versus continuous deployment, environment promotion and GitOps, reproducibility and trust, and finally designing the whole thing as a platform for an organization. Each rung leans on the ones before it: you cannot promote an artifact (rung 4) you haven't learned to build as a stage (rung 2); you cannot reason about continuous deployment (rung 7) without gates (rung 6); you cannot make a pipeline trustworthy (rung 9) without first making it reproducible and fast (rung 5).
Beginner The Pipeline as a Conveyor Belt: Automating the Path to Production.

Cluster: What a CI/CD pipeline is, an automated sequence triggered by a commit that carries a change through build, test, and deploy; the core feedback loop (commit becomes pipeline runs becomes red or green); the pipeline as a clean machine that is not your laptop; why "works on my machine" is a different claim than "the pipeline is green"; why automating this path catches problems earlier and makes shipping repeatable rather than a manual ritual.

Before pipelines, shipping software meant a person following a checklist: pull the code, build it by hand, run whatever tests they remembered, copy files to a server, and hope. Every step was a place to forget something, and every release depended on the care of whoever happened to be doing it. A CI/CD pipeline replaces that ritual with a machine: a defined sequence of steps that some event, usually a commit or a pull request, triggers automatically, and that reports a single clear verdict at the end, pass or fail. The deepest thing to internalize at this rung is that the pipeline runs somewhere that is not your machine, a fresh, controlled environment with none of your local leftovers, which is exactly why it is trustworthy and exactly why "it worked locally" and "the pipeline is green" are genuinely different statements. The pipeline is the conveyor belt; your commit is the thing placed on it; and the value is that the belt does the same thing every time, no matter who pushed the change.

Handle: Take any small project with a build and a test command, set up a pipeline that runs automatically on every push, and push one commit that passes and one that deliberately breaks, then narrate from the pipeline logs which step ran, where it turned red, and why the result is independent of your local machine.
Beginner Build, Test, Deploy: The Stages and Why Their Order Matters.

Cluster: The canonical build becomes test becomes deploy spine; each stage as a unit that consumes an input and produces an output; gates between stages where a failure stops the line; ordering cheap/fast checks before expensive ones so the common failure is caught early and cheaply; the rule that a later stage shouldn't redo an earlier stage's work; the seed of "test the thing you ship."

A pipeline is not one undifferentiated blob of automation, it is a sequence of stages, each with a clear job. The canonical spine is build, then test, then deploy: turn source into a runnable thing, verify that thing behaves, then put it somewhere. Between each stage sits a gate: if the build fails there is nothing to test, and if the tests fail there is nothing safe to deploy, so a failure stops the conveyor belt rather than letting a broken change roll forward. The ordering is not arbitrary. You arrange stages so the cheapest, fastest checks run first, a thirty second lint or compile that catches the most common mistake should not wait behind a twenty minute end to end suite, because the whole economy of a pipeline is "fail fast, fail cheap." The other idea planted here, which the rest of the ladder will grow, is that the artifact built in the build stage is the thing tested in the test stage and deployed in the deploy stage: rebuilding between stages quietly breaks the chain of evidence that what you tested is what you ship.

A failure at any gate stops the belt rather than letting a broken change roll forward.

Handle: Take a pipeline and draw its stages as an ordered diagram, labeling for each stage what it consumes and what it produces, where the gate is, and one reason its position in the order is correct (e.g., "this fast check runs before that slow one so the common failure is caught in seconds").
Novice Pipeline as Code: The Pipeline Lives in the Repo.

Cluster: Defining the pipeline in a version controlled file beside the application code rather than clicking through a UI; why that makes it reviewable, diffable, revertible, and branch aware; structuring into stages and steps and parameterizing sensibly; avoiding copy paste duplication of job logic; what belongs in the file (structure, commands) versus what does not (secrets, environment specifics); reproducing the pipeline from the repository alone.

There are two ways a pipeline can exist. One is as settings configured by clicking around in a web console, invisible, unversioned, and changeable by anyone with access, with no record of who changed what or why. The other is pipeline as code: the pipeline is a file in the repository, right next to the code it builds. This is not a stylistic preference; it changes what the pipeline is. A pipeline as code is reviewed in the same pull request as the change it serves, so a reviewer sees both the code and how it will be built and shipped. It is diffable, so you can see exactly what changed. It is revertible, so a bad pipeline change rolls back like any other commit. And it is branch aware, so the pipeline that runs on a branch is the pipeline that branch's author intended, which makes experiments safe. The discipline at this rung is structural: break the file into clear stages and steps, parameterize the things that legitimately vary, refuse to copy paste the same job logic into ten places, and keep the things that must not live in source, secrets, per environment URLs and credentials, out of the file, injected from elsewhere at run time.

Handle: Convert a pipeline (or author a new one) as a version controlled file structured into named stages and steps, then make and review a one line change to it through a pull request, demonstrating that the change is diffable and revertible, and list which things you deliberately kept out of the file and why.
Novice The Artifact: Build Once, Promote Many.

Cluster: The deployable artifact as the pipeline's central output (container image, versioned package, tarball, compiled bundle); build once promote many, build the artifact a single time, then move that identical artifact through every environment; why rebuilding per environment reintroduces "is it the same thing we tested?" risk; immutability and content addressing (digest); a simple promotion flow where staging and production pull the same artifact by version or digest.

This is the rung the whole delivery half of CI/CD turns on. When the build stage finishes, it has produced one concrete thing, a container image, a versioned package, a compiled bundle, a tarball, and that thing is the artifact: the unit you actually deploy. The cardinal discipline is build once, promote many: you build that artifact a single time, and then every environment downstream, testing, staging, production, receives the exact same artifact, byte for byte, rather than rebuilding from source at each stage. The reason is brutal and simple. If you rebuild for production, production is running something that was never tested, because even small differences (a dependency that floated to a new version, a different build machine, a clock dependent step) mean the production build is not the staging build. Building once and promoting closes that gap: what you tested is provably what you ship. This is why artifacts should be immutable, never modified after creation, and why content addressing them by a digest (a hash of their contents) lets every environment assert "I am running exactly this, and I can prove it." Promotion then becomes a matter of pointing the next environment at the same version or digest, not kicking off a new build.

One build, one artifact, promoted unchanged into every environment, never rebuilt per stage.

Handle: For one service, identify its deployable artifact, build it exactly once with a version tied to its commit, and write the promotion flow showing staging and production both consuming that identical artifact by version or digest, with a sentence on what risk would return if you rebuilt instead of promoted.
Intermediate Versioning, Caching, and a Fast Pipeline.

Cluster: Deterministic artifact versioning tied to a commit so any build is traceable to its source; caching to speed dependency installs and incremental builds; a cache as a best effort, regenerable shortcut, not a source of truth, and poisoned/stale caches as a real failure mode; finding the critical path; parallelizing independent work and splitting slow stages; the cache vs artifact distinction (disposable vs durable/deliverable); the fan out cost vs wall clock trade off.

A correct pipeline that nobody waits for gets bypassed, so speed is a first class concern, but speed pursued carelessly destroys trust, so this rung is about going faster without lying. Two tools dominate. First, versioning: every artifact gets a version deterministically derived from its source (typically tied to the commit), so that any running build can be traced back to the exact code that produced it, a non negotiable foundation for promotion and for debugging "what's actually deployed?" Second, caching: dependency installs and incremental compilation are often the slowest, most repetitive parts of a build, and a cache lets a run reuse work a previous run already did. The essential mental model is that a cache is a best effort, disposable shortcut, it can be empty, it can be wrong, and a poisoned or stale cache that silently feeds bad inputs into a build is one of the nastiest failure modes in CI precisely because it makes a broken build look fine. This is why a cache must never be confused with an artifact: the artifact is the durable deliverable you intend to keep and ship; the cache is scratch space you could delete at any moment and regenerate. Beyond caching, you make a pipeline fast by finding its critical path, the longest dependency chain of stages, and attacking it: parallelize independent jobs, split a monolithic slow stage, and weigh the cost of fanning out across many runners against the wall clock time you save.

Handle: Take a slow pipeline, give its artifact a commit derived version, add a dependency cache keyed so it invalidates correctly, and identify the critical path, then parallelize or split at least one stage and record the before/after wall clock time, noting one way the cache could have gone stale and how your key prevents it.
Intermediate Secrets and Gates: Controlling What Flows Through.

Cluster: Secrets in pipelines, never committed, injected at run time from a secret store, never baked into the artifact; how secrets leak (echoed to logs, captured in caches, exposed to untrusted pull request runs) and masking/scoping to prevent it; least privilege pipeline credentials and why a pipeline often holds more power than any person; gates, automated quality gates (tests, coverage, security scans) that must pass, and manual approval gates where a human signs off before a protected deploy.

A pipeline needs power, it can read source, push artifacts, and deploy to production, which makes it one of the most privileged actors in your whole system and therefore one of the most attractive to attack and most dangerous to get wrong. Two intertwined concerns live here. Secrets: the pipeline needs credentials, but those must never be committed to source, never baked into the immutable artifact (where they'd ship to every environment and persist forever), and never allowed to leak. They leak in predictable ways, echoed into a build log, swept up into a cache, or exposed to a pull request from an untrusted fork that can run arbitrary code, so the defenses are equally predictable: inject secrets at run time from a real secret store, mask them in logs, and scope each credential to the minimum it needs (least privilege), because a pipeline credential is often more powerful than any single engineer's. Gates: a gate is a checkpoint that something must clear to proceed. Some gates are automated quality gates, the test suite, a coverage threshold, a security scan, that mechanically pass or fail. Others are manual approval gates, a human must explicitly sign off before, say, a deploy to production, and deciding which gates to place where, and which require a person, is a core design choice that trades speed against control.

An automated gate fails mechanically; a manual gate waits for a human decision before a protected deploy.

Handle: For one pipeline, route a required secret in from a secret store (not the repo), confirm it is masked in logs and scoped to least privilege, then place one automated quality gate and one manual approval gate, and write a sentence each on what each gate blocks and why a human is or isn't in the loop.
Advanced CI vs Continuous Delivery vs Continuous Deployment: Saying What You Actually Do.

Cluster: Continuous integration (frequent merges to a shared branch, each verified by the pipeline) and its preconditions (trunk based development, fast feedback); continuous delivery (every green build is releasable; deploy is a one click human decision); continuous deployment (every green build is automatically released, no human in the loop); the preconditions each demands (test maturity, safe deploy machinery, rollback); advising which rung fits an org's risk tolerance and blast radius; the gap between what orgs claim and what they practice.

These three terms get used interchangeably and they are not interchangeable; an advanced practitioner says exactly which one is meant. Continuous integration is about the merge: everyone integrates their work into a shared branch frequently, at least daily, and every integration is verified by the pipeline, so divergence and integration pain stay small. Its preconditions are trunk based development and feedback fast enough that people merge often instead of hoarding long lived branches. Continuous delivery is about readiness: every green build is in a releasable state and could be deployed to production at the push of a button, but a human still chooses when to push it. Its precondition is a verification suite trustworthy enough that "green" really means "shippable," plus the safe deploy machinery to act on the decision. Continuous deployment goes one step further: every green build is released automatically, with no human in the loop, which demands a very high bar of automated confidence and fast, automatic rollback, because there is no human gate to catch what the tests missed. The advanced skill is twofold: knowing the preconditions each rung demands, and honestly diagnosing where an organization actually sits versus where it claims to sit, then advising which rung fits given its test maturity, risk tolerance, and how much damage a bad change could do.

Handle: For one organization or service, write a one paragraph diagnosis stating which of the three it actually practices today (with evidence from how changes reach production), which it could reach next, and the specific precondition, test maturity, deploy safety, or rollback, that currently blocks the jump.
Advanced Environment Promotion and GitOps: Declaring Where Things Should Be.

Cluster: Promotion across environments (dev becomes staging becomes production) as a deliberate, auditable event moving the same artifact with environment specific config injected at deploy time; promotion vs rebuild; GitOps, desired state declared in a Git repo, a reconciler continuously converging the live system toward it; the repo as source of truth, deploys as merges, rollbacks as reverts; push based deploys vs pull based reconciliation and when each fits.

Once you build once and promote (rung 4) and you understand gates (rung 6), you can design the full flow of an artifact across environments. Promotion is moving a specific artifact version from one environment to the next, dev to staging to production, as a deliberate, recorded event, with the artifact held constant and only the environment specific configuration (URLs, scaling, feature targeting) injected at deploy time. Promotion is emphatically not a rebuild; it is a decision to advance something already built and already tested. GitOps is the modern way to make this auditable and self correcting: instead of a pipeline imperatively pushing changes into an environment, you declare the desired state of each environment, which artifact version, which config, in a Git repository, and a reconciler running near the environment continuously compares the live state to the declared state and converges the live system toward what the repo says. The consequences are elegant: the repository becomes the single source of truth for what should be running, a deploy becomes a merge (change the declared version, the reconciler rolls it out), a rollback becomes a revert, and drift (someone changing production by hand) gets detected and corrected. This is pull based reconciliation, and it contrasts with push based deploys where the pipeline reaches into the environment directly; each fits different situations, and knowing when to use which is the judgment this rung builds.

Push based deploys reach into the environment directly; GitOps has a reconciler continuously pull the environment toward what the repo declares.

Handle: Design a promotion flow for one service that advances a single artifact version dev becomes staging becomes production with config injected per environment, then express the production environment's desired state declaratively as it would live in a GitOps repo, and write one sentence each on how a deploy, a rollback, and a detected drift would play out.
Expert Reproducible, Trustworthy Pipelines: Making Green Mean Something.

Cluster: Determinism, pinned dependencies and toolchains, hermetic or near hermetic builds, controlled inputs, so the same commit yields the same artifact and a pass stays a pass for the same reasons; provenance and supply chain integrity (where the artifact came from, what produced it, signing and attestation); the liability of an unsigned artifact of unknown origin; diagnosing trust eroders, flaky steps gating releases, nondeterministic builds, caches that hide breakage, pipelines that pass for reasons unrelated to correctness.

At the expert level the question stops being "does the pipeline run?" and becomes "do I believe its green checkmark?" Trust rests on two pillars. The first is reproducibility: if the same commit can produce different artifacts on different days, because a dependency floated, a toolchain version drifted, or the build pulled an uncontrolled input from the network, then a passing build is not evidence of anything durable, because tomorrow's build of the same code might fail or ship something subtly different. The defenses are pinning (lock dependency and toolchain versions exactly), hermeticity (control the build's inputs so it doesn't reach out to a changing world), and determinism in general, so that "the same commit yields the same artifact" is a guarantee rather than a hope. The second pillar is provenance: knowing where an artifact came from and what produced it, captured as signed attestations, so that you can verify an artifact was built by your pipeline from your source and was not tampered with afterward, because an unsigned artifact of unknown origin is exactly the gap a supply chain attack drives through. The expert's daily work is hunting the things that quietly erode trust: a flaky step that fails one run in twenty and trains everyone to "just re run it," a nondeterministic build, a cache that serves a stale dependency and hides a real break, a test suite that passes for reasons unrelated to whether the code is correct. Each of these turns a green build into a comforting lie, and the expert designs them out.

Handle: Audit one pipeline for reproducibility and trust: identify an uncontrolled input or unpinned dependency and pin it, name one source of nondeterminism and one trust eroder (flaky step, trust hiding cache, irrelevant but passing check), and add or specify a provenance/signing step, explaining for each what "green" now proves that it didn't before.
Master The Architect: CI/CD as an Organizational Platform.

Cluster: Designing CI/CD as a platform/golden path for many teams rather than per team bespoke pipelines; the standards, pipeline as code templates, build once promote many with a real artifact registry, secrets management integration, gate and approval policy, an explicit CI/CD/GitOps posture; codifying trade offs (speed vs thoroughness, automation vs human gates, central control vs team autonomy, reproducibility cost vs mystery failure cost); diagnosing slow/flaky/distrusted pipelines and re engineering until shipping is boring; verifying current docs before betting a release on a remembered detail.

The architect's job is to make the safe, fast path the default for an entire organization, so that a new team gets a good pipeline by following a paved road rather than by reinventing build once promote many, secret handling, and gates from scratch (and getting some of them wrong). This means building a platform: a pipeline as code template or golden path teams adopt; a real artifact registry that enforces the build once promote many discipline; a secrets management integration so no team is tempted to paste a credential into a YAML file; a written gate and approval policy that says what must pass automatically and who may approve a protected deploy; and a declared organizational posture on CI versus continuous delivery versus continuous deployment and on whether deploys are push based or GitOps reconciled. Equally, the architect makes the trade offs explicit instead of leaving them as tribal folklore: speed versus thoroughness, how much to automate versus where to keep a human gate, central control versus team autonomy, and the up front cost of reproducibility versus the recurring cost of mystery failures. The capstone is diagnostic and cultural: an organization whose pipelines are slow, flaky, and distrusted has a systems problem, and the architect re engineers it, templates, caching, parallelism, determinism, provenance, sane gates, until shipping is boring, which is the highest compliment a delivery system can earn. And because every CI system, registry, secret store, and reconciler shifts its defaults and limits over time, the architect treats a remembered detail as a hypothesis and verifies the current documentation before betting a release on it.

Handle: Produce an architect's blueprint for one organization: the platform components (pipeline template, artifact registry, secrets integration, gate/approval policy, declared CI CD GitOps posture), the explicit trade offs you chose and why, and a concrete diagnosis and cure for one existing instance of a slow, flaky, or distrusted pipeline.


Part 4. High Level Lesson.

CI/CD Pipelines, Continuous Integration & Delivery: The Complete Mini Course.

A CI/CD pipeline is the machine standing between a commit and a user. Its job: take a change someone just made and carry it, automatically, repeatably, safely, through building, verifying, and eventually releasing it, so shipping software is an engineered conveyor belt rather than a manual ceremony. This lesson is about pipeline design as a discipline, deliberately above any one tool, GitHub Actions, GitLab CI, Jenkins, or whatever comes next all implement the same underlying pattern.

The organizing insight for the whole course: a pipeline produces a single deployable thing, an artifact, once, and everything downstream is about moving that exact artifact toward production with as much speed as you can manage and as much safety as you must keep. By the end you'll be able to: read and design a staged pipeline; keep the pipeline itself in version control; enforce build once promote many; make a pipeline fast without lying about safety; control secrets and gates; say precisely what your org's delivery practice actually is; design environment promotion and GitOps; make green builds trustworthy; and architect CI/CD as a platform for an entire organization.

How to use this lesson: Read it top to bottom once for the arc, then treat each level as a place to pause and ask questions out loud, "why does the order matter here," "what would break if I skipped this," "how does this connect to the level before it." The levels are cumulative: rung 4 needs rung 2's stage discipline, rung 7 needs rung 6's gates, rung 9 needs rung 5's fast but honest foundation.

The 10 Level Map.

Level 1, The Pipeline as a Conveyor Belt.

Capability: Explain what a CI/CD pipeline is in plain language, read a simple pipeline and name its stages, and understand why "it works on my machine" is not the same claim as "the pipeline is green."

Concepts in this cluster: what a CI/CD pipeline is; the core feedback loop (commit becomes pipeline runs becomes red or green); the pipeline as a clean machine that is not your laptop; why "works on my machine" differs from "the pipeline is green"; why automating this path catches problems earlier and makes shipping repeatable.

Teaching.

Before pipelines, shipping software meant a person following a checklist by hand, pull the code, build it, run whatever tests they remembered, copy files to a server, hope. Every step was a place to forget something. A CI/CD pipeline replaces the ritual with a machine: a defined sequence of steps that some event, usually a push or a pull request, triggers automatically, reporting a single clear verdict at the end: pass or fail.

The deepest thing to internalize here is the clean machine principle: the pipeline runs on a runner, a fresh container or VM the CI system provisions for this run alone. That machine has a known OS and toolchain, no leftover files, no environment variables except what you explicitly inject, no credentials unless you explicitly provide them, and it's discarded afterward. This is deliberate: it makes the pipeline an honest witness. If a build passes on a fresh machine with only what you've declared, you have real evidence it'll pass anywhere. Your laptop, by contrast, carries years of accumulated state, global packages, an old runtime version, a forgotten file, uncommitted edits. "Works on my machine" is not evidence of anything durable; the pipeline's clean environment is exactly what makes red/green meaningful.

Every pipeline run, regardless of tool, follows the same conceptual beats: trigger (a push/PR/tag fires); runner allocation (a fresh machine spins up); checkout (the exact committed tree at that SHA is fetched, not your local edits); install/prepare (dependencies are fetched, nothing is pre installed); build; test; report (a verdict, posted where the team can see it).

Under the hood, every step is a shell command, and the verdict is driven by exit codes, zero means success, any non zero means failure. The instant a step exits non zero, the runtime marks it failed and (by default) stops, it will not run the deploy step if tests failed. This is fail fast in its simplest form. It also explains a subtle trap: a script that swallows its own errors and always exits zero will look green even when something broke, the pipeline trusts the exit code, and if your script lies, the pipeline believes the lie.

The value of a feedback loop here is speed of discovery. Without a pipeline, "is this change broken?" might take hours or days to surface, after merge, after deploy, after someone notices. With a pipeline, you know within minutes, before the code goes anywhere, while you still have full context to fix it cheaply.

A red build is one where at least one step failed; the run stops advancing. A green build is one where every step exited zero, but internalize early that green means "the checks you configured passed," not "the software is correct." A pipeline with no tests, or thin tests, goes green on almost anything. Later levels build the richer set of checks that make green mean more.

Prove it: Take a small project with a build and test command, set up a pipeline that runs on every push, and push one commit that passes and one that deliberately breaks. Narrate from the logs which step ran, where it turned red, and why the result is independent of your local machine.

Level 2, Build, Test, Deploy: The Stages and Why Their Order Matters.

Capability: Describe the canonical build becomes test becomes deploy spine, explain why cheap fast checks precede expensive ones, and identify each stage's input, output, and gate.

Concepts in this cluster: the canonical build becomes test becomes deploy spine; each stage as a unit with a defined input and output; gates between stages that stop the line on failure; ordering cheap/fast checks before expensive ones; the rule that a later stage shouldn't redo an earlier stage's work; the seed of "test the thing you ship."

Teaching.

A pipeline is not an undifferentiated blob of automation, it's a sequence of stages, each a transformation with a defined input and output. The canonical spine: build (source code in, deployable artifact out, a binary, container image, or bundle; success means it compiled/packaged, not that it behaves correctly), test (the artifact in, evidence of correctness out, test reports, coverage, scan results), deploy (the verified artifact in, a running thing in an environment out).

Between stages sits a gate: if the build fails there's nothing to test; if tests fail there's nothing safe to deploy. A failure stops the conveyor belt rather than letting a broken change roll forward. Mechanically, a gate is just the convention that a non zero exit code from any step marks the stage failed and halts progression, no magic, just an agreed upon contract.

Ordering is not arbitrary, it's fail fast, fail cheap economics. A thirty second lint should never wait behind a twenty minute end to end suite. Within the test stage itself there's a spectrum: unit tests (fast, seconds to a minute, highly attributable failures) run before integration tests (slower, exercise real but ephemeral dependencies) which run before end to end tests (slow, drive the whole system through its real interface). You don't order this way out of snobbery, it's arithmetic. If a function returns the wrong value, a unit test catches it in seconds; running the slow E2E test first wastes the setup time discovering something the fast test would've caught immediately. Multiply this across forty engineers pushing several times a day and front loading slow checks becomes a staggering, compounding waste.

The seed idea that later levels (especially 4) build fully: the artifact that runs in production should be the exact artifact that passed your tests, not a rebuild of the same source. If a stage silently rebuilds instead of consuming the prior stage's output, you've broken the chain of evidence, the tests were evidence about a specific binary, and a rebuild might differ due to a dependency that floated, a different toolchain, or a nondeterministic step.

Stage granularity is a design choice, not a fixed count. Real pipelines have anywhere from three to a dozen named checkpoints. The right granularity: fine enough that a failure is attributable to something specific and actionable, coarse enough that transition overhead (each stage costs setup time, checkout, cache restore, runner pull) doesn't dominate runtime. Stages that share the same input and don't depend on each other's output can run in parallel, a preview of level 5.

Prove it: Draw your pipeline's stages as an ordered diagram, labeling for each stage its input, output, gate, and one reason its position in the order is correct.

Level 3, Pipeline as Code: The Pipeline Lives in the Repo.

Capability: Write and maintain a pipeline as a version controlled file beside the application code rather than clicking through a UI.

Concepts in this cluster: defining the pipeline in a version controlled file beside the code rather than a UI; why that makes it reviewable, diffable, revertible, branch aware; structuring into stages/steps and parameterizing sensibly; avoiding copy paste duplication; what belongs in the file (structure, commands) versus what doesn't (secrets, environment specifics); reproducing the pipeline from the repository alone.

Teaching.

A pipeline can exist two ways. As UI click configuration, invisible, unversioned, changeable by anyone with access, no real audit trail. Or as pipeline as code, a file in the repository, right beside the code it builds. This is not a stylistic preference; it changes what the pipeline is, in four concrete ways.

Reviewable: a PR can contain both the application change and the pipeline change it needs. Reviewers see both at once and can catch a misconfigured step before it runs. Diffable: and on the pipeline file answer "what changed in the pipeline" with the same confidence you'd apply to application code, invaluable when deployments started failing right after some pipeline edit. Revertible: a bad pipeline change undoes with, the same operation as any other rollback, atomic, not a manual re typing of settings. Branch aware: the pipeline that runs on a branch is the one that branch's author intended, an experimental feature branch can carry its own deploy logic without touching main's pipeline, making experimentation safe.

Structurally, a good pipeline file mirrors stages and steps: stages are major phases (build, test, deploy), steps are atomic commands within a stage. Distinguish what's genuinely structural (the sequence, the commands) from what legitimately varies (an image name, a timeout, a region), parameterize the latter, but stop there. Over parameterizing "just in case" produces a pipeline so abstract nobody can read what actually happens when they commit.

Avoid copy paste duplication. Teams that copy a deploy block for a second service and tweak two lines are setting up silent drift, six months later, a security fix lands in the original and not the copy, and nobody knows why the two deploy differently. Use your platform's reuse mechanism (composite actions, reusable workflows, matrix builds) or at minimum flag the duplication with a comment and revisit it.

The sharpest discipline: what belongs in the file versus what must never be there. Structure, commands, trigger conditions, branch filters, all fine in the file. Secrets, passwords, tokens, and environment specific values (a production database URL, a staging endpoint) do not belong, not just for security, but for correctness: hardcode a production URL and every feature branch CI run points at real production infrastructure. These are injected at runtime from the CI platform's secret/environment management, kept separate from structure. This separation is what makes the reproducible from repo principle work: anyone who clones the repo, a new hire, an auditor, can read the pipeline file and understand the complete intent of how the software ships, even without the secrets to actually execute it against production.

Prove it: Author or convert a pipeline as a version controlled file structured into named stages and steps. Make and review a one line change through a pull request, demonstrating it's diffable and revertible, and list what you deliberately kept out of the file and why.

Level 4, The Artifact: Build Once, Promote Many.

Capability: Articulate and implement the single most important discipline in delivery, build the deployable artifact exactly once, then promote that same immutable object through every environment.

Concepts in this cluster: the deployable artifact as the pipeline's central output (container image, versioned package, tarball, compiled bundle); build once promote many; why rebuilding per environment reintroduces "is it the same thing we tested?" risk; immutability and content addressing (digest); a simple promotion flow where staging and production pull the same artifact by version or digest.

Teaching.

When the build stage finishes, it has produced one concrete thing, a container image, a versioned package (, ), a compiled binary, or a frontend bundle, and that thing is the artifact: the unit you actually deploy. The cardinal discipline: build once, promote many. Build that artifact a single time; every environment downstream, dev, staging, production, receives the exact same artifact, byte for byte, rather than rebuilding from source at each stage.

Why this matters is brutal and simple. Rebuilding at each environment reopens the door to divergence through several silent mechanisms: floated dependencies (an unpinned version range resolves differently hours apart, a CVE patch lands, a minor version changes behavior); different build machine state (a different runner, an OS update, a compiler version bump); clock dependent steps (a build that bakes in a timestamp produces different bytes each run); environment variable leakage (a build reading NODE ENV to branch its own output means you no longer have one artifact, you have two, definitionally). None of these announce themselves loudly; they're silent divergences that surface in production, under production's load, sometimes weeks later. Build once closes the gap entirely because there's only one build to diverge from.

This establishes a chain of evidence (also called chain of custody): commit becomes build becomes test result becomes deploy, with the artifact identifiable and traceable at every step. When something breaks, you can ask "is this the same image staging ran?" and get a definitive answer.

Immutability means an artifact, once built and versioned, is never modified, a changed artifact is a new artifact with a new version. The classic violation is the mutable latest tag: staging pulls latest Monday, someone pushes a new build as latest Tuesday, production pulls latest Wednesday and gets something staging never tested, silently. The fix: treat every tagged version as immutable once pushed; most registries can enforce this at the repository level.

The deeper identity mechanism is content addressing: a digest, a cryptographic hash (e.g., ) of the artifact's actual bytes. If even one byte changes, the digest changes; if two artifacts share a digest, they are byte for byte identical, no exceptions. Referencing by digest is an unforgeable claim: "I am running exactly this." Most teams use a human readable version tag for convenience and record the digest for verification.

With immutable, content addressed artifacts, promotion stops being mysterious: it is a pointer update, not a rebuild, not a copy of bytes. Staging deploys by pulling the artifact from the registry; production deploys the identical command against the identical digest. The only thing that changes between environments is the target, and the configuration injected at deploy time (environment specific URLs, feature flags, resource limits), never baked into the artifact. This separation, artifact = what the code does, config = where it does it, is what makes build once promote many practical; an artifact that embeds its environment resists promotion by construction.

Prove it: For one service, identify its artifact, build it exactly once with a version tied to its commit, and write the promotion flow showing staging and production both consuming that identical artifact by version or digest, with a sentence on what risk returns if you rebuild instead.

Level 5, Versioning, Caching, and a Fast Pipeline.

Capability: Make a pipeline meaningfully faster without making it less trustworthy.

Concepts in this cluster: deterministic artifact versioning tied to a commit; caching to speed dependency installs and incremental builds; a cache as best effort/regenerable, not a source of truth; poisoned/stale caches as a real failure mode; finding the critical path; parallelizing independent work and splitting slow stages; the cache vs artifact distinction; the fan out cost vs wall clock trade off.

Teaching.

A correct pipeline nobody waits for gets bypassed, developers batch commits, push large tangled changesets, and the whole point of frequent integration collapses. So speed is a first class concern, but speed pursued carelessly (skipping a scan, trusting a poisoned cache, stamping everything latest) is a liability with a green badge, not a fast pipeline. The rule: eliminate waste, never reduce real verification.

Commit derived versioning anchors every artifact's version to the Git commit that produced it, the critical property is same commit becomes same version, so a retry of the same commit doesn't look like a different artifact. Good patterns: a short SHA alone, a semantic version plus SHA, or a build number plus SHA. Avoid timestamp based versions (a retry looks like a new artifact), mutable tags (latest, unanswerable "what's actually running"), and build counter only versions (lose the source link entirely).

Caching speeds up the slowest, most repetitive parts of a build, dependency installs, incremental compilation. The mechanism: a restore phase at job start computes a cache key from specified inputs, looks for a matching stored blob, and either hits (fast) or misses (falls back, optionally, to ordered restore keys for a partial warm start), then a save phase at job end stores any new state under the computed key. What's worth caching: dependency directories, incremental compile outputs. What is not: the final artifact itself (that belongs in the registry, not the cache) or anything depending on uncontrollable external state.

The essential mental model, and the sharpest distinction in this level: a cache is a best effort, disposable shortcut, never a source of truth. It can be empty; it can be wrong. A well designed cache key busts when inputs change (typically a hash of the lockfile) and hits when they haven't. A stale cache, one that no longer reflects reality because the key didn't actually change when it should have, is a real, nasty failure mode precisely because it makes a broken build look fine (e.g., keying on the day of the week instead of lockfile content). Cache poisoning is the adversarial version: malicious content injected into a shared cache that later runs restore as if legitimate, a known risk when untrusted fork PRs can write to a cache that trusted runs later read, which is why many platforms scope fork PR cache access to read only.

Never conflate cache and artifact: the cache is disposable scratch space you could delete anytime and regenerate; the artifact is the durable, tested deliverable you promote through environments. If your build treats the cache as something you'd stake correctness on, you're over trusting it, a missing cache should mean "slow, but correct," never "wrong."

Beyond caching: find the critical path, the longest chain of sequentially dependent jobs, which sets the floor on total wall clock time. Optimizing a job off the critical path saves nothing in elapsed time, only compute cost. Once you know the critical path, two levers exist: parallelize independent jobs (lint, unit tests, and security scan running simultaneously reduces wall clock from the sum to the max) and split a monolithic slow stage into shards. The trade off is fan out cost vs wall clock savings: more parallel runners cost more (if metered) and each runner has spin up overhead, indiscriminately parallelizing tiny jobs can produce negative efficiency once spin up time exceeds job time.

Prove it: Take a slow pipeline, give its artifact a commit derived version, add a dependency cache keyed so it invalidates correctly, identify the critical path, then parallelize or split at least one stage and record before/after wall clock time, noting one way the cache could have gone stale and how your key prevents it.

Level 6, Secrets and Gates: Controlling What Flows Through.

Capability: Handle secrets in a pipeline without leaking them, and design gates that control what proceeds.

Concepts in this cluster: secrets never committed, injected at run time, never baked into the artifact; leak vectors (logs, caches, untrusted PR runs) and masking/scoping; least privilege pipeline credentials and why a pipeline often holds more power than any person; automated quality gates and manual approval gates.

Teaching.

A pipeline runner executes with real power: it reads source, pushes artifacts, deploys to production. Aggregated, that's a credential surface larger than almost any single engineer's, a senior engineer typically can't deploy to production unilaterally, but the pipeline can, on every green build. This is not a flaw to design away; it's the whole point of automation. The response is to treat pipeline credentials with at least as much respect as human credentials.

Secrets must never be committed to source, git history is effectively permanent and public adjacent; a "deleted" credential still lives in history and gets scraped by scanning tools. Secrets must never be baked into the artifact either, this interacts dangerously with level 4's immutability: if a credential is compiled into the artifact, it now ships to every environment simultaneously and can't be revoked by rotating it in one place, because immutability means the artifact itself never changes.

The correct model is secret injection at runtime from a secret store, a dedicated system (e.g., Vault, a cloud secrets manager) that the runner authenticates against (often via a short lived identity token) and retrieves credentials from, held only in memory for the job's duration, never written to disk or baked into an image layer. The store gives you properties you can't replicate otherwise: access control (scope which job gets which secret), an audit log (who retrieved what, when), rotation (update once, every future run gets the new value), and expiry (short time to live limits the damage window).

Three common leak vectors: logs, a debug left in from troubleshooting; the defense is secret masking, automatic redaction in log output, though this is defense in depth, not complete (a transformed/encoded secret can slip through unmasked). Caches, a secret written to disk that happens to sit inside a cached directory gets swept into shared cache storage and later restored into a different job context; the fix is excluding credential paths from cache scope. Untrusted pull request runs, a fork PR can modify the pipeline definition itself; if that run still has full secret access, an external contributor can exfiltrate credentials via the very pipeline they're contributing to. The defense: differentiate trusted (maintainer/base repo) runs from untrusted (fork) runs, and deny secret access to the latter.

Least privilege matters especially here because pipeline credentials are automated and don't require per action human authorization. The discipline: scope a separate credential to each job's actual need, the test job gets read only test DB access, the build job gets registry write access only, the production deploy job gets production access and sits behind a manual gate. A leaked, narrowly scoped credential has a bounded blast radius; a leaked god mode token doesn't.

Gates are checkpoints the pipeline must clear to proceed, spanning a spectrum from mechanical to human. Automated quality gates, test suites, coverage thresholds, security scans, dependency scans, apply a threshold with no opinion, consistently and tirelessly, but can only enforce what's expressible as a binary or threshold check. Manual approval gates pause the pipeline for a human sign off, justified by accountability (a named person decided this was safe), non automatable judgment (is now the right moment, business wise?), or regulatory requirement. The cost is throughput, every human gate can block for minutes to days.

Gate placement is itself a design choice trading speed against control: automated gates run early and often (fail fast); manual gates sit at boundaries with meaningfully different risk, typically none between commit and staging, one between staging and production. Stacking manual gates at every boundary creates a bottleneck and trains reviewers to rubber stamp out of habit.

Prove it: Route a required secret in from a secret store (not the repo), confirm it's masked in logs and scoped to least privilege, then place one automated quality gate and one manual approval gate, with a sentence each on what it blocks and why a human is or isn't in the loop.

Level 7, CI vs Continuous Delivery vs Continuous Deployment.

Capability: Distinguish the three practices precisely and diagnose which one an organization actually practices, versus what it claims.

Concepts in this cluster: continuous integration (frequent merges to a shared branch, each verified) and its preconditions (trunk based development, fast feedback); continuous delivery (every green build is releasable, deploy is a human decision) and its preconditions; continuous deployment (every green build auto releases, no human) and its preconditions; advising which rung fits an org's risk tolerance and blast radius; the gap between claim and practice.

Teaching.

These three terms get used interchangeably and shouldn't be, an advanced practitioner says exactly which is meant, because each is a genuinely different promise.

Continuous integration (CI) is about the merge. Everyone integrates work into a shared branch frequently, at minimum daily, and every integration is verified by the pipeline. Its preconditions: trunk based development (or very short lived branches, living hours to a day or two, a long lived branch is late integration deferred, no matter how green the pipeline is), and fast feedback (if the pipeline takes forty minutes, developers batch commits to avoid waiting, and batching degrades CI back into periodic integration, feedback under roughly ten to fifteen minutes is a structural requirement, not a nicety).

Continuous delivery shifts emphasis to readiness: every green build is in a releasable state, deployable to production at the push of a button, but a human still chooses when. The release decision is separated from the release capability; you always have the capability, you choose when to exercise it. Its preconditions: a verification suite trustworthy enough that green really means shippable (not just "passed a weak test", coverage has to reach the failure modes that actually matter), and safe deploy machinery, deploying can't be a harrowing manual event; it needs to be boring and repeatable enough that a human can click "go" without a crisis. Rollback must also work fast and reliably, because "releasable at any time" implies "revertible at any time" too.

Continuous deployment removes the human gate entirely: every green build releases automatically. This is a meaningful organizational posture shift, not just a config flag, when a human is in the loop, a mediocre test suite is survivable (an engineer hesitates, investigates); with no human safety net, a mediocre test suite means bad code reaches users at full speed. Its preconditions: very high automated confidence (demonstrable evidence the pipeline catches the failure modes that matter, flaky tests actively undermine this) and fast automatic rollback (detection via error rate/latency monitoring or post deploy smoke tests, with automatic reversal, without it, continuous deployment is betting your test suite has zero blind spots, and it doesn't).

These form a staircase, not three independent options, continuous deployment requires continuous delivery's foundation, which requires CI's foundation. A team claiming continuous deployment with long lived branches has built a tall structure on a cracked foundation.

The honesty problem: most teams saying "we do CI/CD" are actually doing one of, periodic integration with automation bolted on; CI without delivery (builds verified, but deploying still needs a manual rebuild/script/calendar event); delivery with fear (technically deployable, but nobody clicks deploy without a meeting and a senior engineer on call); or deployment in name only (auto deploy configured but disabled around releases and high traffic periods). The diagnostic question isn't "what does the pipeline YAML say", it's how does a change actually reach production: trace the last several real deploys, note who decided, how long it took, whether anything manual or out of band happened.

None of the three is universally correct, matching practice to context depends on test maturity (is green trustworthy?), risk tolerance and blast radius (what does "wrong" cost, a hobby app versus a payroll system are very different bets), and deploy safety (can you roll back without heroics?). The goal isn't maximizing automation; it's shipping reliably at the speed that serves the business, sometimes that's continuous delivery forever for a high stakes service, and continuous deployment for a low risk one in the same org.

Prove it: Write a one paragraph diagnosis of one org/service stating which practice it actually follows today (with evidence), which it could reach next, and the specific precondition, test maturity, deploy safety, or rollback, currently blocking that jump.

Level 8, Environment Promotion and GitOps.

Capability: Design how an artifact flows across environments and how each environment's desired state is declared and enforced.

Concepts in this cluster: promotion across environments as a deliberate, auditable event moving the same artifact, with environment specific config injected at deploy time; promotion vs rebuild; GitOps, desired state declared in Git, a reconciler converging live state toward it; the repo as source of truth, deploys as merges, rollbacks as reverts; push based vs pull based, and when each fits.

Teaching.

Once you build once and promote (level 4) and understand gates (level 6), you can design the full cross environment flow deliberately. Promotion is moving a specific artifact version from one environment to the next, dev becomes staging becomes production, as a deliberate, recorded event, holding the artifact constant while only environment specific configuration (URLs, replica counts, feature flags, secret references) is injected at deploy time. Promotion is emphatically not a rebuild; it's a decision to advance something already built and tested. Every promotion should be auditable: which artifact, from to which environment, authorized by whom, when, and what was running before.

GitOps is the modern way to make this auditable and self correcting. Instead of a pipeline imperatively pushing changes into an environment, you declare each environment's desired state, which artifact version, which config, as files in a Git repository, and a reconciler running near the environment continuously compares live state to declared state and converges the live system toward the declaration. The mental model: a thermostat. You set the desired temperature (commit a change); the thermostat (reconciler) continuously reads the room's actual temperature (live state) and adjusts (applies changes) without you issuing a command each time.

The consequences are elegant and interconnected: the repository becomes the source of truth for what should be running; a deploy becomes a merge (update the declared version, the reconciler rolls it out); a rollback becomes a revert (restore the prior commit, the reconciler converges back, no rebuild needed, since the artifact is still immutable and sitting in the registry at its original address); and drift, someone hand editing production, bypassing the flow, gets detected on the next reconciliation loop and corrected (or at minimum alerted on).

This is pull based reconciliation: the reconciler reaches outward from inside the environment to read the repo; the repo never pushes commands in. This has a real security payoff, the environment's network boundary doesn't need an inbound deployment port, and write credentials for the environment live inside the environment (held by the reconciler) rather than in the CI system. It contrasts with push based deploys, where the pipeline directly calls the target environment's API to command a deployment, simpler to set up, synchronous (the pipeline can wait and fail on deploy failure), and often the right choice for a small number of environments accessible from CI, with infrequent deploys and no strong need for drift detection or a Git native audit trail. Pull based reconciliation earns its complexity when the number of environments grows large, environments are air gapped or in customer tenants, drift is a real historical risk, or you want rollback to be a low risk atomic revert.

Prove it: Design a promotion flow for one service that advances a single artifact version dev becomes staging becomes production with config injected per environment, then express production's desired state declaratively as it would live in a GitOps repo, and write one sentence each on how a deploy, a rollback, and a detected drift would play out.

Level 9, Reproducible, Trustworthy Pipelines: Making Green Mean Something.

Capability: Make a pipeline reproducible and trustworthy enough that its green checkmark is real evidence, not a hopeful guess.

Concepts in this cluster: determinism, pinned dependencies/toolchains, hermetic/near hermetic builds, controlled inputs, so the same commit yields the same artifact and a pass stays a pass; provenance and supply chain integrity (signing, attestation); the liability of an unsigned artifact of unknown origin; diagnosing trust eroders, flaky steps gating releases, nondeterministic builds, caches that hide breakage, pipelines that pass for reasons unrelated to correctness.

Teaching.

At the expert level the question stops being "does the pipeline run?" and becomes "do I believe its green checkmark?" Trust rests on two pillars working together, neither alone suffices. A perfectly reproducible but unsigned build could have been reproduced by an attacker; a signed but nondeterministic build can't be independently verified.

Pillar one, reproducibility. The same commit, built again, must yield the same artifact bit for bit and the same test results, not "similar," not "compiled without error," the same. Sources of nondeterminism are numerous and mostly invisible day to day: floated dependencies (an unpinned version range resolves differently at different times, Monday's install differs from Friday's, and you don't even know it happened); drifting toolchain versions (a runner image tagged resolves to whatever the current patch is when pulled, you didn't touch your source but you're running a different build); uncontrolled network inputs (a build step that fetches something live from the internet makes output a function of the network's current state, not your commit); timestamps baked into artifacts (two builds ten minutes apart produce different bytes, breaking hash based comparison); ordering and randomness in test execution (unseeded random data, non deterministic parallel output ordering).

The defenses: pin dependencies exactly via committed lockfiles, treating an unlocked dependency as a broken input; pin toolchain versions, ideally to an exact image digest rather than a mutable tag; hermetic or near hermetic builds, no outbound network access during the build phase itself, with all inputs pre fetched and verified beforehand (the gold standard, though it requires tooling investment); control or strip timestamps (some tools support deriving embedded dates from the commit timestamp rather than wall clock time); seed randomness deterministically from something derived from the commit. The practical goal isn't perfection on day one, find your worst uncontrolled input, control it, and state precisely what green now proves that it didn't before.

Pillar two, provenance and supply chain integrity. Reproducibility establishes that the same inputs produce the same output; provenance establishes what the inputs actually were and who built it, which commit, which pipeline run, which builder. Without it, "the tag says so" is your only answer, and tags are mutable. Artifact signing cryptographically links an artifact to the system that produced it, proving both origin and integrity, a swapped or tampered image simply fails signature verification. Attestation goes further: a signed, machine readable statement recording exactly what built the artifact, from what commit, with what inputs (often including an SBOM), verifiable by policy engines before deploy. The liability of skipping this is concrete: an unsigned artifact of unknown origin is precisely the gap a supply chain attack drives through, a compromised dependency, a hijacked build tool, a taken over registry account, a silently moved tag, all sail through undetected because nothing checks provenance before deploy.

Trust eroders are the expert's daily hunting ground, patterns that make green mean less over time, not by making the pipeline fail when it should, but by training people to ignore or work around failures. The "re run until green" culture: a flaky step fails one run in twenty, someone clicks re run without investigating, it passes, everyone learns that green means "we got lucky," not "correct." Nondeterministic builds that can't be hash compared, undermining both caching and attestation verification. A stale cache serving a hidden break, the cache key doesn't incorporate the actual input that should invalidate it (typically the lockfile hash), so a vulnerable or outdated dependency version keeps getting served and passing even after the lockfile was fixed. And most subtly, a test suite that passes for reasons unrelated to correctness, assertions that only check a mock was called rather than the real outcome, integration tests against a stub whose contract has silently drifted from the real service, high coverage numbers that don't correlate with the behaviors that actually matter. Coverage is a lower bound on what's untested, never an upper bound on what's verified.

Prove it: Audit one pipeline for reproducibility and trust, pin an uncontrolled input, name one source of nondeterminism and one trust eroder, add or specify a provenance/signing step, explaining for each what "green" now proves that it didn't before.

Level 10, The Architect: CI/CD as an Organizational Platform.

Capability: Design CI/CD as a platform/golden path for many teams, rather than letting each team reinvent bespoke pipelines.

Concepts in this cluster: designing CI/CD as a platform/golden path; the standards, pipeline as code templates, build once promote many with a real artifact registry, secrets management integration, gate and approval policy, an explicit CI/CD/GitOps posture; codifying trade offs (speed vs thoroughness, automation vs human gates, central control vs team autonomy, reproducibility cost vs mystery failure cost); diagnosing slow/flaky/distrusted pipelines and re engineering until shipping is boring; verifying current docs before betting a release on a remembered detail.

Teaching.

Early in a growing organization, every team builds its own pipeline from scratch, some good, most adequate, a few dangerously flawed, each team rediscovering the same hard lessons independently. The architect's job is to build the shared infrastructure, the golden path, so the safe, fast default is what a new team gets by following a paved road, not by reinventing build once promote many, secret handling, and gates from zero.

A golden path stays adoptable only if it's opinionated where opinions matter and nowhere else: enforce artifact immutability, wired in secret injection, required security scans, and gate policy, but don't dictate a team's test framework or folder layout. Reach too far and smart engineers route around it; reach exactly far enough and teams adopt it because it's simply the better deal. Because the template is itself pipeline as code (level 3), it's reviewable and improvable the same way application code is.

The artifact registry is the backbone of build once promote many at organizational scale, it needs to enforce immutability (no overwriting a pushed digest), content addressing (promotion by digest, not just a human name), and store provenance/attestation data alongside each artifact so a security incident can be traced without guesswork.

Secrets management gets solved once so no team ever has to improvise it: a single approved secret store (or a consistent federated set), pre wired into the pipeline template so OIDC based short lived token exchange and log masking are the default, not something each team configures from scratch. The critical design decision is least privilege at the pipeline identity level: a role per environment pattern where the dev pipeline identity simply cannot reach staging or production secrets, this bounds blast radius by construction, not by hoping nobody makes a mistake.

The gate and approval policy gets written down and enforced by tooling instead of living as tribal folklore ("I think you need release manager sign off on Fridays"). It answers concretely: what must pass automatically before staging; what must pass before production; who may approve a manual production gate; whether blackout windows exist; what the audit trail captures when a gate is bypassed.

The organization also declares its posture deliberately rather than accidentally: which of CI/continuous delivery/continuous deployment (level 7) applies to which class of service, and push based versus GitOps (level 8) for which class of environment. Different teams landing on different answers is fine, as long as it was a decision, not an accident nobody can explain later.

The architect codifies trade offs explicitly instead of leaving them as folklore that departs with whoever made the original call: speed vs. thoroughness (a fast pipeline that skips slow integration tests ships quickly but discovers failures late, the resolution is rarely binary, more often parallelization plus a documented dial setting); automation vs. human gates (more automation means faster flow, more human gates catch judgment call failures tests miss, write down which gates exist and what specific judgment they exercise); central control vs. team autonomy (a layered model, the platform enforces a non negotiable floor like secrets/scans/provenance, teams own everything built above it); reproducibility cost vs. mystery failure cost (pinning and hermeticity cost time upfront but prevent expensive, demoralizing "it worked yesterday" debugging later, the architect sets the organization's standard once rather than letting every team decide independently and inconsistently).

The architect's diagnostic mindset treats a slow, flaky, or distrusted pipeline as a systems problem, not something to patch symptomatically. A slow pipeline is almost always a long uninterrupted critical path, cache misses from a bad key, a bloated artifact, or unsharded tests, the fix is measurement first, then targeted engineering, never just "add more runners." A flaky pipeline is almost always hidden test ordering dependencies, tests reaching into shared external state, or a floating dependency, the fix is isolation, not retries (retries hide the problem and actively erode trust, per level 9). A distrusted pipeline is the subtlest: engineers who've been burned by false green or false red results learn to bypass the pipeline entirely, deploying around it, silencing a failing gate, and re earning that trust means eliminating both the false greens (reproducibility and provenance work from level 9) and the false reds (fixing or retiring tests that have failed on unrelated issues for months).

Finally, the architect practices verify the docs: every CI system, registry, secret store, and reconciler shifts its defaults and limits over time, so a remembered detail, "I think the retention policy is ninety days", is treated as a hypothesis to check against current documentation before betting a release on it, not a fact to build policy around from memory.

The highest compliment a delivery system can earn: shipping is boring. Not fast for its own sake, not maximally automated for its own sake, predictable, reliable, uneventful. Exciting deploys mean something is wrong with the system.

Prove it: Produce an architect's blueprint for one organization: the platform components (pipeline template, artifact registry, secrets integration, gate/approval policy, declared CI CD GitOps posture), the explicit trade offs you chose and why, and a concrete diagnosis and cure for one existing instance of a slow, flaky, or distrusted pipeline.

Glossary.
Approval gate: A pause requiring a human to explicitly approve advancement before the pipeline continues, typically protecting production.
Artifact: The deployable output of a build step, a container image, versioned package, binary, or bundle, that's stored, versioned, and promoted.
Artifact registry: A versioned storage service holding artifacts, addressable by name, version, and digest; the handoff point between build and every downstream stage.
Artifact signing: Attaching a cryptographic signature so a consumer can verify origin and that the artifact hasn't been tampered with since.
Attestation: A signed, machine readable statement about an artifact's origin (commit, pipeline run, date) letting downstream systems verify provenance without re running the build.
Blast radius: The scope of damage if a bad change or leaked credential reaches production.
Build once, promote many: Compile/package the artifact exactly once; that same immutable artifact is promoted through every environment, no rebuilding.
Build stage: The pipeline stage compiling source and resolving dependencies into a deployable artifact.
Cache: Saved intermediate results (dependencies, compiled objects) stored between runs so they needn't be regenerated.
Cache invalidation: Discarding a cached result once it's no longer valid, triggered by a cache key change.
Cache key: A string identifying a cache entry's contents, ideally derived from the inputs (e.g., a lockfile hash) that would change the cached output.
Cache poisoning: A malicious actor injecting bad content into a shared cache so later runs treat it as legitimate.
CI/CD pipeline: An automated, commit triggered sequence of stages carrying a change from push to running environment without manual intervention.
Clean environment: A pipeline runner starting from a known, reproducible state with no leftover files or state from prior runs.
Commit derived version: A version identifier computed from the triggering commit (e.g., a short SHA), making an artifact traceable back to its source.
Config injection: Supplying environment specific values at deploy time rather than baking them into the artifact.
Content addressing: Identifying an artifact by a hash of its contents, guaranteeing two same address artifacts are byte for byte identical.
Continuous delivery: Every build passing all automated checks is releasable to production via a single manual action.
Continuous deployment: Every build passing all automated checks is deployed automatically, with no manual step.
Continuous integration (CI): Merging changes to a shared branch frequently, with each merge verified by an automated build and test.
Controlled inputs: In a hermetic build, the explicit declared set of dependencies/tools the build may access.
Coverage threshold: A minimum percentage of code that tests must exercise for a quality gate to pass.
Critical path: The longest sequential chain of pipeline jobs, setting the floor on total wall clock time.
Declarative configuration: Describing desired end state rather than the procedure to reach it; GitOps tooling relies on this so a reconciler can compare desired vs. actual.
Deploy as merge: The GitOps pattern where deploying equals merging a change into the branch/directory representing that environment.
Deploy stage: The stage that takes a verified artifact and makes it live in a target environment.
Dependency scan: An automated check comparing declared dependencies against known vulnerability databases.
Desired state: In GitOps, what a running environment should look like, as declared in Git.
Determinism: A build/step always produces the same output given the same inputs, regardless of when/where it runs.
Digest: A cryptographic hash uniquely identifying an artifact's contents; referencing by digest guarantees exact bytes.
Drift: Divergence between Git declared desired state and the actual running state.
Drift detection: Automated comparison of actual vs. desired state, alerting or auto correcting on divergence.
Environment: A distinct, isolated deployment target (dev, staging, production) with its own config and access controls.
Environment promotion: Deploying an artifact that passed checks in one environment to the next, without rebuilding.
Environment specific config: Values differing per environment, injected at deploy time rather than compiled into the artifact.
Exit code: The number a process returns on finishing; zero means success, non zero means failure, the mechanism gates rely on.
Fail fast: Running the cheapest, most likely to fail checks first to catch a broken change as early as possible.
Fan out: Splitting a pipeline into parallel jobs to reduce wall clock time.
Flaky step: A step that sometimes passes and sometimes fails on identical inputs, eroding trust in the pipeline's verdict.
Fork PR: A pull request from a repository fork, a common secret leakage attack surface.
Gate: A checkpoint between stages that must be passed before execution continues, automated or manual.
GitOps: Desired state declared in Git; a reconciler continuously ensures the live environment matches it.
Golden path: An opinionated, supported route through an org's tooling that teams adopt instead of reinventing.
Green build: A run where every stage/step exited zero, evidence the declared checks passed, not proof of correctness.
Hermetic build: A build isolated from the network and ambient environment after declared inputs are fetched.
Immutability: An artifact, once built and stored, is never changed; a new version requires a new build.
Job: A collection of steps running together on one runner instance; jobs can run sequentially or in parallel.
Least privilege: Granting the minimum access a credential needs and nothing more.
Lockfile: A package manager file recording exact resolved dependency versions; the primary pinning mechanism.
Manual approval: A required human decision before a stage (typically a production deploy) proceeds.
Nondeterminism: A build/test producing different outputs from the same inputs, timestamps, unseeded randomness, external calls.
Parallelization: Running independent steps/jobs simultaneously to reduce wall clock time.
Pinned dependency / Pinning: Locking a dependency or tool to an exact, immutable version rather than a floating range.
Pipeline as code: Defining the pipeline in a version controlled file alongside the application code.
Pipeline credential: A secret/token issued to the runner for interacting with external systems, scoped to least privilege.
Pipeline template: A reusable, org approved pipeline scaffold encoding standard stages, gates, and policies.
Production environment: The live environment serving real users; highest trust, strictest gates.
Promotion: Moving an artifact to the next environment without rebuilding, deploying the same bytes with new config.
Provenance: A verifiable record of where an artifact came from and what produced it.
Pull based reconciliation: A reconciler inside the environment pulls desired state from Git and applies changes, rather than being pushed to.
Push based deploy: The pipeline directly pushes changes into the target environment.
Quality gate: An automated checkpoint measuring a property (tests, coverage, vulnerabilities) and failing the build below threshold.
Red build: A run where at least one stage/step failed; the pipeline stops advancing.
Reconciler: A process continuously comparing desired vs. actual state and converging the two; Argo CD and Flux are common examples.
Releasable build: A build passed all checks and technically ready to deploy, even if no one has yet decided to.
Reproducibility: Running the same build again yields the same (or functionally identical) output, requires determinism, pinning, controlled inputs.
Restore keys: Fallback cache keys used when the exact key isn't found, allowing partial reuse instead of a cold start.
Rollback: Reverting production to a prior known good state, typically redeploying the previous artifact, or in GitOps, reverting a commit.
Runner: The ephemeral compute environment executing a pipeline job; clean and discarded after use.
Secret: A sensitive credential that must never appear in source, logs, or build output.
Secret injection: Supplying a secret to a step at runtime from a secret store, never hardcoded.
Secret masking: Automatic redaction of secret values from logs.
Secret store: A dedicated, access controlled system for storing and distributing secrets.
Security scan: Automated checks for vulnerabilities, CVEs, committed secrets, or dangerous code patterns.
Short lived branch: A feature branch merged within days, core to trunk based development.
Source of truth: The single authoritative location for a piece of state, in GitOps, Git for desired environment state.
Stage: A logical grouping of steps representing one phase (build, test, deploy) of the pipeline.
Staging environment: An environment closely mirroring production, the last checkpoint before the final promotion gate.
Stale cache: A cache entry technically matching its key but no longer reflecting current reality.
Step: The smallest unit of work in a pipeline, a single command or action.
Supply chain integrity: Assurance that every component (source, dependencies, tools, artifact) is trusted and untampered.
Test stage: The stage running automated checks against the built artifact, unit, integration, E2E, linting, scans.
Toolchain pinning: Locking exact versions of the build tools themselves so tool behavior changes can't silently alter output.
Trigger: The event (push, PR, tag, schedule) causing a pipeline to start.
Trunk based development: Integrating directly into a single mainline branch frequently, using short lived feature branches, a CI prerequisite.
Trust eroder: Any practice or failure mode causing a green build to mean less over time.
Untrusted pull request run: A run triggered by a contributor without write access, should not receive secret access.
Version tag: A human readable, mutable artifact label; unlike a digest, it can be reassigned.
Verify the docs: Confirming documentation/behavior against current reality before betting a release on a remembered detail.
Wall clock time: The real elapsed time from pipeline start to finish, reduced by parallelization and shortening the critical path.


Part 5. Pipeline As Conveyor Belt.

Rung 1, The Pipeline as a Conveyor Belt: Automating the Path to Production.
The premise: A CI/CD pipeline is an automated, commit triggered sequence that carries a change through build, test, and deploy on a clean controlled machine, replacing the error prone manual release ritual and reporting a single, trustworthy pass/fail verdict.

Tier: Beginner Lesson handle: An annotated run log marking trigger / checkout / build / test / verdict, drawn from a real pipeline run of your own project, with one passing push and one deliberately broken push narrated line by line.

Intuition.

Picture the baggage system at a large international airport.

You walk up to the check in counter, hand over your bag, and the agent slaps a barcode tag on the handle. That tag is your commit hash, a unique identity for this particular bag at this particular moment. Then the bag disappears through a rubber curtain and onto a conveyor belt. What happens next has nothing to do with you. The belt carries the bag through an X ray machine, past a weight and dimension check, through a sorting junction that reads the barcode and routes it toward the correct gate, and eventually onto the plane's hold, or it gets pulled off the line and a red light flashes somewhere upstream.

You did not carry the bag to the gate yourself. You did not skip the X ray because you were running late. You did not load it into the wrong plane because you misread the gate number. Every bag travels the same automated path, checked by the same machines, in the same order, every single time, whether the passenger is a nervous first timer or a seasoned road warrior. The outcome is consistent and auditable.

A CI/CD pipeline works the same way. You push a commit to your repository. That push is the moment you hand the bag to the agent. The pipeline picks up the commit, carries it through a defined sequence of automated steps, compile, test, maybe deploy, and reports back a single verdict: green (the bag made the plane) or red (it got pulled off the line at step N for reason R). You did not do those steps manually. You did not forget one of them because it was late on a Friday. The sequence ran the same way it ran for your teammate's commit yesterday and the way it will run for your commit next month.

The power is not the individual steps. You could run in your terminal yourself. The power is the consistency, the independence from your local machine, and the automatic trigger, the moment you push, the belt starts moving, whether you remember to kick it off or not.

What's Actually Happening.

An event triggers everything.

A pipeline does not run on a schedule. It runs because something happened. The most common trigger is a push to a branch or a pull request being opened. Some pipelines also trigger on tags, on a schedule, or on a manual button click, but for beginner purposes, think: push to the repository becomes pipeline starts.

That trigger is a contract. "Every time code lands here, we verify it." The moment you establish that contract, you stop relying on a human remembering to do the verification. The machine takes over the memory work.

The clean machine principle.

This is the single most important concept at rung 1, and the one most beginners underestimate.

When the pipeline runs, it does not run on your laptop. It runs on a runner, a separate machine (often a container or a virtual machine) that the CI system spins up fresh for this particular run. That machine:
Has a known, fixed operating system and toolchain version.
Has no files on disk except what the pipeline explicitly puts there.
Has no environment variables set except what the pipeline explicitly injects.
Has no credentials, no SSH keys, no with your personal token, unless the pipeline explicitly provides them.
Is discarded after the run. The next run gets a new, clean machine.

This is intentional. The goal is reproducibility. If the build passes on a fresh machine with only what you've explicitly declared, you have strong evidence the build will pass anywhere, on a colleague's machine, on a production server, on a machine provisioned a year from now.

Now you see why "works on my machine" is not evidence of anything. Your machine has years of accumulated state: packages you installed globally months ago, an older Node version you never upgraded, a file you created once and forgot about, a file you edited but never committed. The pipeline has none of that. The pipeline is an honest witness.

Anatomy of a pipeline run: seven beats.

Every CI/CD pipeline, regardless of the tool, whether it lives in a YAML file in a directory, a Jenkinsfile, a, or a, executes the same conceptual sequence. The names differ; the pattern does not.

Beat 1, Trigger. The repository receives an event (a push, a PR open, a tag). The CI system reads the event and decides whether any pipeline definition matches. If yes, it queues a run.

Beat 2, Runner allocation. The system provisions a clean runner. For hosted CI services, this is automatic and invisible, you never think about the machine. For self hosted runners, someone on your team has set them up in advance. Either way, by the time your pipeline's first step runs, it is on a fresh, isolated environment.

Beat 3, Checkout. The runner clones or fetches your repository at the exact commit that triggered the run. This is not a shallow guess, it is the precise tree at that SHA. The pipeline is operating on the code as it exists at the moment of the push, nothing more, nothing less.

Beat 4, Install / prepare. The pipeline installs dependencies. This is the, step, whatever your project needs. On a clean machine, this step cannot be skipped. There is nothing pre installed.

Beat 5, Build. If your project has a compilation or transpilation step, compiling TypeScript to JavaScript, compiling Rust to a binary, running a code generator, it happens here. Projects with no compilation step (a pure Python script, a bash utility) may skip this beat entirely, but it is still worth thinking of it as a distinct phase.

Beat 6, Test. Automated tests run. Unit tests, integration tests, linters, type checkers, whatever your project has configured. This is the heart of CI: the machine verifies that the change is behaviorally correct according to the suite you've written.

Beat 7, Report. The pipeline emits a verdict. Green: every step exited cleanly. Red: some step exited with a failure, and the run stopped (or continued gathering failures, depending on your configuration). The verdict is posted back to the pull request or branch, visible to the whole team.

The names differ across tools, but every pipeline moves through the same seven beats.

Exit codes drive the verdict.

Every step in a pipeline is ultimately a shell command or script. When a command finishes, it exits with a number. Exit code zero means success. Any non zero exit code, 1, 2, 127, 255, anything except zero, means failure.

The pipeline runtime watches these exit codes. The moment it sees a non zero exit, it marks that step as failed and (by default) stops the run. It does not proceed to the next step. It does not run the deploy step if the tests failed. The line stops.

This is the fail fast principle in its simplest form. You do not spend time running expensive later steps when a cheap earlier step has already told you the change is broken. The X ray machine stops the bag before it even reaches the gate routing junction.

Understanding exit codes also explains why poorly written scripts can fool a pipeline. A script that catches all errors and always exits zero will look green even when something inside went wrong. The pipeline trusts the exit code. If your script lies about its exit code, the pipeline will believe the lie.

One non zero exit code halts the line, the deploy step never even gets scheduled.

The feedback loop.

The feedback loop is what makes CI valuable. Without a pipeline, the feedback loop for "is this change broken?" might be: merge the code, deploy to a server, wait for someone to notice, file a bug, trace back to the commit that caused it, hours or days after the merge. With a pipeline, the loop is: push the commit, wait a few minutes, see green or red before the code goes anywhere.

Same problem, found in minutes instead of days, while the author still remembers the change.

The earlier you find a problem, the cheaper it is to fix. A failing test caught at push time is a matter of looking at the diff you just wrote and fixing it immediately. The same bug caught in production is a matter of a rollback, a hotfix, a post mortem, and possibly an incident report.

CI pipelines are not about automation for automation's sake. They are about moving the discovery of problems as early in the lifecycle as possible, while the person who introduced the problem still has the context to fix it quickly.

The gap between local and CI.

If CI is a clean machine with only what you declared, then any undeclared dependency is a potential gap. Common sources of "it passed locally but failed in CI":
A package installed globally on your machine but not listed in the project's dependency file. The pipeline has no global packages.
An environment variable set in your shell profile but not in the pipeline's environment. The pipeline's environment is empty except what you explicitly provide.
A file you edited but did not commit. The pipeline checks out the exact committed tree. Your local edits do not exist on the runner.
A different language or runtime version. Your laptop runs the version you installed two years ago. The pipeline runner uses whatever version is in its image. If those differ, behavior can differ.
Operating system differences. Your laptop is macOS. The runner is Linux. File paths, case sensitivity, and available system tools differ.

None of these are bugs in CI. They are CI doing its job, exposing that your project had hidden assumptions about the environment. The clean machine is the honest mirror.

What a pipeline is not.

A pipeline is a pattern, not a product. GitHub Actions, GitLab CI, CircleCI, Jenkins, Buildkite, Drone, and dozens of other tools all implement this pattern. They differ in syntax, hosting model, and pricing. But the underlying structure, trigger, clean runner, defined sequence of steps, exit code driven verdict, is the same everywhere.

When a beginner says "I need to learn GitHub Actions," what they really need to learn is CI pipelines, and then learn how GitHub Actions expresses them. If they only learn the tool's YAML keys, they will be lost the first time they encounter a different tool. If they learn the pattern, every tool is a new dialect of a familiar language.

The Workflow (copy this).

Follow these steps with any small project you have, a script, a toy app, anything that has at least one command that can fail (a test runner, a linter, a type checker).

Step 1, Identify your project's existing commands.
Open the project's package.json, Makefile, pyproject.toml, Cargo.toml, or equivalent. Find the command that installs dependencies (if any) and the command that runs tests or checks. Write them down. You should have one or two shell commands that you can run in your terminal right now and see pass.

Example commands you might find:
Install: or or nothing if deps are vendored
Build: or or nothing if no compilation step
Test/check: or pytest or or

Step 2, Create a pipeline definition file.
In whatever CI tool your repository is connected to, create the simplest possible pipeline definition. The file goes in your repository. Commit it. The exact syntax depends on the tool, but the structure you are filling in is always: trigger (on push), runner (what machine/image), steps (the commands from step 1, in order).

Keep it minimal. No caching, no parallelism, no environment variables for now. Just the bare steps.

Step 3, Push the pipeline file.
Commit and push. Watch the pipeline trigger. Navigate to your CI tool's dashboard and find the run. Watch it execute in real time or read the log after it finishes.

Step 4, Read the log top to bottom.
Find the log for this run. Read it from the first line to the last. You should be able to see: which event triggered the run, the checkout step, the install step, the build or test step, and the final verdict. Notice how each step shows the command that ran and the output from that command.

Step 5, Push a deliberately broken commit.
Introduce a small, obvious failure. Options:
Add a test that asserts something false (e.g., ).
Introduce a syntax error into a file.
Delete a file that the build depends on.

Push this broken commit. Watch the pipeline go red. Read the log again. Find the exact step where it failed and the exact output that explains why.

Step 6, Fix it and push again.
Revert your breakage. Push. The pipeline goes green. You have now seen the full feedback loop: green becomes intentional break becomes red becomes fix becomes green. The belt ran the same sequence every time.

Step 7, Narrate the run.
Open the log from your green run. Annotate it, in comments in the log, in a text file, wherever you like. Label: "This line is the trigger event." "This block is the checkout." "This block is the install." "This is the test output." "This is the verdict." You are producing the lesson's artifact.

Produce the Artifact.

Your artifact is an annotated run log. Below is a template. Replace the bracketed placeholders with real content from your actual run. If your tool formats its logs differently, that is fine, the labels matter, not the exact log syntax.

The artifact is complete when a teammate who did not watch the run could read your annotations and understand, step by step, what happened and why.

Pitfalls.

Pitfall 1: Assuming local pass means CI will pass.
The tell: you run the tests on your laptop, they pass, you push, the pipeline goes red, and your first instinct is that "CI is broken."
Fix: treat local and CI as two different witnesses. Your laptop is subjective, it carries your history. CI is objective, it starts from nothing. When they disagree, CI is the more reliable one. Investigate the gap: what does your machine have that CI does not? Check for undeclared dependencies, uncommitted files, differing runtime versions, and environment variables set in your shell profile.

Pitfall 2: Not reading the log from the top.
The tell: the pipeline fails, you scroll directly to the bottom, see a vague error message ("Process exited with code 1"), and declare the cause mysterious.
Fix: read from the top. Pipeline logs are sequential. The error message at the bottom is often a consequence; the cause is lines above it, the first non zero exit, the first printed error message, the first unexpected output. Train yourself to scan for the earliest anomaly, not the final one.

Pitfall 3: Conflating "the pipeline" with one specific tool.
The tell: a colleague uses a different CI tool and you cannot help them because the YAML keys look different, even though the underlying problem is identical.
Fix: remember the pattern. Trigger becomes clean runner becomes ordered steps becomes exit code verdict. Every tool is an implementation of this pattern. When you see an unfamiliar tool, look for these four elements first. The rest is syntax.

Pitfall 4: Forgetting the runner has no secrets or state by default.
The tell: the pipeline fails at a step that requires authentication, fetching a private package, pushing to a registry, deploying to a cloud provider, and you are confused because it works when you run the command on your laptop.
Fix: your laptop has credentials configured: npm tokens in, AWS credentials in, SSH keys in. The runner has none of these. Credentials must be explicitly injected into the pipeline's environment. This is a feature, not a bug, it forces explicit, auditable credential management. Rung 6 covers this in depth.

Pitfall 5: Confusing an infrastructure failure with a code failure.
The tell: the pipeline goes red, but the failure is "could not connect to registry" or "runner timed out" or "disk full", nothing to do with your code.
Fix: pipeline failures fall into two categories: code failures (your change broke something) and infrastructure failures (the pipeline machinery itself had a problem). Learn to distinguish them by reading the failure message carefully. Infrastructure failures often affect multiple recent runs, not just yours, and they often happen in the setup steps (checkout, install) rather than the test step. If you suspect infrastructure, check whether other pipelines are also failing, and re run the job without changing your code to see if it was transient.

Pitfall 6: Treating a green pipeline as proof rather than strong evidence.
The tell: the pipeline passes, so you assume everything is fine, and then something breaks in production that no test covers.
Fix: a green pipeline means "every check you have configured passed." It does not mean "the software is correct." The pipeline is only as good as the checks inside it. A pipeline with no tests, or tests that cover 5% of the behavior, will go green on almost any change. Rung 2 and beyond build up a richer set of checks. At rung 1, simply internalize: green means "declared checks passed," not "ship without thinking."

Terms Used.
CI/CD pipeline: An automated sequence of steps, triggered by a repository event, that carries a code change through build, test, and optionally deploy on a clean machine, producing a single pass/fail verdict.
Continuous integration (CI): The practice of frequently merging changes into a shared branch and automatically verifying each merge with a build and test run. The goal is to find integration problems early and cheaply.
Trigger: The repository event (push, pull request open, tag creation) that causes the CI system to start a pipeline run. The trigger defines "when does the belt start moving."
Runner: The isolated machine, often a container or virtual machine, that the CI system provisions to execute a pipeline run. The runner is clean and ephemeral: it starts from a known state and is discarded after the run.
Clean environment: The state of a runner at the start of a pipeline run, no project files, no user installed tools beyond the base image, no environment variables except what the pipeline explicitly sets. The clean environment is what makes the pipeline an honest witness.
Exit code: The integer a process returns when it finishes. Zero means success; any non zero value means failure. Pipeline steps are shell commands; the pipeline runtime watches their exit codes to decide whether to continue or stop the run.
Red build: A pipeline run in which at least one step exited with a non zero exit code. The run is marked failed; typically no subsequent steps run after the first failure.
Green build: A pipeline run in which every step exited with code zero. The run is marked passed.
Step: A single command or action within a pipeline, for example, "run " or "run pytest." Steps run sequentially within a job unless configured otherwise.
Stage: A named group of related steps, often with a gate between stages so that a later stage does not start if an earlier one failed. Build, test, and deploy are canonical stage names. (Explored more deeply at rung 2.)
Fail fast: The behavior of stopping a pipeline run as soon as one step fails, rather than running all remaining steps. Fail fast saves time and resources by not executing work whose results are meaningless given the earlier failure.
Artifact: In a pipeline context, a versioned, immutable output produced by the build step, a compiled binary, a Docker image, a ZIP of transpiled files, that later steps (test, deploy) consume. Artifacts are distinct from the source code. (Explored more deeply at rungs 4 and 5.)
Checkout: The pipeline step that clones or fetches the repository at the exact commit that triggered the run, placing source files on the runner's disk.

Going Deeper.

You now understand what a pipeline is, why it exists, and how its simplest form operates. The feedback loop is real and you have seen it personally, green, red, green.

The natural next question is: what exactly should live inside those steps? Specifically, what is the right order of operations, and how do you structure the pipeline so that cheap, fast checks run before expensive, slow ones?

That is rung 2: Build, Test, Deploy as Stages.

At rung 2 you will learn that a pipeline is not just a flat list of commands, it is an ordered sequence of stages with gates between them. The stages have a deliberate logic: run the fastest and cheapest checks first (lint, type check) so you get a signal within seconds; run heavier integration tests after; run the deploy stage only after all verification passes. This structure is called fail fast design, and it is what separates a well engineered pipeline from one that wastes ten minutes of compute every time a developer forgets a semicolon.

Read: Any introductory CI/CD documentation from a tool you have access to, GitHub Actions "Understanding GitHub Actions," GitLab CI "CI/CD pipelines" overview, or CircleCI "Concepts." Skip the reference sections for now; read the conceptual overview only. Notice how the tool describes triggers, jobs, and steps, and map those to the pattern you learned here.

Practice: Add a second check to your pipeline, a linter or a type checker if you don't have one already, or a second test command. Push both a linting error and a test failure on separate commits. Observe: does the linting failure stop the pipeline before the tests run? Should it? Start thinking about order.

Bridge to rung 2: When you push a linting failure and watch the test step still run (because you have not structured your pipeline into stages yet), you will feel the waste firsthand, a minute of test execution that was meaningless because the code was already broken. That feeling is the motivation for rung 2. Bring it with you.


Part 6. Build Test Deploy Stages.

Lesson 2, Build, Test, Deploy: The Stages and Why Their Order Matters.
The pipeline is not a bag of scripts you run in any order: it is a directed conveyor belt where each station hands a verified thing to the next, and a rejection at any station stops the line cold.

Tier: Beginner Lesson handle: A hand drawn or written stage diagram labeling each stage's input, output, the gate between it and the next stage, and one concrete reason that stage's position in the sequence is correct.

Intuition.

Picture a professional kitchen during dinner service. The executive chef has divided the work into stations: prep, cook, plate, pass. Mise en place happens at prep, vegetables are cut, proteins are portioned, sauces are reduced. Nothing leaves prep that is not ready. Cook takes the prepped ingredients and applies heat. Plate assembles the finished components into the dish the guest ordered. Pass is the final check where the chef looks at the plate before it leaves the kitchen.

Now notice what the kitchen does not do. It does not send a raw, uncut chicken breast directly from the walk in cooler to the plating station. It does not plate a dish and then send it back to be cooked. It does not skip the chef's final inspection because the cook said it looked good. Each station has a specific input, ingredients in a defined state, and a specific output, ingredients transformed in a specific way. The output of one station is the only acceptable input for the next. And crucially: if a station rejects something, the dish does not proceed. The guest does not receive a half raw entrée because the cook's station caught a problem.

A CI/CD pipeline is built on exactly this logic. Your source code is the raw ingredients. The build stage is prep and cook combined, it takes source and produces a runnable thing. The test stage is the chef's inspection, it takes the runnable thing and verifies it meets every standard you care about. The deploy stage is the pass and the server runner carrying the plate to the table, it takes the verified thing and places it somewhere real users or downstream systems can reach it. And just like the kitchen, a failed inspection at any station stops the line. You do not deploy code whose tests failed, for the same reason you do not serve a chicken breast the cook flagged as undercooked.

The kitchen analogy carries one more critical insight: the order of the inspection stations matters economically. Checking that the garnish is fresh takes two seconds. Plating a full dish takes five minutes. You check the garnish before you assemble the plate, not after, because catching a bad garnish at two seconds is cheaper than catching it after five minutes of assembly work. In pipelines, lint takes thirty seconds and a full end to end test suite takes twenty minutes. You run lint first. The fail fast, fail cheap principle is not a philosophical preference, it is arithmetic.

What's Actually Happening.

The Canonical Three Stage Spine.

Every CI/CD pipeline, regardless of how many stages it actually has, is built around a three part spine: build, test, deploy. Understanding each stage as a transformation with a defined input and a defined output is the foundational mental model.

The Build Stage.

The build stage consumes source code, the files in your repository at a specific commit, and produces a deployable artifact: a thing that can be run, a thing that is no longer source. For a compiled language like Go or Java, the artifact is a binary or a JAR file. For a containerized application, the artifact is a container image. For a frontend application, the artifact might be a bundle of minified JavaScript, HTML, and CSS in a dist directory. For a Python service that ships as a Docker image, the artifact is that image, which encapsulates the Python runtime, the dependencies, and the application code together.

What the build stage does not do is run your code in a way that validates its behavior. It transforms source into a runnable form. The fact that a build succeeds tells you the source is syntactically coherent enough to compile or package, nothing more. A Java program can compile cleanly and still throw a NullPointerException at runtime. A container image can be built successfully and still crash on startup because an environment variable is missing.

The build stage often includes a sub step that many teams treat as almost synonymous with building: dependency installation. Before you can compile or bundle, you need the libraries your code depends on. Fetching and installing those dependencies is part of the build stage, not a separate stage in the canonical spine, though in practice pipelines often call it out as a distinct step.

Linting and static analysis sit at an interesting boundary. Many teams run a fast linting step before or alongside the compile step, treating it as the very first gate, something so cheap that it runs before anything else. Whether you call that part of "build" or a separate "lint" stage is less important than the principle: put it early because it is cheap and catches a class of errors (style violations, obvious type errors, undefined variables) that would waste time if caught later.

The Test Stage.

The test stage consumes the artifact produced by the build stage and produces evidence of correctness: a test report, a coverage measurement, a set of exit codes that say "all assertions passed." The test stage does not rebuild the source. It takes the thing that was built and verifies that the thing behaves as expected.

This is not a detail, it is a foundational discipline. If the test stage silently rebuilds the source before running tests, you have broken the chain of evidence. The thing that passed tests might not be the same thing that was built. Differences in the build environment, timing, a dependency that resolved differently on the second build, any of these can produce a different artifact. Rung 4 of this ladder is entirely about this discipline: "build once, promote many." For now, the important seed is: the test stage should receive the build artifact, not rebuild it.

Within the test stage, there is a spectrum of sub stages, and their order matters for the same fail fast reason. A typical ordering from cheapest and most likely to catch errors to most expensive looks roughly like this:
Unit tests: Exercise individual functions or classes in isolation, with all external dependencies (databases, network calls) replaced by fakes. Fast, often a full unit suite runs in under a minute. Failures here are highly attributable: a specific function broke in a specific way.
Integration tests: Exercise multiple components together, often with a real (but ephemeral, test only) database or message queue. Slower, seconds to minutes. Failures here indicate a contract between components is broken.
End to end (E2E) tests: Drive the full system through its public interface, often a real browser hitting a real running instance of the application. Slow, minutes to tens of minutes. Failures here indicate a user visible behavior is broken.

The reason you run unit tests before E2E tests is not snobbery about test quality. It is economics. If a function returns the wrong value, a unit test will catch that in seconds. An E2E test might also catch it, but only after spinning up a full environment, navigating to the right screen, and waiting for the test runner. Running the slow test first would waste all that time discovering a bug the fast test would have caught immediately.

Cheapest and most likely to fail checks run first, so a fast test catches what an expensive one would have caught anyway, only slower.

Other checks that often live in or around the test stage include security scanning (checking your dependencies for known vulnerabilities), code coverage thresholds (failing if your tests cover less than a defined percentage of your code), and contract tests (verifying that two services agree on each other's API shapes). Each of these has a cost and a failure likelihood, and those two numbers together determine where in the sequence it belongs.

The Deploy Stage.

The deploy stage consumes the verified artifact, the thing that was built and then passed all tests, and places it somewhere real. That "somewhere real" is an environment: a development environment, a staging environment, a production environment. Deploying means updating a server, pushing to an artifact registry and triggering a rollout, writing to an object store and invalidating a CDN cache, or any number of environment specific mechanics.

The deploy stage is often the most mechanically varied stage across organizations, because what "deploy" means depends entirely on the infrastructure. But its logical position in the sequence is not negotiable: it comes after testing, not before, not concurrently.

A common misunderstanding among people new to pipelines is treating the deploy stage as "just another step", as if it is equivalent in risk to running lint. It is not. Deploy is the stage that changes the state of a real environment. A failed deploy can leave an environment in a partial state. A successful deploy to production that ships a broken binary affects real users. The gate before deploy is the most important gate in the pipeline.

Gates: Where the Line Stops.

A gate is the mechanism by which a failed stage prevents the next stage from running. In practice, a gate is usually just an exit code: if a stage's process exits with a non zero exit code, the pipeline runner treats the stage as failed and stops. It does not proceed to the next stage. It marks the pipeline as a red build and notifies whoever needs to know.

This is worth making explicit because it is so simple that people sometimes look past it. There is no magic. The build step runs a compiler; if the compiler exits non zero, the stage fails. The test step runs a test runner; if the test runner exits non zero because assertions failed, the stage fails. The deploy step runs a deployment script; if the script exits non zero because the deployment failed, the stage fails. Gates are just the convention that a non zero exit code means "stop here."

What gates prevent is equally important to state plainly:
If the build fails, there is nothing to test. You cannot run tests against source code that did not produce a runnable artifact. The gate after build ensures you do not attempt this.
If the tests fail, there is nothing safe to deploy. You have evidence that the artifact does not behave correctly. The gate after test ensures you do not push broken code to an environment.
If the deploy to staging fails, there is nothing to promote to production. You have evidence that the artifact cannot be successfully installed in an environment resembling production. The gate after staging deploy ensures you do not attempt production.

Gates make the pipeline an automated quality enforcer rather than an automated task runner. Without gates, a pipeline is just a sequence of scripts that all run regardless of what happened before, which is almost worse than nothing, because it gives the appearance of rigor without the substance.

A non zero exit code at any stage halts the line, exactly the gate an inspection station enforces in the kitchen.

The Fail Fast, Fail Cheap Economy.

The fail fast principle has two parts that are easy to conflate but are distinct:

Fail fast means catching failures as early in the pipeline as possible, ideally in the first stage, ideally in the first step of the first stage. The earlier a failure is caught, the less time was spent on work that was going to be discarded anyway. If lint catches a syntax error in thirty seconds, you have not paid the sixty second compile time, the three minute unit test run, the ten minute integration test run, or the twenty minute E2E run that would also have failed.

Fail cheap means that the checks most likely to fail should run when the cost of running them is lowest. A lint check is cheap to run and, for teams that don't run it locally, catches a surprisingly high fraction of trivial errors. Compile catches type errors and other syntactic problems. Unit tests catch logic errors in individual components. These checks have low running cost and high failure rate, they should run first. E2E tests have high running cost and relatively low failure rate (most of the time, when unit and integration tests pass, E2E passes too), they should run last.

This is not just about wall clock time for a single developer waiting on a result. It is about compute cost across all the developers on a team, all day, every day. If you have forty engineers, each pushing three commits a day, and each pipeline run is forty five minutes because you front load E2E tests, you are burning forty five engineer minutes per push discovering bugs that a two minute lint and compile would have caught. Over a year, the accumulated waste is staggering.

The economic framing also explains why teams sometimes add steps that seem redundant. Running both a fast lint and a slower static analysis tool makes sense if they catch different classes of errors: the fast tool runs first and catches the obvious problems, the slower tool runs after and catches the subtle ones. You pay the cost of the slower tool only when the fast tool said things look okay.

Stages Are a Spectrum, Not a Binary.

The canonical three stages, build, test, deploy, are a conceptual skeleton, not a prescription. Real pipelines often have five, eight, or twelve named stages, or group the three canonical stages into finer grained steps. There is no rule that says "you must have exactly three stages."

What you are actually building when you design a pipeline is a sequence of named checkpoints, each with a defined input, a defined output, and a gate. Whether you call the first three checkpoints "install dependencies," "compile," and "run lint" or lump them all into "build" is a matter of taste and observability. The key question is: when the pipeline fails, can you tell which checkpoint caught the failure? If a monolithic "build" stage fails and you cannot tell whether it was a dependency resolution error, a compile error, or a lint violation, your stage boundaries are too coarse.

On the other side, stages that are too fine grained create overhead: each stage transition costs setup time (checking out code, restoring caches, pulling the runner environment), and a pipeline with thirty nano stages might run slower than a sensible pipeline with eight stages because of transition overhead alone.

The right granularity is: fine enough that a failure is attributable to a specific, actionable problem, and coarse enough that transition overhead does not dominate runtime.

Some stages can also run in parallel. If you have three independent test suites, a unit suite, a security scan, and a visual regression suite, that all take the same artifact as input and do not depend on each other's output, you can run them simultaneously and wait for all three to pass before allowing the deploy stage to proceed. This is a preview of rung 5 of this ladder, which covers parallelism and caching as techniques for a fast pipeline. For now, the takeaway is that "sequence of stages" is the default shape, but stages that have the same input and no shared output can be fanned out.

The Chain of Evidence: A Seed.

There is a principle that matters deeply and that rung 4 covers in full, but you should plant it now because it affects how you think about stage design from the start.

The artifact that runs in production should be the exact artifact that passed your tests. Not a rebuilt version of the same source at the same commit, the same artifact, provably. If the deploy stage rebuilds the application from source before deploying it, you have lost the chain of evidence. The tests were evidence about a specific binary. A rebuild might produce a different binary because a dependency version resolved differently, the build environment has a different toolchain version, or some build step is nondeterministic.

In a well designed pipeline, the build stage produces an artifact, say, a container image identified by a specific digest, and stores it somewhere (an artifact registry). The test stage pulls that exact artifact by its digest and runs tests against it. The deploy stage pulls that same exact artifact by its digest and deploys it. Every downstream stage refers to the artifact by its immutable identifier. Nobody rebuilds.

The same digest travels through every stage, so the thing that passed tests is provably the thing that ships.

This does not need to be fully solved at rung 2. But design your stage boundaries so that there is a clear "what was built" output that travels through the pipeline. The habit of treating each stage as a transformation with a persistent, identifiable output is what makes that discipline natural later.

The Workflow (Copy This).

This is the process for designing the stage sequence of a new pipeline, or auditing an existing one.
List every action the pipeline needs to take, without worrying about order. Write each action as a one liner: "run lint," "compile the binary," "run unit tests," "run integration tests against a real database," "build the Docker image," "run E2E tests," "push the image to the registry," "deploy to staging," "run smoke tests against staging," "deploy to production."
Classify each action by cost, roughly how long does it take when it runs? Use buckets: seconds (under one minute), short (one to five minutes), medium (five to twenty minutes), long (over twenty minutes).
Classify each action by failure likelihood, how often does this action catch a problem, out of all the times it runs? Use buckets: high (catches failures frequently, perhaps daily), medium (catches failures occasionally, perhaps weekly), low (rarely catches anything but is a critical backstop).
Identify dependencies, which actions require the output of a prior action? Compile requires dependencies to be installed. Unit tests require the compiled binary. E2E tests require the built container image to be running. Draw these dependency arrows.
Order the actions using three rules: (a) dependencies first, an action cannot run before the actions it depends on; (b) cheapest and most likely to fail first among actions at the same dependency level; (c) actions with no shared dependencies and the same input can run in parallel.
Name the stage boundaries, group actions into stages at the points where a failure in one action should stop a class of subsequent actions. Build related actions form the build stage. Verification actions form the test stage. Promotion actions form the deploy stage.
Label each stage with its input and output: what does this stage receive, and what does it produce that the next stage will consume? If you cannot name both, the boundary is unclear.
Mark the gates: where does a failure in this stage prevent the next stage from running? Every stage boundary should be a gate.
Write out the sequence in order, with gates marked. Review it against the fail fast principle: could any slow action be preceded by a faster action that catches most of the same failures?
Identify the chain of evidence artifact: what is the thing that build produces and that test and deploy both consume by identity? Name it explicitly. If there is no such thing, the pipeline is rebuilding between stages and the chain is broken.

Produce the Artifact.

The handle for this lesson is a stage diagram. Here is the template. Fill in every cell for your actual pipeline.

For each stage you have, fill in: input, steps with cost and failure rate estimates, output, gate condition, and one sentence justification for the stage's position. The position justification forces you to articulate why this stage cannot run before the one preceding it, and why it should not run after the one following it.

Pitfalls.

Pitfall 1: Slow tests before fast ones

The tell: your pipeline runs E2E tests or a slow integration suite before unit tests. A developer pushing a trivial function change waits twenty five minutes to learn there was a missing import.

Fix: Audit each test step and sort by execution time, ascending. Every step that is slower than the next step should be examined: does it catch failures the faster step would also catch? If yes, move it after. If it catches distinct failures, accept the order but add a comment explaining why.

Pitfall 2: Treating deploy as "just another step" with no gate

The tell: the deploy step runs regardless of whether prior steps succeeded, or the pipeline has no concept of a gate, it runs all steps sequentially and reports "pipeline complete" even when steps failed.

Fix: Make the gate explicit. Every CI system provides a way to fail a pipeline on non zero exit codes and to mark subsequent stages as skipped or blocked. Verify your configuration actually does this; do not assume. Run a test where you deliberately break a test assertion and confirm that the deploy step does not run.

Pitfall 3: A stage that rebuilds what the prior stage produced

The tell: the deploy stage runs again from source, or the test stage re runs before running. The artifact that was built in the build stage is not passed to downstream stages.

Fix: The build stage should store its artifact (push to a registry, upload to artifact storage, pass as a pipeline artifact). Downstream stages should retrieve that stored artifact by its identifier. The deploy stage should pull the image by digest, not rebuild it. If you cannot point to the specific artifact that was tested, the chain of evidence is broken.

Pitfall 4: No clear input and output per stage, so failures are unattributable

The tell: a monolithic "CI" stage runs install, compile, lint, unit tests, integration tests, E2E tests, and deploys all in one block. When it fails, the log is hundreds of lines and the failure reason requires archaeology to find. Developers treat the pipeline as a black box.

Fix: Break the monolith at meaningful checkpoints. Each checkpoint should have a name that describes the transformation it performs and should produce observable output (a file, an exit code, a test report) that can be inspected independently. When a developer sees "Stage 2 / Step 3, Integration Tests: FAILED," they know exactly where to look.

Pitfall 5: Over stuffing one stage with unrelated concerns

The tell: a single "test" stage runs unit tests, builds documentation, generates an OpenAPI spec, uploads artifacts to an S3 bucket, and sends a Slack notification. When it fails, the reported failure might be a Slack API timeout, completely unrelated to whether the code is correct.

Fix: Stages should be coherent. Group actions that share the same purpose and the same input. Notifications, documentation generation, and artifact publishing are not verification steps; they should be their own stages with their own gates (or post pipeline steps that run regardless of outcome, which some systems support). A stage failure should mean "the code did not meet this quality standard," not "some side effect we attached to this stage encountered an infrastructure hiccup."

Pitfall 6: Gates that exist on paper but are bypassed in practice

The tell: the pipeline has a "deploy" gate requiring tests to pass, but there is an emergency bypass procedure that everyone uses routinely, or the gate is a manual approval step that gets rubber stamped by whoever is on call without actually reviewing the test results.

Fix: Gates are only as strong as the process that enforces them. Automated gates enforced by exit codes are stronger than manual approvals enforced by social norms. If your emergency bypass is used more than once per quarter, investigate why, the gates may be too slow, too noisy, or too fragile, and the fix is improving the gates, not routinely skipping them.

Terms Used.
Stage: A named group of steps in a pipeline that together perform one phase of the build test deploy process. Each stage has a defined input and output and is separated from the next by a gate.
Step: A single command or action within a stage, for example, running, executing, or pushing a Docker image. Steps run sequentially within a stage unless explicitly parallelized.
Gate: The mechanism by which a failed stage prevents subsequent stages from running. In practice, a gate is typically the rule that a non zero exit code from any step marks the stage as failed and stops the pipeline.
Build stage: The first canonical pipeline stage, which consumes source code and produces a deployable artifact. Success means the source compiles or packages without error; it does not mean the artifact behaves correctly.
Test stage: The second canonical pipeline stage, which consumes the build artifact and produces evidence of correctness, test reports, coverage measurements, scan results. Success means the artifact passed all defined quality checks.
Deploy stage: The third canonical pipeline stage, which consumes the verified artifact and places it in a target environment. Success means the artifact is running and reachable in that environment.
Fail fast: The pipeline design principle that failures should be caught as early in the pipeline as possible, minimizing the work done before a failing change is identified.
Exit code: The numeric value a process returns to its caller when it finishes. By convention, 0 means success and any non zero value means failure. Pipeline runners use exit codes to determine whether a step or stage passed.
Artifact: The deployable output of the build stage, a binary, a container image, a bundle of static files, or any other form the application takes that can be placed in an environment and run.
Red build: A pipeline run that failed, one or more stages exited non zero. A red build means no further stages ran past the point of failure.
Green build: A pipeline run in which all stages passed, every step in every stage exited zero. A green build is evidence (not a guarantee) that the artifact meets the quality standards encoded in the pipeline.
CI/CD pipeline: The automated, commit triggered sequence of stages that carries a code change through build, verification, and deployment on a clean, reproducible environment.
Trigger: The event that starts a pipeline run. Typically a push to a branch or a pull request open/update event in the version control system.
Clean environment: A pipeline execution environment that starts fresh for each run, without state left over from prior runs. Ensures reproducibility and prevents "works on my machine" failures.
Deployable artifact: The output of the build stage in a form that can be placed in an environment and run, a self contained unit that does not require source code or build tools to execute.
Chain of evidence: The guarantee that the artifact tested in the test stage is the same artifact deployed in the deploy stage, identified by an immutable reference like a content digest.
Parallelization: Running multiple pipeline steps or stages simultaneously when they have the same input and do not depend on each other's output, reducing total wall clock time.

Going Deeper.

Read:
The Wikipedia entry on "Continuous integration" covers the conceptual history of why automated build and test pipelines emerged, which provides useful context for understanding why the stage ordering conventions developed the way they did.
The book Continuous Delivery by Jez Humble and David Farley (chapters 2, 5 in particular) covers the deployment pipeline concept in depth, including the discussion of commit stages, acceptance stages, and the economics of stage ordering. It is the foundational text for this material.
The Google SRE book's chapter on release engineering discusses what "verified" means at scale and how artifact provenance connects to the trust you can place in a green build.

Practice:
Take any existing pipeline you have access to, a GitHub Actions workflow, a GitLab CI file, a Jenkins pipeline, and produce the stage diagram from the "Produce the artifact" section above. Fill in every row. You will likely find at least one stage whose input or output you cannot name precisely, or one stage ordering choice you cannot justify. That is the diagnostic value.
Deliberately introduce a failure at each stage, break a test assertion, introduce a syntax error, make a deploy command fail, and verify that the pipeline stops at the gate and does not proceed to the next stage. If it proceeds anyway, you have a broken gate.
Time each stage of a pipeline you control. Plot them on a timeline. Identify the slowest stage and ask: is there a cheaper check that catches most of the same failures, which could run before it?

Bridge to Rung 3, Pipeline as Code:

Rung 3 asks: where does the pipeline itself live? The answer is that the pipeline configuration, the ordered list of stages, the commands each stage runs, the gate conditions, the environment variables, should live as a file in your repository, beside the application code, version controlled the same way. This has consequences that are easy to underestimate: it means the pipeline is reviewable in pull requests, it means changes to the pipeline are auditable in the git log, it means the pipeline for a feature branch can differ from the pipeline for the main branch, and it means you can roll back a pipeline change by reverting a commit. Rung 3 covers all of this, what the file looks like, what belongs in it, what must be kept out of it (secrets, environment specific values), and how branch awareness works. The mental model from rung 2, stages, inputs, outputs, gates, is the content the pipeline as code file encodes. Rung 3 is about where that encoding lives and what that choice implies.


Part 7. Pipeline As Code.

Rung 3, Pipeline as Code: The Pipeline Lives in the Repo.
The pipeline is source code: a version controlled file beside your app code makes your delivery process reviewable, diffable, revertible, and branch aware, while keeping secrets and environment specifics deliberately out.

Tier: Novice Lesson handle: Author or convert a pipeline as a version controlled file structured into named stages and steps, make and review a one line change to it through a pull request, proving it is diffable and revertible, and document what you deliberately kept out of the file and why.

Intuition.

Picture two restaurant kitchens side by side.

In the first kitchen, every dish is made from a recipe that exists only inside the head chef's memory. New cooks learn by watching over the chef's shoulder. When the head chef is out sick, production slows to a crawl. When a dish changes, a sauce swap, a cooking time adjustment, nobody writes it down. Nobody reviews the change. Three weeks later, two cooks are making the same dish differently and nobody can tell you which version is correct or when the divergence happened. The process is real, it produces food, but it is invisible and unauditable.

In the second kitchen, every recipe is written on a card and taped inside the relevant station. When a new cook joins, they read the card. When a change is proposed, say, roasting the garlic instead of sautéing it, someone edits the card, proposes the edit during a pre shift meeting, and the other cooks look it over before it becomes official. The card goes into a binder with dates on every revision. If the change makes the sauce worse, you pull last week's card from the binder and you're back. Any cook can execute the dish, alone, at 2 AM, by reading the card.

Your CI/CD pipeline is the recipe. The question is: does it live in someone's head (or someone's browser session), or does it live on a card in the binder?

The moment you write your pipeline as a file and commit it to the same repository as your application code, something changes categorically. The pipeline stops being a configuration artifact that belongs to a tool and starts being a first class engineering artifact that belongs to the team. It gets read. It gets questioned. It gets improved deliberately rather than accidentally. And the history of every change to it is preserved with full context, the same way the history of every change to your application code is preserved.

That is the core of pipeline as code: not a particular file format, not a specific CI platform, but the discipline of making your delivery process a written, versioned, reviewable artifact that lives in your repository.

What's actually happening.

The two worlds: UI click configuration vs. a file in the repo.

Before pipeline as code became the dominant approach, most CI/CD systems stored pipeline configuration in the tool's own database, accessible through a web UI. You'd log into Jenkins, click through forms, fill in text boxes, and your build was configured. The configuration lived in the CI server, not in your code.

This created a subtle but serious problem: the application code and the instructions for how to build and ship that application were stored in two completely different places, owned by two completely different systems, with two completely different change histories. You might have a git log going back years for your application, but for your pipeline, you had whatever audit log the CI tool happened to keep, often shallow, often opaque, and not meaningfully correlated to your code history.

Today's dominant approach is the opposite: a YAML file (or equivalent) committed to the root of your repository, read and executed by the CI runner whenever a trigger fires. The CI tool becomes a dumb executor. The intelligence, the stages, the commands, the conditions, the dependencies between jobs, all of it lives in the file. The tool just reads and runs.

This shift is not cosmetic. It changes what the pipeline is, ontologically.

Reviewable: the PR contains the whole change.

When your pipeline is a file in the repo, something elegant becomes possible: a pull request can contain both the application change and the pipeline change required to support it. If you add a new service that needs a separate build step, you add the service code and you add the build step in the same PR. Reviewers can look at both at once. They can ask: "Wait, why does this new step run before the integration tests rather than after?" They can catch a misconfigured environment variable before it ever executes. They can verify that the new deploy target is correct for this environment.

This is a qualitative improvement over a pipeline that lives in a UI. With a UI configured pipeline, the reviewer of your application PR has no way to know that you also quietly updated the pipeline in a separate browser session. Those two changes are invisible to each other. With a file, they are atomic, the same commit, the same diff, the same review.

Code review is the mechanism by which teams share knowledge and catch mistakes. Extending that mechanism to cover how software ships, not just what it does, is enormously valuable.

Diffable: you can see exactly what changed.

Git diffs are one of the most powerful debugging tools in software development. When something breaks, the first question is always: "What changed?" With pipeline as code, "what changed in the pipeline" is answerable with the same tools and the same confidence as "what changed in the application."

You can run (or whatever your file is called) and see every commit that touched the pipeline, with the author, the timestamp, and the commit message. You can run and see the exact diff, what line was added, what line was removed, what parameter was changed. If deployments started failing last Tuesday and you can see that the pipeline file changed last Tuesday, you have a lead. If you can see that the change was a timeout value being halved, you probably have your answer.

Compare this to a UI configured pipeline. The CI tool might keep an audit log, but it is almost never as detailed as a git diff. It often lacks the "why", there's no commit message explaining the intent. It is stored separately from your code history, so correlating a pipeline change with an application change requires cross referencing two systems. With a file, correlation is free.

Revertible: a bad change undoes like any commit.

Distributed version control systems are extraordinarily good at one thing: managing the history of text files and making it easy to move between states in that history. When your pipeline is a text file in your repo, you inherit all of that capability for free.

If a pipeline change breaks your builds, you don't need to remember what the old setting was, find the right section in the UI, and manually type it back. You run or you open a PR that restores the previous state, and every runner that picks up the new commit gets the old behavior immediately. The rollback is the same operation as any other change: a commit, reviewed, merged.

This sounds simple, but it is meaningfully safer than the alternative. Manual rollbacks of UI configuration are error prone. You might restore one field and forget another. You might restore to a state that was already partially changed for a separate reason. With a revert commit, the entire state of the file at the prior point is restored atomically.

Branch aware: the pipeline is part of the branch.

This one is underappreciated until you need it. When your pipeline lives as a file in your repo, the version of the pipeline on any given branch is exactly the pipeline that the author of that branch intended for that branch's code.

Say your main branch deploys to production via ECS. You have a feature branch that is experimenting with deploying to a Kubernetes cluster instead. With pipeline as code, the feature branch can have a modified pipeline file that deploys differently. When that branch runs in CI, it uses its own pipeline, not the pipeline from main. The experiment is safe and isolated. The main branch's pipeline is completely unaffected.

With a UI configured pipeline, there is typically one pipeline for the repo, and changes to it take effect immediately for everyone. Experimentation is dangerous because a change you make to try something on your branch affects every other branch running through that pipeline at the same time.

Each branch runs whatever pipeline file is checked out on it, so the experiment cannot leak into main.

Branch awareness also matters for long running parallel development. If your team is working on two separate features simultaneously, each with different infrastructure requirements, they can maintain different pipeline configurations on their respective branches without stepping on each other. The merge resolves conflicts in the pipeline file the same way it resolves conflicts in any other file.

Structure: stages, steps, and what to parameterize.

A well structured pipeline file mirrors the conceptual structure of your delivery process: stages that represent major phases (build, test, deploy), and steps within each stage that represent individual commands or actions.

The stage boundary is a meaningful checkpoint. Stages typically run in sequence, with each stage only beginning if the prior stage succeeded. This is the fail fast principle in practice: you do not spend ten minutes running integration tests if the unit tests failed in thirty seconds. The cheap check gates the expensive one.

Steps within a stage are the atomic units of work. A step might be a shell command, a call to a reusable action, or a reference to a shared script. Steps within a stage often share an environment, the same working directory, the same set of environment variables, while stages on different runners get genuinely clean environments.

Each stage gates the next, so an expensive stage never runs after a cheap one has already failed.

When structuring your file, distinguish between what is structural (the sequence of stages and the commands that execute them) and what legitimately varies (the name of the image to deploy, the timeout for a specific test suite, the region to deploy to). Things that vary by environment or by team preference should be parameterized, turned into variables or inputs, rather than hardcoded. This makes the file adaptable without requiring a reader to hunt for magic strings buried in the middle of commands.

But parameterization has a hard limit. A pipeline file can become so abstract that it is unreadable, a forest of variable references with no clear sense of what actually happens when you commit. The goal is not maximum configurability. The goal is clarity with appropriate flexibility. If a value will genuinely never change, hardcode it. If it will vary across two specific environments, parameterize it. If you are tempted to parameterize everything "just in case," step back: that path leads to a pipeline framework that requires a manual to understand.

DRY without over abstracting: avoiding copy paste drift.

One of the most common failure modes in pipeline files is copy paste duplication. A team defines a three step deploy process for their web application, then needs a slightly different version for their API service, so they copy the entire section and tweak two lines. Six months later, the original section has been updated for a security fix, but the copy hasn't. Now the two services deploy differently, and nobody knows why, and the team is debugging a production incident at midnight because of a configuration drift that originated in a pipeline file.

The solution is the same as in application code: don't repeat yourself. Most modern CI systems provide some mechanism for reuse, composite actions, reusable workflow files, matrix strategies that fan out one job definition over multiple values, anchors in YAML. You don't need to master all of these at rung 3. What you need is the discipline to notice when you are copying a block of pipeline configuration and to pause before you paste it. At minimum, leave a comment noting that this section is intentionally similar to another and documenting the difference. Better: find the mechanism your CI platform provides for sharing job logic and use it.

The full spectrum of pipeline templating, building a golden path that an entire organization's pipelines can inherit from, is the domain of rung 10. At rung 3, the habit to build is: copy paste in pipeline files is a code smell, not a convenience.

The boundary: what belongs in the file and what does not.

The file should contain everything about the structure and behavior of the pipeline that is the same regardless of where it runs. This means: the list of stages, the commands in each step, the trigger conditions, the branch filters, the notification logic, the names of the tools used.

The file should never contain: secrets, passwords, API tokens, private keys, or any credential of any kind. It should also avoid hardcoded environment specific values that belong to a specific deployment target, the hostname of your production database, the ARN of a production IAM role, the URL of your staging environment. These are not structural; they are contextual. They belong in the runtime environment of the runner, injected via the CI platform's secret or environment variable management.

The reason is not just security (though that alone is sufficient). It is also about correctness. If you hardcode a production database URL into your pipeline file, then every branch, every pull request, every experimental run, is pointing at production. The moment a developer on a feature branch triggers CI, they are running commands against real production infrastructure. This will eventually cause an incident.

The principle is: the pipeline file describes the shape of the delivery process. The runtime environment provides the substance, the actual credentials, the actual endpoints, the actual values that make the process execute against a specific real target. Keeping these two concerns separate makes the file safe to read, safe to share, and safe to merge without any actor in the review chain needing access to production secrets.

The file describes the shape of the process, the runtime supplies the substance.

This separation also enables a powerful property: the reproducible from repo principle. Someone who clones your repository, including a new team member on their first day, or an auditor reviewing your delivery process, can read your pipeline file and understand the complete intent of how your software is built, tested, and deployed. They may not have the secrets required to execute it against production, and they should not. But the structure, the logic, the sequence, the commands, all of it is visible and auditable from the file.

The workflow (copy this).

Follow these steps when authoring a new pipeline file or converting an existing UI configured pipeline to code.

Step 1: Identify the stages your delivery process actually has.
Write them down in plain English before touching a file. Typical set: Build, Test, Deploy. Some pipelines have additional stages: Lint/Static Analysis before Build, Integration Test after Unit Test, Deploy to Staging before Deploy to Production. Name your stages what they actually are, not generic labels.

Step 2: For each stage, list the commands that must run.
Be concrete. Not "run tests" but or or. Not "build the image" but. The specificity matters: the pipeline file is the authoritative documentation of exactly what commands execute, so vagueness defeats its purpose.

Step 3: Identify what legitimately varies.
Go through your command list and highlight any value that will differ between branches, environments, or runs. Image names, version tags, timeout values, parallelism settings, deployment targets. These are candidates for parameterization. For each candidate, decide: is this actually going to vary, or am I parameterizing for theoretical flexibility? Only parameterize real variation.

Step 4: Identify what must NOT be in the file.
Make a written list of everything you are deliberately keeping out: every secret, every credential, every environment specific URL, every API key. Note where each of these will live instead, typically the CI platform's secrets manager or environment variable settings. This list becomes your "kept out" documentation, which is part of the lesson handle.

Step 5: Draft the file.
Start with the simplest possible structure that covers your identified stages and steps. Resist the temptation to add error handling, notifications, caching, or optimizations at this stage. Get the basic sequence working first. Name your stages and steps clearly, a reader should be able to understand what each section does from the name alone, without reading the commands.

Step 6: Commit the file to the repository.
Not to main, to a branch. Open a pull request. Ask a colleague (or, if you are working alone, ask yourself after a break) to review the file as if they had never seen it before. Can they read it and understand what happens when code is pushed? Can they tell where the secrets are expected to come from? Does the stage order make sense?

Step 7: Make a deliberate one line change via PR.
Change one concrete value in the file, a timeout, a branch filter, a step name, via a new pull request. Observe what the diff looks like in the PR. Notice that you can see exactly what changed, who changed it, and why (from the commit message). Approve and merge the change.

Step 8: Verify revertibility.
Either revert the change via another PR, or use to demonstrate that the pipeline returns to its previous state. Confirm that subsequent CI runs use the reverted configuration.

Step 9: Document what you kept out.
Write a short (five to ten line) companion note, a comment block at the top of the pipeline file, a section in your team's runbook, or a separate markdown file, listing each excluded item and where it lives instead.

Produce the artifact.

Your deliverable has three parts.

Part 1: The pipeline file itself.

Here is a minimal template structure illustrating the house anatomy. Fill in the commands that are accurate for your project.

Part 2: The pull request diff.

After making your one line change via PR, capture (screenshot, link, or paste) the diff as it appeared in the PR review interface. The diff should show:
Which file changed (the pipeline file path)
The exact line that was removed (shown in red)
The exact line that was added (shown in green)
No other changes, proving that the pipeline change is isolated, visible, and reviewable independent of application code changes

Part 3: The "kept out" list.

Pitfalls.

Pitfall 1: Secrets pasted into the pipeline file
The tell: you see a literal API key, password, base64 encoded credential, or private key value anywhere in your YAML file. It might be in a block, an block, or hardcoded as an argument to a command.
Fix: remove the secret immediately and rotate it, the moment a secret is committed to a repository, even briefly, you must assume it is compromised, because it may have been indexed by any number of systems (the git hosting platform, your IDE's sync, a build log mirror). Replace it with a reference to a secret managed by your CI platform. Audit all prior commits to ensure the secret does not appear in history; if it does, the rotation is non optional.

Pitfall 2: Copy paste duplication that drifts
The tell: you have two or more sections of your pipeline file that are nearly identical, with small variations, two deploy jobs that differ only in the environment name, two test jobs that differ only in the test suite path, two build jobs that differ only in the platform flag.
Fix: if your CI platform supports matrix builds, reusable jobs, or composite actions, reach for one of those. If you are not yet confident with those features, at minimum add a comment documenting the duplication and the specific difference between the copies. Set a calendar reminder to revisit the duplication within two weeks. The danger is not the initial copy paste; it is the silent drift that accumulates when one copy is updated and the other is not.

Pitfall 3: Over parameterizing into unreadable abstraction
The tell: your pipeline file has more variable references  than actual commands. A reader cannot determine what the pipeline does without first reading a separate document explaining what each input means. The file has been so thoroughly generalized that it cannot be understood in isolation.
Fix: pull back toward concreteness. If a value will never actually vary, hardcode it. If a value varies across two specific cases, parameterize those two cases, but keep the parameter names descriptive enough that their meaning is obvious from context. Prefer a pipeline that is 90% clear to a newcomer over one that is maximally DRY but requires an expert to interpret. Save the heavy abstraction for the golden path templates of rung 10.

Pitfall 4: UI overrides that silently diverge from the file
The tell: the pipeline file says one thing, but actual CI behavior is different, jobs run in a different order, different environment variables are set, certain steps are mysteriously skipped, because someone made an override through the CI platform's web UI after the file was committed.
Fix: treat the file as the single source of truth and treat the UI as a read only view. Most modern CI platforms allow you to disable or restrict UI based overrides; enable those restrictions if available. Audit your CI configuration periodically by reading the file and comparing it to actual pipeline execution. If you find a divergence, track down who made the UI change, move the intent of that change into the file via a PR, and remove the override.

Pitfall 5: Treating the pipeline file as a second class citizen
The tell: pipeline changes are made without PR review. Pipeline changes are committed with messages like "fix ci" or "trying something." Nobody reviews the pipeline file when reviewing application PRs, even when the application change is directly related to how the software is built or deployed. New team members are never shown the pipeline file as part of onboarding.
Fix: establish the norm explicitly: the pipeline file is code, and it gets the same treatment as application code. Pipeline changes require a PR and at least one reviewer. Pipeline related commit messages should describe intent, not just action ("increase deploy timeout to avoid false failures on slow instances" rather than "fix deploy"). When onboarding a new team member, walk them through the pipeline file early and explain each stage's purpose. The pipeline file is documentation of how your team ships; treat it accordingly.

Pitfall 6: Hardcoding environment specific values that couple stages to targets
The tell: your pipeline file contains literal hostnames, IP addresses, bucket names, queue URLs, or other resource identifiers that belong to a specific environment. The file is not just describing the delivery process; it is baking in the targets.
Fix: separate the what (the structure of the delivery process) from the where (the specific targets the process runs against). Use environment variables or CI platform environments to inject the targets at runtime. This allows the same pipeline file to be used across development, staging, and production environments by simply changing the values that are injected, without touching the file itself. It also prevents feature branch runs from accidentally pointing at production resources.

Terms used.
CI/CD pipeline: The automated, commit triggered sequence of stages, typically build, test, deploy, that carries a code change from commit to running software.
Pipeline as code: The practice of defining a CI/CD pipeline as a version controlled text file committed to the same repository as the application it builds and deploys.
Stage: A major phase of the pipeline (e.g., Build, Test, Deploy). Stages run in sequence; later stages depend on earlier ones succeeding.
Step: An atomic unit of work within a stage. A step is typically a single command, script invocation, or call to a reusable action.
Job: In many CI systems, a job is the unit of execution that maps to a runner. A stage may consist of one or more jobs; jobs within a stage can run in parallel.
Trigger: The event that causes the pipeline to start. Common triggers: a push to a branch, the opening of a pull request, a merge to main, a scheduled time.
Runner: The machine (physical, virtual, or container) that executes the steps of a pipeline job. Runners are typically clean and ephemeral, they start fresh for each job.
Fail fast: The principle of running cheap, fast checks before slow, expensive ones, so that the most common failures are caught early and the pipeline exits quickly rather than running to completion before surfacing a problem.
Secret: A sensitive credential (API key, password, token, private key) that must be available to the pipeline at runtime but must never be stored in the pipeline file or visible in logs.
Secret injection: The practice of making a secret available to a pipeline job at runtime, via the CI platform's secret management system, without the secret ever appearing in the pipeline file or commit history.
Secret masking: The CI platform's automatic replacement of secret values with a placeholder string (often asterisks) in build logs, preventing accidental exposure.
Environment: A specific deployment target with its own configuration, credentials, and infrastructure. Common environments: development, staging, production.
Environment specific config: Values (hostnames, resource identifiers, credentials) that vary by environment. These should be injected at runtime, not hardcoded in the pipeline file.
Branch aware pipeline: A pipeline that uses the version of the pipeline file present on the current branch, enabling each branch to define its own build and deploy behavior independently.
Reproducibility: The property of a process that produces the same result given the same inputs. A pipeline file in the repo contributes to reproducibility by ensuring the delivery process is fully specified and not dependent on invisible UI configuration.
Source of truth: The authoritative, canonical location for a piece of configuration or data. In pipeline as code, the pipeline file is the source of truth for the delivery process; the CI platform's UI is a view, not the source.
Rollback: Returning a system to a prior known good state. With pipeline as code, a pipeline rollback is a, the same operation as any other code rollback.
Artifact: The deployable output produced by the build stage, a compiled binary, a container image, a zip file, a package. (Explored in depth at rung 4.)
Declarative configuration: Configuration that describes desired state rather than imperative steps. Pipeline YAML files are typically declarative at the stage/job level, with imperative commands at the step level.

Going deeper.

Read:
Your CI platform's documentation on its pipeline file format. Whatever platform you use, GitHub Actions, GitLab CI, CircleCI, Buildkite, Drone, Jenkins with Jenkinsfile, the reference for its YAML syntax is the authoritative source for what fields exist and what they do. Read at least the "getting started" and "workflow syntax" sections.
The official documentation for your platform's secrets management. Understand specifically: how secrets are scoped (per repo, per environment, per organization), what protections are available for untrusted pull requests, and what "secret masking" guarantees your platform provides.
The git documentation for, and. These three commands are your primary tools for interrogating the history of your pipeline file and undoing changes to it.

Practice:
Take an existing project, even a simple one with a few tests, and write a pipeline file from scratch. Do not consult any existing pipeline file you may have; derive the stages and steps from first principles based on the project's build instructions. Then commit it, open a PR, and make a deliberate change through the PR process.
Find a pipeline file in an open source project on GitHub. Read it cold, without running it, and see how much of its behavior you can infer from the file alone. Note where it is clear and where it requires additional context. Ask yourself: where would secrets come from for this pipeline? What would break if the test stage were removed?
Practice the revert: make a one line change to your pipeline file, commit it to main (in a test repo, not a production one), observe the effect on CI, then run to produce a revert commit, push it, and observe CI returning to its prior behavior.

Bridge to rung 4:
Rung 3 establishes that the pipeline file is the source of truth for delivery process structure. Rung 4 asks: what does the pipeline actually produce, and how should that output be handled? The artifact, the deployable thing your build stage creates, is at the center of rung 4. The key insight is that you should build it once and promote that single immutable artifact through every environment, so that what your tests ran against in staging is provably the same thing that reaches production. Understanding this requires understanding what makes an artifact immutable, how artifact identity is established, and why rebuilding from source at each environment boundary undermines the guarantees you are trying to establish. Head to rung 4 when you have your pipeline file committed, reviewed, and producing an output, and you find yourself wondering whether the thing you built in CI and the thing you deployed to staging are actually the same.


Part 8. Artifact Build Once Promote Many.

L04, The Artifact: Build Once, Promote Many.
The most important sentence in delivery: build the deployable artifact exactly once, then move that identical object through every environment, so what you tested is provably what you ship.

Tier: Novice Lesson handle: A promotion flow doc naming your service's artifact, its commit derived version and digest, and a written handoff showing staging and production consuming that exact same artifact, plus one sentence on the risk that returns if you rebuild instead.

Intuition.

Picture a factory that makes pharmaceutical tablets. Each batch is manufactured under controlled conditions: specific raw materials, a calibrated press, a documented temperature, a quality control check at the end. When the batch passes QC, it gets a serial number stamped on every bottle and the bottles go into a sealed crate. That crate travels from the factory floor to a regional warehouse, then to a hospital pharmacy, then to a ward's medicine cabinet.

At no point does anyone open the crate and re manufacture the tablets. The regional warehouse does not say "I'll make a fresh batch just to be safe." The hospital pharmacy does not reformulate the drug because "production deserves something cleaner." Every stop in the supply chain receives that crate, the one stamped at the factory, the one whose serial number you can trace back to the batch record that documents exactly which chemicals, which press, which QC inspector signed off.

Your deployable artifact is that sealed crate. Your pipeline's build stage is the factory floor. The commit SHA is the batch record. The artifact registry is the regional warehouse. Staging and production are the hospital and the ward. The entire discipline of build once, promote many is a simple rule: once the factory stamps the crate, no one manufactures a new one downstream.

When you violate this rule, when staging builds from source and production builds from source again, you are not shipping the same drug. You are re manufacturing it at every stop, with slightly different air humidity, slightly different raw material lots, slightly different batch numbers. Statistically most batches come out the same. But when one does not, the patient finds out the hard way.

Keep the analogy in mind throughout this lesson. The mechanics below are just the engineering version of the same principle the pharmaceutical industry worked out decades ago.

What's actually happening.

What an artifact is, concretely.

The word "artifact" is used broadly in software, but in a CI/CD context it has a precise meaning: the deployable output of a build step, the thing a runtime or platform can execute, serve, or install. What that looks like depends on your stack:
Container image (Docker, OCI): the most common form today. A layered, content addressed filesystem plus metadata. The build step runs (or an equivalent); the output is an image pushed to a registry. The production system pulls the image by name and tag or by digest.
Versioned package (npm, pip, Maven, NuGet, RubyGems, Go module): a language ecosystem archive with a declared version. The build step produces a, or and publishes it to a package registry. Downstream environments install exactly that version.
Compiled binary or archive (Go binary, Rust binary, C++ executable, JVM fat jar.NET single file): the build step compiles source into a self contained executable or archive. The output is stored in an artifact store (GitHub Actions artifacts, S3, Artifactory, Nexus). Deploy stages pull it by name and version.
Frontend bundle (webpack, Vite, esbuild output): a directory of hashed, and asset files. The build step emits these files; they get zipped or uploaded to a CDN/object store bucket. A promotion just flips which versioned prefix the CDN serves.

In every case the shape is the same: source code goes in, one well defined object comes out, that object gets a version, it gets stored somewhere accessible, and every later stage of the pipeline fetches that exact stored object rather than building from source again.

The cardinal rule and why it seems obvious but is routinely violated.

"Build once" sounds trivially obvious. Yet teams violate it constantly, for understandable reasons:
"Our staging pipeline is separate from the prod pipeline, and each runs." This is a rebuild. They are separate artifacts.
"We build the image in CI but then we again in the deployment repo for prod, just to make sure the Dockerfile is clean." Two builds, two artifacts.
"The staging deploy uses on the server." The build is happening on the server, at deploy time, on the server's machine, with whatever dependencies happen to be installed there.
"We build and push a latest tag in CI; staging pulls latest; then we retag latest as v1.4.2 for prod." This only works if nothing pushed to latest between staging's pull and prod's pull, a race condition that will eventually bite you.

The violation is easy to stumble into because each step seems reasonable in isolation. The discipline requires explicitly designing the pipeline so a single build step emits a versioned artifact and every subsequent stage references that artifact by its fixed version.

Why rebuilding per environment is dangerous.

This is the heart of the lesson, so let's be specific about the failure modes.

Floated dependencies. A Dockerfile that runs without a pinned version, or a package.json that has in it and no lockfile enforced, or a pip install that resolves the latest compatible wheel, any of these means "rebuild from scratch" and "rebuild twelve hours later" can produce different binaries. A CVE patch might have landed. A minor version might have changed behavior. The staging artifact and the production artifact are not the same object. The test results from staging are evidence about an artifact that production never runs.

Different build machine state. Even with perfectly pinned dependencies, a rebuild on a different runner, or the same runner after an OS update, or a runner where a global tool was upgraded, can produce different output. Compilers have versions. Bundlers have versions. Container base images have floating tags. "We run the same build command" is not the same as "we produce the same artifact."

Clock dependent steps. Some builds bake a timestamp into the binary, the bundle, or the container metadata. Run the build at 2 PM for staging, run it again at 2 AM for production: you have two artifacts with different embedded timestamps. They will likely behave identically in production, until you are debugging a subtle issue and the version metadata sends you looking at the wrong commit.

Environment variable leakage. If the build command reads NODE ENV or APP ENV to produce different output for staging vs production, you are baking the environment into the artifact. Now you have two artifacts that are definitionally different. The staging artifact cannot be used to validate production behavior. We will return to this point when discussing config injection.

The compounding problem is that none of these failures announce themselves loudly. A floated dependency usually produces identical behavior. A different build machine usually produces an identical binary. The failure is a silent divergence that only manifests in production, in production's specific load, with production's specific data, sometimes weeks later. Build once closes this gap entirely: there is no opportunity for divergence because there is only one build.

Build once closes the chain of evidence.

When you build the artifact once and promote that artifact through environments, you establish what security engineers call a chain of custody and what delivery engineers call a chain of evidence.

Here is what the chain looks like in the passing case:
Commit abc1234 is pushed to the main branch.
The build stage runs against abc1234 and produces image (we'll talk about version naming at rung 5).
The test stage runs the integration test suite against that image and it passes.
The staging deploy stage pulls from the registry, the exact image that was tested, and deploys it.
Staging smoke tests pass.
The production deploy stage pulls, the same image, and deploys it.

At every stage, the artifact is identifiable, traceable to its commit, and verifiably the same object. When something goes wrong in production, you can ask: "Is this the same image staging ran?" and get a definitive answer. If you rebuild at every stage, that question has no clean answer.

Every stage references the same pushed artifact, so "is this what staging ran?" always has a definitive answer.

This chain of evidence matters beyond debugging. It matters for compliance audits ("show me that what runs in production was tested"), for incident response ("show me exactly what code was running when this happened"), and for supply chain security (covered more at rung 9). But even at the novice level, the chain of evidence is the reason you care about build once: it is the only way to make "tested" mean something.

Immutability: a changed artifact is a new artifact.

Immutability in this context means that once an artifact is created and assigned a version, that artifact is never modified. Its contents do not change. Its version does not get reused to mean something different.

The opposite of immutability is a mutable tag. The most common example is the latest container tag. When you push a new build, you push it as latest. Staging pulls latest on Monday. You push another build as latest on Tuesday. Production pulls latest on Wednesday. Production is running something different from what staging tested, with no obvious indication that anything changed. The latest tag has silently moved.

The latest tag moved between staging's pull and production's pull, so production runs code staging never saw.

This is not a hypothetical. It is the single most common source of "it worked in staging" incidents for teams using container registries without version discipline. The tag is a pointer, and mutable tags are pointers that move without announcement.

The fix is conceptually simple: treat the tagged version as immutable. Once is pushed, nothing should push to that tag again. If you need to change the artifact, you build a new one with a new version. In practice, most artifact registries allow you to configure immutability at the repository level, enabling this is one of the first hygiene steps worth taking when setting up a registry.

Content addressing: digests as ground truth.

A version tag like is a human readable name. It is useful and you should use it. But it is also a pointer that, if your registry or tooling is misconfigured, could theoretically be overwritten. The deeper form of identity for a container image (and many other artifact formats) is the digest: a cryptographic hash of the artifact's content.

For a container image, the digest looks something like (a long hex string). It is computed from the image manifest and layers. If even a single byte of the image changes, the digest changes. If two images have the same digest, they are the same image, byte for byte, with no exceptions.

When a deployment stage references an image by digest rather than by tag, it is making an unforgeable claim: "I am running exactly this content." No mutable tag can interfere. No registry misconfiguration can silently substitute a different image. The digest is a content address, not a name.

In practice most teams use a version tag for readability and a digest for verification. The pipeline records the digest at build time and either passes it to downstream stages or the downstream stages re verify the digest after pulling. At rung 9 this becomes a formal provenance and attestation story; at rung 4, the important habit is to know the digest exists, to understand what it guarantees, and to prefer referencing it (at minimum, storing it) rather than relying solely on a mutable tag.

Promotion is not a build, it is a pointer update.

With immutable, content addressed artifacts in hand, promotion becomes a much simpler concept than it sounds. To promote an artifact from staging to production, you are not copying bytes, not rebuilding, not re running a Dockerfile. You are updating a pointer, telling the production deploy stage "fetch this version, which we have already fetched and tested in staging."

In a container workflow this might look like:
Staging deploys:
Production deploys: the exact same command, to the production cluster.

The image bytes are already in the registry. Production pulls them from the same registry. The only thing that changed between the staging deploy and the production deploy is the Kubernetes cluster being targeted. Everything else, the image, its contents, the tests it passed, is identical.

In a GitOps workflow (covered at rung 8), promotion looks like opening a pull request that updates to reference, merging it, watching the reconciler converge, running smoke tests, then opening another PR updating to the same tag. The PR is reviewable, diffable, and revertible. The history shows exactly when production received this artifact.

In either case, the concept is the same: promotion is a declaration that "this artifact, which we have already validated at the previous environment, is now authorized to run at the next environment." It requires no new build and produces no new artifact.

Where configuration lives, and where it emphatically does not.

One of the most important corollaries of build once is that the artifact must be environment agnostic. It cannot contain staging database URLs. It cannot have production API keys baked in. It cannot behave differently based on a flag that was set at build time and compiled into the binary.

If the artifact contains environment specific config, then by definition you need a different artifact per environment, and the promotion model breaks. You end up back at "build for staging, build again for production."

The clean solution, which gets a thorough treatment at rung 6 (secrets and gates) and rung 8 (environment promotion and GitOps), is config injection at deploy time. The artifact is built with no environment knowledge; it reads its configuration from environment variables, a mounted config file, or a secrets manager at startup. The pipeline's deploy stage is responsible for providing the right config for the right environment.

At this rung, the key concept to internalize is just the separation: artifact = what the code does, config = where it does it. They are different concerns, managed differently, versioned differently. An artifact that embeds its environment is a symptom of a design that will resist promotion.

The workflow (copy this).

This workflow describes the build once, promote many pipeline for a service that produces a container image. Adapt the artifact type and registry commands for your stack; the logic is the same.

Prerequisites: You have a service with a Dockerfile (or equivalent build file), a CI/CD system capable of running stages, and an artifact registry (container registry, package registry, or artifact store).
Identify your artifact type. Decide what the build step produces: container image, versioned npm package, compiled binary, frontend bundle. Write this down explicitly. "Our deployable artifact is a Docker image pushed to our container registry."
Design a commit derived version. Before writing pipeline code, decide how you will version the artifact. A reliable starting point is. At rung 5 you will refine this with semantic versions and build numbers; for now, a commit derived version is sufficient to make the artifact uniquely identifiable and traceable back to source.
Write a single build stage. In your pipeline file, create exactly one build job. This job:
Checks out the source at the exact commit that triggered the pipeline.
Runs the build command with the commit derived version as the tag or version identifier.
Pushes the artifact to the registry.
Records the digest (for container images, capture the digest from the push output or by inspecting the registry after push) and exports it as a pipeline variable or writes it to a small metadata file.
Make all downstream stages consume, not build. Every stage after the build stage, integration tests, staging deploy, production deploy, must fetch the artifact from the registry using the version or digest recorded in step 3. None of these stages run a build command. They run a pull, install, or fetch command.
Deploy to staging by referencing the version/digest. The staging deploy stage takes the version identifier from step 3, pulls the artifact from the registry, and deploys it to the staging environment. At this point, the staging environment is running the artifact whose exact provenance you know.
Run validation against staging. Smoke tests, integration tests, manual review, whatever your team requires, run against staging. When these pass, you have evidence that this specific artifact behaves correctly.
Promote to production by referencing the same version/digest. The production deploy stage takes the same version identifier and deploys the same artifact to the production environment. No new build. No new registry push. The same image that staging validated is now running in production.
Verify the deployed version. After each deploy, verify that the running service reports the expected version. Many services expose a or endpoint; alternatively, inspect the running container or process. This step closes the loop: you asserted "deploy version X" and you confirmed "version X is running."

One build feeds both deploys; staging and production differ only in which cluster pulls the artifact.

The total build count across this workflow is one. All evidence gathering (tests, smoke tests, manual review) accumulates against that single artifact. The promotion steps are pointer updates, not new manufacturing runs.

Produce the artifact.

Write a promotion flow document for one of your services. This is a short, concrete record, not a diagram, just a text document, that makes the build once, promote many contract explicit and legible to anyone on your team.

Fill this in for a real service. The version and digest fields will be placeholders until you run the pipeline, but write the scheme down now so it is a design decision rather than an accident. The last section, the one sentence on risk, is the most important part: it forces you to think concretely about what could diverge in your specific build, not in the abstract.

Pitfalls.

Pitfall 1: Rebuilding for production "to be safe"
The tell: the production deploy job contains a or command. Someone added it thinking "a fresh build is always cleaner." In fact it is always more dangerous, because it introduces a new opportunity for divergence. The production build has not been tested; the staging build has.
Fix: Audit every deploy stage and remove all build commands. Deploy stages should contain only pull/fetch/install commands referencing a fixed version.

Pitfall 2: Baking environment config or secrets into the artifact
The tell: the Dockerfile has and, or the build script reads process.env.API KEY and compiles it into the bundle. The artifact now contains environment specific values.
Fix: Separate the artifact from its configuration entirely. The artifact should start up and read configuration from its runtime environment (environment variables, mounted secrets, a config server). The build step should receive no environment specific inputs. If your build system requires some env vars at build time, ensure they are environment agnostic (like as a bundler optimization hint, not a secrets carrier).

Pitfall 3: Mutable tags moving underfoot
The tell: the pipeline pushes to latest or to a branch name (main, develop). Staging and production reference one of these mutable tags. A new build lands, the tag moves, and the next pod restart or deployment in production pulls something that was never validated for production.
Fix: Version every artifact with an immutable identifier tied to the build (a commit SHA, a build number, or a semantic version). Retire latest as a deployment target; use it only as a convenience for local development if at all. Enable immutable tags in your registry if supported.

Pitfall 4: Losing traceability from artifact back to commit
The tell: you can find the running container image tag, but you cannot trace it back to a specific commit or to the test run that validated it. When an incident occurs, you cannot determine what code is running.
Fix: Store the commit SHA in the artifact version, in a label on the container image, or in a metadata file alongside the artifact. Make the build stage emit this mapping explicitly, a small JSON file, a pipeline variable, a registry label, so that any stage downstream can reconstruct "this artifact came from commit X and passed test run Y."

Pitfall 5: Treating a cache layer as the deliverable
The tell: the pipeline uses a layer cache or a build cache to speed up the image build, and someone assumes the cached layer IS the artifact, skipping the push to the registry. Or: the "artifact" is a local Docker image on the build runner, and the deploy stage SSHs into the runner to pull it.
Fix: The artifact must live in a registry that every environment can independently access. A local image, a runner's local cache, or a temp file on a build agent is not an artifact, it is a side effect. Always push to a registry, always pull from that registry in deploy stages.

Pitfall 6: One pipeline, multiple calls for "each environment's image"
The tell: the pipeline has a job and a job, each running with different build args. The team believes this is fine because "the source is the same." In practice, the build args differ, the timing differs, and the resulting images have different digests.
Fix: One build job, one artifact, zero environment specific build args. If staging and production need different runtime behavior, implement it via runtime config, not build time args.

Terms used.
Artifact, the deployable output of a build step; the specific, versioned, storable object that a runtime or platform executes or installs.
Deployable artifact, an artifact intended to be deployed to an environment; synonymous with artifact in most pipeline contexts, but emphasizes that it is the specific output of the build stage.
Build once, promote many, the discipline of building the artifact exactly one time and moving that identical object through every environment; no environment triggers a new build.
Promotion, the act of authorizing and moving an artifact to the next environment in the chain; conceptually a pointer update, not a new build.
Immutability, the property that an artifact, once created and versioned, is never modified; a changed artifact is a new artifact with a new version.
Content addressing, identifying an artifact by a cryptographic hash of its contents rather than (or in addition to) a human readable name; if two objects share a digest, they are byte for byte identical.
Digest, the cryptographic hash of an artifact's content; for container images, expressed as. The digest changes if any byte of the artifact changes.
Version tag, a human readable label attached to an artifact (e.g., ); useful for readability, but only as trustworthy as the registry's tag immutability policy.
Commit derived version, an artifact version that encodes the source commit identifier, making the artifact traceable back to a specific point in version control history.
Artifact registry, the service that stores and serves built artifacts; a container registry (for images), a package registry (for language packages), or a generic artifact store (for binaries and bundles).
Config injection, the practice of supplying environment specific configuration to an artifact at deploy time rather than baking it in at build time; keeps the artifact environment agnostic and promotable.
Mutable tag, a version tag that can be updated to point at a different artifact (e.g., latest); dangerous in deployment because the referenced artifact can change without the deployment declaration changing.
Chain of evidence, the unbroken link from source commit becomes build becomes test result becomes deployed artifact, established when the same artifact flows through every stage without rebuilding.
Environment, a distinct deployment target (dev, staging, production) with its own infrastructure, config, and access controls; artifacts are promoted across environments, config is injected per environment.
Staging environment, a pre production environment that receives the artifact before production, used to validate behavior with production like config.
Production environment, the live environment serving real users; receives the same artifact that staging validated.

Going deeper.

Read:
The concept of immutable infrastructure and content addressable artifacts is covered well in general DevOps literature, particularly in the context of container registries. Look for documentation on your specific registry's immutable tag feature, it is usually a single toggle at the repository level and one of the highest value hygiene settings you can enable. The OCI (Open Container Initiative) image specification describes how image manifests and digests work if you want the precise content addressing model.

Practice:
Take one existing service and trace its current pipeline. Answer: is the artifact built once, or is it rebuilt per environment? If rebuilt, identify the specific build command in each deploy stage and replace it with a fetch by version step. Run the refactored pipeline and verify that staging and production both report the same image digest. Write the promotion flow document from the "Produce the artifact" section above with real values filled in after the pipeline runs.

Bridge to Rung 5, Versioning, Caching, and a Fast Pipeline:
This lesson established that artifacts need a version tied to their commit, but it left the version scheme deliberately simple. Rung 5 goes deeper: how do you construct a version that is both human readable and unambiguous? How do semantic versions, build numbers, and branch names interact? And once you have a disciplined versioning scheme, how do you keep the pipeline fast, because a build that takes 20 minutes will be bypassed, special cased, or skipped, all of which erode the discipline you built here? Rung 5 covers caching (what it is, why it is emphatically not the artifact, and how to do it without poisoning your builds) and parallelism (how to reduce wall clock time by running independent checks concurrently). The underlying tension is: speed and rigor are not opposites, but they require deliberate design to coexist.


Part 9. Versioning Caching Fast Pipeline.

Lesson 5, Versioning, Caching, and a Fast Pipeline.
Speed without trust is just fast failure: make your pipeline faster by versioning artifacts deterministically and caching dependencies correctly, never confusing disposable scratch space with the durable thing you ship.

Tier: Intermediate Lesson handle: Take a slow pipeline, give its artifact a commit derived version, add a correctly keyed dependency cache, find the critical path, then parallelize or split one stage, recording before/after wall clock and noting one way the cache could go stale and how the key prevents it.

Intuition.

Picture a custom furniture workshop that gets the same order every Tuesday: twenty oak chairs, same design, same dimensions. The first time, the craftspeople spend an hour milling raw lumber into blanks, cutting boards to length, planning them flat, squaring the edges. The chairs get built and shipped. The following Tuesday, same order arrives. Do they mill all the lumber from scratch again?

No. A good shop keeps a labeled shelf of pre cut, pre planed blanks. Tuesday morning, they walk in, check the shelf, grab the blanks, and skip straight to joinery. The setup time, the part that didn't add value to this particular chair, is already done.

That shelf is your dependency cache. The blanks are your installed packages, your compiled intermediate objects, the things that are expensive to produce but rarely change between one commit and the next.

Now here is where the analogy does real work, because it contains the danger too.

Imagine the shelf is labeled in permanent marker: "OAK CHAIR BLANKS." One week someone uses the shelf to store pine blanks because they ran out of space, and forgets to update the label. The craftspeople grab what they think are oak blanks, build the chairs, and ship them. The customer gets pine chairs. The wood felt right; the grain looked fine under shop lighting. Nobody caught it until the customer called.

That is a stale or mislabeled cache. The pipeline ran green. The artifact is wrong.

The label on the shelf is your cache key. The key must change whenever the inputs change, whenever a new species of wood (a new dependency version) arrives. The key is the shelf's integrity. Get it right and you get free speed. Get it wrong and you get confident lies.

There is one more character in this workshop: the finished chair itself, stamped with a serial number and a date before it leaves the building. That serial number is cut into the wood; it can never be changed after the fact. It traces back to the exact batch of lumber, the exact craftsperson, the exact order. That is your artifact version, derived from the commit, immutable, designed for traceability. The shelf of blanks is disposable: you can always mill fresh lumber if the shelf burns down. The serial numbered chair you shipped to the customer is the real record.

What's actually happening.

Why pipeline speed matters, and why it has a dark side.

A pipeline that takes forty five minutes per commit is not just inconvenient. It is actively harmful. Developers stop running it on small changes. They batch commits to "make the CI wait worth it." They push large, tangled changesets instead of small, safe ones. The pipeline becomes a ritual rather than a rapid feedback loop, and the whole premise of CI, that integrating frequently keeps the branch graph simple and bugs detectable, collapses.

So speed matters. But speed earned by cutting the wrong corners is worse than slowness. A pipeline that runs in three minutes but skips the security scan, uses a poisoned cache, or stamps every artifact with the version tag latest is not a fast pipeline. It is a liability with a green badge.

The rule is: make the pipeline faster by eliminating waste, never by reducing real verification. Caching eliminates the waste of reinstalling unchanged dependencies. Parallelism eliminates the waste of waiting for work that could happen simultaneously. Deterministic versioning eliminates the confusion tax you pay every time someone asks "what exactly is deployed in staging right now?"

Commit derived versioning.

Every artifact your pipeline produces, a Docker image, a compiled binary, a zip of transpiled JavaScript, needs a version that answers two questions unambiguously: what code is inside this, and is this the thing we tested?

The most reliable versioning strategy roots the version in the Git commit. The commit SHA is already deterministic: the same tree of source files, with the same history, always produces the same SHA. Common patterns:
Short SHA only: abc1234, simple, unique within a repo, not human readable for ordering.
Semantic version plus SHA, the human readable semantic version anchors the release channel; the SHA provides traceability. The semantic version typically comes from a tag or a config file managed by the team.
Build number plus SHA, the build number provides ordering even when no semantic versioning exists; the SHA provides the source link.

The critical property is same commit becomes same version. If you run the pipeline twice on the same commit, the artifact version must be identical. This is what makes "build once, promote many" trustworthy: the version tag on the artifact you tested in staging is the same version tag on the artifact you promote to production, because it was derived from the code, not from the clock or a counter that increments on retry.

What you should avoid:
Timestamp based versions: two pipeline runs on the same commit produce different versions. If a run fails and is retried, the retry produces a new version, making it look like a different artifact when it isn't.
Mutable tags (latest, ): these tags are reassigned on every push. "What version is in production?" becomes unanswerable. You can pull latest from the registry and get a completely different image than the one you tested, with no warning.
Build counter only versions (just ): lose the source link. You can order builds but you cannot answer "which commit is this?"

In practice, most pipelines today derive the version in a pipeline step that runs before the build, writes the computed version string to a file or environment variable, and that variable is then passed to every subsequent step that produces an artifact or stamps a container image label.

Caching: the mechanism.

A cache in a CI pipeline is a blob of filesystem state, typically a directory full of downloaded packages, that is saved at the end of a run and restored at the start of the next run. The pipeline platform manages this storage separately from the artifact registry. The interaction follows a consistent pattern regardless of which platform you use:

Restore phase (start of the job, before the expensive step):
Compute the cache key from the inputs you specify.
Look for a stored cache blob matching that exact key.
If found (a cache hit): extract the blob into the target directory and proceed. The install step either runs very fast (verifying integrity) or is skipped entirely.
If not found (a cache miss): proceed without the cache. The install step runs in full.
On a miss, also try the restore key prefixes in order, partial matches that let you warm start from a related cache rather than starting cold.

Save phase (end of the job, after the expensive step):
If the exact key was not found during restore (i.e., this run produced a new cache state), serialize the target directory and store it under the computed key.
If the exact key was found, skip saving, nothing changed.

Restore first, then save only if the run produced a new cache state.

What is worth caching:
Dependency installs: the node modules directory, the Go module cache, the Maven local repository, the pip cache. These are large, slow to download, and change only when the lockfile changes.
Incremental compilation outputs: some build tools (Gradle, Bazel, Nx) support incremental compilation, they cache the output of compiling individual modules and only recompile what changed. The cache directory for these tools is a legitimate cache candidate.
Generated code that is expensive to regenerate: if your build runs a code generator that takes five minutes and the generator inputs rarely change, caching its output directory can be worthwhile.

What is not worth caching, or is actively risky to cache:
The final deployable artifact itself: that belongs in the artifact registry, not the cache. The cache is best effort and disposable; the registry is durable and authoritative. Putting your artifact in a cache means it can be evicted, overwritten, or silently corrupted.
Anything that depends on external state you cannot capture in the key: if your build makes network calls and incorporates responses into the output, the output is nondeterministic and caching it may freeze a stale external response into your artifact.

Cache keys and invalidation.

The cache key is a string that uniquely identifies a cache blob. It is usually computed from the content or a hash of the files that determine what the cache should contain. For a JavaScript project, the canonical cache key includes a hash of (or yarn.lock, or ). The logic is: if the lockfile hasn't changed, the installed packages won't change, so the cache is still valid. If the lockfile changes, a dependency was added, updated, or removed, the hash changes, the key changes, the old cache is not found, and a fresh install runs.

A well designed cache key has two properties:
It busts when the inputs change. If a new version of a library is added to the lockfile, the cache key changes and the cache is not used. The new, correct set of packages is installed fresh.
It hits when the inputs haven't changed. If nothing in the lockfile changed, the key is the same as last time, the cache is found, and the install is skipped.

Cache keys often include a prefix that you can manually bump as an escape hatch: something like. If you ever suspect the cache is poisoned or corrupt, you change v1 to v2. Every existing cache blob is now unreachable (different key prefix), all jobs get a cold start and install fresh, and the new clean cache is saved under the new prefix.

Restore keys are ordered fallbacks. If the exact key is not found, the pipeline tries the restore keys in sequence and uses the first partial match it finds. A restore key match gives you a warm cache, an older set of packages that is mostly right, and then the install step tops it up with whatever changed. This is faster than a cold start even when the lockfile has changed.

The danger of caches: stale and poisoned.

A stale cache is one that no longer reflects the correct state for the current inputs but is still being served because the key was not invalidated correctly. The most common cause is an over broad key, a key that doesn't actually change when the inputs change.

Example: caching node modules keyed only on the day of the week. On Monday the cache is fresh. By Friday, dependencies have been updated, but the key hasn't changed, so every run on Friday gets Monday's packages. The build might succeed, especially if the API change was backward compatible, but you are testing and shipping packages you didn't intend.

A poisoned cache is more alarming. It occurs when malicious or corrupt content ends up inside a cache blob, and subsequent runs restore that content into the build environment. In a hostile context, a public repository where contributors can push code, an attacker who can influence what gets saved into a shared cache can potentially influence what the next build installs or executes. This is why many platforms scope cache reads for pull requests from forks to read only access: fork PRs can read the base branch's cache but cannot write new cache entries that will be read by other jobs.

The key discipline is: never trust the cache as a build input you would stake correctness on. Treat it as a performance optimization whose failure mode is a cache miss (slow) not a correctness problem. If you would be alarmed by the cache being absent, you are over trusting it.

Cache vs artifact: the sharpest distinction in this lesson.

These two things are stored in different places, managed by different systems, and have completely different semantics:

The artifact goes into an artifact registry or container registry, versioned by the commit derived tag, and is what you actually promote through environments. The cache is invisible infrastructure that makes the pipeline faster. It must never be confused for the artifact.

The critical path.

Every pipeline is a graph of jobs with dependencies between them. Some jobs can run in parallel; others must wait for predecessors to finish. The critical path is the longest chain of dependent jobs from the start of the pipeline to its end, the sequence of jobs that, if any one of them slows down, the entire pipeline end to end time increases.

Consider a pipeline with these jobs and their durations:

Even if lint runs in parallel with, the critical path is:

= 2 + 4 + 6 + 3 + 2 = 17 minutes

No amount of optimization on lint will reduce total pipeline time below 17 minutes. Optimizing lint is wasted effort from a wall clock perspective. To move the needle, you must either speed up one of the jobs on the critical path or restructure the graph so fewer of those jobs are sequential.

Lint hangs off install in parallel with; it never touches the 17 minute critical path (shaded).

Finding the critical path is step one. Most CI platforms render a visual graph of job execution with timing. If yours doesn't, draw it manually on a whiteboard, it takes five minutes and immediately shows you where time is actually going.

Parallelism: fan out cost vs wall clock savings.

Once you know the critical path, you have two levers:

Parallelize independent jobs. If lint, unit tests, and security scanning are all independent (none depends on the others' output), run them simultaneously in separate runner instances. Wall clock drops from the sum to the maximum.

Split a monolithic slow stage. If integration tests take twenty minutes as a single job, split them into four shards that run in parallel. Each shard runs a subset of the test suite. Wall clock drops roughly fourfold (minus coordination overhead). The test runner needs to support sharding, most modern ones do.

The cost: each parallel job consumes a runner. Runners are usually metered, by the minute, by concurrency, or by both. Running four integration test shards simultaneously uses four runners for five minutes instead of one runner for twenty minutes. Depending on your billing model, this is the same cost (and it is faster), or it is higher cost (and you must decide if the speed is worth it).

The practical rule: optimize the critical path first. Parallelizing a stage that is not on the critical path saves runner minutes but not wall clock. The developer waiting for the green badge does not benefit.

A common mistake is to parallelize everything indiscriminately, spinning up twenty runners for twenty small jobs, each of which has significant runner spin up overhead. If each runner takes 45 seconds to start, and your job takes 30 seconds to run, you have negative efficiency. There is a minimum job duration below which parallelism stops helping and starts hurting; estimate it from your platform's spin up time.

The workflow (copy this).

Follow these steps to take a slow pipeline and make it faster without sacrificing trust.

Step 1: Establish a baseline. Run the pipeline as it exists. Record the wall clock time for the entire pipeline and for each individual job. Write these numbers down. You cannot declare a win without a before.

Step 2: Add commit derived artifact versioning. In the pipeline step that builds your artifact, compute a version string from the Git commit. A minimal pattern: take the short commit SHA (seven characters is conventional) and prefix it with a human readable channel indicator. If your platform exposes a built in variable for the commit SHA, use it directly. Write the version into an environment variable or a small file at the start of the pipeline so every subsequent step uses the same value. Verify: run the pipeline twice on the same commit; confirm the artifact version is identical both times.

Step 3: Identify what to cache. Look at your pipeline's install or setup step. Find the directory where your package manager writes its downloaded packages. Confirm that your package manager uses a lockfile. The lockfile is your cache key input.

Step 4: Add a correctly keyed cache. Configure a cache with:
Key: a prefix you control (for manual busting) plus a hash of the lockfile.
Path: the package manager's cache directory or the installed packages directory.
Restore keys: the prefix alone, so a cache miss falls back to the most recent cache for this branch.
Run the pipeline cold (first run, no cache): record the time for the install step. Run it again: confirm a cache hit is reported and the install step is significantly faster. This confirms the cache is working.

Step 5: Draw the stage dependency graph. List every job in the pipeline and draw arrows showing dependencies (which jobs must complete before which others can start). Include timing from your Step 1 baseline. This does not need to be beautiful, a quick sketch is sufficient.

Step 6: Identify the critical path. Trace every path from the pipeline start to its end. Add up the durations along each path. The longest path is the critical path. Circle it.

Step 7: Parallelize or split one bottleneck. Pick the most expensive job on the critical path that has parallelization potential. Either move an independent job so it runs alongside it, or split it into shards. Make this one change.

Step 8: Re run and measure. Run the pipeline after your changes. Record the new total wall clock and the time for each job. Compare to your baseline.

Step 9: Document the cache key rationale. Write one paragraph (it can be a comment in the pipeline file) explaining: what the key covers, what change in the codebase would cause a cache miss, and what would happen if the cache were absent (answer: slow run, correct result).

Produce the artifact.

Your deliverable is a before/after timing record plus a cache key rationale and a stale cache scenario it prevents. Use this template:

Pitfalls.

Pitfall 1: The over broad key that never invalidates
The tell: the cache always hits, even after you update a dependency. You check the cache key and find it is keyed on something that rarely or never changes, the OS name, the year, a hardcoded string. Old packages are used silently.
Fix: key on the actual lockfile content hash. Use a built in hash function ( is a common pattern) rather than a stable string. Verify by updating a dependency and confirming a cache miss on the next run.

Pitfall 2: The over narrow key that never hits
The tell: the cache never hits. Every run is a cold start. You check the key and find it includes something that changes on every run, a timestamp, a run ID, the current branch name with a counter.
Fix: scope the key to only the inputs that should bust the cache. If you need branch isolation, put the branch name in the key but combine it with the lockfile hash, and use a cross branch restore key as a fallback.

The key must move exactly when the inputs move, no more, no less.

Pitfall 3: Treating the cache as a trusted build input
The tell: your build step reads from a cached directory without verifying integrity. You rely on the cache being correct rather than treating it as a warm start optimization that the package manager should verify.
Fix: run your package manager's install command after restoring the cache. Most package managers (npm ci, pip install, go mod download) are idempotent: if everything is already installed correctly, they run quickly. If the cache is corrupt or partially stale, they fix it. The cache gives you speed; the install command gives you correctness.

Pitfall 4: Parallelizing dependent stages and getting races
The tell: the pipeline sometimes passes and sometimes fails in what looks like a timing dependent way. Two jobs that you marked as parallel actually share a resource, the same output directory, the same environment variable file, the same test database.
Fix: before parallelizing, confirm that the jobs are truly independent: no shared mutable state, no ordering requirements. If they share a database, give each parallel shard its own isolated database instance. If they write to a shared directory, rethink the output boundaries.

Pitfall 5: Optimizing a stage that is not on the critical path
The tell: you invest significant effort splitting the lint job into parallel threads and save 90 seconds, but total pipeline time doesn't change. The lint job was not on the critical path; the integration tests are, and they still run sequentially.
Fix: always map the critical path before optimizing. Confirm that the stage you are about to optimize sits on the critical path. If it doesn't, note the savings in runner cost (which may still be worth it) but don't count on wall clock improvement.

Pitfall 6: Using a mutable version tag that breaks traceability
The tell: the artifact tagged latest in the registry was deployed to staging three days ago. You need to know what commit is in staging. You pull latest from the registry, but latest has been overwritten by two subsequent pushes. You have lost the link between the running artifact and the source code.
Fix: always push a commit derived immutable tag in addition to (or instead of) any mutable convenience tag. The commit derived tag is the canonical identity of the artifact. Mutable tags like latest or staging can point to the current artifact for convenience, but the immutable tag must also exist and must be what you record in your deployment log.

Terms used.
Artifact: the versioned, deployable output of the build stage, a container image, a compiled binary, a packaged archive. It is the thing you test and promote through environments.
Artifact registry: a durable, versioned store for deployable artifacts. Separate from the CI cache. Examples: a container registry for Docker images, a package repository for libraries.
Cache: a best effort store of intermediate build state (installed dependencies, incremental compile outputs) that is restored at the start of a run to skip expensive regeneration. Disposable: a cache miss is slow but correct.
Cache invalidation: the process of detecting that a stored cache is no longer valid for the current inputs and forcing a fresh build. Triggered by a change in the cache key.
Cache key: a string derived from the inputs that determine what the cache should contain. A lockfile hash is the canonical input for a dependency cache. When the key changes, the old cache is not used.
Cache poisoning: a failure mode where malicious or corrupt content is written into a cache blob, and subsequent runs restore that content into the build environment.
Commit derived version: a version string rooted in the Git commit SHA. Deterministic: the same commit always produces the same version. Enables traceability between a running artifact and its source.
Critical path: the longest chain of sequentially dependent jobs in the pipeline graph. Sets the floor on total wall clock time. Optimizing any job off the critical path does not reduce end to end time.
Determinism: the property that the same inputs always produce the same outputs. Commit derived versioning is deterministic: retry a failed run on the same commit and you get the same version.
Fan out: running multiple jobs in parallel, typically as shards of a single logical stage (e.g., splitting the test suite across four runners).
Green build: a pipeline run where all stages completed successfully and all gates passed. A meaningful green build requires that caches are correctly keyed and artifacts are correctly versioned; a green build on a stale cache is a false green.
Immutability: the property of an artifact version that it cannot be changed after creation. An immutable version tag always refers to the same content.
Lockfile: a file generated by a package manager that records the exact resolved versions of all transitive dependencies. The canonical input for a dependency cache key.
Parallelization: running independent jobs simultaneously on separate runners to reduce wall clock time. The savings are bounded by the critical path.
Restore keys: ordered fallback patterns used when the exact cache key is not found. A partial match produces a warm cache that is topped up by the install step.
Runner: the ephemeral compute instance (virtual machine or container) that executes a single pipeline job. Runners are typically short lived and start from a clean state.
Stale cache: a cache blob that is served to a run even though the inputs have changed, because the cache key was not correctly invalidated. Produces incorrect or untested build outputs.
Version tag: a label applied to an artifact in a registry. Commit derived version tags are immutable. Convenience tags like latest are mutable and should not be used as the sole identifier of a deployed artifact.
Wall clock time: the real elapsed time from the start of the pipeline to its completion, as experienced by the developer waiting for a result. Distinct from total CPU time consumed across all runners.

Going deeper.

Read:
Your CI platform's documentation on cache keys and restore keys, the exact syntax differs (GitHub Actions uses hashFiles, GitLab CI uses ), but the semantics described here are universal.
Your artifact registry's documentation on immutable tags vs mutable tags, and how to enforce immutability.
The concept of "build reproducibility", if you want to go deeper on determinism, the Reproducible Builds project (reproducible builds.org) documents what nondeterminism looks like in practice.

Practice:
Take a real pipeline (yours, or an open source project's). Draw the stage graph by hand. Identify the critical path. Estimate how much you could save by splitting the most expensive stage.
Deliberately corrupt a cache by manually inserting a wrong file into the cached directory (in a test environment). Confirm that your install step catches the discrepancy.
Run the same pipeline twice on the same commit with different retry attempts. Confirm the artifact version is identical. Then change one character in the source and confirm the version changes.

Bridge to Rung 6, Secrets and Gates:
You now have a fast, trustworthy pipeline with versioned artifacts and a sane cache. The next thing the pipeline needs to do is interact with real infrastructure: pushing images to a registry, deploying to an environment, running authenticated API calls. Every one of those interactions requires credentials. Rung 6 covers how to inject secrets at runtime from a secrets store, why you must never write them into pipeline files or cache them alongside dependencies, and how to place automated quality gates (coverage thresholds, security scan pass/fail) and manual approval gates deliberately in the stage sequence, so that the pipeline is not just fast but also safe to run against production.


Part 10. Secrets And Gates.

Lesson 6: Secrets and Gates, Controlling What Flows Through.
The pipeline is one of the most privileged actors you own: it can read your source, write to your artifact registry, and deploy to production, and it does all of this automatically, without a human watching every move.

Tier: Intermediate Lesson handle: For one pipeline, route a required secret in from a secret store (not the repo), confirm it is masked in logs and scoped to least privilege, then place one automated quality gate and one manual approval gate, with a sentence each on what each blocks and why a human is or isn't in the loop.

Intuition.

Imagine the building that houses your production infrastructure has a single master key that opens the server room, the backup vault, the network closet, and the front door. This key is enormously powerful. No reasonable security team would tape a copy of it to the front desk. No contractor brought in for a one day job would receive it. You would not leave it sitting in a filing cabinet that anyone with a GitHub account can read. And you certainly would not stamp a copy of that key onto every box of equipment that leaves the warehouse, so it travels with every shipment to every customer.

That is precisely what happens when credentials are committed to source code, or baked into a Docker image, or left sitting in a build log for anyone with read access to browse. The pipeline is the front desk, it is the most automated, most trusted, most far reaching thing in your system. Treat its credentials accordingly.

The second half of this lesson is about gates. A gate is a checkpoint the pipeline must clear before it proceeds. Think of a series of locked doors inside that same building. The first door requires a badge swipe: fast, mechanical, no human judgment involved, the sensor either sees a valid badge or it doesn't. The second door, before the most sensitive room, requires a guard to look at your face and compare it to an approved list. You do not replace the badge swipe door with a guard just because the second door uses one, the guard would be overwhelmed and slow, and most people who need to pass the first door are not threats. But you also do not replace the guard with a badge swipe just because the first door uses one, because the second room is where the real damage happens if someone sneaks through.

That is the design logic for gates: automated mechanical checks on every change, human judgment reserved for the moments that warrant it.

What's Actually Happening.

The pipeline's surface area of privilege.

A pipeline runner executes with credentials. It checks out your source repository (read access to all branches). It builds a container image and pushes it to a registry (write access). It runs tests that might talk to a test database (read/write access to that database). It deploys to staging (write access to staging infrastructure). On a merge to the main branch, it deploys to production (write access to production infrastructure).

Aggregated, that is a credential surface area larger than almost any single engineer on your team possesses. A senior engineer typically cannot deploy to production unilaterally, there is a review process, an approval chain, a second pair of eyes. The pipeline can, and does, on every green build.

This is not a flaw to be fixed by making pipelines less powerful. The whole point is that automation should be trusted to carry changes through. The design response is to treat pipeline credentials with the same respect, or more, than you treat human access credentials.

Secrets must never be committed to source.

Source control history is permanent and public adjacent in a way that catches teams by surprise. Even if a repository is private today, it might be made public, forked, cloned, or audited. Even if you delete a file that contained a credential, the credential lives forever in the git history and will be retrieved by anyone who runs. Scanning tools routinely scan open source repositories for committed secrets, and they scan them historically, a credential committed six months ago and "deleted" last week is still a live target.

The failure mode is not always carelessness. Developers commit credentials because it is the path of least resistance: the test needs a database URL, the build needs a signing key, the deployment needs a cloud provider token, the quickest way to make it work is to put the value in the config file and commit it. The discipline of keeping secrets out of source requires building a better path of least resistance, which is what a secret store provides.

Secrets must never be baked into the artifact.

Rung 4 established the principle of build once, promote many: you build the artifact once and promote that identical, immutable artifact through dev, staging, and production. This is a powerful guarantee, what you tested is provably what you ship. But it creates a trap: if you bake a credential into the artifact at build time, that credential is now in every environment simultaneously. The staging artifact contains the production database password. The artifact that gets pushed to a public container registry contains the API key for your payment processor.

Immutability amplifies the blast radius. The very property that makes artifacts trustworthy, that they do not change as they move, means a secret inside them moves with them and cannot be revoked by rotating it in one place.

The correct model is: the artifact contains code and static assets. Configuration, including secrets, is injected at runtime, from outside the artifact, for the specific environment the artifact is running in.

Inject at runtime from a secret store.

A secret store is a dedicated system whose job is to store credentials, control access to them, audit who retrieved them, and rotate them. The pipeline does not own the secrets; it is granted temporary, scoped permission to retrieve the specific secrets it needs for the specific job it is running.

At runtime, the runner contacts the secret store, authenticates (typically via a short lived identity credential issued by the CI platform itself), retrieves the required secrets, and holds them in memory for the duration of the job. They are never written to disk, never checked into source, never baked into an image layer. When the job ends, the ephemeral credentials expire.

The pipeline never holds a long lived secret, it exchanges an identity token for one, on the spot, per job.

The secret store provides several properties you cannot replicate by storing secrets elsewhere:

Access control. You can specify that the production deploy job can retrieve the production database credential, but the unit test job cannot, even though both run on the same pipeline.

Audit log. Every retrieval is logged. If a credential is ever compromised, you can answer the question "which jobs retrieved this credential, and when?"

Rotation. When you rotate a credential in the secret store, every future pipeline run gets the new value automatically, without a code change.

Expiry. Credentials can be given short time to live values, limiting the window of damage if they are somehow leaked.

Leak vectors.

Even when secrets are properly stored externally, they can escape into places you did not intend. The three most common vectors are logs, caches, and untrusted pull requests.

Logs. A secret that is injected as an environment variable can easily end up in a log line. The most common cause is a debug command, printenv, env, that a developer added to diagnose a failing step and then left in. Build platforms provide a masking feature: any string that matches a registered secret value is replaced with a placeholder (commonly ) in the log output. This should be enabled for every secret, without exception. But masking is a defense in depth measure, not a complete solution, it works by exact string match, and a secret that gets transformed (base64 encoded, for example) before being logged will slip through unmasked.

Caches. Rung 5 covered caching: storing a snapshot of expensive to rebuild artifacts so subsequent pipeline runs can skip rebuilding them. A cache is typically stored in a shared blob store keyed by a cache key. If a secret value ends up written to a file on disk during a job, even transiently, and that directory happens to be inside the cache path, the next cache save will sweep the secret into the shared store. The next cache restore, potentially running in a completely different job context, will unpack it. Cache storage typically has broader access controls than the secret store, and cached content persists far longer than a single job.

Untrusted pull request runs. Many CI platforms are configured to run the pipeline on pull requests opened by external contributors to a public repository, so that tests run before the code is reviewed. This is valuable. But it creates a privilege escalation path: an external contributor submits a pull request that modifies the pipeline definition to echo all environment variables, the CI system runs that pipeline with its full set of secrets, and the contributor now has those secrets in the public build log.

Nothing here requires stolen credentials, the pipeline configuration itself is the attack surface.

The defense is to differentiate between trusted runs (from maintainers, from branches in the base repository) and untrusted runs (from forks, from contributors without write access). Untrusted runs should not receive access to secrets. They can run with synthetic or read only credentials that are safe to expose. Some platforms implement this automatically; others require explicit configuration.

Why least privilege matters especially here.

Least privilege is the security principle of granting the minimum access required to perform the job and no more. For human engineers, this is standard practice: a developer does not automatically have production database write access; they request it for a specific task and it is granted, scoped, and time limited.

For pipeline credentials, the same principle applies with even higher stakes. A pipeline credential that has write access to every resource in your cloud account is a catastrophic blast radius waiting to be realized. If that credential is leaked, through any of the vectors above, an attacker can deploy arbitrary code to production, exfiltrate databases, delete infrastructure, or quietly establish persistence.

The discipline is to create separate credentials for each job's scope:
The test job gets a read only credential scoped to the test database.
The build job gets a write credential scoped to the artifact registry, nothing else.
The staging deploy job gets a deploy credential scoped to the staging environment.
The production deploy job gets a deploy credential scoped to production, and that job additionally sits behind a manual approval gate.

A pipeline credential is often more powerful than any individual engineer's credential because it is automated and does not require a human to authorize each individual action. That power demands tighter scoping, not looser.

Gates, the checkpoint concept.

A gate is a condition that must be satisfied before the pipeline advances to the next stage. The concept is simple and the stakes are high: gates are where you exercise control over what reaches production.

Gates exist on a spectrum from fully automated to fully human. The design choice for any given gate is whether the decision to proceed can be made mechanically from objective signals, or whether it requires human judgment, accountability, or organizational policy.

Automated quality gates.

An automated quality gate is a step in the pipeline that runs a check, gets a pass/fail signal, and either allows the pipeline to continue or fails the build. The gate has no opinion, it applies a threshold mechanically.

Common automated quality gates:

Test suites. If any test fails, the build fails. The gate is binary: all tests pass, or the build stops. This is the most fundamental automated gate.

Code coverage thresholds. The gate checks that the percentage of code exercised by tests is at or above a configured floor. If the coverage drops below the threshold, because a developer added new code without tests, the build fails. This is a proxy for "the tests are actually covering the thing being changed," not a measure of quality in itself, but a useful mechanical check.

Security scans. Automated tools scan the codebase or the built artifact for known vulnerability patterns, hardcoded credentials, insecure function calls, dangerous dependencies. A finding above a configured severity threshold fails the build.

Dependency scans. A separate class of scan checks the third party libraries the project depends on against databases of known vulnerabilities. If a dependency has a critical CVE, the gate fails.

The value of automated gates is that they are consistent, tireless, and cheap to run at scale. They do not have bad days. They do not wave something through because they are tired. They do not give a colleague's PR a pass because they do not want the awkward conversation. They apply the same threshold to every change, every time.

The cost is that automated gates can only enforce things that can be expressed as a threshold or a binary check. They cannot evaluate whether the code is doing the right thing, only whether it meets the formal criteria.

Manual approval gates.

A manual approval gate pauses the pipeline and requires a human to explicitly approve advancement before it continues. The pipeline emits a notification, typically an email, a Slack message, or a dashboard item, that says "this build is ready to deploy to production; someone must approve." A designated person reviews whatever context they deem necessary and clicks approve (or deny).

Manual approval gates exist for several reasons:

Accountability. For production deployments, many organizations require that a named human be accountable for the decision to deploy. Automated systems cannot be held accountable; humans can. The approval gate creates an audit trail: this person, at this time, decided this build was safe to deploy.

Non automated concerns. Some concerns cannot be codified as automated checks. Is this the right moment to deploy, given that a major customer is on a critical demo right now? Is the on call engineer ready to respond if something goes wrong? Is there a business reason to hold this release until a coordinated announcement? Automated systems cannot weigh these considerations; humans must.

Regulatory requirements. Certain industries and compliance regimes require human sign off on deployments to production systems. The approval gate is the mechanism that satisfies this requirement.

The cost of manual approval gates is throughput. Every gate that requires a human is a gate that can block the pipeline for minutes, hours, or days if the approver is unavailable. Teams that require approvals from a narrow group of people create a bottleneck. The approval gate should be placed only where the human judgment genuinely cannot be automated away.

Gate placement as a design choice.

Where you place gates determines the speed versus control tradeoff of your pipeline.

Automated gates should run as early as possible, failing fast on cheap checks before spending time on expensive ones. Unit tests run before integration tests. A security scan on the source runs before a full end to end test suite. If the code does not compile, there is no point running tests.

Manual approval gates should be placed at the boundaries between environments that have meaningfully different risk profiles. A typical pattern: no manual gate between commit and staging (automation handles it), but a manual gate between staging and production (a human signs off). Some organizations also place an approval gate between dev and staging if staging is customer adjacent or contains sensitive data.

Gates should not be doubled up without purpose. A manual approval gate at every environment boundary, commit, dev, staging, production, creates a four stage bottleneck for every change and trains reviewers to approve reflexively because they are asked to approve too often. Gate inflation produces rubber stamping, which is discussed in the pitfalls below.

Automated checks run early and often; the one human gate sits only where risk profile actually changes.

The Workflow (copy this).

This workflow takes a pipeline that is currently using a secret incorrectly (hardcoded or committed) and brings it into compliance with runtime injection, masking, scoping, and gating.

Step 1: Audit the current secret usage.
Find where the secret is currently defined. Is it in a committed config file? Hardcoded in a build script? Set as a plaintext environment variable in the CI platform's settings? Document what it is, what it does, and which jobs currently use it.

Step 2: Rotate the secret.
Before moving it to the correct location, rotate it. The old value may already be compromised via commit history, build logs, or a cache. Rotation ensures you are starting with a clean credential.

Step 3: Register the secret in the secret store.
Add the new credential to your secret store. Give it a name that encodes its scope, something that communicates the environment, the service, and the permission level it represents. Avoid generic names like DB PASSWORD that give no signal about which database, which environment, or what permission is granted.

Step 4: Configure store to runner injection for the specific jobs that need it.
In your pipeline definition, configure the secret to be injected only into the jobs that actually require it. The unit test job does not need the production deploy credential. The build job does not need the database password. Injecting secrets only where required is the mechanical implementation of least privilege.

Step 5: Confirm masking is active.
Most CI platforms automatically mask any string registered as a secret from appearing in log output. Verify this is configured and active. Add a deliberate, but safe, verification step: a step that would have logged the secret previously should now log the mask placeholder. Do not add a step that actually attempts to print the secret value; verify masking through a negative test, not a positive one.

Step 6: Verify fork PR isolation.
Review your platform's settings for how pull requests from forks are handled. Confirm that fork PRs run without access to the secrets registered for trusted runs. If your platform requires explicit configuration to restrict this, make that configuration change now.

Step 7: Add the automated quality gate.
Identify the mechanical check that is most valuable for your pipeline right now, typically the full test suite with a coverage threshold, or a dependency vulnerability scan. Configure this as a required check: if it fails, the pipeline stops and the change cannot advance to deployment. Place it before the first deploy stage.

Step 8: Add the manual approval gate on the production environment.
In your pipeline definition, add a deployment protection rule on the production environment that requires approval from a designated reviewer or group. Confirm that the approval sends a notification. Document what the approver is expected to review before clicking approve, the default should not be "click approve when you see the notification."

Step 9: Produce the artifact (the checklist).
Fill out the checklist described in the next section. This is the deliverable for this lesson.

Produce the Artifact.

The artifact for this lesson is a gate and secret checklist. For the pipeline you worked on in the workflow above, fill in each cell honestly.

This checklist should be version controlled alongside the pipeline definition. It is not a one time document, revisit it when credentials are rotated, when new jobs are added, or when the pipeline's scope of access changes.

Pitfalls.

Pitfall 1: Secret echoed by a debug command.
The tell: a build log shows the literal value of a secret, or a step that was added to debug a failing job contains or printenv. This is extremely common, developers add debug output under time pressure and forget to remove it, or do not realize the variable contains a sensitive value.
Fix: remove debug print commands before merging. Enable masking as defense in depth. Audit build logs periodically. Treat any log containing a secret value as a compromise event: rotate the secret immediately, then fix the source.

Pitfall 2: Over broad credential (the god mode token).
The tell: one credential is used across every job in the pipeline, or the credential has administrative access to a resource far broader than the job requires. Often recognized by a single API KEY or SERVICE ACCOUNT JSON that appears in every job's environment.
Fix: decompose the credential into scoped credentials per job. A credential that can only push to the artifact registry cannot be used to deploy to production even if it leaks. The blast radius of any individual credential leak should be bounded.

Pitfall 3: Secret swept into the cache.
The tell: a job writes a credential to a config file on disk (to satisfy a tool that reads credentials from a file, for example), and that config file is inside a directory that gets cached. The next cache save persists the file; future runs restore it, even in contexts where the secret should not be available.
Fix: explicitly exclude credential files from the cache path. Review cache path configuration before enabling caching on any job that handles secrets. Prefer tools that accept secrets as environment variables over tools that require credential files on disk. If a credential file is unavoidable, write it to a path outside the cache path and confirm the exclusion.

Pitfall 4: Approval gate that is rubber stamped (security theater).
The tell: every approval is granted within seconds of the request, regardless of what is being deployed or when. The approval gate nominally exists but provides no actual review. Often caused by approval requests being too frequent, too low stakes to feel worth scrutinizing, or with no documented criteria for what the approver should actually check.
Fix: reduce the frequency of approval requests by ensuring only production deployments (not staging) require approval. Write explicit review criteria that tell the approver what to look for. Accept that the occasional approval should be denied, if approvals are never denied, the gate has no discriminating power. If your organization's approval culture is entirely rubber stamp, investigate whether the gate is providing real value or just compliance theater.

Pitfall 5: Quality gate so flaky that people bypass it.
The tell: a test or scan step fails intermittently for reasons unrelated to the change being tested, network timeouts, race conditions in the test, a dependency on external state. Developers learn to re run the pipeline until it passes, or the team disables the gate to unblock a deadline.
Fix: flaky automated gates are worse than no gates, because they train teams to ignore gate failures. Flakiness is a quality problem that must be fixed at the source, not tolerated. Identify which specific tests or checks are flaky, quarantine them (exclude from the required gate while tracked as a known issue), and fix them before re enabling. A gate people bypass is not a gate.

Pitfall 6: Exposing secrets to untrusted fork pull requests.
The tell: the pipeline runs on pull requests from external contributors with the full set of production credentials available. This is often the default configuration on platforms where secrets are set globally rather than per environment. A contributor who knows this is the case can extract secrets by adding a step that sends environment variables to an external endpoint.
Fix: configure the pipeline to run fork PRs in a restricted mode. On most platforms, this means explicitly restricting which events trigger a run with secrets, or using a separate secret scope that applies only to trusted contexts. Run fork PRs with synthetic credentials that are safe to expose, or with no credentials at all if the checks do not require them.

Terms Used.
Secret: a credential, API key, password, or token that grants access to a protected resource. It must be kept confidential because possession is equivalent to authorization.
Secret store: a dedicated service for storing, controlling access to, and auditing retrieval of secrets. The pipeline retrieves secrets from the store at runtime rather than reading them from committed config or environment variables.
Secret injection: the process of making a secret available to a pipeline job at runtime without committing it to source. The runner contacts the secret store, authenticates, and receives the secret value ephemerally for the duration of the job.
Secret masking: a feature of CI platforms that replaces any log output matching a registered secret value with a placeholder (typically ), preventing the raw secret from appearing in build logs.
Least privilege: the security principle of granting the minimum access required to perform a job, and no more. Applied to pipeline credentials: each job's credential should only have permission to perform that job's specific actions, nothing broader.
Pipeline credential: a credential used by the CI/CD pipeline to authenticate against external systems, registries, cloud providers, databases, deployment targets. Often more powerful than individual engineer credentials because the pipeline acts autonomously.
Untrusted pull request run: a pipeline run triggered by a pull request from a fork or from a contributor without write access to the base repository. These runs should not receive access to secrets because the contributed code is not yet trusted.
Fork PR: a pull request opened from a fork of the repository. Common in open source workflows. The submitted pipeline code may be modified to exfiltrate secrets if the run is granted access to them.
Gate: a checkpoint in the pipeline that must be cleared before the pipeline advances to the next stage. Gates enforce quality, security, and organizational policy.
Quality gate: an automated gate that runs a mechanical check, tests, coverage threshold, security scan, dependency scan, and passes or fails the build based on the outcome. No human is involved.
Approval gate: a gate that pauses the pipeline and requires a human to explicitly authorize advancement. Used at boundaries where human judgment, accountability, or organizational policy requires sign off.
Manual approval: the act of a human reviewer explicitly authorizing a pipeline to proceed past an approval gate, typically for a production deployment.
Coverage threshold: a configured minimum percentage of code that must be exercised by automated tests. If a change drops coverage below the threshold, the quality gate fails.
Security scan: an automated check that inspects source code or a built artifact for known vulnerability patterns, dangerous constructs, or hardcoded credentials.
Dependency scan: an automated check that compares the project's third party dependencies against a database of known vulnerabilities and fails the build if a dependency has a finding above a configured severity level.
Blast radius: the scope of damage if a security incident occurs. A credential with narrow permissions has a small blast radius; a credential with administrative access has a large one.
Artifact: the deployable output of the build stage, a container image, a compiled binary, a zip archive. It is immutable and should contain no secrets.
Immutability: the property of an artifact that it does not change after it is built. What was tested is provably what is deployed. Secrets cannot be baked in because they would travel with the artifact to every environment.
Cache poisoning: a scenario in which malicious or unintended content, including secrets, ends up stored in a cache and is later restored into a context where it should not be present.
Rubber stamping: approving a request without meaningful review. An approval gate that is systematically rubber stamped provides no real control, only the appearance of control.
Flaky step: a pipeline step that produces inconsistent results across runs for the same input, passing sometimes and failing other times due to non determinism, external dependencies, or timing issues. Flaky gates erode trust and train teams to ignore failures.

Going Deeper.

Read:
The OWASP CI/CD Security Cheat Sheet documents the major attack categories against CI/CD pipelines, including the untrusted fork PR vector and credential exfiltration paths, in a structured threat model format. It pairs well with the practical orientation of this lesson by giving you the attacker's perspective.

The concept of ephemeral credentials and workload identity, where the pipeline runner receives a short lived identity token from the platform, which it exchanges for scoped cloud credentials, rather than receiving a long lived API key, is the direction most cloud native pipelines are moving. Understanding the general shape of this pattern (even before implementing it) reinforces why long lived god mode tokens are being superseded.

Practice:
Take a pipeline you own. Walk it with this lesson's checklist in hand, not as a rubber stamp exercise but as an actual audit. For each secret: where does it come from? what can it do? which jobs see it? is it masked? For each stage boundary: is there a gate? is it automated or human? is it actually providing value, or is it bypassed or rubber stamped?

If you find a secret in the source history, even a deleted one, treat it as live until rotated. Rotation is not optional.

Bridge to Rung 7:
Rung 6 handles the mechanics of privilege and control within a pipeline. Rung 7 asks the deeper question of what the pipeline is for, what deployment model it is trying to achieve. The next lesson distinguishes three related but meaningfully different practices: continuous integration (every developer merges frequently and the build is always verified), continuous delivery (every successful build is releasable with a click, but release is a human decision), and continuous deployment (every successful build is released automatically with no human gate on the final step). Each model makes different demands on the gates you have built here, particularly on where and whether manual approval gates belong. The groundwork you have laid in this lesson is the prerequisite for thinking clearly about that spectrum.


Part 11. Ci Vs Delivery Vs Deployment.

L07, CI vs Continuous Delivery vs Continuous Deployment: Saying What You Actually Do.
Three terms, three different promises: "CI/CD" is shorthand that collapses three distinct practices into one phrase, and the collapse causes real organizational harm when teams think they're doing one thing and are actually doing another.

Tier: Advanced Lesson handle: A one paragraph org diagnosis stating which of the three practices a service actually follows today (with evidence from how changes reach production), which it could reach next, and the specific precondition, test maturity, deploy safety, or rollback capability, that currently blocks the jump.

Intuition.

Picture a relay race.

In a relay, four runners carry a baton around a track. The whole point of a relay, what distinguishes it from four solo sprints, is the handoff. If each runner goes off whenever they feel like it, taking their own route, the race is chaos. The baton gets dropped. The second runner starts before the first has finished. By the time you reach the finish line, nobody is sure which leg of the race actually happened cleanly.

Continuous Integration is everyone running on the same track and handing off cleanly. Every runner (every developer) starts from the same exchange zone (the shared main branch), runs their leg (writes their change), and passes the baton cleanly (merges frequently, with the automated pipeline verifying the handoff is clean). The emphasis is on the merge. CI is about making sure all the runners stay synchronized, that divergence never grows so large that a merge becomes a wrestling match.

Continuous Delivery is the baton always ready at the finish line, handed to a race official. After CI does its job, every successful run ends with the baton placed cleanly in a designated spot: the build is verified, packaged, and ready to be handed to production at the official's discretion. The official, a human, decides when to send it. The baton is always ready. The decision to deploy it is still made by a person.

Continuous Deployment is the baton passing itself. The mechanism is automated end to end. When the baton crosses the final exchange zone, it moves to the finish line on its own with no human decision point. A green build is not just releasable, it releases. If the runner stumbles, the system catches it automatically, pulls the baton back, and re routes. No human hand is in the loop.

No human decision point separates a green build from production in Continuous Deployment.

The three practices are a progression. Each one adds a new precondition on top of the last. You can have CI without Continuous Delivery. You can have Continuous Delivery without Continuous Deployment. But you cannot honestly claim Continuous Deployment if you haven't built the foundation of the two practices beneath it.

What's actually happening.

Continuous Integration: It's about the merge.

The word "integration" tells you what CI is really about. When two developers work in isolation for a week and then try to combine their code, they are integrating late. Late integration has a blast radius: the longer branches diverge, the harder the merge, the more likely something breaks at the seams, and the harder it is to pinpoint which change caused the break.

Continuous Integration is the practice of integrating frequently, at minimum daily, ideally several times per day, to a shared branch. Each integration is verified automatically by the pipeline before it is accepted into the shared branch. The pipeline runs the build and the test suite, and if either fails (a red build), the integration is rejected or immediately flagged. The developer fixes it before moving on.

The integration is the unit of work, not the feature. A feature may span many integrations. Each integration is a small, reviewable, verified slice.

What CI demands in practice:
Trunk based development or very short lived branches. If a branch lives for two weeks, you are not doing CI regardless of what your pipeline YAML says. The pipeline may be running, but you are integrating infrequently. The branch IS the late integration deferred. Short lived branches (hours to a day or two at most) mean integration happens constantly. Trunk based development, where everyone commits directly to main or merges feature branches within a day, is the canonical model.
Pipeline feedback fast enough that developers merge often. If the pipeline takes forty minutes, developers batch their changes to avoid waiting. Batching means fewer, larger merges. Fewer, larger merges means CI is degrading back into periodic integration. Fast feedback, typically under ten minutes for the CI verification pass, is a structural requirement, not a nicety. Rung 5 covers the mechanics of keeping pipelines fast.
A shared branch that is always in a passing state. If the main branch is red half the time, developers stop trusting it. They work around it, they disable tests, they merge to a separate "integration branch" that nobody looks at. The shared branch must be green as a norm, not an aspiration.

CI is the foundation. A team that is not doing CI is not doing CD of any kind, regardless of what their tooling vendor's landing page says.

Continuous Delivery: It's about readiness.

Continuous Delivery shifts the emphasis from the merge to the build artifact. The claim is: after every green build, the resulting artifact is in a state where it could be deployed to production right now, at the push of a button, and it would work correctly.

Note what that claim does NOT say. It does not say the artifact will be deployed. It says it could be. The deployment is a human decision. The business may choose to hold a release until a trade show. The team may batch several features for a coordinated rollout. A product manager may want to time a launch. All of that is fine. Continuous Delivery accommodates all of it. What it does not accommodate is a situation where the artifact is not deployable, where it would fail in production, where the deploy mechanism is manual and fragile, where a deployment requires a weekend maintenance window and a runbook.

The key mental model: the release decision is separated from the release capability. With Continuous Delivery, you always have the capability. You choose when to exercise it.

What Continuous Delivery demands in practice:
A verification suite trustworthy enough that green means shippable. This is the hard part. If your test suite has a thousand tests but they cover only the happy path, and they miss the production failure modes your team has actually seen, then a green build does not mean shippable, it means "passed a weak test." Trustworthy coverage requires investment: not just unit tests but integration tests, contract tests, end to end tests for critical flows. The suite needs to catch regressions in the things that actually break. Rung 6 covers quality gates. The principle here is that the gate has to be real.
Safe deploy machinery. Deploying to production must not be a harrowing event that requires a senior engineer, a Slack notification to the whole company, and thirty minutes of post deploy monitoring by hand. It needs to be a boring, repeatable, automated operation, triggered by a button click (or a merge, in continuous deployment), executed by the pipeline, observable through dashboards. Feature flags, blue green deployments, canary releases, these are the techniques that make the actual execution of a deployment safe enough that a human can click "go" without it being a crisis. Rung 8 covers promotion and deployment strategy in depth.
Rollback that works. If every green build is releasable, then a rollback to the previous release must also be fast and reliable. If rolling back requires a three hour re deploy of a previous artifact or a database migration in reverse, the "releasable at any time" claim is partial at best.

Continuous Deployment: It's about automation.

Continuous Deployment takes Continuous Delivery and removes the human gate. Every green build is not just releasable, it releases. The pipeline carries the artifact all the way to production without waiting for a human decision.

This is a meaningful difference in organizational posture, not just a pipeline configuration. When a human is in the loop, a bad test suite is survivable: an engineer notices the build passed but something looks off, hesitates, investigates. When every green build auto releases, a bad test suite means bad code in production at full speed. The automated confidence must be genuinely high, because there is no human safety net between the tests and the users.

What Continuous Deployment demands in practice:
Very high automated confidence. The test suite, the static analysis, the integration verification, all of it needs to be demonstrably good at catching the failure modes that matter. This is not a hard line ("must have 95% coverage") but a judgment: does the team have evidence that this pipeline catches regressions before they reach users? Flaky tests actively undermine this, a test that sometimes passes and sometimes fails for no code related reason either gets muted (eroding confidence) or causes false alarms (eroding trust in the pipeline).
Fast automatic rollback. When something does slip through, and it will, the system must detect it quickly (through error rate monitoring, latency signals, or automated smoke tests after deploy) and roll back automatically, or at minimum alert in a way that a human can respond within minutes. Without automatic rollback, continuous deployment is betting that the test suite has zero blind spots. It doesn't. Rung 8 covers the mechanics of environment promotion and rollback strategy; this lesson intentionally points there rather than re teaching it.

Without this loop, continuous deployment is betting that the test suite has zero blind spots.
Blast radius management. Not every service should auto deploy. A payment processing service, a service touching medical records, a service that writes irreversible state, these may be appropriate candidates for Continuous Delivery (human decision) rather than Continuous Deployment (automatic), regardless of test quality. The practice you adopt should match the cost of a production incident.

The three as a progression.

It helps to see these as a staircase rather than three unrelated options:

You climb this staircase one step at a time. Each rung inherits the requirements of the rung below. A team that claims to do Continuous Deployment but has long lived branches (violating the CI precondition) has built a tall structure on a cracked foundation. The crack will show.

The honesty problem.

Here is the uncomfortable truth: most teams that say "we do CI/CD" are, on honest examination, doing one of the following:
Periodic integration with automation. They have a pipeline, but branches live for days or weeks. The pipeline runs but the integration is not continuous.
Continuous Integration but not Continuous Delivery. Every merge to main triggers a build and tests. But deploying to production requires a manual process, a rebuild from source, a human running a script, or a calendar event. The builds are verified but not releasable on demand.
Continuous Delivery with fear. Every build is technically deployable, but nobody clicks deploy without a meeting, a checklist, and a senior engineer on call. The machinery exists but the organizational trust does not.
Continuous Deployment in name, periodic deployment in practice. The pipeline is configured to auto deploy but the team disables it around major releases, freezes deploys during high traffic periods, or requires a ticket to be opened before any deploy can proceed. The automation exists intermittently.

The diagnostic question is not "what does your pipeline YAML say?" It is: how does a change actually reach production? Walk through the last ten changes that reached production. How did each one get there? Who decided? What was the gap between the merge and the production deploy? Was the deploy automatic or manual? Did it require any out of band steps?

The answers to those questions tell you which practice you are actually following. The pipeline config tells you which practice you aspire to.

Matching the practice to the context.

None of the three is universally better. Continuous Deployment is not the correct answer for every service.

The relevant variables are:
Test maturity. How confident is the team that a green build means no regressions? A team with a young codebase, sparse tests, and a history of surprising production failures should not auto deploy. A team with years of investment in a trusted test suite, observable failures, and low incident rates has the foundation.
Risk tolerance and blast radius. What is the cost of a production incident? A personal productivity app with a few thousand users and no financial transactions has a very different blast radius than a service that processes payroll or controls physical infrastructure. The appropriate practice is partly a function of what "wrong" costs.
Deploy safety. Can the team deploy and roll back safely without heroics? If a rollback requires a migration, a customer notification, or a weekend window, the deploy mechanism is not safe enough for continuous deployment.

The goal is not to maximize automation for its own sake. It is to ship reliable software at the speed that serves the business. Sometimes that means Continuous Delivery with a human release decision. Sometimes that means Continuous Deployment for lower risk services while maintaining a manual gate for higher risk ones in the same organization.

The workflow (copy this).

Use this workflow to trace a real change and produce your org diagnosis.

Step 1: Pick one service you know well.
Choose a service where you have direct visibility into how changes move from commit to production. Don't pick an idealized service, pick the one you actually work on.

Step 2: Trace the last five production deploys.
For each one, write down:
When was the commit merged to the shared branch?
When did it reach production?
Who (or what) made the deploy decision?
Was the deploy automatic, manual button, or manual script?
Were there any out of band steps (ticket, approval, Slack message, rebuild)?

Step 3: Assess the CI precondition.
Look at your branch lifetimes. Are most feature branches merged within a day or two? Is the main branch green as a norm? Does the CI pipeline give feedback in under ten or fifteen minutes? Mark: CI met / CI partial / CI not met.

Step 4: Assess the Continuous Delivery precondition.
Does a green build reliably mean shippable? Can a deploy be triggered by a single action (click or merge) without a rebuild? Does rollback work without heroics? Mark: CD met / CD partial / CD not met.

Step 5: Assess the Continuous Deployment precondition.
Do deploys happen automatically on green, with no human gate? Does the system detect and roll back failures without a human initiating it? Is the blast radius of a bad deploy survivable at that speed? Mark: ContinuousDeploy met / not met / not appropriate.

Naming the practice you actually follow is a matter of walking down this chain, not reading the pipeline config.

Step 6: Name the practice you actually follow.
Based on what you observed, not what your tooling is configured to do, name the practice: Continuous Integration only, Continuous Delivery, or Continuous Deployment.

Step 7: Name the specific blocking precondition for the next rung.
If you're at CI, what would it take to reach CD? If you're at CD, what would it take to reach continuous deployment, or is it appropriate to stay at CD for this service? Be specific: "our test suite misses the message queue integration paths" is better than "our tests aren't good enough."

Step 8: Write the one paragraph diagnosis.
See the artifact template below.

Produce the artifact.

Write one paragraph using this template. Fill in the bracketed placeholders with evidence from your trace.

A good diagnosis is specific and evidenced. "We do CI/CD" is not a diagnosis. "We merge to main roughly twice a week per developer, the pipeline takes eighteen minutes, and production deploys require a JIRA ticket and a manual approval step from the release manager, placing us at Continuous Integration only, with the blocking precondition being our deploy mechanism, which is not yet safe or automated enough for Continuous Delivery" is a diagnosis.

Pitfalls.

Pitfall 1: Calling frequent deploys "CI" when branches are long lived.
The tell: the team deploys to production often but branches regularly live for a week or more before merging. Deploying often is not the same as integrating continuously. If branches are long lived, integration is infrequent by definition, the deploys are just accelerating the final step of an otherwise slow integration cycle.
Fix: measure branch lifetime, not deploy frequency. CI is about how often code is merged to the shared branch, not how often the pipeline runs.

Pitfall 2: Claiming Continuous Delivery when deploys require a manual rebuild.
The tell: a green build triggers the pipeline, but when it's time to deploy to production, someone runs the pipeline again, or checks out a tag and builds locally, or executes a script that pulls fresh source. The artifact is not promoted, it is rebuilt.
Fix: rung 4's principle applies here. Build once, promote that artifact. The Continuous Delivery promise is that the verified artifact is deployable; if you rebuild at deploy time, you've broken the chain of custody and the verification no longer applies to what you're shipping.

Pitfall 3: Jumping to continuous deployment without rollback.
The tell: the team enables auto deploy because the pipeline is green and they're confident in their tests, but the first bad deploy causes a thirty minute production outage because rollback requires re running the previous pipeline manually while the on call engineer frantically digs up the last good image tag.
Fix: rollback capability is a precondition, not an afterthought. Before enabling auto deploy, validate that rolling back a deploy takes under five minutes and can be done by any engineer without a runbook. If it can't, the auto deploy gate is premature.

Pitfall 4: Equating tool adoption with practice.
The tell: the team says "we do CI/CD" because they use GitHub Actions and have a deployment workflow. The tools are present; the practices may not be. Buying a treadmill is not the same as exercising.
Fix: evaluate the practice by its observable outputs, branch lifetime, time to production, who makes the deploy decision, whether rollback works, not by which tools are installed. Tools enable practices; they do not substitute for them.

Pitfall 5: Assuming continuous deployment is the universal goal.
The tell: a team with a high blast radius service (payments, medical records, irreversible writes) is pressured to "achieve continuous deployment" as a maturity metric, and so they configure auto deploy without addressing the risk profile. The first incident is severe.
Fix: match the practice to the blast radius and risk tolerance. Continuous Delivery, every build releasable, human decides when, is the correct ceiling for some services, indefinitely. Maturity is not auto deploy; maturity is the right practice for the context, with explicit reasoning for why.

Pitfall 6: Ignoring the test suite's blind spots while claiming continuous deployment.
The tell: the pipeline is green regularly and deploys automatically, but the team has learned over time that certain failure modes (specific message queue edge cases, third party API contract breaks, load dependent race conditions) don't show up in the automated suite. They've had incidents from these. The auto deploy continues anyway because "that's the process."
Fix: the test suite must actually cover the failure modes that matter. If there are known blind spots, either close them before relying on auto deploy for those paths, or add post deploy automated smoke tests and monitoring that can trigger automatic rollback when the blind spot is hit in production.

Terms used.
Continuous Integration (CI): The practice of merging code to a shared branch frequently, at minimum daily, with each merge verified automatically by the pipeline. The emphasis is on the merge and the smallness of integration increments.
Continuous Delivery: The practice in which every green build produces an artifact that is deployable to production at the push of a button. A human decides when to deploy; the artifact is always ready.
Continuous Deployment: The practice in which every green build is deployed to production automatically, with no human gate between the pipeline and the live system.
Trunk based development: A branching strategy in which all developers integrate directly to a single shared branch (trunk/main), or use very short lived feature branches that merge within a day or two. The structural prerequisite for true continuous integration.
Short lived branch: A branch that exists for hours to a couple of days before merging to the shared branch. Short lived branches enable continuous integration; long lived branches undermine it.
Green build: A pipeline run in which all stages, build, test, any other checks, complete successfully. In Continuous Delivery, a green build means the artifact is releasable. In Continuous Deployment, a green build triggers an automatic release.
Red build: A pipeline run in which one or more stages fail. The integration is rejected; the developer is responsible for fixing the failure before it is merged.
Releasable build: An artifact produced by a green build that is in a state where it can be deployed to production without additional modification, rebuild, or manual intervention.
Rollback: Reverting production to a previously known good version of the artifact. A prerequisite for Continuous Deployment is that rollback is fast, automatic or near automatic, and does not require heroics.
Approval gate / Manual approval: A point in the pipeline where a human must explicitly approve progress before the pipeline continues. In Continuous Delivery, the deploy to production step sits behind an approval gate (even if that gate is just "click deploy"). In Continuous Deployment, no such gate exists on the path to production.
Quality gate: An automated check in the pipeline, coverage threshold, static analysis result, security scan pass/fail, that blocks progression if not met. Quality gates are the automated substitute for (some of) the human judgment in continuous deployment.
Blast radius: The scope of harm a failure can cause. A service with a large blast radius (many users affected, irreversible writes, financial consequences) warrants more caution about automation than one with a small blast radius.
Flaky step: A pipeline step that sometimes passes and sometimes fails for reasons unrelated to the code change being tested, timing issues, network instability, test interdependence. Flaky steps erode confidence in the pipeline and are especially damaging in continuous deployment, where every green build auto releases.
Artifact: The deployable output of the build stage, a container image, a compiled binary, a packaged archive. In Continuous Delivery and Continuous Deployment, the artifact produced by the green build is what gets deployed, not a fresh build from source.
Trigger: The event that starts a pipeline run. In CI, the trigger is typically a push to a branch or a pull request. In Continuous Deployment, a trigger on a green build to the main branch also initiates the deploy stage.
Stage: A logical grouping of steps in the pipeline, build, test, deploy are stages. Stages run in sequence; a failed stage stops the pipeline.
Fail fast: The principle of placing the cheapest, most likely to fail checks earliest in the pipeline so that the most common failures are caught quickly, without waiting for expensive later stages to run.
Pipeline as code: The practice of storing the pipeline definition in a version controlled file alongside the application code, making the pipeline reviewable, diffable, and branch aware.

Going deeper.

Read:
Jez Humble and David Farley's Continuous Delivery (the book) draws the original precise distinction between delivery and deployment, and goes deep on the deployment pipeline concept. Even if you read nothing else, the first two chapters are worth the time.
Martin Fowler's article "Continuous Integration" on martinfowler.com is the canonical definition and remains precise after many years. His article "Continuous Delivery" is the companion.
The concept of trunk based development is documented thoroughly at trunkbaseddevelopment.com, which catalogs the patterns and failure modes in detail.

Practice:
Run the workflow from this lesson on a real service you work on. Don't skip step 2 (tracing actual deploys). The gap between what the pipeline is configured to do and what actually happens is where the honest diagnosis lives.
If your org is at CI only, spend a session mapping the specific steps required to do a production deploy today. Draw it as a flowchart. Every human decision point, every manual script, every out of band step is a potential automation target on the path to Continuous Delivery.
If your org is at Continuous Delivery, run a rollback drill. Time how long it takes to roll back a deploy from the moment a problem is detected. If it takes longer than five minutes or requires a senior engineer to navigate, you've found your blocker for Continuous Deployment.

Bridge to Rung 8, Environment Promotion and GitOps:
The natural next question after "can I auto deploy?" is "auto deploy to where, and in what sequence?" Production is not the first environment a change touches. The artifact moves through dev, staging, and production, each with different configuration, different verification, and different risk. Rung 8 covers how to promote one immutable artifact through that chain, how to inject environment specific config without baking it in, and how GitOps, declaring desired state in Git and using a reconciler to converge the live system to it, changes the deployment model. If Rung 7 was about deciding whether humans are in the loop on the deployment decision, Rung 8 is about how the artifact actually moves through the chain of environments once that decision is made.


Part 12. Environment Promotion And Gitops.

Rung 8, Environment Promotion and GitOps: Declaring Where Things Should Be.
You built once and gated hard, now design where that artifact travels and who decides it goes there: promotion is a deliberate, auditable decision to advance a single immutable artifact from one environment to the next, and GitOps is the discipline of declaring each environment's desired state in a repository so a reconciler, not a human at a keyboard, converges reality to the declaration.

Tier: Advanced Lesson handle: A promotion flow document that advances a single artifact version dev becomes staging becomes prod with per environment config injected, plus a declarative desired state snippet for the production environment, plus one sentence each describing how a deploy, a rollback, and a detected drift play out under that model.

Intuition.

Imagine a house with central heating. You do not walk to the furnace, hold a flame to a pilot, count to sixty, then walk back to your bedroom to feel whether the temperature changed. You set the thermostat to 20 °C and walk away. The thermostat, a small feedback controller, continuously reads the room's actual temperature, compares it to the target you declared, and opens or closes a valve to close the gap. If someone opens a window and cold air floods in, you did not issue a command to respond; the controller detected the deviation on its own and compensated. If you want a different target temperature, you change the declaration on the thermostat, you do not touch the furnace at all.

That is GitOps in a single image. Your Git repository is the thermostat display. The number you set there is the desired state, "production should be running artifact version 2.7.14 with these config values." A reconciler process, running near or inside your environment, is the controller. The live cluster is the room temperature. The reconciler continuously samples the gap between what the repo says and what the cluster is actually running, and when it finds a gap it drives the cluster toward the declaration. A deploy is not an imperative command you send outward; it is a change to the thermostat setting, a merge into the repository. A rollback is turning the thermostat back down, a revert. Drift, someone who SSH'd into the furnace room and manually turned a valve, is detected the next time the controller reads the room temperature and finds it disagrees with the declared target.

But before you can declare desired state per environment, you need a clean artifact to declare about. Rung 4 taught you to build once and promote that immutable artifact through environments. Rung 6 taught you to gate that artifact with quality and security checks before it advances. Rung 8 takes both of those and asks: what does the full cross environment flow look like when you design it deliberately, and how do you express it so the system can manage itself?

What's actually happening.

Promotion: advancing a decision, not a rebuild.

When people first set up CI/CD they often write a pipeline that builds from source in every environment: one job that builds and deploys to dev, another that builds again and deploys to staging, another that builds a third time for production. This feels natural, each environment gets a fresh build from the same branch. It is also quietly wrong.

Every time you build, you introduce a gap. The build tool version on the runner might differ. A transitive dependency might have been updated in your package registry between the two builds. The compile flags might differ. Even with excellent pinning and lockfiles, you have introduced an opportunity for the staging artifact to not be byte for byte identical to the dev artifact. When something goes wrong in production, you want to be able to say with certainty: "the binary in production is the binary we tested." If you rebuilt at each stage you cannot say that.

Promotion eliminates that gap. You build once, in the earliest stage, the moment a commit lands, and you put the resulting artifact into an artifact registry under an immutable address (a content digest, a commit derived version tag, or both). Every subsequent environment does not build; it fetches that artifact by address and deploys it. Dev ran artifact. Staging ran. Production will run. The artifact is a constant across the entire promotion flow.

Promotion is therefore a decision event, not a build event. Something, a person pressing an approval button, an automated gate checking that tests passed, a scheduled promotion window, makes the judgment: "this version is ready to advance to the next environment." That decision is recorded. The pipeline or deployment system then fetches the already built artifact and deploys it into the target environment.

The same artifact address moves through every gate, nothing downstream ever rebuilds it.

Config injection: the only thing that changes.

If the artifact is constant, something must vary between environments, and that something is configuration. The application image you built does not know whether it is in dev, staging, or production. It reads its configuration at startup. Configuration includes things like:
External service URLs: dev talks to a dev database, staging to a staging database, production to the production database
Feature flags: staging might enable a feature that production has not yet turned on
Resource sizing: dev might run with a single replica on a small instance; production might run with ten replicas on larger instances
Logging verbosity: dev and staging might emit debug logs; production might emit only warnings and errors
Secret references: which secret in the secret store should be mounted as the database password for this environment

None of these belong inside the artifact. The artifact is the what, the compiled code. The configuration is the how it runs, and it is injected at deploy time from sources that are environment specific: environment variables, mounted config files, secret store references, or a combination.

A key discipline here is keeping configuration additive across environments rather than divergent. Every environment should be running the same application, reading from the same configuration schema, just with different values. When staging has a config key that production does not, or production has a resource shape that was never tested in staging, you have introduced a hidden gap, and that gap will eventually surface as a production incident that staging never caught.

Auditability: who promoted what, when.

Promotion creates natural audit points. A well designed promotion flow records, for every advancement:
Which artifact version was promoted (the digest or version tag)
From which environment to which environment
Who or what authorized the promotion (a named person via approval, an automated gate, a scheduled window)
When the promotion happened
What the previous version was in the target environment before the promotion

This record is not optional ornamentation. It is what lets you answer "what was running in production at 14:32 last Tuesday?" which is the question that always matters during an incident. It is also what lets you answer "who approved this version going to production?" for compliance purposes.

In a GitOps model, much of this audit trail is provided automatically by the Git history of the repository that declares the environments' desired states, every merge that advanced a version is timestamped and attributed. In a non GitOps promotion model, you need an explicit promotion log in your pipeline tool, your artifact registry's event log, or a deployment tracking system.

GitOps: Git as the source of truth for desired state.

GitOps is a practice, not a product or a standard. The core principle is: the desired state of each environment is expressed as files in a Git repository, and a reconciler process continuously ensures the live environment matches those files.

What does "desired state" look like as a file? It depends on your runtime. For a container platform, it is typically a set of manifests, descriptions of what should be running, with what image, how many instances, what configuration, what resource limits, what network policies. The manifests describe the end state you want, not the procedure to reach it. You declare that production should have three replicas of the application container running image, with a config map containing certain values and a secret mounted from the secret store. The reconciler reads that declaration and makes it true. You do not write imperative commands: "scale to 3, then pull image, then restart, then check health." You write the desired outcome, and the reconciler figures out the procedure.

The repository that holds these declarations is sometimes called the "environment repo" or "config repo." Some teams keep it in the same repository as the application source code; others keep it separate. The tradeoffs are real: a single repo is simpler and keeps application version and its deployment config in one place; a separate repo means you can audit infrastructure changes without sifting through application commits, and you can give deployment access to a reconciler without giving it access to application source code.

The reconciler: a controller that never sleeps.

The reconciler is the engine of GitOps. It is a process, typically running inside or adjacent to the environment it manages, that does three things on a loop:
Read desired state from the Git repository
Read actual state from the live environment
Compute the diff between desired and actual, and apply changes to close the gap

When the diff is empty, the reconciler does nothing. When someone merges a change to the environment repo, updating the artifact version, changing a replica count, modifying a config value, the reconciler notices the new desired state, computes what needs to change, and applies it. This is a deploy. No one SSHd into a server. No one ran a script. The deploy happened because the reconciler read the new declaration and converged.

The reconciler pulls from both sides on a loop, nobody pushes commands into the environment.

The "pull based" aspect is crucial. The reconciler reaches outward from the environment to read the repository. The repository does not push commands into the environment. This has a security implication: the environment's network boundary does not need an inbound port for deployment tooling to reach through. The credentials for write access to the environment live inside the environment (held by the reconciler), not in the CI system. This is particularly valuable when the environment is in a locked down network, a customer's cloud account, or a highly regulated perimeter where you want a small, audited surface for what can modify production.

Pull based reconciliation vs push based deploys.

Pull based reconciliation is not the only model, and it is not right for every situation. Push based deploys, where the CI pipeline directly commands the environment to deploy, via a CLI, an API call, or an SSH command, are simpler to set up and easier to reason about for small setups.

Push based deploys work like this: the pipeline, after building and testing the artifact, calls the target environment's API and says "run this version now." The pipeline has credentials for the target environment (carefully scoped). The deploy is synchronous from the pipeline's perspective, it can wait for the deployment to complete and fail the pipeline run if the deploy fails.

Push based deploys are fine and often appropriate when:
You have a small number of target environments (one to a handful)
The environments are accessible from the CI network
Deployment is infrequent enough that synchronous rollout makes sense
You do not need the audit trail and drift detection properties of GitOps
Your environments are not clustered systems that have their own notion of desired state

Pull based reconciliation becomes compelling when:
The number of target environments grows large (dozens of clusters, hundreds of namespaces)
Environments are air gapped, in customer tenants, or behind strict perimeters
Drift is a genuine operational risk (people have historically made hand edits to production)
You want Git history as a first class audit trail of every change to every environment
You want rollback to be an atomic, low risk operation (a Git revert that the reconciler picks up)

The tradeoff is complexity and lag. With push based deployment, the pipeline knows immediately when a deploy succeeds or fails. With pull based reconciliation, there is an inherent lag between when you merge the state change and when the reconciler notices it, fetches the new state, applies it, and reports health. That lag is usually short, seconds to a couple of minutes, but it means "merge to deploy" is not instantaneous, and the CI pipeline run that merged the change may have already shown green before the deploy actually completes. Monitoring the reconciler's own status is a separate concern from monitoring the pipeline run.

Deploy, rollback, and drift under GitOps.

A deploy is a pull request that updates the artifact version (and any related config changes) in the environment's desired state files, reviewed and merged into the main branch of the environment repo. The reconciler detects the change, computes the diff, and applies the new version to the live environment. The Git commit is the record of who deployed what, when.

A rollback is a revert commit in the environment repo. You identify the last known good state in Git history, the commit that declared version 2.7.12 before you merged 2.7.14, and you create a new commit that restores those file contents. The reconciler detects the change to desired state and applies it, effectively re deploying the previous artifact version. Because the artifact is immutable and still in the registry under its original address, the rollback does not require rebuilding anything; it is purely a change to what the environment is pointing at.

Drift is the state where the live environment has diverged from what the repository declares. This happens when someone bypasses the GitOps flow and makes a direct change to the running environment, editing a config value via a dashboard, scaling a service manually from the CLI, patching a running container. The reconciler, on its next reconciliation loop, compares desired state to actual state, finds the gap, and corrects it, reverting the manual change. This can surprise operators who are used to being able to make quick fixes by hand. The discipline of GitOps is that the repository is the only place you make changes. If you need to make an emergency change, you make it in the repository (even if you merge without full review in an incident), and the reconciler applies it.

Deploy and rollback both start with a Git change; drift starts without one, and the reconciler erases it regardless.

The relationship to deploy strategies.

This lesson focuses on the mechanics of promotion and declaration. It deliberately does not cover canary deployments, blue green switches, feature flags, traffic splitting, or progressive rollout strategies. Those topics belong to release management and deploy strategy. They layer on top of the foundation described here, you still need a clear promotion flow and a single source of truth for desired state regardless of whether your production deployment uses a canary or a full cutover. Rung 9 (reproducibility and trust) and a separate release management guide are the right places to explore those patterns.

The workflow (copy this).

This is the sequence you follow to design and operate a promotion flow with GitOps for production.

1. Define the promotion path explicitly.
Write down the environments in order: dev becomes staging becomes prod. For each transition, decide: what gate authorizes advancement? (Automated test pass? Manual approval? Both? A scheduled deployment window?) Write this down as a document or a pipeline policy before you write any pipeline YAML.

2. Build the artifact exactly once.
In the first pipeline stage, triggered by a commit to your integration branch, build the artifact and push it to your artifact registry under an immutable address derived from the commit (a content digest, a version tag incorporating the short commit SHA, or both). Do not build again anywhere downstream.

3. Define environment specific config separately from the artifact.
For each environment, identify every value that differs: URLs, replica counts, resource limits, feature flag states, secret references. Store these in environment specific config files (not inside the artifact). Commit these to your GitOps environment repo (but never put secret values there, only references to where secrets live in a secret store).

4. Express each environment's desired state declaratively.
In your environment repo, create a directory or set of files per environment. Each environment's files declare: which artifact version should be running, which config values apply, what resource shape the environment should have. Structure this so a diff between two commits clearly shows what changed between deploys.

5. Configure the reconciler.
Point a reconciler process at your environment repo (and the specific path or branch for each environment) and at the target environment. The reconciler will begin continuously comparing declared state to actual state.

6. Execute a deploy by merging, not by running a script.
When you want to advance artifact version X to staging, open a pull request in the environment repo that updates the artifact version in staging's desired state files. Get it reviewed, merge it. The reconciler applies the change. Monitor the reconciler's status output (not the CI pipeline run) to confirm the deploy completed.

7. Execute a promotion to production the same way.
After staging is stable and whatever manual approval or automated soak time gate you defined has passed, open a pull request in the environment repo that updates production's desired state files to the same artifact version. Merge. The reconciler applies. Monitor.

8. Execute a rollback by reverting.
If production needs to go back, create a revert commit (or a new commit restoring the previous artifact version) in the environment repo. Merge it. The reconciler applies the rollback. The artifact is already in the registry at its original address; nothing needs to be rebuilt.

9. Treat drift alerts as incidents.
Configure your reconciler to emit an alert when it detects that actual state differs from desired state and cannot automatically converge (for example, if the divergence involves something outside the reconciler's permissions). Treat these alerts as incidents, not noise. The discipline is: if it is not in the repo, it is not the desired state, and something is wrong.

10. Record the promotion audit trail.
Whether through Git history, your pipeline tool's promotion log, or a deployment tracking system, ensure you can answer "what version was in production at time T?" and "who authorized this version for production?" for any point in the last N months.

Produce the artifact.

Below is the template for the lesson handle: a promotion flow document, a declarative desired state snippet for production, and three one sentence scenarios. Fill in the bracketed placeholders for your service.

Pitfalls.

Pitfall 1: Rebuilding at each environment instead of promoting
The tell: your pipeline YAML has a build step inside both the staging and production deploy jobs, not just in the initial CI job. Two builds from the same commit SHA will usually produce the same artifact, but "usually" is not "provably," and the gap is exactly where subtle supply chain problems and environment specific compile differences hide.
Fix: build once in the earliest pipeline stage, push the artifact to a registry under its immutable address, and have all downstream stages fetch that address. Remove all build steps from deploy jobs.

Pitfall 2: Config drift between environments, staging "proves" something prod won't have
The tell: you discover a production incident where the root cause is a config value that exists in staging but was never added to prod's config, or vice versa. Staging passed; prod failed; the artifact was not the variable, an undeclared config difference was.
Fix: define the canonical set of config keys in one place and validate, as part of the promotion gate, that all required keys are present for the target environment. Any key in staging's config that is absent from prod's config should be a gate failure.

Pitfall 3: Hand editing production outside the repository
The tell: engineers routinely make "quick fixes" to the live cluster via a dashboard or CLI, understanding that "the reconciler will sync eventually anyway." Over time, the repository drifts from reality, and when someone does look at the repo they see a state that does not match what is actually running.
Fix: treat the reconciler's correction of drift as an operational alert requiring a follow up post mortem question: "why did this change happen outside the repo?" Establish the cultural norm that the repo is the only channel for changes to production, including emergency changes.

Pitfall 4: Secrets in the GitOps repo in plaintext
The tell: the environment repo contains actual connection strings, API keys, or passwords in YAML or JSON files, because it was convenient to keep all config in one place.
Fix: never write secret values into the environment repo. Write references to secrets in your secret store (a path in a vault, the name of a platform secret, an external secrets operator reference). The reconciler or the workload fetches the actual value from the store at deploy time. Anyone with read access to the repo learns only that a secret exists and where it lives, not what it is.

Pitfall 5: Treating "merge to deploy" as instantaneous and monitoring the CI run instead of the reconciler
The tell: an engineer merges the deploy PR, sees the CI check go green, and announces in Slack that the deploy is done, while the reconciler is still converging, or has silently failed to apply a change due to a validation error.
Fix: distinguish between "the PR merged successfully" and "the reconciler has applied the desired state and the workload is healthy." Monitor the reconciler's own status, most reconciler tooling exposes a sync status and health status per environment that is the authoritative signal of deploy completion. Build alerting around reconciler health, not pipeline run status.

Pitfall 6: No audit trail for promotions in a push based model
The tell: you can tell what is running in production right now from the cluster's state, but you cannot reconstruct what was running last Thursday at 14:00, who promoted it, or what gate authorized the promotion, because the promotion was a script run manually from an engineer's laptop with no recorded event.
Fix: require all promotions to go through a pipeline job (not a manual CLI invocation) that records the promotion event, artifact version, source environment, target environment, authorizing identity, timestamp, to a durable log before executing the deploy. In a GitOps model this is mostly handled by Git history, but you still need the annotations (who opened the PR, who approved it) to reconstruct intent.

Terms used.
Artifact: The deployable output of a build, a container image, a compiled binary, a packaged archive, stored in a registry under an immutable address. Distinct from source code.
Artifact registry: A storage service that holds versioned, immutable artifacts and serves them by address (digest or tag). The authoritative source from which every environment fetches the artifact to deploy.
Build once, promote many: The practice of building the deployable artifact exactly once (on the first CI stage) and advancing that identical, tested artifact through each environment rather than rebuilding for each environment.
Config injection: Supplying environment specific values (URLs, replica counts, feature flag states, secret references) to a workload at deploy time, keeping those values out of the artifact itself.
Declarative configuration: A description of the desired end state of a system, as opposed to imperative instructions for how to reach that state. The runtime figures out the procedure; you specify the outcome.
Desired state: The authoritative description of what a system should be running, which artifact version, with which configuration, at which scale, expressed as files in a repository and enforced by a reconciler.
Deploy as merge: The GitOps practice where a deployment is executed by merging a change to the environment repository, not by running an imperative deploy command.
Drift: The condition where the live state of an environment has diverged from the desired state declared in the repository, typically because a change was made directly to the environment, bypassing the GitOps flow.
Drift detection: The reconciler's process of continuously comparing desired state to actual state and identifying gaps. When drift is found, the reconciler attempts to correct it and/or emit an alert.
Environment: A named, isolated runtime context (dev, staging, production) in which a specific version of an artifact runs with environment specific configuration.
Environment promotion: The deliberate, recorded act of advancing a specific artifact version from one environment to the next, authorized by a defined gate and traceable in an audit log.
Environment specific config: Configuration values that differ between environments, URLs, scaling parameters, feature flags, secret references, injected at deploy time from a source that is external to the artifact.
GitOps: A practice in which the desired state of each environment is declared in a Git repository, a reconciler continuously compares live state to that declaration, and every deploy/rollback is a commit operation in the repository.
Immutability: The property of an artifact whose content cannot change after it is published. An immutable artifact at address X always contains exactly the same bytes, regardless of when it is fetched.
Pull based reconciliation: A deployment model in which a reconciler running inside or adjacent to the target environment pulls desired state from the repository and applies it, rather than having an external system push commands into the environment.
Push based deploy: A deployment model in which the CI pipeline or a deploy tool reaches outward into the target environment and directly commands a deployment, using credentials held by the pipeline.
Reconciler: A continuously running process that reads desired state from a repository, reads actual state from the live environment, and applies changes to close the gap between them.
Reconciliation: One cycle of the reconciler's loop: read desired state, read actual state, compute diff, apply corrections.
Rollback: Returning an environment to a previously known good state. In GitOps, a rollback is a revert commit to the environment repository; the reconciler applies the restored prior desired state.
Rollback as revert: The GitOps consequence that a rollback is mechanically identical to any other change, a commit to the environment repo, not a special emergency procedure.
Source of truth: The authoritative record of what the system should be or is. In GitOps, the environment repository is the source of truth for desired state; the live cluster's observed state is a derivative.
Version tag: A human readable label applied to an artifact (e.g., ) for navigability. Distinct from an immutable content digest; a tag can be reassigned, so the digest is the reliable reference for promotion.
Commit derived version: An artifact version tag that incorporates the commit SHA from which the artifact was built, making it trivial to trace a running artifact back to its source commit.
Approval gate: A pause in the pipeline that requires a named human to explicitly authorize advancement before the pipeline continues.
Promotion: See environment promotion.

Going deeper.

Read:
The foundational GitOps paper by Weaveworks (the team that coined the term) is worth reading in full, search for "GitOps operating model", for the original articulation of the four principles: declarative desired state, versioned and immutable state, automated application of desired state, and continuous reconciliation. Keep the thermostat mental model in mind while reading; it maps precisely.

For the artifact promotion side, revisit Rung 4's material on content addressing and digests. The ability to reference an artifact by its cryptographic digest, rather than a mutable version tag, is what makes "promote without rebuild" reliable at scale.

Practice:
Take a simple containerized service and set up a two environment promotion flow by hand. Create two directories in a repository, write a desired state file in each pointing at different artifact versions, and write a script that simulates a reconciler: it reads the file, compares it to a "live state" text file, and prints the diff. Then practice a deploy (update the file, run the reconciler), a rollback (revert, run the reconciler), and a drift (modify the live state file externally, run the reconciler).

Bridge to Rung 9, Reproducible, Trustworthy Pipelines:
Everything in Rung 8 assumes that the artifact you are promoting is genuinely trustworthy, that the green build that produced it is real evidence of correctness and integrity. Rung 9 challenges that assumption. It asks: what makes a build reproducible, meaning that building the same source twice yields the same artifact? And what makes a build provenance attested, meaning that an artifact carries signed evidence of how it was built, from what source, on what platform, by what pipeline run? Without reproducibility and attestation, "build once, promote many" and "reconciler applies the declared digest" are only as trustworthy as the pipeline and registry that sit beneath them, and those have their own attack surfaces. Rung 9 is where you learn to make a green build mean something.


Part 13. Reproducible Trustworthy Pipelines.

Reproducible, Trustworthy Pipelines, Making Green Mean Something.
The expert question is not "does it run?" but "do I believe the green checkmark?": A pipeline that reliably produces green builds from unreliable, nondeterministic, unattested inputs is not a safety net, it is a false sense of security dressed up in automation.

Tier: Expert Lesson handle: Audit one pipeline for reproducibility and trust: pin an uncontrolled input or unpinned dependency, name one source of nondeterminism and one trust eroder, and add or specify a provenance/signing step, explaining for each what "green" now proves that it didn't before.

Intuition.

Imagine a scientific experiment. A researcher runs it, gets a result, and publishes it. A second researcher, at a different institution, following the same recorded procedure, gets a completely different result. The first researcher did not fabricate data, they ran the experiment and measured something real. But the measurement meant nothing, because the result depended on factors not recorded in the procedure: a slightly different reagent lot number, a microscope calibrated differently, a room temperature that varied by four degrees. The paper's conclusion, "this compound is effective", cannot be trusted, because the procedure as written cannot be reproduced, and an irreproducible result proves nothing durable.

Your CI pipeline is that experiment. Every time a developer pushes a commit, the pipeline runs and produces a verdict: green or red. If that verdict depends on factors not controlled by the commit, the version of a package fetched from the internet that morning, the version of the compiler installed on the runner, a timestamp baked into the binary, an ordering of test output that happens to satisfy an assertion on Tuesdays, then the verdict is evidence of something, but not what you want it to be evidence of. It is evidence that the experiment ran. It is not evidence that the code is correct, safe, and shippable.

The expert's craft at this rung is not building pipelines that run, you mastered that several rungs ago. It is building pipelines where green is real evidence. That requires two pillars working together: reproducibility (the same commit, run again, yields the same artifact and the same verdict) and provenance (you can prove where the artifact came from, what built it, and that it was not tampered with). Neither pillar alone is enough. A build that is perfectly reproducible but unsigned could have been reproduced by an attacker. A build that is signed but nondeterministic cannot be independently verified.

What's actually happening.

Pillar one, Reproducibility.

Reproducibility means: if you check out the same commit and run the build again, you get the same artifact, bit for bit, and the same test results. The key word is same. Not "similar." Not "it compiled without error." The same.

This sounds obvious. In practice it is surprisingly hard to achieve, because a build is not just your source code. A build is your source code plus every input that touches it during the build process. And the number of inputs in a typical pipeline is large, loosely controlled, and often silently drifting.

Sources of nondeterminism

Floated dependencies. The most common trust eroder in day to day pipelines. A package.json that specifies does not pin to a version, it accepts anything from 4.0.0 upward, and what gets installed depends on what version the registry serves at the moment the pipeline runs. on Monday and on Friday might produce different trees. If a patch release introduces a regression, your Friday pipeline fails. If a patch release fixes a vulnerability, your Monday artifact is still vulnerable even though Monday's pipeline was green. The green checkmark told you about Monday's transitive dependency tree; you probably don't even know what that tree looked like.

Drifting toolchain versions. The compiler, the interpreter, the linter, the test framework, the container base image, all of these are part of the build. A runner image tagged resolves to whatever the current patch of Node 20 is when the image is pulled. A base image tagged is rebuilt by the distribution maintainers when packages are updated. When the tag resolves to a new digest, your pipeline is running a different build, and you did not change a single line of source code. Most of the time, nothing breaks, but "most of the time" is exactly the kind of guarantee that fails at the worst moment.

Uncontrolled network inputs. A build that fetches from the internet during the build phase is a build whose output can change based on whatever is at that URL right now. This is distinct from dependency pinning: even with a lockfile, if your build step reaches out to download a binary, a Terraform provider, a font, a dataset, the content of that fetch is a function of the network at that moment, not of your commit.

Timestamps. Many build tools embed the current time into the artifact, compilation timestamps, BUILD DATE environment variables, generated file headers. Two builds of the same commit ten minutes apart produce byte for byte different artifacts. You cannot hash the artifact to verify identity. You cannot cache it by content. You cannot diff two binaries to confirm only the intended change was made.

Ordering and randomness. Test suites that rely on the order of map iteration, pseudo random data that is not seeded from the commit, output that arrives from parallel workers in non deterministic order, all of these can make a test that passes on one run fail on the next, without any change to the code under test.

Defenses: how you build reproducibility

Pin dependencies exactly. Use lockfiles, yarn.lock, Pipfile.lock, go.sum, Cargo.lock. Commit them. Treat an unlocked dependency as a broken build input. The lockfile is your record of what the experiment used; without it, you cannot reproduce the procedure.

Pin toolchain versions. Specify the exact digest (not just the tag) of base images. Specify the exact version of the language runtime, the build tool, the test runner. In containerized builds this often means pinning the FROM line in the Dockerfile to an image digest rather than a mutable tag. Some ecosystems have first class support for toolchain pinning: files.

Hermetic or near hermetic builds. A fully hermetic build has no outbound network access during the build phase. All inputs are fetched once, verified, and made available as local artifacts before the build begins. The build itself sees only what you gave it. This is the gold standard, it eliminates the "uncontrolled network input" class of problems entirely, but it requires tooling investment and is not free. Near hermetic builds are more common in practice: dependencies are pre fetched and cached, the build runs against that cache, and any new fetches that happen are failures (either hard failing the build or alerting). The important mental model is that "the build" and "the dependency fetch" are distinct phases, and only the latter should touch the network.

Control or strip timestamps. Some build tools support a SOURCE DATE EPOCH environment variable that causes them to use the commit timestamp rather than the wall clock time for any embedded dates, making the artifact byte for byte reproducible across runs. Where that is not available, post process or strip timestamps from artifacts. The goal is that the artifact's hash is a function of the source, not of when you ran the build.

Seed randomness deterministically. If your test suite or build generates random values, seed the random number generator from a deterministic value derived from the commit. This does not eliminate all ordering issues but removes one large class of them.

Reproducibility does not require perfection on day one. The practical goal is: find your worst uncontrolled input, control it, and restate what green now proves. Then find the next one.

Pillar two, Provenance and supply chain integrity.

Reproducibility establishes that the same inputs produce the same output. Provenance establishes what the inputs were and who built it. These are complementary: without provenance, you cannot verify that the artifact you are about to deploy was actually built by your pipeline from your source, even if your pipeline is perfectly reproducible.

What provenance means in practice

When an artifact lands in your registry, you want to be able to answer: Which commit produced this artifact? Which pipeline run built it? Which runner executed the steps? What inputs were used? Did the artifact change between when it was built and when it arrived here?

Without a deliberate provenance story, the answers to all of these questions are "I assume so" or "the tag says so", and tags are mutable. An artifact tagged v1.4.2 could be anything someone pushed under that tag.

Signing and attestation

Signing is the cryptographic step that creates a verifiable link between the artifact and the system that produced it. An artifact signature proves two things: origin (the artifact was signed by a specific key or identity) and integrity (the artifact has not been modified since it was signed). When a deployment system verifies the signature before deploying, an attacker who compromises the registry and swaps an artifact cannot get a tampered image deployed, the signature will not verify.

Attestation is richer than signing. An attestation is a signed statement about an artifact: not just "I signed this" but "I, pipeline run X, built this artifact from commit Y, using these inputs, at this time, and here is the SBOM listing every dependency." The attestation is machine readable and can be verified by policy engines at deploy time.

The supply chain security ecosystem has coalesced around frameworks that formalize this, specifying what metadata a provenance attestation should contain, how it is stored, and how it can be verified. At the pipeline level, what this means practically is:
Your pipeline produces an artifact.
The pipeline signs the artifact with a key or an identity bound to the pipeline's execution context (OIDC based keyless signing approaches eliminate the problem of managing long lived signing keys in the pipeline).
The pipeline produces an attestation, a signed document recording the build inputs, the commit, the build steps, and stores it alongside the artifact.
Before deployment, a policy check verifies: is this artifact signed by the expected signer? Does the attestation confirm it came from the expected commit and pipeline? If either check fails, deployment is blocked.

The liability of skipping this

An unsigned artifact of unknown origin is the gap that supply chain attacks drive through. The attack surface is real: a dependency is compromised upstream; a build tool is hijacked; a registry account is taken over; a tag is silently overwritten. Without signing and attestation, you have no automated check that catches any of these. The deployment will succeed. The green build told you nothing about the integrity of the artifact, it only told you the pipeline ran without error, at a time before the artifact was tampered with.

The expert does not wait for a supply chain incident to implement provenance. The absence of signing is a design debt with a specific liability profile. Naming that liability explicitly, "if an attacker can push to our registry, we will deploy their artifact", is the first step toward closing it.

Signing without a verifying deploy gate is paperwork; the gate is what turns the signature into an enforced guarantee.

Trust eroders: the expert hunts these.

Even a pipeline with good pinning and a provenance story can train its users to disbelieve it. Trust eroders are patterns that cause "green" to gradually lose its meaning, not by making the pipeline fail when it should fail, but by training people to ignore or retry failures, or by making passes happen for reasons unrelated to correctness.

The "re run until green" culture

This is perhaps the most insidious trust eroder. A step fails. No one investigates. Someone clicks the re run button. It passes. The change is merged. This is not malicious, it is rational behavior in response to a flaky step. But the pipeline has taught everyone in the organization that "green" does not mean "the code is correct"; it means "we got lucky on this run." Once that learning takes hold, a green build carries almost no information. People stop trusting it, and the signal degrades.

The mechanism is usually a flaky step: a test that fails roughly one in twenty runs due to a race condition, a timing dependency, or reliance on an external service. Each individual failure looks like noise. The aggregate effect is that the team's mental model of the pipeline shifts from "green means passing" to "green means we ran it enough times." The expert's response is: find the flaky step, fix or quarantine it with intent to fix, and treat re running without investigation as a process failure, not a solution.

Each individual re run looks harmless; the cumulative effect is a team that no longer believes the checkmark.

Nondeterministic builds

A build that produces different artifacts on different runs (due to timestamps, unsorted maps, or random IDs) cannot be verified by hash. You cannot cache it efficiently by content. You cannot compare two artifacts to confirm only the intended change was made. More subtly: if the artifact hash changes on every run, signed attestations become difficult to verify, because the artifact you are verifying is not byte for byte what was built.

Nondeterminism is often invisible until you look for it. The tell is: hash the output of two consecutive builds of the same commit and compare. If they differ, you have nondeterminism somewhere. diffoscope and similar tools can dig into binary differences and tell you where they originate.

Stale cache serving a hidden break

At rung 5, you learned to cache aggressively and invalidate correctly. The trust eroding failure mode here is specific: the cache is a build input that is not controlled by the commit. If the cache for a dependency was populated when a vulnerable version of a library was current, and the cache key has not changed, the pipeline will happily serve the vulnerable library, and pass, even if the lockfile has been updated to require the fixed version. The green build "tested" a build that did not reflect the intended dependency tree.

The fix is cache key discipline: the cache key must incorporate every input that should invalidate the cache. For a dependency cache, the lockfile hash should be part of the key. If the lockfile changes, the cache misses, the correct dependencies are fetched, and the build reflects the intent of the code. (This was covered at rung 5; the rung 9 framing is that a stale cache is not just a performance problem, it is a trust problem.)

Same green checkmark, opposite meaning, the difference is whether the cache key actually tracks the input that changed.

A test suite that passes for reasons unrelated to correctness

This is the most subtle trust eroder. The tests pass. The coverage percentage is high. And yet the test suite does not actually verify that the code does what it is supposed to do, because the assertions are wrong, because the important behavior is mocked out entirely, because the tests are running against the wrong target, or because coverage is measured but not correlated with the paths that matter.

Common symptoms: a test that asserts the mock was called, rather than asserting the outcome; a test that imports the module and calls a function but asserts only that no exception was raised; an integration test that runs against a local stub instead of a real downstream service, where the stub's contract has silently drifted from the actual service. The coverage number is real. The tests are running. The green checkmark reflects that the test runner exited zero. But the underlying behavior has not been tested.

The expert does not treat coverage as a proxy for correctness. The question to ask is not "what percent of lines were executed?" but "what behaviors are verified by this suite, and what behaviors are not?" The latter question is harder to answer from a number, it requires reading the tests.

The workflow (copy this).

This is a structured audit of one pipeline. The goal is not to achieve perfect reproducibility in a single session, it is to identify the highest value gaps and close one in each category, then restate precisely what "green" now proves.

Step 1: List the pipeline's inputs.
Go through the pipeline definition and list every external input: base images (tags or digests?), language runtime version (pinned or floating?), package manifests (lockfiles committed?), network fetches during build, toolchain version, secrets (out of scope for this audit but note them). Be explicit. Write the list down.

Step 2: Find the worst unpinned or floating input.
Look for anything specified by a mutable tag rather than a content digest, any manifest without a lockfile, any step that fetches from the network without a version pin. Pick the one most likely to cause silent drift. Pin it. For a base image, replace the mutable tag with the current digest and note the date. For a package manager, add or verify the lockfile is committed and the install step uses or equivalent (which fails if the lockfile is out of date, rather than silently updating it). Restate: "green now proves the build used exactly this toolchain/dependency version, not whatever was current when the runner happened to execute."

Step 3: Find one source of nondeterminism and address it.
Either run two consecutive builds of the same commit and hash the outputs, or audit the build configuration for known nondeterminism sources (timestamps, map iteration, unseeded random). Find one. Either fix it (strip timestamps, seed the random number generator, sort map outputs) or document it as a known gap. Restate: "green now produces the same artifact hash for the same commit" (or "we have identified the following source of nondeterminism that we have not yet addressed").

Step 4: Identify one trust eroder and name its effect.
Look at your retry rate. If anyone has re run a failing job in the last sprint without filing an issue, you have a flaky step, find it. Or look at the test suite for the patterns described above: mocks all the way down, asserts only no exception, wrong target. Or audit the cache keys against the inputs they are supposed to invalidate. Pick one eroder. Name it precisely: "the job flakes roughly one in fifteen due to a race in the database teardown; re running is the current response." Name the corrective intent: quarantine with an issue filed, or fix immediately.

Step 5: Add or specify a provenance/signing step.
If the pipeline has no signing or attestation step, identify where one would go. At minimum: after the artifact is built and pushed to the registry, add a step that signs the artifact using the pipeline's OIDC identity. Specify what the attestation would record: commit SHA, pipeline run ID, build inputs. If signing is already in place, verify that deployment gates actually check the signature, signing a artifact that no one verifies is paperwork, not security.

Step 6: Write the audit note.
Summarize what changed and what "green" now proves that it did not before. The audit note is the lesson handle, it is the artifact you produce.

Produce the artifact.

The artifact for this lesson is a short audit note. It has exactly five sections, each answering a precise question. Here is the template:

Fill every field. The fields that say "what green now proves" are the most important, they force you to be specific about the evidential value of the checkmark rather than treating it as binary pass/fail.

Pitfalls.

Pitfall 1: "Re run until green" as a team culture.
The tell: Your retry rate is nonzero and no one files an issue when they retry. People say "it's just flaky, it's fine." The concept of "it passed eventually" is treated as equivalent to "it passed."
Fix: Make retry without investigation a process violation. Add a rule: any re run requires an issue filed within 24 hours explaining what was investigated. This will surface the flaky steps. Fix the actual source of flakiness, race condition, external dependency, resource leak, rather than quarantining indefinitely. "Quarantine" is not a fix; it is a temporary holding state with an expiry.

Pitfall 2: Pinning some but not all inputs.
The tell: You added a lockfile (good) but the base image is still a mutable tag. Or you pinned the base image digest but the toolchain version in the runner's environment is not specified. One pinned input gives false confidence that the build is reproducible when the unpinned input is silently drifting.
Fix: Treat the unpinned input audit as a checklist, not a one time fix. Go through every external input systematically. The unpinned one you didn't get to is the one that drifts at the worst moment.

Pitfall 3: Trusting a cache as a build input.
The tell: The dependency cache key does not include the lockfile hash. Or you have a "restore on miss, skip verification on hit" policy that means a poisoned cache entry would be used indefinitely.
Fix: The cache key must incorporate every input that should invalidate it. For dependency caches, this means the lockfile hash. For build caches, this means the set of source files that affect the output. Run with or equivalent so that a lockfile/manifest mismatch is a hard failure, not a silent upgrade.

Pitfall 4: Signing artifacts but not verifying signatures at deploy time.
The tell: The pipeline has a signing step. The deployment step does not have a corresponding signature verification step. The signing produces records that no system ever queries.
Fix: Signing and verification are a pair. The security value of signing is in the verification, specifically, in a deployment system that refuses to deploy an artifact that is unsigned or whose signature does not verify. Implement the verify step; gate deployment on it. Otherwise you have invested in paperwork.

Pitfall 5: Flaky test quarantine becoming permanent.
The tell: Your test suite has a quarantine or skip list that was added "temporarily" six months ago. The issues filed when tests were quarantined are open and unassigned. The skipped tests cover real behavior.
Fix: Quarantine is a holding pattern, not a destination. Set a time limit, two weeks is reasonable, and enforce it. If a test cannot be fixed in that window, either delete it (accepting the coverage loss consciously, with a decision recorded) or fix the underlying race/dependency that causes flakiness. A permanent quarantine is a permanent hole in your test coverage that the coverage number does not reveal.

Pitfall 6: Treating coverage percentage as proof of correctness.
The tell: The pipeline enforces a coverage threshold (say, 80%) and the team treats meeting that threshold as evidence the code is well tested. Tests are written to maximize line coverage rather than to verify behavior. Mocks are used so heavily that the code under test never exercises a real code path.
Fix: Coverage is a lower bound on what is untested, not an upper bound on what is tested. A line being executed by a test does not mean the test asserts anything about what that line does. Periodically audit a sample of tests for assertion quality: does this test verify the behavior I care about, or does it just invoke code and check that it did not throw? The answer to that question is not a number.

Terms used.
Reproducibility: The property of a build whereby the same commit, built with the same inputs, produces byte for byte the same artifact regardless of when or where the build runs.
Determinism: The mathematical basis of reproducibility, a function is deterministic if it always produces the same output for the same input. A build is deterministic when all inputs are controlled.
Nondeterminism: Any source of variation in build output or test results that is not a function of the source commit, timestamps, floating dependencies, unseeded randomness, uncontrolled ordering, network fetches during build.
Pinning / Pinned dependency: Specifying an exact, immutable version of a dependency (or toolchain) so that every build uses exactly that version rather than whatever is current.
Lockfile: A generated file (e.g., go.sum, Cargo.lock) that records the exact resolved version of every dependency in the dependency tree. Committing the lockfile is the primary mechanism for pinning transitive dependencies.
Toolchain pinning: Specifying the exact version of the compiler, runtime, build tool, or linter used to build the project, so that the toolchain does not silently upgrade between runs.
Hermetic build: A build that has no outbound network access during the build phase; all inputs are provided locally before the build begins. Eliminates the "uncontrolled network input" class of nondeterminism.
Controlled inputs: The practice of identifying every external input to a build and placing it under explicit version control or content addressing, so the build's output is a pure function of the source commit.
Provenance: A verifiable record of where an artifact came from: which commit, which pipeline run, which inputs, which builder, sufficient to reconstruct and verify the artifact's origin.
Attestation: A signed, machine readable document asserting facts about an artifact, typically its build provenance, input sources, and SBOM. Richer than a signature alone.
Artifact signing: Cryptographically signing an artifact (or its hash) with a key bound to the pipeline's identity, so that origin and integrity can be verified independently of the registry or transport layer.
Supply chain integrity: The assurance that every component in the software supply chain, source, dependency, build tool, artifact, has not been tampered with between creation and deployment.
Flaky step: A pipeline step that fails intermittently for reasons unrelated to code correctness, race conditions, external service availability, resource exhaustion, training teams to dismiss failures rather than investigate them.
Trust eroder: Any pipeline pattern that causes the green checkmark to carry less real evidential value, by training teams to ignore it, producing it for reasons unrelated to correctness, or allowing tampered artifacts to pass.
Green build: A pipeline run in which all steps exited successfully. The expert question is: what does a green build prove, and under what conditions does that proof hold?
Red build: A pipeline run in which one or more steps exited with a non zero exit code, signaling a failure the pipeline was designed to catch.
Stale cache: A cache entry that no longer reflects the correct content for the given cache key, because the inputs that should have invalidated it changed without the key changing. See rung 5.
Cache key: The identifier used to look up a cache entry. For dependency caches, the key must incorporate the lockfile hash so that lockfile changes invalidate the cache.
Digest: A cryptographic hash (typically SHA 256) of an artifact's content. Unlike a mutable tag, a digest is content addressed, the same digest always refers to the same bytes.
Immutability: The property of an artifact or reference that cannot be changed after creation. Content addressed references (digests) are immutable; tags are not.

Going deeper.

Read:
The SLSA (Supply chain Levels for Software Artifacts) framework is the canonical reference for formalizing the concepts in this lesson, it defines levels of build provenance requirements and what each level proves. Reading the SLSA specification will give you the vocabulary and the audit framework that the pipeline level concepts here map onto.

Sigstore is the open source project that provides the keyless signing and attestation infrastructure referenced in the provenance section, specifically Cosign (for container image signing) and Fulcio/Rekor (the CA and transparency log that make keyless signing auditable). The Sigstore documentation is the right place to understand how OIDC based keyless signing works in practice.

The reproducible builds.org project is the reference for the reproducibility pillar, it catalogs tools, techniques, and the SOURCE DATE EPOCH convention, with worked examples in many ecosystems.

Practice:
Take one real pipeline and run the five step audit from the workflow section above. Produce the audit note as the lesson handle. Specifically: hash the output of two consecutive builds of the same commit and compare. If they differ, use diffoscope (or an equivalent binary diff tool for your artifact type) to find where the nondeterminism originates.

Implement one signing step in a test pipeline, even if it is not production, so you have direct experience with the tooling. The gap between "I understand what signing does" and "I have run a pipeline that signs an artifact and a step that verifies it before deploying" is large, and the second state is what the expert needs.

Bridge to rung 10, The Architect:
At rung 9, you have learned to make a single pipeline trustworthy and reproducible. At rung 10, the scope expands: you are designing the platform that all pipelines in an organization run on, the golden path, the shared templates, the gate and approval policy that encodes the organization's risk posture, the secrets infrastructure, the artifact registry with provenance requirements built in. The architect's question is not "how do I make this pipeline trustworthy?" but "how do I make it easy for any team in this organization to build a trustworthy pipeline without having to rediscover every lesson in this guide from scratch?" The concepts from rung 9, pinning, hermetic builds, signing, attestation, trust eroder patterns, become policy that the platform enforces by default, so the right behavior is the path of least resistance rather than an expert only practice.


Part 14. Architecting Cicd As A Platform.

Rung 10, The Architect: CI/CD as an Organizational Platform.
The highest compliment you can pay a delivery system is that shipping is boring: the architect's job is to make the safe, fast path so obviously easy that no team ever needs to reinvent it, and so well engineered that nothing surprising happens on deploy day.

Tier: Master Lesson handle: An architect's blueprint for one organization: the platform components (pipeline template, artifact registry, secrets integration, gate/approval policy, declared CI CD GitOps posture), the explicit trade offs you chose and why, and a concrete diagnosis and cure for one existing slow, flaky, or distrusted pipeline.

Intuition.

Picture the difference between a city and a frontier settlement.

In a frontier settlement, each household digs its own well, lays its own road from the door to the market, strings its own power line, and figures out its own trash collection. Some households do it well. Most do it adequately. A few do it dangerously, the well is too close to the septic tank, the road floods every spring, the wiring is a fire hazard. Every household has to rediscover the same hard lessons. There is no economy of expertise.

A city solves this differently. Municipal water and sewage eliminate the well and septic problem for everyone simultaneously. Roads are built to a shared standard so that any vehicle can travel any road. Building codes capture decades of learned failure and encode them as the floor every builder starts from. The individual household still makes its own choices, floor plan, finishes, furniture, but the dangerous decisions have been made safe by default, and the expensive infrastructure is shared.

CI/CD in a growing engineering organization follows the same arc. Early on, every team builds its own pipeline from scratch. Some teams have a thoughtful engineer who has seen this problem before; their pipeline is good. Other teams copy paste from a blog post; their pipeline works until it doesn't. Still others discover in the worst moment, a Friday night incident, that their deploy process had a quiet flaw baked in from day one. The organization accumulates as many CI/CD philosophies as it has teams, with no way to raise the floor.

The architect's job at rung 10 is to build the city infrastructure. Not to dictate every choice, but to handle the shared hard problems once, a pipeline template teams adopt, an artifact registry with enforced immutability, a secrets management integration so no credential ever touches YAML, a gate and approval policy written down and enforced by tooling, and a declared organizational posture on where the automation stops and where a human steps in. Get the infrastructure right and the default outcome for any new team is a good pipeline, not a bespoke one.

What's actually happening.

The golden path is not a constraint, it is a gift.

The term "golden path" or "paved road" describes the well lit, well maintained route through your tooling that teams are encouraged, not necessarily required, to follow. The word "encouraged" is doing real work here. A golden path that teams are forced to follow regardless of fit quickly becomes a bureaucratic obstacle, and smart engineers route around it. A golden path that genuinely solves the common case cheaper and safer than rolling your own becomes self adopting: teams choose it because it's the better deal.

Practically, this means the golden path has to stay opinionated only where opinions matter. The pipeline template should enforce immutability of the built artifact, inject secrets from the approved store, run the required security scans, and enforce the gate policy. It should not dictate the specific test framework, the exact linting rules, or the folder structure of the source repo. Reach too far and you've built a cage. Reach far enough and you've built a road.

This is the callback to rung 3 (pipeline as code): because the pipeline lives in version control, the platform team maintains the template in the same way the app teams maintain their code, it is reviewable, diffable, testable, and improvable. Teams that extend the template by overriding specific jobs do so in a reviewable way, not by reaching behind the scenes.

The artifact registry is the backbone of build once promote many.

Rung 4 established the principle: build the deployable artifact exactly once, promote that identical immutable artifact through dev, staging, and production. At the organization level, making this work reliably requires an artifact registry that is not an afterthought.

A production grade registry enforces several properties simultaneously. First, immutability: once an artifact is pushed under a given digest, nothing can overwrite it. Mutable tags, a tag like latest that can be silently updated to point to a different image, are a quiet trust eroder (from rung 9). The registry should either forbid mutable re tags on stable release images or at minimum give you an alarm when a tag moves. Second, content addressing: the artifact is referred to by its cryptographic digest, not just a human readable name. The name is a convenience; the digest is the identity. Promotion moves the tag; the digest does not change. Third, provenance: the registry stores the attestation that links the artifact back to the exact commit, the exact toolchain, and the exact pipeline run that produced it. If a security incident surfaces, you can answer the question "every artifact that touched this dependency" by querying the registry, not by trying to remember.

This is the intersection of rung 4 and rung 9: the registry is where build once promote many and provenance meet. The platform architect's job is to ensure the registry enforces these properties by policy so that individual teams cannot accidentally violate them.

The digest is the identity that gets promoted; a mutable tag is a name that can quietly point somewhere else.

Secrets management: the platform solves it once so teams never touch it.

Rung 6 covered secrets injection in detail. At the organizational level the problem recurs across dozens of pipelines, and the risk is multiplicative: each team that is left to handle its own secrets is another team that might paste a credential into a YAML file, commit it to a branch, and have it live in git history indefinitely.

The platform's answer is to provide a single approved secret store (or a federated set of stores with consistent access patterns) and to build the pipeline template so that the secret injection pattern is pre wired. A team using the golden path does not have to think about secrets: the template already configures the OIDC based short lived token exchange with the cloud provider's secret manager, already masks sensitive values in log output, and already enforces that production credentials are available only to production tagged pipeline runs, not to any branch.

The critical design decision is least privilege at the pipeline level. Each pipeline identity should have the minimum access needed for its specific deploy target and nothing else. The platform team codifies this as a role per environment pattern: the dev pipeline identity can read from the dev secret store and deploy to dev infrastructure; it cannot touch the staging or production namespaces. This is not a statement of distrust toward the engineers; it is blast radius control. A compromised dev pipeline can do limited damage if it was never granted production access in the first place.

The gate and approval policy: written down and enforced.

In most organizations, the gate and approval policy exists as tribal knowledge. "Oh, you need to get sign off from security before you deploy that." "There's supposed to be a change ticket." "I think you need the release manager to approve on Fridays." This folklore is fragile: it transfers poorly across teams, it is forgotten under pressure, and it creates inconsistency that erodes trust in the process.

The architect writes the policy down. Not in a shared document that nobody reads, in a file in the platform repository, enforced by tooling. The written policy answers a small set of questions clearly:
What automated checks must pass before any deploy to staging? (Unit tests, integration tests, security scan, coverage threshold, whatever the organization has agreed is the minimum.)
What automated checks must pass before any deploy to production?
Who is authorized to approve a manual promotion gate to production? Is it any engineer? Any engineer on the owning team? A designated release manager? Does it vary by service tier?
Are there blackout windows when no automated deployment to production is permitted, and how are they enforced?
What happens when a gate is bypassed? Is there an audit log? Who is alerted?

Automated gates enforce the "must pass" requirements without human intervention. Manual approval gates block progress until an authorized person acts. The key discipline is deliberate placement: a gate in front of staging catches problems before they affect the staging environment; a gate in front of production is the last human checkpoint before real users are affected. Gates placed thoughtlessly, blocking every minor deploy on a low risk service, create friction that teams learn to resent and then to circumvent.

Automated gates enforce the must pass requirements; the manual gate is the last human checkpoint before production.

Declaring the organizational posture: CI, delivery, or deployment, chosen, not accidental.

Rung 7 drew the distinctions clearly. Continuous integration means the team merges frequently to trunk, and every merge is verified automatically, the codebase is always in a known state, but a human decides when to ship. Continuous delivery means every build that passes all automated gates is releasable by a deliberate human action, a button push, a deployment approval. Continuous deployment means every build that passes all automated gates is released to production automatically, with no human step in the path.

These are not a progression where every organization should aspire to continuous deployment. They are deliberate choices, each with genuine costs and benefits. Continuous deployment demands a very mature, very trustworthy automated test suite, robust rollback capability, and a culture comfortable with frequent small releases. Many organizations are not there, and choosing continuous deployment before the supporting discipline exists is a recipe for preventable incidents. Continuous delivery is often the right answer for production systems that require careful coordination, compliance review, or blast radius awareness.

The architect makes the choice explicit and writes it down. The reason this matters at the organizational level is that different teams in the same organization will sometimes arrive at different answers, and that is fine as long as the choices are deliberate and the rationale is recorded. What is not fine is when different teams end up with different postures by accident, because nobody ever asked the question.

The same logic applies to the push versus GitOps dimension from rung 8. A push based deploy is simpler to set up and reason about for small teams. A GitOps reconciler adds complexity, you now have a reconciler process running continuously, and you need to understand its failure modes, but gains declarative desired state, automatic drift correction, and the ability to roll back by reverting a commit in the config repository. The architect chooses one pattern (or explicitly decides which teams use which, and why) rather than allowing both to proliferate by inertia, creating a mixed system where the "desired state" is unclear.

Codifying trade offs instead of leaving them as folklore.

Every significant architectural decision in a CI/CD platform involves a genuine trade off where both sides have legitimate weight. The instinct of many architects is to make the decision and move on, leaving the reasoning undocumented. This is a mistake. When the people who made the original decision leave, the reasoning goes with them. The next engineer sees only the decision, and either accepts it without understanding it or reverses it without understanding what it was protecting.

The four trade offs worth writing down for a CI/CD platform:

Speed versus thoroughness. A fast pipeline that skips slow integration tests ships changes quickly but discovers integration failures late, often in production. A thorough pipeline that runs everything catches failures early but slows down the feedback loop. The resolution is not binary, you can parallelize, run a fast smoke suite first and slow integration suites after, and use test impact analysis to skip tests that provably cannot be affected by a given change. But whatever you choose, write down the reasoning, so the next team that wants to extend the pipeline knows what the speed thoroughness dial is currently set to and why.

Automation versus human gates. More automation means faster flow and fewer human bottlenecks. More human gates mean more opportunities to catch the judgment call failures that automated tests miss, an API with the right behavior but terrible ergonomics, a database migration that is technically correct but will run for forty minutes on the production dataset. Write down: which stages have human gates, what specific judgment those gates are exercising, and what would have to be true about your automated coverage to eliminate each gate.

Central control versus team autonomy. A highly centralized platform team that controls the pipeline template, the registry, and the gate policy can ensure consistency and raise the floor for everyone, but it can also become a bottleneck, a bureaucratic checkpoint that slows down teams that have legitimate needs the template doesn't accommodate. The answer is almost always a layered model: the platform enforces a non negotiable floor (secrets handling, security scan, provenance, gate policy) and gives teams extension points for everything above that floor. Write down where the floor is and why those specific items are non negotiable.

Reproducibility cost versus mystery failure cost. Pinning every dependency, locking every toolchain version, building hermetically, this work costs time upfront and ongoing maintenance as pins need to be refreshed. The alternative, floating dependencies, is cheaper upfront and pays for itself in "it worked yesterday" failures that are expensive and demoralizing to debug. Rung 9 covered this in depth. At the platform level, the architect decides the pinning and hermeticity standard for the organization and writes it down, so teams don't make the decision independently and inconsistently.

Verify the docs discipline.

Every CI system, every artifact registry, every secret store, every GitOps reconciler has defaults, limits, and behaviors that change as the software evolves. A pipeline built on a remembered default, "I think the artifact retention policy is ninety days", is a pipeline that will silently fail when that default changes, when the organization's registry configuration diverges from the default, or when the remembered number was simply wrong. The architect treats every detail that matters operationally as a hypothesis to verify against current documentation before building policy around it. This is not a statement that your memory is unreliable; it is a recognition that the software environment changes continuously and that a release critical assumption should be verified, not remembered.

The diagnostic mindset: a slow, flaky, or distrusted pipeline is a systems problem.

When a pipeline is slow, the temptation is to throw hardware at it, more runners, more parallelism. When it is flaky, the temptation is to retry on failure and move on. When it is distrusted, the temptation is to add more gates and more reviews. All three of these responses treat symptoms. The architect's job is to diagnose root causes.

A slow pipeline is almost always one of: a long critical path with no parallelism, cache misses on expensive dependency downloads, a bloated artifact that takes forever to build, or a test suite with no parallelization strategy. The fix is measurement first, a flamegraph of where wall clock time actually goes, and then targeted engineering: parallelize the critical path, fix the cache key so it stops missing, split the artifact, shard the tests.

A flaky pipeline is almost always one of: tests with hidden ordering dependencies, tests that reach outside the sandbox to shared resources (a shared database, a network endpoint, a time dependent assertion), or a build that has a floating dependency that changes behavior unpredictably. The fix is not retries, retries hide the problem and erode trust. The fix is isolation: make each test own its own state, pin the dependency, replace the time dependent assertion with an injected clock.

A distrusted pipeline is the most subtle failure mode. Engineers who don't trust the pipeline bypass it: they deploy directly, they silence a failing gate, they treat a red build as a yellow build. The root cause is usually that the pipeline has been wrong before, it reported green when the system was actually broken, or it reported red on failures that turned out not to matter. Re earning trust requires addressing both sources of dishonesty: eliminating the false greens (rung 9's work on reproducibility and provenance) and eliminating the false reds (fixing or retiring tests that have been failing on unrelated issues for months).

Each symptom traces to a different root cause, so the fix is diagnosis first, not more hardware, retries, or gates.

The highest compliment in this business is that shipping is boring. Not that it is fast, not that it is fully automated, but that it is predictable, reliable, and uneventful. Boring deploys mean the system is working as designed. Exciting deploys mean something is wrong with the system.

The workflow (copy this).

Step 1: Inventory the current state.
Before designing anything, understand what exists. For each team in the organization, answer: Does their pipeline exist as code in version control? Is there a single artifact built once and promoted, or is it rebuilt per environment? Where are secrets stored, and how are they injected? What gates exist, and are they consistently enforced? Is there a declared posture (CI vs delivery vs deployment, push vs GitOps), or did the current state just accumulate? Document the answers without judgment, this is a baseline, not an audit.

Step 2: Identify the platform components you are responsible for.
The platform team typically owns: the pipeline template (the golden path), the artifact registry and its policies, the secrets management integration, the gate and approval policy, and the declared organizational posture. Each of these is a product with users (the app teams). Name an owner for each component.

Step 3: Design the pipeline template.
Start from the simplest pipeline that satisfies the non negotiable requirements: artifact built once, secrets injected from the approved store, security scan runs, provenance attestation is generated, artifact is pushed to the registry. Identify the extension points where teams can add their own stages (integration tests, performance tests, custom deploy steps) without modifying the non negotiable core. Write the template as actual pipeline as code that teams can adopt directly.

Step 4: Configure the artifact registry.
Enable immutability enforcement for release tags. Verify (from current documentation, not memory) what the registry's behavior is for re pushing an existing digest, this is your security surface for content addressable storage. Configure retention policies. Integrate attestation storage so provenance data is co located with the artifact. Document the registry's URL, authentication pattern, and retention policy in the platform documentation.

Step 5: Wire in secrets management.
Document the approved secret store. Write the pipeline template integration so that secrets are fetched at runtime using the minimum privilege identity. Define the role per environment pattern: which pipeline identity gets which access. Test the integration in a staging pipeline before rolling it out. Document the procedure for rotating a credential without downtime.

Step 6: Write the gate and approval policy.
Answer the questions from the earlier section (what must pass before staging, what must pass before production, who may approve, what are the blackout windows, what is the audit trail) and write the answers as a policy document in the platform repository. Enforce the automated portions in the pipeline template. Enforce the approval portions via protected environments or deployment approvals in your CI system. Verify from current documentation what your CI platform's enforcement mechanism is, the names and behaviors shift across versions.

Step 7: Declare the organizational posture.
Make a deliberate, documented choice: continuous integration, continuous delivery, or continuous deployment? Push based deploy or GitOps reconciliation? For organizations with heterogeneous needs, document the criteria for which posture is appropriate for which class of service. Write the reasoning, not just the conclusion.

Step 8: Write the trade off document.
For each of the four trade offs (speed vs thoroughness, automation vs human gates, central control vs team autonomy, reproducibility cost vs mystery failure cost), write a one paragraph statement of the current position and why. This document exists so that future engineers understand what the decisions are protecting and can make informed proposals to change them.

Step 9: Pick one painful pipeline and re engineer it.
Choose the pipeline in the organization with the worst reputation, the slowest, the most flaky, or the most distrusted. Apply the diagnostic mindset from this lesson. Measure wall clock time, categorize flaky failures by root cause, identify what the "trust eroding" events have been. Produce a concrete plan: which caching changes, which parallelism changes, which test fixes, which hermeticity improvements. Execute the plan. Document what changed and why. This becomes the demonstration that the platform approach works, and the model for every subsequent pipeline re engineering.

Step 10: Launch the golden path for new teams.
With the template, registry, secrets integration, gate policy, and posture all documented, create a self service onboarding experience for new teams. Ideally this is a template repository, a runbook, and a platform team office hours. Track adoption. When teams route around the golden path, treat it as a signal that the path has a gap, investigate and fix the path, not the team.

Produce the artifact.

Below is the architect's blueprint document. Copy it, fill in the bracketed sections for your organization, and store it in your platform repository.

Pitfalls.

Pitfall 1: The golden path becomes a cage.
The tell: teams stop using the template and maintain bespoke pipelines. When asked, they describe the template as "too opinionated" or "impossible to extend." Fix: audit what the template enforces and why. Distinguish the non negotiable floor (security scan, provenance, secrets handling) from the preferences that got encoded as requirements. Move preferences to configurable defaults, enforce only the floor. Then ask a team that routed around it: what specifically did not work? Treat their answer as a product bug.

Pitfall 2: The platform team becomes a bottleneck.
The tell: teams wait days for a platform team response to add an extension, update a dependency, or get an exception to a gate. The platform team has become a gate in the deploy path rather than an enabler of it. Fix: the platform's job is to design the system so that teams can move independently above the enforced floor. Clarify the extension model, document it thoroughly, and create a self service path for the common requests. Reserve the human review for changes to the floor itself.

Pitfall 3: Trade offs left implicit get relitigated by every team.
The tell: different teams have made opposite decisions on the same trade off, some run nightly integration tests, some run them on every commit; some have manual production gates, some don't; nobody can say why. The same debate happens in every architecture review. Fix: write the trade off document (section 2 of the blueprint). Not every decision needs to be uniform across the organization, but the reasoning should be written down so the next team doesn't start from zero.

Pitfall 4: The registry allows mutable tags and somebody relies on them.
The tell: an incident postmortem reveals that the artifact deployed to production was not the artifact that passed staging, because a mutable tag was reused between the staging gate and the production deploy. Fix: enforce immutability on release tags at the registry level. Require promotions to reference the artifact by digest. If your registry does not support immutable tags natively, verify this from current documentation, many registries have added this as a configurable policy.

Pitfall 5: The gate policy exists as a document but is not enforced by tooling.
The tell: the policy says production deploys require manual approval, but the pipeline does not have a protected environment configured, and several recent deploys went straight to production. Fix: every requirement in the written policy needs a corresponding enforcement mechanism in the pipeline or registry. A policy that depends on human compliance rather than tooling enforcement is a policy that will be violated under deadline pressure.

Pitfall 6: A release critical assumption is based on a remembered default.
The tell: a deploy fails or behaves unexpectedly, and the postmortem reveals that the engineer who designed the relevant pipeline step was working from a remembered detail, a default retention period, a maximum artifact size, a timeout value, that had changed since the pipeline was built, or was simply misremembered. Fix: apply the verify the docs discipline before any release critical pipeline decision. Treat remembered details about CI systems, registries, and secret stores as hypotheses to verify against current documentation. Defaults and limits shift; your memory doesn't update automatically.

Terms used.
Artifact registry: A versioned, content addressed store for deployable artifacts (container images, binaries, packages) that enforces immutability and stores provenance alongside each artifact.
Artifact signing: Cryptographic signing of a built artifact so that any consumer can verify it came from a trusted source and has not been altered.
Attestation: A signed, machine readable statement that records the inputs (commit, toolchain, dependencies) and process (pipeline run, runner environment) that produced a specific artifact.
Blast radius: The scope of damage a failure or compromised component can cause, used to reason about least privilege design and the value of staged promotion.
Build once, promote many: The principle that a deployable artifact is built exactly once from a specific commit, and that identical artifact, not a rebuild, is promoted through dev, staging, and production.
Cache key: A deterministic string derived from the inputs to a cacheable step; a cache hit restores the previous output rather than recomputing it.
CI/CD pipeline: An automated, version controlled sequence of stages that carries a code change through build, test, and deploy on a clean, reproducible environment.
Continuous delivery: A posture where every build that passes all automated gates is releasable to production by a deliberate human action, the option to ship is always available; the timing is a human choice.
Continuous deployment: A posture where every build that passes all automated gates is automatically released to production without a human step.
Continuous integration: A practice where every engineer merges to trunk frequently and every merge is automatically verified, keeping the codebase in a known, buildable, tested state.
Content addressing: Identifying an artifact by the cryptographic digest of its contents rather than a mutable name or tag; the digest changes if and only if the contents change.
Declarative configuration: Describing desired state (what the system should look like) rather than imperative steps (how to get there); a reconciler handles convergence.
Desired state: The intended configuration of a system as declared in a source controlled file; a GitOps reconciler continuously converges the live system toward the desired state.
Determinism: The property of a build or pipeline step where identical inputs always produce identical outputs; a prerequisite for reproducibility and meaningful artifact comparison.
Digest: The cryptographic hash (e.g., SHA 256) of an artifact's contents; used to uniquely and immutably identify the artifact.
Drift: Divergence between the desired state declared in configuration and the actual state of a running system.
Flaky step: A pipeline step that passes on some runs and fails on others with identical inputs; a trust eroder that causes engineers to dismiss legitimate failures.
Gate: A checkpoint in the pipeline that blocks further progress unless a condition is met; gates may be automated (pass/fail based on a tool's exit code) or manual (require a human approval action).
Gate and approval policy: A written, tool enforced document stating which automated checks must pass before each promotion and which humans may authorize manual approval gates.
GitOps: A delivery posture where the desired state of deployed infrastructure and applications is declared in a Git repository, and a reconciler continuously converges the live system to match.
Golden path: The well maintained, opinionated, self service route through an organization's tooling that makes the safe, fast default easy for teams to adopt.
Hermetic build: A build that runs with fully controlled inputs and no outbound network access; all dependencies are pre fetched and pinned, eliminating external variability.
Immutability: The property of an artifact or artifact tag that once written under a given identifier, it cannot be overwritten; guarantees that what you tested is provably what you deploy.
Least privilege: The security principle that a pipeline identity, service account, or human role is granted the minimum access needed for its specific task, no more.
Pipeline as code: The practice of expressing a CI/CD pipeline as a version controlled file that lives alongside the application code; makes pipelines reviewable, diffable, testable, and branch aware.
Pipeline credential: An identity (service account, OIDC token, API key) granted to a pipeline run to authenticate against external services; should follow least privilege per environment.
Pipeline template: A reusable, parameterizable pipeline definition maintained by a platform team that encodes organizational standards teams adopt rather than reinvent.
Pinned dependency: A dependency locked to an exact version (or digest) rather than a floating range; eliminates the class of failures where behavior changes because a transitive dependency updated.
Provenance: A record of the origin and production process of an artifact, which commit, which toolchain, which pipeline run, used to reason about supply chain integrity.
Pull based reconciliation: A GitOps pattern where the reconciler (running inside the cluster or environment) reads desired state from Git and converges the live system; the pipeline does not push changes directly.
Push based deploy: A deploy pattern where the pipeline directly writes the new state to the target environment rather than declaring desired state and waiting for a reconciler.
Quality gate: An automated gate enforced by a measurable threshold, test coverage percentage, static analysis findings count, known CVE severity, that must be satisfied before promotion.
Reconciler: A continuously running process in a GitOps system that reads declared desired state from a Git repository and applies changes to the live environment to converge toward it.
Reproducibility: The property of a build where any party can independently reproduce the identical output artifact from the same declared inputs; requires determinism, hermeticity, and pinning.
Rollback: Reverting a system to a previously known good state, either by redeploying an earlier artifact (push based) or by reverting a commit in the config repository (GitOps).
Secret: A credential, token, key, or other value that must not appear in plaintext in version control, pipeline logs, or any unprotected storage.
Secret injection: The pattern of fetching a secret from an approved store at pipeline runtime and making it available to the step that needs it, never storing it in the pipeline definition.
Secret store: A dedicated, access controlled system for storing and auditing access to secrets; provides runtime injection, access logging, and rotation support.
Supply chain integrity: The property that every artifact in the delivery path can be traced to its declared source and verified to have been produced by an uncompromised process.
Trust eroder: Any recurring pipeline behavior, false positives, flaky steps, gates that are routinely bypassed, that trains engineers to distrust the pipeline's verdicts.
Verify the docs: The discipline of confirming operational assumptions against current documentation for each tool rather than relying on remembered defaults or behaviors that may have changed.

Going deeper.

Read:
The supply chain security depth started in rung 9 continues into SLSA (Supply chain Levels for Software Artifacts), a framework that defines increasingly stringent requirements for provenance, hermeticity, and isolation. The SLSA specification (slsa.dev) is the primary reference; read it for the specific technical requirements at each level rather than relying on summaries.
For GitOps reconciler mechanics and the nuances of push vs pull, the OpenGitOps principles document is the foundation. For a specific reconciler, verify current documentation, the operational model, supported resource types, and health check mechanisms shift meaningfully across major versions.
For secrets management, your cloud provider's documentation on workload identity and OIDC federation is the starting point. The specific token lifetimes, audience claims, and federation configuration are details that must be verified, not remembered.

Practice:
Take a real pipeline in your organization and apply the diagnostic sequence from this lesson: measure where wall clock time goes, categorize flaky failures by root cause, identify what trust eroding events have occurred in the last quarter. Produce a written diagnosis and cure. Implement one fix at a time and measure its effect before the next.
Write a gate and approval policy for a real service. Have the engineers who own the service review it for accuracy. Identify which requirements are enforced by tooling today and which exist only as documentation. Close each gap.
Build a minimal pipeline template that enforces one non negotiable (secrets injection, or provenance attestation) and exposes one extension point. Have a second team attempt to adopt it without your assistance and observe where they get stuck.

Bridge to capstone synthesis:
Rung 10 is the integration point. Every previous rung is a component of what the architect assembles: the conveyor belt (rung 1), the staged gates (rung 2), pipeline as code (rung 3), build once promote many (rung 4), caching and versioning (rung 5), secrets and deliberate gates (rung 6), the posture distinctions (rung 7), environment promotion and GitOps (rung 8), reproducibility and provenance (rung 9). The architect does not invent new primitives, the architect assembles these primitives into a coherent, documented, maintained system that a new team can walk into and use well on day one.

The capstone question to hold: given your current organization's size, culture, and risk profile, what is the minimum platform you could build that would raise the floor for every team without becoming a ceiling for any of them? Start smaller than you think. A two page policy, a one file template, and a registry with immutability enabled is already more than most organizations have. Ship the platform the way you ship software: incrementally, measurably, with a feedback loop.


Part 15. Debug.

CI/CD Pipelines: Debugging at Staff Level.
When the conveyor belt lies, a taxonomy of how pipelines fail, the first fifteen minutes triage order, how to bisect the search space, the classic nightmare bugs, the false trails that eat afternoons, and when a staff engineer stops root causing and stabilizes instead.

Debugging a pipeline is not like debugging a program. A program fails because of its code; a pipeline fails because of its code, its inputs, its cache, its secrets, the machine it ran on, the clock, the network it touched, or the environment it deployed into, any of which can differ between a run that passed and a run that didn't while the source stays identical. That extra dimension is the whole difficulty. This playbook assumes the vocabulary of the concepts ladder, artifact, build once promote many, cache as scratch, gates, promotion, GitOps drift, hermeticity, provenance, trust eroders, and the instruments on the tools page. The staff skill is not knowing more commands; it is knowing where to look first and why that order, and knowing when to stop looking and stabilize.

How this layer fails.

The characteristic failure modes of a pipeline are specific, and naming them is half the battle:
Input drift, not code drift. The same commit passed yesterday and fails today because an input moved: a dependency floated to a new version, a base image changed under a mutable tag, a toolchain auto updated, an external endpoint the build reaches now answers differently. The code is innocent; the world moved.
Cache corruption and staleness. A poisoned or stale cache feeds bad inputs into a build, making a broken build look fine or a fine build look broken, and because the cause is invisible in the source, it burns hours.
Build once promote many violations. Somewhere the pipeline rebuilds instead of promoting, so production runs an artifact that was never tested. The symptom appears in production; the cause is a rebuild three environments back.
Environment/config divergence at the seam. The artifact is identical across environments (good), but the config injected at deploy time differs, a URL, a scaling parameter, a feature target, and the artifact behaves differently because its environment does. "Works in staging, breaks in prod" with a byte identical artifact is almost always this.
Secret and permission failures. A missing, unmasked, mis scoped, or fork exposed credential, the deploy that fails only because a token lacked one permission, or the leak that only shows up when an untrusted pull request runs.
Gate gaps and gate theater. A broken change reaches production because no gate guarded that failure class, a gate passed for reasons unrelated to correctness, or a "required" human approval is rubber stamped in two seconds.
Nondeterminism and flakiness. A step that fails one run in twenty for reasons unrelated to the change, training everyone to "just re run it", which quietly destroys the meaning of green.
Reconciler / drift failures (GitOps). Live state diverges from the declared state, a rollout is stuck mid converge, or someone changed the environment by hand and the repo no longer describes reality.
Provenance gaps. An artifact of unknown or unverifiable origin advances toward production because nothing checked that it was built by your pipeline from your source.

Notice how many of these are invisible in the diff. That is the defining trait of this layer: the failure surfaces far from its cause, and the cause is often not in the code at all.

The triage sequence, the first fifteen minutes.

Order matters because it cuts the biggest branches of the search tree first. Work it top to bottom and stop when a step localizes the fault:
Read the verdict, then read the first divergence, not the last explosion. Open the run log and find where the run first departed from expectation, not where it finally crashed. Failures are seeded early and surface late; the type error in step nine was seeded by the wrong dependency in step two. Why first: it reframes the whole search from "the crash" to "the seed," and the seed is what you actually fix.
Ask: did the code change, or did only the world? Compare against the last green run. If this same commit passed before and fails now, you are almost certainly chasing input drift or a stale cache, not a code bug, a completely different investigation. Why second: it forks the entire search into "your change" versus "the environment," and getting this fork wrong wastes the most time of any mistake here.
If the world changed, force a cold, cache disabled run. This is the fastest way to convict or exonerate the cache. If cold behaves differently from cached, the cache was lying and you fix the key, not the symptom. Why third: the cache is the highest probability source invisible cause, and cold vs cached is a cheap, decisive test.
Locate the failure on the belt: build, test, or deploy? A build failure, a test failure, and a deploy failure are three different worlds. Build becomes inputs/toolchain/cache. Test becomes the change or a flake. Deploy becomes config, secrets, environment, reconciler. Why fourth: the stage instantly narrows which instruments are even relevant.
If it's a deploy/prod symptom, verify build once held before anything else. Walk digest becomes version becomes commit and confirm the digest running in the broken environment is byte identical to what was tested. A matching tag over a differing digest means a silent rebuild, the real bug, and you can stop looking at the code entirely. Why fifth: it's the single highest leverage check for the most dangerous class of pipeline bug, and it's a fast lookup if you instrumented for it.
Then split the artifact from its environment. If the artifact is provably identical across a working and a broken environment, the fault is in the injected config or the environment itself, not the code. Why last in triage: by here you've ruled out code, cache, and rebuild, so the remaining suspect is the seam between the artifact and where it runs.

The spine of this order: cheapest, highest probability, search space halving checks first. You spend the first fifteen minutes deciding which world the bug lives in, your code, the inputs, the cache, the artifact chain, or the environment, before you spend an hour inside any one of them.

Localizing the fault.

The core question is always: how do I cut the search space in half here? The bisections specific to this domain:
Bisect across time (last green). Find the last green run of a broken pipeline and the first red one. Everything that changed between them, commits and inputs, is your suspect set. If only inputs changed, the code is exonerated in one cut.
Bisect across the belt. Build vs test vs deploy is a three way cut. Establish which stage owns the failure before diving into any stage's internals; you'd be amazed how often people debug the test stage for a problem the build stage created.
Bisect the artifact from the environment. Deploy the known good artifact to the broken environment, or the suspect artifact to a known good environment. If the artifact carries the failure, it's the build; if the failure stays with the environment, it's config or infrastructure. This single swap collapses "is it the thing or the place?" in one move.
Bisect cache from source. Cold run vs cached run. If they diverge, the cache is in your suspect set and the source is (partly) exonerated.
Bisect declared from live (GitOps). Diff what the repo declares against what the reconciler reports live. A gap means out of band drift; convergence but wrong means the declaration or artifact is at fault. One diff separates two entirely different investigations.
Bisect scope on secrets/permissions. When a deploy fails on access, widen one permission at a time (in a safe context) or compare against a working path's scope. The one permission that unblocks it names the exact gap, then you scope back to least privilege deliberately, rather than leaving it wide.

The meta move: whenever you can construct an A/B where one variable differs, same commit / different day, same artifact / different environment, cold / cached, declared / live, you have a bisection, and each one halves the space.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:
The stale cache heisenbug. A build passes or fails for reasons nowhere in the source, and it changes behavior when you look because looking often means a fresh run with a different cache state. Corner it: force cold, cache disabled runs to get a stable ground truth, then reintroduce the cache and watch behavior flip. The fix is never "clear the cache" (that's a recurring manual chore that admits defeat), it's repairing the cache key so it invalidates on the input it failed to guard. You've fixed it when a cold and a warm run of the same commit are provably identical.
The silent rebuild. Staging passed, production is broken, and the code is the same, because production ran a rebuilt artifact, not the promoted one, and even a floated dependency or a clock dependent build step made it subtly different from what was tested. Corner it: compare digests, not version tags. Identical tag, different digest is the smoking gun. The fix is structural, enforce build once promote many so every environment pulls the same digest, and the tell you've succeeded is that "what's in prod?" and "what did we test?" resolve to the same content addressed thing.
The clock/timezone/ordering bug in the build. A build or test that depends on wall clock time, date, timezone, or filesystem ordering passes for months and fails at a boundary, midnight UTC, a DST shift, a leap day, a differently ordered directory listing on a new runner. Corner it: suspect anything time or order dependent whenever a failure correlates with when or where it ran rather than what changed. The staff move is to make the build hermetic to these, control the clock and ordering as inputs, so the same commit yields the same artifact regardless of when the belt runs it.
The flaky gate. A step fails one run in twenty for reasons unrelated to the change, so the whole org learns to "just re run it", and now green means nothing, because a real failure hides indistinguishably among the noise. Corner it: measure the flake rate to make it undeniable, then treat the flake as a bug in the pipeline, not an annoyance to retry around. Quarantine the flaky check off the release gating path while you root cause it, because a flaky step that gates releases is actively training everyone to ignore red. You've won when re running to get green is no longer a reflex anyone has.
The fork exposed secret. Everything works until a pull request from an untrusted fork runs pipeline code that can read a secret it should never have seen, a prod only, attacker triggered leak that normal runs never reveal. Corner it: reason about the untrusted input path explicitly, not the happy path. Assume any workflow reachable by an outside contributor can execute arbitrary code, and verify that secrets are scoped and gated so untrusted runs simply cannot reach them. The fix is architectural (which contexts get which secrets), not a patch to one job.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The test stage is failing, so the tests are wrong." Often the test stage is faithfully reporting that the build handed it a bad artifact. The red is in the test stage; the cause is upstream. Verify what the test stage consumed before you touch a test.
"It fails only in CI, so CI is broken / flaky." Frequently CI is right and your laptop is the liar, CI runs in a clean environment with none of your local leftovers, which is exactly why it's trustworthy. "Works on my machine" and "the pipeline is green" are genuinely different claims; when they disagree, suspect your machine first.
"Same code, new failure, must be a subtle code bug." This is the trap that wastes the most time. Same commit failing anew almost always means an input moved, not that the code hid a bug for months. Check inputs and cache before you re read the diff for the tenth time.
"Clearing the cache fixed it, so it's fixed." Clearing the cache treated a symptom and hid the real defect: a cache key that fails to invalidate on an input that matters. It will come back. The trail ends at "fixed" but the bug is still loaded.
"Prod is broken but staging was green, so a gate failed." Sometimes the gates did their job on the tested artifact and the problem is that prod ran a different (rebuilt) artifact, or the same artifact against different config. Verify the digest and the injected config before blaming the gate.
"The reconciler deployed something bad, so GitOps is the problem." GitOps faithfully rolled out exactly what the repo declared. The reconciler isn't the bug; the declaration (or the artifact it named) is. Blaming the mechanism hides the bad merge that caused it.

The unifying lesson: in this domain the symptom's location is a notoriously unreliable guide to the cause's location, because failures propagate down the belt and across the artifact to environment seam. Distrust "it's failing here, so the bug is here."

When to stop debugging.

A staff engineer knows that root causing and stabilizing are different jobs, and that during an active incident, stabilizing wins. You stop root causing and stabilize when:
A bad change is live and users are affected. The clock is running against users, not against your curiosity. Roll back first, and because you built the pipeline for this, rollback is cheap: revert to the last good digest (build once promote many means the previous artifact still exists, immutable and ready), or in a GitOps shop revert the declaration and let the reconciler converge back. Root cause after the bleeding stops.
The failure is intermittent and blocking everyone. A flaky gate jamming the whole team's ability to ship is an emergency of its own. Quarantine the flaky check off the release path now to unblock delivery, and root cause it as a tracked bug afterward, a flaky step that gates releases is doing active harm every hour it stays there.
You've spent your triage budget without localizing. If the first fifteen minutes didn't fork the search into a world, and the situation is user facing, mitigate (roll back, or route around the broken stage) rather than pressing on under pressure where you'll make mistakes.

Preserve evidence while you stabilize, this is the part amateurs skip and regret. Before you roll back or clear anything: capture the failing run's logs, record the exact digest and commit that was live, snapshot the cache state and its keys if a cache is implicated, and note the reconciler's reported state and any drift. Rolling back a GitOps declaration or clearing a poisoned cache can destroy the very state that explains the failure, so you copy it out first. The discipline is: stabilize the system for users, but freeze a forensic snapshot so the post incident root cause has something real to work from. A rollback that leaves no evidence buys you tonight's sleep and costs you next week's recurrence.

The staff judgment underneath all of this: your job is not to understand the failure as fast as possible, it's to make shipping boring again as fast as possible, and understanding is what you do once the belt is safe. Mitigate first, preserve evidence, root cause second.

See also.
Tools: the instrument panel, which instrument answers which question, and each one's blind spot.
Concepts ladder, the ten rungs this playbook stands on.
Lessons most relevant to debugging: L04: the artifact, build once, promote many L05: versioning, caching, and a fast pipeline L09: reproducible, trustworthy pipelines
Sibling guides: Incident response Release management SRE reliability engineering


Part 16. Tools.

CI/CD Pipelines: Tools.
The staff engineer's instrument panel for the conveyor belt between a commit and a user, what each instrument tells you, the one power move for each, and the blind spot it will never cover.

A pipeline is a machine, and like any machine it has a dashboard. The difference between an engineer who guesses at why the belt stopped and one who reads it is almost entirely about knowing which instrument answers which question, and, just as important, knowing what each instrument is structurally incapable of telling you. This page is that instrument panel. It assumes you already hold the concepts from the concepts ladder: the pipeline as a conveyor belt, build once promote many, the artifact as the durable deliverable, the cache as disposable scratch space, gates, promotion, GitOps reconciliation, and the difference between "it ran" and "green means something." The tools here are the instruments you use to see those concepts operating in a live system.

The toolbox at a glance.

Core tools, deeply.

The pipeline run log.

What it is. The step by step transcript of a single run in a fresh, controlled environment that is not your laptop, the primary source of truth for what the belt did.

How a staff engineer actually uses it. The tutorial reflex is to scroll to the bottom and read the red error. The staff reflex is to read the log as a timeline of claims: which step first diverged from expectation, not which step finally exploded. A failure surfaces late but is usually seeded early, a dependency resolved to an unexpected version in step two, and the type error in step nine is just the smoke. You also read the log for what didn't happen: a stage that was skipped, a cache that was restored when you expected a cold build, a matrix leg that silently didn't run. You treat "the same commit passed yesterday and fails today with no code change" as a loud signal that an input changed, because in a properly reproducible pipeline it cannot fail for source invisible reasons, so the log is telling you the pipeline isn't as hermetic as you believed.

One power move. Re run the exact same commit on a clean run and diff the two logs line by line. If a rebuild of identical source produces a different log, you have just isolated a source of nondeterminism, a floated dependency, a clock dependent step, an uncontrolled network fetch, without touching a line of code.

Blind spot. The log tells you what this run did; it cannot tell you whether the result is repeatable. A green log is a single observation, not a guarantee. It also cannot see inside a masked secret or reconstruct an input the run pulled from the outside world and didn't record.

The DAG / stage graph view.

What it is. The visual shape of the pipeline, stages as nodes, dependencies as edges, showing what runs in parallel, what gates what, and how long each leg took.

How a staff engineer actually uses it. You use it to find the critical path: the longest dependency chain of stages, which is the only thing that sets wall clock time. Engineers waste days optimizing a stage that runs in parallel with something slower and saves zero real minutes. The graph shows you the one chain worth attacking. You also read it for ordering smells, an expensive end to end suite gated before a thirty second lint, so the cheap common failure waits behind the slow rare one, violating "fail fast, fail cheap." And you read it for accidental serialization: two independent jobs chained for no reason, collapsing your fan out.

One power move. Overlay per stage duration on the graph and ask of the single longest edge on the critical path: "can this split, parallelize, or move off the path entirely?" Every minute cut there is a minute cut everywhere; a minute cut anywhere else is theater.

Blind spot. The graph shows structure and timing, not correctness. A beautifully parallel, fast pipeline can be shipping the wrong artifact. It also can't tell you whether a stage is fast because it's efficient or fast because a stale cache let it skip real work.

The artifact registry.

What it is. The durable store of the pipeline's central outputs, container images, versioned packages, bundles, each ideally content addressed by a digest and immutable once published.

How a staff engineer actually uses it. The registry is your ground truth for what exists and what is running where. When someone asks "what's in production?" you don't guess from a deploy log, you read the digest the environment is actually pulling and match it to a registry entry. This is how you verify build once promote many actually held: staging and production should reference the byte identical artifact (same digest), not two builds of the same version. A version tag that points at a different digest in two environments is a build once violation caught red handed. You lean on immutability: an artifact must never be modified after creation, so if a digest changed under a tag, someone re pushed and broke the chain of evidence.

One power move. Compare the digest (not the version tag) running in staging against the one in production. If they differ while the tag matches, you've found a silent rebuild, the exact gap that lets "we tested it in staging" become a lie, before it burns you in an incident.

Blind spot. The registry proves an artifact exists and is identical across places; it says nothing about whether the artifact is correct or trustworthy in origin. A registry will happily store a perfectly immutable, perfectly promoted, thoroughly broken build.

The version / commit trace.

What it is. The deterministic link from a running artifact back to the exact commit that produced it.

How a staff engineer actually uses it. This is the spine of every "what code is this?" investigation and the precondition for promotion and rollback. When production misbehaves, the first fact you want is the commit behind the deployed digest, because that turns a vague "prod is broken" into "prod is running exactly this diff." You insist that versions be derived deterministically from source so the trace can never be ambiguous, a version that isn't tied to a commit is a dead end at the worst possible moment.

One power move. From a live incident, walk digest becomes version becomes commit becomes the diff, and get the precise change set deployed in one hop. If that walk is broken anywhere, you've found a traceability gap to fix before the next incident, when you'll have no time to fix it.

Blind spot. The trace tells you which code shipped, not whether that code or its build was the cause. Correlation with a deploy is a lead, not a verdict.

The cache inspector.

What it is. The view into what the pipeline reused rather than recomputed, cache hits and misses, the keys used, and the age of what was restored.

How a staff engineer actually uses it. You treat the cache as exactly what the ladder calls it: a best effort, disposable shortcut, never a source of truth. So when a build passes that should have failed, or fails that should have passed, the cache is an early suspect, because a poisoned or stale cache is one of CI's nastiest failure modes precisely because it makes a broken build look fine. You read the cache key: a key that doesn't incorporate the inputs it's supposed to guard (a lockfile, a toolchain version) will serve yesterday's dependencies into today's build and hide the break. You never confuse the cache with the artifact, the artifact is the durable deliverable; the cache is scratch you could delete this instant and regenerate.

One power move. When you suspect the cache is lying, force a cold run with the cache disabled and compare. If the cold build behaves differently, the cache was masking reality, and now you fix the key so it invalidates on the input that changed, rather than papering over it by clearing the cache by hand forever.

Blind spot. The inspector shows hits, keys, and ages; it cannot tell you whether a hit was semantically safe. A cache can be a legitimate hit by its key and still be wrong because the key omitted an input that mattered.

The secret store + its audit log.

What it is. The runtime source of credentials injected into the pipeline, plus the record of what was accessed by whom.

How a staff engineer actually uses it. Your governing assumption is that the pipeline is one of the most privileged actors in the system, it can read source, push artifacts, and deploy to production, so a pipeline credential is often more powerful than any single engineer's. You use the store to enforce that secrets are injected at run time, never committed and never baked into the immutable artifact (where they'd ship everywhere and persist forever). You use the audit log to answer "how did this get deployed?" and to hunt least privilege violations, a token scoped to everything when it needs to push to one registry. You know the predictable leak paths, echoed into a log, swept into a cache, or exposed to an untrusted fork's pull request run that can execute arbitrary code, and you verify masking and scoping against exactly those.

One power move. Grep your own build logs and cache contents for the shape of your secrets (prefixes, known formats) as a standing check. Finding a secret there means masking failed and the credential must be rotated now, better you find it than an attacker.

Blind spot. The store enforces where credentials live and who may fetch them; it cannot see what a secret does after injection. Once a value is in the process, the store's visibility ends, a step that mishandles it is invisible to the store itself.

The gate / approval record.

What it is. The log of what had to clear for a change to proceed, automated quality gates (tests, coverage, scans) and manual approval gates (a human signing off on a protected deploy).

How a staff engineer actually uses it. After anything bad reaches production, this is the record that answers "how did it get through?" You read it to distinguish the gate didn't exist, the gate existed and passed wrongly (a check that passes for reasons unrelated to correctness), and the gate was bypassed. You use it in design to place gates deliberately: cheap automated gates early, a human approval only where blast radius justifies the friction. The record is also where you catch approval theater, a required human sign off that everyone rubber stamps in two seconds, which is a manual gate in name only.

One power move. For your riskiest deploy path, trace one real change through its gate record end to end. If any "required" gate can be skipped, self approved, or passes without actually exercising the risk it names, you've found a gate that provides false comfort, the most dangerous kind, because people trust it.

Blind spot. The record shows what passed and who approved; it cannot tell you whether the gates were the right gates. A pipeline can clear every gate it has and still ship a class of failure no gate was designed to catch.

The GitOps repo + reconciler status.

What it is. In a pull based system, the Git repository declaring each environment's desired state (which artifact version, which config) and the reconciler that continuously converges live state toward it.

How a staff engineer actually uses it. You treat the repo as the single source of truth for what should be running, so your first question about any environment is "what does the repo declare?" not "what did someone do to the cluster?" A deploy is a merge (change the declared version, the reconciler rolls it out); a rollback is a revert; and drift, someone changing the live environment by hand, is exactly what the reconciler is built to detect and correct. You read reconciler status to answer "is live actually converged to declared, or is it stuck / drifting / mid rollout?", a question the live system alone can't answer because it doesn't know what it's supposed to be.

One power move. When production looks wrong, diff declared (repo) against live (reconciler reported) state. Convergence but still wrong points you at the declaration or the artifact; a drift gap points you at an out of band change, two very different investigations, separated in one glance.

Blind spot. The reconciler guarantees live matches the declaration; it has no opinion on whether the declaration is correct. Declare a broken version and GitOps will faithfully, auditable, and promptly roll the breakage out everywhere.

The provenance / attestation record.

What it is. The signed record of where an artifact came from and what produced it, enough to verify it was built by your pipeline, from your source, and hasn't been tampered with since.

How a staff engineer actually uses it. You use provenance to close the gap a supply chain attack drives through: an unsigned artifact of unknown origin is a liability. Before trusting an artifact for a protected deploy, you verify its attestation chains back to your pipeline and your commit. This is the difference between "this image has the right tag" (trivially forgeable) and "this image is cryptographically attested to have been built by our pipeline from this commit" (much harder to fake).

One power move. Make a missing or unverifiable attestation a hard gate on the protected deploy path, so an artifact of unknown provenance physically cannot advance, you've turned trust from a hope into a precondition.

Blind spot. Provenance proves origin and integrity, not quality or safety. A perfectly signed, perfectly attested artifact can still be functionally broken or even maliciously authored upstream of the signature.

Choosing under pressure.

Which instrument you reach for first depends on the situation. The most common ones in this domain:
"The pipeline is red and I don't know why." Start at the run log, read it as a timeline to find the first divergence, not the last explosion. If the same commit passed before with no code change, jump straight to the cache inspector and a cold re run, you're chasing an input that changed, not a code bug.
"The pipeline is green but production is broken." Do not trust the green. Go to the version/commit trace to learn exactly what shipped, then the artifact registry to confirm the digest in production matches what was tested. A tag that matches but a digest that differs means a silent rebuild broke build once promote many. Then check the gate record for a check that passed without exercising the real risk.
"The pipeline is too slow and people are routing around it." Go to the DAG / stage graph, find the critical path, and attack its single longest edge. Ignore everything off the critical path no matter how slow it looks, it isn't costing wall clock time.
"Something deployed and we don't know how / a credential may have leaked." Start at the secret store audit log and the gate/approval record together: what credential acted, scoped how, and what gate did (or didn't) stand in the way. In a GitOps shop, add the reconciler diff to separate an authorized merge from out of band drift.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Every instrument above is far more valuable configured before you need it, because mid incident you have neither the time nor the calm to instrument. Set these up while things are quiet:
Deterministic, commit derived versioning on every artifact, day one. If you can't walk digest becomes commit before an incident, you'll be reverse engineering it during one. This is the cheapest high leverage thing you will ever configure.
Digest level recording of what's deployed where. Don't rely on version tags; capture the actual digest each environment pulls, so "is staging byte identical to prod?" is a lookup, not an archaeology project.
Cache keys that already incorporate their guarding inputs (lockfiles, toolchain versions). A key designed correctly up front means you never spend an incident discovering the cache was lying, it simply invalidates when it should.
Secret masking and least privilege scoping verified against the known leak paths (logs, caches, untrusted fork runs) before a real secret flows. Rotate on leak is a fire drill; scope and mask first prevents the fire.
Provenance/attestation emitted at build time, even before you gate on it. You cannot attest an artifact after the fact, if the build didn't sign it, its origin is unprovable forever. Emit now, enforce later.
Reconciler drift alerting in a GitOps shop, so out of band changes page you when they happen, not weeks later when they cause a mystery you can no longer trace to a human action.
A standing "same commit rebuild" check. Periodically rebuild a known commit and diff the artifact. If it ever differs, you've caught nondeterminism before it becomes an inexplicable production discrepancy.

The through line: instrument for the question you'll be desperate to answer at 3 a.m., "what exactly is running, where did it come from, and can I prove it's what we tested?", and make that answer a one command lookup while you still have the luxury of time.

See also.
Debugging at Staff Level, the playbook for when these instruments show you something is wrong.
Concepts ladder, the ten rung route from conveyor belt to organizational platform.
Dictionary, every term used here, defined.
Sibling guides: GitHub Actions Jenkins Release management Secrets management


Part 17. Dictionary.

CI/CD Pipelines, Continuous Integration & Delivery, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.
Approval gate: A deliberate pause in the pipeline that requires a human (or group) to click "approve" before the next stage runs. Approval gates protect high consequence environments, typically production, from automated promotion without human sign off.
Artifact: Any file or package that the build stage produces and later stages consume. An artifact is the concrete output of compilation, packaging, or bundling, a JAR, a Docker image, a ZIP of static assets, that can be stored, versioned, and promoted.
Artifact registry: A versioned storage service that holds built artifacts and makes them addressable by name, version, and digest. Examples include container registries for Docker images and package repositories for language libraries. The registry is the handoff point between the build stage and all downstream stages.
Artifact signing: Attaching a cryptographic signature to an artifact so that any consumer can verify it was produced by a trusted system and has not been tampered with since. Signing is a key building block of supply chain integrity.
Attestation: A signed, machine readable statement about an artifact, for example, "this image was built from commit abc123 by pipeline run 42 on date X." Attestations let downstream systems verify provenance without re running the build.
Approval gate: See Approval gate above (also listed under Gate and Manual approval).
Blast radius: The scope of damage if a bad change reaches production. Techniques like feature flags, canary releases, and staged environment promotion are all ways of constraining blast radius before committing to a full rollout.
Build once, promote many: The principle that a deployable artifact is compiled and packaged exactly once, at the CI stage, and that same immutable artifact is then promoted through every subsequent environment. No rebuilding per environment; the binary you tested is the binary you ship.
Build stage: The pipeline stage responsible for compiling source code, resolving dependencies, and producing a deployable artifact. The build stage is typically the first substantial stage; its output feeds all subsequent stages.
Cache: A saved copy of expensive to reproduce intermediate results, downloaded dependencies, compiled object files, Docker layer tarballs, stored between pipeline runs so they do not need to be regenerated from scratch every time.
Cache invalidation: The process of deciding that a cached result is no longer valid and must be discarded. Correct invalidation is triggered by a change in the cache key; incorrect or missing invalidation is a primary source of subtle pipeline bugs.
Cache key: A string that uniquely identifies the contents of a cache entry. A good cache key is derived from the inputs that would change the cached output, for example, a hash of the dependency lockfile, so the cache is invalidated exactly when needed.
Cache poisoning: A security attack in which a malicious actor injects bad content into a cache so that subsequent pipeline runs use that content as if it were legitimate. Pipelines that accept cache hits from untrusted pull requests are a common attack surface.
CI/CD pipeline: An automated, commit triggered sequence of stages, typically build, test, and deploy, that carries a code change from a developer's push through to a running environment without manual intervention at each step. The pipeline runs on shared infrastructure, not a developer's local machine.
Clean environment: A pipeline execution environment that starts from a known, reproducible state with no leftover files, processes, or state from previous runs. Clean environments prevent "works on my machine" failures caused by local configuration drift.
Commit derived version: A version identifier computed directly from the commit that triggered the build, for example, a short Git SHA or a semantic version tag pointing to that commit. Commit derived versions make it possible to trace any running artifact back to the exact source code that produced it.
Config injection: The practice of supplying environment specific configuration values (URLs, feature flags, resource limits) to an application at deploy time rather than baking them into the artifact. Config injection is what allows one immutable artifact to run correctly in dev, staging, and production.
Content addressing: Identifying an artifact by a cryptographic hash of its contents rather than by a human readable name alone. Content addressed storage guarantees that two artifacts with the same address are byte for byte identical, regardless of when or where they were built.
Continuous delivery: A software development practice in which every build that passes all automated checks is in a releasable state and can be deployed to production with a single manual action (or a small, deliberate trigger). Continuous delivery stops short of automatic production deployment but eliminates all other manual release ceremony.
Continuous deployment: An extension of continuous delivery in which every build that passes all automated checks is automatically deployed to production without any manual step. Continuous deployment demands very high confidence in the automated test suite and a robust rollback mechanism.
Continuous integration (CI): The practice of merging developer changes into a shared mainline branch frequently, at least daily, and verifying each merge with an automated build and test run. CI surfaces integration conflicts early and keeps the mainline in a consistently buildable state.
Controlled inputs: In a hermetic build, the explicit, declared set of dependencies and tools that the build is permitted to access. Controlling inputs makes a build reproducible because there are no hidden external fetches that could return different content on different days.
Coverage threshold: A minimum percentage of code that must be exercised by automated tests for the quality gate to pass. Pipelines enforce coverage thresholds to prevent test free code from silently entering the codebase.
Critical path: The longest sequential chain of steps in a pipeline that determines the minimum possible wall clock time to completion. Reducing the critical path, by parallelizing or eliminating steps on it, is the highest leverage way to speed up a pipeline.
Declarative configuration: A style of describing infrastructure or pipeline behavior by stating the desired end state rather than writing procedural instructions for how to reach it. GitOps tooling uses declarative configuration so that a reconciler can always compare desired state against actual state.
Deploy as merge: The GitOps pattern in which deploying to an environment is equivalent to merging a change into the branch or directory that represents that environment in the Git repository. The act of merging triggers the reconciler, not a direct or equivalent.
Deploy stage: The pipeline stage that takes a verified, promoted artifact and makes it live in a target environment. The deploy stage may involve updating a container orchestrator, running a database migration, or swapping a load balancer target, depending on the deployment strategy.
Dependency scan: An automated check that inspects a project's declared dependencies against a database of known vulnerabilities. A failing dependency scan is a quality gate that prevents shipping code with publicly known security holes.
Desired state: In a GitOps system, the description of what the running environment should look like, as declared in a Git repository. The reconciler's job is to make actual state match desired state.
Determinism: The property of a build or pipeline step that always produces the same output given the same inputs, regardless of when or where it runs. Determinism is a prerequisite for reproducibility and for trusting that a green build is meaningful.
Dev environment: The earliest, least protected deployment environment, used by developers and CI to verify that a change works at all before it moves downstream. Dev environments typically use lightweight or mocked external dependencies and have the loosest change gate policies.
Digest: A cryptographic hash (typically SHA 256) that uniquely and verifiably identifies the contents of an artifact. Referencing an artifact by digest rather than by tag guarantees you get exactly the bytes you expect, even if someone has pushed a new version under the same tag.
Drift: Any difference between the desired state declared in Git and the actual state of a running environment. Drift accumulates when manual changes are made directly to infrastructure rather than through the Git controlled pipeline.
Drift detection: Automated comparison of actual environment state against the desired state declared in Git, producing an alert or automated correction when the two diverge. Drift detection is what makes a GitOps system self healing.
Environment: A distinct, isolated deployment target with its own infrastructure, configuration, and access controls. Common environments in a promotion sequence are dev, staging, and production; each environment may run the same artifact with different config.
Environment promotion: The act of taking an artifact that has passed all checks in one environment and deploying it to the next environment in the sequence. Promotion moves the artifact forward through the trust hierarchy without rebuilding it.
Environment specific config: Configuration values that differ between environments, database connection strings, feature flag settings, API endpoints, injected at deploy time rather than compiled into the artifact. Keeping config external to the artifact is what makes build once promote many practical.
Exit code: A number returned by a process to its caller when it finishes. A zero exit code conventionally means success; any non zero value signals failure. CI runners use exit codes to determine whether a step passed or failed and whether to proceed to the next stage.
Fail fast: A pipeline design principle that runs the cheapest, most likely to fail checks first so that a broken change is caught as early as possible, minimizing wasted compute and developer wait time. A linting failure that is caught in thirty seconds is far cheaper than one discovered after a twenty minute build.
Fan out: Splitting a pipeline into multiple parallel jobs that run simultaneously rather than sequentially. Fan out is the primary technique for reducing wall clock time when the work can be divided into independent units.
Flaky step: A pipeline step that sometimes passes and sometimes fails on identical inputs, not because of a code defect but because of timing issues, external service dependencies, or non deterministic test behavior. Flaky steps erode trust in the pipeline because a red build no longer reliably signals a real problem.
Fork PR: A pull request submitted from a repository fork rather than a branch of the main repository. Fork PRs are a common attack surface for secret leakage because pipeline runs triggered by forks may have access to repository secrets they should not see.
Gate: A checkpoint between pipeline stages that must be passed before execution continues. Gates can be automated (quality gates that check test results or scan outputs) or manual (approval gates that require a human decision).
GitOps: A deployment and operations model in which all desired system state is declared in a Git repository and a reconciler continuously ensures the live environment matches that declaration. Git becomes the single source of truth for both application code and infrastructure config.
Golden path: An opinionated, supported, well maintained route for building and deploying software within an organization. A golden path CI/CD platform provides pipeline templates, a shared artifact registry, and pre configured gates so that teams do not have to reinvent infrastructure from scratch.
Green build: A pipeline run in which every stage and step exited with a zero exit code, meaning the code compiled, all tests passed, all quality gates cleared, and the artifact was produced successfully. A green build is the signal that a change is safe to promote.
Hermetic build: A build that is fully isolated from the network and the ambient environment after its declared inputs are fetched, ensuring that only controlled, pinned inputs can influence the output. Hermetic builds are the gold standard for reproducibility.
Immutability: The property of an artifact that, once built and stored, cannot be changed. Immutable artifacts ensure that what you tested is exactly what you deploy; a new version requires a new build and a new address.
Job: In most CI/CD platforms, a job is a collection of steps that run together on a single runner instance, sharing a workspace and environment. Jobs within a pipeline can run sequentially or in parallel; jobs that run in parallel constitute a fan out.
Least privilege: The security principle that a pipeline credential, service account, or secret should have the minimum permissions necessary to perform its specific task and nothing more. Applying least privilege limits the blast radius of a compromised credential.
Lockfile: A file generated by a package manager (such as, Pipfile.lock, or Cargo.lock) that records the exact resolved versions of every dependency, including transitive ones. Committing the lockfile to version control is the primary mechanism for pinning dependencies.
Manual approval: A human decision required before a pipeline stage (typically a production deploy) is allowed to proceed. Manual approval is implemented as an approval gate and provides a deliberate human checkpoint that automated tests cannot replace.
Nondeterminism: The property of a build or test that can produce different outputs from the same inputs. Common sources include timestamps baked into binaries, randomly ordered test execution, and calls to external services that return different data over time. Nondeterminism makes reproducibility impossible.
Parallelization: Running multiple independent pipeline steps or jobs at the same time rather than one after another. Parallelization reduces wall clock time without reducing the total work done.
Pinned dependency: A dependency whose exact version is locked, either in a lockfile or by a digest reference, so the build always resolves to the same code regardless of when it runs. Pinning is the foundational technique for making builds reproducible.
Pinning: The general practice of specifying exact, immutable references for all inputs to a build, dependency versions, base image digests, tool versions, rather than floating ranges. Pinning is what converts "it works today" into "it works deterministically."
Pipeline as code: The practice of defining a CI/CD pipeline in a version controlled file that lives alongside the application code. Pipeline as code makes the pipeline reviewable, diffable, branchable, and revertible through the same workflows used for application changes.
Pipeline credential: A secret or token issued to the pipeline runner that allows it to interact with external systems, pushing to a registry, deploying to a cloud environment, reading from a secret store. Pipeline credentials should be scoped to least privilege and rotated regularly.
Pipeline template: A reusable, organization approved scaffold for a CI/CD pipeline that encodes standard stages, gates, and policies. Teams instantiate a template rather than writing a pipeline from scratch, which enforces consistency and reduces the chance of misconfiguration.
Production environment: The live environment that serves real users or processes real business data. Production is the final and highest trust environment in the promotion sequence; it typically requires manual approval gates and has the strictest change controls.
Promotion: Moving an artifact from one environment to the next in the deployment sequence. Promotion does not involve rebuilding; it involves deploying the same artifact with the configuration appropriate to the destination environment.
Provenance: A verifiable record of where an artifact came from, which source commit, which pipeline run, which build system, and under what conditions. Provenance is the evidence chain that lets you trust a built artifact.
Pull based reconciliation: The GitOps deployment model in which a reconciler running inside the target environment periodically pulls desired state from Git and applies any necessary changes, rather than a pipeline pushing changes from outside. Pull based reconciliation is more secure because the cluster does not need inbound network access.
Push based deploy: A deployment model in which the CI/CD pipeline directly pushes changes to the target environment by running commands against it. Push based deploys are simpler to set up but require the pipeline to hold credentials for the target environment.
Quality gate: An automated checkpoint that measures a specific property of the code or artifact, test pass rate, coverage percentage, vulnerability count, static analysis score, and fails the build if the measurement falls below an acceptable threshold.
Red build: A pipeline run in which at least one stage or step failed. A red build is a signal that the change broke something; the pipeline stops (or should stop) advancing the artifact until the failure is resolved.
Reconciler: A process that continuously compares the desired state declared in Git against the actual state of a running environment and applies changes to close any gap. Argo CD and Flux are common GitOps reconcilers for Kubernetes environments.
Reconciliation: The act of a reconciler detecting drift between desired and actual state and converging the two. Reconciliation is continuous and automated in a GitOps system, meaning the environment self heals when manual changes cause drift.
Red build: See above.
Releasable build: A build that has passed all automated checks and is technically ready to be deployed to production, even if no one has decided to deploy it yet. Continuous delivery requires that every merge to the mainline produce a releasable build.
Reproducibility: The ability to run a build again with the same inputs and get a byte for byte (or functionally identical) output. Reproducibility requires determinism, pinning, and controlled inputs; it is what allows a green build to be meaningful evidence rather than a lucky coincidence.
Restore keys: Fallback cache keys used when an exact cache key match is not found. Restore keys allow a pipeline to partially reuse an older cache rather than starting cold, accepting that some cached content may be stale.
Rollback: Reverting a production environment to a previously known good state after a bad deployment. In a build once promote many system, rollback typically means redeploying the previous artifact rather than reverting code and rebuilding.
Rollback as revert: The GitOps pattern in which rolling back a deployment is equivalent to reverting the Git commit that represented the bad desired state. The revert produces a new commit, which the reconciler detects and uses to restore the previous configuration.
Runner: The compute environment, a virtual machine, container, or dedicated agent, that executes a pipeline job. Runners can be hosted by the CI/CD platform (cloud runners) or self hosted on the organization's own infrastructure.
Secret: A sensitive credential, a password, API key, token, or certificate, that an application or pipeline step needs to function but that must never appear in source code, logs, or build output.
Secret injection: Supplying a secret to a pipeline step at runtime, from a secret store, rather than hard coding it in the pipeline definition or in source code. Injection ensures the secret is available when needed without ever being persisted in the repository.
Secret masking: Automatic redaction of secret values from pipeline logs. Most CI/CD platforms mask any string that matches a registered secret, preventing accidental leakage in build output.
Secret store: A dedicated, access controlled system for storing and distributing secrets, for example, HashiCorp Vault, AWS Secrets Manager, or GitHub Actions encrypted secrets. Pipelines request secrets from the store at runtime rather than embedding them in configuration files.
Security scan: A broad category of automated pipeline checks that look for security issues, including dependency vulnerabilities, container image CVEs, secrets accidentally committed to code, and static analysis for common coding flaws.
Short lived branch: A feature or fix branch that exists for a small number of days before being merged to the mainline and deleted. Short lived branches are a core practice of trunk based development; they minimize merge conflicts and keep integration feedback loops tight.
Source of truth: The single authoritative location for a piece of configuration or state. In a GitOps system, Git is the source of truth for desired environment state; any change to the environment must be made through Git, not applied directly.
Stage: A logical grouping of related pipeline steps that represents a phase of work, build, test, or deploy. Stages typically run sequentially; a stage does not start until the previous stage has passed its gate.
Staging environment: An environment that closely mirrors production in configuration and data shape, used to validate a change under realistic conditions before it is approved for production. Staging is the last checkpoint before the final promotion gate.
Stale cache: A cached result that is technically valid (its cache key still matches) but whose contents may no longer reflect current reality, for example, a cached vulnerability scan result from days ago. Stale caches are a source of false confidence in pipeline outputs.
Step: The smallest unit of work in a pipeline, a single command, script, or action that runs inside a job. Steps within a job run sequentially and share the job's working directory and environment variables.
Supply chain integrity: The assurance that every component of a software system, source code, dependencies, build tools, and the built artifact, comes from a trusted source and has not been tampered with. Artifact signing, provenance attestation, and dependency pinning are the main technical controls.
Test stage: The pipeline stage that runs automated checks against the built artifact or source, unit tests, integration tests, end to end tests, linting, coverage measurement, and security scans. The test stage is the primary quality gate before promotion.
Toolchain pinning: Locking the exact versions of the build tools themselves, compilers, container runtimes, package managers, linters, so that a change in tool behavior cannot silently alter build output. Toolchain pinning is often accomplished via a pinned base container image for the runner.
Trigger: The event that causes a pipeline to start, most commonly a push to a branch, a merged pull request, a new tag, or a scheduled cron expression. Triggers define when and for what events the pipeline runs.
Trunk based development: A branching strategy in which all developers integrate their changes directly into a single mainline branch (the "trunk") frequently, typically using short lived feature branches that live for at most a day or two. Trunk based development is a prerequisite for effective continuous integration.
Trust eroder: Any practice, configuration, or failure mode that causes a green build to mean less, flaky tests, skipped quality gates, manually overridden failures, or non hermetic builds that silently consume unpinned inputs. Identifying and eliminating trust eroders is the central work of Rung 9.
Untrusted pull request run: A pipeline run triggered by a pull request from a contributor who does not have write access to the repository. Untrusted runs should be given read only or no access to repository secrets to prevent a malicious PR from exfiltrating credentials.
Version tag: A human readable label applied to a specific artifact version in a registry, for example, v1.4.2 or latest. Unlike a digest, a tag is mutable and can be reassigned to a different artifact; referencing by digest is safer when reproducibility matters.
Verify the docs: The practice of confirming that documentation, runbooks, deployment guides, incident response playbooks, accurately reflects how the pipeline actually works, before a crisis requires them. Out of date docs are a common failure mode discovered only during incidents.
Wall clock time: The elapsed real world time from when a pipeline starts to when it finishes, as measured by a clock on the wall. Reducing wall clock time is the user visible goal of pipeline optimization; it is reduced by parallelization and by shortening the critical path.
