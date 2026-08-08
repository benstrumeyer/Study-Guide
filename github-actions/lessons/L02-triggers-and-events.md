# Triggers and Events: Making Workflows Fire at the Right Time
> **The `on:` key is your workflow's alarm clock**: it decides when GitHub wakes your pipeline up, and what it hands your steps when it does.

**Tier:** Beginner  ·  **Lesson handle:** Build one workflow that fires on three triggers — push to main, any pull_request, and a manual workflow_dispatch with a string input — and have an early step print `github.event_name`, `github.ref`, and the dispatch input so you can prove from the logs which trigger fired and what context it carried.

---

## Intuition

Imagine you work a help desk. Your phone rings for three reasons: someone walks in and drops a ticket on your desk (a push), a coworker pings you asking for a review (a pull request), or your manager calls you directly and says "run this now" (a manual dispatch). Same desk, same you — but the _reason_ you got activated is different, and whoever called you hands you different information depending on how they reached you.

GitHub Actions works the same way. Your workflow file sits quietly in `.github/workflows/` doing nothing. The `on:` block is the list of phone lines that are open. When one of those lines rings, GitHub wakes the workflow up and hands it an _event payload_ — a JSON blob describing exactly what happened: which branch changed, who pushed, what the PR number is, or what inputs the human typed before hitting "Run workflow."

Every subsequent step in your workflow can interrogate that payload through the `github` context object. So the first thing any serious workflow should do is print what triggered it. That one-liner earns its weight a hundred times over when you are debugging at midnight wondering why a deploy fired unexpectedly.

---

## What's Actually Happening

### The `on:` key: one or many events

Every workflow file must have exactly one `on:` key at the top level. Its value can be:

- A single event name string: `on: push`
- A list of event names: `on: [push, pull_request]`
- A map of event names to filter configurations (by far the most common in real projects):

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: "Which env to target"
        required: true
        default: "staging"
```

When you use the map form, each key is an event type and its value is a set of filters or options that narrow when that event type actually fires your workflow.

### The event queue inside GitHub

When something happens in your repository — a commit is pushed, a PR is opened, a release is published — GitHub creates an _event object_ and routes it to every workflow whose `on:` configuration matches. This is asynchronous: the push completes immediately, and the workflow start may lag by a few seconds to a few minutes depending on runner availability. The workflow does not block the push.

Each triggered run receives a snapshot of the event payload frozen at the moment the trigger fired. Steps can read that snapshot but cannot modify it.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Repo as GitHub Repository
    participant GH as GitHub Events
    participant WF as Workflow Run

    Dev->>Repo: git push
    Repo->>GH: create event object
    GH-->>WF: dispatch push event, payload frozen
    Note over Repo: push completes immediately, does not block

    Dev->>Repo: open pull request
    Repo->>GH: create event object
    GH-->>WF: dispatch pull_request event, payload frozen

    Dev->>GH: click "Run workflow"
    GH-->>WF: dispatch workflow_dispatch event, payload frozen
```
*Each trigger creates its own frozen event snapshot, and the workflow run starts asynchronously after it.*

### The `github` context object

Inside any expression or `${{ }}` interpolation in your workflow, the `github` context is always available. The most useful fields:

| Field | What it contains |
|---|---|
| `github.event_name` | The string name of the event that triggered this run: `"push"`, `"pull_request"`, `"workflow_dispatch"`, etc. |
| `github.ref` | The full Git ref that was involved: `"refs/heads/main"`, `"refs/pull/42/merge"`, `"refs/tags/v1.2.0"` |
| `github.sha` | The commit SHA the runner checked out |
| `github.actor` | The login of the user or app that triggered the run |
| `github.repository` | `"owner/repo-name"` |
| `github.event` | The full event payload as a parsed object — `github.event.pull_request.number`, `github.event.inputs.environment`, etc. |

You will use these constantly. Printing them at the start of a workflow is not cargo-cult logging — it is the fastest way to debug "why did this run" questions.

### Event filters: branches, tags, paths

Most events accept filter sub-keys that let you be surgical about which activity fires your workflow.

**Branch filters** (`branches` / `branches-ignore`):

```yaml
on:
  push:
    branches:
      - main
      - "release/**"
```

This fires on pushes to `main` or any branch whose name starts with `release/`. The `**` glob matches any number of path segments. `branches-ignore` is the complement — fire on everything _except_ the listed patterns. You cannot use both in the same event block.

**Tag filters** (`tags` / `tags-ignore`):

```yaml
on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+"
```

