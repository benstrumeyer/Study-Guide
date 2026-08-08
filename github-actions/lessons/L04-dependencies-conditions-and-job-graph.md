# Orchestrating Jobs: needs, Conditionals, and the Build Graph
> **From a pile of jobs to a real pipeline**: `needs` imposes order, `if:` controls what runs, and concurrency groups keep superseded work from wasting your minutes.

**Tier:** Novice  ·  **Lesson handle:** Build a three-job pipeline (build → test → deploy) where deploy runs only if test succeeded AND the ref is main, build exposes a job output that deploy consumes, and a concurrency group cancels any in-progress run when a new commit lands on the same branch.

---

## Intuition

Imagine a factory floor. On day one, every worker shows up, grabs whatever materials happen to be lying around, and starts doing their job simultaneously. That works fine when the jobs are truly independent — painting the left side of a car while someone else buffs the right side. But the moment one job feeds into another — the chassis has to be welded before anything bolts onto it — you need a foreman who says: *that crew waits until this one is done*.

GitHub Actions, out of the box, runs every job in parallel. That is almost always what you want for truly independent work. But a real pipeline isn't a bag of independent tasks. It's a **directed acyclic graph** (DAG): build produces an artifact, test consumes it, deploy ships only what passed testing, and only to production when the branch is right. The foreman in this metaphor is the `needs:` key — it draws the edges between nodes in that graph, converting a flat list of jobs into an ordered sequence with deliberate data handoffs.

The second piece is judgment: once order exists, some jobs should *not* run in every situation. Deploying when a test failed would be catastrophic. Deploying a PR branch to production would be bizarre. The `if:` key lets you encode those rules as expressions, so the workflow itself enforces the guardrails rather than relying on a person to remember.

The third piece is efficiency: if a developer pushes three commits in quick succession on the same branch, you don't want three complete pipeline runs queued up and burning minutes on the first two. Concurrency groups let a new run cancel whatever is already running for the same branch, so you always converge on the latest code without wasted compute.

Think of these three mechanisms — `needs`, `if:`, concurrency — as the foreman (ordering), the gate inspector (conditions), and the floor manager who cancels obsolete work orders (concurrency). Together they turn a YAML file full of jobs into a professional-grade pipeline.

---

## What's actually happening

### The default: maximum parallelism

Without `needs`, GitHub Actions schedules every job as soon as the workflow event fires. Each job gets its own fresh runner (an ephemeral VM — see Lesson 3). They race in parallel and the workflow completes when the last one finishes. There is no shared filesystem between them; any data one job produces is invisible to another unless you explicitly pass it.

### `needs`: drawing edges in the DAG

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    runs-on: ubuntu-latest
    needs: build       # single dependency: a string
    steps: [...]

  deploy:
    runs-on: ubuntu-latest
    needs: [build, test]   # multiple dependencies: an array
    steps: [...]
```

When `test` declares `needs: build`, Actions will not start the `test` runner until `build` has completed **successfully**. If `build` fails, `test` is skipped entirely — it never gets a runner. This is the default "fail-fast" behavior of the dependency chain.

`needs` can take a single job name (string) or an array of names. A job can depend on multiple parents; it waits for *all* of them. The resulting execution graph is a DAG — no cycles are allowed (and Actions will reject the file if you create one).

```mermaid
flowchart TD
    Build[build] --> Test[test]
    Build --> Deploy[deploy]
    Test --> Deploy
```
*deploy has two parents in the DAG, so it waits for both build and test to complete.*

**Important:** `needs` only enforces ordering and wait semantics. It does not automatically move files from one job to another. For that you need artifacts (see Lesson 5) or job outputs (below).

### Job outputs: structured data passing between jobs

A job can expose named string values to downstream jobs using the `outputs:` block. The producing job writes to `GITHUB_OUTPUT` inside a step, then declares that step's output as a job-level output. The consuming job references it via `needs.<job>.outputs.<name>`.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.tag.outputs.value }}
    steps:
      - name: Compute image tag
        id: tag
        run: echo "value=sha-${{ github.sha }}" >> "$GITHUB_OUTPUT"

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.image_tag }}"
```

The chain is: step writes to `GITHUB_OUTPUT` → job declares it in `outputs:` → downstream job reads it via `needs.<job>.outputs.<name>`. Skip any link and the value is empty.

```mermaid
sequenceDiagram
    participant Step as "Compute version" step
    participant Build as build job outputs block
    participant Deploy as deploy job

    Step->>Step: echo "value=$VERSION" >> GITHUB_OUTPUT
    Step->>Build: exposed as steps.tag.outputs.value
    Build->>Deploy: read as needs.build.outputs.image_tag
```
*Break any link in this chain, most often a missing step id, and the value arrives downstream as an empty string.*

