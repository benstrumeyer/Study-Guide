# Anatomy of a Workflow: Jobs, Steps, and the YAML That Runs Them

> **The skeleton of CI/CD**: A workflow is a YAML file in `.github/workflows` — a hierarchy of jobs containing steps, where jobs run in parallel on separate machines and steps run in order on the same one.

**Tier:** Beginner · **Lesson handle:** Write a hand-authored workflow from an empty file that has two jobs — one that prints a greeting with a `run` step and one that checks out the repo with `actions/checkout` — push it, and narrate from the Actions tab logs exactly which step did what and that the two jobs ran on different machines.

---

## Intuition

Imagine you run a bakery and you need to prepare for the morning rush. You have two teams working simultaneously in different rooms: the **bread team** starts kneading dough, proofing, and baking in sequence. The **pastry team** starts measuring ingredients, rolling croissants, and glazing — also in sequence, but in their own room at the same time.

No bread baker moves to the next step until the previous one finishes. No pastry chef waits for bread to be done. Both teams work in parallel, each in a clean kitchen that starts empty every morning.

That is a GitHub Actions workflow.

- The **bakery** is your GitHub repository.
- Each **team** is a **job**.
- Each **step in a team's morning checklist** is a **step**.
- The fact that each kitchen starts clean every morning is the **ephemeral runner** — a fresh virtual machine that boots up, does its work, and is thrown away.
- The YAML file sitting in `.github/workflows/` is the laminated instruction card pinned to the wall of each kitchen.

The key insight to burn in right now: **jobs run in parallel on separate machines; steps run in order on the same machine.** Everything else in GitHub Actions is a detail layered on top of that truth.

---

## What's actually happening

### The file system location

GitHub Actions is convention-driven. When you push a file that lives at exactly `.github/workflows/<any-name>.yml` (or `.yaml`) into a repository, GitHub recognizes it as a workflow definition and registers it automatically. There is no dashboard to "register" a workflow, no CLI command to activate it. The presence of the file in that path is the activation.

You can have as many workflow files as you want. A repo with separate `ci.yml`, `deploy.yml`, and `release.yml` is common and encouraged. Each file is an independent workflow.

### The YAML document structure

A workflow file is a YAML document with a specific top-level shape. Every valid workflow has at minimum:

1. A `name:` (optional but strongly recommended — it appears in the Actions tab).
2. An `on:` block — the triggers that tell GitHub when to run this workflow. (Triggers are the subject of L02; here you will use the simplest possible trigger to get something running.)
3. A `jobs:` block — a map of job identifiers to job definitions.

```yaml
name: My First Workflow
on: [push]
jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Hello from job one"
  job-two:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the code
        uses: actions/checkout@v4
```

That is a complete, valid, working workflow. Let's dissect every line.

### `name:`

```yaml
name: My First Workflow
```

This string appears in the GitHub Actions tab as the workflow's display name. If you omit it, GitHub uses the file path as the name, which is ugly. Always set it.

### `on:`

```yaml
on: [push]
```

This tells GitHub: "run this workflow whenever someone pushes to any branch." The value is a list of event names. `push` is the most immediate trigger to see something happen — every time you `git push`, the workflow fires. You will learn to filter and tune triggers in L02.

### `jobs:`

```yaml
jobs:
  job-one:
    ...
  job-two:
    ...
```

`jobs:` is a YAML map. The keys (`job-one`, `job-two`) are **job identifiers** — arbitrary strings you choose, used internally to reference jobs. They must be unique within the workflow, start with a letter or underscore, and contain only alphanumerics, hyphens, and underscores. They appear in the Actions UI as the job name unless you add a separate `name:` key inside the job.

**Jobs run in parallel by default.** When this workflow triggers, GitHub will spin up two separate virtual machines at roughly the same time — one for `job-one` and one for `job-two`. They do not share a filesystem, environment variables, or any state.

```mermaid
flowchart LR
    subgraph JobOne["job-one — runner A"]
        direction TB
        A1["Say hello<br/>(run step)"]
    end
    subgraph JobTwo["job-two — runner B"]
        direction TB
        B1["Check out the code<br/>(uses step)"]
    end
```