Tag filters use the same glob syntax. This is how release pipelines are typically gated: a human pushes a version tag and the release workflow fires. Note that `branches` and `tags` filters under `push` are OR'd — a push matches if it matches _either_ the branch filter _or_ the tag filter.

**Path filters** (`paths` / `paths-ignore`):

```yaml
on:
  push:
    branches: [main]
    paths:
      - "src/**"
      - "package.json"
```

This fires only when a push to `main` touches at least one file matching those patterns. Path filters are extremely useful for monorepos: a docs change should not re-run the entire test suite. Again, `paths` and `paths-ignore` are mutually exclusive within one event block.

One important subtlety: if you combine `branches` and `paths`, _both_ must match. A push to `main` that only touches `README.md` would not fire the workflow above, because `README.md` doesn't match `src/**` or `package.json`.

### `workflow_dispatch`: the manual trigger

`workflow_dispatch` lets a human (or an API call) start a run on demand from the Actions tab. Its killer feature is `inputs`: named parameters the caller must supply before the run starts.

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment (staging or production)"
        required: true
        default: "staging"
        type: choice
        options:
          - staging
          - production
      dry_run:
        description: "Skip actual deployment"
        required: false
        default: "false"
        type: boolean
```

Inside the workflow, inputs are accessed via `github.event.inputs.environment` or the `inputs` context (both work, but `inputs` context is the more modern form).

Input types include `string`, `boolean`, `choice`, and `number`. If you use `type: choice`, the UI renders a dropdown; `type: boolean` renders a checkbox. For `required: true` inputs without defaults, the UI forces the user to fill in a value before allowing the run to start.

`workflow_dispatch` only appears in the UI for branches that have the workflow file — specifically, the file must exist on the branch you're trying to run from. If you add the trigger on a feature branch but the file doesn't exist on `main`, you can still dispatch it, but you'd need to select the branch in the UI.

### `schedule`: the cron trigger

```yaml
on:
  schedule:
    - cron: "0 9 * * 1-5"
```

This fires at 09:00 UTC Monday through Friday. GitHub uses standard five-field cron syntax: `minute hour day-of-month month day-of-week`. All times are UTC.

Two important reliability caveats the docs are honest about:

1. Scheduled workflows may be delayed during periods of high load on GitHub's infrastructure. A workflow scheduled for 09:00 might start at 09:07 or later. Do not build systems that depend on precise timing.
2. GitHub will disable scheduled workflows on repositories that have been inactive for a period of time (no commits, no interactions). You will receive an email warning before this happens. To keep a scheduled workflow alive in an otherwise quiet repo, you need some periodic activity.

Because of these caveats, scheduled runs are appropriate for things like nightly reports, weekly dependency audits, or cache warming — tasks where "approximately at this time" is fine. They are not appropriate for time-critical business processes.

### `pull_request` vs. `pull_request_target`: the safety fork

This distinction is one of the most important security concepts in all of GitHub Actions, so it deserves its own explanation even at the beginner tier.

**`pull_request`** runs in the context of the _pull request's head branch_ — the contributor's code. This is the safe default. Because the contributor could have modified the workflow file itself, GitHub restricts its capabilities: the run gets a read-only `GITHUB_TOKEN` and no access to repository secrets. This means a malicious PR cannot use the CI pipeline to exfiltrate secrets.

**`pull_request_target`** runs in the context of the _base branch_ (your `main`), regardless of what the PR changed. It has full write-scope `GITHUB_TOKEN` and can access secrets. It was designed for use cases like "post a comment on the PR with test results" — actions that need write access but should be triggered by a PR.

The danger: if you use `pull_request_target` and then check out the PR's code (`actions/checkout` with the PR ref), you are running an untrusted contributor's code with full secret access. This is a known critical vulnerability pattern that has affected real projects. The rule of thumb:

- Use `pull_request` for anything that builds or tests code from the PR.
- Use `pull_request_target` only for actions that need write permissions, and never check out the PR's code in those workflows.

At this stage, you should simply default to `pull_request` and treat `pull_request_target` as a "here be dragons" sign until you need it and understand why.

```mermaid
flowchart TD
    A["Need to react to a pull_request event"] --> B{"Does the job need write access<br/>or repository secrets?"}
    B -->|No, just build or test the PR code| C["Use pull_request<br/>runs on head branch, read-only token, no secrets"]
    B -->|Yes, e.g. post a comment| D["Use pull_request_target<br/>runs on base branch, write token, has secrets"]
    D --> E{"Does the workflow check out<br/>the PR's head code?"}
    E -->|Yes| F["Danger, untrusted code runs with privileged secrets"]
    E -->|No| G["Safe, write access without running untrusted code"]