**Constraint:** Job outputs are strings. If you need to pass structured data (JSON, arrays), serialize it to a string with `toJSON()` in the producing job and `fromJSON()` in the consuming job.

### `if:` expressions: controlling what runs

Every job and every step accepts an `if:` key. When the expression evaluates to false, the job or step is skipped — no runner is allocated, no minutes are consumed.

```yaml
deploy:
  needs: [build, test]
  if: success() && github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
    - run: echo "Deploying to production"
```

The expression language is Actions' own: a small subset of JavaScript-flavored logic with access to the `github`, `env`, `vars`, `secrets`, `needs`, `inputs`, and `matrix` contexts, plus a set of built-in functions.

### Status check functions

Four functions tell you the aggregate status of the upstream dependency chain:

| Function | Returns true when... |
|---|---|
| `success()` | All upstream jobs (those in `needs:`) completed successfully |
| `failure()` | At least one upstream job failed or was cancelled |
| `always()` | Regardless of outcome — even if upstream jobs failed |
| `cancelled()` | The workflow was explicitly cancelled |

**Critical subtlety:** `if:` expressions default to `success()` when no status function is supplied. That means:

```yaml
if: github.ref == 'refs/heads/main'
```

is actually evaluated as:

```yaml
if: success() && github.ref == 'refs/heads/main'
```

This is almost always what you want — you don't deploy if upstream failed. But it becomes a footgun when you want a cleanup or notification job to run even on failure: you *must* explicitly include `always()` or `failure()`, otherwise the job silently skips.

### Expression syntax

Expressions go inside `${{ }}` delimiters in most YAML contexts. Inside `if:`, the delimiters are optional (but not wrong to include). Common operators:

- Comparison: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Logical: `&&`, `||`, `!`
- String functions: `contains(string, substring)`, `startsWith(string, prefix)`, `endsWith(string, suffix)`, `format(string, ...args)`
- Array/object: `toJSON(value)`, `fromJSON(string)`, `join(array, separator)`
- Context access: `github.ref`, `github.event_name`, `github.actor`, `needs.build.result`, etc.

The `needs.<job>.result` field is especially useful — it holds one of `success`, `failure`, `cancelled`, or `skipped`, letting you write fine-grained conditional logic beyond what the status functions offer.

### `continue-on-error` and `fail-fast`

By default, a step failure causes the job to fail, which cascades to downstream jobs via `needs`. Two knobs adjust this:

**`continue-on-error: true`** on a step means the step's failure is recorded but the job continues and ultimately succeeds. Useful for optional diagnostics or linting steps where you want the report but not the pipeline halt.

**`fail-fast: false`** is a matrix-level setting (see Lesson 5) but worth knowing here: it controls whether all matrix variants are cancelled when one fails.

Do not reach for these as a first resort. A failing step usually signals a real problem, and letting the pipeline green while hiding failures creates false confidence. Use them when you genuinely want "collect all results even if some fail" semantics.

### Concurrency groups

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

A concurrency group is a named mutex. When a new workflow run starts and finds an existing run in the same group:
- If `cancel-in-progress: true`: the existing run is cancelled immediately and the new one proceeds.
- If `cancel-in-progress: false` (the default): the new run queues and waits for the existing one to finish.

The group name is just a string — any string. The expression above is the canonical pattern: scope by workflow name and ref so that two different workflows, or the same workflow on two different branches, don't interfere with each other.

```mermaid
sequenceDiagram
    participant RunA as Run "commit 1"
    participant Group as Concurrency group
    participant RunB as Run "commit 2"

    RunA->>Group: start, claim group
    Note over RunA: build, test in progress
    RunB->>Group: start, same group
    Group-->>RunA: cancel-in-progress true, cancelled
    Group-->>RunB: proceeds
```
*A second commit on the same branch cancels the still-running pipeline from the first.*

**When to use each:**
- `cancel-in-progress: true` — CI builds and PRs. You want the latest commit. Old runs are waste.
- `cancel-in-progress: false` — deployments. You want serial, ordered deploys to avoid race conditions. Let the in-progress deploy finish before starting the next.

You can set concurrency at the workflow level (applies to all jobs) or at the individual job level (finer control).

**Edge case:** When a run is cancelled by a newer run, all of its in-progress jobs receive a cancellation signal. Steps can handle this gracefully with `if: always()` cleanup steps, but the window is short — the runner terminates relatively quickly after cancellation.

