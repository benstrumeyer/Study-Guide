# Lesson 2 — Build, Test, Deploy: The Stages and Why Their Order Matters

> **The pipeline is not a bag of scripts you run in any order**: it is a directed conveyor belt where each station hands a verified thing to the next, and a rejection at any station stops the line cold.

**Tier:** Beginner  ·  **Lesson handle:** A hand-drawn or written stage diagram labeling each stage's input, output, the gate between it and the next stage, and one concrete reason that stage's position in the sequence is correct.

---

## Intuition

Picture a professional kitchen during dinner service. The executive chef has divided the work into stations: prep, cook, plate, pass. Mise en place happens at prep — vegetables are cut, proteins are portioned, sauces are reduced. Nothing leaves prep that is not ready. Cook takes the prepped ingredients and applies heat. Plate assembles the finished components into the dish the guest ordered. Pass is the final check where the chef looks at the plate before it leaves the kitchen.

Now notice what the kitchen does **not** do. It does not send a raw, uncut chicken breast directly from the walk-in cooler to the plating station. It does not plate a dish and then send it back to be cooked. It does not skip the chef's final inspection because the cook said it looked good. Each station has a specific input — ingredients in a defined state — and a specific output — ingredients transformed in a specific way. The output of one station is the only acceptable input for the next. And crucially: if a station rejects something, the dish does not proceed. The guest does not receive a half-raw entrée because the cook's station caught a problem.

A CI/CD pipeline is built on exactly this logic. Your source code is the raw ingredients. The build stage is prep and cook combined — it takes source and produces a runnable thing. The test stage is the chef's inspection — it takes the runnable thing and verifies it meets every standard you care about. The deploy stage is the pass and the server runner carrying the plate to the table — it takes the verified thing and places it somewhere real users or downstream systems can reach it. And just like the kitchen, a failed inspection at any station stops the line. You do not deploy code whose tests failed, for the same reason you do not serve a chicken breast the cook flagged as undercooked.

The kitchen analogy carries one more critical insight: the **order of the inspection stations matters economically**. Checking that the garnish is fresh takes two seconds. Plating a full dish takes five minutes. You check the garnish before you assemble the plate, not after, because catching a bad garnish at two seconds is cheaper than catching it after five minutes of assembly work. In pipelines, lint takes thirty seconds and a full end-to-end test suite takes twenty minutes. You run lint first. The fail-fast, fail-cheap principle is not a philosophical preference — it is arithmetic.

---

## What's Actually Happening

### The Canonical Three-Stage Spine

Every CI/CD pipeline, regardless of how many stages it actually has, is built around a three-part spine: **build**, **test**, **deploy**. Understanding each stage as a transformation with a defined input and a defined output is the foundational mental model.

#### The Build Stage

The build stage consumes **source code** — the files in your repository at a specific commit — and produces a **deployable artifact**: a thing that can be run, a thing that is no longer source. For a compiled language like Go or Java, the artifact is a binary or a JAR file. For a containerized application, the artifact is a container image. For a frontend application, the artifact might be a bundle of minified JavaScript, HTML, and CSS in a dist directory. For a Python service that ships as a Docker image, the artifact is that image, which encapsulates the Python runtime, the dependencies, and the application code together.

What the build stage does not do is run your code in a way that validates its behavior. It transforms source into a runnable form. The fact that a build succeeds tells you the source is syntactically coherent enough to compile or package — nothing more. A Java program can compile cleanly and still throw a NullPointerException at runtime. A container image can be built successfully and still crash on startup because an environment variable is missing.

The build stage often includes a sub-step that many teams treat as almost synonymous with building: dependency installation. Before you can compile or bundle, you need the libraries your code depends on. Fetching and installing those dependencies is part of the build stage, not a separate stage in the canonical spine, though in practice pipelines often call it out as a distinct step.

Linting and static analysis sit at an interesting boundary. Many teams run a fast linting step before or alongside the compile step, treating it as the very first gate — something so cheap that it runs before anything else. Whether you call that part of "build" or a separate "lint" stage is less important than the principle: put it early because it is cheap and catches a class of errors (style violations, obvious type errors, undefined variables) that would waste time if caught later.