```
*`pull_request_target` is only safe when it never checks out the contributor's own code.*

### Activity types: narrowing within an event

Some events have multiple _activity types_ — specific actions within the broader event. For example, a `pull_request` event fires when a PR is opened, but also when it's synchronized (new commits pushed), labeled, closed, reopened, etc.

By default, most events fire on a sensible subset of their activity types (for `pull_request`, that's `opened`, `synchronize`, and `reopened`). You can override this:

```yaml
on:
  pull_request:
    types: [opened, labeled]
```

This workflow only fires when a PR is first opened or when a label is added. Knowing this is available is enough for now — you will reach for `types` when you build label-driven automations or need to react specifically to PR merges.

---

## The Workflow (Copy This)

Here is the complete hands-on procedure to build the three-trigger workflow from the lesson handle.

**Step 1: Create the repository structure.**

In a GitHub repository (any existing one, or a fresh one you create for this guide), create the directory `.github/workflows/` if it doesn't exist. All workflow YAML files live here.

**Step 2: Create the workflow file.**

Create `.github/workflows/learn-triggers.yml` with this content:

```yaml
name: Learn Triggers

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
    inputs:
      greeting:
        description: "A word to print in the logs"
        required: true
        default: "hello"

jobs:
  inspect:
    runs-on: ubuntu-latest
    steps:
      - name: Print trigger context
        run: |
          echo "Event name  : ${{ github.event_name }}"
          echo "Ref         : ${{ github.ref }}"
          echo "SHA         : ${{ github.sha }}"
          echo "Actor       : ${{ github.actor }}"
          echo "Dispatch input (greeting): ${{ github.event.inputs.greeting }}"

      - name: Show full event payload
        run: echo '${{ toJSON(github.event) }}'
```

**Step 3: Commit and push to main.**

```bash
git add .github/workflows/learn-triggers.yml
git commit -m "Add learn-triggers workflow"
git push origin main
```

Go to the repository's Actions tab. You should see a run triggered by your push. Open it, open the `inspect` job, and expand the "Print trigger context" step. You will see:

```
Event name  : push
Ref         : refs/heads/main
SHA         : <the commit sha>
Actor       : <your github login>
Dispatch input (greeting):
```

The greeting is blank because a push doesn't carry dispatch inputs — that field simply evaluates to empty string. This is exactly what you want to see: the context faithfully represents what triggered the run.

**Step 4: Open a pull request.**

Create a new branch, make any trivial change (add a blank line to a file), push it, and open a pull request against `main`. The workflow fires again because `pull_request` is in the `on:` block with no additional filters, meaning it matches all PRs against all branches. This time the logs show:

```
Event name  : pull_request
Ref         : refs/pull/1/merge
```

Note the ref format: GitHub creates a synthetic merge commit for PRs so the runner tests the merged state, not just the head branch. The actual head branch ref is available at `github.event.pull_request.head.ref` inside the event payload.

**Step 5: Trigger a manual dispatch.**

Go to Actions → "Learn Triggers" → "Run workflow". GitHub shows a form with your `greeting` input pre-filled with `"hello"`. Change it to `"world"` and click "Run workflow". After the run completes, check the logs:

```
Event name  : workflow_dispatch
Ref         : refs/heads/main
Dispatch input (greeting): world
```

You have now confirmed all three triggers fire correctly and carry distinguishable context. This is your proof of concept.

**Step 6 (optional): Add a path filter and observe the behavior.**

Modify the `push` trigger to add a path filter:

```yaml
on:
  push:
    branches: [main]
    paths:
      - "src/**"
```

Commit and push a change to a file outside `src/` — say, `README.md`. Go to Actions. Notice: no new run was triggered. Now push a change inside `src/`. The run fires. This is path filtering in action.

---

## Produce the Artifact

Your completed artifact is a workflow file at `.github/workflows/learn-triggers.yml` that:

1. Fires on push to `main`
2. Fires on any pull request (all branches, default activity types)
3. Fires on manual dispatch with a required string input named `greeting`
4. In its first step, prints `github.event_name`, `github.ref`, `github.sha`, `github.actor`, and `github.event.inputs.greeting`
5. In its second step, dumps the full event payload via `toJSON(github.event)`

Here is the final reference version with comments explaining each piece:

```yaml
name: Learn Triggers

