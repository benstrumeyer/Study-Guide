# GitHub Actions — CI/CD: Tools

> The staff engineer's instrument panel — what you reach for to see, reproduce, and reshape a pipeline, and what to wire up *before* the incident so the run tells you the truth on the first read.

GitHub Actions gives you a declarative YAML surface and then runs it on machines you never see. That gap — between the workflow you wrote and the run that actually happened on an ephemeral VM — is where all the confusion lives. Your tools exist to close that gap: to make the invisible run visible, to pull it down onto your own laptop, to check the YAML before it ever fires, and to leave a trail you can read after the runner is gone. This is not the tutorial tour. This is what you actually keep on the panel.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **The Actions tab / run view** | What did each job and step actually do, in what order, and where did it fail? | Always first — it is the ground truth for any run |
| **Step debug logging** (`ACTIONS_STEP_DEBUG`, `ACTIONS_RUNNER_DEBUG`) | What did the runner and the actions do internally that the normal log hides? | When the normal log is too quiet to explain a failure |
| **Job summaries** (`$GITHUB_STEP_SUMMARY`) | What's the human-readable verdict of this run without scrolling logs? | Wire it in advance so every run self-reports its key facts |
| **`gh` CLI** (`gh run`, `gh workflow`) | How do I list, watch, inspect, download, and re-run without leaving the terminal? | Fast iteration, scripting, pulling logs/artifacts down |
| **`act` (local runner)** | Does this workflow's *logic* work without pushing a commit? | Tightening the edit-run loop on job graph / step logic |
| **`actionlint` (static linter)** | Is this YAML even valid — expressions, `needs`, contexts, shell? | Pre-commit and in CI, before a run is ever spent |
| **`action-tmate` / interactive session** | What does the runner filesystem *actually* look like right now? | A failure that only reproduces on the hosted runner |
| **Re-run (failed jobs / with debug)** | Is this failure deterministic or flaky, and does more logging expose it? | Distinguishing a real bug from an intermittent one |
| **OIDC token claims / `permissions` audit** | Who is this run allowed to be, and what can its token touch? | Deploy failures, auth errors, security review |

## Core tools, deeply

### The Actions tab and the run view

**What it is.** The web UI (and its API twin) that renders a run as the workflow → job → step tree the [concepts ladder](./concepts.md) describes, with per-step collapsible logs, timing on every job, the event that triggered it, and the commit SHA it ran against.

**How a staff engineer actually uses it.** Not by scrolling logs top to bottom. You read it *structurally* first: which jobs are green, which are red, which were skipped, and — critically — which never started because a `needs` upstream failed. A red `deploy` under a red `test` is not two bugs; it's one bug and a correctly-behaving gate. You look at the *timing bars* before the logs, because the story of a slow pipeline is written in the critical path, not in any single step. You check the *trigger and ref* in the run header before you believe anything, because half of "it didn't run" is really "it ran on a different event or branch than you think." Only once you know *which* step failed do you open *that* step's log.

**One power move.** Open the failed step, then use the log's per-line timestamps and permalink: every log line is individually linkable. When you hand a teammate "why did prod deploy pick up the old artifact," you send them the exact line, not "look at the deploy job." Precision in a link is precision in the conversation.

**Blind spot.** It shows you what the run *emitted*, not what it *was*. If a step swallowed an error, printed nothing on the real failure, or a secret was masked into `***`, the UI faithfully shows you the silence. It also cannot show you state that existed on the ephemeral VM and vanished — the file that wasn't there, the env var that was empty — unless a step happened to print it.

### Step and runner debug logging

**What it is.** Two switches — repository/environment secrets or variables named `ACTIONS_STEP_DEBUG` and `ACTIONS_RUNNER_DEBUG`, set to `true` — that make the runner emit the verbose internal logging it normally suppresses: action inputs as resolved, context evaluation, the runner's own bookkeeping.

**How a staff engineer actually uses it.** Sparingly and temporarily. The normal log is deliberately quiet; you flip debug on when a step fails for reasons the quiet log can't explain — an action receiving an input you didn't expect, an expression evaluating to empty, a path that isn't where you think. Then you re-run the single failed job with debug enabled, read what you need, and turn it back off, because debug logs are noisy and can surface more of the internal plumbing than you want sitting in run history.

**One power move.** Turn debug on, re-run *only the failed job* (not the whole workflow), read the resolved inputs to the action that broke. Nine times in ten the bug is "the action got an empty string / the wrong path" and the resolved-input dump names it instantly.

