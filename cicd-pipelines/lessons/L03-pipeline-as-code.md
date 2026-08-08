# Rung 3 — Pipeline as Code: The Pipeline Lives in the Repo

> **The pipeline is source code**: a version-controlled file beside your app code makes your delivery process reviewable, diffable, revertible, and branch-aware — while keeping secrets and environment specifics deliberately out.

**Tier:** Novice  ·  **Lesson handle:** Author or convert a pipeline as a version-controlled file structured into named stages and steps, make and review a one-line change to it through a pull request — proving it is diffable and revertible — and document what you deliberately kept out of the file and why.

---

## Intuition

Picture two restaurant kitchens side by side.

In the first kitchen, every dish is made from a recipe that exists only inside the head chef's memory. New cooks learn by watching over the chef's shoulder. When the head chef is out sick, production slows to a crawl. When a dish changes — a sauce swap, a cooking time adjustment — nobody writes it down. Nobody reviews the change. Three weeks later, two cooks are making the same dish differently and nobody can tell you which version is correct or when the divergence happened. The process is real, it produces food, but it is invisible and unauditable.

In the second kitchen, every recipe is written on a card and taped inside the relevant station. When a new cook joins, they read the card. When a change is proposed — say, roasting the garlic instead of sautéing it — someone edits the card, proposes the edit during a pre-shift meeting, and the other cooks look it over before it becomes official. The card goes into a binder with dates on every revision. If the change makes the sauce worse, you pull last week's card from the binder and you're back. Any cook can execute the dish, alone, at 2 AM, by reading the card.

Your CI/CD pipeline is the recipe. The question is: does it live in someone's head (or someone's browser session), or does it live on a card in the binder?

The moment you write your pipeline as a file and commit it to the same repository as your application code, something changes categorically. The pipeline stops being a configuration artifact that belongs to a tool and starts being a first-class engineering artifact that belongs to the team. It gets read. It gets questioned. It gets improved deliberately rather than accidentally. And the history of every change to it is preserved with full context — the same way the history of every change to your application code is preserved.

That is the core of pipeline-as-code: not a particular file format, not a specific CI platform, but the discipline of making your delivery process a written, versioned, reviewable artifact that lives in your repository.

---

## What's actually happening

### The two worlds: UI-click configuration vs. a file in the repo

Before pipeline-as-code became the dominant approach, most CI/CD systems stored pipeline configuration in the tool's own database, accessible through a web UI. You'd log into Jenkins, click through forms, fill in text boxes, and your build was configured. The configuration lived in the CI server, not in your code.

This created a subtle but serious problem: the application code and the instructions for how to build and ship that application were stored in two completely different places, owned by two completely different systems, with two completely different change histories. You might have a git log going back years for your application, but for your pipeline, you had whatever audit log the CI tool happened to keep — often shallow, often opaque, and not meaningfully correlated to your code history.

Today's dominant approach is the opposite: a YAML file (or equivalent) committed to the root of your repository, read and executed by the CI runner whenever a trigger fires. The CI tool becomes a dumb executor. The intelligence — the stages, the commands, the conditions, the dependencies between jobs — all of it lives in the file. The tool just reads and runs.

This shift is not cosmetic. It changes what the pipeline is, ontologically.

### Reviewable: the PR contains the whole change

When your pipeline is a file in the repo, something elegant becomes possible: a pull request can contain both the application change and the pipeline change required to support it. If you add a new service that needs a separate build step, you add the service code and you add the build step in the same PR. Reviewers can look at both at once. They can ask: "Wait, why does this new step run before the integration tests rather than after?" They can catch a misconfigured environment variable before it ever executes. They can verify that the new deploy target is correct for this environment.

This is a qualitative improvement over a pipeline that lives in a UI. With a UI-configured pipeline, the reviewer of your application PR has no way to know that you also quietly updated the pipeline in a separate browser session. Those two changes are invisible to each other. With a file, they are atomic — the same commit, the same diff, the same review.

Code review is the mechanism by which teams share knowledge and catch mistakes. Extending that mechanism to cover how software ships — not just what it does — is enormously valuable.

### Diffable: you can see exactly what changed

Git diffs are one of the most powerful debugging tools in software development. When something breaks, the first question is always: "What changed?" With pipeline-as-code, "what changed in the pipeline" is answerable with the same tools and the same confidence as "what changed in the application."

