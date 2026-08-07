# CI/CD Pipelines — Continuous Integration & Delivery: The Complete Mini-Course

A CI/CD pipeline is the machine standing between a commit and a user. Its job: take a change someone just made and carry it — automatically, repeatably, safely — through building, verifying, and eventually releasing it, so shipping software is an engineered conveyor belt rather than a manual ceremony. This lesson is about pipeline *design as a discipline*, deliberately above any one tool — GitHub Actions, GitLab CI, Jenkins, or whatever comes next all implement the same underlying pattern.

The organizing insight for the whole course: a pipeline produces a single deployable thing — an **artifact** — once, and everything downstream is about moving that exact artifact toward production with as much speed as you can manage and as much safety as you must keep. By the end you'll be able to: read and design a staged pipeline; keep the pipeline itself in version control; enforce build-once-promote-many; make a pipeline fast without lying about safety; control secrets and gates; say precisely what your org's delivery practice actually is; design environment promotion and GitOps; make green builds trustworthy; and architect CI/CD as a platform for an entire organization.

**How to use this lesson:** Read it top to bottom once for the arc, then treat each level as a place to pause and ask questions out loud — "why does the order matter here," "what would break if I skipped this," "how does this connect to the level before it." The levels are cumulative: rung 4 needs rung 2's stage discipline, rung 7 needs rung 6's gates, rung 9 needs rung 5's fast-but-honest foundation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain what a CI/CD pipeline is: a commit-triggered automated sequence on a clean machine, reporting pass/fail |
| 2 | Beginner | Describe the build→test→deploy spine, why order matters, and what gates do |
| 3 | Novice | Write and maintain the pipeline as a version-controlled file beside the code |
| 4 | Novice | Build the deployable artifact exactly once and promote that same immutable thing everywhere |
| 5 | Intermediate | Version deterministically, cache correctly, find the critical path, and go faster without lying |
| 6 | Intermediate | Handle secrets without leaking them; place automated and manual gates deliberately |
| 7 | Advanced | Distinguish CI vs continuous delivery vs continuous deployment precisely, and diagnose which an org practices |
| 8 | Advanced | Design environment promotion and GitOps: declare desired state, let a reconciler converge to it |
| 9 | Expert | Make a pipeline reproducible and provenance-backed so its green checkmark is real evidence |
| 10 | Master | Architect CI/CD as an organizational platform: golden path, registry, secrets, gates, codified trade-offs |

---

## Level 1 — The Pipeline as a Conveyor Belt

**Capability:** Explain what a CI/CD pipeline is in plain language, read a simple pipeline and name its stages, and understand why "it works on my machine" is not the same claim as "the pipeline is green."

**Concepts in this cluster:** what a CI/CD pipeline is; the core feedback loop (commit → pipeline runs → red or green); the pipeline as a clean machine that is not your laptop; why "works on my machine" differs from "the pipeline is green"; why automating this path catches problems earlier and makes shipping repeatable.

### Teaching

Before pipelines, shipping software meant a person following a checklist by hand — pull the code, build it, run whatever tests they remembered, copy files to a server, hope. Every step was a place to forget something. A **CI/CD pipeline** replaces the ritual with a machine: a defined sequence of steps that some event — usually a push or a pull request — **triggers** automatically, reporting a single clear verdict at the end: pass or fail.

The deepest thing to internalize here is the **clean-machine principle**: the pipeline runs on a **runner** — a fresh container or VM the CI system provisions for this run alone. That machine has a known OS and toolchain, no leftover files, no environment variables except what you explicitly inject, no credentials unless you explicitly provide them, and it's discarded afterward. This is deliberate: it makes the pipeline an **honest witness**. If a build passes on a fresh machine with only what you've declared, you have real evidence it'll pass anywhere. Your laptop, by contrast, carries years of accumulated state — global packages, an old runtime version, a forgotten `.env` file, uncommitted edits. "Works on my machine" is not evidence of anything durable; the pipeline's clean environment is exactly what makes red/green meaningful.

Every pipeline run, regardless of tool, follows the same conceptual beats: **trigger** (a push/PR/tag fires); **runner allocation** (a fresh machine spins up); **checkout** (the exact committed tree at that SHA is fetched — not your local edits); **install/prepare** (dependencies are fetched — nothing is pre-installed); **build**; **test**; **report** (a verdict, posted where the team can see it).

Under the hood, every step is a shell command, and the verdict is driven by **exit codes** — zero means success, any non-zero means failure. The instant a step exits non-zero, the runtime marks it failed and (by default) stops — it will not run the deploy step if tests failed. This is **fail-fast** in its simplest form. It also explains a subtle trap: a script that swallows its own errors and always exits zero will look green even when something broke — the pipeline trusts the exit code, and if your script lies, the pipeline believes the lie.

The value of a **feedback loop** here is speed of discovery. Without a pipeline, "is this change broken?" might take hours or days to surface — after merge, after deploy, after someone notices. With a pipeline, you know within minutes, before the code goes anywhere, while you still have full context to fix it cheaply.

A **red build** is one where at least one step failed; the run stops advancing. A **green build** is one where every step exited zero — but internalize early that green means "the checks you configured passed," not "the software is correct." A pipeline with no tests, or thin tests, goes green on almost anything. Later levels build the richer set of checks that make green mean more.

**Prove it:** Take a small project with a build and test command, set up a pipeline that runs on every push, and push one commit that passes and one that deliberately breaks. Narrate from the logs which step ran, where it turned red, and why the result is independent of your local machine.

---

## Level 2 — Build, Test, Deploy: The Stages and Why Their Order Matters

**Capability:** Describe the canonical build→test→deploy spine, explain why cheap fast checks precede expensive ones, and identify each stage's input, output, and gate.

**Concepts in this cluster:** the canonical build→test→deploy spine; each stage as a unit with a defined input and output; gates between stages that stop the line on failure; ordering cheap/fast checks before expensive ones; the rule that a later stage shouldn't redo an earlier stage's work; the seed of "test the thing you ship."

