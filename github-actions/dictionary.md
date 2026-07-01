---
title: "GitHub Actions — CI/CD: Exhaustive Dictionary"
tags: [github-actions, ci-cd, devops, dictionary]
---

# GitHub Actions — CI/CD: Exhaustive Dictionary

Alphabetically sorted. Every term of art defined plainly. Specific numeric limits (storage quotas, timeout maximums, concurrency caps) change with GitHub's pricing tiers — treat any numbers here as illustrative and verify against current GitHub docs.

---

## A

**action**
The smallest reusable unit in GitHub Actions — a single task that can be called from a step. Actions are distributed via the GitHub Marketplace or referenced directly from a repository path. There are three kinds: JavaScript actions, Docker container actions, and composite actions.

**action.yml (metadata file)**
The manifest that every action must include at its repository root. It declares the action's name, description, inputs, outputs, and the entrypoint (`runs` block). GitHub reads this file to understand how to invoke the action and what parameters it accepts.

**approval gate**
See *required reviewer* and *protection rule*. When a deployment environment requires a reviewer, the workflow pauses at the deployment job and cannot proceed until a designated person or team approves it in the GitHub UI.

**artifact**
A file or directory produced by a workflow job and uploaded so it can be shared with later jobs or downloaded after the run. Artifacts are stored temporarily on GitHub's infrastructure (retention period is configurable, with a default that varies by plan — verify current docs). Common uses: compiled binaries, test reports, coverage files.

---

## B

**branch filter**
A workflow trigger refinement that restricts which branches cause the workflow to fire. Expressed under `branches:` or `branches-ignore:` within an event definition. Supports glob patterns (`main`, `release/**`, `!dependabot/**`).

---

## C

**cache**
A mechanism (`actions/cache`) to save and restore directories between runs, keyed by a string you compute. Caching node_modules, pip wheels, or Gradle caches dramatically reduces build time. The cache is scoped to a branch and falls back to caches from the base branch.

**cache key**
The string used to look up a saved cache. Typically constructed from a hash of a lockfile (`${{ hashFiles('package-lock.json') }}`), so the cache is busted whenever dependencies change. Must be unique enough to prevent cross-contamination between incompatible builds.

**composite action**
An action defined entirely in `action.yml` using `runs.using: composite`, composing multiple `run` or `uses` steps. Unlike a reusable workflow, a composite action runs in the caller's job (same runner) and does not spin up a new execution context. Good for grouping repeated setup steps.

**concurrency group**
A named slot (`concurrency: group: <expr>`) that serializes or cancels runs competing for the same slot. Setting `cancel-in-progress: true` kills any in-flight run when a newer one arrives — useful for preventing stacked deploys to the same environment on rapid pushes.

**context**
A structured object available inside expressions that exposes runtime metadata. Examples: `github`, `env`, `secrets`, `steps`, `jobs`, `runner`, `inputs`. Accessed via `${{ context.property }}` syntax.

**continue-on-error**
A step or job flag (`continue-on-error: true`) that tells the runner to mark the step/job as a warning rather than a failure when it exits non-zero, allowing downstream steps and jobs to proceed. Distinct from `if: always()` — this absorbs the failure signal rather than just bypassing the skip.

**critical path**
The longest chain of sequentially dependent jobs in a workflow DAG. Total wall-clock time cannot be less than the critical-path duration regardless of parallelism. Identifying the critical path guides optimization decisions (sharding, caching, reordering).

---

## D

**default environment variables**
Environment variables GitHub automatically injects into every step, such as `GITHUB_SHA`, `GITHUB_REF`, `GITHUB_REPOSITORY`, `GITHUB_WORKSPACE`, `GITHUB_RUN_ID`, and `RUNNER_OS`. Read-only and always present without any configuration. Full list in GitHub docs.

**deployment environment**
A named target (e.g., `staging`, `production`) configured in the repository settings under Environments. Jobs that reference an environment can be gated by protection rules, gain access to environment-scoped secrets, and produce a deployment record visible in the GitHub UI.

**download-artifact**
The companion action to `upload-artifact`. Used in a later job to retrieve files produced by an earlier job. The two jobs must be in the same workflow run; cross-run sharing requires external storage (a registry, object store, etc.).

---

## E