You can run `git log -- .github/workflows/deploy.yml` (or whatever your file is called) and see every commit that touched the pipeline, with the author, the timestamp, and the commit message. You can run `git show <sha>` and see the exact diff — what line was added, what line was removed, what parameter was changed. If deployments started failing last Tuesday and you can see that the pipeline file changed last Tuesday, you have a lead. If you can see that the change was a timeout value being halved, you probably have your answer.

Compare this to a UI-configured pipeline. The CI tool might keep an audit log, but it is almost never as detailed as a git diff. It often lacks the "why" — there's no commit message explaining the intent. It is stored separately from your code history, so correlating a pipeline change with an application change requires cross-referencing two systems. With a file, correlation is free.

### Revertible: a bad change undoes like any commit

Distributed version control systems are extraordinarily good at one thing: managing the history of text files and making it easy to move between states in that history. When your pipeline is a text file in your repo, you inherit all of that capability for free.

If a pipeline change breaks your builds, you don't need to remember what the old setting was, find the right section in the UI, and manually type it back. You run `git revert <sha>` or you open a PR that restores the previous state, and every runner that picks up the new commit gets the old behavior immediately. The rollback is the same operation as any other change: a commit, reviewed, merged.

This sounds simple, but it is meaningfully safer than the alternative. Manual rollbacks of UI configuration are error-prone. You might restore one field and forget another. You might restore to a state that was already partially changed for a separate reason. With a revert commit, the entire state of the file at the prior point is restored atomically.

### Branch-aware: the pipeline is part of the branch

This one is underappreciated until you need it. When your pipeline lives as a file in your repo, the version of the pipeline on any given branch is exactly the pipeline that the author of that branch intended for that branch's code.

Say your main branch deploys to production via ECS. You have a feature branch that is experimenting with deploying to a Kubernetes cluster instead. With pipeline-as-code, the feature branch can have a modified pipeline file that deploys differently. When that branch runs in CI, it uses its own pipeline — not the pipeline from main. The experiment is safe and isolated. The main branch's pipeline is completely unaffected.

With a UI-configured pipeline, there is typically one pipeline for the repo, and changes to it take effect immediately for everyone. Experimentation is dangerous because a change you make to try something on your branch affects every other branch running through that pipeline at the same time.

```mermaid
flowchart TD
    Main["main branch"] --> MainFile["pipeline file on main<br/>(deploys to ECS)"]
    Feature["feature branch"] --> FeatureFile["pipeline file on feature branch<br/>(deploys to Kubernetes)"]
    MainFile --> MainRun["CI run uses ECS pipeline"]
    FeatureFile --> FeatureRun["CI run uses Kubernetes pipeline"]
```
*Each branch runs whatever pipeline file is checked out on it, so the experiment cannot leak into main.*

Branch-awareness also matters for long-running parallel development. If your team is working on two separate features simultaneously, each with different infrastructure requirements, they can maintain different pipeline configurations on their respective branches without stepping on each other. The merge resolves conflicts in the pipeline file the same way it resolves conflicts in any other file.

### Structure: stages, steps, and what to parameterize

A well-structured pipeline file mirrors the conceptual structure of your delivery process: stages that represent major phases (build, test, deploy), and steps within each stage that represent individual commands or actions.

The stage boundary is a meaningful checkpoint. Stages typically run in sequence, with each stage only beginning if the prior stage succeeded. This is the fail-fast principle in practice: you do not spend ten minutes running integration tests if the unit tests failed in thirty seconds. The cheap check gates the expensive one.

Steps within a stage are the atomic units of work. A step might be a shell command, a call to a reusable action, or a reference to a shared script. Steps within a stage often share an environment — the same working directory, the same set of environment variables — while stages on different runners get genuinely clean environments.

```mermaid
flowchart TD
    A["Build stage"] --> B{"Build succeeded?"}
    B -- No --> X["Pipeline stops, fail fast"]
    B -- Yes --> C["Test stage"]
    C --> D{"Tests passed?"}
    D -- No --> X
    D -- Yes --> E["Deploy stage"]
```
*Each stage gates the next, so an expensive stage never runs after a cheap one has already failed.*

When structuring your file, distinguish between what is structural (the sequence of stages and the commands that execute them) and what legitimately varies (the name of the image to deploy, the timeout for a specific test suite, the region to deploy to). Things that vary by environment or by team preference should be parameterized — turned into variables or inputs — rather than hardcoded. This makes the file adaptable without requiring a reader to hunt for magic strings buried in the middle of commands.