#### The Test Stage

The test stage consumes the **artifact produced by the build stage** and produces **evidence of correctness**: a test report, a coverage measurement, a set of exit codes that say "all assertions passed." The test stage does not rebuild the source. It takes the thing that was built and verifies that the thing behaves as expected.

This is not a detail — it is a foundational discipline. If the test stage silently rebuilds the source before running tests, you have broken the chain of evidence. The thing that passed tests might not be the same thing that was built. Differences in the build environment, timing, a dependency that resolved differently on the second build — any of these can produce a different artifact. Rung 4 of this ladder is entirely about this discipline: "build once, promote many." For now, the important seed is: the test stage should receive the build artifact, not rebuild it.

Within the test stage, there is a spectrum of sub-stages, and their order matters for the same fail-fast reason. A typical ordering from cheapest-and-most-likely-to-catch-errors to most-expensive looks roughly like this:

- **Unit tests**: Exercise individual functions or classes in isolation, with all external dependencies (databases, network calls) replaced by fakes. Fast — often a full unit suite runs in under a minute. Failures here are highly attributable: a specific function broke in a specific way.
- **Integration tests**: Exercise multiple components together, often with a real (but ephemeral, test-only) database or message queue. Slower — seconds to minutes. Failures here indicate a contract between components is broken.
- **End-to-end (E2E) tests**: Drive the full system through its public interface — often a real browser hitting a real running instance of the application. Slow — minutes to tens of minutes. Failures here indicate a user-visible behavior is broken.

The reason you run unit tests before E2E tests is not snobbery about test quality. It is economics. If a function returns the wrong value, a unit test will catch that in seconds. An E2E test might also catch it, but only after spinning up a full environment, navigating to the right screen, and waiting for the test runner. Running the slow test first would waste all that time discovering a bug the fast test would have caught immediately.

```mermaid
flowchart TD
    A[Artifact from build stage] --> B["Unit tests<br/>(~2m, high failure rate)"]
    B -->|pass| C["Integration tests<br/>(~8m, medium failure rate)"]
    C -->|pass| D["E2E tests<br/>(~20m, low failure rate)"]
    B -->|fail| X[Stop, report failure]
    C -->|fail| X
    D -->|fail| X
    D -->|pass| E[Test stage passes]
```

*Cheapest and most-likely-to-fail checks run first, so a fast test catches what an expensive one would have caught anyway, only slower.*