**environment secret**
A secret scoped to a specific deployment environment rather than the whole repository or organization. Only jobs that reference that environment (via `environment:`) can access its secrets, adding a layer of separation between, say, staging and production credentials.

**ephemeral runner**
A self-hosted runner configured to handle exactly one job and then be discarded. Each job gets a clean VM or container, eliminating state bleed between runs. Strongly recommended for self-hosted setups because it neutralizes many supply-chain and secret-leakage risks.

**event**
The occurrence that triggers a workflow. GitHub defines a large catalog of events: code events (`push`, `pull_request`), scheduled events (`schedule`), manual events (`workflow_dispatch`), and API events (`repository_dispatch`). Declared under the `on:` key.

**expression**
A fragment of GitHub's expression language, written inside `${{ }}`. Used to access contexts, call built-in functions (`contains()`, `startsWith()`, `toJSON()`, `fromJSON()`), and perform boolean/arithmetic logic in `if:` conditions, environment variable assignments, and anywhere a dynamic value is needed.

---

## F

**fail-fast**
A matrix strategy flag (`fail-fast: true`, the default) that cancels all in-progress matrix jobs as soon as any one of them fails. Set to `false` when you want all combinations to run to completion regardless of individual failures — useful when each cell is an independent test environment.

**filter pattern**
A glob string used in branch, tag, or path filters to include or exclude events. Examples: `**` matches everything, `src/**` matches anything under `src/`, `!docs/**` excludes the docs tree. Filters narrow the event surface to reduce unnecessary runs.

---

## G

**GITHUB_ENV**
A special file path injected as an environment variable. A step appends `KEY=VALUE` lines to this file to export environment variables into all subsequent steps of the same job. Replaced the older `::set-env::` workflow command, which was deprecated for security reasons.

**GITHUB_OUTPUT**
A file path used to emit step outputs. A step writes `key=value` lines to `$GITHUB_OUTPUT`; subsequent steps in the same job read them via `${{ steps.<step-id>.outputs.key }}`. Replaced the deprecated `::set-output::` workflow command.

**GITHUB_TOKEN**
An automatically generated short-lived token GitHub injects into every workflow run. It authenticates as the `github-actions[bot]` identity with permissions scoped to the repository. Expires when the run ends. Default permissions are configurable at the repository, organization, or workflow level.

**github context**
The `github` object in expressions — exposes metadata about the triggering event: `github.sha`, `github.ref`, `github.event_name`, `github.actor`, `github.repository`, `github.event` (the full webhook payload), and more.

**GitHub-hosted runner**
A virtual machine (Ubuntu, Windows, or macOS) provisioned and managed entirely by GitHub. Comes pre-installed with a broad software toolchain. Billed per minute; free minutes vary by plan. The machine is discarded after each job — inherently ephemeral. Specify with `runs-on: ubuntu-latest` (or a specific label).

---

## I

**id-token**
The OIDC permission (`permissions: id-token: write`) that allows a workflow job to request a short-lived JSON Web Token from GitHub's OIDC provider. Cloud providers (AWS, GCP, Azure) can be configured to trust this token, enabling keyless authentication without storing long-lived credentials as secrets.

**if conditional**
A property on a step or job that accepts an expression; the step/job runs only when the expression evaluates truthy. Example: `if: github.ref == 'refs/heads/main'`. When placed on a job, `if: failure()` or `if: always()` status-check functions allow conditional execution based on upstream job outcomes.

**include/exclude**
Sub-keys of `matrix.include` and `matrix.exclude` that let you add one-off dimension combinations (`include`) or remove specific cells from the generated matrix (`exclude`) without rewriting the entire axis definitions.

---

## J

**job**
A named unit of work inside a workflow, composed of sequential steps. Jobs run in parallel by default (unless `needs:` creates ordering). Each job gets its own fresh runner environment. Data is not automatically shared between jobs — use artifacts or outputs.

**job DAG**
The directed acyclic graph formed by `needs:` dependencies between jobs. GitHub resolves this graph to determine which jobs can run in parallel and which must wait. Cycles are not allowed and will fail validation.

**job output**
A value a job makes available to downstream jobs via `jobs.<job-id>.outputs.<key>`. The value must first be set as a step output (`GITHUB_OUTPUT`), then mapped through the job's `outputs:` block. Consuming jobs reference it with `${{ needs.<job-id>.outputs.<key> }}`.

---

## L

