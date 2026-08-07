# Jenkins — The Automation Server, Beginner to Architect

Jenkins is an open-source automation server: a long-running process that watches for code changes, runs the same repeatable protocol against them every time — compile, test, package, deploy — and records exactly what happened on disk so any human can audit it later. It is not a build tool itself (it doesn't compile your code); it's the orchestrator that dispatches work to build agents and never forgets a step. By the end of this lesson you will be able to reason about Jenkins from "what is a build" all the way up to "should my organization even be running Jenkins, and if so, how do we architect it at scale." The ten levels build directly on each other: mental model → pipeline-as-code → real pipeline anatomy → distributed execution → secrets → the Groovy escape hatch → org-wide reuse → performance → security operations → strategic architecture.

**How to use this lesson:** Read it top to bottom once, then use it as a spoken-conversation reference — ask to go deeper on any concept, request the reasoning behind a pitfall, or have any code block explained line by line. Every concept from the source concept clusters is covered; nothing is omitted, only compressed.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | What Jenkins Is and the Build Loop |
| 2 | Beginner | Your First Jenkinsfile — Pipeline as Code |
| 3 | Novice | Stages, Steps, Agents, and Pipeline Lifecycle |
| 4 | Novice | Controller/Agent Architecture and Distributed Builds |
| 5 | Intermediate | Credentials and Secrets Management |
| 6 | Intermediate | Scripted Pipeline and the Groovy Escape Hatch |
| 7 | Advanced | Shared Libraries — Building a Reusable Pipeline Platform |
| 8 | Advanced | Parallelism, Throughput, and Pipeline Performance |
| 9 | Expert | Plugins, Security Hardening, and Day-2 Operations |
| 10 | Master | Architecting at Scale and Modernization Tradeoffs |

---

## Level 1 — What Jenkins Is and the Build Loop

**Capability:** Explain that Jenkins orchestrates work rather than performing it; know the vocabulary of job, build, workspace, console output; stand up an instance and read the evidence it produces.

**Cluster:** Mental model of an automation server — job/project, build run, build queue, JENKINS_HOME.

### Teaching

Think of Jenkins as an extremely disciplined lab assistant: every time a "sample" (a commit) drops into the inbox, it runs the same protocol, records every step in a notebook, and files that notebook under a sequential run number. The critical property is **continuity** — Jenkins is a long-lived server process, not something that spins up per-event. Its entire memory lives in one directory on disk, `JENKINS_HOME`. Lose that directory and you lose Jenkins; back it up and you can restore the whole server elsewhere in minutes. This "state on disk you can literally read" property is what distinguishes Jenkins from hosted CI products that hide their internals.

Jenkins runs as a Java web app (a `.war`) inside an embedded servlet container, listening on an HTTP port (commonly 8080). In memory it holds the list of jobs, the **build queue** (work waiting for a free **executor**, i.e., a slot that runs one build at a time), and plugin state — all periodically flushed to XML under `JENKINS_HOME`. The layout you should internalize: `jobs/<name>/config.xml` holds a job's full configuration; `jobs/<name>/builds/<n>/log` holds that build's console output; `workspace/<name>/` is where source gets checked out. Everything is just files — when a build breaks, you can literally `cat` the log.

A **job/project** is a named, persistent configuration: where to get source, what to do with it, when to run, what to do with results. The **Freestyle project** is the original job type — everything configured via web forms, living only in `config.xml` on the server, not in your repo. It's useful for learning the mechanics before the pipeline abstraction gets in the way, but it's a dead end for real teams (Rung 2 replaces it).

Every run of a job gets a sequential, never-reused **build number**. A build moves through **Queued → Running → Finished**, with a final result: **SUCCESS** (green), **FAILURE** (red, a step exited non-zero or Jenkins errored), **UNSTABLE** (yellow — steps finished but a quality gate like a failing test was flagged), or **ABORTED** (grey, a human or timeout stopped it). The **workspace** is the on-disk checkout directory for a build; it persists between builds by default, which is a classic bug source — leftover compiled artifacts from build N can make build N+1 pass for the wrong reason. Fix with a "clean before checkout" option or an explicit clean step.

**Build triggers** are what starts a run: manual ("Build Now"), **SCM polling** (Jenkins periodically asks the VCS "anything new?" — simple but wasteful and laggy), **webhook** (the VCS host POSTs to Jenkins the instant a push happens — preferred, no latency, no wasted polling), scheduled (cron), or upstream (job B fires when job A succeeds). The **console log** is your first and best debugging surface: a real-time, append-only stream of Jenkins' own messages plus every command's stdout/stderr, persisted at `JENKINS_HOME/jobs/<name>/builds/<n>/log`. Read it top to bottom; the last non-blank line before "Finished: FAILURE" almost always names the culprit.

**Prove it:** Stand up a local Jenkins (Docker: `jenkins/jenkins:lts`, always LTS not `latest` for anything you care about), create a Freestyle job against a Git repo with a shell build step, trigger it manually, and read the console log end-to-end — identify exactly which commands ran, where the workspace lived on disk, and which line decided green vs. red. Then break it (`exit 1`) and watch it go red, and enable SCM polling to see the automated loop close.

---

## Level 2 — Your First Jenkinsfile: Pipeline as Code

**Capability:** Understand why pipeline-as-code beats UI configuration; read/write the declarative skeleton; use a Multibranch Pipeline to auto-discover per-branch CI.

**Cluster:** Why pipeline-as-code beats the UI — declarative pipeline DSL, Multibranch Pipeline.

### Teaching

A Freestyle job is a whiteboard recipe: lives in one place, hard to version, gone if erased. A `Jenkinsfile` committed to the repo root is the recipe printed in a cookbook — it travels with the code, gets code-reviewed, and if the Jenkins server dies you restore it, point at your repos, and every pipeline comes back with zero manual recreation. This is **pipeline-as-code**, and it's the single highest-leverage habit shift in the whole curriculum.

The **declarative pipeline** is a Groovy-based DSL that Jenkins validates against a fixed schema *before* running a single step — catching a misspelled keyword or a missing brace at parse time rather than 40 minutes into a build. The skeleton:

```groovy
pipeline {
    agent any
    stages {
        stage('Build') { steps { /* ... */ } }
        stage('Test')  { steps { /* ... */ } }
    }
}
```

`pipeline{}` is the outer envelope. `agent` says where it runs (`any` = any available executor; refined into labels/Docker/Kubernetes at Level 4). `stages{}` holds exactly one collection of named `stage()` blocks — these become the columns in the **Stage View**. `steps{}` holds the actual atomic actions: `sh` to run a shell command, `echo`, `checkout scm` to pull source.

The **Multibranch Pipeline** job type scans a repository, and for *every branch that contains a Jenkinsfile*, auto-creates and runs a sub-job — delete the branch, Jenkins eventually cleans up the sub-job (governed by the **Orphaned Item Strategy**). Critically, the Jenkinsfile that runs for a branch is always that branch's own HEAD copy — edit the pipeline on a feature branch and only that branch's builds change; `main` is unaffected until merge. Discovery is triggered by a webhook (preferred, instant) or periodic scan (fallback). Inside a Multibranch build, Jenkins auto-injects `env.BRANCH_NAME`, which doesn't exist in a plain single-branch Pipeline job — this is how a Jenkinsfile knows what branch it's running on, the seed for conditional Deploy stages at Level 3.

The **Stage View** (classic UI) renders stages as columns and builds as rows, green/red/grey per cell. **Blue Ocean** is a now-legacy plugin offering the same data as a full-screen visual timeline — it's in maintenance mode, so treat it as a nice-to-have view, not infrastructure to depend on. A common trap: Jenkins' **Replay** feature lets you edit and rerun a Jenkinsfile in-browser without committing — great for prototyping a fix, but ephemeral; the next real run uses the committed version, so always land the fix back in the repo.

**Prove it:** Replace the Rung 1 Freestyle job with a committed declarative Jenkinsfile (Build/Test/placeholder Deploy stages), wire it into a Multibranch Pipeline, push a second branch, and confirm the Stage View shows each stage going green independently per branch — proving the pipeline lives in source control, not in Jenkins' UI memory.

---

## Level 3 — Stages, Steps, Agents, and Pipeline Lifecycle

**Capability:** Build a realistic declarative pipeline with parameters, environment scoping, conditional stages, tool provisioning, artifact/test publishing, and guaranteed cleanup.

**Cluster:** Anatomy of a real pipeline — `environment`, `parameters`, `when`, `post`, `tools`, `archiveArtifacts`, `junit`.

### Teaching

Picture your pipeline as a film shoot rather than one camera: stages are scenes, steps are individual crew instructions, agents are location assignments, and the `post` block is the wrap protocol that runs no matter how the take went. This lesson turns the toy Level-2 pipeline into something a real team can operate.

Jenkins doesn't execute a declarative Jenkinsfile top-to-bottom like a script — it compiles the skeleton into a DAG of stage nodes and walks it under the **CPS interpreter** (fully explained at Level 6), which is what lets a build survive a controller restart. When Jenkins hits `agent { label 'docker' }` it doesn't grab a machine immediately — it posts a work item to the queue with that label constraint, and only starts once a matching executor frees up. **Top-level `agent`** sets a pipeline-wide default; **per-stage `agent`** overrides it, and — this is the single most common source of confusion at this level — a stage with its own agent gets a *fresh workspace on a different machine*. Nothing from a prior stage's workspace is automatically there; you must explicitly move files across (stash, shared storage, or artifact archiving).

**Environment variables** resolve in three layers, each overriding the one below: Jenkins built-ins (`BUILD_NUMBER`, `WORKSPACE`, `GIT_BRANCH`, always available) → the `environment{}` block (pipeline- or stage-scoped, can hold literals or `credentials()` references) → imperative `withEnv` overrides inside a step. The `environment{}` block is evaluated lazily at runtime, not parse time.

**`parameters{}`** declares build-time inputs — `string`, `booleanParam`, `choice`, `text` — rendered as a form under "Build with Parameters" and accessed as `params.NAME`. A known first-run quirk: the very first build after adding a `parameters` block hasn't registered the definitions yet, so `params.X` can be null — guard with `params.X ?: 'fallback'` or just trigger one throwaway build first.

**`when{}`** conditionally gates a stage — `branch 'main'`, `expression { ... }`, `environment name: ..., value: ...`, combined with `allOf`/`anyOf`/`not`. Critically, `when` is evaluated *before* agent allocation by default (`beforeAgent: true`), which saves an executor slot on skipped stages but means a condition that depends on a checked-out file will fail unless you set `beforeAgent false`.

**`post{}`** is the pipeline's `finally`. Sub-blocks: `always` (unconditional), `success`, `failure`, `unstable` (tests ran but some failed — distinct from FAILURE, which means a step threw/exited non-zero), `aborted`, `changed` (status differs from the prior build — great for "back to green" alerts), and `cleanup` (runs dead last, after every other condition — the correct home for `cleanWs()`, since putting it in `always` would wipe the workspace before `success`/`failure` handlers that need it, e.g. before `archiveArtifacts` runs). A frequent trap: a build with failing tests is UNSTABLE, not FAILURE — a Slack alert wired only to `post{ failure {} }` silently misses it; use `unsuccessful` to catch both.

**`archiveArtifacts`** copies workspace files into Jenkins' permanent artifact store under `JENKINS_HOME`, downloadable from the build's URL for the life of the build record. **`stash`/`unstash`** is the lighter, temporary sibling: bundles files for reuse *within the same build* across stages/agents, vanishing once the build ends — never a substitute for archiving or a real artifact repo. **`junit`** parses JUnit-XML test reports, drives the UNSTABLE marking, and builds pass/fail trend graphs and per-test history (the seed of "flaky test" detection). **`tools{}`** auto-provisions a named build tool (Maven, JDK, Node) from *Manage Jenkins → Tools* and prepends its `bin/` to `PATH` — but only on the agent where `tools{}` was declared; a stage running on a different agent doesn't inherit it automatically.

Useful `options{}`: `timeout(...)` fails a build past a wall-clock limit, `buildDiscarder(logRotator(...))` prunes old build records, `disableConcurrentBuilds()` prevents races on shared resources, `timestamps()` adds per-line timing to console output.

**Prove it:** Author a parameterized pipeline routing a different agent per stage, injecting env vars, gating an integration-test stage to `main` only, archiving a build artifact, publishing JUnit results, and using `post` for guaranteed cleanup and status messaging on both outcomes — confirm skipped stages render visually distinct.

---

## Level 4 — Controller/Agent Architecture and Distributed Builds

**Capability:** Explain the controller/agent split, connection methods, executors, labels, and why the controller should run zero build steps.

**Cluster:** How Jenkins scales work — controller, agent, executor, label, ephemeral vs. static.

### Teaching

Picture a restaurant kitchen: the head chef (**controller**) reads tickets and routes them but never personally chops vegetables — if she did, the whole kitchen slows to her single-threaded pace. Line cooks (**agents**) each own a station and execute the actual work. The controller hosts the UI/API, reads Jenkinsfiles, schedules the queue, and stores everything in `JENKINS_HOME`; agents connect over the network, wait for work, run the shell commands/compilers/Docker builds your stages define, and stream results back. **The controller should run zero build steps** — every build step it runs risks starving the scheduler, filling its disk, exhausting memory, or executing untrusted code with the controller process's own privileges. This is both a throughput rule and (fully unpacked at Level 9) a security rule.

Agents connect two ways. **SSH agents** are controller-initiated: Jenkins SSHes into the host and launches `agent.jar` there — simplest when the controller can reach the box. **Inbound/JNLP agents** are agent-initiated: the agent phones home to the controller's TCP port (default 50000) with a one-time secret token — useful behind firewalls/NAT, and the WebSocket variant tunnels over 443 when even that port is blocked. **Docker/Kubernetes agents** are ephemeral: a fresh container/pod per build, torn down afterward — the dominant cloud-native pattern (deep-dived at Level 10), but from the pipeline author's point of view it's the same `agent { label '...' }` syntax regardless of what's underneath.

Each node exposes **executors** — slots that run one build at a time; total fleet throughput ceiling is the sum of executors across all agents (the controller's own executor count should be zero, or near it, contributing nothing to real capacity). **Labels** are arbitrary capability tags (`linux`, `docker`, `gpu`) attached to nodes; pipelines reference labels, not machine names, via boolean expressions like `agent { label 'linux && docker' }` or `agent { label '!gpu' }` — this decouples pipeline definitions from fleet topology so infrastructure can change without touching Jenkinsfiles.

What lives where: Jenkinsfile/source in SCM; build history/logs/artifacts and credentials on the controller (`JENKINS_HOME`); the actual workspace (checkout + compiled output) on the agent's local disk, temporary and persisting between builds only on the same node unless wiped. **`agent none`** at the pipeline's top level is a best practice: it forces every stage to declare its own agent explicitly, so nothing can silently fall back to running on the controller. A `post{}` block also needs its own executor context — wrap it in `node('label') { ... }` or it will try (and possibly hang forever) on the controller.

**Prove it:** Attach a real second agent node, label it, route a stage there with `agent { label '...' }`, set executor counts to run two builds concurrently, watch the executor status panel confirm real parallel execution, and verify the built-in/controller node shows 0/0 executors used throughout.

---

## Level 5 — Credentials and Secrets Management

**Capability:** Use the typed credentials store rather than hardcoding secrets; consume credentials safely; scope them by folder; understand masking's real limits.

**Cluster:** The credentials subsystem — credential types, scope/domains, `credentials()`, `withCredentials`, folder isolation, external vaults.

### Teaching

The mental model is **late binding**: your Jenkinsfile never contains the secret, only a *reference* — a credential ID — that Jenkins resolves into the real value at execution time, injects into memory, then discards. The Jenkinsfile you commit is safe to read; the secret lives only in Jenkins' encrypted store (`JENKINS_HOME/credentials.xml`, decrypted using a master key stored separately at `secrets/master.key` — both files must travel together in any backup, and losing the key makes the encrypted file useless garbage).

Jenkins ships five built-in credential types: **username/password**, **secret text** (a single token), **SSH private key**, **secret file** (arbitrary binary/text, written to a temp path), and **certificate** (PKCS#12 keystore). Every credential has a **scope**: **System** (Jenkins internals only — pipelines can't touch it), **Global** (visible to all jobs on the controller, or all jobs in a folder if created there), or **Folder** (visible only inside a specific folder hierarchy — the primary isolation mechanism for multi-team installations). **Domains** further restrict a credential to specific hostnames/URLs within a scope — an advanced, optional refinement.

Two binding mechanisms exist. `credentials()` inside `environment{}` (declarative only) resolves once for the whole pipeline: a secret-text credential yields one variable; a username/password credential yields three (`VAR`, `VAR_USR`, `VAR_PSW`). `withCredentials([...]) { }` (both declarative and scripted) binds credentials only for the duration of the block — the preferred pattern when a secret is only needed for one or two steps, since it minimizes the window of exposure and makes the dependency visible in the code. After binding, Jenkins registers the raw value with a **log masker** that replaces any matching output with `****` — but masking is best-effort, not a security boundary: it's defeated by base64-encoding the secret, splitting it across multiple echoes, or `set -x` printing the command line itself before the shell substitutes it. The real rule is **never let the secret enter the log at all**, masked or not — and never use `set -x` in a shell step with credentials in scope.

**Folder-scoped credentials** (via the Folders plugin) isolate team secrets: a job in `/TeamA/svc` cannot reference a credential defined only in `/TeamB/`. Resolution order when a pipeline looks up an ID: innermost folder first, then ancestor folders, then global — an inner-folder credential *shadows* a global one with the same ID, letting a team override a shared default with their own value without touching anyone else's config.

For sensitive or frequently-rotated secrets, the production pattern is an **external secrets manager** — HashiCorp Vault, AWS Secrets Manager, Azure Key Vault — where Jenkins holds only a short-lived lease token or an IAM-role-backed API call, and the actual secret never persists in `JENKINS_HOME` at all. This matters because Jenkins' built-in store's master key lives on the same disk as the encrypted data — a host compromise defeats both together.

**Prove it:** Store a secret both ways (environment binding and `withCredentials`), confirm masking of the password/token but not the non-secret username, scope a second credential to a folder and verify a job outside that folder cannot reference it (`ERROR: No credentials found`), and write the short note on why secrets must never be echoed, Groovy-interpolated into shell strings (which bakes the literal value into the command before the shell even runs — use single quotes so the *shell* expands it), or hardcoded in the Jenkinsfile (git history is forever; rotate immediately if this ever happens).

---

## Level 6 — Scripted Pipeline and the Groovy Escape Hatch

**Capability:** Know when declarative's schema is insufficient, cross into scripted Groovy deliberately via `script{}`, and understand the CPS execution model well enough to avoid its failure modes.

**Cluster:** Declarative vs. scripted, and CPS — `script{}`, `@NonCPS`, serializability, dynamic stage generation.

### Teaching

Declarative pipeline is the line-cook station: laminated process, schema-validated before anything runs, readable by anyone. **Scripted pipeline** drops the `pipeline{}` wrapper entirely — it's a blank Groovy script calling Jenkins DSL functions (`node`, `stage`, `sh`) directly, with full imperative control (loops, closures, try/catch) but zero pre-validation. Both compile to the same Groovy runtime; the difference is purely what's enforced before execution. `script{}` is the pass-through window: a block inside a declarative `steps{}` where arbitrary scripted-style Groovy is allowed, while everything outside stays schema-checked. Use it for the one thing that genuinely needs imperative logic, and keep it small — a `script{}` block that grows past a screenful is usually a sign the logic belongs in a shared library (Level 7).

The concept most people skip and that causes the strangest bugs: Jenkins applies **CPS (Continuation-Passing Style)** transformation to all pipeline Groovy. This lets a running pipeline suspend at any blocking point (waiting on a shell command, on user `input`, across a controller restart) and resume later — but it requires every object on the call stack at a pause point to be **serializable**. Ordinary Groovy — certain closures, some iterator types, `GString` in some contexts — often is not, and the failure surfaces as a `NotSerializableException` sometimes minutes into a real build, not at compile time. The fix is `@NonCPS`: annotating a method exempts it from CPS transformation, letting it use non-serializable idioms freely — but a `@NonCPS` method cannot call CPS-transformed steps like `sh`/`echo`/`checkout` from inside itself, and must return only a plain serializable value (`String`, `List`, `Map`) back to the CPS context. The pattern is: push Groovy-heavy computation (sorting, filtering, string parsing with closures) into `@NonCPS` helpers, let the CPS context use the returned plain data to drive actual Jenkins steps.

A related, very common bug: **loop variable capture**. Groovy closures capture variables by reference, so a `for (env in list) { stage("Deploy to ${env}") { ... } }` pattern can have every generated stage silently use the *last* value of `env` once the loop finishes, because the stage body's closure wasn't evaluated yet when the loop ran. Fix by assigning a fresh local (`def deployTarget = env`) inside each iteration before using it in any closure.

Dynamic stage generation — computing stage names/count at runtime from a list (e.g., deployment targets read from a config file) — is the canonical legitimate use of `script{}`. Jenkins builds the stage visualization from names it encounters *at runtime*, not from static analysis, so dynamically generated stages do appear correctly in the classic Stage View (though some Blue Ocean/version combinations have a known UI limitation showing a flat graph instead — a display bug, not an execution bug; check the classic view or console log for ground truth).

For error handling, `try/catch/finally` converts a caught exception into a controlled outcome: `currentBuild.result = 'UNSTABLE'` sets the result field and lets execution continue (versus `error()`, which throws and halts execution as a FAILURE unless caught). A `finally` block guarantees evidence (e.g., `junit`) gets published whether or not the try block succeeded.

**Prove it:** Take a declarative pipeline, add a `script{}` block that generates parallel/sequential stages dynamically from a list, add `try/catch/finally` converting a deliberate failure to UNSTABLE instead of FAILURE, then write the justification paragraph — what genuinely needed scripted Groovy, what should have stayed declarative, and what would trigger revisiting the decision.

---

## Level 7 — Shared Libraries: Building a Reusable Pipeline Platform

**Capability:** Author and maintain a versioned shared library so every team's Jenkinsfile shrinks to a handful of lines that delegate to a documented, tested internal product.

**Cluster:** DRYing pipelines across an org — `vars/`, `src/`, `resources/`, `@Library`, trusted vs. untrusted, versioning discipline.

### Teaching

Without shared libraries, every team writes its own Jenkinsfile from scratch, and they drift: Team A remembers unit tests, Team B forgets artifact archiving, Team C hardcodes a credential, Team D has no failure notification. Adding one new mandatory step (a security scan) means touching forty repositories and hoping forty engineers merge correctly. A **shared library** is a versioned Git repository with a conventional layout that centralizes this once. The mindset shift is real: you stop being a pipeline *author* and become a pipeline *platform builder* — your deliverable is a documented, stable API, and your consumers are other engineers.

Layout: **`vars/`** holds global steps — each `.groovy` file becomes a callable identifier matching its filename; Jenkins invokes its `call()` method when the step name appears in a Jenkinsfile. The idiomatic signature is `def call(Map config = [:])`, letting callers pass named arguments (`standardBuild(language: 'java', notify: true)`) that arrive as a `config` map with `config.get('key', default)` for defaults and explicit validation (`error(...)`) for required keys. **`src/`** is a standard Groovy/Java package tree for internal classes — not auto-exposed, imported explicitly, and every class must `implements Serializable` (CPS again — a class instantiated mid-pipeline must survive a checkpoint, and a missing `Serializable` produces a confusing runtime `NotSerializableException` far from the class definition). **`resources/`** holds non-Groovy assets (XML, JSON, shell templates) fetched at runtime via `libraryResource()`. A **`test/`** directory isn't a Jenkins convention but should exist anyway — libraries are testable with JenkinsPipelineUnit or Spock/JUnit, and "a library without tests is a library you're afraid to change."

Loading: `@Library('my-lib@v1.2.0') _` at the top of a Jenkinsfile. The trailing underscore is required Groovy syntax (it tells Groovy you're not assigning the annotation's import to a variable). The `@` ref pins a Git branch, tag, or SHA — **branch refs are mutable** (`@main` follows HEAD and can silently change pipeline behavior on the library maintainer's next push); **tag refs are immutable**. Production discipline: always tag releases with semantic versioning (patch = bugfix, minor = backward-compatible addition, major = breaking change) and always pin consumer Jenkinsfiles to a tag, never `@main`.

**Global trusted libraries** are registered controller-wide by an admin (*Manage Jenkins → Global Pipeline Libraries*) and run outside the Groovy CPS sandbox — full Java API access, more power, more responsibility, so changes should go through PR review by platform engineers only. **Folder-level libraries** are scoped to one Folder item and run in a semi-trusted, sandboxed context, appropriate for team-specific helpers not yet vetted org-wide.

A key design decision: a **template pipeline** — a `vars/` step containing a complete `pipeline{}` block — maximizes standardization but blocks teams from inserting custom stages. **Composable steps** — finer-grained calls (`buildJava()`, `runTests()`) that teams assemble inside their own `pipeline{}` — trade standardization for flexibility. Choose deliberately; don't default into one.

**Prove it:** Build a library exposing a `standardBuild` step in `vars/`, load it in two different application Jenkinsfiles pinned to `@v1.0`, reduce each to a handful of lines, and write a `CONTRACT.md` documenting accepted parameters, defaults, and the versioning policy so consumers know exactly what to expect across upgrades.

---

## Level 8 — Parallelism, Throughput, and Pipeline Performance

**Capability:** Fan work out deliberately to shrink wall-clock time while reasoning precisely about the executor-capacity ceiling that bounds further speedup.

**Cluster:** Making pipelines fast and capacity-efficient — `parallel`, `matrix`, `failFast`, `stash`/`unstash`, `lock`, caching.

### Teaching

A serial pipeline is one chef doing everything sequentially — wall-clock equals the sum of every stage's duration. A parallel pipeline splits the brigade: independent stages run simultaneously across separate agents, and wall-clock collapses toward the *longest single branch*, not the sum. But there's a hard ceiling: the number of free executors is the number of burners. Fan out to eight branches with only five free executors and three branches queue, regaining only as much speed as spare capacity allows. This trade-off — fan-out speed versus executor-fleet cost — is the entire lesson; the syntax is just mechanics in service of it.

The **`parallel`** step takes a map of branch names to closures; all start concurrently subject to executor availability, and the enclosing stage doesn't complete until every branch finishes or `failFast: true` aborts the rest the moment any one branch fails. Set `failFast` when a failure in any branch makes the others pointless (same binary, different platform); omit it when branches carry independent value (optional compatibility tests) — setting it there wrongly aborts useful results alongside the failure. The **`matrix`** directive is declarative sugar over `parallel`: declare named axes and their values (`OS` × `JAVA_VERSION`) and Jenkins generates every combination as a cell, each with its own environment variables injected; an `excludes{}` block prunes combinations you don't need.

Because parallel branches typically run on *different* agents with independent local workspaces, you need an explicit handoff mechanism: **`stash`** zips a file glob from the current workspace into temporary storage on the controller, keyed by name, lasting only for the current build; **`unstash`** retrieves it into another agent's workspace. This is strictly a within-build handoff, never a release artifact store or a cross-build cache — for that, use a real artifact repository (Nexus, Artifactory, S3). Over-stashing (`includes: '**'`, zipping the entire workspace including `node_modules` and `.git`) can saturate controller disk I/O and *slow* the pipeline — be surgical about what the downstream branch actually needs.

The throughput ceiling: `max simultaneous branches = total free executors matching the required label`. Real wall-clock is `max(branch times) + queue_wait(branches that had to wait)` — the gap between the ideal and the measured result is queue wait, visible in the Stage View timing graph or the build queue UI. This is **Amdahl's Law applied to CI**: speedup from parallelism is bounded by available parallel resources, and doubling shard count on a fixed executor fleet eventually yields diminishing (then zero, then negative — coordination overhead) returns.

Contended shared resources — a license server, a single staging environment, a shared test database — need explicit protection even inside a parallel fan-out: the **`lock`** step (Lockable Resources plugin) acquires a named mutual-exclusion lock around just the contended operation, not the entire stage (locking too broadly just serializes the whole fan-out with extra ceremony). **Throttle Concurrent Builds** caps how many instances of a job or category run simultaneously at a coarser, job-level granularity. Neither replaces the other; use `lock` for a specific critical section, throttle for overall job concurrency.

Caching reduces redundant work across builds: agent-local caches (`~/.m2`, `node_modules` outside the workspace) work well on sticky agents; a shared NFS/SMB cache volume trades network I/O and invalidation complexity for portability; pushing built dependencies to an artifact repo once and pulling on subsequent builds is the most robust but adds infrastructure. `stash` is the *intra-build* analog of caching, already covered above.

**Prove it:** Convert a serial test stage into a `matrix`/`parallel` fan-out across several shards with `failFast` enabled, `stash`/`unstash` the compiled build output to each branch, record wall-clock before and after, and identify — by counting matching executors against shard count — the point at which adding more agents stops reducing elapsed time, explaining the bottleneck concretely.

---

## Level 9 — Plugins, Security Hardening, and Day-2 Operations

**Capability:** Run Jenkins safely over years, not just days: authentication delegated to a real identity provider, least-privilege authorization, disciplined plugin hygiene, config-as-code, and a tested disaster-recovery posture.

**Cluster:** Operating Jenkins safely over time — plugin supply chain, auth/authz, script sandbox, agent-controller isolation, JCasC, backup/restore.

### Teaching

Most Jenkins instances start as one person's laptop experiment and grow into the beating heart of every deployment a company makes — while still running the trust model appropriate to day one. Day-2 operations treats Jenkins as critical infrastructure, organized as a **three-layer security onion**: authentication (who are you?), authorization (what can you do?), and execution isolation (what can your code actually touch?) — each layer must hold independently, because failures compound when they stack.

**Authentication** should never be Jenkins' own local user database for a shared instance. Real options: **LDAP/Active Directory** (delegates password checks, imports group membership, access is automatically revoked when the AD account is disabled); **SAML 2.0 / OIDC (SSO)** via an identity provider like Okta or Azure AD (MFA, session policy, and access review all live in the IdP; Jenkins just trusts signed assertions); **API tokens** for scripts/CLIs/service accounts, never username+password. The default "anonymous can read everything" configuration is the very first thing to disable on any shared or internet-facing instance.

**Authorization** determines what an authenticated identity may do. **Matrix-based security** is a grid of users/groups × granular permission bits (Job/Build, Job/Configure, Credentials/Create) — fully auditable from one screen. **Role-based authorization** (Role Strategy plugin) defines named roles (`developer`, `readonly`) with permission sets, assigned to users/groups, scaling better than matrix across many teams. **Folder-based access** nests jobs so a team owns and sees only their folder. The unifying rule is **least privilege**: a developer who only triggers builds doesn't need Job/Configure; a readonly dashboard viewer needs only Overall/Read and Job/Read.

**Script Security and the Groovy sandbox**: pipeline code runs as Groovy on the controller, so without guardrails any Jenkinsfile author could execute arbitrary code with the controller JVM's own privileges. The Script Security plugin checks calls against a method whitelist; a non-whitelisted call (e.g., `Runtime.exec`) is blocked and generates a pending **Script Approval** request an admin must explicitly review. The known failure mode is **over-approving** — admins tired of the queue click "Approve" without reading, which defeats the entire control. The correct discipline: if a pipeline genuinely needs a risky call, move that logic into a trusted shared library rather than accumulating inline approvals.

**Agent-to-controller isolation** (the "remoting channel access control," configured under *Manage Jenkins → Security → Agent → Controller Security*) ensures a compromised or malicious agent cannot read arbitrary controller files or invoke arbitrary controller-side Java. Additional hygiene: run agents as a dedicated low-privilege OS user (never root, never the controller's own user); use Docker/ephemeral agents so each build gets a fresh, uncontaminated container; rotate agent JNLP secrets when a machine is decommissioned or suspected compromised; label agents semantically (`linux-docker`) rather than by hostname, which survives machine replacement.

**Plugins are a supply chain**, not a free lunch — every plugin is code running inside the Jenkins JVM with access to `JENKINS_HOME`, and a plugin CVE is a potential RCE inside your build infrastructure. Discipline: update on a scheduled cadence (not ad hoc), test updates on staging first, read changelogs (silent breaking API changes are common), subscribe to Jenkins security advisories, and maintain a pinned plugin manifest (`plugin-name:version` pairs, not `latest`, in production) so updates are deliberate. Periodically audit: for each installed plugin, does any current pipeline actually use it (`grep` your Jenkinsfile corpus), is it still maintained upstream, does it have open CVEs? Prune the unused ones — plugin sprawl (a hundred-plus plugins accumulated over years) is one of the highest-leverage risks an operator can reduce.

**JCasC (Jenkins Configuration as Code)** expresses the entire controller configuration — security realm, credentials, agent definitions, tool installs, library registrations — as a YAML file read at startup (`JENKINS_HOME/jenkins.yaml`, or a path set via `CASC_JENKINS_CONFIG`). This is the recipe for the instance: a new controller can be provisioned from one file, changes go through pull-request review instead of silent UI clicks, and configuration drift becomes detectable rather than invisible. Never put plaintext secrets in the committed YAML — use `${ENV_VAR}` interpolation injected from a real secrets manager at startup.

**Backup and disaster recovery**: `JENKINS_HOME` is the single source of truth — job configs (if not SCM-backed), build history, the master encryption key (`secrets/`), the encrypted credential store, plugin JARs, node configs. The `secrets/` master key must be backed up with the same care as a private key; without it, `credentials.xml` is unreadable. Backup mechanisms range from filesystem snapshots (fast, complete, point-in-time) to the Thin Backup plugin (scheduled ZIPs with configurable exclusions). The restore runbook, in order: restore `secrets/` first, then `config.xml`/`credentials.xml`/`users/`/`nodes/`, install plugins from the pinned manifest, apply JCasC, restore or re-scan `jobs/`, reconnect agents, run a canary build. **RTO** (recovery time objective — how fast you can restore) should be under an hour for a JCasC-managed, SCM-backed instance; **RPO** (recovery point objective — how much data loss is acceptable) is typically 24 hours for nightly backups. The single most skipped and most important step: **actually test the restore**. An untested backup is a hypothesis, not a guarantee — schedule quarterly restore drills.

**Prove it:** Harden a test instance end to end — least-privilege authorization matrix, audited and pruned plugin set with a pinned manifest, a full JCasC YAML that could rebuild the instance from code, a backup/restore runbook, and a one-page threat model naming the controller, agents, credential store, and plugin supply chain as attack surfaces with a concrete mitigation for each.

---

## Level 10 — Architecting at Scale and Modernization Tradeoffs

**Capability:** Own the strategy — choose a topology, define HA/upgrade/DR posture with explicit targets, and make a defensible, evidence-based call on whether self-hosted Jenkins is still the right tool.

**Cluster:** Owning the strategy — topology options, ephemeral/Kubernetes agents, HA reality, observability, keep-vs-migrate decision framework.

### Teaching

Jenkins is a municipal water system: a single pump house works fine for a small city, but growth forces a real engineering question — second pump house, bigger main, or decentralize? The mistake is never making the choice deliberately, either adding pipes forever or discarding the system on ideology. A single Jenkins controller scales vertically until it hits one of several concrete ceilings: **GC pressure** (large heaps, long pauses stalling the scheduler at the worst moment), **plugin conflict surface** (more plugins, more silent interaction bugs, and a required restart is a site-wide event), **restart blast radius** (a controller restart during active builds kills every team's in-flight work simultaneously), and **JCasC config drift** if configuration isn't codified.

Four topology options exist in practice. **Shared monolith with a large agent fleet** — simple, but catastrophic blast radius; typically stops working gracefully somewhere between 50–200 concurrent builds. **Controller-per-team (federated)** — each team owns its upgrade cadence, plugin choices, and labels, at the cost of N× the operational overhead (N JCasC repos, N upgrade trains, N credential audits). **CloudBees Operations Center** — a commercial layer federating RBAC, licensing, and plugin pinning across team controllers without collapsing them into one instance (verify current features/pricing directly, they change). **Ephemeral agents on Kubernetes** — the modern pattern: the Kubernetes plugin watches the executor queue, provisions a fresh pod per matching build (defined by a `podTemplate`, often multi-container — a build image plus a Docker-in-Docker sidecar), and deletes it on completion. This eliminates the "works on agent-07 but not agent-12" class of bug entirely because every build gets an identical, code-defined environment — agents become cattle, not pets. A cluster autoscaler (or Karpenter) can further scale the underlying node group up and down with pod pressure, so cost tracks actual build load rather than peak-plus-buffer. Most orgs at real scale land between federated controllers and ephemeral Kubernetes agents underneath each.

**High availability for Jenkins is non-trivial** — there is no native active-active controller HA; `JENKINS_HOME` isn't designed for concurrent writes from two processes. The realistic posture is **fast failover, not active-active**: `JENKINS_HOME` on shared durable storage (NFS/EFS/Filestore/Azure Files) so a replacement controller can mount the same filesystem and resume — builds in flight at the moment of failure die and must retry, queued builds recover. Pair this with a regularly tested backup/restore drill (Level 9). CloudBees CI offers a commercial active-HA option for teams where that's a hard requirement — otherwise it's a legitimate argument for migrating off self-hosted Jenkins entirely. The **LTS upgrade cadence** matters architecturally: stay on LTS, pin plugin versions via JCasC, upgrade on a quarterly schedule against a staging controller that mirrors production; drifting more than two or three LTS baselines behind accumulates a security backlog that becomes expensive to unwind.

**Observability at scale** means instrumenting: build queue depth over time (the primary "I need more capacity" signal), build duration by stage (via the Pipeline Steps API or a Prometheus+Grafana integration — where parallelism investment from Level 8 actually pays off), agent utilization (the fraction of provisioned executor-seconds that ran real work — low on permanent agents is pure waste; ephemeral agents solve this by construction, you pay for exactly what's used), and cost attribution (Kubernetes resource labels on pod templates mapped through tools like Kubecost to team/project/pipeline). The full cost model for self-hosted Jenkins is controller compute (small, fixed) + autoscaling node group (variable, tracks load) + the often-underestimated human labor of the platform team maintaining it — factor that headcount honestly.

The **keep-vs-migrate decision** is a business call with explicit criteria, not a religious argument. Arguments for keeping and scaling Jenkins: significant sunk investment in shared libraries encoding your release process (that logic doesn't migrate for free — it gets rewritten); genuinely non-standard pipeline requirements (hardware-in-the-loop testing, air-gapped/regulated environments, unusual credential flows); an operational setup that's already healthy (JCasC, ephemeral agents, a maintained shared library, a real upgrade cadence) — you're evaluating from a position of health, not pain; migrating hundreds of Jenkinsfiles is a real multi-quarter project whose cost may exceed years of continued operation. Arguments for migrating to cloud-native CI (GitHub Actions, GitLab CI, CircleCI): your source is already hosted there and you're fighting webhook/SCM integration maintenance the platform gives away for free; builds are container-based with no special infrastructure access needs; teams want fully self-service pipeline config without a platform team in the loop; HA/scaling/upgrades become someone else's problem, genuinely valuable for a small team; the current instance has accumulated years of undocumented plugin drift and tribal knowledge, and migration doubles as forced debt cleanup.

The most common and costly mistake is the **lift-and-shift migration**: mechanically translating Jenkinsfile stage → Actions job, `sh` → `run`, credentials binding → Actions secrets. This misses that CPS-based Groovy logic (loops, exception handling, shared-library abstractions) has no direct YAML equivalent — you are rewriting logic, not translating syntax; that agent-label routing (GPU/macOS/Windows-specific agents) needs equivalent runner configuration mapped ahead of time; that credential scoping models differ (folder-scoped Jenkins IDs vs. repo/org-scoped Actions secrets, different inheritance rules) with no 1:1 mapping; and that a shared library used by fifty pipelines is not "one thing to migrate" — it's the accumulated logic of every team's release workflow, and each function must be re-implemented and validated in the target system's primitives (composite actions, reusable workflows, orbs) before dependent pipelines can move. Treat the Jenkinsfile as a specification of *behavior*, not a source of syntax — rewrite against the spec, test the output.

The deliverable that forces rigor here is an **Architecture Decision Record (ADR)**: capture the current-state snapshot (controller/agent counts, build volume, plugin count, known pain points) before evaluating anything, state explicit constraints (regulatory, cost ceiling, timeline, team capacity) and weighted evaluation criteria, enumerate options with pros/cons/cost/risk, produce an honest cost model for each (infra + storage + labor, verified against current vendor pricing rather than assumed), state the decision and its accepted tradeoffs, and — critically — name an explicit review trigger (e.g., "revisit if annual cost exceeds $X or outages exceed N/quarter") so the decision doesn't calcify past its shelf life.

**Prove it:** Produce a full ADR for a multi-team org — controller/agent topology with autoscaling ephemeral agents, HA/upgrade/DR posture with explicit RTO/RPO targets, and a clear, evidence-based recommendation (keep-and-scale, migrate, or hybrid) with cost, operational burden, control, and lock-in tradeoffs stated explicitly and sourced from current documentation rather than assumption.

---

## Glossary

**Agent (node)** — A process, on any machine/container, that connects to the controller and executes build steps. "Node" is the broader/older UI term; used interchangeably with "agent."

**Agent directive** — The `agent {}` pipeline/stage block declaring where work runs: `any`, `none`, `label '...'`, `docker {...}`.

**Architecture Decision Record (ADR)** — A version-controlled document capturing a significant architectural choice, its context, options considered, and rationale.

**Artifact archiving** — Copying build outputs into Jenkins' permanent store via `archiveArtifacts`, downloadable for the life of the build record.

**Autoscaling agents** — Agents dynamically provisioned (Kubernetes/cloud plugins) on queue demand and torn down when idle.

**Blue Ocean** — A legacy, now-maintenance-mode visual pipeline UI; a presentation layer over the same underlying build data as the classic Stage View.

**Build / Build number** — A single, sequentially-numbered execution of a job; lifecycle Queued → Running → Finished (SUCCESS/FAILURE/UNSTABLE/ABORTED).

**Build queue** — The ordered list of builds/branches waiting for a free matching executor.

**Build trigger** — What starts a build: manual, SCM poll, webhook, schedule, or upstream job completion.

**Cloud CI** — Hosted competitors (GitHub Actions, GitLab CI, CircleCI) trading operational control for zero server maintenance.

**Console log** — The full ordered record of a build's execution, persisted at `JENKINS_HOME/jobs/<name>/builds/<n>/log`.

**Controller** — The central Jenkins process: UI, scheduling, config storage, `JENKINS_HOME`. Should run zero build steps.

**CPS (Continuation-Passing Style)** — The transformation enabling pipelines to checkpoint/resume across restarts; requires call-stack objects to be serializable.

**Credential scope/domain** — Visibility boundary (System/Global/Folder) and optional host/URL restriction for a stored secret.

**Credentials store** — Jenkins' encrypted secret registry (`credentials.xml` + `secrets/master.key`).

**Declarative pipeline** — The structured, schema-validated `pipeline {}` DSL.

**Ephemeral agent** — An agent (often a container/pod) created for one build and destroyed afterward.

**Executor** — A slot on a node that runs one build at a time; fleet throughput ceiling is the sum across all agents.

**failFast** — Aborts all remaining `parallel`/`matrix` branches the instant one fails.

**Freestyle project** — The original, UI-only Jenkins job type; no pipeline-as-code.

**JCasC (Configuration as Code)** — YAML-driven full controller configuration, enabling reproducible, reviewable provisioning.

**JENKINS_HOME** — The root directory holding all persistent state: jobs, builds, plugins, credentials, secrets.

**Jenkinsfile** — The versioned pipeline definition file committed to a repo.

**JUnit publishing** — The `junit` step parsing JUnit-XML results, driving UNSTABLE marking and trend graphs.

**Label** — A capability tag on a node used for routing via `agent { label '...' }`.

**Matrix** — Declarative syntax generating a full combinatorial set of parallel stages across named axes.

**Multibranch Pipeline** — A job type auto-discovering and building every branch containing a Jenkinsfile.

**@NonCPS** — Annotation exempting a method from CPS transformation; cannot call CPS-transformed steps itself.

**Parallel step** — Runs a map of named branches concurrently, subject to executor availability.

**Pipeline (Workflow)** — The Jenkins feature/plugin suite enabling code-defined, multi-agent, restart-durable CI processes.

**Plugin** — A JAR extending Jenkins; the primary functionality source and the primary operational/security risk surface.

**Post block** — The `post {}` finally-clause with `always/success/failure/unstable/aborted/changed/cleanup` sub-conditions.

**Role-based authorization** — Named roles with permission sets assigned to users/groups; scales better than matrix security.

**Script security sandbox** — Whitelist-enforced Groovy execution; non-whitelisted calls require explicit admin script approval.

**SCM polling** — Periodic Jenkins-initiated check for new commits; simple but laggy and wasteful versus webhooks.

**Shared library** — A versioned Git repo of reusable pipeline code (`vars/`, `src/`, `resources/`) loaded via `@Library`.

**Stage / Step** — A named logical division of a pipeline (column in Stage View) / an individual atomic action within it.

**stash / unstash** — Temporary, single-build file handoff between agents; not a release artifact store.

**Webhook** — An HTTP callback from the SCM host that triggers an immediate build on push, replacing polling.

**when directive** — Conditional stage execution based on branch, expression, or environment, evaluated (by default) before agent allocation.

**withCredentials** — Scoped credential binding limited to the enclosing step block, preferred for narrow exposure.
