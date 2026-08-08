# Rung 1 — The Pipeline as a Conveyor Belt: Automating the Path to Production

> **The premise**: A CI/CD pipeline is an automated, commit-triggered sequence that carries a change through build, test, and deploy on a clean controlled machine — replacing the error-prone manual release ritual and reporting a single, trustworthy pass/fail verdict.

**Tier:** Beginner  ·  **Lesson handle:** An annotated run log marking trigger / checkout / build / test / verdict — drawn from a real pipeline run of your own project, with one passing push and one deliberately broken push narrated line by line.

---

## Intuition

Picture the baggage system at a large international airport.

You walk up to the check-in counter, hand over your bag, and the agent slaps a barcode tag on the handle. That tag is your commit hash — a unique identity for this particular bag at this particular moment. Then the bag disappears through a rubber curtain and onto a conveyor belt. What happens next has nothing to do with you. The belt carries the bag through an X-ray machine, past a weight-and-dimension check, through a sorting junction that reads the barcode and routes it toward the correct gate, and eventually onto the plane's hold — or it gets pulled off the line and a red light flashes somewhere upstream.

You did not carry the bag to the gate yourself. You did not skip the X-ray because you were running late. You did not load it into the wrong plane because you misread the gate number. Every bag travels the same automated path, checked by the same machines, in the same order, every single time — whether the passenger is a nervous first-timer or a seasoned road warrior. The outcome is consistent and auditable.

A CI/CD pipeline works the same way. You push a commit to your repository. That push is the moment you hand the bag to the agent. The pipeline picks up the commit, carries it through a defined sequence of automated steps — compile, test, maybe deploy — and reports back a single verdict: green (the bag made the plane) or red (it got pulled off the line at step N for reason R). You did not do those steps manually. You did not forget one of them because it was late on a Friday. The sequence ran the same way it ran for your teammate's commit yesterday and the way it will run for your commit next month.

The power is not the individual steps. You could run `npm install && npm test` in your terminal yourself. The power is the *consistency*, the *independence from your local machine*, and the *automatic trigger* — the moment you push, the belt starts moving, whether you remember to kick it off or not.

---

## What's Actually Happening

### An event triggers everything

A pipeline does not run on a schedule. It runs because something happened. The most common trigger is a push to a branch or a pull request being opened. Some pipelines also trigger on tags, on a schedule, or on a manual button-click — but for beginner purposes, think: *push to the repository → pipeline starts*.

That trigger is a contract. "Every time code lands here, we verify it." The moment you establish that contract, you stop relying on a human remembering to do the verification. The machine takes over the memory work.

### The clean-machine principle

This is the single most important concept at rung 1, and the one most beginners underestimate.

When the pipeline runs, it does not run on your laptop. It runs on a *runner* — a separate machine (often a container or a virtual machine) that the CI system spins up fresh for this particular run. That machine:

- Has a known, fixed operating system and toolchain version.
- Has no files on disk except what the pipeline explicitly puts there.
- Has no environment variables set except what the pipeline explicitly injects.
- Has no credentials, no SSH keys, no `~/.npmrc` with your personal token — unless the pipeline explicitly provides them.
- Is discarded after the run. The next run gets a new, clean machine.

This is intentional. The goal is *reproducibility*. If the build passes on a fresh machine with only what you've explicitly declared, you have strong evidence the build will pass anywhere — on a colleague's machine, on a production server, on a machine provisioned a year from now.

Now you see why "works on my machine" is not evidence of anything. Your machine has years of accumulated state: packages you installed globally months ago, an older Node version you never upgraded, a `.env` file you created once and forgot about, a file you edited but never committed. The pipeline has none of that. The pipeline is an honest witness.

### Anatomy of a pipeline run: seven beats

Every CI/CD pipeline, regardless of the tool — whether it lives in a YAML file in a `.github/workflows/` directory, a `Jenkinsfile`, a `.gitlab-ci.yml`, or a `bitbucket-pipelines.yml` — executes the same conceptual sequence. The names differ; the pattern does not.

**Beat 1 — Trigger.** The repository receives an event (a push, a PR open, a tag). The CI system reads the event and decides whether any pipeline definition matches. If yes, it queues a run.

**Beat 2 — Runner allocation.** The system provisions a clean runner. For hosted CI services, this is automatic and invisible — you never think about the machine. For self-hosted runners, someone on your team has set them up in advance. Either way, by the time your pipeline's first step runs, it is on a fresh, isolated environment.