### Teaching

A pipeline is not an undifferentiated blob of automation — it's a sequence of **stages**, each a transformation with a defined input and output. The canonical spine: **build** (source code in, deployable artifact out — a binary, container image, or bundle; success means it compiled/packaged, not that it behaves correctly), **test** (the artifact in, evidence of correctness out — test reports, coverage, scan results), **deploy** (the verified artifact in, a running thing in an environment out).

Between stages sits a **gate**: if the build fails there's nothing to test; if tests fail there's nothing safe to deploy. A failure stops the conveyor belt rather than letting a broken change roll forward. Mechanically, a gate is just the convention that a non-zero exit code from any step marks the stage failed and halts progression — no magic, just an agreed-upon contract.

Ordering is not arbitrary — it's **fail-fast, fail-cheap economics**. A thirty-second lint should never wait behind a twenty-minute end-to-end suite. Within the test stage itself there's a spectrum: **unit tests** (fast, seconds to a minute, highly attributable failures) run before **integration tests** (slower, exercise real-but-ephemeral dependencies) which run before **end-to-end tests** (slow, drive the whole system through its real interface). You don't order this way out of snobbery — it's arithmetic. If a function returns the wrong value, a unit test catches it in seconds; running the slow E2E test first wastes the setup time discovering something the fast test would've caught immediately. Multiply this across forty engineers pushing several times a day and front-loading slow checks becomes a staggering, compounding waste.

The seed idea that later levels (especially 4) build fully: **the artifact that runs in production should be the exact artifact that passed your tests** — not a rebuild of the same source. If a stage silently rebuilds instead of consuming the prior stage's output, you've broken the **chain of evidence** — the tests were evidence about a specific binary, and a rebuild might differ due to a dependency that floated, a different toolchain, or a nondeterministic step.

Stage granularity is a design choice, not a fixed count. Real pipelines have anywhere from three to a dozen named checkpoints. The right granularity: fine enough that a failure is attributable to something specific and actionable, coarse enough that transition overhead (each stage costs setup time — checkout, cache restore, runner pull) doesn't dominate runtime. Stages that share the same input and don't depend on each other's output can run in **parallel** — a preview of level 5.

**Prove it:** Draw your pipeline's stages as an ordered diagram, labeling for each stage its input, output, gate, and one reason its position in the order is correct.

---

## Level 3 — Pipeline as Code: The Pipeline Lives in the Repo

**Capability:** Write and maintain a pipeline as a version-controlled file beside the application code rather than clicking through a UI.

**Concepts in this cluster:** defining the pipeline in a version-controlled file beside the code rather than a UI; why that makes it reviewable, diffable, revertible, branch-aware; structuring into stages/steps and parameterizing sensibly; avoiding copy-paste duplication; what belongs in the file (structure, commands) versus what doesn't (secrets, environment specifics); reproducing the pipeline from the repository alone.

### Teaching

A pipeline can exist two ways. As **UI-click configuration** — invisible, unversioned, changeable by anyone with access, no real audit trail. Or as **pipeline-as-code** — a file in the repository, right beside the code it builds. This is not a stylistic preference; it changes what the pipeline *is*, in four concrete ways.

**Reviewable:** a PR can contain both the application change and the pipeline change it needs. Reviewers see both at once and can catch a misconfigured step before it runs. **Diffable:** `git log` and `git show` on the pipeline file answer "what changed in the pipeline" with the same confidence you'd apply to application code — invaluable when deployments started failing right after some pipeline edit. **Revertible:** a bad pipeline change undoes with `git revert`, the same operation as any other rollback — atomic, not a manual re-typing of settings. **Branch-aware:** the pipeline that runs on a branch is the one that branch's author intended — an experimental feature branch can carry its own deploy logic without touching main's pipeline, making experimentation safe.

Structurally, a good pipeline file mirrors stages and steps: **stages** are major phases (build, test, deploy), **steps** are atomic commands within a stage. Distinguish what's genuinely structural (the sequence, the commands) from what legitimately **varies** (an image name, a timeout, a region) — parameterize the latter, but stop there. Over-parameterizing "just in case" produces a pipeline so abstract nobody can read what actually happens when they commit.

**Avoid copy-paste duplication.** Teams that copy a deploy block for a second service and tweak two lines are setting up silent drift — six months later, a security fix lands in the original and not the copy, and nobody knows why the two deploy differently. Use your platform's reuse mechanism (composite actions, reusable workflows, matrix builds) or at minimum flag the duplication with a comment and revisit it.

The sharpest discipline: **what belongs in the file versus what must never be there.** Structure, commands, trigger conditions, branch filters — all fine in the file. Secrets, passwords, tokens, and environment-specific values (a production database URL, a staging endpoint) do not belong — not just for security, but for correctness: hardcode a production URL and every feature-branch CI run points at real production infrastructure. These are injected at runtime from the CI platform's secret/environment management, kept separate from structure. This separation is what makes the **reproducible-from-repo** principle work: anyone who clones the repo — a new hire, an auditor — can read the pipeline file and understand the complete intent of how the software ships, even without the secrets to actually execute it against production.

**Prove it:** Author or convert a pipeline as a version-controlled file structured into named stages and steps. Make and review a one-line change through a pull request — demonstrating it's diffable and revertible — and list what you deliberately kept out of the file and why.

---

## Level 4 — The Artifact: Build Once, Promote Many

**Capability:** Articulate and implement the single most important discipline in delivery — build the deployable artifact exactly once, then promote that same immutable object through every environment.

**Concepts in this cluster:** the deployable artifact as the pipeline's central output (container image, versioned package, tarball, compiled bundle); build-once-promote-many; why rebuilding per environment reintroduces "is it the same thing we tested?" risk; immutability and content addressing (digest); a simple promotion flow where staging and production pull the same artifact by version or digest.