---

## The workflow (copy this)

This procedure walks you through building the canonical three-job pipeline from scratch. You'll verify each gate by forcing a passing and a failing scenario.

**Prerequisites:** A repository with a branch named `main`, and at least a trivial application (even an empty `app.js` or `main.py` works). You need push access to `main` and the ability to open pull requests.

### Step 1 — Scaffold the workflow file

Create `.github/workflows/pipeline.yml` in your repository. Start with only the trigger and the concurrency group:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs: {}
```

Commit this. The workflow will trigger but do nothing (no jobs). Open the Actions tab and confirm it appears without errors. This validates your YAML syntax before you add complexity.

### Step 2 — Add the build job with a job output

Replace `jobs: {}` with:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      artifact_version: ${{ steps.version.outputs.value }}
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Compute version string
        id: version
        run: |
          VERSION="build-${{ github.run_number }}-${GITHUB_SHA::7}"
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"
          echo "Version: $VERSION"

      - name: Simulate build
        run: |
          echo "Building application..."
          mkdir -p dist
          echo "Built at $(date)" > dist/app.txt
          echo "Build complete."
```

Push. Verify in the Actions tab that the `build` job succeeds and the "Compute version string" step prints a value like `build-1-a3f9c12`.

**What to look for:** In the step logs, the `echo "value=..."` line writes to `GITHUB_OUTPUT`. The job-level `outputs:` block then exposes that as `artifact_version`. Nothing else can see it yet — we haven't wired up a downstream job.

### Step 3 — Add the test job with a dependency

Add below `build:` (still inside `jobs:`):

```yaml
  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Run tests
        run: |
          echo "Running test suite..."
          echo "All tests passed."
          # To simulate failure, uncomment the next line:
          # exit 1
```

Push. Observe in the Actions tab that `test` does not start until `build` finishes. Click the workflow run and look at the visual graph — you should see an arrow from `build` to `test`.

**Force a failure:** Uncomment `exit 1` in the test step. Push again. Confirm that `build` succeeds, `test` fails, and — because we have no `deploy` yet but will soon — the downstream job will be skipped. This is the fail-fast cascade in action. Revert the `exit 1` before continuing.

### Step 4 — Add the deploy job with conditional logic and output consumption

```yaml
  deploy:
    runs-on: ubuntu-latest
    needs: [build, test]
    if: success() && github.ref == 'refs/heads/main'
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Deploy
        run: |
          echo "Deploying version: ${{ needs.build.outputs.artifact_version }}"
          echo "Simulated deploy to production complete."
```

Push directly to `main`. Verify all three jobs run in sequence and `deploy` logs the version string produced by `build`.

**Now test the branch gate:** Create a feature branch, push the same commit, and open a pull request. Observe in Actions that `build` and `test` run but `deploy` is skipped — because `github.ref` is the PR's head ref, not `refs/heads/main`.

**Force the status gate:** Uncomment `exit 1` in the test step, push to `main`. Confirm `test` fails and `deploy` is skipped even on `main`. The `success()` call in deploy's `if:` expression prevents deployment when upstream failed. Revert `exit 1`.

### Step 5 — Add a notification job that always runs

This demonstrates `always()` — a job that reports final status regardless of what happened upstream:

```yaml
  notify:
    runs-on: ubuntu-latest
    needs: [build, test, deploy]
    if: always()
    steps:
      - name: Report pipeline result
        run: |
          echo "Build result:  ${{ needs.build.result }}"
          echo "Test result:   ${{ needs.test.result }}"
          echo "Deploy result: ${{ needs.deploy.result }}"
```

Push. Force failures and successes and watch `notify` run every time, reporting the actual result of each upstream job. Note that when `deploy` is skipped (PR branch), its result is `skipped` not `failure`.

### Step 6 — Test concurrency cancellation