**Beat 3 — Checkout.** The runner clones or fetches your repository at the exact commit that triggered the run. This is not a shallow guess — it is the precise tree at that SHA. The pipeline is operating on the code as it exists at the moment of the push, nothing more, nothing less.

**Beat 4 — Install / prepare.** The pipeline installs dependencies. This is the `npm install`, `pip install -r requirements.txt`, `go mod download`, `bundle install` step — whatever your project needs. On a clean machine, this step cannot be skipped. There is nothing pre-installed.

**Beat 5 — Build.** If your project has a compilation or transpilation step — compiling TypeScript to JavaScript, compiling Rust to a binary, running a code generator — it happens here. Projects with no compilation step (a pure Python script, a bash utility) may skip this beat entirely, but it is still worth thinking of it as a distinct phase.

**Beat 6 — Test.** Automated tests run. Unit tests, integration tests, linters, type-checkers — whatever your project has configured. This is the heart of CI: the machine verifies that the change is behaviorally correct according to the suite you've written.

**Beat 7 — Report.** The pipeline emits a verdict. Green: every step exited cleanly. Red: some step exited with a failure, and the run stopped (or continued gathering failures, depending on your configuration). The verdict is posted back to the pull request or branch, visible to the whole team.

```mermaid
flowchart TD
    A["Beat 1<br/>Trigger"] --> B["Beat 2<br/>Runner allocation"]
    B --> C["Beat 3<br/>Checkout"]
    C --> D["Beat 4<br/>Install / prepare"]
    D --> E["Beat 5<br/>Build"]
    E --> F["Beat 6<br/>Test"]
    F --> G["Beat 7<br/>Report"]
```

*The names differ across tools, but every pipeline moves through the same seven beats.*

### Exit codes drive the verdict

Every step in a pipeline is ultimately a shell command or script. When a command finishes, it exits with a number. Exit code zero means success. Any non-zero exit code — 1, 2, 127, 255, anything except zero — means failure.

The pipeline runtime watches these exit codes. The moment it sees a non-zero exit, it marks that step as failed and (by default) stops the run. It does not proceed to the next step. It does not run the deploy step if the tests failed. The line stops.

This is the fail-fast principle in its simplest form. You do not spend time running expensive later steps when a cheap earlier step has already told you the change is broken. The X-ray machine stops the bag before it even reaches the gate-routing junction.

Understanding exit codes also explains why poorly written scripts can fool a pipeline. A script that catches all errors and always exits zero will look green even when something inside went wrong. The pipeline trusts the exit code. If your script lies about its exit code, the pipeline will believe the lie.

```mermaid
flowchart TD
    S["Step runs"] --> X{"Exit code?"}
    X -->|"0"| N["Proceed to next step"]
    X -->|"non-zero"| R["Mark step failed<br/>stop the run"]
    N --> S2["Next step runs"]
    S2 --> X2{"Exit code?"}
    X2 -->|"0"| V["VERDICT: GREEN"]
    X2 -->|"non-zero"| R
    R --> D["VERDICT: RED"]
```

*One non-zero exit code halts the line — the deploy step never even gets scheduled.*

### The feedback loop

The feedback loop is what makes CI valuable. Without a pipeline, the feedback loop for "is this change broken?" might be: merge the code, deploy to a server, wait for someone to notice, file a bug, trace back to the commit that caused it — hours or days after the merge. With a pipeline, the loop is: push the commit, wait a few minutes, see green or red *before* the code goes anywhere.

```mermaid
flowchart LR
    subgraph Without["Without a pipeline"]
        direction LR
        W1["Merge"] --> W2["Deploy to server"] --> W3["Someone notices"] --> W4["File a bug"] --> W5["Trace to commit<br/>(hours/days later)"]
    end
    subgraph With["With a pipeline"]
        direction LR
        P1["Push commit"] --> P2["Wait minutes"] --> P3["See green or red<br/>before code goes anywhere"]
    end
```

*Same problem, found in minutes instead of days — while the author still remembers the change.*

The earlier you find a problem, the cheaper it is to fix. A failing test caught at push time is a matter of looking at the diff you just wrote and fixing it immediately. The same bug caught in production is a matter of a rollback, a hotfix, a post-mortem, and possibly an incident report.

CI pipelines are not about automation for automation's sake. They are about moving the discovery of problems as early in the lifecycle as possible, while the person who introduced the problem still has the context to fix it quickly.