*Jobs sit side by side on separate machines; steps inside a job stack top to bottom on the same machine.*

### `runs-on:`

```yaml
runs-on: ubuntu-latest
```

Every job must declare which type of machine (called a **runner**) it needs. `ubuntu-latest` is a GitHub-hosted runner running the most recent stable Ubuntu LTS that GitHub supports. Other common values are `windows-latest` and `macos-latest`. The runner is a fresh VM that starts clean, executes all of a job's steps in order, then is terminated and discarded. Nothing persists between runs.

You will go much deeper on runners in L03. For now, just know that `ubuntu-latest` is the right default for most tasks and that every job declares its runner independently (you could have one job on Ubuntu and another on Windows in the same workflow).

### `steps:`

```yaml
steps:
  - name: Say hello
    run: echo "Hello from job one"
```

`steps:` is an ordered list (note the `-` YAML list syntax). Steps execute **in sequence, top to bottom, on the same runner machine.** If step 2 fails, steps 3 and beyond are skipped by default.

Each step is a map that can contain several keys. The two most important are `name:` and either `run:` or `uses:`.

**`name:`** is a display label that appears in the Actions tab logs. It is optional but you should always set it — unlabeled steps show their command or action ID instead, which is harder to scan.

### The `run` step

```yaml
- name: Say hello
  run: echo "Hello from job one"
```

A `run` step executes a shell command directly on the runner. The default shell on Ubuntu runners is `bash`. On Windows runners it is PowerShell. You can override this with a `shell:` key.

The value of `run:` is a string. For multi-line scripts, use the YAML block scalar `|`:

```yaml
- name: Run several commands
  run: |
    echo "Line one"
    echo "Line two"
    date
```

Every line executes in a new shell subprocess **within the same step**, but the working directory is inherited from the runner's default (the repo root, once you've checked out the code). More on the subtleties of shell state in L03.

`run` steps are how you invoke any command-line tool: compilers, test runners, linters, build scripts, package managers. If you can type it in a terminal, you can put it in a `run` step.

### The `uses` step

```yaml
- name: Check out the code
  uses: actions/checkout@v4
```

A `uses` step calls a **reusable action** — a prepackaged, versioned unit of work. Instead of writing a dozen shell commands to clone the repo, configure git credentials, handle submodules, and set the working directory, you call `actions/checkout` and it does all of that correctly and reliably.

The value of `uses:` is an **action reference** in the format `{owner}/{repo}@{ref}`. Here:

- `actions` is the GitHub organization that maintains official first-party actions.
- `checkout` is the repository name for that action.
- `v4` is the ref — in this case a semver tag, which maps to a specific commit.