But parameterization has a hard limit. A pipeline file can become so abstract that it is unreadable — a forest of variable references with no clear sense of what actually happens when you commit. The goal is not maximum configurability. The goal is clarity with appropriate flexibility. If a value will genuinely never change, hardcode it. If it will vary across two specific environments, parameterize it. If you are tempted to parameterize everything "just in case," step back: that path leads to a pipeline framework that requires a manual to understand.

### DRY without over-abstracting: avoiding copy-paste drift

One of the most common failure modes in pipeline files is copy-paste duplication. A team defines a three-step deploy process for their web application, then needs a slightly different version for their API service, so they copy the entire section and tweak two lines. Six months later, the original section has been updated for a security fix, but the copy hasn't. Now the two services deploy differently, and nobody knows why, and the team is debugging a production incident at midnight because of a configuration drift that originated in a pipeline file.

The solution is the same as in application code: don't repeat yourself. Most modern CI systems provide some mechanism for reuse — composite actions, reusable workflow files, matrix strategies that fan out one job definition over multiple values, anchors in YAML. You don't need to master all of these at rung 3. What you need is the discipline to notice when you are copying a block of pipeline configuration and to pause before you paste it. At minimum, leave a comment noting that this section is intentionally similar to another and documenting the difference. Better: find the mechanism your CI platform provides for sharing job logic and use it.

The full spectrum of pipeline templating — building a golden path that an entire organization's pipelines can inherit from — is the domain of rung 10. At rung 3, the habit to build is: copy-paste in pipeline files is a code smell, not a convenience.

### The boundary: what belongs in the file and what does not

The file should contain everything about the structure and behavior of the pipeline that is the same regardless of where it runs. This means: the list of stages, the commands in each step, the trigger conditions, the branch filters, the notification logic, the names of the tools used.

The file should never contain: secrets, passwords, API tokens, private keys, or any credential of any kind. It should also avoid hardcoded environment-specific values that belong to a specific deployment target — the hostname of your production database, the ARN of a production IAM role, the URL of your staging environment. These are not structural; they are contextual. They belong in the runtime environment of the runner, injected via the CI platform's secret or environment variable management.

The reason is not just security (though that alone is sufficient). It is also about correctness. If you hardcode a production database URL into your pipeline file, then every branch, every pull request, every experimental run, is pointing at production. The moment a developer on a feature branch triggers CI, they are running commands against real production infrastructure. This will eventually cause an incident.

The principle is: the pipeline file describes the shape of the delivery process. The runtime environment provides the substance — the actual credentials, the actual endpoints, the actual values that make the process execute against a specific real target. Keeping these two concerns separate makes the file safe to read, safe to share, and safe to merge without any actor in the review chain needing access to production secrets.

```mermaid
flowchart LR
    subgraph File["Pipeline file, committed to repo"]
        S["Stages, steps, commands,<br/>trigger conditions"]
    end
    subgraph Runtime["CI runner environment, injected"]
        R["Secrets, credentials,<br/>environment URLs"]
    end
    S --> Run["Pipeline execution"]
    R --> Run
```
*The file describes the shape of the process, the runtime supplies the substance.*

This separation also enables a powerful property: the reproducible-from-repo principle. Someone who clones your repository — including a new team member on their first day, or an auditor reviewing your delivery process — can read your pipeline file and understand the complete intent of how your software is built, tested, and deployed. They may not have the secrets required to execute it against production, and they should not. But the structure, the logic, the sequence, the commands — all of it is visible and auditable from the file.

---

## The workflow (copy this)

Follow these steps when authoring a new pipeline file or converting an existing UI-configured pipeline to code.

**Step 1: Identify the stages your delivery process actually has.**
Write them down in plain English before touching a file. Typical set: Build, Test, Deploy. Some pipelines have additional stages: Lint/Static Analysis before Build, Integration Test after Unit Test, Deploy-to-Staging before Deploy-to-Production. Name your stages what they actually are, not generic labels.

**Step 2: For each stage, list the commands that must run.**
Be concrete. Not "run tests" but `npm test` or `pytest tests/` or `go test ./...`. Not "build the image" but `docker build -t myapp:latest .`. The specificity matters: the pipeline file is the authoritative documentation of exactly what commands execute, so vagueness defeats its purpose.

