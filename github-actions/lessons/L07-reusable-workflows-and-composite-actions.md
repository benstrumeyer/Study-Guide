# DRY Pipelines: Reusable Workflows and Composite Actions
> **Stop copying YAML**: The two mechanisms GitHub Actions gives you to share pipeline logic across repos and jobs — and how to choose between them.

**Tier:** Advanced  ·  **Lesson handle:** Extract a repeated build-and-lint sequence into both a composite action (`action.yml` with inputs/outputs) and a reusable workflow (`workflow_call` with declared inputs and secrets), then have a caller workflow invoke each — and write a short note on when you'd reach for one versus the other.

---

## Intuition

Picture a construction company that builds dozens of houses a year. Early on, every crew reinvents the same framing sequence — measure, cut, nail, inspect — slightly differently each time. When a code violation surfaces on one house, you have to track down every crew that did it their own way and retrain them all. The fix is obvious: write a standard procedure card. Now every crew runs the same steps in the same order. One update to the card fixes every future house.

GitHub Actions pipelines rot the same way. You add a lint-and-build job to your first repo. Then your second. Then your third. Eighteen months later, Node version pinning is stale in repo one, the cache key changed in repo two, and nobody remembers what repo three was doing differently. A security patch to your build toolchain now means hunting across a dozen YAML files.

The solution is the same: extract the shared logic into a named, versioned thing that callers invoke by reference. GitHub Actions gives you two distinct "procedure card" mechanisms:

1. **Composite actions** — a bundle of steps packaged behind a single `uses:` line. The steps run inline in the caller's job, on the caller's runner. Think of it as a reusable step sequence, not a separate job.

2. **Reusable workflows** — an entire callable workflow triggered via `workflow_call`. The runner spins up a fresh, separate job (or jobs) and returns outputs when done. Think of it as calling a function that runs in its own environment.

They look similar from the outside but behave very differently on the inside. Getting that distinction right is the whole lesson.

```mermaid
flowchart TD
    A["Caller job: build-via-composite"] --> B["uses: composite action"]
    B --> C["action.yml steps expand inline,<br/>same runner"]
    C --> D["Job continues with<br/>same env vars & secrets"]

    A2["Caller job: build-via-reusable"] --> E["uses: reusable workflow"]
    E --> F["GitHub provisions a fresh job<br/>on its own runner"]
    F --> G["Called workflow finishes,<br/>returns declared outputs"]
    G --> H["Caller job resumes,<br/>reads needs.*.outputs"]
```
*A composite action expands into the same job; a reusable workflow spins up a separate one and hands back outputs when it's done.*

---

## What's actually happening

### Composite actions in detail

A composite action lives in a repository as a file called `action.yml` (or `action.yaml`) at a path you choose. Conventionally, if you want the action to live at the repo root, `action.yml` goes at the root. If you're storing multiple actions in one repo, each action gets its own subdirectory (e.g. `actions/build-and-lint/action.yml`).

The `action.yml` file has a defined schema:

```yaml
name: "Build and Lint"
description: "Installs dependencies, runs lint, and builds the project"

inputs:
  node-version:
    description: "Node.js version to use"
    required: true
    default: "20"
  working-directory:
    description: "Directory to run in"
    required: false
    default: "."

outputs:
  build-sha:
    description: "SHA of the produced build artifact"
    value: ${{ steps.build.outputs.sha }}

runs:
  using: "composite"
  steps:
    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: "npm"
        cache-dependency-path: ${{ inputs.working-directory }}/package-lock.json

    - name: Install dependencies
      shell: bash
      run: npm ci
      working-directory: ${{ inputs.working-directory }}

    - name: Lint
      shell: bash
      run: npm run lint
      working-directory: ${{ inputs.working-directory }}

    - name: Build
      id: build
      shell: bash
      run: |
        npm run build
        echo "sha=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT
      working-directory: ${{ inputs.working-directory }}
```

Several things are worth understanding precisely here:

**The `runs.using: "composite"` declaration** is what makes this a composite action rather than a JavaScript or Docker action. It tells the runner to execute the listed steps inline.

**Every `run` step inside a composite action must declare a `shell`**. This is a footgun beginners hit immediately — if you omit `shell: bash`, the action will error. In a regular workflow, the shell is inherited from the runner's defaults; inside `action.yml`, there is no such inheritance, so you must be explicit every time.