### The gap between local and CI

If CI is a clean machine with only what you declared, then any undeclared dependency is a potential gap. Common sources of "it passed locally but failed in CI":

- **A package installed globally on your machine** but not listed in the project's dependency file. The pipeline has no global packages.
- **An environment variable set in your shell profile** but not in the pipeline's environment. The pipeline's environment is empty except what you explicitly provide.
- **A file you edited but did not commit.** The pipeline checks out the exact committed tree. Your local edits do not exist on the runner.
- **A different language or runtime version.** Your laptop runs the version you installed two years ago. The pipeline runner uses whatever version is in its image. If those differ, behavior can differ.
- **Operating system differences.** Your laptop is macOS. The runner is Linux. File paths, case sensitivity, and available system tools differ.

None of these are bugs in CI. They are CI doing its job — exposing that your project had hidden assumptions about the environment. The clean machine is the honest mirror.

### What a pipeline is not

A pipeline is a *pattern*, not a product. GitHub Actions, GitLab CI, CircleCI, Jenkins, Buildkite, Drone, and dozens of other tools all implement this pattern. They differ in syntax, hosting model, and pricing. But the underlying structure — trigger, clean runner, defined sequence of steps, exit-code-driven verdict — is the same everywhere.

When a beginner says "I need to learn GitHub Actions," what they really need to learn is *CI pipelines*, and then learn how GitHub Actions expresses them. If they only learn the tool's YAML keys, they will be lost the first time they encounter a different tool. If they learn the pattern, every tool is a new dialect of a familiar language.

---

## The Workflow (copy this)

Follow these steps with any small project you have — a script, a toy app, anything that has at least one command that can fail (a test runner, a linter, a type-checker).

**Step 1 — Identify your project's existing commands.**
Open the project's `package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, or equivalent. Find the command that installs dependencies (if any) and the command that runs tests or checks. Write them down. You should have one or two shell commands that you can run in your terminal right now and see pass.

Example commands you might find:
- Install: `npm install` or `pip install -r requirements.txt` or nothing if deps are vendored
- Build: `npm run build` or `cargo build` or nothing if no compilation step
- Test/check: `npm test` or `pytest` or `cargo test` or `npx tsc --noEmit`

**Step 2 — Create a pipeline definition file.**
In whatever CI tool your repository is connected to, create the simplest possible pipeline definition. The file goes in your repository. Commit it. The exact syntax depends on the tool, but the structure you are filling in is always: *trigger* (on push), *runner* (what machine/image), *steps* (the commands from step 1, in order).

Keep it minimal. No caching, no parallelism, no environment variables for now. Just the bare steps.

**Step 3 — Push the pipeline file.**
Commit and push. Watch the pipeline trigger. Navigate to your CI tool's dashboard and find the run. Watch it execute in real time or read the log after it finishes.

**Step 4 — Read the log top-to-bottom.**
Find the log for this run. Read it from the first line to the last. You should be able to see: which event triggered the run, the checkout step, the install step, the build or test step, and the final verdict. Notice how each step shows the command that ran and the output from that command.

**Step 5 — Push a deliberately broken commit.**
Introduce a small, obvious failure. Options:
- Add a test that asserts something false (e.g., `assert 1 === 2`).
- Introduce a syntax error into a file.
- Delete a file that the build depends on.

Push this broken commit. Watch the pipeline go red. Read the log again. Find the exact step where it failed and the exact output that explains why.

**Step 6 — Fix it and push again.**
Revert your breakage. Push. The pipeline goes green. You have now seen the full feedback loop: green → intentional break → red → fix → green. The belt ran the same sequence every time.

**Step 7 — Narrate the run.**
Open the log from your green run. Annotate it — in comments in the log, in a text file, wherever you like. Label: "This line is the trigger event." "This block is the checkout." "This block is the install." "This is the test output." "This is the verdict." You are producing the lesson's artifact.

---

## Produce the Artifact

Your artifact is an annotated run log. Below is a template. Replace the bracketed placeholders with real content from your actual run. If your tool formats its logs differently, that is fine — the labels matter, not the exact log syntax.