on:
  # Fire when commits land on main
  push:
    branches: [main]

  # Fire when any PR is opened, updated, or reopened (default activity types)
  # No filters means: all branches, all PRs
  pull_request:

  # Allow manual runs with a custom input
  workflow_dispatch:
    inputs:
      greeting:
        description: "A word to print in the logs"
        required: true
        default: "hello"
        type: string

jobs:
  inspect:
    runs-on: ubuntu-latest
    steps:
      - name: Print trigger context
        run: |
          echo "Event name  : ${{ github.event_name }}"
          echo "Ref         : ${{ github.ref }}"
          echo "SHA         : ${{ github.sha }}"
          echo "Actor       : ${{ github.actor }}"
          echo "Dispatch input (greeting): ${{ github.event.inputs.greeting }}"

      - name: Dump full event payload
        run: echo '${{ toJSON(github.event) }}'
```

When you look at the logs for each trigger type, the `Event name` line will differ, and the `Dispatch input` line will only be populated for `workflow_dispatch` runs. Everything else compiles cleanly for all three.

---

## Pitfalls

### Pitfall 1: Writing `on: push` when you mean `on: push: branches: [main]`

If you write `on: push` with no filters, the workflow fires on every push to every branch — feature branches, fix branches, all of them. In a busy repository this generates noise and wastes minutes. Always add at least a branch filter to `push`.

**Fix:** Use the map form and specify `branches`.

---

### Pitfall 2: Wondering why your scheduled workflow hasn't run

Schedule triggers are evaluated against the default branch of the repository. If your `schedule:` block is only on a feature branch and not yet merged to `main` (or whatever your default branch is), it will never fire.

**Fix:** Merge the workflow file containing `schedule:` to the default branch before expecting scheduled runs.

---

### Pitfall 3: Using `pull_request_target` when you mean `pull_request`

This is the security mistake mentioned above. It's often done by copy-pasting an example that used `pull_request_target` for a comment-posting workflow, then adding a `actions/checkout` step without realizing that combination runs untrusted code with privileged tokens.

**Fix:** Default to `pull_request`. Only reach for `pull_request_target` when you have a specific need for write access from a PR trigger, and in that case, never check out the PR's head code.

---

### Pitfall 4: Combining `branches` and `paths` and being surprised when neither fires alone

If you specify both `branches` and `paths` under a `push` event, _both_ conditions must be satisfied simultaneously. A push to `main` that only touches docs won't fire if your `paths` filter excludes docs. A push to a feature branch that touches `src/` won't fire if your `branches` filter only lists `main`.

This is AND logic, not OR logic.

```mermaid
flowchart TD
    A["Push happens"] --> B{"Branch matches<br/>branches filter?"}
    B -->|No| X["Workflow does not fire"]
    B -->|Yes| C{"Changed files match<br/>paths filter?"}
    C -->|No| X
    C -->|Yes| Y["Workflow fires"]
```
*Both conditions must pass — a branch match alone, or a path match alone, is not enough.*

**Fix:** Review your filters as a conjunction. If you want "main pushes OR src changes," you would need two separate `push` entries — but note that the map form doesn't support duplicate keys. In practice, pick one primary filter and let the other be broad, or use `paths-ignore` to exclude non-triggering directories instead.

---

### Pitfall 5: `workflow_dispatch` input not showing up — the workflow file isn't on the selected branch

When you open the "Run workflow" dropdown, GitHub asks which branch to run from. The workflow file must exist on that branch. If you add `workflow_dispatch` on a branch that isn't merged yet, you can run it by selecting that branch in the dropdown. But if the file doesn't exist there at all, the trigger simply doesn't appear.

**Fix:** Ensure the workflow file with `workflow_dispatch` is present on whatever branch you're dispatching from. For team-wide manual triggers, this means merging the file to your default branch first.

---

### Pitfall 6: Using `${{ github.event.inputs.greeting }}` and getting a blank value

If you reference a dispatch input in a step that runs for push or pull_request events, the expression evaluates to an empty string — not an error, just empty. This is correct behavior. But it can confuse you if you forget which trigger is active.

**Fix:** Use `github.event_name` to conditionally show or skip steps that only make sense for specific triggers, or simply accept that input fields are blank for non-dispatch runs.

---

### Pitfall 7: Assuming scheduled workflows run at exact clock times

Many engineers schedule a nightly workflow at midnight UTC expecting it to start within a minute. In reality, GitHub's scheduler runs best-effort and may delay runs during high traffic periods.

**Fix:** Design scheduled workflows to be tolerant of delay. If exact timing matters, use an external scheduler that triggers via the GitHub API's `workflow_dispatch` endpoint.

---

### Pitfall 8: Forgetting that `branches-ignore` and `branches` are mutually exclusive

Trying to use both in the same event block causes a workflow validation error.

```yaml
# This will fail validation
on:
  push:
    branches: [main]
    branches-ignore: [dev]  # ERROR: cannot use both