**Inputs are accessed as `${{ inputs.name }}`**, not `${{ github.event.inputs.name }}` — that latter form is for `workflow_dispatch`. Inside `action.yml`, `inputs` is a dedicated context scoped to this action.

**Outputs require a value expression** pointing to a step output via `${{ steps.<id>.outputs.<name> }}`. The step that sets that output must have an `id:` field. This is how you surface data from inside the action back to the caller.

**The composite action runs in the caller's job.** This is crucial. It shares the same working directory, the same environment variables, the same runner filesystem, and — importantly — the same `GITHUB_TOKEN` and secrets that the calling job has. There is no isolation boundary.

When a caller does this:

```yaml
- name: Build and lint
  uses: my-org/shared-actions/actions/build-and-lint@v2
  with:
    node-version: "20"
    working-directory: "./frontend"
```

Those steps expand inline into the job's step list. The runner executes them exactly as if they'd been written directly in the workflow file. No new runner is allocated. No job boundary is crossed.

### Reusable workflows in detail

A reusable workflow is a regular `.github/workflows/*.yml` file that declares `workflow_call` as one of its triggers:

```yaml
on:
  workflow_call:
    inputs:
      node-version:
        type: string
        required: false
        default: "20"
      environment:
        type: string
        required: true
    secrets:
      NPM_TOKEN:
        required: true
    outputs:
      build-sha:
        description: "SHA of the produced build"
        value: ${{ jobs.build.outputs.sha }}
```

When a caller invokes this workflow with `uses: my-org/shared-workflows/.github/workflows/build-and-lint.yml@main`, GitHub provisions an entirely new set of jobs. Those jobs run in their own environment, completely separate from the caller's job. The caller's job waits for the called workflow to complete, then reads any declared outputs.

**Secrets must be explicitly declared** in the called workflow's `on.workflow_call.secrets` block, and they must be explicitly passed by the caller — unless you use `secrets: inherit`, which passes all of the caller's secrets to the called workflow automatically. `secrets: inherit` is convenient but reduces auditability — you can no longer tell from the called workflow which secrets it actually uses.

**Inputs have types**: `string`, `boolean`, and `number` are the supported types for `workflow_call` inputs. This is stricter than composite action inputs, which are always strings. Declaring types lets GitHub validate values at trigger time.

**Outputs are declared at the workflow level**, referencing job outputs, which themselves reference step outputs. The chain is: step sets `$GITHUB_OUTPUT` → job declares `outputs:` referencing step → called workflow declares `outputs:` referencing job. Three layers of indirection, but each layer is just a passthrough.

```mermaid
sequenceDiagram
    participant Step as Build step
    participant Job as build job
    participant WF as Called workflow
    participant Caller as Caller job

    Step->>Job: echo "name=value" >> $GITHUB_OUTPUT
    Job->>WF: outputs.artifact-name = steps.set-name.outputs.name
    WF->>Caller: on.workflow_call.outputs.artifact-name = jobs.build.outputs.artifact-name
    Caller->>Caller: reads needs.build-via-reusable.outputs.artifact-name
```
*Three passthroughs, no shortcut, each layer just relays the one below it.*

**The called workflow's jobs run on their own runners.** You specify `runs-on:` inside the called workflow just like any normal workflow. The caller has no control over which runner is used — that's encapsulated inside the reusable workflow. This is both a feature (callers don't need to know the details) and a constraint (you can't override runner selection from the caller side without an explicit input for it).

### The key architectural difference