**least privilege**
The security principle of granting only the permissions a job actually needs. Applied in GitHub Actions by setting `permissions:` at the workflow or job level to restrict the `GITHUB_TOKEN` scope (e.g., `contents: read`, `pull-requests: write`). Over-permissioned tokens are a common attack surface.

---

## M

**marketplace action**
An action published to the GitHub Actions Marketplace — a public directory of community and vendor-provided actions. Discoverable at github.com/marketplace/actions. Quality varies; evaluate trust before use (see *SHA pinning*, *supply-chain security*).

**matrix strategy**
A job-level configuration (`strategy.matrix`) that generates multiple job instances by substituting variable values across one or more axes. Example: `os: [ubuntu-latest, windows-latest]` combined with `node: [18, 20]` produces four parallel jobs. Enables broad compatibility testing without duplicating job definitions.

---

## N

**needs**
A job-level key listing one or more job IDs that must complete successfully before this job starts. Creates an explicit dependency edge in the job DAG. A job with `needs:` also implicitly gains access to the outputs of the listed jobs via the `needs` context.

---

## O

**OIDC (OpenID Connect)**
A token-based protocol GitHub Actions supports to let workflows authenticate to external cloud providers without storing long-lived credentials. The workflow requests a signed JWT from GitHub's OIDC endpoint; the cloud provider validates the token's claims (repository, branch, environment) against a configured trust policy and issues a short-lived cloud credential.

---

## P

**path filter**
A trigger refinement that restricts workflow runs to events where at least one changed file matches a glob pattern. Declared under `paths:` or `paths-ignore:`. For example, `paths: ['src/**', 'package.json']` skips runs that only touch documentation.

**permissions**
A workflow- or job-level block that sets the scopes granted to `GITHUB_TOKEN`. Keys correspond to GitHub API resource areas (`contents`, `issues`, `pull-requests`, `id-token`, etc.); values are `read`, `write`, or `none`. Setting permissions at the job level overrides the workflow-level defaults for that job only.

**protection rule**
A constraint attached to a deployment environment that must be satisfied before a job deploying to that environment can proceed. Current rule types include required reviewers, wait timers, and branch restrictions.

**pull_request**
A workflow trigger that fires on pull request activity (opened, synchronize, reopened, etc. — configurable via `types:`). For PRs from forks, the workflow runs with read-only permissions and no access to secrets, as a security measure. Compare with `pull_request_target`.

**pull_request_target**
A variant of the `pull_request` trigger that runs in the context of the *base* branch rather than the head (PR) branch. It has access to secrets and elevated permissions, making it suitable for tasks like labeling or posting comments — but it is dangerous if it checks out and runs code from the fork without isolation.

**push event**
A trigger that fires when commits are pushed to a matching branch or tag. The most common trigger for CI runs. Combine with `branches:` or `tags:` filters to target specific refs.

---

## R

**required reviewer**
A person or team listed in a deployment environment's protection rules. When a job targets that environment, GitHub pauses the run and sends a review request. The job resumes only after an approved reviewer clicks "Approve and deploy" (or is bypassed, if configured).

**restore-keys**
A fallback list in `actions/cache` that GitHub tries in order when the primary `key` produces no hit. Each entry is a key prefix; GitHub uses the most recently created cache that starts with that prefix. Enables graceful partial cache hits when the exact key is new (e.g., after a lockfile change).

**reusable workflow**
A `.github/workflows/*.yml` file that exposes itself as callable via `on: workflow_call`. Other workflows invoke it with `uses: org/repo/.github/workflows/file.yml@ref`. It runs as its own job (on its own runner) and supports `inputs` and `outputs`, making it the right tool for sharing multi-job pipelines across repositories.

**runner**
The machine or container that executes a job's steps. Receives jobs from GitHub's queue, executes them in order, and reports results back. Can be GitHub-hosted or self-hosted.

**runs-on**
The job-level key that selects which runner executes the job. Accepts a label string (`ubuntu-latest`, `windows-2022`, `self-hosted`) or a list of labels that a self-hosted runner must match. Determines the OS, pre-installed tools, and billing model.

---

## S

**schedule (cron)**
A trigger (`on: schedule: - cron: '...'`) that fires the workflow on a cron-style schedule expressed in UTC. Uses standard five-field cron syntax (`minute hour day-of-month month day-of-week`). Scheduled runs always target the default branch. Note: GitHub may delay or skip runs during high-load periods — verify current SLA in docs.