**Step 3: Identify what legitimately varies.**
Go through your command list and highlight any value that will differ between branches, environments, or runs. Image names, version tags, timeout values, parallelism settings, deployment targets. These are candidates for parameterization. For each candidate, decide: is this actually going to vary, or am I parameterizing for theoretical flexibility? Only parameterize real variation.

**Step 4: Identify what must NOT be in the file.**
Make a written list of everything you are deliberately keeping out: every secret, every credential, every environment-specific URL, every API key. Note where each of these will live instead — typically the CI platform's secrets manager or environment variable settings. This list becomes your "kept out" documentation, which is part of the lesson handle.

**Step 5: Draft the file.**
Start with the simplest possible structure that covers your identified stages and steps. Resist the temptation to add error handling, notifications, caching, or optimizations at this stage. Get the basic sequence working first. Name your stages and steps clearly — a reader should be able to understand what each section does from the name alone, without reading the commands.

**Step 6: Commit the file to the repository.**
Not to main — to a branch. Open a pull request. Ask a colleague (or, if you are working alone, ask yourself after a break) to review the file as if they had never seen it before. Can they read it and understand what happens when code is pushed? Can they tell where the secrets are expected to come from? Does the stage order make sense?

**Step 7: Make a deliberate one-line change via PR.**
Change one concrete value in the file — a timeout, a branch filter, a step name — via a new pull request. Observe what the diff looks like in the PR. Notice that you can see exactly what changed, who changed it, and why (from the commit message). Approve and merge the change.

**Step 8: Verify revertibility.**
Either revert the change via another PR, or use `git revert` to demonstrate that the pipeline returns to its previous state. Confirm that subsequent CI runs use the reverted configuration.

**Step 9: Document what you kept out.**
Write a short (five to ten line) companion note — a comment block at the top of the pipeline file, a section in your team's runbook, or a separate markdown file — listing each excluded item and where it lives instead.

---

## Produce the artifact

Your deliverable has three parts.

**Part 1: The pipeline file itself.**

Here is a minimal template structure illustrating the house anatomy. Fill in the commands that are accurate for your project.

```yaml
# pipeline: <project-name>
#
# Kept out of this file (injected at runtime by the CI platform):
#   - DOCKER_REGISTRY_TOKEN  (secret: container registry push credentials)
#   - DEPLOY_API_KEY         (secret: deployment target credentials)
#   - STAGING_URL            (env var: staging environment endpoint)
#   - PRODUCTION_URL         (env var: production environment endpoint)
#
# Structure: Build -> Test -> Deploy
# Trigger: push to any branch; deploy stage restricted to main.

on:
  push:
    branches:
      - '**'

jobs:

  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Install dependencies
        run: <your install command>

      - name: Compile / build
        run: <your build command>

  test:
    name: Test
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Install dependencies
        run: <your install command>

      - name: Run unit tests
        run: <your test command>

  deploy:
    name: Deploy
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Deploy to production
        env:
          DEPLOY_API_KEY: ${{ secrets.DEPLOY_API_KEY }}
        run: <your deploy command>
```

**Part 2: The pull request diff.**

After making your one-line change via PR, capture (screenshot, link, or paste) the diff as it appeared in the PR review interface. The diff should show:
- Which file changed (the pipeline file path)
- The exact line that was removed (shown in red)
- The exact line that was added (shown in green)
- No other changes — proving that the pipeline change is isolated, visible, and reviewable independent of application code changes

**Part 3: The "kept out" list.**

```
Items deliberately excluded from the pipeline file
===================================================
DOCKER_REGISTRY_TOKEN
  What it is: push credentials for our container registry
  Where it lives: CI platform secret, scoped to main branch deploys only
  Why excluded: committing this to the repo would expose registry access to
                anyone who can read the repo, including forks

DEPLOY_API_KEY
  What it is: API key for our deployment platform
  Where it lives: CI platform secret, scoped to the deploy job only
  Why excluded: this key has write access to production infrastructure;
                it must never appear in version control

STAGING_URL / PRODUCTION_URL
  What they are: environment-specific deployment endpoints
  Where they live: CI platform environment variables, set per environment
  Why excluded: these values change per environment; hardcoding them would
                couple the pipeline logic to a specific target and make
                feature-branch runs point at real environments unintentionally
```

---

## Pitfalls