| | Composite action | Reusable workflow |
|---|---|---|
| Unit of reuse | Steps | Jobs (a full workflow) |
| Where it runs | Inline in caller's job | Separate job(s) on their own runner |
| Runner allocation | None (uses caller's) | Fresh runner(s) per call |
| Can contain jobs | No | Yes, multiple |
| Inputs | Strings only | Typed (string, boolean, number) |
| Secrets access | Inherits caller's automatically | Must be explicitly declared and passed |
| Nesting depth | Can call other actions | Can call reusable workflows (limited nesting depth — verify current docs) |
| Appears in job graph | As steps within a job | As a separate job node |
| Billing | Same runner-minutes as caller | Billed as separate job(s) |

The mental shortcut: **composite action = reusable steps**, **reusable workflow = reusable jobs**.

### Versioning and publishing

Both mechanisms live in a Git repository and are referenced by ref — a tag, branch, or commit SHA.

For composite actions, the `uses:` syntax is:
```
uses: OWNER/REPO/PATH/TO/ACTION@REF
```
Where `PATH/TO/ACTION` is the directory containing `action.yml` (omit the path if `action.yml` is at the repo root).

For reusable workflows, the `uses:` syntax is:
```
uses: OWNER/REPO/.github/workflows/FILENAME.yml@REF
```

Using a tag like `@v2` lets you publish breaking changes as `@v3` while existing callers stay on `@v2`. Using `@main` means callers always get the latest, which is convenient but risky — a breaking change in the shared workflow breaks all callers immediately.

A common convention: use a major-version tag (`@v1`, `@v2`) that you move forward with non-breaking updates, and cut a new major version tag for breaking changes. This is what most public actions on the marketplace do.

For internal org-wide workflows, many teams reference a pinned SHA for security (see Rung 9) or use a short-lived branch ref with mandatory code review before merging.

---

## The workflow (copy this)

You'll build three files: a composite action, a reusable workflow, and a caller workflow that invokes both. The caller simulates what a real consuming repository would do.

**Step 1 — Create the shared-actions repository structure.**

If you're working in your own test repo, create this directory layout:

```
my-shared-actions/
├── action.yml                          ← composite action at repo root
├── .github/
│   └── workflows/
│       └── build-and-lint.yml         ← reusable workflow
└── README.md
```

**Step 2 — Write the composite action.**

Create `action.yml` at the repo root:

```yaml
name: "Build and Lint"
description: "Pin Node, install deps, lint, and build. Runs inline in the caller's job."

inputs:
  node-version:
    description: "Node.js version"
    required: false
    default: "20"
  working-directory:
    description: "Subdirectory to run commands in"
    required: false
    default: "."

outputs:
  artifact-name:
    description: "Name of the uploaded build artifact"
    value: ${{ steps.set-artifact-name.outputs.name }}

runs:
  using: "composite"
  steps:
    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: "npm"
        cache-dependency-path: ${{ inputs.working-directory }}/package-lock.json

    - name: Install dependencies
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: npm ci

    - name: Lint
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: npm run lint

    - name: Build
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: npm run build

    - name: Upload build artifact
      id: upload
      uses: actions/upload-artifact@v4
      with:
        name: build-output-${{ github.run_id }}
        path: ${{ inputs.working-directory }}/dist/

    - name: Set artifact name output
      id: set-artifact-name
      shell: bash
      run: echo "name=build-output-${{ github.run_id }}" >> $GITHUB_OUTPUT
```

**Step 3 — Write the reusable workflow.**

Create `.github/workflows/build-and-lint.yml`:

```yaml
name: Build and Lint (Reusable)

on:
  workflow_call:
    inputs:
      node-version:
        description: "Node.js version"
        type: string
        required: false
        default: "20"
      working-directory:
        description: "Subdirectory to run commands in"
        type: string
        required: false
        default: "."
      upload-artifact:
        description: "Whether to upload the build artifact"
        type: boolean
        required: false
        default: true
    secrets:
      NPM_TOKEN:
        required: false
        description: "Token for private npm registry (optional)"
    outputs:
      artifact-name:
        description: "Name of the uploaded build artifact"
        value: ${{ jobs.build.outputs.artifact-name }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      artifact-name: ${{ steps.set-name.outputs.name }}

    steps:
      - name: Check out source
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: "npm"
          cache-dependency-path: ${{ inputs.working-directory }}/package-lock.json

      - name: Configure npm for private registry
        if: secrets.NPM_TOKEN != ''
        shell: bash
        run: |
          echo "//registry.npmjs.org/:_authToken=${{ secrets.NPM_TOKEN }}" >> ~/.npmrc

      - name: Install dependencies
        working-directory: ${{ inputs.working-directory }}
        run: npm ci

      - name: Lint
        working-directory: ${{ inputs.working-directory }}
        run: npm run lint

      - name: Build
        working-directory: ${{ inputs.working-directory }}
        run: npm run build

      - name: Upload build artifact
        id: upload
        if: inputs.upload-artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-output-${{ github.run_id }}
          path: ${{ inputs.working-directory }}/dist/

      - name: Set artifact name output
        id: set-name
        run: echo "name=build-output-${{ github.run_id }}" >> $GITHUB_OUTPUT
```

**Step 4 — Write the caller workflow.**

In your consuming repository (or the same repo for testing), create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  # --- Path 1: Composite action (inline in this job) ---
  build-via-composite:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v4

      # This single `uses:` line expands to all steps in action.yml.
      # It runs inline here — no new job, no new runner.
      - name: Build and lint (composite)
        id: composite
        uses: my-org/shared-actions@v1        # ← repo root action.yml
        with:
          node-version: "20"
          working-directory: "."

      - name: Print composite output
        run: echo "Artifact name is ${{ steps.composite.outputs.artifact-name }}"

  # --- Path 2: Reusable workflow (separate job, separate runner) ---
  build-via-reusable:
    uses: my-org/shared-actions/.github/workflows/build-and-lint.yml@v1
    with:
      node-version: "20"
      working-directory: "."
      upload-artifact: true
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
    # NOTE: `secrets: inherit` would pass all caller secrets automatically.
    # Explicit listing is more auditable.

  # --- A downstream job that consumes reusable workflow output ---
  deploy:
    needs: build-via-reusable
    runs-on: ubuntu-latest
    steps:
      - name: Print artifact name from reusable workflow
        run: |
          echo "Artifact: ${{ needs.build-via-reusable.outputs.artifact-name }}"
```

**Step 5 — Push and observe.**

Push both repositories, then open the Actions tab of the consuming repo. You should see:

- `build-via-composite` as a single job with all steps from `action.yml` expanded inline.
- `build-via-reusable` as a job node in the graph that, when clicked, shows logs from the called workflow's runner.
- `deploy` waiting on `build-via-reusable` to finish before it starts.

Note how the two "build and lint" jobs look different in the UI — the composite one is a normal job with many steps; the reusable one is a distinct, nested box that represents the called workflow's entire execution.

---

## Produce the artifact

Below are the three complete skeletons. Fill in the real package script names and paths for your project, swap `my-org/shared-actions` with your actual repo, and pin `@v1` to a real tag.

### Composite action skeleton (`action.yml`)

```yaml
name: "<Action Name>"
description: "<One line describing what this action does>"

inputs:
  node-version:
    description: "Node.js version to use"
    required: false
    default: "20"
  # Add more inputs here

outputs:
  artifact-name:
    description: "Name of the uploaded artifact"
    value: ${{ steps.set-name.outputs.name }}
  # Add more outputs here

runs:
  using: "composite"
  steps:
    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}

    - name: Install
      shell: bash        # ← required in composite actions
      run: npm ci

    - name: Lint
      shell: bash
      run: npm run lint

    - name: Build
      shell: bash
      run: npm run build

    - name: Upload artifact
      id: upload
      uses: actions/upload-artifact@v4
      with:
        name: build-${{ github.run_id }}
        path: dist/

    - name: Set name output
      id: set-name
      shell: bash
      run: echo "name=build-${{ github.run_id }}" >> $GITHUB_OUTPUT