**Blind spot.** It makes actions and the runner more verbose; it does not make *your* `run` steps verbose. If your own shell script fails silently, debug logging won't save you — that's on you to instrument with `set -x` or explicit echoes. And it never un-masks a secret, so a bug rooted in a wrong secret value stays invisible.

### Job summaries (`$GITHUB_STEP_SUMMARY`)

**What it is.** A file path, exposed to every step as `$GITHUB_STEP_SUMMARY`, that you append Markdown to. Whatever you write renders as a formatted panel on the run's summary page — tables, links, verdicts — separate from the raw logs.

**How a staff engineer actually uses it.** As the run's *executive summary*. Logs are for forensics; the summary is for the human who just wants to know "what did this deploy actually ship, and to where." You write the resolved version, the image tag, the target environment, the test counts, the coverage delta — the five facts someone will ask about in Slack — into the summary so nobody has to spelunk. It turns "read 4,000 log lines" into "read one panel."

**One power move.** Have the deploy job append the exact artifact digest and target environment to the summary. When someone asks "did the hotfix actually go out," the answer is a glance, not an investigation — and it's preserved in run history for the postmortem.

**Blind spot.** It's only as honest as what you choose to write. A summary that says "deploy succeeded" because the step exited 0 — while the app is broken — is worse than no summary, because it *looks* authoritative. The summary reflects your claims, not reality; keep it to facts the run actually verified.

### The `gh` CLI

**What it is.** GitHub's official command-line client. Its `gh run` and `gh workflow` command groups let you list runs, view a run and its logs, watch a run live, download its artifacts and logs, trigger a `workflow_dispatch`, and re-run failed jobs — all from the terminal.

**How a staff engineer actually uses it.** As the fast path that skips the browser entirely. You list recent runs to spot a pattern, view a specific run's log without clicking through the tree, watch a run stream to completion while you keep working, and pull artifacts or full logs down to your machine to grep them locally — because grep over a downloaded log beats scrolling a web pane every time. When you need to reproduce a manual trigger repeatedly with different inputs, you fire `workflow_dispatch` from the CLI in a loop instead of filling a form ten times.

**One power move.** Download the run's logs to disk and grep them locally. The web UI makes you hunt one step at a time; a local `grep` across the whole run finds the one line where an env var was empty across every job at once.

**Blind spot.** It's a client over the same data the UI shows — so it inherits the UI's blind spots. It cannot show you anything the run didn't emit, and it can't reach *inside* a still-running ephemeral VM. For that you need an interactive session.

### `act` — running workflows locally

**What it is.** A third-party tool (`nektos/act`) that reads your workflow files and executes the jobs locally in Docker containers, approximating the hosted-runner environment so you can run a workflow without pushing.

**How a staff engineer actually uses it.** To collapse the punishing edit-push-wait-read loop when you're iterating on *logic* — job dependencies, conditionals, step wiring, matrix shape. Instead of burning a commit and two minutes of queue-plus-run per attempt, you run it on your laptop in seconds. It's the difference between ten iterations an hour and ten a day when you're debugging a stubborn `if:` expression or a `needs` graph that isn't sequencing the way you expect.

**One power move.** Reach for it when the bug is in the *shape* of the pipeline, not the environment: does `deploy` correctly wait for `test`, does the conditional gate fire on the right ref. Those you can nail locally in seconds and only confirm once on the real runner.

**Blind spot.** It is an *approximation*, not the real thing. The container images differ from GitHub's hosted images, OIDC and real secrets aren't there, some contexts and events are simulated, and hosted-only behaviors won't reproduce. Anything that depends on the genuine runner environment — a specific preinstalled tool version, cloud auth, a platform quirk — must still be verified on GitHub. Use it to fail fast on logic; never to *prove* the real run works.

### `actionlint` — static analysis for workflows

**What it is.** A linter dedicated to GitHub Actions YAML. It checks workflow syntax, validates expression syntax inside `${{ }}`, verifies context references and `needs` relationships, and can shellcheck your `run` blocks.

**How a staff engineer actually uses it.** As the gate that stops you spending a real run to discover a typo. A misspelled context, an expression that references a job not in `needs`, a shell quoting bug in a `run` step — actionlint catches these at edit time, before the workflow ever fires. You run it in a pre-commit hook and as a required check so a broken workflow file can't merge. It is the cheapest feedback in the whole toolbox: no runner, no queue, no minutes.