**secret**
An encrypted value stored in GitHub (repository, environment, or organization scope) and injected into workflow steps as an environment variable. Secret values are masked in logs. Secrets are not accessible to workflows triggered from forked pull requests (except via `pull_request_target` with explicit configuration).

**secret masking**
GitHub's automatic redaction of known secret values from workflow log output. Any string that matches a registered secret is replaced with `***`. Not foolproof — secrets split across lines or encoded differently may not be masked — which is why avoiding printing secrets to logs is still best practice.

**self-hosted runner**
A machine (physical, VM, or container) that you register with GitHub and manage yourself. Useful for specialized hardware, private network access, custom software, or cost control on high-volume workloads. Carries additional security responsibility: use ephemeral runners and network isolation to reduce risk.

**setup action**
An action (conventionally named `actions/setup-*`) that installs a language runtime or tool on the runner and adds it to `PATH`. Examples: `actions/setup-node`, `actions/setup-python`, `actions/setup-java`. Typically the first step in a job that needs a specific toolchain version.

**SHA pinning**
The practice of referencing an action at a full commit SHA (`uses: actions/checkout@a81bbbf8...`) rather than a mutable tag (`@v4`) or branch (`@main`). Prevents a compromised or changed tag from silently altering what code runs in your pipeline. Considered a supply-chain security best practice for third-party actions.

**sharding**
Splitting a large test suite across multiple parallel jobs so total wall-clock time is reduced. Typically implemented with a matrix where each job receives a shard index and total-shards count, then runs only its slice. The critical-path job duration shrinks roughly proportionally to the number of shards.

**step**
A single task within a job, executed sequentially. A step is either a shell command (`run:`) or an action invocation (`uses:`). Steps share the same runner filesystem and environment within a job; outputs flow forward via `GITHUB_OUTPUT` or `GITHUB_ENV`.

**step output**
A key-value pair a step publishes by writing `key=value` to the file at `$GITHUB_OUTPUT`. Available to later steps in the same job as `${{ steps.<id>.outputs.key }}`, and can be promoted to a job output for cross-job consumption.

**steps context**
The `steps` object in expressions, scoped to the current job. Contains the `outputs`, `result` (success/failure/skipped/cancelled), and `conclusion` of previously completed steps. Referenced as `${{ steps.<step-id>.outputs.<key> }}` or `${{ steps.<step-id>.result }}`.

**supply-chain security**
The practice of protecting the integrity of third-party code introduced into a pipeline (actions, dependencies, base images). In GitHub Actions this includes SHA pinning, reviewing action permissions, using Dependabot for action version updates, and preferring well-maintained or GitHub-official actions.

---

## T

**trigger**
The configuration under `on:` that specifies which events cause a workflow to run. A workflow can listen on multiple triggers simultaneously. Each trigger can carry filters (branches, paths, types, schedules) to narrow exactly when it fires.

---

## U

**upload-artifact**
An action (`actions/upload-artifact`) that packages a file or directory and stores it on GitHub's artifact storage for the duration of the run (and beyond, per the configured retention policy). Enables passing build outputs to downstream jobs or making them available for download after the run completes.

---

## W

**wait timer**
A deployment environment protection rule that introduces a mandatory delay (specified in minutes) before a waiting deployment job is allowed to proceed, even if no reviewer approval is required. Provides a window to abort an unintended deployment.

**workflow**
The top-level automation unit in GitHub Actions, defined as a YAML file under `.github/workflows/`. A workflow consists of one or more jobs, triggered by one or more events. Multiple workflows can coexist in a repository and run independently.

**workflow_call**
The event that makes a workflow reusable. A workflow with `on: workflow_call` can be invoked by other workflows using `uses:`. It declares typed `inputs` (string, boolean, number, choice) and `secrets` (inherited or declared), and can expose `outputs` back to the caller.

**workflow_dispatch**
A manual trigger that adds a "Run workflow" button to the GitHub Actions UI and exposes an API endpoint. Accepts typed `inputs` (string, boolean, choice, environment) so operators can parameterize runs without editing files. Useful for release workflows or on-demand operations.

---

*Verify specific limits, quotas, pricing, and exact syntax against the [GitHub Actions documentation](https://docs.github.com/en/actions) — details change with platform updates.*