```

### Reusable workflow skeleton (`.github/workflows/build-and-lint.yml`)

```yaml
name: "Build and Lint (Reusable)"

on:
  workflow_call:
    inputs:
      node-version:
        type: string
        required: false
        default: "20"
      # Add more typed inputs here
    secrets:
      NPM_TOKEN:
        required: false
      # Add more secret declarations here
    outputs:
      artifact-name:
        description: "Artifact name"
        value: ${{ jobs.build.outputs.artifact-name }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      artifact-name: ${{ steps.set-name.outputs.name }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}

      - run: npm ci
      - run: npm run lint
      - run: npm run build

      - id: upload
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.run_id }}
          path: dist/

      - id: set-name
        run: echo "name=build-${{ github.run_id }}" >> $GITHUB_OUTPUT
```

### Caller workflow skeleton (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  # Composite action — inline steps
  build-inline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: action
        uses: my-org/shared-actions@v1
        with:
          node-version: "20"
      - run: echo "Built ${{ steps.action.outputs.artifact-name }}"

  # Reusable workflow — separate job
  build-workflow:
    uses: my-org/shared-actions/.github/workflows/build-and-lint.yml@v1
    with:
      node-version: "20"
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}

  # Downstream consumer
  deploy:
    needs: build-workflow
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ needs.build-workflow.outputs.artifact-name }}"
```

### Decision note (write this in your own words as part of the exercise)

After you've run both, write a 3–5 sentence note capturing:

- Which mechanism caused less friction to set up for your specific use case?
- What would break if you needed to run lint and build on different runners (e.g., lint on Ubuntu, build on macOS)?
- If a downstream job in the *caller* workflow needs to read an environment variable that your shared logic sets — which mechanism supports that, and which doesn't?