```
=== ANNOTATED PIPELINE RUN LOG ===
Project: [your project name]
Trigger: push to branch [branch name] at commit [short SHA]
       ^ [LABEL: TRIGGER — this event started the pipeline]

--------------------------------------------------------------
Step: Checkout
  Cloning repository at commit [short SHA]
  Checked out [N] files
       ^ [LABEL: CHECKOUT — the runner now has a clean copy of
          the committed tree. Your local uncommitted changes are
          NOT here.]

--------------------------------------------------------------
Step: Install dependencies
  Running: [your install command, e.g. npm install]
  ... [output from install] ...
  Exit code: 0
       ^ [LABEL: INSTALL — all declared deps are now on disk.
          Nothing you have globally installed on your laptop is
          here unless it is declared in the project.]

--------------------------------------------------------------
Step: [Build / Type-check / Lint — if your project has one]
  Running: [your build command]
  ... [output] ...
  Exit code: 0
       ^ [LABEL: BUILD — compiled or type-checked cleanly.
          Exit code 0 = the pipeline continues.]

--------------------------------------------------------------
Step: Test
  Running: [your test command]
  ... [test output, suite summary] ...
  Exit code: 0
       ^ [LABEL: TEST — all tests passed. Exit code 0.]

--------------------------------------------------------------
VERDICT: GREEN ✓
  All steps exited 0. The pipeline passed.
       ^ [LABEL: VERDICT — a single authoritative pass/fail
          for this commit, independent of any individual
          developer's machine.]

=== END OF ANNOTATED LOG ===

--- BROKEN RUN (same commit tree with intentional failure) ---

Step: Test
  Running: [your test command]
  ... [test output] ...
  FAIL: [test name] — expected [X] but got [Y]
  Exit code: 1
       ^ [LABEL: FAILURE POINT — non-zero exit code. Pipeline
          stopped here. Deploy step (if any) never ran.]

VERDICT: RED ✗
  Step "Test" exited 1. Pipeline failed at this step.
  The failure is in [file name], line [N].
       ^ [LABEL: VERDICT — failure is localized. The log tells
          you exactly where to look.]
```

The artifact is complete when a teammate who did not watch the run could read your annotations and understand, step by step, what happened and why.

---

## Pitfalls

**Pitfall 1: Assuming local pass means CI will pass.**
The tell: you run the tests on your laptop, they pass, you push, the pipeline goes red — and your first instinct is that "CI is broken."
Fix: treat local and CI as two different witnesses. Your laptop is subjective — it carries your history. CI is objective — it starts from nothing. When they disagree, CI is the more reliable one. Investigate the gap: what does your machine have that CI does not? Check for undeclared dependencies, uncommitted files, differing runtime versions, and environment variables set in your shell profile.

**Pitfall 2: Not reading the log from the top.**
The tell: the pipeline fails, you scroll directly to the bottom, see a vague error message ("Process exited with code 1"), and declare the cause mysterious.
Fix: read from the top. Pipeline logs are sequential. The error message at the bottom is often a consequence; the cause is lines above it — the first non-zero exit, the first printed error message, the first unexpected output. Train yourself to scan for the earliest anomaly, not the final one.

**Pitfall 3: Conflating "the pipeline" with one specific tool.**
The tell: a colleague uses a different CI tool and you cannot help them because the YAML keys look different, even though the underlying problem is identical.
Fix: remember the pattern. Trigger → clean runner → ordered steps → exit-code verdict. Every tool is an implementation of this pattern. When you see an unfamiliar tool, look for these four elements first. The rest is syntax.

**Pitfall 4: Forgetting the runner has no secrets or state by default.**
The tell: the pipeline fails at a step that requires authentication — fetching a private package, pushing to a registry, deploying to a cloud provider — and you are confused because it works when you run the command on your laptop.
Fix: your laptop has credentials configured: npm tokens in `~/.npmrc`, AWS credentials in `~/.aws/credentials`, SSH keys in `~/.ssh`. The runner has none of these. Credentials must be explicitly injected into the pipeline's environment. This is a feature, not a bug — it forces explicit, auditable credential management. Rung 6 covers this in depth.

**Pitfall 5: Confusing an infrastructure failure with a code failure.**
The tell: the pipeline goes red, but the failure is "could not connect to registry" or "runner timed out" or "disk full" — nothing to do with your code.
Fix: pipeline failures fall into two categories: *code failures* (your change broke something) and *infrastructure failures* (the pipeline machinery itself had a problem). Learn to distinguish them by reading the failure message carefully. Infrastructure failures often affect multiple recent runs, not just yours, and they often happen in the setup steps (checkout, install) rather than the test step. If you suspect infrastructure, check whether other pipelines are also failing, and re-run the job without changing your code to see if it was transient.