### Teaching

When the build stage finishes, it has produced one concrete thing — a container image, a versioned package (`.tgz`, `.whl`, `.jar`), a compiled binary, or a frontend bundle — and that thing is the **artifact**: the unit you actually deploy. The cardinal discipline: **build once, promote many**. Build that artifact a single time; every environment downstream — dev, staging, production — receives the *exact same* artifact, byte for byte, rather than rebuilding from source at each stage.

Why this matters is brutal and simple. Rebuilding at each environment reopens the door to divergence through several silent mechanisms: **floated dependencies** (an unpinned version range resolves differently hours apart — a CVE patch lands, a minor version changes behavior); **different build-machine state** (a different runner, an OS update, a compiler version bump); **clock-dependent steps** (a build that bakes in a timestamp produces different bytes each run); **environment-variable leakage** (a build reading `NODE_ENV` to branch its own output means you no longer have one artifact — you have two, definitionally). None of these announce themselves loudly; they're silent divergences that surface in production, under production's load, sometimes weeks later. Build-once closes the gap entirely because there's only one build to diverge from.

This establishes a **chain of evidence** (also called chain of custody): commit → build → test result → deploy, with the artifact identifiable and traceable at every step. When something breaks, you can ask "is this the same image staging ran?" and get a definitive answer.

**Immutability** means an artifact, once built and versioned, is never modified — a changed artifact is a new artifact with a new version. The classic violation is the mutable `latest` tag: staging pulls `latest` Monday, someone pushes a new build as `latest` Tuesday, production pulls `latest` Wednesday and gets something staging never tested, silently. The fix: treat every tagged version as immutable once pushed; most registries can enforce this at the repository level.

The deeper identity mechanism is **content addressing**: a **digest** — a cryptographic hash (e.g., `sha256:...`) of the artifact's actual bytes. If even one byte changes, the digest changes; if two artifacts share a digest, they are byte-for-byte identical, no exceptions. Referencing by digest is an unforgeable claim: "I am running exactly this." Most teams use a human-readable version tag for convenience and record the digest for verification.

With immutable, content-addressed artifacts, **promotion** stops being mysterious: it is a pointer update, not a rebuild, not a copy of bytes. Staging deploys by pulling the artifact from the registry; production deploys the identical command against the identical digest. The only thing that changes between environments is the target — and the **configuration** injected at deploy time (environment-specific URLs, feature flags, resource limits), never baked into the artifact. This separation — artifact = what the code does, config = where it does it — is what makes build-once-promote-many practical; an artifact that embeds its environment resists promotion by construction.

**Prove it:** For one service, identify its artifact, build it exactly once with a version tied to its commit, and write the promotion flow showing staging and production both consuming that identical artifact by version or digest — with a sentence on what risk returns if you rebuild instead.

---

## Level 5 — Versioning, Caching, and a Fast Pipeline

**Capability:** Make a pipeline meaningfully faster without making it less trustworthy.

**Concepts in this cluster:** deterministic artifact versioning tied to a commit; caching to speed dependency installs and incremental builds; a cache as best-effort/regenerable, not a source of truth; poisoned/stale caches as a real failure mode; finding the critical path; parallelizing independent work and splitting slow stages; the cache-vs-artifact distinction; the fan-out-cost vs wall-clock trade-off.

### Teaching

A correct pipeline nobody waits for gets bypassed — developers batch commits, push large tangled changesets, and the whole point of frequent integration collapses. So speed is a first-class concern, but speed pursued carelessly (skipping a scan, trusting a poisoned cache, stamping everything `latest`) is a liability with a green badge, not a fast pipeline. The rule: eliminate waste, never reduce real verification.

**Commit-derived versioning** anchors every artifact's version to the Git commit that produced it — the critical property is **same commit → same version**, so a retry of the same commit doesn't look like a different artifact. Good patterns: a short SHA alone, a semantic version plus SHA (`1.4.2-abc1234`), or a build number plus SHA. Avoid timestamp-based versions (a retry looks like a new artifact), mutable tags (`latest`, unanswerable "what's actually running"), and build-counter-only versions (lose the source link entirely).

**Caching** speeds up the slowest, most repetitive parts of a build — dependency installs, incremental compilation. The mechanism: a **restore phase** at job start computes a **cache key** from specified inputs, looks for a matching stored blob, and either hits (fast) or misses (falls back, optionally, to ordered **restore keys** for a partial warm-start) — then a **save phase** at job end stores any new state under the computed key. What's worth caching: dependency directories, incremental-compile outputs. What is not: the final artifact itself (that belongs in the registry, not the cache) or anything depending on uncontrollable external state.

The essential mental model, and the sharpest distinction in this level: **a cache is a best-effort, disposable shortcut — never a source of truth.** It can be empty; it can be wrong. A well-designed cache key busts when inputs change (typically a hash of the lockfile) and hits when they haven't. A **stale cache** — one that no longer reflects reality because the key didn't actually change when it should have — is a real, nasty failure mode precisely because it makes a broken build look fine (e.g., keying on the day of the week instead of lockfile content). **Cache poisoning** is the adversarial version: malicious content injected into a shared cache that later runs restore as if legitimate — a known risk when untrusted fork PRs can write to a cache that trusted runs later read, which is why many platforms scope fork-PR cache access to read-only.

Never conflate cache and artifact: the cache is disposable scratch space you could delete anytime and regenerate; the artifact is the durable, tested deliverable you promote through environments. If your build treats the cache as something you'd stake correctness on, you're over-trusting it — a missing cache should mean "slow, but correct," never "wrong."

Beyond caching: find the **critical path** — the longest chain of sequentially dependent jobs, which sets the floor on total wall-clock time. Optimizing a job *off* the critical path saves nothing in elapsed time, only compute cost. Once you know the critical path, two levers exist: **parallelize** independent jobs (lint, unit tests, and security scan running simultaneously reduces wall-clock from the sum to the max) and **split** a monolithic slow stage into shards. The trade-off is **fan-out cost vs wall-clock savings**: more parallel runners cost more (if metered) and each runner has spin-up overhead — indiscriminately parallelizing tiny jobs can produce negative efficiency once spin-up time exceeds job time.