These questions have concrete answers, and writing them out cements the distinction far better than just reading about it.

---

## Pitfalls

### 1. Forgetting `shell:` in composite actions

**Symptom:** `Error: A step in a composite action must define a 'shell'` or the step silently does nothing.

**Fix:** Every `run` step inside `action.yml` must have `shell: bash` (or `shell: pwsh` for Windows). There is no default. Add it to every `run` step without exception.

```yaml
# Wrong
- name: Install
  run: npm ci

# Right
- name: Install
  shell: bash
  run: npm ci
```

### 2. Referencing secrets inside a composite action directly

**Symptom:** You try to use `${{ secrets.MY_SECRET }}` inside `action.yml` steps — it silently expands to an empty string.

**Why it happens:** Composite actions do not have direct access to the `secrets` context. Secrets must be passed in as inputs.

```mermaid
sequenceDiagram
    participant Caller
    participant Action as action.yml steps

    Caller->>Action: uses, with npm-token: secrets.NPM_TOKEN
    Action->>Action: reads inputs.npm-token, works fine
    Note over Action: but "${{ secrets.NPM_TOKEN }}" written<br/>directly inside action.yml expands to ""
```
*The secret only reaches the action if the caller passes it as an input — the action can't reach into `secrets` itself.*

**Fix:** Declare the secret as an input (mark it `required: false` and treat empty as "not provided") or pass it via an environment variable from the caller.

```yaml
# In action.yml inputs:
inputs:
  npm-token:
    description: "NPM auth token"
    required: false

# In action.yml step:
- name: Auth npm
  shell: bash
  run: |
    if [ -n "${{ inputs.npm-token }}" ]; then
      echo "//registry.npmjs.org/:_authToken=${{ inputs.npm-token }}" >> ~/.npmrc
    fi

# In caller:
- uses: my-org/shared-actions@v1
  with:
    npm-token: ${{ secrets.NPM_TOKEN }}
```

### 3. Confusing `workflow_call` input types

**Symptom:** You pass a boolean input as the string `"true"` but the called workflow treats it as truthy based on string comparison, not boolean logic. Or you try to use a `boolean` input in a bash `run` step and get unexpected behavior.

**Why it happens:** YAML and shell treat booleans differently. A `workflow_call` input typed as `boolean` is a real boolean at the Actions expression level, but when interpolated into a shell `run:` it becomes the string `"true"` or `"false"`.

**Fix:** In `if:` conditions, use the input as a boolean expression: `if: inputs.upload-artifact`. In `run:` scripts, be explicit about string comparison: `if [ "${{ inputs.upload-artifact }}" = "true" ]`.

### 4. Trying to pass environment variables from a reusable workflow back to the caller

**Symptom:** Your reusable workflow sets `$GITHUB_ENV` or writes to the step summary. You expect those to be visible in the calling job. They aren't.

**Why it happens:** The reusable workflow runs in a completely separate job (or set of jobs) on a separate runner. The runner's environment is not shared with the caller. `$GITHUB_ENV` only persists across steps within the same job on the same runner.

**Fix:** Surface any data you need to cross the job boundary as declared `outputs`. The chain is: step → `$GITHUB_OUTPUT` → job `outputs:` → workflow `outputs:` → caller `needs.<job>.outputs.<name>`. There is no shortcut; environment state does not cross job boundaries.

### 5. Using a branch ref (`@main`) for shared actions in production

**Symptom:** A change merged to `main` in your shared-actions repo immediately breaks all consuming pipelines.

**Why it happens:** `@main` always points to the latest commit. Any merge, including an accidental one, instantly affects all callers.

**Fix:** Tag releases (`v1`, `v2`) and reference tags in callers. Move the tag forward only after testing. For security-conscious teams, pin to the specific commit SHA instead — see Rung 9 for why.

### 6. Deeply nesting reusable workflow calls

**Symptom:** You call a reusable workflow, which calls another reusable workflow, which calls another. At some depth, GitHub refuses to run it.

**Why it happens:** GitHub enforces a maximum nesting depth on reusable workflow calls to prevent infinite recursion. The exact limit is documented in GitHub's official docs — check current documentation, as it has changed across platform versions.

**Fix:** Flatten your abstraction hierarchy. If you find yourself needing deep nesting, the logic you're sharing is probably better expressed as a composite action (which can be called from within a reusable workflow without adding to the nesting depth counter).