Open two terminal windows (or use your editor's git integration). Make two fast commits to `main` with a few seconds between them — enough to start the first run but not finish it. Observe in the Actions tab that the first run is cancelled and the second completes. The concurrency group is working.

---

## Produce the artifact

Here is the complete, annotated pipeline. Copy this into `.github/workflows/pipeline.yml`, read every comment, then delete the comments and make it yours:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Cancel any in-progress run for the same workflow + branch.
# This means: if you push a new commit, the old pipeline dies and
# the new one starts. Great for CI. Use cancel-in-progress: false
# for sequential deploys where you want no overlap.
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:

  # ── Job 1: Build ──────────────────────────────────────────────────────────
  # Runs first (no needs:). Exposes a job output so downstream jobs
  # can reference the version string without re-computing it.
  build:
    runs-on: ubuntu-latest
    outputs:
      artifact_version: ${{ steps.version.outputs.value }}
    steps:
      - uses: actions/checkout@v4

      - name: Compute version string
        id: version          # id is required so steps.version.outputs works
        run: |
          VERSION="build-${{ github.run_number }}-${GITHUB_SHA::7}"
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"

      - name: Simulate build
        run: |
          echo "Building..."
          mkdir -p dist && echo "Built" > dist/app.txt

  # ── Job 2: Test ───────────────────────────────────────────────────────────
  # Waits for build. On failure: build cascade cancels deploy automatically
  # because deploy's default if: includes success().
  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4

      - name: Run tests
        run: |
          echo "Running tests..."
          echo "All tests passed."

  # ── Job 3: Deploy ─────────────────────────────────────────────────────────
  # Two gates:
  #   1. success()  — both build and test must have succeeded
  #   2. github.ref — only deploy from main, not PRs or feature branches
  # Consumes build's job output via needs.build.outputs.artifact_version.
  deploy:
    runs-on: ubuntu-latest
    needs: [build, test]
    if: success() && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4

      - name: Deploy to production
        run: |
          echo "Deploying ${{ needs.build.outputs.artifact_version }}"
          echo "Deploy complete."

  # ── Job 4: Notify ─────────────────────────────────────────────────────────
  # if: always() overrides the default success() check, so this runs
  # whether the pipeline passed, failed, or was cancelled.
  # needs.*.result values: success | failure | cancelled | skipped
  notify:
    runs-on: ubuntu-latest
    needs: [build, test, deploy]
    if: always()
    steps:
      - name: Report results
        run: |
          echo "build:  ${{ needs.build.result }}"
          echo "test:   ${{ needs.test.result }}"
          echo "deploy: ${{ needs.deploy.result }}"
```

---

## Pitfalls

### Pitfall 1: Forgetting that `if:` defaults to `success()`

**Symptom:** You write a cleanup or notification job with `if: github.event_name == 'push'` and it never runs when upstream fails.

**Why:** Actions implicitly prepends `success() &&` to every `if:` expression that doesn't already include a status function.

**Fix:** Any job that must run regardless of upstream outcome needs `if: always()` or an explicit combination like `if: always() && github.event_name == 'push'`. Don't drop the event filter — just add the status function.

```yaml
# Wrong — silently skips on failure:
if: github.event_name == 'push'

# Right — runs on failure too:
if: always() && github.event_name == 'push'
```

### Pitfall 2: Missing the `id:` on the step that writes to GITHUB_OUTPUT

**Symptom:** The job output is always empty in downstream jobs. The build job itself succeeds.

**Why:** The job `outputs:` block references `steps.<id>.outputs.<name>`. If the step has no `id:`, the reference resolves to nothing. No error is thrown — it just silently becomes an empty string.

**Fix:** Add `id: <something>` to every step that writes to `GITHUB_OUTPUT` and that you intend to expose as a job output.

```yaml
# Wrong — no id:
- name: Compute tag
  run: echo "value=abc" >> "$GITHUB_OUTPUT"

# Right:
- name: Compute tag
  id: tag
  run: echo "value=abc" >> "$GITHUB_OUTPUT"
```

### Pitfall 3: Using `cancel-in-progress: true` on a deploy job

**Symptom:** Two deploys race. The first is cancelled mid-flight leaving infrastructure in an inconsistent state.

**Why:** Cancellation is immediate — there is no rollback logic in the cancellation itself.

**Fix:** Scoped concurrency groups. Put `cancel-in-progress: true` on the CI phase (build + test) and a separate group with `cancel-in-progress: false` on the deploy job, so deploys queue serially.

```yaml
# On the deploy job only:
concurrency:
  group: deploy-production
  cancel-in-progress: false
```

### Pitfall 4: Passing non-string data as a job output

**Symptom:** A downstream job receives garbled or truncated data when you try to pass a JSON blob or multiline string as a job output.

**Why:** Job outputs are strings, period. Newlines, quotes, and special characters can break the `GITHUB_OUTPUT` format if not handled carefully.

**Fix:** Serialize with `toJSON()` on the producing side:

```yaml
- id: data
  run: echo "value=$(echo '{"key":"val"}' | jq -c .)" >> "$GITHUB_OUTPUT"
```

And parse with `fromJSON()` on the consuming side:

```yaml
run: echo "${{ fromJSON(needs.build.outputs.data).key }}"
```

For very large payloads, use an artifact instead of a job output — outputs have a size limit (check current docs for the exact figure).

### Pitfall 5: `needs` only waits for direct parents, not transitive ones

**Symptom:** You have `build → test → deploy` but deploy only declares `needs: test`, expecting it also implies waiting for `build`. It does wait — but deploy cannot access `needs.build.outputs` because `build` is not in deploy's `needs:` list.

**Why:** The `needs` context in a job only includes that job's direct dependencies. `build` is not in deploy's context if deploy only lists `test`.

**Fix:** Always list every job you need to *reference* in `needs:`, even if the dependency is transitive for ordering purposes.

```yaml
# Wrong — deploy can't access needs.build.outputs:
deploy:
  needs: test

# Right:
deploy:
  needs: [build, test]
```

### Pitfall 6: Confusing `needs.<job>.result == 'success'` with `success()`

The status functions (`success()`, `failure()`, etc.) evaluate the aggregate result of *all* jobs listed in `needs:`. Checking `needs.build.result == 'success'` is a per-job check. Both are valid, but they answer different questions.

Use the status functions when you want "did everything I depend on succeed?". Use per-job result checks when you want nuanced logic like "run if build succeeded even if test was skipped."

### Pitfall 7: Expecting job-level `if:` to save minutes when the runner never starts

One clarification worth having: when a job's `if:` evaluates to false, GitHub Actions skips the job entirely — no runner is provisioned, no minutes are charged. The job shows as "skipped" in the UI with a grey icon. This is the behavior you want. It is *not* the case that a runner starts and then exits immediately.

---

## Terms used

**DAG (Directed Acyclic Graph)**
A graph of nodes (jobs) connected by directed edges (`needs:`) with no cycles. Edges mean "this job depends on that one." GitHub Actions validates at parse time that no cycles exist.

**`needs:`**
The job-level key that lists one or more other job names this job must wait for. Establishes ordering and enables the `needs` context for accessing upstream outputs and results.

**Job output**
A named string value that a job exposes to downstream jobs. Produced by writing `name=value` to `$GITHUB_OUTPUT` inside a step (with an `id:`), then declared in the job's `outputs:` block.

**`if:` expression**
A boolean expression that controls whether a job or step runs. Uses the Actions expression language. Implicitly wraps in `success() &&` unless a status function is explicitly included.

**`success()`**
Status function. Returns true when all jobs listed in `needs:` completed successfully. This is the implicit default for `if:` expressions that omit a status function.

**`failure()`**
Status function. Returns true when at least one job in `needs:` failed or was cancelled.

**`always()`**
Status function. Returns true unconditionally — even if upstream jobs failed or the workflow was cancelled. Required for cleanup and notification jobs that must always run.

**`cancelled()`**
Status function. Returns true when the workflow run was explicitly cancelled.

**`needs.<job>.result`**
A string field in the `needs` context holding the precise outcome of a specific upstream job: `success`, `failure`, `cancelled`, or `skipped`.

**Concurrency group**
A named string that acts as a mutex across workflow runs. Only one run sharing the same group name proceeds at a time.

**`cancel-in-progress`**
A boolean in the `concurrency:` block. When true, an incoming run cancels any currently-running run in the same group. When false, the new run queues behind the existing one.

**`continue-on-error`**
A step-level boolean. When true, a failing step does not fail the job — the job continues and is ultimately considered successful. Use sparingly.

---

## Going deeper

The pipeline you built in this lesson has one significant practical gap: the `test` job checks out code and runs tests, but it doesn't use the compiled output that `build` produced. In the real world, you'd want `build` to produce a binary or container image, upload it as an **artifact**, and have `test` and `deploy` download and use that exact artifact — guaranteeing you test what you built and deploy what you tested.

That's Lesson 5: **Matrix Builds, Caching, and Artifacts**. It covers the distinction between a cache (a best-effort speedup that may miss) and an artifact (a deliberate, durable output that must be there), plus how to design a cache key that actually hits on warm runs. It also introduces matrix builds, which let you run the same job across a range of OS and language versions in parallel — and the `if:` and `needs` patterns you learned here compose directly with matrices, so everything carries forward.

Before moving on, make sure you can answer these from memory:
- Why does `deploy` need both jobs in `needs: [build, test]` rather than just `needs: test`?
- What does `if: failure()` evaluate to if an upstream job was *skipped* rather than failed?
- When would you set `cancel-in-progress: false` on a concurrency group?

If any of those are fuzzy, re-read the relevant section before proceeding. The matrix and artifact patterns in Lesson 5 assume this DAG reasoning is solid.
