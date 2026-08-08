# The Runner Model: Where Steps Execute and How Data Flows Between Them
> **Deliberate data flow**: steps run on an ephemeral VM that starts clean — variables and outputs must be passed explicitly or they vanish.

**Tier:** Novice  ·  **Lesson handle:** Create a single job where step A computes a value and writes it to `GITHUB_OUTPUT`, step B reads that output via the `steps` context and also reads a variable exported through `GITHUB_ENV`, and a `setup-*` action pins a specific language version — proving from the logs that data flowed between steps on the same fresh runner.

---

## Intuition

Imagine you hire a temp worker for a single afternoon. They show up, sit at a blank desk, do exactly what your task sheet says, and then leave — taking everything with them. The desk is wiped clean before the next temp arrives. If you need the first temp's work to reach the second temp, you have to write it on a sticky note and hand it over physically. Nobody can rely on ambient office memory because there is none.

That is exactly what a GitHub Actions runner is. Every job spins up a brand-new virtual machine — nothing carried over from any previous run, no shared filesystem with other jobs, no lasting environment from earlier steps in the day. The VM runs your steps in order, then the machine is destroyed and recycled.

This freshness is a feature, not a bug. It eliminates an entire class of "it worked on my colleague's machine" problems and makes builds reproducible by default. But it also means you have to be deliberate about two things:

1. **Toolchain availability** — the VM comes with a useful set of preinstalled tools, but specific version pinning requires a `setup-*` action.
2. **Data handoff between steps** — you cannot assume an environment variable set in step 3 magically persists into step 7. You have to use the right channel.

Once those two ideas click, the runner model stops being a source of confusion and becomes a clean, predictable mental model you can reason from.

---

## What's Actually Happening

### The runner is an ephemeral virtual machine

When a job starts, GitHub provisions a virtual machine from its fleet of hosted runners. The machine boots a fresh OS image, clones your repository into a workspace directory, and begins executing your steps one at a time in the same shell session within that job. When the last step finishes (or fails), the VM is returned to the pool and its disk is wiped.

The key consequences:

- **No memory between jobs.** Job A and Job B never share a filesystem unless you explicitly upload and download an artifact (covered in L05).
- **Steps within a job share a process environment and working directory** — but only if you pass data through the right mechanism. A regular shell `export` does not cross step boundaries the way you might expect.
- **Every job gets its own clean checkout.** Your repository is cloned fresh each time.

```mermaid
stateDiagram-v2
    [*] --> Provisioned : job starts
    Provisioned --> Checkout : boot fresh OS image
    Checkout --> RunningSteps : clone repo into workspace
    RunningSteps --> RunningSteps : run next step in order
    RunningSteps --> Destroyed : last step finishes or fails
    Destroyed --> [*]
```
*Every job lives through this same fresh-to-destroyed cycle; nothing carries over to the next run.*

### Choosing an OS with `runs-on`

Every job must declare which runner label it wants:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

The three main families GitHub hosts are Linux (`ubuntu-*`), Windows (`windows-*`), and macOS (`macos-*`). The `ubuntu-latest` label tracks a recent Ubuntu LTS image; GitHub updates which specific image that resolves to over time. If you need a guaranteed stable image for reproducibility, pin to a versioned label like `ubuntu-22.04` rather than `latest` — but check the current Actions documentation for what labels are available and supported, since these change.

Linux runners are the default choice for most CI workloads: they are fastest to provision, the cheapest on metered plans, and carry the widest preinstalled tooling. Use Windows or macOS runners when your project genuinely requires that OS — for native builds, UI testing, or platform-specific behavior.

### Preinstalled tooling and the workspace

GitHub-hosted runner images come with a generous set of software already installed: multiple versions of Node.js, Python, Java, .NET, Docker, git, and many command-line utilities. The exact inventory is published in a public repository (actions/runner-images) for each image tag. You can call `node --version`, `python3 --version`, or `java -version` in a run step and get a result without installing anything.

The problem is *which* version you get. `node` on `ubuntu-latest` points to whatever the image maintainer decided to default; that can drift between image updates and is rarely the exact version your project pins. This is why setup actions exist.