### 7. The `secrets: inherit` audit trap

**Symptom:** You use `secrets: inherit` for convenience, and six months later nobody knows which secrets the called workflow actually uses. A rotation misses one because no one knew it was in scope.

**Why it happens:** `secrets: inherit` is a blanket pass-through. It's convenient, but it makes the secret surface area invisible at the call site.

**Fix:** Prefer explicit secret declarations in both the called workflow and the caller for anything production-facing. Reserve `secrets: inherit` for internal tooling where auditability is less critical. Always document in the called workflow's description which secrets it consumes.

---

## Terms used

**composite action**
An action whose `action.yml` declares `runs.using: "composite"` and provides a list of steps. Those steps run inline in the caller's job, on the caller's runner. The basic unit of step reuse in GitHub Actions.

**reusable workflow**
A workflow file that declares `workflow_call` as one of its triggers. It can be invoked by other workflows using `uses:` in a job definition (not a step). It runs as one or more separate jobs on their own runners.

**`action.yml`**
The metadata file that defines a GitHub Action. It declares the action's name, description, inputs, outputs, and how it runs (composite, JavaScript, or Docker). Must be named `action.yml` or `action.yaml`.

**`workflow_call`**
The trigger event that marks a workflow as callable. Only workflows with `on: workflow_call` in their trigger list can be invoked as reusable workflows.

**inputs (action)**
Named parameters declared in `action.yml` and accessed inside the action's steps as `${{ inputs.name }}`. Always string-typed.

**inputs (workflow_call)**
Named parameters declared under `on.workflow_call.inputs`. Typed as `string`, `boolean`, or `number`. Accessed inside the called workflow as `${{ inputs.name }}`.

**outputs (action)**
Named values declared in `action.yml` under `outputs:`, with a `value:` expression referencing step outputs. Accessed by the caller as `${{ steps.<id>.outputs.<name> }}`.

**outputs (reusable workflow)**
Named values declared under `on.workflow_call.outputs`, referencing job outputs. Accessed by the caller as `${{ needs.<job>.outputs.<name> }}`.

**`secrets: inherit`**
A shorthand in the caller that passes all of the caller's available secrets to the called workflow without listing them individually. Convenient but reduces auditability.

**`runs.using: "composite"`**
The declaration in `action.yml` that designates an action as composite, meaning its steps run as a sequence in the caller's environment rather than in a separate process or container.

**major-version tag**
A git tag like `v1` or `v2` that conventionally tracks the latest non-breaking release of a shared action. Callers reference this tag to get updates automatically while maintaining a stable interface.

**`$GITHUB_OUTPUT`**
The file-based mechanism for passing key-value pairs from one step to subsequent steps in the same job. Written with `echo "key=value" >> $GITHUB_OUTPUT`. Does not cross job boundaries.

**three-layer output chain**
The pattern for surfacing a value from a step inside a reusable workflow to the calling workflow: step writes to `$GITHUB_OUTPUT` → job declares `outputs:` referencing the step → called workflow declares `outputs:` referencing the job → caller reads via `needs.<job>.outputs.<name>`.

---

## Going deeper

You now have the two reuse primitives: composite actions for step bundles, reusable workflows for job bundles. The natural next question is what happens when those reusable workflows need to deploy to real cloud infrastructure — and how you avoid putting long-lived cloud credentials into your repository secrets at all.

**Rung 8 — Keyless Deploys: OIDC, Environments, and Approval Gates** picks up exactly here. You'll configure a reusable deploy workflow that mints a short-lived OIDC token trusted by AWS, GCP, or Azure, and pair it with a protected environment that gates the deployment behind required reviewers. The combination of reusable workflows (Rung 7) and OIDC (Rung 8) is the foundation of a modern, secure, auditable deploy pipeline.

Before moving on, make sure you can answer these without looking:

- Why does every `run:` in a composite action need an explicit `shell:`?
- What is the three-layer chain that gets a value from a step inside a reusable workflow to a job in the calling workflow?
- If you need to run lint on Ubuntu and build on macOS as separate jobs in shared logic — composite action or reusable workflow, and why?
- What is the trade-off between `secrets: inherit` and explicit secret declarations?

If any of those are fuzzy, re-read the corresponding section before moving to Rung 8 — OIDC builds directly on the reusable workflow pattern, and you'll need it to be solid.