**Prove it:** Take a slow pipeline, give its artifact a commit-derived version, add a dependency cache keyed so it invalidates correctly, identify the critical path, then parallelize or split at least one stage and record before/after wall-clock time — noting one way the cache could have gone stale and how your key prevents it.

---

## Level 6 — Secrets and Gates: Controlling What Flows Through

**Capability:** Handle secrets in a pipeline without leaking them, and design gates that control what proceeds.

**Concepts in this cluster:** secrets never committed, injected at run time, never baked into the artifact; leak vectors (logs, caches, untrusted PR runs) and masking/scoping; least-privilege pipeline credentials and why a pipeline often holds more power than any person; automated quality gates and manual approval gates.

### Teaching

A pipeline runner executes with real power: it reads source, pushes artifacts, deploys to production. Aggregated, that's a credential surface larger than almost any single engineer's — a senior engineer typically can't deploy to production unilaterally, but the pipeline can, on every green build. This is not a flaw to design away; it's the whole point of automation. The response is to treat pipeline credentials with at least as much respect as human credentials.

**Secrets must never be committed to source** — git history is effectively permanent and public-adjacent; a "deleted" credential still lives in history and gets scraped by scanning tools. **Secrets must never be baked into the artifact** either — this interacts dangerously with level 4's immutability: if a credential is compiled into the artifact, it now ships to *every* environment simultaneously and can't be revoked by rotating it in one place, because immutability means the artifact itself never changes.

The correct model is **secret injection at runtime from a secret store** — a dedicated system (e.g., Vault, a cloud secrets manager) that the runner authenticates against (often via a short-lived identity token) and retrieves credentials from, held only in memory for the job's duration, never written to disk or baked into an image layer. The store gives you properties you can't replicate otherwise: **access control** (scope which job gets which secret), an **audit log** (who retrieved what, when), **rotation** (update once, every future run gets the new value), and **expiry** (short time-to-live limits the damage window).

Three common **leak vectors**: **logs** — a debug `echo $SECRET` left in from troubleshooting; the defense is **secret masking**, automatic redaction in log output, though this is defense-in-depth, not complete (a transformed/encoded secret can slip through unmasked). **Caches** — a secret written to disk that happens to sit inside a cached directory gets swept into shared cache storage and later restored into a different job context; the fix is excluding credential paths from cache scope. **Untrusted pull-request runs** — a fork PR can modify the pipeline definition itself; if that run still has full secret access, an external contributor can exfiltrate credentials via the very pipeline they're contributing to. The defense: differentiate trusted (maintainer/base-repo) runs from untrusted (fork) runs, and deny secret access to the latter.

**Least privilege** matters especially here because pipeline credentials are automated and don't require per-action human authorization. The discipline: scope a separate credential to each job's actual need — the test job gets read-only test-DB access, the build job gets registry write access only, the production deploy job gets production access *and* sits behind a manual gate. A leaked, narrowly-scoped credential has a bounded blast radius; a leaked god-mode token doesn't.

**Gates** are checkpoints the pipeline must clear to proceed, spanning a spectrum from mechanical to human. **Automated quality gates** — test suites, coverage thresholds, security scans, dependency scans — apply a threshold with no opinion, consistently and tirelessly, but can only enforce what's expressible as a binary or threshold check. **Manual approval gates** pause the pipeline for a human sign-off, justified by accountability (a named person decided this was safe), non-automatable judgment (is now the right moment, business-wise?), or regulatory requirement. The cost is throughput — every human gate can block for minutes to days.

Gate placement is itself a design choice trading speed against control: automated gates run early and often (fail-fast); manual gates sit at boundaries with meaningfully different risk — typically none between commit and staging, one between staging and production. Stacking manual gates at every boundary creates a bottleneck and trains reviewers to rubber-stamp out of habit.

**Prove it:** Route a required secret in from a secret store (not the repo), confirm it's masked in logs and scoped to least privilege, then place one automated quality gate and one manual approval gate — with a sentence each on what it blocks and why a human is or isn't in the loop.

---

## Level 7 — CI vs Continuous Delivery vs Continuous Deployment

**Capability:** Distinguish the three practices precisely and diagnose which one an organization actually practices, versus what it claims.

**Concepts in this cluster:** continuous integration (frequent merges to a shared branch, each verified) and its preconditions (trunk-based development, fast feedback); continuous delivery (every green build is releasable, deploy is a human decision) and its preconditions; continuous deployment (every green build auto-releases, no human) and its preconditions; advising which rung fits an org's risk tolerance and blast radius; the gap between claim and practice.

### Teaching

These three terms get used interchangeably and shouldn't be — an advanced practitioner says exactly which is meant, because each is a genuinely different promise.

**Continuous integration (CI)** is about the *merge*. Everyone integrates work into a shared branch frequently — at minimum daily — and every integration is verified by the pipeline. Its preconditions: **trunk-based development** (or very short-lived branches, living hours to a day or two — a long-lived branch is late integration deferred, no matter how green the pipeline is), and **fast feedback** (if the pipeline takes forty minutes, developers batch commits to avoid waiting, and batching degrades CI back into periodic integration — feedback under roughly ten to fifteen minutes is a structural requirement, not a nicety).

**Continuous delivery** shifts emphasis to *readiness*: every green build is in a releasable state, deployable to production at the push of a button — but a human still chooses when. The release *decision* is separated from the release *capability*; you always have the capability, you choose when to exercise it. Its preconditions: a **verification suite trustworthy enough that green really means shippable** (not just "passed a weak test" — coverage has to reach the failure modes that actually matter), and **safe-deploy machinery** — deploying can't be a harrowing manual event; it needs to be boring and repeatable enough that a human can click "go" without a crisis. Rollback must also work fast and reliably, because "releasable at any time" implies "revertible at any time" too.