Your repository is checked out (if you use `actions/checkout`) into `$GITHUB_WORKSPACE`, which is also the default working directory for every step. Steps that write files to the current directory are writing into this workspace, and later steps in the same job can read those files. This is one form of data sharing — but only for files, not for environment variables.

### Pinning a toolchain with `setup-*` actions

The `setup-*` family of actions (maintained in the `actions/` organization: `setup-node`, `setup-python`, `setup-java`, `setup-go`, and others) exist to install and activate a specific version of a language runtime. They do three things:

1. Download the requested version (or locate it in the runner's tool cache).
2. Add its binaries to `PATH`.
3. Set any version-management environment variables the ecosystem expects.

After a `setup-node` step runs with `node-version: '20'`, every subsequent step in the same job sees `node` and `npm` pointing to Node 20, regardless of what the OS image defaulted to. The toolchain is pinned and stable.

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
```

Always check the action's own repository for the current major version (`@v4` here) — major versions of actions do advance.

### Environment variables and scope

Environment variables in Actions have three scopes, controlled by where you place the `env:` key:

**Workflow scope** — defined at the top level under `env:`, visible to every step in every job:

```yaml
env:
  APP_ENV: production
```

**Job scope** — defined under a job's `env:`, visible to all steps in that job only:

```yaml
jobs:
  build:
    env:
      BUILD_DIR: dist
```

**Step scope** — defined under a step's `env:`, visible only to that one step:

```yaml
- name: Run tests
  env:
    TEST_TIMEOUT: 30
  run: npm test
```

Narrower scope wins. A step-level variable shadows a job-level variable of the same name, which shadows a workflow-level one.

```mermaid
flowchart TD
    W["Workflow env:<br/>visible to every job/step"] --> J["Job env:<br/>visible to all steps in that job"]
    J --> S["Step env:<br/>visible to that one step"]
    S --> R["Value the step actually sees"]
    W -.->|"overridden if same name set at job or step"| R
    J -.->|"overridden if same name set at step"| R
```
*The narrowest scope that sets a name wins; broader scopes only fill in when nothing narrower defines it.*

### Default environment variables

GitHub injects a set of read-only environment variables into every step automatically. You do not declare these; they just exist. Useful ones include:

| Variable | What it contains |
|---|---|
| `GITHUB_REPOSITORY` | `owner/repo` |
| `GITHUB_SHA` | The commit SHA that triggered the run |
| `GITHUB_REF` | The branch or tag ref (`refs/heads/main`) |
| `GITHUB_ACTOR` | The user or app that triggered the run |
| `GITHUB_WORKSPACE` | Absolute path to the checked-out repository |
| `GITHUB_OUTPUT` | Path to the file used to pass step outputs |
| `GITHUB_ENV` | Path to the file used to inject env vars for later steps |
| `RUNNER_OS` | `Linux`, `Windows`, or `macOS` |

These are documented in full in the GitHub Actions documentation. Do not hardcode their values — always read them from the variable.

### Why a plain `export` does not cross step boundaries

Each step runs in a fresh subprocess. When step 3 finishes, that subprocess exits. Any variables it exported to its own environment die with it. Step 4 starts a new subprocess that inherits the job's baseline environment, not what step 3 added.

This surprises almost everyone coming from shell scripting, where `export` in one command propagates to the next. In Actions, that pattern simply does not work across step boundaries.

The fix is to write to the special files that Actions reads between steps.

### Passing data forward: `GITHUB_OUTPUT`

`GITHUB_OUTPUT` is an environment variable whose value is the path to a temporary file. After a step runs, the Actions runner reads that file and loads any key-value pairs it contains into the `steps.<id>.outputs` context, making them available to later steps in the same job.

The syntax for writing to it:

```bash
echo "my_key=my_value" >> "$GITHUB_OUTPUT"
```

You can write multiple outputs by appending multiple lines. For multi-line values, use the heredoc delimiter syntax:

```bash
echo "changelog<<EOF" >> "$GITHUB_OUTPUT"
echo "- Fixed a bug" >> "$GITHUB_OUTPUT"
echo "- Added a feature" >> "$GITHUB_OUTPUT"
echo "EOF" >> "$GITHUB_OUTPUT"
```

To read the output in a later step, you reference it through the `steps` context. The step that wrote the output must have an `id`:

```yaml
- name: Compute version
  id: versioner
  run: echo "tag=v1.2.3" >> "$GITHUB_OUTPUT"

- name: Use version
  run: echo "Deploying ${{ steps.versioner.outputs.tag }}"
```

The `steps.<id>.outputs.<key>` expression is evaluated by the Actions expression engine before the step's shell command runs, so the shell sees the literal string, not the expression syntax.

### Injecting environment variables for later steps: `GITHUB_ENV`

`GITHUB_ENV` works the same way as `GITHUB_OUTPUT` at the file level, but instead of becoming step outputs, the key-value pairs are injected as environment variables into every subsequent step in the same job:

```bash
echo "DEPLOY_TARGET=staging" >> "$GITHUB_ENV"
```

After this step runs, every step that follows can read `$DEPLOY_TARGET` (or `$env:DEPLOY_TARGET` on Windows) as a plain shell variable. You do not need expression syntax — it is a real environment variable.

**When to use `GITHUB_OUTPUT` vs `GITHUB_ENV`:**

Use `GITHUB_OUTPUT` when:
- You want to pass a discrete, named piece of data between specific steps.
- The value might be referenced by downstream jobs (after wiring outputs through the job-level `outputs:` block — covered in L04).
- You want the data to show up clearly in the workflow's step context for tracing.

Use `GITHUB_ENV` when:
- You want to make something available as a plain env var to all remaining steps without expression syntax.
- You're setting something that many later steps implicitly read from the environment (like a tool version or path modifier).

Both mechanisms leave a paper trail in the runner logs, making them debuggable. Neither leaves data behind after the job ends.

```mermaid
sequenceDiagram
    participant S3 as Step 3 (writer)
    participant F as GITHUB_OUTPUT / GITHUB_ENV file
    participant Runner
    participant S4 as Step 4 (reader)

    S3->>F: echo "key=value" >> file
    Note over S3: subprocess exits, a plain export would die here
    Runner->>F: read the file after the step completes
    Runner->>Runner: load into steps.id.outputs, or inject as an env var
    Runner->>S4: start a new subprocess with the updated context
    S4->>S4: read via steps.id.outputs.key, or $KEY
```
*The file is the handoff, since a plain `export` never survives the subprocess boundary between steps.*

---

## The Workflow (Copy This)

This procedure walks you through creating a workflow that demonstrates all three runner-model concepts in one job: OS selection, toolchain pinning, `GITHUB_OUTPUT`, and `GITHUB_ENV`.

**Step 1: Create the workflow file.**

In your repository, create `.github/workflows/runner-model-demo.yml`. If the directory does not exist yet, create it.

**Step 2: Declare the trigger and the job.**

```yaml
name: Runner Model Demo

on:
  push:
    branches: [main]
  workflow_dispatch:
```

The `workflow_dispatch` trigger lets you run this manually from the Actions tab, which is convenient for experimentation without needing to push commits.

**Step 3: Add the job with a runner and a toolchain.**

```yaml
jobs:
  data-flow:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Pin Node.js version
        uses: actions/setup-node@v4
        with:
          node-version: '20'
```

At this point the job checks out your repo on a fresh Linux VM and installs Node 20.

**Step 4: Add a step that writes to `GITHUB_OUTPUT`.**

```yaml
      - name: Compute a build timestamp
        id: stamper
        run: |
          TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
          echo "Built at: $TIMESTAMP"
          echo "build_time=$TIMESTAMP" >> "$GITHUB_OUTPUT"
```

The step has an `id` (`stamper`) so later steps can reference its outputs. It computes the current UTC timestamp, prints it to the log, then writes it to `GITHUB_OUTPUT`.

**Step 5: Add a step that writes to `GITHUB_ENV`.**

```yaml
      - name: Set a deployment environment variable
        run: |
          echo "DEPLOY_REGION=us-east-1" >> "$GITHUB_ENV"
          echo "Exported DEPLOY_REGION to environment."
```

This has no `id` because it does not produce named outputs — it just injects `DEPLOY_REGION` into the environment for all remaining steps.

**Step 6: Add a step that reads both.**

```yaml
      - name: Consume outputs and env vars
        run: |
          echo "Node version: $(node --version)"
          echo "Build time from GITHUB_OUTPUT: ${{ steps.stamper.outputs.build_time }}"
          echo "Deploy region from GITHUB_ENV: $DEPLOY_REGION"
```

Notice the two different syntaxes side by side:
- `${{ steps.stamper.outputs.build_time }}` — expression syntax, resolved before the shell runs.
- `$DEPLOY_REGION` — plain shell variable, available because it was injected via `GITHUB_ENV`.

**Step 7: Commit and push, then inspect the logs.**

Push the file to `main`. In the Actions tab, click the run, then click the job, then expand each step. You will see:

- The "Pin Node.js version" step logging which version it activated.
- The "Compute a build timestamp" step printing the timestamp and the `GITHUB_OUTPUT` write.
- The "Consume outputs and env vars" step showing all three values populated correctly.

This is the proof: data crossed step boundaries deliberately, and the toolchain is pinned.

---

## Produce the Artifact

Here is the complete workflow to copy, adapt, and push to your repository:

```yaml
name: Runner Model Demo

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  data-flow:
    runs-on: ubuntu-latest

    steps:
      # 1. Get the code onto the runner's workspace
      - name: Checkout repository
        uses: actions/checkout@v4

      # 2. Pin the Node.js version — proves setup-* works
      - name: Pin Node.js version
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      # 3. Compute a value and write it to GITHUB_OUTPUT
      - name: Compute a build timestamp
        id: stamper
        run: |
          TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
          echo "Computed timestamp: $TIMESTAMP"
          echo "build_time=$TIMESTAMP" >> "$GITHUB_OUTPUT"

      # 4. Inject an env var for all remaining steps via GITHUB_ENV
      - name: Export deployment region
        run: |
          echo "DEPLOY_REGION=us-east-1" >> "$GITHUB_ENV"
          echo "DEPLOY_REGION written to GITHUB_ENV."

      # 5. Read both — prove data flowed
      - name: Consume outputs and env vars
        run: |
          echo "--- Node.js toolchain ---"
          echo "Version: $(node --version)"
          echo ""
          echo "--- Step output via steps context ---"
          echo "build_time = ${{ steps.stamper.outputs.build_time }}"
          echo ""
          echo "--- Env var via GITHUB_ENV ---"
          echo "DEPLOY_REGION = $DEPLOY_REGION"

      # 6. Show default environment variables that GitHub always injects
      - name: Inspect default env vars
        run: |
          echo "GITHUB_REPOSITORY : $GITHUB_REPOSITORY"
          echo "GITHUB_SHA        : $GITHUB_SHA"
          echo "GITHUB_REF        : $GITHUB_REF"
          echo "GITHUB_ACTOR      : $GITHUB_ACTOR"
          echo "RUNNER_OS         : $RUNNER_OS"
```

**What to look for in the logs when this runs:**

In step "Consume outputs and env vars", the line beginning `build_time =` should show the actual timestamp string, not the literal expression `${{ steps.stamper.outputs.build_time }}`. If you see the raw expression text, the `id: stamper` on the writing step is missing or misspelled.

The line `DEPLOY_REGION = us-east-1` proves the `GITHUB_ENV` write was picked up. If it is blank, the `echo` in step 4 did not append to `$GITHUB_ENV`.

In step "Inspect default env vars", all five variables should have values — this is the baseline environment GitHub provides without any configuration on your part.

---

## Pitfalls

### Pitfall 1: Forgetting the `id` on a step that writes outputs

**Symptom:** A later step's `${{ steps.my_step.outputs.some_key }}` evaluates to an empty string.

**Cause:** The step that wrote to `GITHUB_OUTPUT` has no `id:` field, so the Actions runner has no handle to look it up under. Or the `id` in the expression is misspelled.

**Fix:** Add `id: my_step` (or whatever name you use) to the writing step, and make sure the same string appears in `steps.my_step.outputs.some_key`. The `id` must match exactly, case-sensitively.

```yaml
# WRONG — no id
- name: Compute version
  run: echo "tag=v1.2.3" >> "$GITHUB_OUTPUT"

# CORRECT
- name: Compute version
  id: versioner    # <-- required
  run: echo "tag=v1.2.3" >> "$GITHUB_OUTPUT"
```

---

### Pitfall 2: Using `export` to pass data between steps

**Symptom:** A variable set with `export FOO=bar` in step 3 is empty or undefined in step 5.

**Cause:** Each step runs in a new subprocess. `export` only propagates to child processes of the current shell, not to sibling processes started later.

**Fix:** Write to `$GITHUB_ENV` instead:

```bash
# WRONG
export FOO=bar

# CORRECT
echo "FOO=bar" >> "$GITHUB_ENV"
```

This is the single most common runner-model mistake. If you see it in someone else's workflow, it "works" only when the value is being used in the same step where it was exported.

---

### Pitfall 3: Using the old `set-output` command syntax

**Symptom:** Workflow logs show a deprecation warning like `Warning: The `set-output` command is deprecated`.

**Cause:** Older workflows used a special `::set-output name=key::value` echo syntax. GitHub deprecated this syntax and it is no longer recommended (and may stop functioning in the future).

**Fix:** Use the `GITHUB_OUTPUT` file approach shown throughout this lesson. Replace:

```bash
# OLD — deprecated
echo "::set-output name=tag::v1.2.3"

# NEW — current
echo "tag=v1.2.3" >> "$GITHUB_OUTPUT"
```

The same deprecation applies to the old `::set-env` and `::add-path` syntaxes; their replacements are `GITHUB_ENV` and `GITHUB_PATH` respectively.

---

### Pitfall 4: Assuming the `latest` runner image is stable

**Symptom:** A workflow that worked last week suddenly fails on a tool version check or a preinstalled binary that moved.

**Cause:** `ubuntu-latest`, `windows-latest`, and `macos-latest` are rolling labels. GitHub periodically updates which image version they point to, and image updates can change the preinstalled tool versions or default paths.

**Fix:** For anything sensitive to toolchain versions, pin with a `setup-*` action rather than relying on whatever the image happens to have. For extra stability, pin the runner label itself to a versioned image (e.g., `ubuntu-22.04`) and track GitHub's image deprecation announcements to know when to migrate.

---

### Pitfall 5: Trying to pass data between jobs via `GITHUB_OUTPUT` alone

**Symptom:** A step output written in job A is `undefined` when referenced in job B.

**Cause:** `steps.<id>.outputs` is scoped to a single job. Job B runs on a completely separate VM and has no access to job A's step context.

**Fix:** Job-level outputs are the bridge. Job A must declare an `outputs:` block that maps the step output to a job output. Job B must declare `needs: [job-a]` and read from `needs.job-a.outputs.<key>`. This is the subject of L04 — Orchestrating Jobs.

---

### Pitfall 6: Writing to `GITHUB_OUTPUT` with spaces around the `=`

**Symptom:** The output is empty or the key name contains unexpected characters.

**Cause:** The `GITHUB_OUTPUT` file parser expects `key=value` with no spaces around the equals sign. `echo "tag = v1.2.3"` writes a key named `tag ` (with a trailing space) and a value of ` v1.2.3` (with a leading space).

**Fix:** Write it as `echo "tag=v1.2.3"` — no spaces around the `=`.

---

### Pitfall 7: Running a `setup-*` action after the steps that need it

**Symptom:** `node: command not found` even though you have a `setup-node` step in the job.

**Cause:** Actions steps execute in order. If `setup-node` comes after the step that calls `node`, the toolchain is not on `PATH` yet.

**Fix:** Always place `setup-*` actions early in the step list, before any steps that depend on the toolchain. A natural ordering is: checkout → setup toolchains → install dependencies → build/test/deploy.

---

## Terms Used

**runner**
The virtual machine (or container) that executes a job's steps. GitHub-hosted runners are provisioned fresh for each job and destroyed when the job ends.

**ephemeral**
Short-lived and stateless. GitHub-hosted runners are ephemeral: no state persists from one job run to the next.

**`runs-on`**
The job-level key that selects which runner image to use. Its value is a label like `ubuntu-latest` or `windows-2022`.

**runner image**
The pre-built OS snapshot used to provision a runner. Images include an operating system and a curated set of preinstalled tools. GitHub publishes the exact contents of each image in the `actions/runner-images` repository.

**workspace**
The directory on the runner where your repository is checked out. Available as `$GITHUB_WORKSPACE`. Steps that write files here can have those files read by later steps in the same job.

**`setup-*` action**
A family of actions (`setup-node`, `setup-python`, `setup-java`, `setup-go`, etc.) that install a specific version of a language toolchain and add it to `PATH`. They decouple your pinned version from whatever the runner image happens to default to.

**`env:` key**
A YAML key accepted at workflow, job, or step scope that declares environment variables. Variables defined at a broader scope are visible to narrower scopes; narrower definitions shadow broader ones.

**default environment variables**
Read-only variables that GitHub injects into every step automatically: `GITHUB_SHA`, `GITHUB_REF`, `GITHUB_ACTOR`, `GITHUB_REPOSITORY`, `RUNNER_OS`, and others. You do not declare these.

**`GITHUB_OUTPUT`**
An environment variable whose value is the path to a temporary file. A step writes `key=value` lines to this file to expose named outputs that later steps (and, through job outputs, later jobs) can read via the `steps` context.

**step output**
A named value produced by a step and written to `GITHUB_OUTPUT`. Accessed in expressions as `${{ steps.<id>.outputs.<key> }}`. Scoped to the current job unless promoted to a job output.

**`steps` context**
An expression-accessible object that holds metadata about steps in the current job, including their `outputs`, `outcome`, and `conclusion`. Referenced as `steps.<step-id>.<property>`.

**`GITHUB_ENV`**
An environment variable whose value is the path to a temporary file. A step writes `KEY=value` lines to this file to inject environment variables into all subsequent steps in the same job. The injected variables are plain shell variables — no expression syntax needed to read them.

**step subprocess**
Each step's `run:` block executes in a new subprocess. Shell state (exports, aliases, function definitions) from one step's subprocess does not automatically propagate to the next step's subprocess — which is why `GITHUB_OUTPUT` and `GITHUB_ENV` exist.

**`GITHUB_PATH`**
An environment variable whose value is the path to a file where you can append directory paths (one per line) to add them to `PATH` for all subsequent steps. The `setup-*` actions use this internally.

---

## Going Deeper

**Practice variations to try:**

1. Change `runs-on` to `windows-latest` and observe that `date` and `$GITHUB_OUTPUT` work differently on Windows (PowerShell syntax). Then switch to `macos-latest`. Notice the output format differences.

2. Add a `setup-python` step alongside `setup-node`. After both run, print `node --version && python3 --version` in a single step — both toolchains are available simultaneously on the same runner.

3. Try writing a multi-line value to `GITHUB_OUTPUT` using the heredoc delimiter syntax, then print it in the consuming step. This is how you pass structured text (like a changelog or a JSON blob) between steps.

4. Intentionally break the `id` linkage — remove the `id:` from the writing step and see what the consuming step receives. The empty string result makes the failure mode concrete.

5. Add a step that writes to `GITHUB_ENV` and then reads that variable *in the same step*. The variable will be empty — it is only injected for *subsequent* steps. This confirms how the mechanism actually works.

**What to read next:**

The next rung (L04 — Orchestrating Jobs: needs, Conditionals, and the Build Graph) takes everything you learned here and extends it across job boundaries. You will learn how job A promotes a step output to a job output so that job B can consume it via `needs`, how `if:` expressions gate execution based on the `outcome` of earlier steps, and how `concurrency:` prevents overlapping runs. The data-flow model you built in this lesson is the foundation — L04 is where that flow becomes a deliberate, conditional pipeline.