**One power move.** Put it in CI as a required check on any PR that touches `.github/workflows/`. Workflow files are the one kind of code that can't be meaningfully unit-tested; a linter as a merge gate is the closest thing you have to a test suite for them.

**Blind spot.** It checks *form*, not *meaning*. It will bless a perfectly-valid workflow that deploys to the wrong environment, grants a wildly over-broad token, or caches on a key that never hits. Syntax green is not logic correct.

### Interactive runner sessions (`action-tmate` and kin)

**What it is.** An action that pauses a running job and hands you an SSH/web terminal *into the live hosted runner*, so you can poke the actual VM mid-run: inspect the filesystem, print env vars, run the failing command by hand.

**How a staff engineer actually uses it.** As the last resort for the "only fails on the runner" bug — the one that works on your laptop and in `act` but dies on GitHub's image. You add the step conditionally, trigger a run, connect, and *see the real environment*: is the file actually there, is the tool the version you assumed, is the working directory what you think. It answers questions the logs structurally cannot, because you're standing inside the machine while it's still alive.

**One power move.** Gate it behind a manual `workflow_dispatch` input or an `if:` so it only activates when you ask — you never want an interactive-pause step firing on every push, and never on a workflow exposed to fork PRs.

**Blind spot.** It's invasive and holds a runner (and its minutes) open while you're connected. It's a debugging instrument, not something that belongs in a normal pipeline — and on any workflow reachable by untrusted contributors it's a security hole, because it's literally remote shell access to your runner. Use it, get your answer, rip it out.

## Choosing under pressure

**"A deploy just failed and I don't know why."** Actions tab first — read the job tree structurally to find *which* step failed and confirm it isn't just a skipped job downstream of a real failure. Open that step's log. If the log is too quiet to explain it, re-run the failed job with step debug logging on. Do not touch `act` or tmate yet; you haven't earned the cost.

**"It works on my machine but fails in CI."** This is an environment-delta bug. Skip local reproduction — the whole point is that local *works*. Go to an interactive runner session (or, more cheaply, add temporary steps that print the tool versions, the working directory, and the relevant env). You're hunting the difference between your box and the hosted image.

**"I'm iterating on the job graph / a conditional / a matrix and each push costs me two minutes."** `act` locally to get the logic right in seconds, then one confirming run on GitHub. The bug is in the shape, and the shape is exactly what local execution nails.

**"A workflow won't even start, or the YAML is suspect."** `actionlint` before anything else — it's free and instant, and "won't start" is usually a syntax or context error it names immediately. Then check the run header for the trigger/ref, because the other half of "won't start" is "fired on an event you didn't expect."

## Setup that pays rent

The staff move is that the incident is *not* the time to add logging. You wire the instruments in while it's calm, so that when a run fails at 2am the run already tells you the truth.

- **Job summaries on every meaningful job, from day one.** Have build and deploy jobs append the resolved version, the artifact digest, and the target environment to `$GITHUB_STEP_SUMMARY`. When the postmortem asks "what actually shipped," the answer is already sitting in run history — you don't get to add it retroactively to the run that already happened.

- **`actionlint` as a required check.** Wire it before you have a workflow-file bug in production, not after. It's the only test harness workflow YAML has.

- **Explicit `permissions` blocks everywhere, defaulting to `contents: read`.** Set least privilege while nothing is on fire. When a deploy later fails on a token scope, a *tight* permissions block makes the missing scope obvious; a broad one hides it and hands an attacker the keys (see [concepts §6](./concepts.md) and the [secrets-management guide](../secrets-management/_index.md)).

- **Concurrency groups on deploy-class workflows.** Configure them before two deploys race, not after a stacked deploy corrupts an environment. The staff engineer prevents the incident class that's hardest to debug after the fact.

- **Pin third-party actions to full commit SHAs and record why.** Do the pinning in the calm, as [concepts §9](./concepts.md) and the [supply-chain-security guide](../supply-chain-security/_index.md) argue — a supply-chain compromise is not something you debug live; it's something you prevented or didn't.

- **A house convention for debug output.** Decide in advance how your `run` steps signal what they're doing (a `set -x` guard behind an input, structured echoes at the boundaries). The run that fails silently is the one whose author never agreed on what "loud enough" means.

See also: [./concepts.md](./concepts.md) for the ladder these tools serve, and [./debug.md](./debug.md) for the playbook that puts them in sequence.