Other checks that often live in or around the test stage include security scanning (checking your dependencies for known vulnerabilities), code coverage thresholds (failing if your tests cover less than a defined percentage of your code), and contract tests (verifying that two services agree on each other's API shapes). Each of these has a cost and a failure likelihood, and those two numbers together determine where in the sequence it belongs.

#### The Deploy Stage

The deploy stage consumes the **verified artifact** — the thing that was built and then passed all tests — and places it somewhere real. That "somewhere real" is an environment: a development environment, a staging environment, a production environment. Deploying means updating a server, pushing to an artifact registry and triggering a rollout, writing to an object store and invalidating a CDN cache, or any number of environment-specific mechanics.

The deploy stage is often the most mechanically varied stage across organizations, because what "deploy" means depends entirely on the infrastructure. But its logical position in the sequence is not negotiable: it comes after testing, not before, not concurrently.

A common misunderstanding among people new to pipelines is treating the deploy stage as "just another step" — as if it is equivalent in risk to running lint. It is not. Deploy is the stage that changes the state of a real environment. A failed deploy can leave an environment in a partial state. A successful deploy to production that ships a broken binary affects real users. The gate before deploy is the most important gate in the pipeline.

### Gates: Where the Line Stops

A gate is the mechanism by which a failed stage prevents the next stage from running. In practice, a gate is usually just an exit code: if a stage's process exits with a non-zero exit code, the pipeline runner treats the stage as failed and stops. It does not proceed to the next stage. It marks the pipeline as a red build and notifies whoever needs to know.

This is worth making explicit because it is so simple that people sometimes look past it. There is no magic. The build step runs a compiler; if the compiler exits non-zero, the stage fails. The test step runs a test runner; if the test runner exits non-zero because assertions failed, the stage fails. The deploy step runs a deployment script; if the script exits non-zero because the deployment failed, the stage fails. Gates are just the convention that a non-zero exit code means "stop here."

What gates prevent is equally important to state plainly:

- If the build fails, **there is nothing to test**. You cannot run tests against source code that did not produce a runnable artifact. The gate after build ensures you do not attempt this.
- If the tests fail, **there is nothing safe to deploy**. You have evidence that the artifact does not behave correctly. The gate after test ensures you do not push broken code to an environment.
- If the deploy to staging fails, **there is nothing to promote to production**. You have evidence that the artifact cannot be successfully installed in an environment resembling production. The gate after staging deploy ensures you do not attempt production.

Gates make the pipeline an automated quality enforcer rather than an automated task runner. Without gates, a pipeline is just a sequence of scripts that all run regardless of what happened before — which is almost worse than nothing, because it gives the appearance of rigor without the substance.

```mermaid
flowchart TD
    Build[Build stage] -->|exit 0| Test[Test stage]
    Build -->|non-zero| Stop1[Pipeline stops<br/>red build, nothing to test]
    Test -->|exit 0| Deploy[Deploy stage]
    Test -->|non-zero| Stop2[Pipeline stops<br/>red build, nothing safe to deploy]
    Deploy -->|non-zero| Stop3[Pipeline stops<br/>red build, nothing to promote]
    Deploy -->|exit 0| Green[Green build]
```

*A non-zero exit code at any stage halts the line, exactly the gate an inspection station enforces in the kitchen.*

### The Fail-Fast, Fail-Cheap Economy

The fail-fast principle has two parts that are easy to conflate but are distinct:

**Fail fast** means catching failures as early in the pipeline as possible — ideally in the first stage, ideally in the first step of the first stage. The earlier a failure is caught, the less time was spent on work that was going to be discarded anyway. If lint catches a syntax error in thirty seconds, you have not paid the sixty-second compile time, the three-minute unit test run, the ten-minute integration test run, or the twenty-minute E2E run that would also have failed.

**Fail cheap** means that the checks most likely to fail should run when the cost of running them is lowest. A lint check is cheap to run and, for teams that don't run it locally, catches a surprisingly high fraction of trivial errors. Compile catches type errors and other syntactic problems. Unit tests catch logic errors in individual components. These checks have low running cost and high failure rate — they should run first. E2E tests have high running cost and relatively low failure rate (most of the time, when unit and integration tests pass, E2E passes too) — they should run last.

This is not just about wall-clock time for a single developer waiting on a result. It is about compute cost across all the developers on a team, all day, every day. If you have forty engineers, each pushing three commits a day, and each pipeline run is forty-five minutes because you front-load E2E tests, you are burning forty-five engineer-minutes per push discovering bugs that a two-minute lint-and-compile would have caught. Over a year, the accumulated waste is staggering.

The economic framing also explains why teams sometimes add steps that seem redundant. Running both a fast lint and a slower static analysis tool makes sense if they catch different classes of errors: the fast tool runs first and catches the obvious problems, the slower tool runs after and catches the subtle ones. You pay the cost of the slower tool only when the fast tool said things look okay.

### Stages Are a Spectrum, Not a Binary

The canonical three stages — build, test, deploy — are a conceptual skeleton, not a prescription. Real pipelines often have five, eight, or twelve named stages, or group the three canonical stages into finer-grained steps. There is no rule that says "you must have exactly three stages."

What you are actually building when you design a pipeline is a sequence of named checkpoints, each with a defined input, a defined output, and a gate. Whether you call the first three checkpoints "install dependencies," "compile," and "run lint" or lump them all into "build" is a matter of taste and observability. The key question is: when the pipeline fails, can you tell which checkpoint caught the failure? If a monolithic "build" stage fails and you cannot tell whether it was a dependency resolution error, a compile error, or a lint violation, your stage boundaries are too coarse.

On the other side, stages that are too fine-grained create overhead: each stage transition costs setup time (checking out code, restoring caches, pulling the runner environment), and a pipeline with thirty nano-stages might run slower than a sensible pipeline with eight stages because of transition overhead alone.

The right granularity is: fine enough that a failure is attributable to a specific, actionable problem, and coarse enough that transition overhead does not dominate runtime.

Some stages can also run in **parallel**. If you have three independent test suites — a unit suite, a security scan, and a visual regression suite — that all take the same artifact as input and do not depend on each other's output, you can run them simultaneously and wait for all three to pass before allowing the deploy stage to proceed. This is a preview of rung 5 of this ladder, which covers parallelism and caching as techniques for a fast pipeline. For now, the takeaway is that "sequence of stages" is the default shape, but stages that have the same input and no shared output can be fanned out.

### The Chain of Evidence: A Seed

There is a principle that matters deeply and that rung 4 covers in full, but you should plant it now because it affects how you think about stage design from the start.

The artifact that runs in production should be the exact artifact that passed your tests. Not a rebuilt version of the same source at the same commit — the same artifact, provably. If the deploy stage rebuilds the application from source before deploying it, you have lost the chain of evidence. The tests were evidence about a specific binary. A rebuild might produce a different binary because a dependency version resolved differently, the build environment has a different toolchain version, or some build step is nondeterministic.

In a well-designed pipeline, the build stage produces an artifact — say, a container image identified by a specific digest — and stores it somewhere (an artifact registry). The test stage pulls that exact artifact by its digest and runs tests against it. The deploy stage pulls that same exact artifact by its digest and deploys it. Every downstream stage refers to the artifact by its immutable identifier. Nobody rebuilds.

```mermaid
flowchart LR
    Build["Build stage<br/>produces sha256:abc123"] --> Registry[("Artifact registry")]
    Registry -->|pull by digest| Test["Test stage<br/>tests sha256:abc123"]
    Registry -->|pull by digest| Deploy["Deploy stage<br/>deploys sha256:abc123"]
```

*The same digest travels through every stage, so the thing that passed tests is provably the thing that ships.*

This does not need to be fully solved at rung 2. But design your stage boundaries so that there is a clear "what was built" output that travels through the pipeline. The habit of treating each stage as a transformation with a persistent, identifiable output is what makes that discipline natural later.

---

## The Workflow (Copy This)

This is the process for designing the stage sequence of a new pipeline, or auditing an existing one.

1. **List every action the pipeline needs to take**, without worrying about order. Write each action as a one-liner: "run lint," "compile the binary," "run unit tests," "run integration tests against a real database," "build the Docker image," "run E2E tests," "push the image to the registry," "deploy to staging," "run smoke tests against staging," "deploy to production."

2. **Classify each action by cost** — roughly how long does it take when it runs? Use buckets: seconds (under one minute), short (one to five minutes), medium (five to twenty minutes), long (over twenty minutes).

3. **Classify each action by failure likelihood** — how often does this action catch a problem, out of all the times it runs? Use buckets: high (catches failures frequently, perhaps daily), medium (catches failures occasionally, perhaps weekly), low (rarely catches anything but is a critical backstop).

4. **Identify dependencies** — which actions require the output of a prior action? Compile requires dependencies to be installed. Unit tests require the compiled binary. E2E tests require the built container image to be running. Draw these dependency arrows.

5. **Order the actions** using three rules: (a) dependencies first — an action cannot run before the actions it depends on; (b) cheapest-and-most-likely-to-fail first among actions at the same dependency level; (c) actions with no shared dependencies and the same input can run in parallel.

6. **Name the stage boundaries** — group actions into stages at the points where a failure in one action should stop a class of subsequent actions. Build-related actions form the build stage. Verification actions form the test stage. Promotion actions form the deploy stage.

7. **Label each stage with its input and output**: what does this stage receive, and what does it produce that the next stage will consume? If you cannot name both, the boundary is unclear.

8. **Mark the gates**: where does a failure in this stage prevent the next stage from running? Every stage boundary should be a gate.

9. **Write out the sequence** in order, with gates marked. Review it against the fail-fast principle: could any slow action be preceded by a faster action that catches most of the same failures?

10. **Identify the chain-of-evidence artifact**: what is the thing that build produces and that test and deploy both consume by identity? Name it explicitly. If there is no such thing, the pipeline is rebuilding between stages and the chain is broken.

---

## Produce the Artifact

The handle for this lesson is a stage diagram. Here is the template. Fill in every cell for your actual pipeline.

```
Pipeline Stage Diagram
======================

STAGE 1 — Build
  Input:    Source code at commit <SHA>
            Dependency manifest (e.g., go.mod, package.json, pom.xml)
  Steps:    1. Install dependencies
            2. Run lint / static analysis           [cost: ~30s, failure rate: high]
            3. Compile / bundle                     [cost: ~60s, failure rate: medium]
  Output:   Deployable artifact (e.g., binary at bin/app, image digest sha256:abc123)
  Gate:     Any step exits non-zero → pipeline stops. Test stage does not run.
  Why here: Cheapest checks (lint) run before more expensive ones (compile).
            If lint fails, we skip 60s of compile. No artifact = nothing to test.

  ↓  GATE: artifact produced and stored  ↓

STAGE 2 — Test
  Input:    Artifact from Stage 1 (referenced by identity, not rebuilt)
  Steps:    1. Unit tests                           [cost: ~2m, failure rate: high]
            2. Integration tests                    [cost: ~8m, failure rate: medium]
            3. Security / dependency scan           [cost: ~3m, failure rate: low]
            4. E2E / acceptance tests               [cost: ~20m, failure rate: low]
  Output:   Test report, coverage summary, scan results, all-green exit code
  Gate:     Any step exits non-zero → pipeline stops. Deploy stage does not run.
  Why here: Verification must follow build; evidence is about the built artifact.
            Unit tests run before E2E: catching a logic error in 2m beats 20m.

  ↓  GATE: all verification steps passed  ↓

STAGE 3 — Deploy (to Staging)
  Input:    Artifact from Stage 1 (same digest, pulled from registry)
  Steps:    1. Pull artifact by digest
            2. Apply environment config for staging
            3. Update deployment target
            4. Run smoke tests
  Output:   Running instance of artifact in staging environment
  Gate:     Smoke tests fail or rollout fails → pipeline stops. Production deploy
            does not run.
  Why here: Must verify the artifact can actually run in a real environment before
            touching production. Staging is where surprises surface before they
            affect users.

  ↓  GATE: staging deploy healthy  ↓

STAGE 4 — Deploy (to Production)
  Input:    Artifact from Stage 1 (same digest)
  Steps:    1. Pull artifact by digest
            2. Apply environment config for production
            3. Update deployment target (with rollout strategy)
            4. Post-deploy health check
  Output:   Running instance of artifact in production environment
  Gate:     Health check fails → pipeline marks red, rollback triggered.
  Why here: Final stage, gates from all prior stages passed; this is the only
            stage that touches live user traffic.

===

Stage position justification examples:
- Lint (Stage 1, Step 1): 30 seconds, catches ~40% of failures. Placed before
  compile (60s) so the common case of a typo-style error costs 30s, not 90s.
- E2E tests (Stage 2, Step 4): 20 minutes, catches <5% of failures not already
  caught by prior steps. Placed last in test stage so the 20-minute cost is only
  paid when all faster checks have passed.
- Staging deploy (Stage 3): Placed before production because environment-specific
  config errors surface here without affecting real users.
```

For each stage you have, fill in: input, steps with cost and failure-rate estimates, output, gate condition, and one-sentence justification for the stage's position. The position justification forces you to articulate why this stage cannot run before the one preceding it, and why it should not run after the one following it.

---

## Pitfalls

**Pitfall 1: Slow tests before fast ones**

The tell: your pipeline runs E2E tests or a slow integration suite before unit tests. A developer pushing a trivial function change waits twenty-five minutes to learn there was a missing import.

Fix: Audit each test step and sort by execution time, ascending. Every step that is slower than the next step should be examined: does it catch failures the faster step would also catch? If yes, move it after. If it catches distinct failures, accept the order but add a comment explaining why.

**Pitfall 2: Treating deploy as "just another step" with no gate**

The tell: the deploy step runs regardless of whether prior steps succeeded, or the pipeline has no concept of a gate — it runs all steps sequentially and reports "pipeline complete" even when steps failed.

Fix: Make the gate explicit. Every CI system provides a way to fail a pipeline on non-zero exit codes and to mark subsequent stages as skipped or blocked. Verify your configuration actually does this; do not assume. Run a test where you deliberately break a test assertion and confirm that the deploy step does not run.

**Pitfall 3: A stage that rebuilds what the prior stage produced**

The tell: the deploy stage runs `docker build` again from source, or the test stage re-runs `npm run build` before running `npm test`. The artifact that was built in the build stage is not passed to downstream stages.

Fix: The build stage should store its artifact (push to a registry, upload to artifact storage, pass as a pipeline artifact). Downstream stages should retrieve that stored artifact by its identifier. The deploy stage should pull the image by digest, not rebuild it. If you cannot point to the specific artifact that was tested, the chain of evidence is broken.

**Pitfall 4: No clear input and output per stage, so failures are unattributable**

The tell: a monolithic "CI" stage runs install, compile, lint, unit tests, integration tests, E2E tests, and deploys all in one block. When it fails, the log is hundreds of lines and the failure reason requires archaeology to find. Developers treat the pipeline as a black box.

Fix: Break the monolith at meaningful checkpoints. Each checkpoint should have a name that describes the transformation it performs and should produce observable output (a file, an exit code, a test report) that can be inspected independently. When a developer sees "Stage 2 / Step 3 — Integration Tests: FAILED," they know exactly where to look.

**Pitfall 5: Over-stuffing one stage with unrelated concerns**

The tell: a single "test" stage runs unit tests, builds documentation, generates an OpenAPI spec, uploads artifacts to an S3 bucket, and sends a Slack notification. When it fails, the reported failure might be a Slack API timeout — completely unrelated to whether the code is correct.

Fix: Stages should be coherent. Group actions that share the same purpose and the same input. Notifications, documentation generation, and artifact publishing are not verification steps; they should be their own stages with their own gates (or post-pipeline steps that run regardless of outcome, which some systems support). A stage failure should mean "the code did not meet this quality standard," not "some side effect we attached to this stage encountered an infrastructure hiccup."

**Pitfall 6: Gates that exist on paper but are bypassed in practice**

The tell: the pipeline has a "deploy" gate requiring tests to pass, but there is an emergency bypass procedure that everyone uses routinely — or the gate is a manual approval step that gets rubber-stamped by whoever is on-call without actually reviewing the test results.

Fix: Gates are only as strong as the process that enforces them. Automated gates enforced by exit codes are stronger than manual approvals enforced by social norms. If your emergency bypass is used more than once per quarter, investigate why — the gates may be too slow, too noisy, or too fragile, and the fix is improving the gates, not routinely skipping them.

---

## Terms Used

- **Stage**: A named group of steps in a pipeline that together perform one phase of the build-test-deploy process. Each stage has a defined input and output and is separated from the next by a gate.

- **Step**: A single command or action within a stage — for example, running `go build`, executing `npm test`, or pushing a Docker image. Steps run sequentially within a stage unless explicitly parallelized.

- **Gate**: The mechanism by which a failed stage prevents subsequent stages from running. In practice, a gate is typically the rule that a non-zero exit code from any step marks the stage as failed and stops the pipeline.

- **Build stage**: The first canonical pipeline stage, which consumes source code and produces a deployable artifact. Success means the source compiles or packages without error; it does not mean the artifact behaves correctly.

- **Test stage**: The second canonical pipeline stage, which consumes the build artifact and produces evidence of correctness — test reports, coverage measurements, scan results. Success means the artifact passed all defined quality checks.

- **Deploy stage**: The third canonical pipeline stage, which consumes the verified artifact and places it in a target environment. Success means the artifact is running and reachable in that environment.

- **Fail-fast**: The pipeline design principle that failures should be caught as early in the pipeline as possible, minimizing the work done before a failing change is identified.

- **Exit code**: The numeric value a process returns to its caller when it finishes. By convention, 0 means success and any non-zero value means failure. Pipeline runners use exit codes to determine whether a step or stage passed.

- **Artifact**: The deployable output of the build stage — a binary, a container image, a bundle of static files, or any other form the application takes that can be placed in an environment and run.

- **Red build**: A pipeline run that failed — one or more stages exited non-zero. A red build means no further stages ran past the point of failure.

- **Green build**: A pipeline run in which all stages passed — every step in every stage exited zero. A green build is evidence (not a guarantee) that the artifact meets the quality standards encoded in the pipeline.

- **CI/CD pipeline**: The automated, commit-triggered sequence of stages that carries a code change through build, verification, and deployment on a clean, reproducible environment.

- **Trigger**: The event that starts a pipeline run. Typically a push to a branch or a pull request open/update event in the version control system.

- **Clean environment**: A pipeline execution environment that starts fresh for each run, without state left over from prior runs. Ensures reproducibility and prevents "works on my machine" failures.

- **Deployable artifact**: The output of the build stage in a form that can be placed in an environment and run — a self-contained unit that does not require source code or build tools to execute.

- **Chain of evidence**: The guarantee that the artifact tested in the test stage is the same artifact deployed in the deploy stage, identified by an immutable reference like a content digest.

- **Parallelization**: Running multiple pipeline steps or stages simultaneously when they have the same input and do not depend on each other's output, reducing total wall-clock time.

---

## Going Deeper

**Read:**
- The Wikipedia entry on "Continuous integration" covers the conceptual history of why automated build-and-test pipelines emerged, which provides useful context for understanding why the stage ordering conventions developed the way they did.
- The book *Continuous Delivery* by Jez Humble and David Farley (chapters 2–5 in particular) covers the deployment pipeline concept in depth, including the discussion of commit stages, acceptance stages, and the economics of stage ordering. It is the foundational text for this material.
- The Google SRE book's chapter on release engineering discusses what "verified" means at scale and how artifact provenance connects to the trust you can place in a green build.

**Practice:**
- Take any existing pipeline you have access to — a GitHub Actions workflow, a GitLab CI file, a Jenkins pipeline — and produce the stage diagram from the "Produce the artifact" section above. Fill in every row. You will likely find at least one stage whose input or output you cannot name precisely, or one stage ordering choice you cannot justify. That is the diagnostic value.
- Deliberately introduce a failure at each stage — break a test assertion, introduce a syntax error, make a deploy command fail — and verify that the pipeline stops at the gate and does not proceed to the next stage. If it proceeds anyway, you have a broken gate.
- Time each stage of a pipeline you control. Plot them on a timeline. Identify the slowest stage and ask: is there a cheaper check that catches most of the same failures, which could run before it?

**Bridge to Rung 3 — Pipeline as Code:**

Rung 3 asks: where does the pipeline itself live? The answer is that the pipeline configuration — the ordered list of stages, the commands each stage runs, the gate conditions, the environment variables — should live as a file in your repository, beside the application code, version-controlled the same way. This has consequences that are easy to underestimate: it means the pipeline is reviewable in pull requests, it means changes to the pipeline are auditable in the git log, it means the pipeline for a feature branch can differ from the pipeline for the main branch, and it means you can roll back a pipeline change by reverting a commit. Rung 3 covers all of this — what the file looks like, what belongs in it, what must be kept out of it (secrets, environment-specific values), and how branch-awareness works. The mental model from rung 2 — stages, inputs, outputs, gates — is the content the pipeline-as-code file encodes. Rung 3 is about where that encoding lives and what that choice implies.