```

**Fix:** Pick one. Use `branches` to whitelist, or `branches-ignore` to blacklist. You rarely need both.

---

## Terms Used

**`on:`** — The top-level workflow key that declares which GitHub events (and optional filters) will trigger the workflow.

**event** — A thing that happened in GitHub: a push, a pull request action, a release, a scheduled time, a manual dispatch. Each event type has a documented payload schema.

**event payload** — The JSON object GitHub passes to the workflow describing the event in full detail. Accessible via the `github.event` context.

**`github` context** — A workflow-scoped object available in all expressions (`${{ }}`) containing metadata about the current run: `event_name`, `ref`, `sha`, `actor`, `repository`, `event`, and more.

**`github.event_name`** — The string name of the event that triggered the current run (e.g., `"push"`, `"pull_request"`, `"workflow_dispatch"`).

**`github.ref`** — The full Git ref involved in the trigger (e.g., `"refs/heads/main"`, `"refs/pull/7/merge"`, `"refs/tags/v2.0.0"`).

**branch filter** — A `branches:` or `branches-ignore:` list under an event that limits which branches must be involved for the workflow to fire.

**path filter** — A `paths:` or `paths-ignore:` list under an event that limits which file paths must be touched for the workflow to fire.

**tag filter** — A `tags:` or `tags-ignore:` list under a `push` event that fires the workflow when a matching tag is pushed.

**`workflow_dispatch`** — A manual trigger event. Allows a human or API caller to start a run on demand, optionally with named inputs.

**inputs** — Named parameters declared under `workflow_dispatch:` that the caller must supply. Accessed via `github.event.inputs.<name>` or the `inputs` context.

**`schedule`** — A trigger that fires the workflow on a cron schedule, expressed in standard five-field UTC cron syntax.

**`pull_request`** — A trigger that fires when PR activity occurs, running in the context of the contributor's head branch with restricted token permissions. The safe default for CI.

**`pull_request_target`** — A trigger that fires in the context of the base branch (e.g., `main`) with full token permissions. Dangerous if combined with checking out the PR's code.

**activity types** — The specific actions within an event that cause it to fire (e.g., for `pull_request`: `opened`, `synchronize`, `closed`). Configurable via the `types:` key.

**`toJSON()`** — A built-in workflow expression function that serializes a context object to a JSON string, useful for dumping full payloads in logs.

---

## Going Deeper

**The runner environment.** Now that you know when your workflow fires and what it carries in context, the next rung asks: _where_ does it run, and how does data flow between steps? The runner model (Lesson 3) explains the ephemeral VM behind `runs-on: ubuntu-latest`, how to pin toolchains, and why you cannot pass data between steps through bare shell variables — you need `GITHUB_OUTPUT` instead.

**Filters you haven't tried.** This lesson covered the most common filters: `branches`, `paths`, and `tags`. GitHub also supports `paths-ignore`, `branches-ignore`, and `tags-ignore` for exclusion-first thinking, and the `types:` key for activity-type filtering within events like `pull_request`. The GitHub Actions documentation has a complete event catalog with every supported activity type — worth bookmarking.

**Accessing the full event payload.** The `github.event` object's structure is different for every event type. A `push` event has `github.event.commits`; a `pull_request` event has `github.event.pull_request.number` and `github.event.pull_request.head.sha`. When you're building logic that depends on the event, the "Events that trigger workflows" page in GitHub's docs is your reference for what each payload contains.

**The `on: push` vs `on: push: branches:` gotcha.** Before moving on, double-check your real project workflows and confirm they all use branch or path filters on the `push` event. Unfiltered push triggers are the single most common cause of "why is CI running on my draft branch" confusion.

**Repository dispatch and external triggers.** There is a fourth common trigger pattern not covered here: `repository_dispatch`, which lets external systems fire your workflow via an API POST. This is how webhook-driven automations (deploy on Jira ticket close, etc.) are built. Reach for it after you're comfortable with the four triggers in this lesson.

> **Bridge to Lesson 3:** You can now control _when_ your workflow wakes up. Next, you'll learn what it wakes up _on_ — the ephemeral virtual machine that runs your steps — and the precise mechanics of passing data from one step to the next without losing it to the runner's process boundaries.