**Pitfall 6: Treating a green pipeline as proof rather than strong evidence.**
The tell: the pipeline passes, so you assume everything is fine — and then something breaks in production that no test covers.
Fix: a green pipeline means "every check you have configured passed." It does not mean "the software is correct." The pipeline is only as good as the checks inside it. A pipeline with no tests, or tests that cover 5% of the behavior, will go green on almost any change. Rung 2 and beyond build up a richer set of checks. At rung 1, simply internalize: green means "declared checks passed," not "ship without thinking."

---

## Terms Used

- **CI/CD pipeline**: An automated sequence of steps — triggered by a repository event — that carries a code change through build, test, and optionally deploy on a clean machine, producing a single pass/fail verdict.

- **Continuous integration (CI)**: The practice of frequently merging changes into a shared branch and automatically verifying each merge with a build and test run. The goal is to find integration problems early and cheaply.

- **Trigger**: The repository event (push, pull request open, tag creation) that causes the CI system to start a pipeline run. The trigger defines "when does the belt start moving."

- **Runner**: The isolated machine — often a container or virtual machine — that the CI system provisions to execute a pipeline run. The runner is clean and ephemeral: it starts from a known state and is discarded after the run.

- **Clean environment**: The state of a runner at the start of a pipeline run — no project files, no user-installed tools beyond the base image, no environment variables except what the pipeline explicitly sets. The clean environment is what makes the pipeline an honest witness.

- **Exit code**: The integer a process returns when it finishes. Zero means success; any non-zero value means failure. Pipeline steps are shell commands; the pipeline runtime watches their exit codes to decide whether to continue or stop the run.

- **Red build**: A pipeline run in which at least one step exited with a non-zero exit code. The run is marked failed; typically no subsequent steps run after the first failure.

- **Green build**: A pipeline run in which every step exited with code zero. The run is marked passed.

- **Step**: A single command or action within a pipeline — for example, "run `npm install`" or "run `pytest`." Steps run sequentially within a job unless configured otherwise.

- **Stage**: A named group of related steps, often with a gate between stages so that a later stage does not start if an earlier one failed. Build, test, and deploy are canonical stage names. (Explored more deeply at rung 2.)

- **Fail-fast**: The behavior of stopping a pipeline run as soon as one step fails, rather than running all remaining steps. Fail-fast saves time and resources by not executing work whose results are meaningless given the earlier failure.

- **Artifact**: In a pipeline context, a versioned, immutable output produced by the build step — a compiled binary, a Docker image, a ZIP of transpiled files — that later steps (test, deploy) consume. Artifacts are distinct from the source code. (Explored more deeply at rungs 4 and 5.)

- **Checkout**: The pipeline step that clones or fetches the repository at the exact commit that triggered the run, placing source files on the runner's disk.

---

## Going Deeper

You now understand what a pipeline is, why it exists, and how its simplest form operates. The feedback loop is real and you have seen it personally — green, red, green.

The natural next question is: what exactly should live inside those steps? Specifically, what is the right *order* of operations, and how do you structure the pipeline so that cheap, fast checks run before expensive, slow ones?

That is rung 2: **Build, Test, Deploy as Stages**.

At rung 2 you will learn that a pipeline is not just a flat list of commands — it is an ordered sequence of *stages* with *gates* between them. The stages have a deliberate logic: run the fastest and cheapest checks first (lint, type-check) so you get a signal within seconds; run heavier integration tests after; run the deploy stage only after all verification passes. This structure is called fail-fast design, and it is what separates a well-engineered pipeline from one that wastes ten minutes of compute every time a developer forgets a semicolon.

**Read:** Any introductory CI/CD documentation from a tool you have access to — GitHub Actions "Understanding GitHub Actions," GitLab CI "CI/CD pipelines" overview, or CircleCI "Concepts." Skip the reference sections for now; read the conceptual overview only. Notice how the tool describes triggers, jobs, and steps — and map those to the pattern you learned here.

**Practice:** Add a second check to your pipeline — a linter or a type-checker if you don't have one already, or a second test command. Push both a linting error and a test failure on separate commits. Observe: does the linting failure stop the pipeline before the tests run? Should it? Start thinking about order.

**Bridge to rung 2:** When you push a linting failure and watch the test step still run (because you have not structured your pipeline into stages yet), you will feel the waste firsthand — a minute of test execution that was meaningless because the code was already broken. That feeling is the motivation for rung 2. Bring it with you.