You will find actions on the [GitHub Marketplace](https://github.com/marketplace?type=actions). Common ones you will use constantly:

| Action | What it does |
|---|---|
| `actions/checkout` | Clones your repo into the runner's workspace |
| `actions/setup-node` | Installs a specific Node.js version |
| `actions/setup-python` | Installs a specific Python version |
| `actions/cache` | Restores and saves a build cache |
| `actions/upload-artifact` | Saves a file from the runner for later use |

The `@v4` part is critical. Actions are external code that runs in your pipeline. You must pin to a specific version. `@v4` resolves to the latest `v4.x.x` release from that action's maintainer. (In L09 you will learn to pin even more tightly to a commit SHA for supply-chain security — but `@v4` is fine for learning.)

### The three-level hierarchy, summarized

```
workflow (the .yml file)
  └── job (a named entry under jobs:)
        └── step (an entry in a job's steps: list)
```

Workflow → orchestrates everything, has a name and triggers.
Job → runs on one machine, has steps that run in order.
Step → either a `run` command or a `uses` action reference.

That's the whole skeleton. Everything you will learn in subsequent lessons — matrices, caching, secrets, reusable workflows, OIDC deploys — is a refinement or extension of this structure.

---

## The workflow (copy this)

Here is the exact procedure to hand-author your first workflow from scratch and observe it run. Do not use a template from GitHub's UI — the point is to build the file yourself so you know every line.

**Prerequisites:** A GitHub repository you can push to. It can be empty. A local clone of that repo.

**Step 1: Create the directory.**

In your local repo, create the directory `.github/workflows/`. The leading dot matters — this is a hidden directory in the repo root.

```bash
mkdir -p .github/workflows
```

**Step 2: Create the workflow file.**

Create a new file at `.github/workflows/hello.yml`. Open it in your editor. Do not copy from GitHub's template picker — start from an empty buffer.

**Step 3: Add the workflow name and trigger.**

```yaml
name: Hello Workflow
on: [push]
```

Save. At this point the file is invalid YAML (missing `jobs:`), but it documents your intent.

**Step 4: Add the first job.**

```yaml
name: Hello Workflow
on: [push]

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Print a greeting
        run: echo "Hello from the greet job, running on $HOSTNAME"
```

The `$HOSTNAME` environment variable is set by the Linux kernel to the machine's hostname. On GitHub-hosted runners, this will be something like `fv-az1234-567` — a generated name for the ephemeral VM. You will use this later to confirm the two jobs ran on different machines.

**Step 5: Add the second job.**

```yaml
name: Hello Workflow
on: [push]

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Print a greeting
        run: echo "Hello from the greet job, running on $HOSTNAME"

  inspect:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v4
      - name: List the repo contents
        run: |
          echo "Running on $HOSTNAME"
          echo "Files in repo root:"
          ls -la
```

The `inspect` job does two things: first it uses `actions/checkout` to clone the repository onto the runner, then it runs a shell command to print the hostname and list the files. Note that the `ls -la` would fail (or show an empty directory) if `actions/checkout` didn't run first — the steps are ordered and depend on each other.

**Step 6: Commit and push.**

```bash
git add .github/workflows/hello.yml
git commit -m "Add Hello Workflow"
git push
```

**Step 7: Watch it run.**

Open your repository on GitHub. Click the **Actions** tab. You should see a new workflow run appear, named "Hello Workflow", triggered by your push. Click on it.

---

## Produce the artifact

Here is the complete file to have at `.github/workflows/hello.yml` after completing the procedure above:

```yaml
name: Hello Workflow
on: [push]

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Print a greeting
        run: echo "Hello from the greet job, running on $HOSTNAME"

  inspect:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v4
      - name: List the repo contents
        run: |
          echo "Running on $HOSTNAME"
          echo "Files in repo root:"
          ls -la
```

**What to observe in the Actions tab:**

Once the run completes, do the following narration exercise — look at each item and understand what it represents before moving on.

1. **The workflow run summary page.** You see two job boxes: `greet` and `inspect`. Both have a green checkmark (assuming success). Notice they likely show nearly identical start times — this is the parallelism. They were both launched at almost the same moment.

2. **Click into the `greet` job.** You see a list of steps. There is always a "Set up job" step that GitHub inserts automatically — this is the runner bootstrapping itself (downloading tools, configuring the environment). Then you see your step: "Print a greeting". Click it to expand the log.

   The log line will look something like:
   ```
   Hello from the greet job, running on fv-az1234-567
   ```
   Note the hostname. Write it down.

3. **Go back and click into the `inspect` job.** You see three steps: "Set up job", "Check out the repository", and "List the repo contents". (There will also be a "Complete job" step GitHub appends automatically.)

   Click "Check out the repository". Notice that this step has its own log output — `actions/checkout` prints what it's doing: fetching the repo, checking out the ref, and so on. This is the action's own logging, not yours.

   Click "List the repo contents". You will see two things: the hostname (different from the `greet` job's hostname — a different machine) and a directory listing of your repository files.

4. **The key observation:** The hostnames in `greet` and `inspect` are different. Two separate virtual machines were provisioned, used, and will be thrown away. This is the foundational truth — jobs are isolated.

5. **Observe the log structure.** Every step log is prefixed with a timestamp. Logs flow top to bottom in time. If a step fails, the failure message appears at the bottom of that step's log, not mixed into other steps. This is how you debug: click the failing job, click the failing step, read from the bottom up to find the error.

---

## Pitfalls

### 1. Wrong directory name

**Mistake:** Putting the file in `.github/workflow/` (singular) or `github/workflows/` (no dot).

**Fix:** The path must be exactly `.github/workflows/<filename>.yml`. The dot is part of the directory name. GitHub only scans that exact path.

### 2. YAML indentation errors

**Mistake:** Mixing tabs and spaces, or misaligning keys. YAML is whitespace-sensitive. A single wrong indent makes the file unparseable.

```yaml
# WRONG — steps is not indented under the job
jobs:
  greet:
  runs-on: ubuntu-latest   # wrong — this is at the wrong level
    steps:
```

```yaml
# CORRECT
jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
```

**Fix:** Use a consistent 2-space indent. Install a YAML linter or the GitHub Actions VS Code extension, which highlights errors as you type. When GitHub rejects your workflow, the error usually says "Invalid workflow file" with a line number — go to that line and check your indentation.

### 3. Forgetting `runs-on:`

**Mistake:** Defining a job without `runs-on:`.

**Fix:** Every job requires a `runs-on:` declaration. There is no default. If you omit it, the workflow will fail validation before even starting. Use `ubuntu-latest` unless you have a specific reason for another OS.

### 4. Expecting shell state to persist between steps

**Mistake:** Setting an environment variable with `export FOO=bar` in step 1 and expecting `$FOO` to exist in step 2.

```yaml
steps:
  - name: Set a variable
    run: export GREETING="Hello"
  - name: Use the variable
    run: echo $GREETING   # prints nothing — GREETING is gone
```

**Fix:** This trips up almost everyone coming from shell scripting. Each `run` step is its own shell process. The `export` from step 1 is lost when that process exits. To pass data between steps, you use `GITHUB_OUTPUT` — which is the subject of L03. For now, if you need to use a value in multiple steps, define it inline each time, or put all the related commands in a single multi-line `run` step using `|`.

```mermaid
flowchart LR
    S1["Step 1 shell process<br/>export GREETING=Hello"] -->|"process exits,<br/>GREETING is gone"| S2["Step 2 shell process<br/>echo $GREETING"]
    S2 --> R["prints nothing"]
```

*Each `run` step gets a brand-new shell — nothing exported in one survives into the next.*

### 5. Omitting `@version` on a `uses:` action

**Mistake:** Writing `uses: actions/checkout` without a version ref.

**Fix:** Always pin to a version: `uses: actions/checkout@v4`. Without a version ref, GitHub will reject the step. More importantly, pinning protects you from unexpected breaking changes when an action maintainer pushes a new version.

### 6. Assuming jobs run in order

**Mistake:** Writing two jobs and assuming the second one will start after the first finishes, then wondering why they step on each other.

```yaml
jobs:
  build:
    ...
  deploy:
    ... # this starts at the same time as build, not after
```

**Fix:** Jobs are parallel by default. If you need sequential execution — build before deploy — you must declare a dependency using `needs:`. That is covered in L04. For this lesson, embrace the parallelism; just don't write code that assumes a specific ordering between jobs.

### 7. The workflow file is named `.yaml` but GitHub shows it as `.yml` (or vice versa)

**Fix:** Both `.yml` and `.yaml` extensions are valid. GitHub supports both. Pick one and be consistent. `.yml` is more common in the Actions ecosystem.

### 8. `ls -la` shows an empty-ish directory when you expected repo files

**Mistake:** Forgetting that `actions/checkout` must run before any step that reads the repo contents.

```yaml
steps:
  - name: List files   # runs BEFORE checkout — sees almost nothing
    run: ls -la
  - name: Check out the repository
    uses: actions/checkout@v4
```

**Fix:** Always put `actions/checkout` as the first step in any job that needs repo contents. The runner starts with a clean, nearly empty workspace. Checkout populates it.

```mermaid
flowchart TD
    Start(["Job starts<br/>empty workspace"]) --> C{"Has actions/checkout<br/>run yet?"}
    C -->|"No"| Wrong["ls -la runs first<br/>sees almost nothing"]
    C -->|"Yes, ran first"| Right["ls -la runs after<br/>sees repo files"]
```

*Whether `ls -la` finds anything depends entirely on step order — checkout has to come first.*

---

## Terms used

**Workflow**
A YAML file in `.github/workflows/` that defines an automated process. A repository can have many workflows. Each workflow has a name, one or more triggers, and one or more jobs.

**Trigger (`on:`)**
The event or events that cause a workflow to run. Defined with the `on:` key. Examples: `push`, `pull_request`, `schedule`. Covered in depth in L02.

**Job**
A named unit of work within a workflow, defined as a key under `jobs:`. Jobs run in parallel by default, each on their own runner (virtual machine). Jobs contain an ordered list of steps.

**Step**
A single action within a job. Steps run sequentially, top to bottom, on the same runner. A step is either a `run` step (shell command) or a `uses` step (reusable action).

**`run` step**
A step that executes a shell command or script directly on the runner. Uses `run:` as the key. Defaults to bash on Linux/macOS, PowerShell on Windows.

**`uses` step**
A step that calls a prepackaged, versioned action. Uses `uses:` as the key. The value is `{owner}/{repo}@{ref}`, e.g., `actions/checkout@v4`.

**Runner**
The virtual machine that executes a job's steps. GitHub provides hosted runners (`ubuntu-latest`, `windows-latest`, `macos-latest`). Each runner is ephemeral — it starts clean, runs one job, then is discarded. Nothing persists between jobs or between runs.

**Action**
A reusable, versioned package of CI/CD logic that can be called from any workflow using a `uses:` step. Actions live in GitHub repositories. GitHub maintains a set of official first-party actions under the `actions/` organization.

**`actions/checkout`**
The official action for cloning your repository onto the runner's workspace. Must be run before any step that reads repo files. Nearly every job in real-world workflows starts with this step.

**Workflow run**
A specific execution of a workflow, triggered by an event. Visible in the Actions tab. Contains one or more job runs.

**Actions tab**
The section of a GitHub repository's UI (the "Actions" menu item) where workflow runs are listed and their logs can be inspected.

**`.github/workflows/`**
The filesystem path within a repository where GitHub looks for workflow files. Files in this directory with a `.yml` or `.yaml` extension are automatically treated as workflow definitions.

**`runs-on:`**
A required key in every job definition that declares which type of runner the job should execute on. Example: `runs-on: ubuntu-latest`.

**`jobs:` map**
The top-level YAML map that contains all job definitions in a workflow. Keys are job identifiers (arbitrary strings); values are job definition objects.

**Ephemeral**
Temporary and discarded after use. GitHub-hosted runners are ephemeral: they start fresh for every job and are terminated and thrown away when the job finishes. No data persists.

**Step log**
The output captured from a step's execution, visible by clicking on a step in the Actions tab. Includes stdout and stderr from the shell command or action. Prefixed with timestamps.

---

## Going deeper

You now have the skeleton. Every later lesson adds to or constrains this structure — it never replaces it.

**What to read next:**

- GitHub's official "[Understanding GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions)" page. Skim it to confirm your mental model matches the documentation's vocabulary.
- The Actions tab in any popular open-source repository. Find the `.github/workflows/` directory and read a real workflow file. You should now be able to parse its three-level structure even if some keys are unfamiliar.
- The [GitHub Marketplace for Actions](https://github.com/marketplace?type=actions). Browse for an action in a domain you care about (Node.js, Python, Docker, AWS). Read its README — you'll see the `uses:` syntax and a `with:` block (for passing inputs to actions) that you haven't seen yet.

**Bridge to L02 — Triggers and Events:**

Right now your workflow fires on every push to every branch. That is convenient for learning and catastrophic for a real project (deploying on every push to a feature branch is chaos). In L02 you will learn to wire a workflow to exactly the events a real project needs: filtered by branch, by file path, by tag, on pull request, on a schedule, and on manual dispatch. You will also meet the critical distinction between `pull_request` and `pull_request_target` — a difference that has security consequences.

The vocabulary you just learned — workflow, job, step, `run`, `uses`, runner — is the foundation. L02 adds the ignition system: when and why the engine starts.