**Pitfall 1: Secrets pasted into the pipeline file**
The tell: you see a literal API key, password, base64-encoded credential, or private key value anywhere in your YAML file. It might be in a `run:` block, an `env:` block, or hardcoded as an argument to a command.
Fix: remove the secret immediately and rotate it — the moment a secret is committed to a repository, even briefly, you must assume it is compromised, because it may have been indexed by any number of systems (the git hosting platform, your IDE's sync, a build log mirror). Replace it with a reference to a secret managed by your CI platform. Audit all prior commits to ensure the secret does not appear in history; if it does, the rotation is non-optional.

**Pitfall 2: Copy-paste duplication that drifts**
The tell: you have two or more sections of your pipeline file that are nearly identical, with small variations — two deploy jobs that differ only in the environment name, two test jobs that differ only in the test suite path, two build jobs that differ only in the platform flag.
Fix: if your CI platform supports matrix builds, reusable jobs, or composite actions, reach for one of those. If you are not yet confident with those features, at minimum add a comment documenting the duplication and the specific difference between the copies. Set a calendar reminder to revisit the duplication within two weeks. The danger is not the initial copy-paste; it is the silent drift that accumulates when one copy is updated and the other is not.

**Pitfall 3: Over-parameterizing into unreadable abstraction**
The tell: your pipeline file has more variable references (`${{ inputs.something }}`) than actual commands. A reader cannot determine what the pipeline does without first reading a separate document explaining what each input means. The file has been so thoroughly generalized that it cannot be understood in isolation.
Fix: pull back toward concreteness. If a value will never actually vary, hardcode it. If a value varies across two specific cases, parameterize those two cases — but keep the parameter names descriptive enough that their meaning is obvious from context. Prefer a pipeline that is 90% clear to a newcomer over one that is maximally DRY but requires an expert to interpret. Save the heavy abstraction for the golden-path templates of rung 10.

**Pitfall 4: UI overrides that silently diverge from the file**
The tell: the pipeline file says one thing, but actual CI behavior is different — jobs run in a different order, different environment variables are set, certain steps are mysteriously skipped — because someone made an override through the CI platform's web UI after the file was committed.
Fix: treat the file as the single source of truth and treat the UI as a read-only view. Most modern CI platforms allow you to disable or restrict UI-based overrides; enable those restrictions if available. Audit your CI configuration periodically by reading the file and comparing it to actual pipeline execution. If you find a divergence, track down who made the UI change, move the intent of that change into the file via a PR, and remove the override.

**Pitfall 5: Treating the pipeline file as a second-class citizen**
The tell: pipeline changes are made without PR review. Pipeline changes are committed with messages like "fix ci" or "trying something." Nobody reviews the pipeline file when reviewing application PRs, even when the application change is directly related to how the software is built or deployed. New team members are never shown the pipeline file as part of onboarding.
Fix: establish the norm explicitly: the pipeline file is code, and it gets the same treatment as application code. Pipeline changes require a PR and at least one reviewer. Pipeline-related commit messages should describe intent, not just action ("increase deploy timeout to avoid false failures on slow instances" rather than "fix deploy"). When onboarding a new team member, walk them through the pipeline file early and explain each stage's purpose. The pipeline file is documentation of how your team ships; treat it accordingly.

**Pitfall 6: Hardcoding environment-specific values that couple stages to targets**
The tell: your pipeline file contains literal hostnames, IP addresses, bucket names, queue URLs, or other resource identifiers that belong to a specific environment. The file is not just describing the delivery process; it is baking in the targets.
Fix: separate the what (the structure of the delivery process) from the where (the specific targets the process runs against). Use environment variables or CI platform environments to inject the targets at runtime. This allows the same pipeline file to be used across development, staging, and production environments by simply changing the values that are injected — without touching the file itself. It also prevents feature-branch runs from accidentally pointing at production resources.

---

## Terms used

- **CI/CD pipeline**: The automated, commit-triggered sequence of stages — typically build, test, deploy — that carries a code change from commit to running software.

- **Pipeline-as-code**: The practice of defining a CI/CD pipeline as a version-controlled text file committed to the same repository as the application it builds and deploys.

- **Stage**: A major phase of the pipeline (e.g., Build, Test, Deploy). Stages run in sequence; later stages depend on earlier ones succeeding.

- **Step**: An atomic unit of work within a stage. A step is typically a single command, script invocation, or call to a reusable action.

- **Job**: In many CI systems, a job is the unit of execution that maps to a runner. A stage may consist of one or more jobs; jobs within a stage can run in parallel.

- **Trigger**: The event that causes the pipeline to start. Common triggers: a push to a branch, the opening of a pull request, a merge to main, a scheduled time.

- **Runner**: The machine (physical, virtual, or container) that executes the steps of a pipeline job. Runners are typically clean and ephemeral — they start fresh for each job.

- **Fail-fast**: The principle of running cheap, fast checks before slow, expensive ones, so that the most common failures are caught early and the pipeline exits quickly rather than running to completion before surfacing a problem.

- **Secret**: A sensitive credential (API key, password, token, private key) that must be available to the pipeline at runtime but must never be stored in the pipeline file or visible in logs.

- **Secret injection**: The practice of making a secret available to a pipeline job at runtime, via the CI platform's secret management system, without the secret ever appearing in the pipeline file or commit history.

- **Secret masking**: The CI platform's automatic replacement of secret values with a placeholder string (often asterisks) in build logs, preventing accidental exposure.

- **Environment**: A specific deployment target with its own configuration, credentials, and infrastructure. Common environments: development, staging, production.

- **Environment-specific config**: Values (hostnames, resource identifiers, credentials) that vary by environment. These should be injected at runtime, not hardcoded in the pipeline file.

- **Branch-aware pipeline**: A pipeline that uses the version of the pipeline file present on the current branch, enabling each branch to define its own build and deploy behavior independently.

- **Reproducibility**: The property of a process that produces the same result given the same inputs. A pipeline file in the repo contributes to reproducibility by ensuring the delivery process is fully specified and not dependent on invisible UI configuration.

- **Source of truth**: The authoritative, canonical location for a piece of configuration or data. In pipeline-as-code, the pipeline file is the source of truth for the delivery process; the CI platform's UI is a view, not the source.

- **Rollback**: Returning a system to a prior known-good state. With pipeline-as-code, a pipeline rollback is a `git revert` — the same operation as any other code rollback.

- **Artifact**: The deployable output produced by the build stage — a compiled binary, a container image, a zip file, a package. (Explored in depth at rung 4.)

- **Declarative configuration**: Configuration that describes desired state rather than imperative steps. Pipeline YAML files are typically declarative at the stage/job level, with imperative commands at the step level.

---

## Going deeper

**Read:**
- Your CI platform's documentation on its pipeline file format. Whatever platform you use — GitHub Actions, GitLab CI, CircleCI, Buildkite, Drone, Jenkins with Jenkinsfile — the reference for its YAML syntax is the authoritative source for what fields exist and what they do. Read at least the "getting started" and "workflow syntax" sections.
- The official documentation for your platform's secrets management. Understand specifically: how secrets are scoped (per-repo, per-environment, per-organization), what protections are available for untrusted pull requests, and what "secret masking" guarantees your platform provides.
- The git documentation for `git log -- <path>`, `git show`, and `git revert`. These three commands are your primary tools for interrogating the history of your pipeline file and undoing changes to it.

**Practice:**
- Take an existing project — even a simple one with a few tests — and write a pipeline file from scratch. Do not consult any existing pipeline file you may have; derive the stages and steps from first principles based on the project's build instructions. Then commit it, open a PR, and make a deliberate change through the PR process.
- Find a pipeline file in an open-source project on GitHub. Read it cold, without running it, and see how much of its behavior you can infer from the file alone. Note where it is clear and where it requires additional context. Ask yourself: where would secrets come from for this pipeline? What would break if the test stage were removed?
- Practice the revert: make a one-line change to your pipeline file, commit it to main (in a test repo, not a production one), observe the effect on CI, then run `git revert HEAD` to produce a revert commit, push it, and observe CI returning to its prior behavior.

**Bridge to rung 4:**
Rung 3 establishes that the pipeline file is the source of truth for delivery process structure. Rung 4 asks: what does the pipeline actually produce, and how should that output be handled? The artifact — the deployable thing your build stage creates — is at the center of rung 4. The key insight is that you should build it once and promote that single immutable artifact through every environment, so that what your tests ran against in staging is provably the same thing that reaches production. Understanding this requires understanding what makes an artifact immutable, how artifact identity is established, and why rebuilding from source at each environment boundary undermines the guarantees you are trying to establish. Head to rung 4 when you have your pipeline file committed, reviewed, and producing an output — and you find yourself wondering whether the thing you built in CI and the thing you deployed to staging are actually the same.