**Continuous deployment** removes the human gate entirely: every green build releases automatically. This is a meaningful organizational-posture shift, not just a config flag — when a human is in the loop, a mediocre test suite is survivable (an engineer hesitates, investigates); with no human safety net, a mediocre test suite means bad code reaches users at full speed. Its preconditions: **very high automated confidence** (demonstrable evidence the pipeline catches the failure modes that matter — flaky tests actively undermine this) and **fast automatic rollback** (detection via error-rate/latency monitoring or post-deploy smoke tests, with automatic reversal — without it, continuous deployment is betting your test suite has zero blind spots, and it doesn't).

These form a **staircase**, not three independent options — continuous deployment requires continuous delivery's foundation, which requires CI's foundation. A team claiming continuous deployment with long-lived branches has built a tall structure on a cracked foundation.

The **honesty problem**: most teams saying "we do CI/CD" are actually doing one of — periodic integration with automation bolted on; CI without delivery (builds verified, but deploying still needs a manual rebuild/script/calendar event); delivery with fear (technically deployable, but nobody clicks deploy without a meeting and a senior engineer on call); or deployment in name only (auto-deploy configured but disabled around releases and high-traffic periods). The diagnostic question isn't "what does the pipeline YAML say" — it's **how does a change actually reach production**: trace the last several real deploys, note who decided, how long it took, whether anything manual or out-of-band happened.

None of the three is universally correct — matching practice to context depends on **test maturity** (is green trustworthy?), **risk tolerance and blast radius** (what does "wrong" cost — a hobby app versus a payroll system are very different bets), and **deploy safety** (can you roll back without heroics?). The goal isn't maximizing automation; it's shipping reliably at the speed that serves the business — sometimes that's continuous delivery forever for a high-stakes service, and continuous deployment for a low-risk one in the same org.

**Prove it:** Write a one-paragraph diagnosis of one org/service stating which practice it actually follows today (with evidence), which it could reach next, and the specific precondition — test maturity, deploy safety, or rollback — currently blocking that jump.

---

## Level 8 — Environment Promotion and GitOps

**Capability:** Design how an artifact flows across environments and how each environment's desired state is declared and enforced.

**Concepts in this cluster:** promotion across environments as a deliberate, auditable event moving the same artifact, with environment-specific config injected at deploy time; promotion vs rebuild; GitOps — desired state declared in Git, a reconciler converging live state toward it; the repo as source of truth, deploys as merges, rollbacks as reverts; push-based vs pull-based, and when each fits.

### Teaching

Once you build once and promote (level 4) and understand gates (level 6), you can design the full cross-environment flow deliberately. **Promotion** is moving a specific artifact version from one environment to the next — dev → staging → production — as a deliberate, recorded event, holding the artifact constant while only **environment-specific configuration** (URLs, replica counts, feature flags, secret references) is injected at deploy time. Promotion is emphatically **not a rebuild**; it's a decision to advance something already built and tested. Every promotion should be auditable: which artifact, from-to which environment, authorized by whom, when, and what was running before.

**GitOps** is the modern way to make this auditable and self-correcting. Instead of a pipeline imperatively pushing changes into an environment, you **declare** each environment's desired state — which artifact version, which config — as files in a Git repository, and a **reconciler** running near the environment continuously compares live state to declared state and converges the live system toward the declaration. The mental model: a thermostat. You set the desired temperature (commit a change); the thermostat (reconciler) continuously reads the room's actual temperature (live state) and adjusts (applies changes) without you issuing a command each time.

The consequences are elegant and interconnected: the **repository becomes the source of truth** for what should be running; a **deploy becomes a merge** (update the declared version, the reconciler rolls it out); a **rollback becomes a revert** (restore the prior commit, the reconciler converges back — no rebuild needed, since the artifact is still immutable and sitting in the registry at its original address); and **drift** — someone hand-editing production, bypassing the flow — gets detected on the next reconciliation loop and corrected (or at minimum alerted on).

This is **pull-based reconciliation**: the reconciler reaches *outward* from inside the environment to read the repo; the repo never pushes commands in. This has a real security payoff — the environment's network boundary doesn't need an inbound deployment port, and write credentials for the environment live inside the environment (held by the reconciler) rather than in the CI system. It contrasts with **push-based deploys**, where the pipeline directly calls the target environment's API to command a deployment — simpler to set up, synchronous (the pipeline can wait and fail on deploy failure), and often the right choice for a small number of environments accessible from CI, with infrequent deploys and no strong need for drift detection or a Git-native audit trail. Pull-based reconciliation earns its complexity when the number of environments grows large, environments are air-gapped or in customer tenants, drift is a real historical risk, or you want rollback to be a low-risk atomic revert.

**Prove it:** Design a promotion flow for one service that advances a single artifact version dev→staging→production with config injected per environment, then express production's desired state declaratively as it would live in a GitOps repo — and write one sentence each on how a deploy, a rollback, and a detected drift would play out.

---

## Level 9 — Reproducible, Trustworthy Pipelines: Making Green Mean Something

**Capability:** Make a pipeline reproducible and trustworthy enough that its green checkmark is real evidence, not a hopeful guess.

**Concepts in this cluster:** determinism — pinned dependencies/toolchains, hermetic/near-hermetic builds, controlled inputs — so the same commit yields the same artifact and a pass stays a pass; provenance and supply-chain integrity (signing, attestation); the liability of an unsigned artifact of unknown origin; diagnosing trust-eroders — flaky steps gating releases, nondeterministic builds, caches that hide breakage, pipelines that pass for reasons unrelated to correctness.

### Teaching

At the expert level the question stops being "does the pipeline run?" and becomes "do I believe its green checkmark?" Trust rests on two pillars working together — neither alone suffices. A perfectly reproducible-but-unsigned build could have been reproduced by an attacker; a signed-but-nondeterministic build can't be independently verified.

**Pillar one — reproducibility.** The same commit, built again, must yield the same artifact bit for bit and the same test results — not "similar," not "compiled without error," the *same*. Sources of **nondeterminism** are numerous and mostly invisible day to day: **floated dependencies** (an unpinned version range resolves differently at different times — Monday's install differs from Friday's, and you don't even know it happened); **drifting toolchain versions** (a runner image tagged `node:20` resolves to whatever the current patch is when pulled — you didn't touch your source but you're running a different build); **uncontrolled network inputs** (a build step that fetches something live from the internet makes output a function of the network's current state, not your commit); **timestamps** baked into artifacts (two builds ten minutes apart produce different bytes, breaking hash-based comparison); **ordering and randomness** in test execution (unseeded random data, non-deterministic parallel output ordering).

The defenses: **pin dependencies exactly** via committed lockfiles, treating an unlocked dependency as a broken input; **pin toolchain versions**, ideally to an exact image digest rather than a mutable tag; **hermetic or near-hermetic builds** — no outbound network access during the build phase itself, with all inputs pre-fetched and verified beforehand (the gold standard, though it requires tooling investment); **control or strip timestamps** (some tools support deriving embedded dates from the commit timestamp rather than wall-clock time); **seed randomness deterministically** from something derived from the commit. The practical goal isn't perfection on day one — find your worst uncontrolled input, control it, and state precisely what green now proves that it didn't before.

**Pillar two — provenance and supply-chain integrity.** Reproducibility establishes that the same inputs produce the same output; provenance establishes *what the inputs actually were and who built it* — which commit, which pipeline run, which builder. Without it, "the tag says so" is your only answer, and tags are mutable. **Artifact signing** cryptographically links an artifact to the system that produced it, proving both origin and integrity — a swapped or tampered image simply fails signature verification. **Attestation** goes further: a signed, machine-readable statement recording exactly what built the artifact, from what commit, with what inputs (often including an SBOM), verifiable by policy engines before deploy. The liability of skipping this is concrete: an **unsigned artifact of unknown origin** is precisely the gap a supply-chain attack drives through — a compromised dependency, a hijacked build tool, a taken-over registry account, a silently-moved tag, all sail through undetected because nothing checks provenance before deploy.

**Trust-eroders** are the expert's daily hunting ground — patterns that make green mean less over time, not by making the pipeline fail when it should, but by training people to ignore or work around failures. The **"re-run until green" culture**: a flaky step fails one run in twenty, someone clicks re-run without investigating, it passes, everyone learns that green means "we got lucky," not "correct." **Nondeterministic builds** that can't be hash-compared, undermining both caching and attestation verification. A **stale cache serving a hidden break** — the cache key doesn't incorporate the actual input that should invalidate it (typically the lockfile hash), so a vulnerable or outdated dependency version keeps getting served and passing even after the lockfile was fixed. And most subtly, **a test suite that passes for reasons unrelated to correctness** — assertions that only check a mock was called rather than the real outcome, integration tests against a stub whose contract has silently drifted from the real service, high coverage numbers that don't correlate with the behaviors that actually matter. Coverage is a lower bound on what's *untested*, never an upper bound on what's verified.

**Prove it:** Audit one pipeline for reproducibility and trust — pin an uncontrolled input, name one source of nondeterminism and one trust-eroder, add or specify a provenance/signing step — explaining for each what "green" now proves that it didn't before.

---

## Level 10 — The Architect: CI/CD as an Organizational Platform

**Capability:** Design CI/CD as a platform/golden path for many teams, rather than letting each team reinvent bespoke pipelines.

**Concepts in this cluster:** designing CI/CD as a platform/golden path; the standards — pipeline-as-code templates, build-once-promote-many with a real artifact registry, secrets-management integration, gate-and-approval policy, an explicit CI/CD/GitOps posture; codifying trade-offs (speed vs thoroughness, automation vs human gates, central control vs team autonomy, reproducibility cost vs mystery-failure cost); diagnosing slow/flaky/distrusted pipelines and re-engineering until shipping is boring; verifying current docs before betting a release on a remembered detail.

### Teaching

Early in a growing organization, every team builds its own pipeline from scratch — some good, most adequate, a few dangerously flawed, each team rediscovering the same hard lessons independently. The architect's job is to build the shared infrastructure — the **golden path** — so the safe, fast default is what a new team gets by following a paved road, not by reinventing build-once-promote-many, secret handling, and gates from zero.

A golden path stays adoptable only if it's opinionated **where opinions matter and nowhere else**: enforce artifact immutability, wired-in secret injection, required security scans, and gate policy — but don't dictate a team's test framework or folder layout. Reach too far and smart engineers route around it; reach exactly far enough and teams adopt it because it's simply the better deal. Because the template is itself pipeline-as-code (level 3), it's reviewable and improvable the same way application code is.

The **artifact registry** is the backbone of build-once-promote-many at organizational scale — it needs to enforce immutability (no overwriting a pushed digest), content addressing (promotion by digest, not just a human name), and store provenance/attestation data alongside each artifact so a security incident can be traced without guesswork.

**Secrets management** gets solved once so no team ever has to improvise it: a single approved secret store (or a consistent federated set), pre-wired into the pipeline template so OIDC-based short-lived token exchange and log masking are the default, not something each team configures from scratch. The critical design decision is **least privilege at the pipeline-identity level**: a role-per-environment pattern where the dev pipeline identity simply cannot reach staging or production secrets — this bounds blast radius by construction, not by hoping nobody makes a mistake.

The **gate-and-approval policy** gets written down and enforced by tooling instead of living as tribal folklore ("I think you need release-manager sign-off on Fridays"). It answers concretely: what must pass automatically before staging; what must pass before production; who may approve a manual production gate; whether blackout windows exist; what the audit trail captures when a gate is bypassed.

The organization also **declares its posture** deliberately rather than accidentally: which of CI/continuous-delivery/continuous-deployment (level 7) applies to which class of service, and push-based versus GitOps (level 8) for which class of environment. Different teams landing on different answers is fine — as long as it was a decision, not an accident nobody can explain later.

The architect **codifies trade-offs explicitly** instead of leaving them as folklore that departs with whoever made the original call: **speed vs. thoroughness** (a fast pipeline that skips slow integration tests ships quickly but discovers failures late — the resolution is rarely binary, more often parallelization plus a documented dial-setting); **automation vs. human gates** (more automation means faster flow, more human gates catch judgment-call failures tests miss — write down which gates exist and what specific judgment they exercise); **central control vs. team autonomy** (a layered model — the platform enforces a non-negotiable floor like secrets/scans/provenance, teams own everything built above it); **reproducibility cost vs. mystery-failure cost** (pinning and hermeticity cost time upfront but prevent expensive, demoralizing "it worked yesterday" debugging later — the architect sets the organization's standard once rather than letting every team decide independently and inconsistently).

The architect's **diagnostic mindset** treats a slow, flaky, or distrusted pipeline as a systems problem, not something to patch symptomatically. A slow pipeline is almost always a long uninterrupted critical path, cache misses from a bad key, a bloated artifact, or unsharded tests — the fix is measurement first, then targeted engineering, never just "add more runners." A flaky pipeline is almost always hidden test ordering dependencies, tests reaching into shared external state, or a floating dependency — the fix is isolation, not retries (retries hide the problem and actively erode trust, per level 9). A distrusted pipeline is the subtlest: engineers who've been burned by false-green or false-red results learn to bypass the pipeline entirely — deploying around it, silencing a failing gate — and re-earning that trust means eliminating both the false greens (reproducibility and provenance work from level 9) and the false reds (fixing or retiring tests that have failed on unrelated issues for months).

Finally, the architect practices **verify the docs**: every CI system, registry, secret store, and reconciler shifts its defaults and limits over time, so a remembered detail — "I think the retention policy is ninety days" — is treated as a hypothesis to check against current documentation before betting a release on it, not a fact to build policy around from memory.

The highest compliment a delivery system can earn: **shipping is boring.** Not fast for its own sake, not maximally automated for its own sake — predictable, reliable, uneventful. Exciting deploys mean something is wrong with the system.

**Prove it:** Produce an architect's blueprint for one organization: the platform components (pipeline template, artifact registry, secrets integration, gate/approval policy, declared CI-CD-GitOps posture), the explicit trade-offs you chose and why, and a concrete diagnosis-and-cure for one existing instance of a slow, flaky, or distrusted pipeline.

---

## Glossary

- **Approval gate**: A pause requiring a human to explicitly approve advancement before the pipeline continues, typically protecting production.
- **Artifact**: The deployable output of a build step — a container image, versioned package, binary, or bundle — that's stored, versioned, and promoted.
- **Artifact registry**: A versioned storage service holding artifacts, addressable by name, version, and digest; the handoff point between build and every downstream stage.
- **Artifact signing**: Attaching a cryptographic signature so a consumer can verify origin and that the artifact hasn't been tampered with since.
- **Attestation**: A signed, machine-readable statement about an artifact's origin (commit, pipeline run, date) letting downstream systems verify provenance without re-running the build.
- **Blast radius**: The scope of damage if a bad change or leaked credential reaches production.
- **Build once, promote many**: Compile/package the artifact exactly once; that same immutable artifact is promoted through every environment — no rebuilding.
- **Build stage**: The pipeline stage compiling source and resolving dependencies into a deployable artifact.
- **Cache**: Saved intermediate results (dependencies, compiled objects) stored between runs so they needn't be regenerated.
- **Cache invalidation**: Discarding a cached result once it's no longer valid, triggered by a cache-key change.
- **Cache key**: A string identifying a cache entry's contents, ideally derived from the inputs (e.g., a lockfile hash) that would change the cached output.
- **Cache poisoning**: A malicious actor injecting bad content into a shared cache so later runs treat it as legitimate.
- **CI/CD pipeline**: An automated, commit-triggered sequence of stages carrying a change from push to running environment without manual intervention.
- **Clean environment**: A pipeline runner starting from a known, reproducible state with no leftover files or state from prior runs.
- **Commit-derived version**: A version identifier computed from the triggering commit (e.g., a short SHA), making an artifact traceable back to its source.
- **Config injection**: Supplying environment-specific values at deploy time rather than baking them into the artifact.
- **Content addressing**: Identifying an artifact by a hash of its contents, guaranteeing two same-address artifacts are byte-for-byte identical.
- **Continuous delivery**: Every build passing all automated checks is releasable to production via a single manual action.
- **Continuous deployment**: Every build passing all automated checks is deployed automatically, with no manual step.
- **Continuous integration (CI)**: Merging changes to a shared branch frequently, with each merge verified by an automated build and test.
- **Controlled inputs**: In a hermetic build, the explicit declared set of dependencies/tools the build may access.
- **Coverage threshold**: A minimum percentage of code that tests must exercise for a quality gate to pass.
- **Critical path**: The longest sequential chain of pipeline jobs, setting the floor on total wall-clock time.
- **Declarative configuration**: Describing desired end state rather than the procedure to reach it; GitOps tooling relies on this so a reconciler can compare desired vs. actual.
- **Deploy as merge**: The GitOps pattern where deploying equals merging a change into the branch/directory representing that environment.
- **Deploy stage**: The stage that takes a verified artifact and makes it live in a target environment.
- **Dependency scan**: An automated check comparing declared dependencies against known-vulnerability databases.
- **Desired state**: In GitOps, what a running environment should look like, as declared in Git.
- **Determinism**: A build/step always produces the same output given the same inputs, regardless of when/where it runs.
- **Digest**: A cryptographic hash uniquely identifying an artifact's contents; referencing by digest guarantees exact bytes.
- **Drift**: Divergence between Git-declared desired state and the actual running state.
- **Drift detection**: Automated comparison of actual vs. desired state, alerting or auto-correcting on divergence.
- **Environment**: A distinct, isolated deployment target (dev, staging, production) with its own config and access controls.
- **Environment promotion**: Deploying an artifact that passed checks in one environment to the next, without rebuilding.
- **Environment-specific config**: Values differing per environment, injected at deploy time rather than compiled into the artifact.
- **Exit code**: The number a process returns on finishing; zero means success, non-zero means failure — the mechanism gates rely on.
- **Fail-fast**: Running the cheapest, most likely-to-fail checks first to catch a broken change as early as possible.
- **Fan-out**: Splitting a pipeline into parallel jobs to reduce wall-clock time.
- **Flaky step**: A step that sometimes passes and sometimes fails on identical inputs, eroding trust in the pipeline's verdict.
- **Fork PR**: A pull request from a repository fork — a common secret-leakage attack surface.
- **Gate**: A checkpoint between stages that must be passed before execution continues, automated or manual.
- **GitOps**: Desired state declared in Git; a reconciler continuously ensures the live environment matches it.
- **Golden path**: An opinionated, supported route through an org's tooling that teams adopt instead of reinventing.
- **Green build**: A run where every stage/step exited zero — evidence the declared checks passed, not proof of correctness.
- **Hermetic build**: A build isolated from the network and ambient environment after declared inputs are fetched.
- **Immutability**: An artifact, once built and stored, is never changed; a new version requires a new build.
- **Job**: A collection of steps running together on one runner instance; jobs can run sequentially or in parallel.
- **Least privilege**: Granting the minimum access a credential needs and nothing more.
- **Lockfile**: A package-manager file recording exact resolved dependency versions; the primary pinning mechanism.
- **Manual approval**: A required human decision before a stage (typically a production deploy) proceeds.
- **Nondeterminism**: A build/test producing different outputs from the same inputs — timestamps, unseeded randomness, external calls.
- **Parallelization**: Running independent steps/jobs simultaneously to reduce wall-clock time.
- **Pinned dependency / Pinning**: Locking a dependency or tool to an exact, immutable version rather than a floating range.
- **Pipeline-as-code**: Defining the pipeline in a version-controlled file alongside the application code.
- **Pipeline credential**: A secret/token issued to the runner for interacting with external systems, scoped to least privilege.
- **Pipeline template**: A reusable, org-approved pipeline scaffold encoding standard stages, gates, and policies.
- **Production environment**: The live environment serving real users; highest-trust, strictest gates.
- **Promotion**: Moving an artifact to the next environment without rebuilding, deploying the same bytes with new config.
- **Provenance**: A verifiable record of where an artifact came from and what produced it.
- **Pull-based reconciliation**: A reconciler inside the environment pulls desired state from Git and applies changes, rather than being pushed to.
- **Push-based deploy**: The pipeline directly pushes changes into the target environment.
- **Quality gate**: An automated checkpoint measuring a property (tests, coverage, vulnerabilities) and failing the build below threshold.
- **Red build**: A run where at least one stage/step failed; the pipeline stops advancing.
- **Reconciler**: A process continuously comparing desired vs. actual state and converging the two; Argo CD and Flux are common examples.
- **Releasable build**: A build passed all checks and technically ready to deploy, even if no one has yet decided to.
- **Reproducibility**: Running the same build again yields the same (or functionally identical) output — requires determinism, pinning, controlled inputs.
- **Restore keys**: Fallback cache keys used when the exact key isn't found, allowing partial reuse instead of a cold start.
- **Rollback**: Reverting production to a prior known-good state — typically redeploying the previous artifact, or in GitOps, reverting a commit.
- **Runner**: The ephemeral compute environment executing a pipeline job; clean and discarded after use.
- **Secret**: A sensitive credential that must never appear in source, logs, or build output.
- **Secret injection**: Supplying a secret to a step at runtime from a secret store, never hardcoded.
- **Secret masking**: Automatic redaction of secret values from logs.
- **Secret store**: A dedicated, access-controlled system for storing and distributing secrets.
- **Security scan**: Automated checks for vulnerabilities, CVEs, committed secrets, or dangerous code patterns.
- **Short-lived branch**: A feature branch merged within days, core to trunk-based development.
- **Source of truth**: The single authoritative location for a piece of state — in GitOps, Git for desired environment state.
- **Stage**: A logical grouping of steps representing one phase (build, test, deploy) of the pipeline.
- **Staging environment**: An environment closely mirroring production, the last checkpoint before the final promotion gate.
- **Stale cache**: A cache entry technically matching its key but no longer reflecting current reality.
- **Step**: The smallest unit of work in a pipeline — a single command or action.
- **Supply-chain integrity**: Assurance that every component (source, dependencies, tools, artifact) is trusted and untampered.
- **Test stage**: The stage running automated checks against the built artifact — unit, integration, E2E, linting, scans.
- **Toolchain pinning**: Locking exact versions of the build tools themselves so tool-behavior changes can't silently alter output.
- **Trigger**: The event (push, PR, tag, schedule) causing a pipeline to start.
- **Trunk-based development**: Integrating directly into a single mainline branch frequently, using short-lived feature branches — a CI prerequisite.
- **Trust-eroder**: Any practice or failure mode causing a green build to mean less over time.
- **Untrusted pull-request run**: A run triggered by a contributor without write access — should not receive secret access.
- **Version tag**: A human-readable, mutable artifact label; unlike a digest, it can be reassigned.
- **Verify the docs**: Confirming documentation/behavior against current reality before betting a release on a remembered detail.
- **Wall-clock time**: The real elapsed time from pipeline start to finish, reduced by parallelization and shortening the critical path.
