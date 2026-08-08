Github Actions. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/high-level-lesson.md)
5. [Anatomy Of A Workflow](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L01-anatomy-of-a-workflow.md)
6. [Triggers And Events](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L02-triggers-and-events.md)
7. [Runners Environments And Context](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L03-runners-environments-and-context.md)
8. [Dependencies Conditions And Job Graph](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L04-dependencies-conditions-and-job-graph.md)
9. [Matrix Caching And Artifacts](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L05-matrix-caching-and-artifacts.md)
10. [Secrets Permissions And The Github Token](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L06-secrets-permissions-and-the-github-token.md)
11. [Reusable Workflows And Composite Actions](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L07-reusable-workflows-and-composite-actions.md)
12. [Oidc Environments And Approvals](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L08-oidc-environments-and-approvals.md)
13. [Supply Chain Hardening](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L09-supply-chain-hardening.md)
14. [Architecting Fast Pipelines At Scale](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/lessons/L10-architecting-fast-pipelines-at-scale.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/github-actions/dictionary.md)


Part 1. Index.

GitHub Actions, CI/CD.
From "I copied a workflow" to "I design secure, fast CI/CD pipelines and reusable actions."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: anatomy of a workflow
L02: triggers and events
L03: runners environments and context
L04: dependencies conditions and job graph
L05: matrix caching and artifacts
L06: secrets permissions and the github token
L07: reusable workflows and composite actions
L08: oidc environments and approvals
L09: supply chain hardening
L10: architecting fast pipelines at scale


Part 2. Rubric.

GitHub Actions, CI/CD: Self Assessment Rubric (1, 10).

Rate yourself honestly. Each level represents a concrete capability threshold, not just familiarity with the vocabulary. If you can do the thing described, you're at that level. If you've heard of it but couldn't execute it without heavy reference, you're probably one level below.
Note on specifics: Limits, pricing, runner image contents, and feature availability change frequently. This rubric intentionally avoids precise numbers (cache size caps, artifact retention days, concurrency limits, etc.). When a capability depends on a specific threshold, verify the current GitHub Actions documentation before relying on it.


Part 3. Concepts.

GitHub Actions, CI/CD: The CONCEPTS Ladder.

GitHub Actions is GitHub's built in automation platform. A workflow is a YAML file checked into your repository that tells GitHub: when to run, where to run, and what to do. The platform handles scheduling, runner provisioning, logging, and integration with the rest of GitHub, you just write declarative YAML and push. This ladder takes you from reading your first workflow file all the way to designing fast, secure pipelines at organization scale.
Beginner Anatomy of a Workflow: Jobs, Steps, and the YAML That Runs Them.

Cluster: The directory; the workflow file as a YAML document; the three level hierarchy of workflow becomes job becomes step; the difference between a step that runs a shell command (run) and a step that calls a prepackaged unit (uses); jobs default to running in parallel on separate machines; reading the Actions tab to see a run, its jobs, and per step logs.

Every workflow lives in and is a single YAML file. Inside it, you declare one or more jobs; inside each job, you declare one or more steps. A run step executes a shell command directly on the runner; a uses step hands off to a pre built action (like ) that encapsulates its own logic. Because jobs run on separate, freshly provisioned machines by default, they start in parallel and share nothing, understanding this is the foundation for everything that follows.

Jobs fan out to separate machines; steps within a job run in order on the same one.

Handle: Write a hand authored workflow from an empty file (no template) that has two jobs, one that prints a greeting with a run step and one that checks out the repo with, push it, and narrate from the Actions tab logs exactly which step did what and that the two jobs ran on different machines.
Beginner Triggers and Events: Making Workflows Fire at the Right Time.

Cluster: The key and common events (push, pull request, workflow dispatch, schedule/cron); filtering by branches, tags, and paths; the difference between pull request and pull request target and why it matters; manual runs with inputs; the github context object carrying event payload (event name, ref, sha, actor); scheduled runs and their qualitative reliability caveats.

The key at the top of your workflow file controls what causes it to run. You can filter push to specific branches or paths so a deploy workflow only fires when main changes. workflow dispatch lets you trigger a run manually from the Actions tab and optionally accept typed inputs. pull request runs in the context of the fork with read only tokens, pull request target runs in the context of the base repo and carries write access, which is why mixing them carelessly is dangerous. Scheduled runs use cron syntax but are not guaranteed to fire at an exact second; treat them as approximate.

Handle: Build one workflow that fires on three triggers, push to main, any pull request, and a manual workflow dispatch with a string input, and have an early step print github.event name, github.ref, and the dispatch input so you can prove from the logs which trigger fired and what context it carried.
Novice The Runner Model: Where Steps Execute and How Data Flows Between Them.

Cluster: GitHub hosted runners and labels (Linux/Windows/macOS images); the ephemeral fresh VM per job guarantee; the workspace and preinstalled tooling; environment variables and the key at workflow/job/step scope; passing data forward via GITHUB OUTPUT and step outputs; GITHUB ENV for cross step env; default environment variables; the role of actions  to pin a toolchain.

When a job runs, GitHub provisions a fresh virtual machine matched to your label, clones nothing by default, and tears the VM down when the job ends. Steps inside a job share that same machine and the same working directory, so files written by one step are visible to the next. To pass a computed value forward, a step writes to the file path stored in $GITHUB OUTPUT; subsequent steps reference it via. For environment variables that should be readable by all remaining steps, write to $GITHUB ENV instead. or actions let you pin an exact toolchain version so your build doesn't silently pick up whatever the image happens to include.

Handle: Create a single job where step A computes a value and writes it to GITHUB OUTPUT, step B reads that output via the steps context and also reads a variable you exported through GITHUB ENV, and a action pins a specific language version, proving from the logs that data flowed between steps on the same fresh runner.
Novice Orchestrating Jobs: needs, Conditionals, and the Build Graph.

Cluster: Sequencing jobs with needs to form a DAG; sharing job level outputs across jobs; the conditional with expressions and functions (success, failure, always, cancelled); status check functions and short circuiting; concurrency groups to cancel superseded runs; vs; understanding that needs creates ordering while parallelism is the default.

makes a job wait for another to finish successfully before starting, chaining these creates a directed acyclic graph (DAG) of dependencies. A job can expose outputs (declared under and populated from step outputs), and downstream jobs consume them via. The key on a job or step lets you gate execution: is the implicit default, but you can also run cleanup steps with or handle failures explicitly. Concurrency groups let you declare that only one run of a given key should proceed at a time, automatically cancelling the in progress run when a new one arrives, invaluable for preventing stacked deploys on the same branch.

needs orders the DAG; gates whether the next node runs at all.

Handle: Build a three job pipeline  where deploy runs only if test succeeded AND the ref is main, build exposes a job output that deploy consumes, and a concurrency group cancels any in progress run when a new commit lands on the same branch, then prove each gate by triggering passing and failing scenarios.
Intermediate Matrix Builds, Caching, and Artifacts: Breadth and Speed.

Cluster: Matrix strategy to fan a job across versions/OSes; include/exclude to shape the matrix and / tuning; dependency caching with (key, restore keys, and what makes a good cache key); the distinction between caching (speed optimization, may miss) and artifacts (durable build outputs you intend to keep); uploading/downloading artifacts between jobs; cache scope and eviction behavior at a qualitative level.

A matrix strategy lets you declare a set of variables and GitHub will spin up one job instance per combination, test your library against Node 18, 20, and 22 on both Ubuntu and Windows with a few lines of YAML. exclude removes specific combinations that don't make sense; include adds extra combinations or injects additional variables into specific cells. saves your dependency folder between runs keyed on a hash of your lockfile, a cache hit skips the download step entirely. Artifacts are different: they're files you explicitly upload (a compiled binary, a test report) that persist beyond the job and can be downloaded by other jobs or inspected manually. Caches may be evicted; artifacts have a configured retention period.

Handle: Build a matrix job that tests across multiple language versions and at least two OSes with one excluded combination, add a dependency cache keyed on the lockfile hash with a sensible fallback, then upload a build artifact in one job and download it in a dependent job, proving cache hits on a second run and the artifact handoff across jobs.
Intermediate Secrets, the GITHUB TOKEN, and Least Privilege Permissions.

Cluster: Repository, organization, and environment secrets and how they're injected; the automatic GITHUB TOKEN and its default scope; the key to scope the token down per workflow or job; why secrets are masked in logs and the ways they can still leak; secrets not being available to workflows triggered from forks by default; the principle of granting only the scopes a job actually needs.

Every workflow run automatically receives a GITHUB TOKEN that GitHub mints for the duration of the run. By default this token has broad read (and often write) access to the repository, more than most jobs need. The key lets you declare exactly which scopes a workflow or individual job requires, and GitHub will downscope the token accordingly; everything not listed defaults to none. User defined secrets are injected as environment variables and masked in logs, but they can still leak if you print them indirectly or interpolate them into places that get echoed. Workflows triggered by pull requests from forks receive a read only token and no secrets by default, this is intentional and important to understand before you reach for pull request target.

Handle: Take a workflow that implicitly relies on a broadly scoped token, add an explicit block that grants only (plus exactly what a real step needs, e.g. ), store a credential as a secret and consume it without it appearing in logs, then show the run still succeeds, demonstrating least privilege in practice.
Advanced DRY Pipelines: Reusable Workflows and Composite Actions.

Cluster: Reusable workflows called via workflow call with typed inputs, outputs, and secrets (including ); composite actions that bundle multiple steps behind a single uses; the difference between the two (a called workflow spawns jobs; a composite action runs inline as steps); the action metadata file (action.yml) with inputs/outputs/runs; versioning and publishing your own action; choosing the right abstraction for shared logic.

When the same build and lint sequence appears in five workflows, you have two tools for eliminating the duplication. A composite action lives in an action.yml file (in its own repo or a subdirectory of yours), declares inputs and outputs, and lists steps under, callers consume it with a line and it executes inline within their job. A reusable workflow is itself a workflow file that exposes a workflow call trigger; callers invoke it with and it spawns its own jobs on separate runners. The key distinction: composite actions are steps inside a job (same runner, same environment); reusable workflows are jobs (separate runners, full job isolation). Reach for a composite action when you need inline step reuse; reach for a reusable workflow when you need a whole job pipeline that callers shouldn't have to reconstruct.

Handle: Extract a repeated build and lint sequence into both a composite action (action.yml with inputs/outputs, consumed inline by a job) and a reusable workflow (workflow call with declared inputs and secrets), then have a caller workflow invoke each, and write a short note on when you'd reach for one versus the other.
Advanced Keyless Deploys: OIDC, Environments, and Approval Gates.

Cluster: OpenID Connect to exchange a short lived signed token for cloud credentials, eliminating long lived secrets; configuring trust on the cloud side scoped to repo/branch/environment claims; deployment environments with protection rules (required reviewers, wait timers, branch restrictions); environment scoped secrets; deployment gates and manual approvals; how permission and OIDC fit together.

Storing a long lived cloud API key as a GitHub secret is a liability, if it leaks, it works until you rotate it. OIDC solves this: GitHub can mint a short lived signed JWT that identifies the workflow run by repo, branch, and environment; your cloud provider (AWS, GCP, Azure) can be configured to trust this JWT and exchange it for temporary credentials scoped to exactly what you need. The workflow only needs permission and a step that performs the exchange. Deployment environments add another layer: you define an environment (e.g., production), attach protection rules (required reviewers, branch restrictions), and scope secrets to that environment, a deploy job that references the environment will pause for approval before it can proceed and before any environment secrets are exposed.

No long lived key ever sits in the repo, and nothing proceeds until a human approves.

Handle: Configure a protected production environment with a required reviewer, wire a deploy job to that environment, and replace a stored cloud secret with an OIDC token exchange ( plus a cloud side trust policy scoped to the environment), then trigger a deploy and show it pausing for approval before assuming cloud credentials with no long lived key stored anywhere.
Expert Hardening the Supply Chain: Pinning, Injection, and Self Hosted Runners.

Cluster: Third party actions as executable supply chain risk; pinning actions to a full commit SHA rather than a mutable tag; the script injection class of bug from interpolating untrusted input into run blocks and the env indirection fix; pull request target and write token pitfalls on fork PRs; least privilege defaults at the org level; self hosted runner risks (persistent state, untrusted code from public forks) and isolation/ephemerality strategies; auditing and restricting which actions an org allows.

pins to a tag, and tags are mutable, a compromised maintainer can push malicious code to that tag and your workflow will execute it on next run. Pinning to a full commit SHA  makes the reference immutable. Script injection is subtler: if you write and an attacker names their PR, you've handed them code execution on your runner. The fix is to pass untrusted values through environment variables ( then ) so the shell never parses them as code. Self hosted runners persist state between runs unless you actively ephemeralize them, and on public repos any fork PR can trigger workflows that run on your infrastructure, combining these is a serious exposure.

Same untrusted input, but only one path lets the shell interpret it as commands.

Handle: Audit a workflow for three vulnerability classes, a tag pinned third party action (repin to a full SHA), an untrusted input interpolated directly into a run step (refactor to pass it through env), and an over broad permissions/pull request target combination, fix all three, and write up why a self hosted runner would change your threat model.
Master The Architect: Designing Fast, Observable Pipelines at Org Scale.

Cluster: Diagnosing pipeline latency (critical path, cold caches, redundant work) and optimizing it (job parallelization, granular caching, path filtered and change aware runs, splitting/sharding test suites); self hosted and larger runner fleets with autoscaling and ephemerality for cost and speed; org wide standardization via reusable workflow libraries and required workflows; observability, run analytics, flaky test handling, and cost attribution; codifying security policy (allowed actions, default permissions) across an org; knowing the platform's qualitative limits and when to verify current docs.

At scale the questions shift from "does this work?" to "does this scale, cost the right amount, and stay secure as the org grows?" You start by measuring: which job is on the critical path, which caches are missing, which test suites are slow and could be sharded. Path filters ( in on.push) prevent every workflow from running on every commit. A reusable workflow library, a dedicated repo of shared workflows, lets teams consume standardized CI patterns without reimplementing them, and GitHub's required workflows feature lets you enforce that certain checks run on every repo in the org. Observability means tracking run durations over time, flagging flaky tests (jobs that fail intermittently), and attributing minutes consumed to teams or products. Security policy is enforced at the org level: default token permissions, an allowlist of approved external actions, and mandatory code review for changes to workflow files. Verify current GitHub docs for specific limits around minutes, storage, concurrency, and runner sizes, these change and your training data may be behind.

Handle: Take a slow, sprawling pipeline and produce an architect's plan: measure the critical path, cut it via parallelization/sharding/caching/path filters, standardize shared logic into an org reusable workflow library with enforced least privilege defaults, and define how you'd monitor duration, flakiness, and cost, then implement the highest leverage cuts and show before/after run times.


Part 4. High Level Lesson.

GitHub Actions, CI/CD: The Complete Ladder.

GitHub Actions is GitHub's built in automation platform. A workflow is a YAML file checked into your repository that tells GitHub: when to run, where to run, and what to do. GitHub handles scheduling, runner provisioning, logging, and integration with the rest of the platform, you write declarative YAML and push. By the end of this lesson you will be able to read and hand author workflows, wire triggers precisely, understand exactly how data flows between steps and jobs, build fast pipelines with matrices/caching/artifacts, handle credentials safely, eliminate duplication with reusable workflows and composite actions, deploy without long lived keys via OIDC, harden a pipeline against real attack classes, and, at the top, architect fast, observable pipelines across an entire organization.

The ten levels build strictly on each other: 1, 2 give you the skeleton and the ignition system; 3, 4 give you the runner model and orchestration; 5, 6 give you breadth/speed and security fundamentals; 7, 8 give you DRY abstractions and keyless deploys; 9, 10 harden the pipeline and scale it. Nothing here is invented, it's a synthesis of the ladder's concepts, rubric, and lesson bodies. Where the source material hedges on numbers (limits, quotas, retention days), that hedge is preserved: verify current GitHub docs.

How to use this lesson.

Read it top to bottom once for the full arc, then treat each level as a reference you return to. Since this is read aloud and discussed by voice, ask to pause and go deeper on any level's "Teaching" section, or ask for a live example of any YAML pattern. Each level ends with a "Prove it", the hands on artifact that would demonstrate real mastery, useful as a discussion anchor.

The 10 Level Map.

Level 1, Anatomy of a Workflow: Jobs, Steps, and the YAML That Runs Them.

Capability: Read an existing YAML file and explain what it does; recognize workflow becomes job becomes step; distinguish from; know jobs run in parallel by default on separate machines; navigate the Actions tab.

Concepts in this cluster: the directory as the activation mechanism; the workflow file as a YAML document; the three level hierarchy; run vs uses steps; jobs default to parallel on separate machines; reading the Actions tab (run becomes job becomes step logs).

Teaching.

GitHub Actions is convention driven: drop a / file at exactly and GitHub auto registers it, no dashboard activation step. A repo can have many independent workflow files (ci.yml, deploy.yml, release.yml).

Every workflow has, at minimum: a (shows in the Actions tab, always set it or GitHub uses the ugly file path), an block (triggers, the subject of Level 2), and a map. keys are job identifiers you choose; jobs run in parallel by default, each spun up on a separate freshly provisioned VM with nothing shared between them, no filesystem, no environment variables, no state. This is the single fact everything else in the ladder builds on.

Every job needs (e.g., ), there is no default, and omitting it fails validation before the workflow even starts. Inside a job, is an ordered YAML list executing top to bottom on the same machine; if one step fails, later steps are skipped by default (unless you use conditionals from Level 4).

A step is either, a shell command executed directly on the runner (bash by default on Linux/macOS, PowerShell on Windows; multi line via the block scalar). Each line runs in the same step's shell session but each step is its own fresh subprocess, critically, in step 1 does not survive into step 2 (that's Level 3's problem to solve)., invokes a prepackaged, versioned action in form, e.g. Actions are external code; always pin a version ref. Common ones: (clones the repo, must run before any step reading repo files), /.

The hierarchy, summarized: workflow (the file, has name+triggers) becomes job (one machine, ordered steps) becomes step (run or uses). Everything from matrices to OIDC deploys is a refinement of this skeleton, never a replacement.

Reading the Actions tab: a workflow run shows job boxes with checkmarks; click a job to see its ordered steps (GitHub auto inserts "Set up job" and "Complete job" bookends); click a step to expand its timestamped log. Debug by reading from the bottom of a failing step's log upward.

Common pitfalls: wrong directory name (must be exactly, dot included); YAML indentation errors (whitespace sensitive, a linter or the GitHub Actions VS Code extension catches these); forgetting; assuming shell state persists between steps; omitting on a line; assuming two jobs run in a specific order (they're parallel unless you add, Level 4); forgetting must precede any step that reads repo files.

Prove it: Hand author (no template) a workflow with two jobs, one prints a greeting via run, one checks out the repo via, push it, and narrate from the Actions tab logs which step did what, proving the two jobs ran on different machines (different hostnames in the logs).

Level 2, Triggers and Events: Making Workflows Fire at the Right Time.

Capability: Write blocks using push, pull request, workflow dispatch, schedule; filter by branch/tag/path; understand why pull request target carries write permissions that pull request does not; add dispatch inputs; read the github context.

Concepts in this cluster: the key and common events; branch/tag/path filtering; pull request vs pull request target; manual dispatch with typed inputs; the github context object; scheduled runs and their reliability caveats.

Teaching.

can be a single event string, a list, or (most commonly in real projects) a map of event names to filter configs. When an event happens in GitHub, it's routed asynchronously to matching workflows, the push itself doesn't block waiting for the workflow.

Filters narrow when an event fires your workflow, and they combine as AND, not OR:
Branch filters (branches/, mutually exclusive with each other), glob patterns like main.
Tag filters (tags/), the standard release pipeline gate.
Path filters (paths/), fire only if a changed file matches, essential in monorepos so a docs only push doesn't rerun the whole suite. If you combine branches and paths, both must match, a push to main touching only README.md won't fire a workflow filtered to.

workflow dispatch adds a manual "Run workflow" button plus an API endpoint, with typed inputs (string, boolean, choice, number) accessed via or the more modern inputs context. The workflow file containing the trigger must exist on the branch you're dispatching from.

schedule uses five field UTC cron syntax and always evaluates against the default branch. Two honest reliability caveats: GitHub may delay scheduled runs under load (don't rely on exact timing), and GitHub disables scheduled workflows on inactive repositories (you get a warning email first).

pull request vs pull request target is the load bearing security distinction of this level. pull request runs in the context of the PR's head branch (the contributor's code) with a read only token and no secrets, the safe default. pull request target runs in the context of the base branch with a full write scope token and secret access, designed for tasks like posting PR comments. The danger: if a pull request target workflow checks out and executes the fork's code, you've handed an untrusted contributor full secret access. Default to pull request; treat pull request target as "here be dragons" until you specifically need write access and understand the risk (this returns in full force at Level 9).

The github context exposes github.event name, github.ref (full ref like or ), github.sha, github.actor, github.repository, and github.event (the full webhook payload, structure differs per event type). Printing these at the start of any nontrivial workflow is the cheapest debugging investment you can make. dumps the whole payload for inspection.

Events also have activity types (e.g. pull request defaults to opened, synchronize, reopened) narrowable via.

Common pitfalls: unfiltered firing on every branch (noise + wasted minutes); scheduled workflow silently never firing because the file isn't merged to the default branch; reaching for pull request target out of habit when pull request was meant; assuming branches+paths is OR logic (it's AND); dispatch input showing blank because the workflow file isn't present on the selected branch; assuming schedules fire at the exact second.

Prove it: Build one workflow firing on three triggers, push to main, any pull request, manual workflow dispatch with a string input, with an early step printing github.event name, github.ref, and the dispatch input, proving from logs which trigger fired and what context it carried.

Level 3, The Runner Model: Where Steps Execute and How Data Flows Between Them.

Capability: Choose the right OS; know the workspace is fresh per job; set at workflow/job/step scope; pass outputs forward via GITHUB OUTPUT; share variables via GITHUB ENV; identify default env vars; pin a toolchain with actions.

Concepts in this cluster: GitHub hosted runners and labels; the ephemeral fresh VM per job guarantee; workspace and preinstalled tooling; at three scopes; GITHUB OUTPUT and step outputs; GITHUB ENV for cross step env; default environment variables; actions.

Teaching.

Think of a runner as a temp worker for one afternoon: shows up to a blank desk, does exactly the task sheet, leaves, and the desk is wiped before the next temp arrives. GitHub provisions a fresh VM per job, clones nothing by default (until runs), executes steps in order, then discards the whole machine. No memory between jobs; no shared filesystem across jobs unless you explicitly move data via artifacts (Level 5) or job outputs (Level 4).

Choosing an OS: // are rolling labels, GitHub updates which specific image they resolve to over time, so for stability sensitive work pin a versioned label  rather than latest, and check current docs since these change. Linux is fastest/cheapest/most preinstalled; reach for Windows/macOS only when the project genuinely needs that OS.

Preinstalled tooling vs. pinning: runner images ship with a broad toolchain (multiple Node/Python/Java versions, Docker, git), documented per image in. But which version node resolves to drifts with image updates, this is exactly why actions (, ) exist: they download the requested version, add it to PATH, and set ecosystem env vars, decoupling your pinned version from whatever the image defaults to. Always place steps before any step that needs the toolchain, steps execute strictly in order.

Environment variable scope, three levels, narrower wins: workflow level (all jobs), job level (that job's steps), step level (just that step). A step level var shadows job level, which shadows workflow level.

Default environment variables GitHub injects automatically into every step (read only, no config needed): GITHUB REPOSITORY, GITHUB SHA, GITHUB REF, GITHUB ACTOR, GITHUB WORKSPACE (the checkout path), RUNNER OS, plus GITHUB OUTPUT and GITHUB ENV (the two mechanisms below).

Why plain export fails across steps: each step's block is a fresh subprocess; exports die when that subprocess exits. This is the single most common runner model mistake for people coming from shell scripting.

GITHUB OUTPUT, an env var pointing to a temp file. A step (which must have an ) writes lines to it (, no spaces around ); later steps in the same job read it via. Multi line values use a heredoc delimiter. This replaced the deprecated workflow command syntax.

GITHUB ENV, same file mechanism, but the key value pairs become plain shell env vars ($FOO, no expression syntax) for every subsequent step in the job, not the same step that wrote them. Replaced the deprecated.

Use GITHUB OUTPUT for discrete named values (especially ones destined to become job outputs for cross job use); use GITHUB ENV for ambient values many later steps implicitly read as plain env vars.

Common pitfalls: missing on the writing step (silently empty output, no error); using export instead of GITHUB ENV; using the deprecated / syntax; assuming is version stable; trying to pass data between jobs via GITHUB OUTPUT alone (it's job scoped, cross job needs the block, Level 4); spaces around in the output file corrupting the key/value; running after the steps that need it.

Prove it: One job where step A computes a value and writes it to GITHUB OUTPUT, step B reads that via the steps context and also reads a variable exported through GITHUB ENV, and a action pins a language version, proving data flowed between steps on the same fresh runner.

Level 4, Orchestrating Jobs: needs, Conditionals, and the Build Graph.

Capability: Chain jobs with into a dependency graph; thread outputs between jobs; write expressions with status functions; set up concurrency groups; tune /.

Concepts in this cluster: sequencing jobs with needs to form a DAG; sharing job level outputs; with success/failure/always/cancelled; status check short circuiting; concurrency groups; vs; needs creates ordering while parallelism stays the default elsewhere.

Teaching.

Without, every job races in parallel, fine for independent work, wrong for a real pipeline where build feeds test feeds deploy. (a job name, or for multiple) makes a job wait for its parents to complete successfully; if a parent fails, the dependent job is skipped entirely (no runner allocated, no minutes charged, shown as "skipped" with a grey icon). The resulting graph is a DAG; GitHub rejects workflows that would create a cycle.

Important nuance: needs only enforces ordering/wait semantics, it does not move files. And needs only exposes direct parents in the needs context, if deploy only lists but wants build's outputs too, it must list even though test already transitively depends on build.

Job outputs, the chain is always three links: a step writes to $GITHUB OUTPUT (with an ) becomes the job's block maps to a named job output becomes the downstream job reads. Job outputs are strings only; serialize structured data with toJSON/fromJSON, or use an artifact (Level 5) for large payloads.

expressions gate whether a job or step runs at all, Actions' own small expression language (, optional inside ) with operators (, ), string functions (contains, startsWith, format), and context access (github.ref, ).

Status functions are the crucial subtlety:
success, all upstream jobs succeeded. This is the implicit default wrapped around any that doesn't name a status function, so is secretly.
failure, at least one upstream job failed or was cancelled.
always, runs regardless of upstream outcome; required for cleanup/notification jobs, or they silently skip on any failure.
cancelled, the run was explicitly cancelled.

gives the precise per job outcome (success/failure/cancelled/skipped) for finer grained logic than the blanket status functions.

absorbs a step's failure so the job still succeeds, distinct from, which just bypasses the skip; use sparingly, only for genuinely optional diagnostics.

Concurrency groups act as a named mutex:

kills the in flight run for the same group when a new one arrives (right for CI/PRs, you want the latest commit, old runs are waste); false (default) queues the new run behind the existing one (right for deploys, you want serial, ordered execution, not a half cancelled deploy leaving infrastructure inconsistent).

Common pitfalls: forgetting defaults to success (cleanup/notify jobs silently never run on failure, must add always explicitly); missing on the output writing step (silently empty downstream); on a deploy job (race conditions, no rollback logic); passing non string job outputs without toJSON/fromJSON; listing only the transitive dependency in when you also need to read the deeper parent's outputs; confusing (per job check) with success (aggregate check).

Prove it: A three job pipeline (build becomes test becomes deploy) where deploy runs only if test succeeded AND ref is main, build exposes a job output deploy consumes, and a concurrency group cancels in progress runs on new commits, proven by triggering both passing and failing scenarios.

Level 5, Matrix Builds, Caching, and Artifacts: Breadth and Speed.

Capability: Fan a job across versions/OSes with a matrix; tune it with include/exclude/; cache dependencies with a good key and; distinguish caching from artifacts; upload/download artifacts across jobs.

Concepts in this cluster: matrix strategy, include/exclude, / tuning; dependency caching mechanics and what makes a good cache key; caching vs. artifacts distinction; uploading/downloading artifacts between jobs; cache scope/eviction at a qualitative level.

Teaching.

Three genuinely different concerns get conflated by intermediate practitioners if you're not careful: breadth (does it work everywhere?), speed (can repeat runs skip redundant work?), and deliberate output (what do I actually want to keep?). A matrix solves breadth, a cache solves speed, an artifact solves deliberate output. None substitutes for another.

Matrix strategy: strategy.matrix doesn't run your job once, it runs it N times in parallel, once per combination, each on its own fresh runner:

Six jobs (3 no 2). Values are available as etc., used to parameterize, setup actions, anything. exclude removes specific unwanted combinations from the cartesian product; include adds extra one off combinations beyond it. (the default) cancels remaining matrix jobs the instant one fails, good for fast PR feedback, bad while debugging cross platform issues (set to see every combination's actual result). caps concurrent matrix jobs to avoid queuing behind your own concurrency limit.

Caching mechanics  operate in two phases. Restore (start of run): look for an exact key match; if none, walk in order doing a prefix match, restoring the most recent match found (even if stale), this is a deliberate graceful degradation, not a bug. Save (end of run): only fires if the primary key was a miss; a hit means the cache was already fresh, so nothing is re saved.

A good cache key balances two properties in tension: specific enough to avoid restoring wrong branch/wrong dependency content, stable enough to actually hit next run. The canonical pattern:

runner.os scopes by platform (a macOS cache is useless on Windows, especially for node modules with native binaries), the tool name namespaces your caches, and hashFiles fingerprints the lockfile so the key changes exactly when dependencies change. provides the fallback prefix (e.g. ) so a lockfile change still gets a partial hit, you download only the delta, not everything from scratch.

Artifacts (/) are a deliberate handoff, not a speedup. Upload takes a name+path, stores it in GitHub's artifact storage scoped to the current run; it survives the job's end and is retrievable by later jobs (via for ordering guarantees) or humans, for a configurable retention period (check current docs for the default).

The distinction crystallized: cache is a speed optimization that may miss (degraded but functional run); artifact is a deliberate output whose absence should fail the job that needs it. Ask "would I be sad if this vanished tomorrow?", if yes, artifact; if no, cache. Never upload node modules as an artifact to skip downstream, that's coupling jobs to install state and burning storage quota for something a cache already does better.

Common pitfalls: caching the wrong path (cache the tool's own cache dir, not your project's install target, which has OS specific native binaries); a cache key too broad ( alone shares across branches/OSes/dependency sets, restoring stale state); a cache key too specific (including github.sha means every commit is a cold start, the SHA belongs in artifact names, not cache keys); treating an artifact as a cache or vice versa; hiding cross platform only bugs; forgetting before a download artifact step (confusing "artifact not found" errors); hardcoding a build job language version that the test matrix showed was actually problematic.

Prove it: A matrix job testing across multiple language versions and ≥2 OSes with one excluded combination, a dependency cache keyed on lockfile hash with sensible, and an artifact uploaded in one job and downloaded in a dependent job, proving a cache hit on the second run and the artifact handoff across jobs.

Level 6, Secrets, the GITHUB TOKEN, and Least Privilege Permissions.

Capability: Store and inject repo/org/environment secrets; understand GITHUB TOKEN's default scope; narrow it with; know why secrets can still leak; know fork PRs don't get secrets by default; grant only what a job actually needs.

Concepts in this cluster: repository/org/environment secrets and injection; the automatic GITHUB TOKEN and default scope; to scope the token per workflow/job; secret masking and its limits; the fork firewall; least privilege.

Teaching.

Picture a building where every contractor defaults to a master key card, convenient, and exactly the wrong default once you think about blast radius. GITHUB TOKEN is GitHub's version of that master card: minted automatically per job, short lived (expires when the job ends), authenticating as. Its permissions come from two places: the repo/org default setting ("read and write" vs. "read only", configurable in Settings becomes Actions), and your workflow's block, which overrides that default per workflow or per job.

The map sets named scopes (contents, packages, issues, statuses, deployments, checks, and others, verify the current full list) to read/write/none. Critically: specifying any scope sets every unmentioned scope to none, so is a safe, self documenting baseline, not an incomplete one. / are blanket shorthands. The recommended pattern is a restrictive workflow level baseline  with job level overrides only on the jobs that genuinely need more:

Secrets exist at three scopes: repository secrets (all workflows in that repo), organization secrets (scoped to all/selected/policy matched repos, good for shared credentials), and environment secrets (attached to a named environment like production, available only to jobs that declare, this becomes central at Level 8). Reference any secret via; GitHub masks its value in logs, but masking is a last resort safety net, not permission to print it, never interpolate a secret directly into a command string; pass it through instead so it stays out of the logged command and only touches the (unlogged) environment.

The fork firewall: a pull request trigger fired from a forked repo gets a read only token and zero secrets, regardless of your block, full stop. This is deliberate: a malicious contributor could otherwise add to exfiltrate credentials. This is why open source CI splits concerns: pull request handles build/test (no secrets needed, safe for forks), and any privileged action (posting comments, deploying) needs a separate, carefully scoped mechanism, the subject of Level 9's pull request target deep dive.

Common pitfalls: omitting entirely and silently inheriting write all; printing a secret via echo inside (masking is not a license, any log shipper or artifact capturing raw output is a leak vector); storing secrets in plaintext in the repo ( committed "just for testing"); expecting secrets in fork triggered PR runs; elevating the whole workflow's permissions instead of just the one job that needs it; using GITHUB TOKEN to push a commit and being confused when it doesn't trigger downstream workflows (deliberate loop prevention, use a PAT or GitHub App token if you need that); rotating a secret mid run (in flight jobs keep the old, now invalid value, expected); confusing GITHUB TOKEN (repo scoped only) with a PAT (needed for cross repo operations).

Prove it: Take a workflow implicitly relying on a broad token, add plus exactly what one real step needs (e.g. ), store a credential as a secret and consume it without it appearing in logs, and show the run still succeeds.

Level 7, DRY Pipelines: Reusable Workflows and Composite Actions.

Capability: Call reusable workflows via workflow call with typed inputs/outputs/secrets; write composite actions bundling steps behind one; explain the key difference; version and publish your own; choose the right abstraction.

Concepts in this cluster: reusable workflows via workflow call (incl. ); composite actions bundling steps; the called workflow spawns jobs vs. composite runs inline as steps distinction; action.yml schema; versioning/publishing.

Teaching.

Duplicated build and lint YAML across five repos rots the same way five construction crews reinventing framing technique rots, a fix in one place doesn't propagate, and eighteen months later nobody remembers why repo three does it differently. GitHub Actions gives two "procedure card" mechanisms, and getting their difference right is the whole lesson.

Composite actions live in action.yml (repo root, or a subdirectory if bundling several), with a defined schema: inputs (always string typed, accessed inside as, a distinct context from workflow dispatch's github.event.inputs), outputs (each pointing to ), and. Two footguns unique to composite actions: every step must declare an explicit (no inheritance from the runner defaults the way a normal workflow gets one), and composite actions cannot read the secrets context directly, a secret must be passed in as an input by the caller.

The load bearing fact: a composite action's steps run inline, in the caller's job, on the caller's runner, same filesystem, same environment, same GITHUB TOKEN. No new runner, no job boundary. It's reusable steps.

Reusable workflows are ordinary files that add as a trigger, with typed inputs (string/boolean/number, stricter typing than composite action inputs), a block (secrets must be explicitly declared and passed by the caller, unless the caller uses to blanket pass everything, convenient but reduces auditability, since you can no longer tell from the file which secrets it actually consumes), and referencing job outputs. Callers invoke with at the job level (not step level). Crucially: the called workflow spawns its own separate job(s) on their own runner(s), a real job boundary, billed as separate job minutes, appearing as its own node in the run graph.

The mental shortcut: composite action = reusable steps (same runner, inherits secrets automatically, strings only); reusable workflow = reusable jobs (separate runner, secrets must be explicit or inherited wholesale, typed inputs, can itself contain multiple jobs). Reach for a composite action for inline step reuse; reach for a reusable workflow when callers shouldn't have to reconstruct a whole job pipeline (or need different runners for different parts, e.g. lint on Ubuntu, build on macOS, impossible inside one composite action, trivial as separate jobs in a reusable workflow).

Versioning: both are referenced by ref (tag/branch/SHA). Convention: a moving major version tag  for non breaking updates, a new major tag for breaking changes, same pattern as marketplace actions. always gets the latest, convenient but risky (a bad merge breaks every caller immediately). For internal org wide sharing, many teams pin to a SHA for security (foreshadowing Level 9).

Common pitfalls: forgetting in a composite action's step (hard error); trying directly inside action.yml (silently empty, must come in as an input); confusing workflow call boolean typed inputs with their stringified form inside a shell block (, not bash native boolean); expecting a reusable workflow's $GITHUB ENV/step summary to be visible in the calling job (it's a separate runner, nothing crosses the job boundary except declared, via the three layer chain: step becomes $GITHUB OUTPUT becomes job becomes workflow becomes caller's ); using for shared actions in production; nesting reusable workflow calls too deeply (GitHub enforces a max depth, verify current docs; composite actions don't count against it); 's audit trail blind spot.

Prove it: Extract a repeated build and lint sequence into both a composite action (action.yml with inputs/outputs) and a reusable workflow (workflow call with declared inputs and secrets), have a caller invoke each, and write a short note on when you'd reach for one versus the other.

Level 8, Keyless Deploys: OIDC, Environments, and Approval Gates.

Capability: Exchange a short lived OIDC token for cloud credentials; configure cloud side trust scoped to repo/branch/environment claims; define protected deployment environments; scope secrets per environment; understand approval gates.

Concepts in this cluster: OIDC to eliminate long lived secrets; cloud side trust configuration on repo/branch/environment claims; deployment environments with protection rules (required reviewers, wait timers, branch restrictions); environment scoped secrets; approval gates; + OIDC together.

Teaching.

A long lived cloud API key stored as a GitHub secret is a liability: if it leaks, it works until manually rotated, with no record of who used it or when. OIDC replaces the "master key" with a "photo ID checked against a trusted authority": GitHub mints a short lived, signed JWT identifying the exact run (repo, branch, environment); the cloud provider, pre configured to trust GitHub's OIDC issuer, validates the JWT's claims against a trust policy and, if they match, issues a temporary, narrowly scoped credential. No stored secret, no rotation burden, and a leaked JWT is worthless because it has already (or will shortly) expire and future JWTs only go to the real runner in the real context.

The mechanics: a job with can call GitHub's OIDC endpoint (via ACTIONS ID TOKEN REQUEST URL/ TOKEN); cloud provider actions like or do this on your behalf. The JWT carries claims: iss (GitHub's OIDC issuer URL), sub (the primary scoping handle, formatted differently depending on trigger, e.g. when the job targets an environment, vs. for a plain branch push), repository, ref, environment, job workflow ref, and aud (cloud specific audience). The cloud side (an AWS IAM OIDC provider + role trust policy, a GCP Workload Identity Pool/Provider, an Azure federated credential on an App Registration) is configured once, outside GitHub, to check these claims, most importantly, requiring sub to exactly match your repo+environment, so a job that doesn't target that environment gets a flat 403 even with the same permission.

must be granted explicitly (default is no ability to request a token at all), following the least privilege pattern from Level 6, usually alongside for the checkout most deploy jobs need.

GitHub Environments (Settings becomes Environments) add the human half of "keyless + gated." A named environment (e.g. production) can carry: required reviewers (one or more people/teams who must click Approve before the job proceeds, note GitHub disallows the triggering user from being the sole approver of their own deploy), a wait timer (mandatory delay even after approval, giving an abort window), deployment branch rules (only main may deploy here), and environment secrets (available only to jobs declaring, and only after the gate passes). A job with pauses in a waiting state, notifies reviewers, and records the eventual approval in a permanent, person attributed deployment history.

Putting it together: OIDC eliminates the stored secret; the environment gate ensures deliberate human intent before the (temporary, scoped) credential is even requested. Neither alone is the modern baseline, together they are.

Common pitfalls: forgetting on the specific deploy job (declaring anywhere drops every unlisted scope to none); trust policy sub mismatch (debug by decoding the JWT, remove the debug step before merging, since it prints the raw token); environment name case/spelling mismatch between the workflow YAML, GitHub settings, and the cloud trust policy's sub condition; expecting a solo triggering user to also be the sole approver (GitHub blocks self approval); environment secrets appearing empty because the job doesn't actually declare (transitively depending via isn't enough); artifact download failures because the deploy job is missing; storing a role ARN or Workload Identity Provider name as a secret instead of a variable (they're identifiers, not credentials, hiding them in costs debuggability for zero security gain); reaching for pull request target to make OIDC work on fork PRs without understanding the resulting risk (better pattern: merge to main first, then deploy).

Prove it: Configure a protected production environment with a required reviewer, wire a deploy job to it, replace a stored cloud secret with an OIDC exchange ( + cloud side trust scoped to the environment), then trigger a deploy and show it pausing for approval before assuming cloud credentials, no long lived key stored anywhere.

Level 9, Hardening the Supply Chain: Pinning, Injection, and Self Hosted Runners.

Capability: Pin third party actions to a full commit SHA; recognize and fix script injection via env indirection; explain pull request target write token pitfalls on fork PRs; articulate self hosted runner risks and mitigations; audit/restrict org level action allowlists.

Concepts in this cluster: third party actions as supply chain risk; SHA pinning vs. mutable tags; the script injection bug class and the env indirection fix; pull request target write token pitfalls; least privilege org defaults; self hosted runner risks (persistent state, untrusted fork code) and ephemerality/isolation strategies; auditing/restricting allowed actions.

Teaching.

Your CI pipeline is a factory with write access to your code and your credentials, treat every line as an outside contractor walking in the door, and every interpolated into a block as a stranger speaking commands directly into a microphone wired to the machinery.

Why tags are not pins: a Git tag is a mutable ref, the action owner (or anyone who compromises their repo) can force move v2 to point at entirely different code, and your next run silently executes it. A full 40 character commit SHA  is immutable, that exact tree is cryptographically fixed; GitHub's own hardening guidance recommends this for any third party action. Keep the human readable version as a trailing comment  so you know what to consider upgrading to, and use Dependabot's ecosystem to automate keeping the SHA and comment in sync (drift between them, where the comment lies about what's actually pinned, is its own pitfall).

How script injection works: Actions evaluates expressions before the shell ever sees the block, splicing the literal result into the command string. with a PR titled renders as a real shell command that executes the attacker's curl with your job's full token and secret access, this is not hypothetical; it's a documented real world attack pattern against open source projects. The fix is indirection: never interpolate directly into; assign it to an variable and let the shell read that variable as data:

Now semicolons, backticks, and in the title are inert string data, not code. Apply this discipline to any untrusted source: PR titles, issue bodies, branch names, commit messages, and note this reasoning also applies inside actions' own inputs, if that action's internals pass a "command"/"script"/"args" input straight to a shell without sanitizing (audit the action's source at its pinned SHA if in doubt).

The pull request target trap, in full: it exists so workflows can perform privileged actions (posting a comment, updating a status) triggered by a fork PR, since plain pull request from a fork gets a read only token with no secrets and literally cannot do those things. But pull request target runs your workflow file with a write scoped token and secrets in the context of the base repo, the danger word is "target." If that workflow also checks out and executes the fork's code ( followed by ), you've handed a stranger your write token, because their package.json scripts now run with full privilege. This attack class has a name in the security community: "pwn requests." The safe pattern splits concerns into two workflows: an unprivileged one triggered by pull request does all code execution (read only token, safe even for malicious forks), and a separate privileged one triggered by workflow run (fires after the first completes) does only the privileged action, never checking out or running fork code, just reading the first workflow's conclusion.

Self hosted runners change the threat model entirely. GitHub hosted runners are ephemeral VMs, a compromised step's blast radius dies with that job's VM. Self hosted runners are machines you operate, and unless configured otherwise they are persistent: a compromised step can plant a backdoor, cron job, or file that survives into future jobs, including jobs from other repos or teams if the runner is shared, enabling lateral movement. If the runner process itself has broad OS privileges, a compromise may escalate to the host, not just the workspace. This is especially dangerous for public repositories, where any contributor's fork PR could (depending on config) trigger a workflow on your own infrastructure. Mitigations: ephemeral runners (destroyed after exactly one job, via actions runner controller on Kubernetes, or cloud instance templates), isolation (containers/VMs on the runner host, never the bare host OS), separate fleets (never share a pool between public repo/untrusted PR jobs and private/sensitive deploy jobs), and least privilege runner identity (minimal OS permissions on the runner process itself).

Org level policy complements per workflow discipline: an allowed actions policy (allow all / local actions only / an explicit allowlist by owner/repo/SHA) enforced org wide means a workflow trying to use an unapproved action fails at queue time, before any code runs, pairing an allowlist with SHA pinning is the strongest combined posture.

Common pitfalls: pinning the action itself but not auditing its transitive dependencies (an action's internals may call out to further mutable actions or download arbitrary binaries, read the source at the pinned SHA, be skeptical of dependency heavy actions); using indirection correctly but then echo ing that variable anyway (indirection prevents injection at template evaluation time, it doesn't make logging the value safe); assuming pull request's read only token is the whole security story (check your repo's fork secret settings and any ambient credentials sitting in a self hosted runner's environment); SHA comment drift (fix: automate with Dependabot); fixing injection in but missing the same pattern inside a action's inputs; pull request target "just for a label" scope creeping over time as steps accrete (comment prominently why it's there and what it must never do; add a CI check scanning for the dangerous combination); over trusting GitHub hosted VM isolation as air gapped (it's hardened, not literally air gapped, for extremely sensitive workloads like release signing, consider dedicated ephemeral self hosted runners with full isolation).

Prove it: Audit a workflow for three vulnerability classes, a tag pinned third party action (repin to a full SHA), an untrusted input interpolated directly into (refactor through ), and an over broad permissions/pull request target combination (fix all three), and write up why a self hosted runner would change your threat model.

Level 10, The Architect: Designing Fast, Observable Pipelines at Org Scale.

Capability: Diagnose pipeline latency via critical path/redundant work; optimize via parallelization, granular caching, path filtered/change aware runs, test sharding; operate self hosted/larger runner fleets with autoscaling and ephemerality; standardize via reusable workflow libraries and required workflows; instrument observability; codify org security policy; know the platform's qualitative limits.

Concepts in this cluster: diagnosing pipeline latency (critical path, cold caches, redundant work) and optimizing it; self hosted/larger runner fleets with autoscaling and ephemerality; org wide standardization via reusable workflow libraries and required workflows; observability (run analytics, flaky test handling, cost attribution); codifying security policy across an org; knowing platform limits well enough to know when to verify current docs.

Teaching.

At org scale the question shifts from "does this work?" to "does this scale, cost the right amount, and stay secure as the org grows?" The central mental model, and the one fact everything else in this level serves: a pipeline is a directed graph, and total wall clock time equals the duration of its longest path (the critical path), not the sum of every job's duration. Speeding up a job that isn't on the critical path saves nothing. Every technique below is just a way to shorten or eliminate a node or edge on that path.

Where time actually goes, in four canonical buckets, each with its own remedy: queue time (runner unavailable, remedy: more runners or a larger tier); cold setup (no cache hit, remedy: a properly layered cache key, Level 5); serial work that could be parallel (a 25 minute test suite on one runner, remedy: sharding); redundant work (linting the whole repo when two files changed, remedy: path filtering, both trigger level from Level 2 and finer grained in workflow change detection like, which lets a single workflow skip entire subsystems untouched by a given PR via ).

Sharding: split a test suite across N parallel matrix cells, each running only its slice ( in Jest, /, knapsack pro for RSpec). A 25 minute serial suite becomes roughly a 7 minute run across four shards. The matrix strategy (Level 5) is the delivery mechanism; the judgment call is shard count, too few leaves time on the table, too many means per shard checkout/install/teardown overhead swamps the actual test time. Rule of thumb: optimal shard count ≈.

Self hosted runners and autoscaling at scale: GitHub hosted runners start from a clean standardized image every time (great for correctness, mediocre if your setup itself takes minutes). Self hosted options: persistent (fast startup, but accumulates state, avoid for anything security sensitive), ephemeral (created per job, destroyed after, equivalent safety to hosted, but needs an autoscaler like actions runner controller on Kubernetes or a cloud native scaler), or GitHub's own larger hosted runners (more CPU/RAM, useful when the bottleneck is raw compute rather than setup cost). Ephemerality is non negotiable for any self hosted runner touching untrusted code (this is the Level 9 threat model, now applied as a scaling decision), autoscaling policy typically scales up past a queue depth threshold and scales down past an idle timeout.

Org wide standardization extends Level 7's reusable workflows into policy: a dedicated repo (e.g. ) holds shared workflow call triggered files (, ) that encode both the org's security posture (pinned SHAs, permissions blocks) and its performance optimizations (shared cache key conventions, standard artifact names), teams call them with, and the library team owns and versions them like a public API (major version tags, not, for anything consumers depend on). Required workflows (an org level GitHub setting) let a security team mandate that a specific workflow runs on every repo in the org, unconditionally, policy as code that no individual repo can opt out of.

Security policy at org scale builds directly on Levels 6 and 9: an allowed actions policy org wide (only GitHub authored, or an explicit allowlist); the default GITHUB TOKEN permission set org wide to read only, forcing every workflow to explicitly escalate rather than fail open to write; and fork PR controls (write access / secrets for fork PRs) locked at the org level rather than left to individual repo settings. Verify current docs for the exact settings UI, since this evolves.

Observability is the instrument that tells you whether any of this worked. Three things to track: duration (GitHub's REST API exposes per job/per step timing for every run, export to a time series store, chart p50/p95 per workflow, and trace regressions as step function jumps back to the job that caused them); flakiness (a test failing non deterministically poisons trust in every run it touches, track pass/fail by test name over time, and quarantine anything crossing a flake threshold rather than letting "just retry CI" become normalized, since that silently triples your real pipeline cost); cost attribution (GitHub bills by runner minute, or infrastructure cost for self hosted, tag runs by team/service/workflow type so you can find the 20% of workflows consuming 80% of the minutes).

A pipeline budget, an explicit maximum acceptable CI duration, alerted on when breached, is the forcing function that keeps all of the above from being a one time exercise; without one, pipelines drift upward indefinitely as features accrete, and nobody notices a 10 minute pipeline has become 35 minutes until someone finally complains.

Common pitfalls: optimizing a job that isn't on the critical path (always draw the critical path first, every optimization effort should target it); a cache key so specific (e.g. including github.sha) that hit rate is effectively zero; sharding past the benefit point (overhead per shard exceeds the time saved); a reusable workflow library that breaks all consumers simultaneously because it wasn't versioned with tags; persistent self hosted runners accumulating cross job state (require ephemerality for anything touching untrusted code, and prefer it everywhere for operational simplicity); flaky tests treated as ambient noise rather than quarantined and tracked; a required workflow set up once and never revisited (a security scan checking a two year stale CVE database is worse than no scan, because it creates false confidence); no explicit pipeline budget, so duration drifts upward unnoticed; measuring total runner minutes without attribution, making cost cutting unfocused; assuming a shared self hosted fleet is fine for fork PRs "because it's faster" (fork PR jobs must never run on runners with access to org secrets or internal network resources, a hard rule, not a guideline).

Prove it: Take a slow, sprawling pipeline and produce an architect's plan, measure the critical path, cut it via parallelization/sharding/caching/path filters, standardize shared logic into an org reusable workflow library with enforced least privilege defaults, define how you'd monitor duration/flakiness/cost, then implement the highest leverage cuts and show before/after run times.

Glossary.

action, The smallest reusable unit in Actions, callable from a step. Three kinds: JavaScript, Docker container, composite.

action.yml, The manifest every action needs at its repo root: name, description, inputs, outputs, and the runs entrypoint.

approval gate, A deployment environment's required reviewer pause; the job cannot proceed until approved in the UI.

artifact, A file/directory a job uploads to persist beyond the job's lifetime, for cross job or human retrieval, with a configurable retention period.

branch filter, / under an event, restricting which branches trigger it. Glob capable.

cache / cache key / cache hit / cache miss, saves/restores a directory keyed by a string (typically a lockfile hash). A hit means an exact key match (nothing re saved); a miss falls through to or restores nothing (and saves fresh at run end).

composite action, An action using, executing its steps inline in the caller's job/runner, no new execution context.

concurrency group, A named mutex  that cancels  or queues competing runs.

context, A structured runtime object in expressions: github, env, secrets, steps, jobs, runner, inputs, needs.

continue on error, A step/job flag marking a failure as a non fatal warning so downstream work still proceeds.

critical path, The longest chain of sequentially dependent jobs; total wall clock time cannot be shorter than this chain regardless of parallelism elsewhere.

default environment variables, Read only vars GitHub injects automatically: GITHUB SHA, GITHUB REF, GITHUB REPOSITORY, GITHUB WORKSPACE, GITHUB RUN ID, RUNNER OS, etc.

deployment environment, A named target (staging, production) in repo settings; jobs targeting it can be gated by protection rules and gain access to its scoped secrets.

download artifact / upload artifact, The retrieval/storage actions for a named artifact within one workflow run.

environment secret, A secret scoped to a specific environment, accessible only to jobs declaring.

ephemeral runner, A self hosted runner that handles exactly one job and is then discarded, eliminating state bleed between jobs.

event / event payload, The occurrence (push, pull request, schedule, workflow dispatch, repository dispatch, etc.) that fires a workflow, and the JSON object describing it in full.

expression, A fragment of Actions' expression language inside, accessing contexts and functions (contains, startsWith, toJSON, fromJSON).

fail fast, A matrix flag (default true) that cancels remaining matrix jobs the moment one fails.

filter pattern, A glob string in branch/tag/path filters.

GITHUB ENV, A file path env var; a step appends to inject env vars into all subsequent steps of the same job.

GITHUB OUTPUT, A file path env var; a step writes to expose named step outputs to later steps in the same job.

GITHUB TOKEN, The auto minted, short lived token authenticating as, scoped per repo, expiring at job end.

github context, Exposes github.sha, github.ref, github.event name, github.actor, github.repository, github.event, etc.

GitHub hosted runner, A GitHub provisioned, ephemeral VM (//), discarded after each job.

id token, The OIDC permission  allowing a job to request a short lived JWT that cloud providers can trust for keyless credential exchange.

if conditional, A step/job property gating execution on a boolean expression; status functions (success, failure, always, cancelled) control behavior relative to upstream outcome.

include/exclude, Matrix sub keys adding one off combinations or removing specific cells from the generated grid.

job / job DAG / job output, A named unit of steps on its own runner; the dependency graph formed by; a value a job exposes to downstream jobs via, sourced from a step output.

least privilege, Granting only the permissions a job actually needs, via the block.

marketplace action, A published action discoverable on the GitHub Marketplace; trust must be evaluated (see SHA pinning).

matrix strategy, strategy.matrix generating one job instance per combination of declared variable values.

needs, The job level key naming direct dependency jobs, forming ordering plus context access to their outputs/results.

OIDC (OpenID Connect), The protocol letting a workflow authenticate to a cloud provider via a signed, short lived JWT instead of a stored credential.

path filter, / restricting a run to events touching matching file paths.

permissions, The workflow/job level block scoping GITHUB TOKEN's capabilities; specifying any scope defaults all others to none.

protection rule, A constraint on a deployment environment (required reviewers, wait timers, branch restrictions) gating jobs that target it.

pull request / pull request target, The safe fork PR trigger (read only token, no secrets) vs. the base repo context trigger (write token, secrets), dangerous if combined with checking out fork code.

push event, Fires on commits to a matching branch/tag; the most common CI trigger.

required reviewer, A person/team on an environment's protection rules who must approve before a targeting job proceeds.

restore keys, A fallback prefix match list for when the primary key misses.

reusable workflow, A file exposing, invoked via at the job level, running as its own separate job(s).

runner / runs on, The machine executing a job's steps; the job level key selecting which runner label/image to use.

schedule (cron), A syntax trigger evaluated in UTC against the default branch, subject to best effort delay and inactivity auto disable.

secret / secret masking, An encrypted value injected as an env var, masked  in logs as a last resort safety net; not available to fork triggered PRs by default.

self hosted runner, A machine you register and manage yourself; carries persistent state and untrusted code risk unless made ephemeral and isolated.

setup action, family installing and pinning a specific language runtime/tool version onto PATH.

SHA pinning, Referencing an action at a full immutable commit SHA rather than a mutable tag or branch.

sharding, Splitting a test suite across parallel jobs by index/total count to cut wall clock time roughly proportionally.

step / step output / steps context, A single run/uses task in a job; a named value a step publishes via GITHUB OUTPUT; the expression accessible object holding steps' outputs/results in the current job.

supply chain security, Protecting the integrity of third party code entering the pipeline: SHA pinning, permission review, Dependabot, preferring well audited actions.

trigger, The configuration specifying which events (with filters) cause a workflow to run.

wait timer, A mandatory delay on a protected environment before a waiting deployment job may proceed, even after approval.

workflow / workflow call / workflow dispatch, The top level automation unit; the trigger making a workflow callable by other workflows; the manual on demand trigger with typed inputs.

As the source material repeatedly notes: specific numeric limits (cache size caps, artifact retention days, concurrency limits, nesting depth, minutes/pricing) change with GitHub's platform updates. Treat any numbers mentioned above as illustrative and verify against current GitHub Actions documentation before relying on them.


Part 5. Anatomy Of A Workflow.

Anatomy of a Workflow: Jobs, Steps, and the YAML That Runs Them.
The skeleton of CI/CD: A workflow is a YAML file in, a hierarchy of jobs containing steps, where jobs run in parallel on separate machines and steps run in order on the same one.

Tier: Beginner Lesson handle: Write a hand authored workflow from an empty file that has two jobs, one that prints a greeting with a run step and one that checks out the repo with, push it, and narrate from the Actions tab logs exactly which step did what and that the two jobs ran on different machines.

Intuition.

Imagine you run a bakery and you need to prepare for the morning rush. You have two teams working simultaneously in different rooms: the bread team starts kneading dough, proofing, and baking in sequence. The pastry team starts measuring ingredients, rolling croissants, and glazing, also in sequence, but in their own room at the same time.

No bread baker moves to the next step until the previous one finishes. No pastry chef waits for bread to be done. Both teams work in parallel, each in a clean kitchen that starts empty every morning.

That is a GitHub Actions workflow.
The bakery is your GitHub repository.
Each team is a job.
Each step in a team's morning checklist is a step.
The fact that each kitchen starts clean every morning is the ephemeral runner, a fresh virtual machine that boots up, does its work, and is thrown away.
The YAML file sitting in is the laminated instruction card pinned to the wall of each kitchen.

The key insight to burn in right now: jobs run in parallel on separate machines; steps run in order on the same machine. Everything else in GitHub Actions is a detail layered on top of that truth.

What's actually happening.

The file system location.

GitHub Actions is convention driven. When you push a file that lives at exactly (or ) into a repository, GitHub recognizes it as a workflow definition and registers it automatically. There is no dashboard to "register" a workflow, no CLI command to activate it. The presence of the file in that path is the activation.

You can have as many workflow files as you want. A repo with separate ci.yml, deploy.yml, and release.yml is common and encouraged. Each file is an independent workflow.

The YAML document structure.

A workflow file is a YAML document with a specific top level shape. Every valid workflow has at minimum:
A (optional but strongly recommended, it appears in the Actions tab).
An block, the triggers that tell GitHub when to run this workflow. (Triggers are the subject of L02; here you will use the simplest possible trigger to get something running.)
A block, a map of job identifiers to job definitions.

That is a complete, valid, working workflow. Let's dissect every line.

This string appears in the GitHub Actions tab as the workflow's display name. If you omit it, GitHub uses the file path as the name, which is ugly. Always set it.

This tells GitHub: "run this workflow whenever someone pushes to any branch." The value is a list of event names. push is the most immediate trigger to see something happen, every time you, the workflow fires. You will learn to filter and tune triggers in L02.

is a YAML map. The keys  are job identifiers, arbitrary strings you choose, used internally to reference jobs. They must be unique within the workflow, start with a letter or underscore, and contain only alphanumerics, hyphens, and underscores. They appear in the Actions UI as the job name unless you add a separate key inside the job.

Jobs run in parallel by default. When this workflow triggers, GitHub will spin up two separate virtual machines at roughly the same time, one for and one for. They do not share a filesystem, environment variables, or any state.

Jobs sit side by side on separate machines; steps inside a job stack top to bottom on the same machine.

Every job must declare which type of machine (called a runner) it needs. is a GitHub hosted runner running the most recent stable Ubuntu LTS that GitHub supports. Other common values are and. The runner is a fresh VM that starts clean, executes all of a job's steps in order, then is terminated and discarded. Nothing persists between runs.

You will go much deeper on runners in L03. For now, just know that is the right default for most tasks and that every job declares its runner independently (you could have one job on Ubuntu and another on Windows in the same workflow).

is an ordered list (note the YAML list syntax). Steps execute in sequence, top to bottom, on the same runner machine. If step 2 fails, steps 3 and beyond are skipped by default.

Each step is a map that can contain several keys. The two most important are and either or.

is a display label that appears in the Actions tab logs. It is optional but you should always set it, unlabeled steps show their command or action ID instead, which is harder to scan.

The run step.

A run step executes a shell command directly on the runner. The default shell on Ubuntu runners is bash. On Windows runners it is PowerShell. You can override this with a key.

The value of is a string. For multi line scripts, use the YAML block scalar:

Every line executes in a new shell subprocess within the same step, but the working directory is inherited from the runner's default (the repo root, once you've checked out the code). More on the subtleties of shell state in L03.

run steps are how you invoke any command line tool: compilers, test runners, linters, build scripts, package managers. If you can type it in a terminal, you can put it in a run step.

The uses step.

A uses step calls a reusable action, a prepackaged, versioned unit of work. Instead of writing a dozen shell commands to clone the repo, configure git credentials, handle submodules, and set the working directory, you call and it does all of that correctly and reliably.

The value of is an action reference in the format. Here:
actions is the GitHub organization that maintains official first party actions.
checkout is the repository name for that action.
v4 is the ref, in this case a semver tag, which maps to a specific commit.

You will find actions on the GitHub Marketplace. Common ones you will use constantly:

The part is critical. Actions are external code that runs in your pipeline. You must pin to a specific version. resolves to the latest v4.x.x release from that action's maintainer. (In L09 you will learn to pin even more tightly to a commit SHA for supply chain security, but is fine for learning.)

The three level hierarchy, summarized.

Workflow becomes orchestrates everything, has a name and triggers.
Job becomes runs on one machine, has steps that run in order.
Step becomes either a run command or a uses action reference.

That's the whole skeleton. Everything you will learn in subsequent lessons, matrices, caching, secrets, reusable workflows, OIDC deploys, is a refinement or extension of this structure.

The workflow (copy this).

Here is the exact procedure to hand author your first workflow from scratch and observe it run. Do not use a template from GitHub's UI, the point is to build the file yourself so you know every line.

Prerequisites: A GitHub repository you can push to. It can be empty. A local clone of that repo.

Step 1: Create the directory.

In your local repo, create the directory. The leading dot matters, this is a hidden directory in the repo root.

Step 2: Create the workflow file.

Create a new file at. Open it in your editor. Do not copy from GitHub's template picker, start from an empty buffer.

Step 3: Add the workflow name and trigger.

Save. At this point the file is invalid YAML (missing ), but it documents your intent.

Step 4: Add the first job.

The $HOSTNAME environment variable is set by the Linux kernel to the machine's hostname. On GitHub hosted runners, this will be something like, a generated name for the ephemeral VM. You will use this later to confirm the two jobs ran on different machines.

Step 5: Add the second job.

The inspect job does two things: first it uses to clone the repository onto the runner, then it runs a shell command to print the hostname and list the files. Note that the would fail (or show an empty directory) if didn't run first, the steps are ordered and depend on each other.

Step 6: Commit and push.

Step 7: Watch it run.

Open your repository on GitHub. Click the Actions tab. You should see a new workflow run appear, named "Hello Workflow", triggered by your push. Click on it.

Produce the artifact.

Here is the complete file to have at after completing the procedure above:

What to observe in the Actions tab:

Once the run completes, do the following narration exercise, look at each item and understand what it represents before moving on.
The workflow run summary page. You see two job boxes: greet and inspect. Both have a green checkmark (assuming success). Notice they likely show nearly identical start times, this is the parallelism. They were both launched at almost the same moment.
Click into the greet job. You see a list of steps. There is always a "Set up job" step that GitHub inserts automatically, this is the runner bootstrapping itself (downloading tools, configuring the environment). Then you see your step: "Print a greeting". Click it to expand the log.

The log line will look something like:

Note the hostname. Write it down.
Go back and click into the inspect job. You see three steps: "Set up job", "Check out the repository", and "List the repo contents". (There will also be a "Complete job" step GitHub appends automatically.)

Click "Check out the repository". Notice that this step has its own log output, prints what it's doing: fetching the repo, checking out the ref, and so on. This is the action's own logging, not yours.

Click "List the repo contents". You will see two things: the hostname (different from the greet job's hostname, a different machine) and a directory listing of your repository files.
The key observation: The hostnames in greet and inspect are different. Two separate virtual machines were provisioned, used, and will be thrown away. This is the foundational truth, jobs are isolated.
Observe the log structure. Every step log is prefixed with a timestamp. Logs flow top to bottom in time. If a step fails, the failure message appears at the bottom of that step's log, not mixed into other steps. This is how you debug: click the failing job, click the failing step, read from the bottom up to find the error.

Pitfalls.
Wrong directory name.

Mistake: Putting the file in (singular) or (no dot).

Fix: The path must be exactly. The dot is part of the directory name. GitHub only scans that exact path.
YAML indentation errors.

Mistake: Mixing tabs and spaces, or misaligning keys. YAML is whitespace sensitive. A single wrong indent makes the file unparseable.

Fix: Use a consistent 2 space indent. Install a YAML linter or the GitHub Actions VS Code extension, which highlights errors as you type. When GitHub rejects your workflow, the error usually says "Invalid workflow file" with a line number, go to that line and check your indentation.
Forgetting.

Mistake: Defining a job without.

Fix: Every job requires a declaration. There is no default. If you omit it, the workflow will fail validation before even starting. Use unless you have a specific reason for another OS.
Expecting shell state to persist between steps.

Mistake: Setting an environment variable with in step 1 and expecting $FOO to exist in step 2.

Fix: This trips up almost everyone coming from shell scripting. Each run step is its own shell process. The export from step 1 is lost when that process exits. To pass data between steps, you use GITHUB OUTPUT, which is the subject of L03. For now, if you need to use a value in multiple steps, define it inline each time, or put all the related commands in a single multi line run step using.

Each run step gets a brand new shell, nothing exported in one survives into the next.
Omitting on a action.

Mistake: Writing without a version ref.

Fix: Always pin to a version. Without a version ref, GitHub will reject the step. More importantly, pinning protects you from unexpected breaking changes when an action maintainer pushes a new version.
Assuming jobs run in order.

Mistake: Writing two jobs and assuming the second one will start after the first finishes, then wondering why they step on each other.

Fix: Jobs are parallel by default. If you need sequential execution, build before deploy, you must declare a dependency using. That is covered in L04. For this lesson, embrace the parallelism; just don't write code that assumes a specific ordering between jobs.
The workflow file is named but GitHub shows it as (or vice versa).

Fix: Both and extensions are valid. GitHub supports both. Pick one and be consistent. is more common in the Actions ecosystem.
shows an empty ish directory when you expected repo files.

Mistake: Forgetting that must run before any step that reads the repo contents.

Fix: Always put as the first step in any job that needs repo contents. The runner starts with a clean, nearly empty workspace. Checkout populates it.

Whether finds anything depends entirely on step order, checkout has to come first.

Terms used.

Workflow
A YAML file in that defines an automated process. A repository can have many workflows. Each workflow has a name, one or more triggers, and one or more jobs.

Trigger
The event or events that cause a workflow to run. Defined with the key. Examples: push, pull request, schedule. Covered in depth in L02.

Job
A named unit of work within a workflow, defined as a key under. Jobs run in parallel by default, each on their own runner (virtual machine). Jobs contain an ordered list of steps.

Step
A single action within a job. Steps run sequentially, top to bottom, on the same runner. A step is either a run step (shell command) or a uses step (reusable action).

run step
A step that executes a shell command or script directly on the runner. Uses as the key. Defaults to bash on Linux/macOS, PowerShell on Windows.

uses step
A step that calls a prepackaged, versioned action. Uses as the key. The value is, e.g.

Runner
The virtual machine that executes a job's steps. GitHub provides hosted runners (, ). Each runner is ephemeral, it starts clean, runs one job, then is discarded. Nothing persists between jobs or between runs.

Action
A reusable, versioned package of CI/CD logic that can be called from any workflow using a step. Actions live in GitHub repositories. GitHub maintains a set of official first party actions under the organization.

The official action for cloning your repository onto the runner's workspace. Must be run before any step that reads repo files. Nearly every job in real world workflows starts with this step.

Workflow run
A specific execution of a workflow, triggered by an event. Visible in the Actions tab. Contains one or more job runs.

Actions tab
The section of a GitHub repository's UI (the "Actions" menu item) where workflow runs are listed and their logs can be inspected.

The filesystem path within a repository where GitHub looks for workflow files. Files in this directory with a or extension are automatically treated as workflow definitions.

A required key in every job definition that declares which type of runner the job should execute on. Example.

map
The top level YAML map that contains all job definitions in a workflow. Keys are job identifiers (arbitrary strings); values are job definition objects.

Ephemeral
Temporary and discarded after use. GitHub hosted runners are ephemeral: they start fresh for every job and are terminated and thrown away when the job finishes. No data persists.

Step log
The output captured from a step's execution, visible by clicking on a step in the Actions tab. Includes stdout and stderr from the shell command or action. Prefixed with timestamps.

Going deeper.

You now have the skeleton. Every later lesson adds to or constrains this structure, it never replaces it.

What to read next:
GitHub's official "Understanding GitHub Actions" page. Skim it to confirm your mental model matches the documentation's vocabulary.
The Actions tab in any popular open source repository. Find the directory and read a real workflow file. You should now be able to parse its three level structure even if some keys are unfamiliar.
The GitHub Marketplace for Actions. Browse for an action in a domain you care about (Node.js, Python, Docker, AWS). Read its README, you'll see the syntax and a block (for passing inputs to actions) that you haven't seen yet.

Bridge to L02, Triggers and Events:

Right now your workflow fires on every push to every branch. That is convenient for learning and catastrophic for a real project (deploying on every push to a feature branch is chaos). In L02 you will learn to wire a workflow to exactly the events a real project needs: filtered by branch, by file path, by tag, on pull request, on a schedule, and on manual dispatch. You will also meet the critical distinction between pull request and pull request target, a difference that has security consequences.

The vocabulary you just learned, workflow, job, step, run, uses, runner, is the foundation. L02 adds the ignition system: when and why the engine starts.


Part 6. Triggers And Events.

Triggers and Events: Making Workflows Fire at the Right Time.
The key is your workflow's alarm clock: it decides when GitHub wakes your pipeline up, and what it hands your steps when it does.

Tier: Beginner Lesson handle: Build one workflow that fires on three triggers, push to main, any pull request, and a manual workflow dispatch with a string input, and have an early step print github.event name, github.ref, and the dispatch input so you can prove from the logs which trigger fired and what context it carried.

Intuition.

Imagine you work a help desk. Your phone rings for three reasons: someone walks in and drops a ticket on your desk (a push), a coworker pings you asking for a review (a pull request), or your manager calls you directly and says "run this now" (a manual dispatch). Same desk, same you, but the reason you got activated is different, and whoever called you hands you different information depending on how they reached you.

GitHub Actions works the same way. Your workflow file sits quietly in doing nothing. The block is the list of phone lines that are open. When one of those lines rings, GitHub wakes the workflow up and hands it an event payload, a JSON blob describing exactly what happened: which branch changed, who pushed, what the PR number is, or what inputs the human typed before hitting "Run workflow."

Every subsequent step in your workflow can interrogate that payload through the github context object. So the first thing any serious workflow should do is print what triggered it. That one liner earns its weight a hundred times over when you are debugging at midnight wondering why a deploy fired unexpectedly.

What's Actually Happening.

The key: one or many events.

Every workflow file must have exactly one key at the top level. Its value can be:
A single event name string:
A list of event names:
A map of event names to filter configurations (by far the most common in real projects):

When you use the map form, each key is an event type and its value is a set of filters or options that narrow when that event type actually fires your workflow.

The event queue inside GitHub.

When something happens in your repository, a commit is pushed, a PR is opened, a release is published, GitHub creates an event object and routes it to every workflow whose configuration matches. This is asynchronous: the push completes immediately, and the workflow start may lag by a few seconds to a few minutes depending on runner availability. The workflow does not block the push.

Each triggered run receives a snapshot of the event payload frozen at the moment the trigger fired. Steps can read that snapshot but cannot modify it.

Each trigger creates its own frozen event snapshot, and the workflow run starts asynchronously after it.

The github context object.

Inside any expression or interpolation in your workflow, the github context is always available. The most useful fields:

You will use these constantly. Printing them at the start of a workflow is not cargo cult logging, it is the fastest way to debug "why did this run" questions.

Event filters: branches, tags, paths.

Most events accept filter sub keys that let you be surgical about which activity fires your workflow.

Branch filters (branches / ):

This fires on pushes to main or any branch whose name starts with. The glob matches any number of path segments. is the complement, fire on everything except the listed patterns. You cannot use both in the same event block.

Tag filters (tags / ):

Tag filters use the same glob syntax. This is how release pipelines are typically gated: a human pushes a version tag and the release workflow fires. Note that branches and tags filters under push are OR'd, a push matches if it matches either the branch filter or the tag filter.

Path filters (paths / ):

This fires only when a push to main touches at least one file matching those patterns. Path filters are extremely useful for monorepos: a docs change should not re run the entire test suite. Again, paths and are mutually exclusive within one event block.

One important subtlety: if you combine branches and paths, both must match. A push to main that only touches README.md would not fire the workflow above, because README.md doesn't match or package.json.

workflow dispatch: the manual trigger.

workflow dispatch lets a human (or an API call) start a run on demand from the Actions tab. Its killer feature is inputs: named parameters the caller must supply before the run starts.

Inside the workflow, inputs are accessed via github.event.inputs.environment or the inputs context (both work, but inputs context is the more modern form).

Input types include string, boolean, choice, and number. If you use, the UI renders a dropdown; renders a checkbox. For inputs without defaults, the UI forces the user to fill in a value before allowing the run to start.

workflow dispatch only appears in the UI for branches that have the workflow file, specifically, the file must exist on the branch you're trying to run from. If you add the trigger on a feature branch but the file doesn't exist on main, you can still dispatch it, but you'd need to select the branch in the UI.

schedule: the cron trigger.

This fires at 09:00 UTC Monday through Friday. GitHub uses standard five field cron syntax. All times are UTC.

Two important reliability caveats the docs are honest about:
Scheduled workflows may be delayed during periods of high load on GitHub's infrastructure. A workflow scheduled for 09:00 might start at 09:07 or later. Do not build systems that depend on precise timing.
GitHub will disable scheduled workflows on repositories that have been inactive for a period of time (no commits, no interactions). You will receive an email warning before this happens. To keep a scheduled workflow alive in an otherwise quiet repo, you need some periodic activity.

Because of these caveats, scheduled runs are appropriate for things like nightly reports, weekly dependency audits, or cache warming, tasks where "approximately at this time" is fine. They are not appropriate for time critical business processes.

pull request vs. pull request target: the safety fork.

This distinction is one of the most important security concepts in all of GitHub Actions, so it deserves its own explanation even at the beginner tier.

pull request runs in the context of the pull request's head branch, the contributor's code. This is the safe default. Because the contributor could have modified the workflow file itself, GitHub restricts its capabilities: the run gets a read only GITHUB TOKEN and no access to repository secrets. This means a malicious PR cannot use the CI pipeline to exfiltrate secrets.

pull request target runs in the context of the base branch (your main), regardless of what the PR changed. It has full write scope GITHUB TOKEN and can access secrets. It was designed for use cases like "post a comment on the PR with test results", actions that need write access but should be triggered by a PR.

The danger: if you use pull request target and then check out the PR's code ( with the PR ref), you are running an untrusted contributor's code with full secret access. This is a known critical vulnerability pattern that has affected real projects. The rule of thumb:
Use pull request for anything that builds or tests code from the PR.
Use pull request target only for actions that need write permissions, and never check out the PR's code in those workflows.

At this stage, you should simply default to pull request and treat pull request target as a "here be dragons" sign until you need it and understand why.

pull request target is only safe when it never checks out the contributor's own code.

Activity types: narrowing within an event.

Some events have multiple activity types, specific actions within the broader event. For example, a pull request event fires when a PR is opened, but also when it's synchronized (new commits pushed), labeled, closed, reopened, etc.

By default, most events fire on a sensible subset of their activity types (for pull request, that's opened, synchronize, and reopened). You can override this:

This workflow only fires when a PR is first opened or when a label is added. Knowing this is available is enough for now, you will reach for types when you build label driven automations or need to react specifically to PR merges.

The Workflow (Copy This).

Here is the complete hands on procedure to build the three trigger workflow from the lesson handle.

Step 1: Create the repository structure.

In a GitHub repository (any existing one, or a fresh one you create for this guide), create the directory if it doesn't exist. All workflow YAML files live here.

Step 2: Create the workflow file.

Create with this content:

Step 3: Commit and push to main.

Go to the repository's Actions tab. You should see a run triggered by your push. Open it, open the inspect job, and expand the "Print trigger context" step. You will see:

The greeting is blank because a push doesn't carry dispatch inputs, that field simply evaluates to empty string. This is exactly what you want to see: the context faithfully represents what triggered the run.

Step 4: Open a pull request.

Create a new branch, make any trivial change (add a blank line to a file), push it, and open a pull request against main. The workflow fires again because pull request is in the block with no additional filters, meaning it matches all PRs against all branches. This time the logs show:

Note the ref format: GitHub creates a synthetic merge commit for PRs so the runner tests the merged state, not just the head branch. The actual head branch ref is available at github.event.pull request.head.ref inside the event payload.

Step 5: Trigger a manual dispatch.

Go to Actions becomes "Learn Triggers" becomes "Run workflow". GitHub shows a form with your greeting input pre filled with. Change it to and click "Run workflow". After the run completes, check the logs:

You have now confirmed all three triggers fire correctly and carry distinguishable context. This is your proof of concept.

Step 6 (optional): Add a path filter and observe the behavior.

Modify the push trigger to add a path filter:

Commit and push a change to a file outside, say, README.md. Go to Actions. Notice: no new run was triggered. Now push a change inside. The run fires. This is path filtering in action.

Produce the Artifact.

Your completed artifact is a workflow file at that:
Fires on push to main
Fires on any pull request (all branches, default activity types)
Fires on manual dispatch with a required string input named greeting
In its first step, prints github.event name, github.ref, github.sha, github.actor, and github.event.inputs.greeting
In its second step, dumps the full event payload via

Here is the final reference version with comments explaining each piece:

When you look at the logs for each trigger type, the line will differ, and the line will only be populated for workflow dispatch runs. Everything else compiles cleanly for all three.

Pitfalls.

Pitfall 1: Writing when you mean.

If you write with no filters, the workflow fires on every push to every branch, feature branches, fix branches, all of them. In a busy repository this generates noise and wastes minutes. Always add at least a branch filter to push.

Fix: Use the map form and specify branches.

Pitfall 2: Wondering why your scheduled workflow hasn't run.

Schedule triggers are evaluated against the default branch of the repository. If your block is only on a feature branch and not yet merged to main (or whatever your default branch is), it will never fire.

Fix: Merge the workflow file containing to the default branch before expecting scheduled runs.

Pitfall 3: Using pull request target when you mean pull request.

This is the security mistake mentioned above. It's often done by copy pasting an example that used pull request target for a comment posting workflow, then adding a step without realizing that combination runs untrusted code with privileged tokens.

Fix: Default to pull request. Only reach for pull request target when you have a specific need for write access from a PR trigger, and in that case, never check out the PR's head code.

Pitfall 4: Combining branches and paths and being surprised when neither fires alone.

If you specify both branches and paths under a push event, both conditions must be satisfied simultaneously. A push to main that only touches docs won't fire if your paths filter excludes docs. A push to a feature branch that touches won't fire if your branches filter only lists main.

This is AND logic, not OR logic.

Both conditions must pass, a branch match alone, or a path match alone, is not enough.

Fix: Review your filters as a conjunction. If you want "main pushes OR src changes," you would need two separate push entries, but note that the map form doesn't support duplicate keys. In practice, pick one primary filter and let the other be broad, or use to exclude non triggering directories instead.

Pitfall 5: workflow dispatch input not showing up, the workflow file isn't on the selected branch.

When you open the "Run workflow" dropdown, GitHub asks which branch to run from. The workflow file must exist on that branch. If you add workflow dispatch on a branch that isn't merged yet, you can run it by selecting that branch in the dropdown. But if the file doesn't exist there at all, the trigger simply doesn't appear.

Fix: Ensure the workflow file with workflow dispatch is present on whatever branch you're dispatching from. For team wide manual triggers, this means merging the file to your default branch first.

Pitfall 6: Using and getting a blank value.

If you reference a dispatch input in a step that runs for push or pull request events, the expression evaluates to an empty string, not an error, just empty. This is correct behavior. But it can confuse you if you forget which trigger is active.

Fix: Use github.event name to conditionally show or skip steps that only make sense for specific triggers, or simply accept that input fields are blank for non dispatch runs.

Pitfall 7: Assuming scheduled workflows run at exact clock times.

Many engineers schedule a nightly workflow at midnight UTC expecting it to start within a minute. In reality, GitHub's scheduler runs best effort and may delay runs during high traffic periods.

Fix: Design scheduled workflows to be tolerant of delay. If exact timing matters, use an external scheduler that triggers via the GitHub API's workflow dispatch endpoint.

Pitfall 8: Forgetting that and branches are mutually exclusive.

Trying to use both in the same event block causes a workflow validation error.

Fix: Pick one. Use branches to whitelist, or to blacklist. You rarely need both.

Terms Used., The top level workflow key that declares which GitHub events (and optional filters) will trigger the workflow.

event, A thing that happened in GitHub: a push, a pull request action, a release, a scheduled time, a manual dispatch. Each event type has a documented payload schema.

event payload, The JSON object GitHub passes to the workflow describing the event in full detail. Accessible via the github.event context.

github context, A workflow scoped object available in all expressions  containing metadata about the current run: event name, ref, sha, actor, repository, event, and more.

github.event name, The string name of the event that triggered the current run (e.g., ).

github.ref, The full Git ref involved in the trigger (e.g., ).

branch filter, A or list under an event that limits which branches must be involved for the workflow to fire.

path filter, A or list under an event that limits which file paths must be touched for the workflow to fire.

tag filter, A or list under a push event that fires the workflow when a matching tag is pushed.

workflow dispatch, A manual trigger event. Allows a human or API caller to start a run on demand, optionally with named inputs.

inputs, Named parameters declared under that the caller must supply. Accessed via or the inputs context.

schedule, A trigger that fires the workflow on a cron schedule, expressed in standard five field UTC cron syntax.

pull request, A trigger that fires when PR activity occurs, running in the context of the contributor's head branch with restricted token permissions. The safe default for CI.

pull request target, A trigger that fires in the context of the base branch (e.g., main) with full token permissions. Dangerous if combined with checking out the PR's code.

activity types, The specific actions within an event that cause it to fire (e.g., for pull request: opened, synchronize, closed). Configurable via the key.

toJSON, A built in workflow expression function that serializes a context object to a JSON string, useful for dumping full payloads in logs.

Going Deeper.

The runner environment. Now that you know when your workflow fires and what it carries in context, the next rung asks: where does it run, and how does data flow between steps? The runner model (Lesson 3) explains the ephemeral VM behind, how to pin toolchains, and why you cannot pass data between steps through bare shell variables, you need GITHUB OUTPUT instead.

Filters you haven't tried. This lesson covered the most common filters: branches, paths, and tags. GitHub also supports, and for exclusion first thinking, and the key for activity type filtering within events like pull request. The GitHub Actions documentation has a complete event catalog with every supported activity type, worth bookmarking.

Accessing the full event payload. The github.event object's structure is different for every event type. A push event has github.event.commits; a pull request event has github.event.pull request.number and github.event.pull request.head.sha. When you're building logic that depends on the event, the "Events that trigger workflows" page in GitHub's docs is your reference for what each payload contains.

The vs gotcha. Before moving on, double check your real project workflows and confirm they all use branch or path filters on the push event. Unfiltered push triggers are the single most common cause of "why is CI running on my draft branch" confusion.

Repository dispatch and external triggers. There is a fourth common trigger pattern not covered here: repository dispatch, which lets external systems fire your workflow via an API POST. This is how webhook driven automations (deploy on Jira ticket close, etc.) are built. Reach for it after you're comfortable with the four triggers in this lesson.
Bridge to Lesson 3: You can now control when your workflow wakes up. Next, you'll learn what it wakes up on, the ephemeral virtual machine that runs your steps, and the precise mechanics of passing data from one step to the next without losing it to the runner's process boundaries.


Part 7. Runners Environments And Context.

The Runner Model: Where Steps Execute and How Data Flows Between Them.
Deliberate data flow: steps run on an ephemeral VM that starts clean, variables and outputs must be passed explicitly or they vanish.

Tier: Novice Lesson handle: Create a single job where step A computes a value and writes it to GITHUB OUTPUT, step B reads that output via the steps context and also reads a variable exported through GITHUB ENV, and a action pins a specific language version, proving from the logs that data flowed between steps on the same fresh runner.

Intuition.

Imagine you hire a temp worker for a single afternoon. They show up, sit at a blank desk, do exactly what your task sheet says, and then leave, taking everything with them. The desk is wiped clean before the next temp arrives. If you need the first temp's work to reach the second temp, you have to write it on a sticky note and hand it over physically. Nobody can rely on ambient office memory because there is none.

That is exactly what a GitHub Actions runner is. Every job spins up a brand new virtual machine, nothing carried over from any previous run, no shared filesystem with other jobs, no lasting environment from earlier steps in the day. The VM runs your steps in order, then the machine is destroyed and recycled.

This freshness is a feature, not a bug. It eliminates an entire class of "it worked on my colleague's machine" problems and makes builds reproducible by default. But it also means you have to be deliberate about two things:
Toolchain availability, the VM comes with a useful set of preinstalled tools, but specific version pinning requires a action.
Data handoff between steps, you cannot assume an environment variable set in step 3 magically persists into step 7. You have to use the right channel.

Once those two ideas click, the runner model stops being a source of confusion and becomes a clean, predictable mental model you can reason from.

What's Actually Happening.

The runner is an ephemeral virtual machine.

When a job starts, GitHub provisions a virtual machine from its fleet of hosted runners. The machine boots a fresh OS image, clones your repository into a workspace directory, and begins executing your steps one at a time in the same shell session within that job. When the last step finishes (or fails), the VM is returned to the pool and its disk is wiped.

The key consequences:
No memory between jobs. Job A and Job B never share a filesystem unless you explicitly upload and download an artifact (covered in L05).
Steps within a job share a process environment and working directory, but only if you pass data through the right mechanism. A regular shell export does not cross step boundaries the way you might expect.
Every job gets its own clean checkout. Your repository is cloned fresh each time.

Every job lives through this same fresh to destroyed cycle; nothing carries over to the next run.

Choosing an OS with.

Every job must declare which runner label it wants:

The three main families GitHub hosts are Linux, Windows, and macOS. The label tracks a recent Ubuntu LTS image; GitHub updates which specific image that resolves to over time. If you need a guaranteed stable image for reproducibility, pin to a versioned label like rather than latest, but check the current Actions documentation for what labels are available and supported, since these change.

Linux runners are the default choice for most CI workloads: they are fastest to provision, the cheapest on metered plans, and carry the widest preinstalled tooling. Use Windows or macOS runners when your project genuinely requires that OS, for native builds, UI testing, or platform specific behavior.

Preinstalled tooling and the workspace.

GitHub hosted runner images come with a generous set of software already installed: multiple versions of Node.js, Python, Java.NET, Docker, git, and many command line utilities. The exact inventory is published in a public repository (actions/runner images) for each image tag. You can call, or in a run step and get a result without installing anything.

The problem is which version you get. node on points to whatever the image maintainer decided to default; that can drift between image updates and is rarely the exact version your project pins. This is why setup actions exist.

Your repository is checked out (if you use ) into $GITHUB WORKSPACE, which is also the default working directory for every step. Steps that write files to the current directory are writing into this workspace, and later steps in the same job can read those files. This is one form of data sharing, but only for files, not for environment variables.

Pinning a toolchain with actions.

The family of actions (maintained in the organization, and others) exist to install and activate a specific version of a language runtime. They do three things:
Download the requested version (or locate it in the runner's tool cache).
Add its binaries to PATH.
Set any version management environment variables the ecosystem expects.

After a step runs with, every subsequent step in the same job sees node and npm pointing to Node 20, regardless of what the OS image defaulted to. The toolchain is pinned and stable.

Always check the action's own repository for the current major version ( here), major versions of actions do advance.

Environment variables and scope.

Environment variables in Actions have three scopes, controlled by where you place the key:

Workflow scope, defined at the top level under, visible to every step in every job:

Job scope, defined under a job's, visible to all steps in that job only:

Step scope, defined under a step's, visible only to that one step:

Narrower scope wins. A step level variable shadows a job level variable of the same name, which shadows a workflow level one.

The narrowest scope that sets a name wins; broader scopes only fill in when nothing narrower defines it.

Default environment variables.

GitHub injects a set of read only environment variables into every step automatically. You do not declare these; they just exist. Useful ones include:

These are documented in full in the GitHub Actions documentation. Do not hardcode their values, always read them from the variable.

Why a plain export does not cross step boundaries.

Each step runs in a fresh subprocess. When step 3 finishes, that subprocess exits. Any variables it exported to its own environment die with it. Step 4 starts a new subprocess that inherits the job's baseline environment, not what step 3 added.

This surprises almost everyone coming from shell scripting, where export in one command propagates to the next. In Actions, that pattern simply does not work across step boundaries.

The fix is to write to the special files that Actions reads between steps.

Passing data forward: GITHUB OUTPUT.

GITHUB OUTPUT is an environment variable whose value is the path to a temporary file. After a step runs, the Actions runner reads that file and loads any key value pairs it contains into the context, making them available to later steps in the same job.

The syntax for writing to it:

You can write multiple outputs by appending multiple lines. For multi line values, use the heredoc delimiter syntax:

To read the output in a later step, you reference it through the steps context. The step that wrote the output must have an id:

The expression is evaluated by the Actions expression engine before the step's shell command runs, so the shell sees the literal string, not the expression syntax.

Injecting environment variables for later steps: GITHUB ENV.

GITHUB ENV works the same way as GITHUB OUTPUT at the file level, but instead of becoming step outputs, the key value pairs are injected as environment variables into every subsequent step in the same job:

After this step runs, every step that follows can read $DEPLOY TARGET (or on Windows) as a plain shell variable. You do not need expression syntax, it is a real environment variable.

When to use GITHUB OUTPUT vs GITHUB ENV:

Use GITHUB OUTPUT when:
You want to pass a discrete, named piece of data between specific steps.
The value might be referenced by downstream jobs (after wiring outputs through the job level block, covered in L04).
You want the data to show up clearly in the workflow's step context for tracing.

Use GITHUB ENV when:
You want to make something available as a plain env var to all remaining steps without expression syntax.
You're setting something that many later steps implicitly read from the environment (like a tool version or path modifier).

Both mechanisms leave a paper trail in the runner logs, making them debuggable. Neither leaves data behind after the job ends.

The file is the handoff, since a plain export never survives the subprocess boundary between steps.

The Workflow (Copy This).

This procedure walks you through creating a workflow that demonstrates all three runner model concepts in one job: OS selection, toolchain pinning, GITHUB OUTPUT, and GITHUB ENV.

Step 1: Create the workflow file.

In your repository, create. If the directory does not exist yet, create it.

Step 2: Declare the trigger and the job.

The workflow dispatch trigger lets you run this manually from the Actions tab, which is convenient for experimentation without needing to push commits.

Step 3: Add the job with a runner and a toolchain.

At this point the job checks out your repo on a fresh Linux VM and installs Node 20.

Step 4: Add a step that writes to GITHUB OUTPUT.

The step has an id (stamper) so later steps can reference its outputs. It computes the current UTC timestamp, prints it to the log, then writes it to GITHUB OUTPUT.

Step 5: Add a step that writes to GITHUB ENV.

This has no id because it does not produce named outputs, it just injects DEPLOY REGION into the environment for all remaining steps.

Step 6: Add a step that reads both.

Notice the two different syntaxes side by side, expression syntax, resolved before the shell runs.
$DEPLOY REGION, plain shell variable, available because it was injected via GITHUB ENV.

Step 7: Commit and push, then inspect the logs.

Push the file to main. In the Actions tab, click the run, then click the job, then expand each step. You will see:
The "Pin Node.js version" step logging which version it activated.
The "Compute a build timestamp" step printing the timestamp and the GITHUB OUTPUT write.
The "Consume outputs and env vars" step showing all three values populated correctly.

This is the proof: data crossed step boundaries deliberately, and the toolchain is pinned.

Produce the Artifact.

Here is the complete workflow to copy, adapt, and push to your repository:

What to look for in the logs when this runs:

In step "Consume outputs and env vars", the line beginning should show the actual timestamp string, not the literal expression. If you see the raw expression text, the on the writing step is missing or misspelled.

The line proves the GITHUB ENV write was picked up. If it is blank, the echo in step 4 did not append to $GITHUB ENV.

In step "Inspect default env vars", all five variables should have values, this is the baseline environment GitHub provides without any configuration on your part.

Pitfalls.

Pitfall 1: Forgetting the id on a step that writes outputs.

Symptom: A later step's evaluates to an empty string.

Cause: The step that wrote to GITHUB OUTPUT has no field, so the Actions runner has no handle to look it up under. Or the id in the expression is misspelled.

Fix: Add (or whatever name you use) to the writing step, and make sure the same string appears in steps.my step.outputs.some key. The id must match exactly, case sensitively.

Pitfall 2: Using export to pass data between steps.

Symptom: A variable set with in step 3 is empty or undefined in step 5.

Cause: Each step runs in a new subprocess. export only propagates to child processes of the current shell, not to sibling processes started later.

Fix: Write to $GITHUB ENV instead:

This is the single most common runner model mistake. If you see it in someone else's workflow, it "works" only when the value is being used in the same step where it was exported.

Pitfall 3: Using the old command syntax.

Symptom: Workflow logs show a deprecation warning like set output.

Cause: Older workflows used a special echo syntax. GitHub deprecated this syntax and it is no longer recommended (and may stop functioning in the future).

Fix: Use the GITHUB OUTPUT file approach shown throughout this lesson. Replace:

The same deprecation applies to the old and syntaxes; their replacements are GITHUB ENV and GITHUB PATH respectively.

Pitfall 4: Assuming the latest runner image is stable.

Symptom: A workflow that worked last week suddenly fails on a tool version check or a preinstalled binary that moved.

Cause, and are rolling labels. GitHub periodically updates which image version they point to, and image updates can change the preinstalled tool versions or default paths.

Fix: For anything sensitive to toolchain versions, pin with a action rather than relying on whatever the image happens to have. For extra stability, pin the runner label itself to a versioned image (e.g., ) and track GitHub's image deprecation announcements to know when to migrate.

Pitfall 5: Trying to pass data between jobs via GITHUB OUTPUT alone.

Symptom: A step output written in job A is undefined when referenced in job B.

Cause: is scoped to a single job. Job B runs on a completely separate VM and has no access to job A's step context.

Fix: Job level outputs are the bridge. Job A must declare an block that maps the step output to a job output. Job B must declare and read from. This is the subject of L04, Orchestrating Jobs.

Pitfall 6: Writing to GITHUB OUTPUT with spaces around the.

Symptom: The output is empty or the key name contains unexpected characters.

Cause: The GITHUB OUTPUT file parser expects with no spaces around the equals sign. writes a key named tag (with a trailing space) and a value of v1.2.3 (with a leading space).

Fix: Write it as, no spaces around the.

Pitfall 7: Running a action after the steps that need it.

Symptom: even though you have a step in the job.

Cause: Actions steps execute in order. If comes after the step that calls node, the toolchain is not on PATH yet.

Fix: Always place actions early in the step list, before any steps that depend on the toolchain. A natural ordering is: checkout becomes setup toolchains becomes install dependencies becomes build/test/deploy.

Terms Used.

runner
The virtual machine (or container) that executes a job's steps. GitHub hosted runners are provisioned fresh for each job and destroyed when the job ends.

ephemeral
Short lived and stateless. GitHub hosted runners are ephemeral: no state persists from one job run to the next.

The job level key that selects which runner image to use. Its value is a label like or.

runner image
The pre built OS snapshot used to provision a runner. Images include an operating system and a curated set of preinstalled tools. GitHub publishes the exact contents of each image in the repository.

workspace
The directory on the runner where your repository is checked out. Available as $GITHUB WORKSPACE. Steps that write files here can have those files read by later steps in the same job.

action
A family of actions (, etc.) that install a specific version of a language toolchain and add it to PATH. They decouple your pinned version from whatever the runner image happens to default to.

key
A YAML key accepted at workflow, job, or step scope that declares environment variables. Variables defined at a broader scope are visible to narrower scopes; narrower definitions shadow broader ones.

default environment variables
Read only variables that GitHub injects into every step automatically: GITHUB SHA, GITHUB REF, GITHUB ACTOR, GITHUB REPOSITORY, RUNNER OS, and others. You do not declare these.

GITHUB OUTPUT
An environment variable whose value is the path to a temporary file. A step writes lines to this file to expose named outputs that later steps (and, through job outputs, later jobs) can read via the steps context.

step output
A named value produced by a step and written to GITHUB OUTPUT. Accessed in expressions as. Scoped to the current job unless promoted to a job output.

steps context
An expression accessible object that holds metadata about steps in the current job, including their outputs, outcome, and conclusion. Referenced as.

GITHUB ENV
An environment variable whose value is the path to a temporary file. A step writes lines to this file to inject environment variables into all subsequent steps in the same job. The injected variables are plain shell variables, no expression syntax needed to read them.

step subprocess
Each step's block executes in a new subprocess. Shell state (exports, aliases, function definitions) from one step's subprocess does not automatically propagate to the next step's subprocess, which is why GITHUB OUTPUT and GITHUB ENV exist.

GITHUB PATH
An environment variable whose value is the path to a file where you can append directory paths (one per line) to add them to PATH for all subsequent steps. The actions use this internally.

Going Deeper.

Practice variations to try:
Change to and observe that date and $GITHUB OUTPUT work differently on Windows (PowerShell syntax). Then switch to. Notice the output format differences.
Add a step alongside. After both run, print in a single step, both toolchains are available simultaneously on the same runner.
Try writing a multi line value to GITHUB OUTPUT using the heredoc delimiter syntax, then print it in the consuming step. This is how you pass structured text (like a changelog or a JSON blob) between steps.
Intentionally break the id linkage, remove the from the writing step and see what the consuming step receives. The empty string result makes the failure mode concrete.
Add a step that writes to GITHUB ENV and then reads that variable in the same step. The variable will be empty, it is only injected for subsequent steps. This confirms how the mechanism actually works.

What to read next:

The next rung (L04, Orchestrating Jobs: needs, Conditionals, and the Build Graph) takes everything you learned here and extends it across job boundaries. You will learn how job A promotes a step output to a job output so that job B can consume it via needs, how expressions gate execution based on the outcome of earlier steps, and how prevents overlapping runs. The data flow model you built in this lesson is the foundation, L04 is where that flow becomes a deliberate, conditional pipeline.


Part 8. Dependencies Conditions And Job Graph.

Orchestrating Jobs: needs, Conditionals, and the Build Graph.
From a pile of jobs to a real pipeline: needs imposes order, controls what runs, and concurrency groups keep superseded work from wasting your minutes.

Tier: Novice Lesson handle: Build a three job pipeline (build becomes test becomes deploy) where deploy runs only if test succeeded AND the ref is main, build exposes a job output that deploy consumes, and a concurrency group cancels any in progress run when a new commit lands on the same branch.

Intuition.

Imagine a factory floor. On day one, every worker shows up, grabs whatever materials happen to be lying around, and starts doing their job simultaneously. That works fine when the jobs are truly independent, painting the left side of a car while someone else buffs the right side. But the moment one job feeds into another, the chassis has to be welded before anything bolts onto it, you need a foreman who says: that crew waits until this one is done.

GitHub Actions, out of the box, runs every job in parallel. That is almost always what you want for truly independent work. But a real pipeline isn't a bag of independent tasks. It's a directed acyclic graph (DAG): build produces an artifact, test consumes it, deploy ships only what passed testing, and only to production when the branch is right. The foreman in this metaphor is the key, it draws the edges between nodes in that graph, converting a flat list of jobs into an ordered sequence with deliberate data handoffs.

The second piece is judgment: once order exists, some jobs should not run in every situation. Deploying when a test failed would be catastrophic. Deploying a PR branch to production would be bizarre. The key lets you encode those rules as expressions, so the workflow itself enforces the guardrails rather than relying on a person to remember.

The third piece is efficiency: if a developer pushes three commits in quick succession on the same branch, you don't want three complete pipeline runs queued up and burning minutes on the first two. Concurrency groups let a new run cancel whatever is already running for the same branch, so you always converge on the latest code without wasted compute.

Think of these three mechanisms, needs, concurrency, as the foreman (ordering), the gate inspector (conditions), and the floor manager who cancels obsolete work orders (concurrency). Together they turn a YAML file full of jobs into a professional grade pipeline.

What's actually happening.

The default: maximum parallelism.

Without needs, GitHub Actions schedules every job as soon as the workflow event fires. Each job gets its own fresh runner (an ephemeral VM, see Lesson 3). They race in parallel and the workflow completes when the last one finishes. There is no shared filesystem between them; any data one job produces is invisible to another unless you explicitly pass it.

needs: drawing edges in the DAG.

When test declares, Actions will not start the test runner until build has completed successfully. If build fails, test is skipped entirely, it never gets a runner. This is the default "fail fast" behavior of the dependency chain.

needs can take a single job name (string) or an array of names. A job can depend on multiple parents; it waits for all of them. The resulting execution graph is a DAG, no cycles are allowed (and Actions will reject the file if you create one).

deploy has two parents in the DAG, so it waits for both build and test to complete.

Important: needs only enforces ordering and wait semantics. It does not automatically move files from one job to another. For that you need artifacts (see Lesson 5) or job outputs (below).

Job outputs: structured data passing between jobs.

A job can expose named string values to downstream jobs using the block. The producing job writes to GITHUB OUTPUT inside a step, then declares that step's output as a job level output. The consuming job references it via.

The chain is: step writes to GITHUB OUTPUT becomes job declares it in becomes downstream job reads it via. Skip any link and the value is empty.

Break any link in this chain, most often a missing step id, and the value arrives downstream as an empty string.

Constraint: Job outputs are strings. If you need to pass structured data (JSON, arrays), serialize it to a string with toJSON in the producing job and fromJSON in the consuming job.

expressions: controlling what runs.

Every job and every step accepts an key. When the expression evaluates to false, the job or step is skipped, no runner is allocated, no minutes are consumed.

The expression language is Actions' own: a small subset of JavaScript flavored logic with access to the github, env, vars, secrets, needs, inputs, and matrix contexts, plus a set of built in functions.

Status check functions.

Four functions tell you the aggregate status of the upstream dependency chain:

Critical subtlety: expressions default to success when no status function is supplied. That means:

is actually evaluated as:

This is almost always what you want, you don't deploy if upstream failed. But it becomes a footgun when you want a cleanup or notification job to run even on failure: you must explicitly include always or failure, otherwise the job silently skips.

Expression syntax.

Expressions go inside delimiters in most YAML contexts. Inside, the delimiters are optional (but not wrong to include). Common operators:
Comparison,
Logical,
String functions,
Array/object,
Context access: github.ref, github.event name, github.actor, needs.build.result, etc.

The field is especially useful, it holds one of success, failure, cancelled, or skipped, letting you write fine grained conditional logic beyond what the status functions offer.

and.

By default, a step failure causes the job to fail, which cascades to downstream jobs via needs. Two knobs adjust this:

on a step means the step's failure is recorded but the job continues and ultimately succeeds. Useful for optional diagnostics or linting steps where you want the report but not the pipeline halt.

is a matrix level setting (see Lesson 5) but worth knowing here: it controls whether all matrix variants are cancelled when one fails.

Do not reach for these as a first resort. A failing step usually signals a real problem, and letting the pipeline green while hiding failures creates false confidence. Use them when you genuinely want "collect all results even if some fail" semantics.

Concurrency groups.

A concurrency group is a named mutex. When a new workflow run starts and finds an existing run in the same group:
If: the existing run is cancelled immediately and the new one proceeds.
If (the default): the new run queues and waits for the existing one to finish.

The group name is just a string, any string. The expression above is the canonical pattern: scope by workflow name and ref so that two different workflows, or the same workflow on two different branches, don't interfere with each other.

A second commit on the same branch cancels the still running pipeline from the first.

When to use each, CI builds and PRs. You want the latest commit. Old runs are waste., deployments. You want serial, ordered deploys to avoid race conditions. Let the in progress deploy finish before starting the next.

You can set concurrency at the workflow level (applies to all jobs) or at the individual job level (finer control).

Edge case: When a run is cancelled by a newer run, all of its in progress jobs receive a cancellation signal. Steps can handle this gracefully with cleanup steps, but the window is short, the runner terminates relatively quickly after cancellation.

The workflow (copy this).

This procedure walks you through building the canonical three job pipeline from scratch. You'll verify each gate by forcing a passing and a failing scenario.

Prerequisites: A repository with a branch named main, and at least a trivial application (even an empty app.js or main.py works). You need push access to main and the ability to open pull requests.

Step 1, Scaffold the workflow file.

Create in your repository. Start with only the trigger and the concurrency group:

Commit this. The workflow will trigger but do nothing (no jobs). Open the Actions tab and confirm it appears without errors. This validates your YAML syntax before you add complexity.

Step 2, Add the build job with a job output.

Replace with:

Push. Verify in the Actions tab that the build job succeeds and the "Compute version string" step prints a value like.

What to look for: In the step logs, the line writes to GITHUB OUTPUT. The job level block then exposes that as artifact version. Nothing else can see it yet, we haven't wired up a downstream job.

Step 3, Add the test job with a dependency.

Add below (still inside ):

Push. Observe in the Actions tab that test does not start until build finishes. Click the workflow run and look at the visual graph, you should see an arrow from build to test.

Force a failure: Uncomment in the test step. Push again. Confirm that build succeeds, test fails, and, because we have no deploy yet but will soon, the downstream job will be skipped. This is the fail fast cascade in action. Revert the before continuing.

Step 4, Add the deploy job with conditional logic and output consumption.

Push directly to main. Verify all three jobs run in sequence and deploy logs the version string produced by build.

Now test the branch gate: Create a feature branch, push the same commit, and open a pull request. Observe in Actions that build and test run but deploy is skipped, because github.ref is the PR's head ref, not.

Force the status gate: Uncomment in the test step, push to main. Confirm test fails and deploy is skipped even on main. The success call in deploy's expression prevents deployment when upstream failed. Revert.

Step 5, Add a notification job that always runs.

This demonstrates always, a job that reports final status regardless of what happened upstream:

Push. Force failures and successes and watch notify run every time, reporting the actual result of each upstream job. Note that when deploy is skipped (PR branch), its result is skipped not failure.

Step 6, Test concurrency cancellation.

Open two terminal windows (or use your editor's git integration). Make two fast commits to main with a few seconds between them, enough to start the first run but not finish it. Observe in the Actions tab that the first run is cancelled and the second completes. The concurrency group is working.

Produce the artifact.

Here is the complete, annotated pipeline. Copy this into, read every comment, then delete the comments and make it yours:

Pitfalls.

Pitfall 1: Forgetting that defaults to success.

Symptom: You write a cleanup or notification job with and it never runs when upstream fails.

Why: Actions implicitly prepends to every expression that doesn't already include a status function.

Fix: Any job that must run regardless of upstream outcome needs or an explicit combination like. Don't drop the event filter, just add the status function.

Pitfall 2: Missing the on the step that writes to GITHUB OUTPUT.

Symptom: The job output is always empty in downstream jobs. The build job itself succeeds.

Why: The job block references. If the step has no, the reference resolves to nothing. No error is thrown, it just silently becomes an empty string.

Fix: Add to every step that writes to GITHUB OUTPUT and that you intend to expose as a job output.

Pitfall 3: Using on a deploy job.

Symptom: Two deploys race. The first is cancelled mid flight leaving infrastructure in an inconsistent state.

Why: Cancellation is immediate, there is no rollback logic in the cancellation itself.

Fix: Scoped concurrency groups. Put on the CI phase (build + test) and a separate group with on the deploy job, so deploys queue serially.

Pitfall 4: Passing non string data as a job output.

Symptom: A downstream job receives garbled or truncated data when you try to pass a JSON blob or multiline string as a job output.

Why: Job outputs are strings, period. Newlines, quotes, and special characters can break the GITHUB OUTPUT format if not handled carefully.

Fix: Serialize with toJSON on the producing side:

And parse with fromJSON on the consuming side:

For very large payloads, use an artifact instead of a job output, outputs have a size limit (check current docs for the exact figure).

Pitfall 5: needs only waits for direct parents, not transitive ones.

Symptom: You have but deploy only declares, expecting it also implies waiting for build. It does wait, but deploy cannot access needs.build.outputs because build is not in deploy's list.

Why: The needs context in a job only includes that job's direct dependencies. build is not in deploy's context if deploy only lists test.

Fix: Always list every job you need to reference in, even if the dependency is transitive for ordering purposes.

Pitfall 6: Confusing with success.

The status functions (success, failure, etc.) evaluate the aggregate result of all jobs listed in. Checking is a per job check. Both are valid, but they answer different questions.

Use the status functions when you want "did everything I depend on succeed?". Use per job result checks when you want nuanced logic like "run if build succeeded even if test was skipped."

Pitfall 7: Expecting job level to save minutes when the runner never starts.

One clarification worth having: when a job's evaluates to false, GitHub Actions skips the job entirely, no runner is provisioned, no minutes are charged. The job shows as "skipped" in the UI with a grey icon. This is the behavior you want. It is not the case that a runner starts and then exits immediately.

Terms used.

DAG (Directed Acyclic Graph)
A graph of nodes (jobs) connected by directed edges  with no cycles. Edges mean "this job depends on that one." GitHub Actions validates at parse time that no cycles exist.

The job level key that lists one or more other job names this job must wait for. Establishes ordering and enables the needs context for accessing upstream outputs and results.

Job output
A named string value that a job exposes to downstream jobs. Produced by writing to $GITHUB OUTPUT inside a step (with an ), then declared in the job's block.

expression
A boolean expression that controls whether a job or step runs. Uses the Actions expression language. Implicitly wraps in unless a status function is explicitly included.

success
Status function. Returns true when all jobs listed in completed successfully. This is the implicit default for expressions that omit a status function.

failure
Status function. Returns true when at least one job in failed or was cancelled.

always
Status function. Returns true unconditionally, even if upstream jobs failed or the workflow was cancelled. Required for cleanup and notification jobs that must always run.

cancelled
Status function. Returns true when the workflow run was explicitly cancelled.

A string field in the needs context holding the precise outcome of a specific upstream job: success, failure, cancelled, or skipped.

Concurrency group
A named string that acts as a mutex across workflow runs. Only one run sharing the same group name proceeds at a time.

A boolean in the block. When true, an incoming run cancels any currently running run in the same group. When false, the new run queues behind the existing one.

A step level boolean. When true, a failing step does not fail the job, the job continues and is ultimately considered successful. Use sparingly.

Going deeper.

The pipeline you built in this lesson has one significant practical gap: the test job checks out code and runs tests, but it doesn't use the compiled output that build produced. In the real world, you'd want build to produce a binary or container image, upload it as an artifact, and have test and deploy download and use that exact artifact, guaranteeing you test what you built and deploy what you tested.

That's Lesson 5: Matrix Builds, Caching, and Artifacts. It covers the distinction between a cache (a best effort speedup that may miss) and an artifact (a deliberate, durable output that must be there), plus how to design a cache key that actually hits on warm runs. It also introduces matrix builds, which let you run the same job across a range of OS and language versions in parallel, and the and needs patterns you learned here compose directly with matrices, so everything carries forward.

Before moving on, make sure you can answer these from memory:
Why does deploy need both jobs in rather than just?
What does evaluate to if an upstream job was skipped rather than failed?
When would you set on a concurrency group?

If any of those are fuzzy, re read the relevant section before proceeding. The matrix and artifact patterns in Lesson 5 assume this DAG reasoning is solid.


Part 9. Matrix Caching And Artifacts.

Matrix Builds, Caching, and Artifacts: Breadth and Speed.
Test broadly, run fast, ship deliberately: the three workhorses of practical CI, matrices, caches, and artifacts, each solve a different problem and must not be confused with each other.

Tier: Intermediate Lesson handle: Build a matrix job that tests across multiple language versions and at least two OSes with one excluded combination, add a dependency cache keyed on the lockfile hash with a sensible restore keys fallback, then upload a build artifact in one job and download it in a dependent job, proving cache hits on a second run and the artifact handoff across jobs.

Intuition.

Imagine you are a quality control inspector at a factory that ships widgets to customers all over the world. Your job has three distinct concerns that pull in different directions.

Breadth: You need to verify the widget works in every environment your customers use, 110V and 220V, cold climates and hot ones, with two different adapter plugs. Testing one configuration and shipping is wishful thinking. You need a matrix of test environments.

Speed: Running a full test suite from scratch every time is slow. But between runs, most of your raw materials, the steel blanks, the rubber seals, the screws, haven't changed. If you could pick up exactly where you left off, you'd save most of the setup time. That's a cache: a best effort shortcut that skips work you already did. It might be empty on your first visit to a new shelf, but it fills up fast.

Deliberate output: At the end of the line, you stamp a widget "APPROVED" and put it in a sealed box. That box is not a shortcut, it is the deliverable. You need it to survive, be traceable, and potentially travel to a different part of the factory (say, the packaging station). That's an artifact: a named, durable output you intend to keep and pass around.

The single most common mistake intermediate CI practitioners make is blurring these three ideas together. A cache is not an artifact. An artifact is not a cache. A matrix is neither, it's the mechanism that spins up multiple independent copies of a job so you can test against both. Keep these three concepts clean in your head and this lesson will be straightforward.

What's actually happening.

Matrix strategy: fan out, then fan in.

When you add a strategy.matrix block to a job, GitHub Actions does not run your job once. It runs it N times in parallel, once per combination of matrix values, each on its own fresh runner. The job definition is a template; the matrix is the set of variable bindings that fills it in.

One job definition fans out into N independent jobs, each on its own fresh runner.

This produces six jobs: 3 versions no 2 OSes. Each job is independent, a separate VM, a separate log, a separate green or red checkmark. If one combination fails, the rest keep running by default.

The values in a matrix are available inside the job as and. You use them to parameterize runner selection, tool setup steps, and anything else that varies per combination.

include and exclude

The grid is not always what you want. Two modifier keys let you carve it up:
exclude removes specific combinations from the grid. If with Node 22 is not a combination you care about, or if it's known to be broken and you don't want it blocking your PR, you exclude it.
include adds extra entries that are not part of the cartesian product. If you want to test one special combination, say, with Node 22 and an extra flag enabled, you can add it without cluttering the top level matrix definition.

and

By default. This means: if any single combination fails, GitHub Actions cancels the remaining in progress jobs. This is usually what you want for a PR check, one failure is enough signal, and you don't want to waste minutes on the rest.

Set when you want to see all failures across the matrix. This is useful when you're debugging cross platform issues and need to know whether the failure is universal or OS specific.

caps how many jobs from the matrix run simultaneously. The default is to run all of them in parallel up to the concurrency limits of your account. If you're on a plan with limited concurrent runners, setting prevents the matrix from queuing behind itself.

Dependency caching: the mechanism.

works in two phases, and understanding both phases is key to understanding why cache keys matter.

On restore (start of a run): The action looks in GitHub's cache storage for an entry whose key exactly matches the key you specified. If found, it restores the cached directory to the path you named. If not found, it walks through your list in order, doing a prefix match. The first prefix that matches any stored entry wins, and that entry is restored, even though it might be stale or incomplete. The step reports whether it got a cache hit or a miss.

On save (end of a run): If the primary key was a miss (i.e., no exact match was found), the action saves the current state of the cached directory under the primary key. If the primary key was a hit, no save happens, the cache is already fresh.

This means the lifecycle is:
Run starts. Restore step fires. Cache miss (or partial hit via restore keys).
Your install step runs and populates the directory.
Run ends. Save step fires. The directory is stored under the primary key.
Next run starts. Restore step fires. The key matches. Cache hit. Install step is skipped or fast.

A hit skips the save; only a miss (full or partial) writes a fresh entry under the primary key.

What makes a good cache key

A cache key needs two properties that are in tension:
Specific enough that it only hits when the cache content is actually correct for this run. If your key is just, you'll restore a cache from a different branch with different dependencies, then wonder why your build is broken.
Stable enough that it actually hits on the second run. If your key includes a timestamp, you'll miss every time and the cache is useless.

The canonical pattern for dependency caches keys on the lockfile hash:

Breaking this down:
runner.os scopes the cache to the OS, because a macOS npm cache cannot be used on Windows.
npm is a human readable namespace so you can tell your different caches apart.
produces a stable fingerprint of the lockfile. It changes if and only if dependencies change, which is exactly when you need a fresh cache.

as a fallback

If the lockfile changed (a dependency was added or removed), the primary key will miss. Without a fallback, you'd restore nothing and reinstall everything from scratch. With:

You get the most recent cache for this OS and tool, even if the lockfile is different. The install step still runs, but it downloads only the delta, the packages that changed, which is almost always much faster than a full reinstall. This is the whole point of restore keys: a graceful degradation from "exact hit" to "close enough."

Artifacts: the mechanism.

and are the two sides of a deliberate handoff.

Upload takes a name and a path (or glob) and stores the matching files in GitHub's artifact storage, scoped to the current workflow run. The files survive the end of the job and are available for the rest of the run's lifetime (and for a configurable retention period afterward, check current docs for defaults).

Download (in a later job) takes the same name and retrieves the files, placing them in the working directory or a path you specify. If the downloading job has a dependency on the uploading job, you are guaranteed the artifact exists before the download starts.

The edge is what guarantees the artifact exists before the download is attempted.

The critical distinction:

Caches are ephemeral shortcuts. Artifacts are outputs you decided to keep.

The workflow (copy this).

Here is the procedure to build the complete artifact for this lesson. Work through it step by step.

1. Create the workflow file

In your repository, create. This is where the entire workflow lives.

2. Define the trigger

This fires on every push to main and on every PR. It's the standard dual trigger for CI.

3. Write the test job with a matrix

Note what this produces:
Six combinations minus one excluded = five jobs.
so all five run to completion even if one fails, useful while you're learning cross platform behavior.
The job name uses matrix variables so each job has a readable label in the UI.

4. Add a cache step before your install step

The line is optional but useful, it lets you reference in a later step if you want to log or conditionally skip work. The path here is the npm global cache directory. On Ubuntu this is; on Windows it resolves similarly. (Verify with if you need to be certain for your environment.)

5. Add a run step

That's the whole test job. The matrix handles the rest.

6. Write the build job

This job runs after the test matrix completes, builds a production artifact, and uploads it.

means this job only starts after all test matrix jobs have passed. If any matrix combination failed, this job is skipped. The artifact is named and stored for seven days (adjust to your project's needs; check current docs for the default).

7. Write the deploy job

This job downloads the artifact and simulates a deploy. In a real pipeline, this is where you'd push to a host or copy files to a server.

Notice: this job does not need or. It only needs the artifact. That's the whole point, the build happened once in build, the artifact was preserved, and deploy consumes it without repeating the work.

8. Commit and push

Push this to a branch and open a PR. Watch the Actions tab. You should see:
Five matrix jobs run in parallel under test.
The build job appears after all five complete.
The deploy job appears after build.
On the second push (even a trivial commit), the matrix jobs should show cache hits and install faster.

Produce the artifact.

Here is the complete workflow file to copy into:

Proof points to verify

After the first run completes:
Matrix shape: In the Actions UI, the test job should show five checkmarks (six combinations minus the excluded one). Each has a distinct name like "Test (Node 18 / ubuntu latest)".
Cache miss on first run: Click into one of the test jobs and expand the "Cache npm dependencies" step. It should say something like "Cache miss" or "Cache not found." The install step runs fully.
Cache hit on second run: Push a trivial change (add a blank line to README). The matrix fires again. This time the cache step says "Cache hit." The install step either skips or runs dramatically faster.
Artifact handoff: In the build job, expand "Upload build artifact." It should show the files uploaded. In the deploy job, "Download build artifact" retrieves them. The step proves the files are there without a checkout or build step.
Excluded combination absent: Confirm there is no "Test (Node 22 / windows latest)" job anywhere in the run.

Pitfalls.

Pitfall 1: Caching the wrong path

The path in your cache step must match where the tool actually stores packages. For npm, the global cache  is the right target, it's what reads from. If you cache node modules directly, you'll run into cross OS compatibility problems (native binaries compiled for Linux won't work on Windows) and you'll also cache devDependencies that shouldn't cross environments.

Fix: Use the tool's own cache directory, not your project's install target. For pip it's, for Maven it's, for Go it's. When in doubt, run the tool with verbose output locally and look for "cache dir" in the output.

Pitfall 2: A cache key that's too broad

Using means every branch, every OS, and every dependency set will try to share the same cache entry. You'll restore stale caches and get mysterious failures.

Fix: Always include runner.os in the key. Always include the lockfile hash or an equivalent fingerprint. The pattern is the standard for a reason.

Pitfall 3: A cache key that's too specific

Using means every commit gets a unique key and the cache never hits.

Fix: The key should fingerprint the inputs to the install step (the lockfile), not the run itself. The git SHA belongs in artifact names, not cache keys.

Pitfall 4: Treating an artifact as a cache

An artifact is not a speed optimization, it's a deliberate output. If you upload your node modules as an artifact so you can download it in a later job instead of running, you're doing two things wrong: artifacts count against your storage quota and have a retention period; and you're coupling jobs to each other's install state, which creates fragility.

Fix: Use for speed. Use for outputs you need to keep, audit, or pass between jobs as a product of work (a compiled binary, a test report, a dist folder). Ask yourself: "Would I be sad if this vanished tomorrow?" If yes, artifact. If no, cache.

Pitfall 5: hiding cross platform bugs

The default cancels remaining matrix jobs when one fails. If your Ubuntu jobs finish first and fail, you'll never learn whether Windows also fails.

Fix: During active cross platform debugging, set. In a stable pipeline where you just want fast feedback, the default is fine. Make the choice intentionally.

Pitfall 6: waiting for the slowest matrix job

When you write, Actions waits for every job in the test matrix to succeed. If your Windows build is consistently twice as slow as Linux, your overall pipeline is gated by Windows. This is often the right tradeoff (you need all platforms to pass), but it's worth knowing so you're not surprised.

Fix: If you only want to gate the build on a subset of the matrix, consider splitting the matrix into two jobs, a fast "smoke test" matrix and a slower "extended" matrix, and only needing the fast one for the build gate.

Pitfall 7: Hardcoding a language version in the build job

If your test matrix tests Node 18, 20, and 22, but your build job hardcodes Node 18, you might build with a version that your tests show is problematic.

Fix: Pick a specific version in the build job deliberately and comment why. Typically this is your LTS version. The matrix's job is coverage; the build job's job is producing the production artifact under known conditions.

Pitfall 8: Forgetting on the download job

If your deploy job does not have, it may try to run before the artifact exists, and the download step will fail with a confusing "artifact not found" error.

Fix: Always put on any job that downloads an artifact. The dependency graph is how you guarantee ordering.

Pitfall 9: OS path differences breaking cache paths

resolves correctly on Linux and macOS. On Windows runners, it also resolves (Actions handles this), but native binary packages in node modules are OS specific. If you cache node modules instead of the tool cache, and then try to use that cache on a different OS, you'll get binary compatibility failures.

Fix: Cache the tool's download cache, not the installed modules. Let do the install; it's fast when the cache hits.

Terms used.

Matrix strategy (strategy.matrix): A YAML block that causes a job to be instantiated once per combination of matrix values, each as a separate independent job running on its own runner.

Matrix variable: A key defined in the matrix block, accessible inside the job as. Used to parameterize, tool setup steps, and anything else that varies per combination.

exclude: A list of specific matrix combinations to remove from the cartesian product. Combinations in the exclude list are never scheduled.

include: A list of extra matrix entries to add, beyond those in the cartesian product. Used to add special combinations with unique properties.: A matrix level boolean (default: true). When true, a failure in any matrix job causes GitHub Actions to cancel remaining in progress matrix jobs for that workflow run.: A matrix level integer that caps the number of matrix jobs running simultaneously. Defaults to the account's concurrency limit.: The official action for caching arbitrary filesystem paths across workflow runs. Uses a primary key for exact matching and for prefix based fallback.

Cache key: A string that uniquely identifies a cache entry. A good cache key changes if and only if the cached content should change, typically by incorporating a lockfile hash.

Cache hit: When the restore step finds an entry whose key exactly matches the primary key. The cached directory is restored and no new save happens at the end of the run.

Cache miss: When no entry matches the primary key. The restore step falls through to (partial hit) or restores nothing (full miss). At the end of a successful run, the directory is saved under the primary key.: A list of key prefixes tried in order when the primary key misses. The first prefix that matches any stored entry wins. Provides graceful degradation when the lockfile changes.

hashFiles: A built in Actions expression function that produces a stable hash of one or more files (supports glob patterns). Used in cache keys to fingerprint dependency files.: The official action for storing files from a job as a named artifact, scoped to the current workflow run. Uploaded files persist past the end of the job.: The official action for retrieving a named artifact (uploaded earlier in the same run) into a job's filesystem.

Artifact: A named, durable file output from a workflow run. Intended for consumption by downstream jobs or by humans (via the Actions UI download). Distinct from a cache.

Retention period: How long an artifact is kept before GitHub automatically deletes it. Configurable per upload with. Check current documentation for the defaults and maximum.

Cache scope: The visibility boundary of a cache entry. Caches are visible to the branch that created them and to the default branch, but not across unrelated branches. A PR branch can read the base branch's cache but cannot write back to it (to prevent cache poisoning from forks).

Cache eviction: GitHub's process for removing old cache entries when storage limits are reached. Uses a least recently used (LRU) policy. Individual entries older than a rolling window without a hit are also eligible for eviction. Check current docs for the specific limits.

Going deeper.

This lesson introduced the three mechanical workhorses of practical CI. You now know how to test broadly with matrices, make repeat runs fast with caches, and pass deliberate outputs between jobs with artifacts.

The natural question that emerges is: what can touch these things, and who is allowed to do what? A matrix job that deploys to production should require secrets. An artifact containing a signed binary should come from a trusted job, not a fork. The build job that uploads to a cloud provider shouldn't need a permanent credential at all.

That's the subject of L06, Secrets, the GITHUB TOKEN, and Least Privilege Permissions: how secrets reach a workflow, how the built in GITHUB TOKEN works, why fork triggered runs are deliberately starved of secrets, and how to scope the token down to exactly what a given job needs. It's the first hardening rung, and it's where CI stops being just "fast" and starts being "trustworthy."

Before moving on, make sure you can answer these questions from this lesson:
Your matrix has 3 versions no 3 OSes. You exclude 2 combinations and include 1 extra. How many jobs run?
Your primary cache key misses because you added a new dependency. What does Actions do with set, and what does it do without them?
A colleague suggests uploading node modules as an artifact to skip in every downstream job. Why is this a bad idea compared to caching?
Job B needs the output of Job A. You want B to fail clearly if A's upload never happened. What do you write?

If you can answer all four cleanly, you're ready for L06.


Part 10. Secrets Permissions And The Github Token.

Secrets, the GITHUB TOKEN, and Least Privilege Permissions.
Security spine: How credentials reach your workflow, and why you should hand each job only the keys it actually needs.

Tier: Intermediate Lesson handle: Take a workflow that implicitly relies on a broadly scoped token, add an explicit block that grants only (plus exactly what a real step needs, e.g. ), store a credential as a secret and consume it without it appearing in logs, then show the run still succeeds, demonstrating least privilege in practice.

Intuition.

Imagine you manage a large office building. Every contractor who enters gets a master key card, because that was the default when the building opened and nobody changed it. The electrician fixing a single outlet can now open every storeroom, the server closet, the executive suite. Most contractors are trustworthy. But if any one of them drops a card, or if you hired a bad actor by mistake, the blast radius is the entire building.

A smarter facilities manager would issue limited cards: the electrician gets access only to the floor they're working on, and only for the duration of their shift. When the shift ends, the card expires.

GitHub Actions, out of the box, behaves like the first building manager. Every job receives a GITHUB TOKEN, an automatically minted credential, with a scope wide enough to do almost anything in the repository. That's convenient. It's also exactly the wrong default when you start thinking about security.

This lesson is about becoming the second building manager. You'll learn:
Where the GITHUB TOKEN comes from and what it can do by default.
How to lock it down with an explicit block.
How repository, organization, and environment secrets work and how they flow into a job.
Why fork triggered pull requests are deliberately starved of secrets.
The ways secrets can still leak even after you do everything right, and how to reduce that surface.

By the end you'll have a workflow that grants each job exactly the permissions it needs and nothing more.

What's actually happening.

The GITHUB TOKEN: an auto minted, short lived credential.

When a workflow job starts, GitHub's backend mints a short lived OAuth style token specifically for that run. It's stored in an environment variable called GITHUB TOKEN (and also available as secrets.GITHUB TOKEN in expressions). The token is scoped to the repository the workflow runs in, and it expires when the job finishes, you can't steal it and use it tomorrow.

The token's permissions, what it's actually allowed to do, come from two places:
The repository level default. In your repo's Settings becomes Actions becomes General, there's a slider: "Read repository contents and packages" vs. "Read and write permissions." The organization may set a policy that overrides this.
The key in your workflow YAML, which overrides the default for that workflow (or just one job, if you apply it at the job level).

When no key is present and the repo default is "read and write," your token has broad write access: it can push commits, create releases, comment on issues, delete packages. That's the master key card.

The repo wide default is only used when the workflow says nothing; a job level block always wins.

The permissions map.

The key accepts a map of scope names to access levels (read, write, or none). The full list of scopes includes things like:

Always verify the current scope list in the GitHub docs, the list grows as new features are added.

Setting or is a shorthand that sets every scope to read or write respectively. The useful thing about the map form is that you can be surgical: plus and none for everything else.

When you specify any scope explicitly, all unmentioned scopes are automatically set to none. That's the safe default: if you say, you haven't accidentally left open.

Where permissions: lives: workflow level vs. job level.

The pattern above is the recommended structure: set the most restrictive baseline at the top of the file, then explicitly elevate exactly the jobs that need more.

Repository, organization, and environment secrets.

Secrets are encrypted key value pairs. They live at three levels:

Repository secrets are the most common. You add them in Settings becomes Secrets and variables becomes Actions. They're available to all workflows in that repository.

Organization secrets live at the organization level and can be scoped to all repos, selected repos, or repos matching a policy. Useful for shared credentials, a shared Docker Hub login, a Slack webhook.

Environment secrets are attached to a named environment (e.g., production, staging) and are only available when a job explicitly targets that environment with. This lets you keep production credentials completely inaccessible to jobs that don't need them. You'll use environments heavily in L08 when you add approval gates.

In your workflow YAML, you access any secret via. GitHub masks the value in logs, if it appears in stdout it's replaced with. This masking happens for repository, organization, and environment secrets, and also for the GITHUB TOKEN.

The fork firewall.

Suppose someone forks your repo and opens a pull request. The pull request event fires. Does that contributor's job get access to your secrets?

No, and this is deliberate.

When a workflow is triggered by a pull request event from a fork, the GITHUB TOKEN has read only permissions and no repository secrets are available, regardless of what your block says. The reason is obvious once you say it out loud: a random contributor could open a PR that adds a step like and exfiltrate your credentials to their own server.

This is why CI workflows for open source projects follow a specific pattern: the pull request trigger handles build and test (no secrets needed), and a separate pull request target trigger, which runs in the context of the base repo, with access to secrets, is used only when human review has already been completed. L09 covers this threat in more detail. For now, remember: fork PRs cannot touch your secrets, and that is a feature.

The one exception is the GITHUB TOKEN itself: even in fork PRs it exists, but it only has read permission on public repositories and effectively no useful permissions on private ones.

Forked PRs get a read only token and zero secrets, no matter what the block requests.

How secrets are injected.

When you reference in a step, GitHub's runner injects the value as an environment variable or directly into the field you referenced, just before the step runs. The value never touches your workflow YAML file on disk, it's resolved at runtime by the runner daemon.

The value is resolved and injected at the last possible moment, then scrubbed from anything the runner echoes back.

The same pattern applies when you pass a secret to an action via:

The action receives the value in its input parameters. It's the action author's responsibility not to print it, but the runner's log masking provides a safety net.

The workflow (copy this).

Here's the step by step procedure to harden an existing workflow.

Step 1: Identify what the workflow actually needs.

Before touching YAML, audit the jobs:
Does any step push a commit or tag? becomes
Does any step publish a package or container image? becomes
Does any step create a pull request? becomes
Does any step comment on an issue? becomes
Does any step only read code and run tests? becomes is enough; everything else none

Most CI workflows, build, lint, test, need nothing beyond. Deployment workflows need more, but only in the specific job that deploys.

Step 2: Add a restrictive baseline at the top.

At the top of your workflow file, add:

This single line ensures that any job not explicitly elevated can only read repository contents. Everything else, issues, pull requests, packages, is automatically none.

Step 3: Elevate individual jobs.

Find the jobs that genuinely need more. Add a job level block to those jobs only:

Step 4: Store external credentials as secrets.

For any credential that isn't the GITHUB TOKEN, an external registry password, a cloud API key, a Slack webhook URL, store it as a repository or environment secret:
Go to your repo becomes Settings becomes Secrets and variables becomes Actions becomes New repository secret.
Name it in SCREAMING SNAKE CASE (convention, not requirement).
Paste the value. GitHub encrypts it immediately; you can't retrieve it afterward, only overwrite it.

Step 5: Consume secrets safely in YAML.

Reference secrets only through the secrets context. Never hard code credentials, never echo them directly:

By passing the secret as an environment variable, you keep it out of the step's command string (which is visible in logs) and inside the environment (which is not logged).

If you must pass a secret as a command line argument, which is generally inadvisable, be aware that process listings  can expose it to other processes on the runner. Prefer environment variables.

Step 6: Verify the run still succeeds.

Push the change. Open the run in the Actions tab. Check:
The job that needs can still push the image.
A build/test job that only has still checks out code and runs tests.
The logs show wherever the secret value would appear.

If a job fails with a or "insufficient permissions" error after locking down, that's the permissions block catching a scope you missed. Add the missing scope to that specific job, don't raise the baseline.

Produce the artifact.

Here is a complete, realistic workflow that demonstrates least privilege. It runs on push to main, builds and tests the application, then, only on success, publishes a container image to the GitHub Container Registry. The test job has only read access; the publish job has exactly what it needs and nothing more.

Walk through the key decisions:
The top level block means any job that forgets to declare its own permissions is already in a safe state.
The publish job declares explicitly. No other job has it.
The notify job uses SLACK WEBHOOK URL from secrets. It arrives as an environment variable, not a command line argument. Even if curl logged its arguments, it only sees $SLACK WEBHOOK URL, already expanded but masked in the Actions log.
The publish and notify jobs are guarded by. A pull request from a fork cannot reach them even if the fork somehow had secrets (it doesn't).

Pitfalls.

Pitfall 1: Forgetting to add permissions: and inheriting write all.

Symptom: The workflow works fine; no one realizes it's running with broad write access.

Fix: Add a block to every new workflow file, even if you write it as as a starting point. Making it explicit means future readers (and auditors) can see what was intended.

Pitfall 2: Printing a secret with echo or run.

Symptom: Logs show, it looks safe. But the secret was still resolved and passed to echo; any process that captures stdout, any log shipper, any artifact upload that includes raw logs can potentially capture it. The masking is a last resort safety net, not a license to print secrets.

Fix: Never reference inside a command string. Pass secrets as environment variables and let the program read them from the environment.

Pitfall 3: Storing secrets in plaintext in the repo.

Symptom: Someone commits a file or hardcodes a key in a config file "just for testing."

Fix: Store credentials in GitHub's secrets UI, never in the repository. Add to. Run or similar tooling in CI to detect accidental commits.

Pitfall 4: Expecting secrets to be available in fork pull requests.

Symptom: An open source contributor's CI run fails with authentication errors. The workflow references secrets.NPM TOKEN for a step that all contributors need.

Fix: Redesign the workflow so that fork safe jobs (build, unit test) don't require external credentials. If you genuinely need a secret for a step that also runs on fork PRs, consider restructuring to a pull request target pattern, but only after understanding the security implications (see L09). In most cases, the better answer is to make the fork triggered step credential free.

Pitfall 5: Elevating the whole workflow instead of one job.

Fix: Keep the workflow level block at (or as a starting ceiling). Put elevated permissions on the job that needs them.

Pitfall 6: Using GITHUB TOKEN to push commits that trigger more workflows.

Symptom: A workflow pushes a commit using GITHUB TOKEN. The push doesn't trigger other workflows. This is confusing but intentional, GitHub deliberately breaks the cycle to prevent infinite loops.

Fix: If you genuinely need a commit push to trigger downstream workflows, use a Personal Access Token (PAT) or a GitHub App token stored as a secret. Be thoughtful: this is a powerful capability and the resulting trigger chain can be hard to reason about.

Pitfall 7: Rotating or deleting a secret mid run.

Symptom: A run that started before a secret was rotated fails partway through with an authentication error, because the value was already resolved at run start and is now invalid.

Fix: This is expected behavior. When rotating credentials, wait for in flight runs to finish, rotate the secret, then re trigger if needed. For long running jobs, design the workflow so credential using steps happen early.

Pitfall 8: Confusing GITHUB TOKEN with a PAT.

Symptom: A workflow tries to push to a different repository using secrets.GITHUB TOKEN and gets a 403.

Fix: GITHUB TOKEN is scoped to the current repository only. It cannot access other repositories, create apps, or perform account level operations. For cross repo operations, create a PAT or GitHub App installation token with the appropriate scopes and store it as a secret.

Terms used.

GITHUB TOKEN
An automatically minted, short lived OAuth like token created by GitHub for each workflow job. It is scoped to the repository the workflow runs in and expires when the job ends. Available as secrets.GITHUB TOKEN in expressions and as the GITHUB TOKEN environment variable.

permissions: block
A YAML key that overrides the default token permissions for a workflow or a specific job. Specifying any scope sets all unmentioned scopes to none. Can appear at the workflow level (applies to all jobs) or at the job level (applies to that job only, overriding the workflow level).

scope
A named capability that the block controls, for example contents, packages, issues. Each scope can be set to read, write, or none.

repository secret
An encrypted key value pair stored in a repository's Settings becomes Secrets. Available to all workflows in that repository via secrets.SECRET NAME.

organization secret
An encrypted key value pair stored at the organization level. Can be scoped to all repositories, selected repositories, or a policy matched set. Available via the same secrets.SECRET NAME syntax.

environment secret
An encrypted key value pair attached to a named GitHub environment (e.g., production). Only available to jobs that declare. Provides an extra layer of isolation for sensitive production credentials.

secrets context
The expression namespace in GitHub Actions. Values in this context are masked in logs.

log masking
GitHub's runner replaces any occurrence of a secret's value in job logs with. It is a last resort safety net, not a substitute for avoiding printing secrets.

fork firewall
The behavior where workflows triggered by a pull request event from a forked repository receive a read only GITHUB TOKEN and no access to repository secrets, preventing credential exfiltration by contributors.

least privilege
The security principle of granting a subject (a job, a user, a process) only the minimum permissions it needs to do its work, and nothing more.

PAT (Personal Access Token)
A user generated token with configurable scopes that can be used in place of a password for GitHub API and git operations. Unlike GITHUB TOKEN, a PAT is long lived and user owned, so it requires careful management and rotation.

Going deeper.

This lesson introduced the security concepts that protect your workflow at runtime. There are two natural directions to go deeper.

Within this rung, tighten secrets hygiene further:
Enable "Require approval for all outside collaborators" in your repository's Actions settings. This puts a human gate before any fork PR can run workflows at all.
Audit your existing workflows for broad blocks using a tool like zizmor or Semgrep's Actions ruleset.
Understand that the GITHUB TOKEN's default permissions can be changed organization wide in your org's Settings becomes Actions becomes General. Locking the org default to read only forces every workflow to be explicit, a strong baseline.

The next rung, keyless deploys with OIDC:

The GITHUB TOKEN solves the problem of authenticating to GitHub itself, but you still have to store long lived cloud credentials as secrets when deploying to AWS, Azure, GCP, or similar. Those secrets are exactly the "master key cards" you've been trying to eliminate. The solution is OIDC (OpenID Connect): instead of storing a key, your workflow proves who it is, "I am the publish job in the main branch of ", and the cloud provider mints a short lived, scoped token on the spot. No stored secret, no rotation burden, no blast radius if someone exfiltrates the token.

That's L08: Keyless Deploys, OIDC, Environments, and Approval Gates. Before you get there, L07 covers reusable workflows and composite actions, the DRY tools that let you share these hardened patterns across many pipelines without copy paste rot.


Part 11. Reusable Workflows And Composite Actions.

DRY Pipelines: Reusable Workflows and Composite Actions.
Stop copying YAML: The two mechanisms GitHub Actions gives you to share pipeline logic across repos and jobs, and how to choose between them.

Tier: Advanced Lesson handle: Extract a repeated build and lint sequence into both a composite action (action.yml with inputs/outputs) and a reusable workflow (workflow call with declared inputs and secrets), then have a caller workflow invoke each, and write a short note on when you'd reach for one versus the other.

Intuition.

Picture a construction company that builds dozens of houses a year. Early on, every crew reinvents the same framing sequence, measure, cut, nail, inspect, slightly differently each time. When a code violation surfaces on one house, you have to track down every crew that did it their own way and retrain them all. The fix is obvious: write a standard procedure card. Now every crew runs the same steps in the same order. One update to the card fixes every future house.

GitHub Actions pipelines rot the same way. You add a lint and build job to your first repo. Then your second. Then your third. Eighteen months later, Node version pinning is stale in repo one, the cache key changed in repo two, and nobody remembers what repo three was doing differently. A security patch to your build toolchain now means hunting across a dozen YAML files.

The solution is the same: extract the shared logic into a named, versioned thing that callers invoke by reference. GitHub Actions gives you two distinct "procedure card" mechanisms:
Composite actions, a bundle of steps packaged behind a single line. The steps run inline in the caller's job, on the caller's runner. Think of it as a reusable step sequence, not a separate job.
Reusable workflows, an entire callable workflow triggered via workflow call. The runner spins up a fresh, separate job (or jobs) and returns outputs when done. Think of it as calling a function that runs in its own environment.

They look similar from the outside but behave very differently on the inside. Getting that distinction right is the whole lesson.

A composite action expands into the same job; a reusable workflow spins up a separate one and hands back outputs when it's done.

What's actually happening.

Composite actions in detail.

A composite action lives in a repository as a file called action.yml (or action.yaml) at a path you choose. Conventionally, if you want the action to live at the repo root, action.yml goes at the root. If you're storing multiple actions in one repo, each action gets its own subdirectory (e.g. ).

The action.yml file has a defined schema:

Several things are worth understanding precisely here:

The declaration is what makes this a composite action rather than a JavaScript or Docker action. It tells the runner to execute the listed steps inline.

Every run step inside a composite action must declare a shell. This is a footgun beginners hit immediately, if you omit, the action will error. In a regular workflow, the shell is inherited from the runner's defaults; inside action.yml, there is no such inheritance, so you must be explicit every time.

Inputs are accessed as, not, that latter form is for workflow dispatch. Inside action.yml, inputs is a dedicated context scoped to this action.

Outputs require a value expression pointing to a step output via. The step that sets that output must have an field. This is how you surface data from inside the action back to the caller.

The composite action runs in the caller's job. This is crucial. It shares the same working directory, the same environment variables, the same runner filesystem, and, importantly, the same GITHUB TOKEN and secrets that the calling job has. There is no isolation boundary.

When a caller does this:

Those steps expand inline into the job's step list. The runner executes them exactly as if they'd been written directly in the workflow file. No new runner is allocated. No job boundary is crossed.

Reusable workflows in detail.

A reusable workflow is a regular file that declares workflow call as one of its triggers:

When a caller invokes this workflow with, GitHub provisions an entirely new set of jobs. Those jobs run in their own environment, completely separate from the caller's job. The caller's job waits for the called workflow to complete, then reads any declared outputs.

Secrets must be explicitly declared in the called workflow's on.workflow call.secrets block, and they must be explicitly passed by the caller, unless you use, which passes all of the caller's secrets to the called workflow automatically. is convenient but reduces auditability, you can no longer tell from the called workflow which secrets it actually uses.

Inputs have types: string, boolean, and number are the supported types for workflow call inputs. This is stricter than composite action inputs, which are always strings. Declaring types lets GitHub validate values at trigger time.

Outputs are declared at the workflow level, referencing job outputs, which themselves reference step outputs. The chain is: step sets $GITHUB OUTPUT becomes job declares referencing step becomes called workflow declares referencing job. Three layers of indirection, but each layer is just a passthrough.

Three passthroughs, no shortcut, each layer just relays the one below it.

The called workflow's jobs run on their own runners. You specify inside the called workflow just like any normal workflow. The caller has no control over which runner is used, that's encapsulated inside the reusable workflow. This is both a feature (callers don't need to know the details) and a constraint (you can't override runner selection from the caller side without an explicit input for it).

The key architectural difference.

The mental shortcut: composite action = reusable steps, reusable workflow = reusable jobs.

Versioning and publishing.

Both mechanisms live in a Git repository and are referenced by ref, a tag, branch, or commit SHA.

For composite actions, the syntax is:

Where is the directory containing action.yml (omit the path if action.yml is at the repo root).

For reusable workflows, the syntax is:

Using a tag like lets you publish breaking changes as while existing callers stay on. Using means callers always get the latest, which is convenient but risky, a breaking change in the shared workflow breaks all callers immediately.

A common convention: use a major version tag  that you move forward with non breaking updates, and cut a new major version tag for breaking changes. This is what most public actions on the marketplace do.

For internal org wide workflows, many teams reference a pinned SHA for security (see Rung 9) or use a short lived branch ref with mandatory code review before merging.

The workflow (copy this).

You'll build three files: a composite action, a reusable workflow, and a caller workflow that invokes both. The caller simulates what a real consuming repository would do.

Step 1, Create the shared actions repository structure.

If you're working in your own test repo, create this directory layout:

Step 2, Write the composite action.

Create action.yml at the repo root:

Step 3, Write the reusable workflow.

Create:

Step 4, Write the caller workflow.

In your consuming repository (or the same repo for testing), create:

Step 5, Push and observe.

Push both repositories, then open the Actions tab of the consuming repo. You should see:
as a single job with all steps from action.yml expanded inline.
as a job node in the graph that, when clicked, shows logs from the called workflow's runner.
deploy waiting on to finish before it starts.

Note how the two "build and lint" jobs look different in the UI, the composite one is a normal job with many steps; the reusable one is a distinct, nested box that represents the called workflow's entire execution.

Produce the artifact.

Below are the three complete skeletons. Fill in the real package script names and paths for your project, swap with your actual repo, and pin to a real tag.

Composite action skeleton (action.yml).

Reusable workflow skeleton.

Caller workflow skeleton.

Decision note (write this in your own words as part of the exercise).

After you've run both, write a 3, 5 sentence note capturing:
Which mechanism caused less friction to set up for your specific use case?
What would break if you needed to run lint and build on different runners (e.g., lint on Ubuntu, build on macOS)?
If a downstream job in the caller workflow needs to read an environment variable that your shared logic sets, which mechanism supports that, and which doesn't?

These questions have concrete answers, and writing them out cements the distinction far better than just reading about it.

Pitfalls.
Forgetting in composite actions.

Symptom: or the step silently does nothing.

Fix: Every run step inside action.yml must have (or for Windows). There is no default. Add it to every run step without exception.
Referencing secrets inside a composite action directly.

Symptom: You try to use inside action.yml steps, it silently expands to an empty string.

Why it happens: Composite actions do not have direct access to the secrets context. Secrets must be passed in as inputs.

The secret only reaches the action if the caller passes it as an input, the action can't reach into secrets itself.

Fix: Declare the secret as an input (mark it and treat empty as "not provided") or pass it via an environment variable from the caller.
Confusing workflow call input types.

Symptom: You pass a boolean input as the string but the called workflow treats it as truthy based on string comparison, not boolean logic. Or you try to use a boolean input in a bash run step and get unexpected behavior.

Why it happens: YAML and shell treat booleans differently. A workflow call input typed as boolean is a real boolean at the Actions expression level, but when interpolated into a shell it becomes the string or.

Fix: In conditions, use the input as a boolean expression. In scripts, be explicit about string comparison.
Trying to pass environment variables from a reusable workflow back to the caller.

Symptom: Your reusable workflow sets $GITHUB ENV or writes to the step summary. You expect those to be visible in the calling job. They aren't.

Why it happens: The reusable workflow runs in a completely separate job (or set of jobs) on a separate runner. The runner's environment is not shared with the caller. $GITHUB ENV only persists across steps within the same job on the same runner.

Fix: Surface any data you need to cross the job boundary as declared outputs. The chain is: step becomes $GITHUB OUTPUT becomes job becomes workflow becomes caller. There is no shortcut; environment state does not cross job boundaries.
Using a branch ref  for shared actions in production.

Symptom: A change merged to main in your shared actions repo immediately breaks all consuming pipelines.

Why it happens: always points to the latest commit. Any merge, including an accidental one, instantly affects all callers.

Fix: Tag releases (v1, v2) and reference tags in callers. Move the tag forward only after testing. For security conscious teams, pin to the specific commit SHA instead, see Rung 9 for why.
Deeply nesting reusable workflow calls.

Symptom: You call a reusable workflow, which calls another reusable workflow, which calls another. At some depth, GitHub refuses to run it.

Why it happens: GitHub enforces a maximum nesting depth on reusable workflow calls to prevent infinite recursion. The exact limit is documented in GitHub's official docs, check current documentation, as it has changed across platform versions.

Fix: Flatten your abstraction hierarchy. If you find yourself needing deep nesting, the logic you're sharing is probably better expressed as a composite action (which can be called from within a reusable workflow without adding to the nesting depth counter).
The audit trap.

Symptom: You use for convenience, and six months later nobody knows which secrets the called workflow actually uses. A rotation misses one because no one knew it was in scope.

Why it happens: is a blanket pass through. It's convenient, but it makes the secret surface area invisible at the call site.

Fix: Prefer explicit secret declarations in both the called workflow and the caller for anything production facing. Reserve for internal tooling where auditability is less critical. Always document in the called workflow's description which secrets it consumes.

Terms used.

composite action
An action whose action.yml declares and provides a list of steps. Those steps run inline in the caller's job, on the caller's runner. The basic unit of step reuse in GitHub Actions.

reusable workflow
A workflow file that declares workflow call as one of its triggers. It can be invoked by other workflows using in a job definition (not a step). It runs as one or more separate jobs on their own runners.

action.yml
The metadata file that defines a GitHub Action. It declares the action's name, description, inputs, outputs, and how it runs (composite, JavaScript, or Docker). Must be named action.yml or action.yaml.

workflow call
The trigger event that marks a workflow as callable. Only workflows with in their trigger list can be invoked as reusable workflows.

inputs (action)
Named parameters declared in action.yml and accessed inside the action's steps as. Always string typed.

inputs (workflow call)
Named parameters declared under on.workflow call.inputs. Typed as string, boolean, or number. Accessed inside the called workflow as.

outputs (action)
Named values declared in action.yml under, with a expression referencing step outputs. Accessed by the caller as.

outputs (reusable workflow)
Named values declared under on.workflow call.outputs, referencing job outputs. Accessed by the caller as.

A shorthand in the caller that passes all of the caller's available secrets to the called workflow without listing them individually. Convenient but reduces auditability.

The declaration in action.yml that designates an action as composite, meaning its steps run as a sequence in the caller's environment rather than in a separate process or container.

major version tag
A git tag like v1 or v2 that conventionally tracks the latest non breaking release of a shared action. Callers reference this tag to get updates automatically while maintaining a stable interface.

$GITHUB OUTPUT
The file based mechanism for passing key value pairs from one step to subsequent steps in the same job. Written with. Does not cross job boundaries.

three layer output chain
The pattern for surfacing a value from a step inside a reusable workflow to the calling workflow: step writes to $GITHUB OUTPUT becomes job declares referencing the step becomes called workflow declares referencing the job becomes caller reads via.

Going deeper.

You now have the two reuse primitives: composite actions for step bundles, reusable workflows for job bundles. The natural next question is what happens when those reusable workflows need to deploy to real cloud infrastructure, and how you avoid putting long lived cloud credentials into your repository secrets at all.

Rung 8, Keyless Deploys: OIDC, Environments, and Approval Gates picks up exactly here. You'll configure a reusable deploy workflow that mints a short lived OIDC token trusted by AWS, GCP, or Azure, and pair it with a protected environment that gates the deployment behind required reviewers. The combination of reusable workflows (Rung 7) and OIDC (Rung 8) is the foundation of a modern, secure, auditable deploy pipeline.

Before moving on, make sure you can answer these without looking:
Why does every in a composite action need an explicit?
What is the three layer chain that gets a value from a step inside a reusable workflow to a job in the calling workflow?
If you need to run lint on Ubuntu and build on macOS as separate jobs in shared logic, composite action or reusable workflow, and why?
What is the trade off between and explicit secret declarations?

If any of those are fuzzy, re read the corresponding section before moving to Rung 8, OIDC builds directly on the reusable workflow pattern, and you'll need it to be solid.


Part 12. Oidc Environments And Approvals.

Keyless Deploys: OIDC, Environments, and Approval Gates.
Stop storing cloud keys: Configure OIDC so GitHub mints a short lived token your cloud trusts, then gate the deploy behind a protected environment that requires a human to approve.

Tier: Advanced Lesson handle: Configure a protected production environment with a required reviewer, wire a deploy job to that environment, and replace a stored cloud secret with an OIDC token exchange ( plus a cloud side trust policy scoped to the environment), then trigger a deploy and show it pausing for approval before assuming cloud credentials with no long lived key stored anywhere.

Intuition.

Imagine you are the security guard at a government building. The old system hands every contractor a physical master key, if they lose it, or if someone picks their pocket, that key works until you manually revoke it. You have no way of knowing whether the person using the key is the original contractor or a thief. You issued the key weeks ago and have no record of what it opened since.

The new system works differently. When a contractor arrives, they present a photo ID badge issued by a trusted authority, the staffing agency. You call the agency, they confirm the badge is valid and that this particular contractor is authorized to enter the server room on this specific day for this specific project. You issue a temporary visitor pass that expires in one hour and is stamped with the room numbers they can enter. When the hour is up, the pass is worthless. There are no master keys to steal.

OpenID Connect (OIDC) is the new system. GitHub is the staffing agency. Your cloud provider is the security guard. The temporary visitor pass is the short lived access token. The stamped room numbers are the claims, repo name, branch, environment, that scope exactly what the token can do.

The other half of this lesson is the approval gate. Even with a perfectly secure key system, you probably want a human to confirm that deploying to production right now is intentional. GitHub Environments are the mechanism: you declare a production environment with required reviewers, and any job that targets that environment pauses and sends a notification. Nobody gets a visitor pass until a reviewer clicks Approve.

Together, OIDC eliminating long lived secrets, environments gating the deploy with human sign off, you get what the security community calls defense in depth: the credentials are safe even if the workflow file is compromised, and the deploy still requires deliberate human intent.

What's actually happening.

The OIDC handshake in detail.

When a workflow job runs and has permission, GitHub's OIDC provider generates a JSON Web Token (JWT) and makes it available to the runner via the ACTIONS ID TOKEN REQUEST URL and ACTIONS ID TOKEN REQUEST TOKEN environment variables. Actions like and call that endpoint on your behalf, receive the JWT, and then exchange it with the cloud provider.

The JWT is signed by GitHub and contains claims, structured assertions about the context of the run:

The cloud provider, AWS, GCP, Azure, or others, has been configured ahead of time to trust the GitHub OIDC issuer. When it receives the JWT, it:
Verifies the signature against GitHub's published public keys (available at the OIDC discovery URL).
Checks the claims against the trust policy you configured. A trust policy says something like: "I will issue credentials to any token from token.actions.githubusercontent.com where sub equals."
If the claims match, it mints a short lived credential, an AWS session token, a GCP access token, scoped to the IAM role or service account you specified.

That credential expires automatically. No rotation scripts. No secret stored in GitHub. No blast radius if someone exfiltrates the workflow file, the JWT they see in logs has already expired, and future JWTs will only be issued to the real runner in the real context.

The cloud never receives a password, it verifies a signed, self expiring claim.

Why the sub claim and environment claim matter so much.

The sub claim is the primary scoping handle. Its format depends on the trigger:
Pull request (no environment):
Push to main (no environment):
Job targeting an environment:

If you configure your cloud trust policy to only accept sub values ending in, then a workflow job that does not target that environment, even in the same repo, cannot assume those credentials. A developer who adds a rogue deploy step to a different job will get a 403. The environment claim is both an approval gate and a credential scope.

Only a job that actually targets the production environment produces a sub claim the trust policy accepts.

Environments: how GitHub models them.

A GitHub Environment is a named deployment target you declare in the repository settings (Settings becomes Environments). Each environment can have:
Required reviewers: one or more people or teams who must approve before a job targeting the environment is allowed to proceed.
Wait timer: a mandatory delay (e.g., 10 minutes) after approval before the job starts, giving you a window to abort.
Deployment branch rules: restrict which branches can deploy to this environment. Only main can deploy to production.
Environment secrets: secrets scoped to this environment, visible only to jobs that target it and have been approved.

When a job declares, GitHub pauses that job before it runs any steps. It sends a notification to required reviewers. The job sits in a waiting state. Once a reviewer approves (or the wait timer expires), the job proceeds. The approval event is recorded in the deployment history, a permanent, auditable log of who approved what and when.

The job's steps do not run at all until it leaves the Waiting state, a rejected approval never touches the cloud.

The permission.

By default, jobs have no ability to request an OIDC token. You must explicitly grant it:

This follows the least privilege pattern from L06. You are granting exactly the permission needed, the ability to call the OIDC token endpoint, and nothing more. Without this, any attempt to fetch a token will receive a 403 with a message about insufficient permissions.

Note that is usually required alongside it because most deploy workflows need to check out code. Always declare both explicitly rather than relying on defaults.

The cloud side setup (the part that happens outside GitHub).

OIDC requires a one time trust configuration in your cloud provider. This is outside the workflow file but is the prerequisite for the whole scheme. The details differ by cloud:

AWS: You create an IAM OIDC Identity Provider pointing to. You then create an IAM role with a trust policy that allows when the sub claim matches your repo and environment. You pass the role ARN into the workflow (as a non secret variable, since it is not sensitive, it is just an address).

GCP: You create a Workload Identity Pool and Provider, configure the attribute mapping to surface GitHub claims, and then grant the identity (matched by the sub or other claims) the binding on a service account. The workflow uses to perform the exchange.

Azure: You create a federated credential on an App Registration, specifying the GitHub repo and environment as the trusted subject. The workflow uses with the client ID and tenant ID (non secret).

In every case, the cloud never receives a static password or API key from GitHub. The trust is established once, at the identity provider level, and then tokens are minted on demand.

The workflow (copy this).

This procedure walks you through the complete setup for a production deploy with OIDC and approval gates. We use AWS as the example cloud; the pattern is the same for GCP or Azure, only the action name and inputs change.

Step 1, Create the production environment in GitHub.
Go to your repository on GitHub.
Click Settings becomes Environments becomes New environment.
Name it production (exact spelling matters, it must match your workflow's key and your cloud trust policy's sub claim).
Under Deployment protection rules, check Required reviewers. Add yourself or your team lead.
Optionally add a Wait timer of 5, 10 minutes, useful for giving operators a window to abort after approving.
Under Deployment branches, select Selected branches and add main. This prevents any other branch from deploying to production even if someone approves.
Click Save protection rules.

The environment now exists with a gate. No job targeting it will run without a reviewer's click.

Step 2, Configure the cloud trust policy (AWS example).

In the AWS console or via IaC (Terraform, CloudFormation):
Navigate to IAM becomes Identity Providers becomes Add provider.
Choose OpenID Connect.
Provider URL:
Audience: sts.amazonaws.com (AWS specific; verify current docs for your cloud).
Click Get thumbprint, then Add provider.

Now create an IAM role:
IAM becomes Roles becomes Create role.
Choose Web identity as the trusted entity.
Select the OIDC provider you just created.
For Audience, choose sts.amazonaws.com.
Under Condition, add a condition on using StringEquals with value.
Attach whatever IAM policies the deploy needs (e.g., S3 write, ECS deploy). Scope them tightly.
Note the Role ARN, it looks like.

This role can only be assumed by a token whose sub claim exactly matches your repo and the production environment. A token from any other repo, any other environment, or a job not targeting an environment will be rejected.

Step 3, Store the role ARN as a repository variable (not a secret).

The role ARN is not sensitive, it is an address, not a credential. Store it as a repository variable (Settings becomes Secrets and variables becomes Actions becomes Variables tab) named AWS ROLE ARN. Using a variable rather than a secret means it will appear in logs, which is fine and actually helpful for auditing.

Step 4, Write the workflow file.

Create:

Step 5, Push to main and observe the gate.
Merge a change to main.
Navigate to Actions becomes find the running workflow.
The build job runs immediately.
The deploy job shows status Waiting with a yellow clock icon.
A notification goes to the required reviewer (email and/or GitHub notification).
The reviewer visits the run, clicks Review deployments, selects production, and clicks Approve and deploy.
If you set a wait timer, the job remains in Waiting for that duration even after approval.
The job starts. Observe the "Configure AWS credentials (OIDC)" step, it will log the role ARN it assumed and the session token expiry time. No key ID appears.
The deploy completes. The deployment record appears under the production environment in the repository's Environments panel with a green checkmark, the approver's name, and a timestamp.

Step 6, Verify the scope by trying to break it.

Add a second job that tries to assume the same role but does not target the environment:

This job will fail at the credential exchange step with an error from AWS, something like. The token's sub claim will be, which does not match the trust policy's required value of. The cloud rejected it automatically. Remove this probe job once you have confirmed the behavior.

Produce the artifact.

Below is a complete, annotated template you can drop into a real project. Fill in the items marked. The structure works for AWS; for GCP or Azure, swap the credentials action and its inputs.

GCP variant for the credential step.

The workload identity provider is a resource name like, not sensitive, stored as a variable.

Azure variant for the credential step.

All three Azure values are identifiers, not secrets, store them as variables.

Pitfalls.

Pitfall 1, Forgetting on the deploy job.

Symptom: The credential action fails immediately with a message like or a 403 when calling the token endpoint.

Fix: Add to the specific job (not just the workflow level, though the workflow level can provide it if the job doesn't override). Remember: if you declare a permissions block anywhere in the workflow, every undeclared permission drops to none. Always declare alongside.

Pitfall 2, Trust policy sub claim doesn't match.

Symptom: The credential exchange step reaches AWS/GCP/Azure but gets a 403 or AccessDenied. You see a message mentioning the token's claims.

Fix: Check what sub claim the token actually carries. You can decode it by adding a debug step:

Compare the actual sub value to what your trust policy expects. Common mismatches: a typo in the repo name, using instead of because the job doesn't have set, or a case mismatch in the environment name.

Remove this debug step before merging, it prints the raw JWT to logs.

Pitfall 3, Environment name mismatch between GitHub and the trust policy.

Symptom: The approve button appears, reviewer approves, job starts, but the credential exchange fails.

Fix: The name in the workflow YAML must exactly match the environment name in Settings and in the cloud trust policy's sub condition. Production and production are different strings. Choose a convention (lowercase is conventional) and be consistent across all three places.

Pitfall 4, Required reviewer is the person who triggered the deploy.

Symptom: The reviewer requirement appears to be bypassed, or GitHub tells you that the person who triggered the workflow cannot approve their own deployment.

What's happening: GitHub disallows self approval on required reviewer gates, the person who pushed the commit cannot be the sole required reviewer of their own deploy. This is intentional. You need at least one other reviewer, or a team that includes others.

Fix: Add a second person or a team as a required reviewer. For solo projects or very small teams, you may need to accept that the environment gate requires pairing up for production deploys, which is arguably the correct policy anyway.

Pitfall 5, Environment secrets not available.

Symptom: A secret you configured on the environment (not at the repository level) is empty in the deploy job, even though the job targets that environment.

Fix: Environment secrets are only available after the approval gate passes and the job starts. They are not available to jobs that do not target the environment. Double check that the job has set (not just pointing to a job that has it). The secrets are scoped to the job, not inherited transitively through needs.

Pitfall 6, Artifact not available to the deploy job.

Symptom: The step in the deploy job fails because the artifact isn't found.

What's happening: Artifacts uploaded by the build job are available to all other jobs in the same workflow run, but only after the upload step completes. If the build job is still running or failed, the artifact won't exist.

Fix: Make the deploy job (and any other upstream job). Also check that the artifact name is consistent between upload and download, using github.sha in the name, as in the template, is a reliable way to ensure uniqueness and consistency.

Pitfall 7, Treating the role ARN or workload identity provider as a secret.

Symptom: You stored the role ARN in a secret instead of a variable, and now it appears as in logs, making debugging the trust policy nearly impossible.

Fix: Role ARNs, Workload Identity Provider resource names, client IDs, tenant IDs, these are identifiers, not credentials. Storing them as secrets gains you nothing (they're not useful to an attacker without the ability to mint a valid JWT) and costs you debuggability. Use repository variables for these values.

Pitfall 8, Using pull request target without understanding the security implications.

Symptom: You want OIDC to work on pull requests from forks.

What's happening: pull request events from forks run without write access and cannot request OIDC tokens (by design, to prevent fork PRs from deploying to production). Some teams switch to pull request target to work around this, which runs in the context of the base repo and does have access, but it also runs untrusted code with that access if you check out the PR's code.

Fix: Do not use OIDC for deploying on pull requests from forks without a thorough security review. The approval gate on a protected environment is actually the better pattern here: merge to main first, then deploy. If you need preview environments for PRs, scope the cloud permissions extremely tightly and do not use the same role as production.

Terms used.

OIDC (OpenID Connect)
A standard identity protocol built on OAuth 2.0. In this context, GitHub acts as an OIDC provider, an authority that issues signed identity tokens (JWTs) asserting who is asking for access and in what context.

JWT (JSON Web Token)
A signed, base64 encoded token with a header, payload (claims), and signature. The payload contains structured assertions about the token's subject. The signature, made with the issuer's private key, lets any holder of the public key verify the token without calling back to the issuer.

OIDC claim
A key value assertion inside a JWT. GitHub populates claims like sub, repository, ref, environment, and job workflow ref. Cloud providers evaluate these claims against their trust policy to decide whether to issue credentials.

sub claim (subject)
The primary identity field in a JWT. GitHub sets this to a string that encodes the workflow context, e.g. Cloud trust policies usually filter on this field.

Trust policy
A cloud side configuration that declares which OIDC issuers and which claim values are allowed to assume a given role or service account. It is the cloud's half of the OIDC handshake.

Short lived credential
A cloud access token with a finite expiry (often one hour or less) issued after a successful OIDC exchange. It cannot be refreshed without another OIDC exchange. If exfiltrated, it expires on its own.

IAM role (AWS) / Service account (GCP) / App Registration (Azure)
The cloud identity that the OIDC token is exchanged for. The credentials issued are scoped to the permissions of this identity.

GitHub Environment
A named deployment target defined in repository settings. Environments can have required reviewers, wait timers, branch restrictions, and their own secrets. Jobs target environments with.

Deployment protection rule
A gate applied to a GitHub Environment. Types include required reviewers (one or more humans or teams must approve), wait timers (a mandatory delay), and branch restrictions (only certain branches can deploy here).

Required reviewer
A person or team configured on an environment who must click Approve before a waiting job is allowed to proceed. The approval is recorded in the deployment history.

Wait timer
An optional delay (configured in minutes) that starts after all required reviewers approve. The job remains in Waiting state for this duration before starting, giving operators a window to abort.

A GitHub Actions permission that grants the job the ability to call the OIDC token endpoint and receive a signed JWT. Without it, OIDC exchange is impossible. Must be declared explicitly; it is not included in the default permission set.

Environment secret
A secret stored on a specific GitHub Environment rather than at the repository or organization level. It is only available to jobs that target that environment and only after protection rules have been satisfied.

Deployment history
A per environment log in the GitHub repository showing every deployment: who triggered it, who approved it, which commit was deployed, and whether it succeeded.

action
An official AWS provided GitHub Action that performs the OIDC token request and STS AssumeRoleWithWebIdentity call, then sets the standard AWS credential environment variables for subsequent steps.

Workload Identity Federation (GCP)
Google Cloud's implementation of OIDC based credential issuance for external identity providers. Requires creating a Workload Identity Pool, a Provider, and attribute mappings.

Federated credential (Azure)
Azure Active Directory's mechanism for trusting external OIDC tokens. Configured on an App Registration and specifies the trusted issuer, subject, and audience.

Going deeper.

This lesson gave you the keyless deploy pattern: OIDC eliminates the long lived secret, and a protected environment adds the human gate. The two work together, OIDC alone still deploys immediately on push; the environment alone still uses a stored secret. Paired, they are the modern baseline for production deploys.

The next rung, L09: Hardening the Supply Chain, takes a step back and asks: what if the workflow itself is the attack surface? If an attacker can influence the workflow YAML, they may be able to craft steps that abuse OIDC to exfiltrate a credential before it expires, or inject commands through untrusted inputs like PR titles and commit messages. L09 covers pinning actions to immutable SHAs so a compromised third party action cannot suddenly start stealing tokens, neutralizing script injection from and similar expressions, and reasoning about why self hosted runners change the threat model significantly. Having secured the credentials in L08, L09 secures the code that uses them.

Some specific things worth reading before L09:
GitHub's OIDC documentation, the official docs list all available claims and describe the token format in detail. Claims like job workflow ref (which identifies the specific reusable workflow file, not just the repo) are powerful scoping handles that this lesson did not cover.
Your cloud provider's OIDC federation docs, AWS, GCP, and Azure all have detailed guides on configuring the trust policy with specific condition operators. The nuances of StringEquals versus StringLike matter: StringEquals requires an exact match; StringLike allows wildcards. Using StringLike with a too broad pattern (e.g., ) lets any repo in your org deploy to your production resources.
Environment deployment history, spend a few minutes navigating the Environments tab in a real repo to see how the approval record looks. The audit trail is part of the value proposition: you get a timestamped, person attributed record of every deploy decision, which matters in regulated industries and incident postmortems.
Deployment API, GitHub exposes the deployment state machine via its API. Tools like Heroku, Vercel, and Railway hook into this API to post deployment status back into the GitHub UI. Understanding the API helps when you want custom deployment integrations.


Part 13. Supply Chain Hardening.

Hardening the Supply Chain: Pinning, Injection, and Self Hosted Runners.
Defense built from understanding the attacks: A CI pipeline has write access to your code and credentials, treat it like the attack surface it is.

Tier: Expert Lesson handle: Audit a workflow for three vulnerability classes, a tag pinned third party action (repin to a full SHA), an untrusted input interpolated directly into a run step (refactor to pass it through env), and an over broad permissions/pull request target combination, fix all three, and write up why a self hosted runner would change your threat model.

Intuition.

Picture a software factory: raw materials come in one end, a signed, tested product ships out the other. You trust the machines, the tools, and the workers. Now imagine a stranger walks in through the loading dock, claims they are a certified inspector, and asks to use the welding torch unsupervised. The factory owner would want to see credentials pinned to a verifiable identity, not a business card that anyone could have printed.

Your GitHub Actions workflow is that factory. Every line is an outside contractor walking in the door. Every interpolated directly into a shell script is a stranger speaking commands through a microphone connected straight to the welding torch. And a self hosted runner is a machine that stranger can walk back to tomorrow, because it was never wiped clean.

The three vulnerability classes this lesson covers are not exotic CVEs. They are structural problems that arise from treating a build pipeline as "just automation" rather than as a security boundary:
Mutable action tags, pins to a tag. Tags can be moved. Yesterday's v4 and tomorrow's v4 can be completely different code.
Script injection, inside a block is user controlled input running directly in your shell.
pull request target + broad token, this trigger runs in the context of the base branch and receives the full GITHUB TOKEN, even when the PR comes from a fork you have never seen before.

Self hosted runners weave through all three because they change the blast radius: a compromised step on a GitHub hosted ephemeral runner dies with the VM; on a persistent self hosted runner, it may leave a backdoor.

What's Actually Happening.

Why Tags Are Not Pins.

A Git tag is a ref, like a branch. The owner of the repository containing that action can force push the tag to point at any commit, at any time, with no warning. When your workflow runs, GitHub resolves that tag to a commit SHA at the moment the job starts. If the tag has been silently moved to new code, whether by a malicious actor who compromised the action's repo, or by an honest author doing an in place patch, your workflow runs that new code.

A full 40 character commit SHA  is immutable. That exact tree of code is cryptographically identified by the SHA. If the upstream repo is deleted and re created with a different history, GitHub will refuse to check out that SHA because it no longer exists. This is not a guarantee of good code, you still must audit what you pinned, but it is a guarantee of identical code on every run.

GitHub's own Security Hardening guide recommends pinning to full SHAs for this reason. Tools like dependabot and automate the maintenance burden of keeping those SHAs up to date without reverting to mutable tags.

How Script Injection Works.

GitHub Actions templates evaluate expressions before the shell ever sees the block. The result is interpolated as a literal string. This means:

If a PR is opened with the title:

The rendered shell command is:

The attacker's curl runs in your CI environment, with access to every secret and environment variable the job has. This is not a hypothetical: real world supply chain attacks have used exactly this vector against open source projects, exfiltrating tokens and publishing tampered packages.

The title is templated in before the shell ever sees it, so quoting inside the title breaks out of the intended command.

The fix is indirection: never interpolate expressions into a block. Instead, assign the expression to an environment variable, and let the shell read the variable:

The shell now sees PR TITLE as data, not code. A title containing semicolons, backticks, or is just a string value. No injection is possible.

The pull request target Trap.

pull request target was introduced so that workflows could safely comment on pull requests from forks, a fork PR triggers pull request with a read only token and no secrets, which means it cannot post comments or update check statuses. pull request target solves this by running in the context of the target (base) repository, giving it write access and secrets.

The danger is the word "target." The code that runs is still yours, the workflow file from your base branch. But if that workflow checks out the fork's code and runs it, you have handed a stranger your write token. The classic mistake:

A malicious PR can modify package.json or any script to exfiltrate GITHUB TOKEN, which in this context has write access to the base repo.

The trigger's write token belongs to the base repo, but the code executing with it came from the fork.

The safe pattern separates the privileged and unprivileged parts into distinct jobs or workflows: a pull request workflow (no write token, no secrets) does all the code execution, then a pull request target workflow (write token, secrets) does only the privileged action (posting a comment, updating a status) using only pre computed artifacts, never by checking out or running fork code.

Self Hosted Runners: A Different Threat Model.

GitHub hosted runners are ephemeral VMs provisioned fresh for each job and destroyed afterward. Any malicious code a compromised step runs has a maximum blast radius of that single job's lifetime. Secrets may be exfiltrated, but no persistent access is left behind.

Self hosted runners are machines you operate. They may be:
Persistent, the same VM runs job after job. A compromised step can plant files, add cron jobs, or install backdoors that survive into future jobs (possibly for different repos or teams if the runner is shared).
Shared, a single runner fleet services multiple repositories or multiple teams. Lateral movement from one repo's job to another becomes possible.
Privileged, if the runner process has broad system permissions, a compromised step may escalate to affect the host OS, not just the workspace.

For public repositories especially, self hosted runners are a severe risk: any contributor can open a pull request, which (depending on your configuration) may trigger your workflow on your own machine, running untrusted code with whatever privileges your runner process has.

The mitigations are:
Ephemeral runners, provision a fresh runner VM per job (using runner orchestrators like the actions runner controller for Kubernetes, or cloud instance templates). The runner registers, runs exactly one job, and is destroyed.
Isolation, run jobs inside containers or VMs on the runner host, never directly on the host OS.
Separate fleets, never share a runner pool between public repos (untrusted PRs) and private repos or sensitive deploy workflows.
Least privilege runner identity, the runner process should have minimal OS permissions; cloud credentials should be scoped to what that runner's job type needs.

Org Level Policy.

GitHub allows organizations to restrict which actions workflows may use:
Allow all actions, no restriction (default for many orgs, highest risk).
Allow local actions only, workflows may only reference actions from within the same repo or actions created by GitHub itself.
Allow selected actions, an allowlist by owner, repo, or SHA pattern.

Pairing an allowlist with SHA pinning gives you the strongest posture: you approve a specific action at a specific revision, and any attempt to use something outside that list fails at queue time, before a single line of code runs.

The Workflow (Copy This).

This is the three fix audit procedure. Run it against any workflow file you are responsible for.

1. Identify all lines and classify their pin.

For each result, classify:

2. For every mutable tag, resolve it to a SHA and repin.

On the action's GitHub page, navigate to the tag in the releases or tags tab. Copy the full commit SHA shown for that tag. Then update your workflow:

The comment preserving the human readable version name is not optional niceties, it is how you know what to upgrade to next time.

3. Scan for expressions inside blocks.

More precisely, look for any step whose body contains:

For every hit, determine whether the interpolated value comes from a source a PR author could control:
github.event.pull request.title, controlled by PR author. Dangerous.
github.event.issue.body, controlled by issue author. Dangerous.
github.event.pull request.head.sha, controlled by PR author. Dangerous in, though if used as a git ref, the shell still receives it verbatim without injection risk as long as you quote correctly; using indirection is still the right habit.
github.sha, the SHA of the merge commit for the base branch. Low risk, but adopt the habit of using anyway.
secrets.MY SECRET, never interpolate secrets into blocks directly; use.

4. Refactor every dangerous interpolation through.

5. Audit every pull request target trigger.

For each result, verify:
Does the workflow check out any code? If so, is it explicitly the base SHA (github.sha or the ref of the base branch), never the fork head?
Does the workflow run any scripts, npm commands, or build steps against checked out code? If yes and the trigger is pull request target, this is almost certainly a vulnerability. Split it.
Is scoped to the minimum needed? A pull request target workflow that only needs to post a comment should have and nothing else.

6. Audit the top level block.

Every workflow file should begin with an explicit block. If it is absent, the workflow inherits the organization or repository default, which for many repositories is and for some legacy repos is.

If a job needs broader permissions than the rest, set permissions at the job level, not the workflow level.

7. Document your self hosted runner threat model (if applicable).

Answer these questions and record the decisions:
Are runners ephemeral (destroyed after one job) or persistent?
Are runners shared across repos or dedicated?
Do any public repositories trigger workflows on self hosted runners?
What OS level privileges does the runner process have?
Are jobs isolated inside containers or VMs on the runner host?

If any answer indicates a gap, address the highest risk gap first (public repo + persistent runner is the worst combination).

Produce the Artifact.

Below is a deliberately vulnerable workflow. Your task is to find and fix all three vulnerability classes, then add a written threat model note for the self hosted runner scenario.

The Vulnerable Workflow.

Vulnerabilities present:
and and, all tag pinned.
Three expressions interpolated directly into a block, script injection.
pull request target trigger with, checks out fork code with write token available; no block scoping the token.

The Fixed Workflow.

The write token and the fork's code never exist in the same job.

Threat model note, self hosted runners:
If we were to replace with a self hosted runner, the threat model changes in two important ways:
First, the runner persists. Even with the pull request trigger (no write token, no secrets), a compromised step could plant a backdoor file that affects future jobs on the same machine, including jobs from other workflows that do have secrets.
Second, if the runner is shared with privileged workflows (e.g., a deploy job that uses OIDC cloud credentials), lateral movement from a malicious PR to those credentials becomes plausible even though the two workflows have different token scopes.
Mitigations if self hosted runners are required: (a) use an ephemeral runner that provisions fresh per job (actions runner controller or a cloud instance template); (b) run PR triggered jobs in isolated Docker containers on the runner host so that any malicious writes are contained; (c) maintain a separate runner pool for untrusted code jobs versus privileged deploy jobs, with no shared infrastructure between them.

Pitfalls.

Pitfall 1: Pinning the action but not the action's dependencies.

When you pin, you pin that action's code. But the action itself may internally call, download binaries from a URL, or use other actions with their own mutable pins. You cannot fully control transitive dependencies, this is why auditing which actions you allow (org allowlist) matters as much as pinning the ones you do use.

Fix: Prefer actions with small, well audited dependency trees. Read the action's source at the pinned SHA. Be especially skeptical of actions that download arbitrary binaries at runtime.

Pitfall 2: Using indirection for secrets but logging the env var.

The indirection is not magic, it only prevents injection at the template evaluation stage. If you then do, you have just printed a secret to the log. GitHub Actions masks values from the secrets context automatically in logs, but env vars assigned from secrets are not always masked if they differ in whitespace or encoding.

Fix: Never log secrets, even from env vars. Treat any env var that received a secret value as itself sensitive. GitHub's automatic masking is a safety net, not a permission slip.

Pitfall 3: Thinking pull request is always safe because the token is read only.

pull request triggers from a fork run with a read only GITHUB TOKEN and no access to repo secrets. But if you have misconfigured your repository to pass secrets to fork PRs (this is not the default but is configurable), or if your self hosted runner has ambient credentials in the environment, the read only token is not the whole story.

Fix: Audit the full environment a fork PR's job runs in: check secrets access settings, check runner ambient credentials (env vars, credential files, IAM roles on cloud runners), and confirm the token scope with.

Pitfall 4: The SHA comment drifts and becomes the source of truth.

Over time, maintainers update the SHA to a new commit but forget to update the comment, or vice versa. The SHA is correct but the comment says v3 when the SHA is actually a v4 commit. Someone reads the comment, believes they are running v3, and makes a decision based on that belief.

Fix: Automate SHA management with Dependabot ( in for the ecosystem). Dependabot will open PRs that update both the SHA and the comment together, keeping them in sync.

Pitfall 5: Fixing injection in blocks but missing inputs.

The indirection applies to steps. But steps receive inputs via. Some actions pass those inputs directly to shell commands internally. If an action does without sanitization, your is still an injection vector, it's just in the action's code rather than yours.

Fix: Read the source of any action you use (at its pinned SHA). Be particularly skeptical of actions whose inputs are described as "command," "script," "args," or "expression." Prefer actions that treat inputs as data, not as commands.

Pitfall 6: pull request target used "just for a label".

A common rationalization: "We only use pull request target so we can label the PR. We don't check out any code." This is safe today, but workflows accumulate steps. Six months later someone adds a step, and nobody notices the trigger is pull request target because the workflow file is several hundred lines long.

Fix: If you must use pull request target, add a comment at the top of the file explaining why, what it must never do (check out or execute fork code), and link to documentation. Add a CI check that scans workflow files for this combination.

Pitfall 7: Believing ephemeral GitHub hosted runners are perfectly isolated.

GitHub hosted runners share infrastructure with other GitHub users' jobs. They are isolated via VMs, not containers, and GitHub has hardened them significantly. But "VM isolation" is not the same as "air gapped." Side channel attacks, hypervisor vulnerabilities, and shared metadata endpoints are all theoretical vectors that have precedent in cloud environments.

Fix: For extremely sensitive workloads (signing release artifacts, handling private keys), consider dedicated self hosted runners that are ephemeral and isolated, rather than GitHub hosted runners, but only with the ephemerality and isolation mitigations fully in place.

Terms Used.

Commit SHA pin
A reference in the form. Immutable: identifies a specific Git tree that cannot be changed without changing the SHA.

Mutable tag
A Git tag that can be force pushed to a different commit. is mutable because the repo owner can move v2 to any commit at any time.

Script injection
A class of vulnerability where user controlled input (a PR title, issue body, or branch name) is interpolated into a shell command via template expressions, allowing the input to execute arbitrary shell code.

indirection
The pattern of assigning a expression to a named environment variable and reading that variable in the shell, so that the shell sees the value as data rather than code.

pull request target
A trigger that runs in the context of the base (target) repository, granting the workflow write permissions and access to secrets, even when the triggering PR comes from a fork.

workflow run
A trigger that fires when another named workflow completes. Used to separate unprivileged code execution workflows (triggered by pull request) from privileged post processing workflows (posting comments, updating statuses) that need write access.

Self hosted runner
A machine you provision and register to run Actions jobs, as opposed to GitHub hosted ephemeral VMs. The runner process persists across jobs unless you configure it as ephemeral.

Ephemeral runner
A self hosted runner configured to de register and be destroyed after completing exactly one job. Each new job gets a fresh, uncontaminated environment.

Org level action allowlist
A GitHub organization setting that restricts which actions workflows are permitted to use, by owner, repo, or specific SHA pattern.

Dependabot for Actions
A Dependabot configuration  that opens automated PRs to update action SHAs and comments when new versions of pinned actions are released.

Ambient credentials
Cloud credentials or tokens present in a runner's environment (via env vars, credential files, or IAM roles) that are available to any job running on that runner, regardless of that job's own secrets configuration.

Lateral movement
A post compromise technique where an attacker uses access gained in one context (one job, one repo's workflow) to gain access to a different context (another job, another repo's secrets or infrastructure).

Going Deeper.

The three vulnerability classes this lesson covered, mutable pins, injection, and pull request target misuse, each have a richer literature:

On supply chain attacks and pinning: The SLSA framework (Supply chain Levels for Software Artifacts) describes a graduated set of supply chain integrity guarantees, with Actions pinning as one of its baseline requirements. GitHub's own Security Hardening for GitHub Actions documentation is the authoritative reference for the specifics covered here; read it alongside this lesson, as GitHub updates it as new attack patterns emerge.

On injection: CodeQL has a query pack specifically for Actions injection ( suite). Running CodeQL on your directory will catch injection patterns that manual review misses, especially in complex multi line blocks.

On pull request target: The GitHub Security Lab has published incident retrospectives on real world exploits of this trigger. Searching their blog for "pwn requests" will surface these. The term "pwn request" is the community name for this attack class.

On self hosted runners: The actions runner controller project (for Kubernetes) is the most widely used approach to ephemeral self hosted runners at scale. If your organization is already on Kubernetes, it is worth evaluating over static runner fleets.

On org level policy: GitHub's "Enterprise" tier adds policy controls that enforce action allowlists and required workflow patterns across all repositories in an organization, without relying on per repo configuration. This is the governance layer the next and final rung will build on.

Bridge to L10: You now know how to harden a single pipeline against the most common attack classes. The final rung, The Architect: Designing Fast, Observable Pipelines at Org Scale, zooms out to the organization level: how do you enforce these policies across hundreds of repositories, measure pipeline health and cost, find the critical path, and make deliberate tradeoffs between speed, safety, and money? The individual hardening skills you have here become org level policy instruments there.


Part 14. Architecting Fast Pipelines At Scale.

The Architect: Designing Fast, Observable Pipelines at Org Scale.
Judgment over mechanics: A senior CI/CD architect does not just write workflows, they measure, cut, standardize, and instrument them across an entire organization.

Tier: Master Lesson handle: Take a slow, sprawling pipeline and produce an architect's plan: measure the critical path, cut it via parallelization/sharding/caching/path filters, standardize shared logic into an org reusable workflow library with enforced least privilege defaults, and define how you'd monitor duration, flakiness, and cost, then implement the highest leverage cuts and show before/after run times.

Intuition.

Imagine you are the head chef at a restaurant that just got a dozen new locations. At the first location you cooked everything yourself, improvising as you went, it worked fine with one kitchen. Now you have twelve kitchens. Half are cooking the same recipe differently. Two are so slow the food goes cold before it reaches the table. One catches fire every other night because nobody standardized the gas procedure.

Your job is no longer cooking. It is designing the system: a shared recipe book every kitchen follows, a kitchen layout that gets food to the pass in the shortest possible time, sensors that tell you which station is the bottleneck tonight, and a policy that prevents anyone from using an unvetted supplier.

That is exactly what a CI/CD architect does at org scale. The raw mechanics, YAML, triggers, caching, are the cooking techniques you mastered in earlier lessons. This rung is about the system around those techniques: where time goes, how to cut it, how to enforce consistency, and how to see what is actually happening.

The central mental model: a pipeline is a directed graph, and your total wall clock time equals the sum of durations along its longest path (the critical path), not the sum of all job durations. Everything else, caching, sharding, path filters, parallelization, is just a way to shorten or eliminate nodes and edges on that path. Org wide standardization is how you apply those shortcuts at scale without every team reinventing them. Observability is how you know if any of it is working.

What's Actually Happening.

The Critical Path.

In a pipeline with jobs A becomes B becomes C and a parallel branch A becomes D becomes C, the total duration is not A+B+C+D. It is the longer of (A+B+C) vs (A+D+C). That longer sequence is the critical path. No amount of optimization to the shorter branch changes your wall clock time, you have to attack the critical path itself.

GitHub Actions visualizes this as a graph in the workflow run UI. Each node shows its own duration. Read it: the critical path is the chain of nodes where time accumulates most. In a real world monorepo pipeline this might be: checkout (30s) becomes install deps (3m) becomes build (8m) becomes integration tests (25m) becomes deploy staging (4m), a 40 minute path dominated by integration tests. Everything else is noise until you fix that 25 minute node.

The path A becomes B becomes C is longer than A becomes D becomes C, so it alone determines wall clock time, no matter how fast D runs.

Where Time Goes.

Time in a pipeline is lost in four canonical places:
Queue time, the runner is not available yet. Happens under load, with self hosted fleets that are too small, or during GitHub infrastructure peaks.
Cold setup, installing toolchains, downloading dependencies, restoring nothing from cache.
Serial work that could be parallel, tests run in one process when they could be sharded across four.
Redundant work, linting every file in the repo when only two files changed.

Each of these has a corresponding remedy. The architect's job is to identify which bucket most of the time falls into, then apply the right remedy, not to apply all remedies blindly.

The Dependency Graph vs. the Needs Graph.

Every job has two dependency graphs: the logical one (job B needs output from job A) and the incidental one (job B only needs an artifact that could have been uploaded by A, but the step that produces it is also the step that does everything else in A). Architects separate these. Extract the artifact early, upload it, and let downstream jobs start as soon as the artifact is ready instead of waiting for all of A.

Caching at Scale.

You already know how works (L5). At scale, cache strategy becomes policy:
Cache key design determines hit rate. A key that includes an entire lockfile hash gives perfect correctness but zero reuse when one package bumps. Layering a fallback key  captures a partial hit.
Cache size limits, GitHub enforces a per repo cap and evicts least recently used entries. An org with many repos and large dependency trees can evict caches before they are reused. Self hosted runners with local disk (ephemerally warm) or a shared registry (e.g., a Docker layer cache) sidestep this entirely.
Artifact vs. cache, artifacts are deliberate, versioned, retained outputs. Caches are best effort speedups. Never use a cache to pass a build artifact that must exist; use an artifact.

Path Filtering and Change Aware Runs.

In a monorepo, running the full test suite on every push is waste. GitHub's paths and filters (L2) help at the trigger level, but they are binary, the workflow either runs or it doesn't. More granular change detection happens inside the workflow:

Downstream jobs then gate on. This gives you a single workflow that skips subsystems untouched by a given PR, far more granular than trigger level path filtering.

Sharding.

A test suite that takes 25 minutes on one runner takes roughly 7 minutes across four runners running non overlapping shards. Most test frameworks support sharding natively:
Jest, etc.
Pytest: via or
RSpec: with knapsack pro or simple modulo splitting

The matrix strategy (L5) is the delivery vehicle. The architect's decision is how many shards: too few leaves time on the table, too many means startup/teardown overhead dominates, and marginal jobs become net negatives.

Self Hosted Runners and Autoscaling.

GitHub hosted runners start from a clean, standardized image every time, excellent for correctness, mediocre for speed when your setup takes three minutes. Self hosted runners can be:
Persistent (always on VMs): fast startup, but they accumulate state and become snowflakes. Avoid for security sensitive workloads.
Ephemeral (created per job, destroyed after): equivalent safety to hosted, but you control the hardware, location, and image. Requires an autoscaler (e.g., actions runner controller on Kubernetes, or cloud native solutions like EC2 Auto Scaling Groups with a webhook triggered scaler).
Larger hosted runners: GitHub offers larger standard runners with more CPU/RAM, a fast path when your bottleneck is compute, not setup cost.

Ephemerality is non negotiable for self hosted runners on any security sensitive workload. A persistent runner that processed a malicious PR retains whatever that PR deposited. An ephemeral runner discards everything at job end.

Autoscaling policy: scale up when queue depth exceeds a threshold, scale down after runners sit idle past a timeout. Most org level autoscalers expose both levers. Right sizing means running at near zero idle cost while absorbing burst.

Org Wide Standardization.

Without standardization, every team writes their own deploy job, their own lint step, their own security scan, inconsistently, some dangerously. The org wide reusable workflow library (building on L7) is the answer.

Structure: a dedicated repo (e.g., or ) containing:

Consumers call these:

The library team owns these files. They encode the org's security posture (pinned action SHAs, permissions blocks, secret handling) and performance optimizations (shared cache keys, standard artifact names) so teams don't have to think about them.

Required workflows (an org level GitHub setting) let you mandate that every repo in the org runs a specific workflow, for example, a security scan, regardless of what the repo's own workflows do. This is policy as code: the security team publishes one workflow, the org setting enforces it everywhere, and no individual repo can opt out.

Enforcing Security at Org Scale.

Three org level policy controls complement the workflow library (building on L6 and L9):
Allowed actions policy, restrict which actions can be used org wide: only GitHub authored actions, or actions from a specific allowlist. Prevents teams from pulling in an unvetted third party action.
Default GITHUB TOKEN permissions, set the org default to so teams must explicitly escalate in their workflow's block. Fail open (write by default) is the wrong default for an org.
Fork pull request controls, configure whether fork PRs get write access or secrets. The safe default (no write access, no secrets for fork PRs) should be locked at org level.

Verify current GitHub documentation for the exact UI paths and available options for each of these, as they evolve.

Observability.

A pipeline you cannot measure is a pipeline you cannot improve. The architect instruments three things:

Duration tracking: GitHub's REST API exposes per job and per step durations for every run. Export these to a time series store (Datadog, Grafana, a simple S3+Athena setup). Chart p50/p95 per workflow over time. Regressions appear as a step function in your chart, trace which job caused it.

Flakiness tracking: A test that fails non deterministically poisons every run it touches. Track test outcome by test name over time. A test that fails more than some threshold percentage of runs (while the overall suite passes) is flaky. Quarantine it, fix it, or delete it, but never ignore it, because flaky tests train your team to treat red builds as noise.

Cost attribution: GitHub bills by runner minute. With self hosted runners, cost is infrastructure. In both cases you want to know which workflow, which team, which repo is consuming the most. GitHub's usage API provides this; pipe it to whatever reporting tool your org already uses. Attribution makes the cost conversation concrete: "the iOS build team spent 40% of our runner minutes last month" is actionable.

The Workflow (Copy This).

This is the architect's playbook for taking a slow pipeline and producing a credible improvement plan, then implementing the highest leverage cuts.

1. Instrument before you cut.

Export job level duration data for the past 30 days. You need real numbers, not gut feelings. At minimum, run the workflow once and read the graph in the Actions UI, note which jobs are on the critical path and which are hanging off it as orphaned work.

2. Draw the critical path.

List every job. For each, note: duration, what it blocks, and whether it could run in parallel with something else. The critical path is the chain that determines total wall time. Write it down explicitly:

In this example, lint is off the critical path. Speeding it up saves nothing. The 25 minute integration test is the target.

Lint branches off after install and rejoins before integration tests, running the whole time in parallel with type check.

3. Classify time loss.

For each job on the critical path, decide which bucket the time falls into:

4. Apply the right remedy per bucket.
Cold setup becomes add caching with a proper layered key and verify the hit rate.
Redundant work becomes add path filtering; skip jobs untouched by the change.
Serial compute becomes parallelize into a matrix or split the job.
Queue time becomes add runners or move to a larger runner tier.
Irreducible becomes accept it; don't over optimize.

5. Extract a shared workflow library.

Identify jobs that appear in more than two repos. Move them to the org reusable workflow repo. Update consumers to call them. This is not primarily a speed win, it is a correctness and security win that also lets you apply performance improvements once rather than N times.

6. Set org level policy.

In GitHub org settings (verify the current UI):
Set default token permissions to read only.
Define an allowed actions policy.
Enable required workflows for security scans.
Configure fork PR behavior.

7. Define your observability stack.

Decide what you will measure and where. At minimum: p95 duration per workflow, flake rate per test file, runner minute cost per team. Wire up a weekly automated report.

8. Establish a "pipeline budget."

Pick a target: main branch CI must complete in under 10 minutes. Make it explicit, post it in the team docs, and set up an alert when it regresses. Without a budget, pipelines drift upward indefinitely as features are added.

Produce the Artifact.

Below is an annotated skeleton of the patterns above, assembled into a realistic org scale pipeline for a Node.js monorepo. Fill in the specifics for your org.

(in ).

Consumer workflow (in any product repo).

Lint runs off to the side while test and typecheck run in parallel, both gating deploy staging.

Before/after comparison (illustrative, measure your own numbers).

That is a 60% reduction in wall clock time with no changes to the test suite itself, just structural changes to how the pipeline is laid out.

Observability query skeleton.

The GitHub REST API returns per run job timing. A simple scheduled workflow can export this daily:

For per job timing, follow each run ID with a call to. The architect designs this pipeline once and every repo benefits from the aggregated data.

Pitfalls.

Pitfall 1: Optimizing off the critical path.

Mistake: You spend a week sharding your unit tests (2 minutes) while the integration tests (25 minutes) remain serial.

Fix: Always draw the critical path before touching anything. Every optimization effort should target a job on that path. If you find yourself speeding up a job that does not block anything, stop.

Pitfall 2: Cache key too specific, hit rate near zero.

Mistake, the SHA makes the key unique per commit. Every run is a cold start.

Fix: Cache keys should encode the minimum state needed to guarantee correctness. For node modules, the lockfile hash is sufficient. Add for partial hits across branches.

Pitfall 3: Shard count exceeds the benefit point.

Mistake: You shard a 10 minute test suite into 20 shards. Each shard now spends more time on checkout, install, and teardown than on tests. Your p95 duration increases.

Fix: Measure the per shard overhead (everything except test execution). The optimal shard count is roughly. For a 10 minute suite with 90 second overhead, four shards is roughly optimal.

Pitfall 4: Reusable workflow library drifts from consumers.

Mistake: The library team releases a breaking change to. Every consumer breaks simultaneously.

Fix: Version the library with tags. Consumers pin to a major version tag. The library team uses a separate release branch and bump announcements. Treat the library like a public API.

Pitfall 5: Persistent self hosted runners accumulate state.

Mistake: A shared self hosted runner has a cache from a previous job. A later job from a different repo picks up stale artifacts.

Fix: Require ephemerality for any self hosted runner that processes untrusted code. For trusted only internal runners, clean the workspace at the start and end of every job at minimum. Prefer ephemeral runner infrastructure even for trusted workloads, the operational simplicity is worth it.

Pitfall 6: Flaky tests treated as background noise.

Mistake: Three tests fail intermittently. The team retries and merges. Over time, re running CI three times before merging becomes normal. A 10 minute pipeline effectively costs 30 minutes.

Fix: Instrument flakiness explicitly. Set a zero tolerance policy: any test that fails non deterministically gets quarantined immediately (marked skip + tracked in an issue) until fixed. A quarantined test is honest. An untracked flaky test is a hidden tax on everyone.

Pitfall 7: Required workflows treated as a fire and forget policy.

Mistake: You set up a required security scan workflow and never revisit it. It checks for CVEs against a database that is two years out of date.

Fix: Required workflows are only as good as their content. Own them. Update them. Assign a team to maintain them with the same rigor as production code. Run the required workflows in a staging org first before rolling out updates.

Pitfall 8: No pipeline budget, so pipelines drift upward.

Mistake: Main CI took 10 minutes a year ago. Nobody noticed it grow. It now takes 35 minutes. Every engineer's PR loop is 35 minutes.

Fix: Establish an explicit pipeline duration budget and alert on regression. A simple job at the end of CI that checks GITHUB STEP SUMMARY output against a threshold, or a Datadog monitor on a duration metric, both work. The budget is the forcing function that makes the conversation happen before drift becomes critical.

Pitfall 9: Treating all runner time as equivalent.

Mistake: You measure "minutes used" but not which runs those minutes belong to. Cost cutting effort is unfocused.

Fix: Tag runs by team, service, and workflow type (CI, release, security scan). GitHub's billing API groups by workflow. Build a simple attribution report. You will consistently find that 20% of workflows consume 80% of runner time, that 20% is where to focus.

Pitfall 10: Underestimating the security surface of a shared runner fleet.

Mistake: You set up a self hosted runner fleet to save costs. Over time, teams start running fork PRs on it because it is faster.

Fix: Fork PR jobs must never run on self hosted runners with access to org secrets or internal network resources. This is a hard rule, not a guideline. The Actions settings UI lets you restrict self hosted runners to specific groups and configure which events trigger them. Verify the current GitHub documentation for runner group configuration, this feature set evolves.

Terms Used.

Critical path: The longest chain of dependent jobs in a pipeline graph; determines total wall clock duration.

Shard: A subset of a test suite assigned to one runner in a parallel matrix, defined by a shard index and total count passed to the test runner.

Ephemeral runner: A self hosted runner created fresh for each job and destroyed immediately afterward, producing no persistent state between runs.

Autoscaler: A system that creates and destroys self hosted runner instances in response to queue depth, provisioning runners when jobs are waiting, terminating idle runners to reduce cost.

Reusable workflow library: A dedicated repository (or repo) containing workflow call triggered workflows that encode org wide CI/CD patterns and are called by product repos.

Required workflow: An org level GitHub setting that mandates a specific workflow runs for every repository in the organization, regardless of that repo's own workflow configuration.

Path filter: A condition, either at the trigger level  or inside a workflow (e.g., ), that skips workflow runs or individual jobs when certain file paths have not changed.

Pipeline budget: An explicit maximum acceptable duration for a CI pipeline, enforced via alerting when regression occurs.

Flaky test: A test that produces non deterministic results, passing sometimes, failing others, under the same code and environment.

Quarantine (test): The practice of marking a flaky test as skipped (with a tracking issue) so it no longer blocks CI while it is investigated and fixed.

Runner group: A GitHub Actions configuration that assigns self hosted runners to a named group, controlling which repos and event types can access them.

Allowed actions policy: An org level setting restricting which GitHub Actions can be used in workflows, e.g., only GitHub authored actions, or an explicit allowlist.

Cost attribution: Tracking runner minute consumption by workflow, team, or repo to identify the highest cost pipelines and guide optimization priorities.

p95 duration: The 95th percentile pipeline duration across all runs over a time window, a better target metric than average, because it captures degraded tail performance that affects real developers.

Cache hit rate: The fraction of restore attempts that find a matching entry, as opposed to falling through to a full re install.: A matrix configuration that allows all shards to complete and report results even if one shard fails early, rather than cancelling the others immediately.

Going Deeper.

The judgment this rung demands comes from exposure to real pipelines at scale, reading post mortems, studying how large open source projects structure their workflows (the Rust compiler's CI, CPython's, large JS framework monorepos are all public), and iterating on your own.

Specific areas to study next:
Merge queues (GitHub's built in merge queue feature): a mechanism for serializing merges that each pass CI, preventing "works on my branch but breaks main" failures at scale. This extends the pipeline design concern all the way to the merge strategy.
Actions runner controller (ARC): the Kubernetes native autoscaler for self hosted runners. Understanding its architecture, runner scale sets, the webhook driven scale up path, ephemeral runner lifecycle, is the practical companion to the autoscaling concepts in this lesson.
OpenTelemetry for CI: several open source projects emit Actions job/step traces as OTEL spans, enabling flame graph style visualization of pipeline duration. This is the observability layer taken to its logical conclusion.
GitHub's REST and GraphQL APIs for Actions: the full surface of what is queryable programmatically, runs, jobs, steps, artifacts, cache usage, billing. Building fluency here is what separates a team that guesses at their pipeline health from one that knows it.
Policy as code beyond workflows: tools like Open Policy Agent (OPA) or dedicated GitHub Apps that enforce branch protection, review requirements, and workflow constraints at a layer above individual workflow YAML.

Bridge to practice: You have now covered every rung from reading a workflow file for the first time to designing a pipeline system for an entire organization. The remaining work is applied: take a real pipeline you own, draw its critical path, measure it, and apply the highest leverage cut from this lesson. Then set up one observability metric, even just a spreadsheet updated by a daily workflow, and watch what it tells you over a month. The principles do not change; the numbers will surprise you.


Part 15. Debug.

GitHub Actions, CI/CD: Debugging at Staff Level.
How CI/CD pipelines actually fail, the order you look at things in the first fifteen minutes, and when a staff engineer stops root causing a red pipeline and stabilizes it instead.

Debugging GitHub Actions is unlike debugging application code in one decisive way: the crime scene is destroyed the moment the job ends. The ephemeral VM that ran your job, the runner model that makes runs clean and parallel, is torn down and gone, taking its filesystem, its env, and its state with it. You are almost always doing forensics on what a now vanished machine chose to print. That single fact shapes everything below: you cannot re inspect the scene, so you must be disciplined about reading what evidence survived and ruthless about instrumenting before the next run so more evidence survives it.

How this layer fails.

The failure modes here are specific to a system that is declarative on the outside, imperative on the inside, and distributed across machines you don't control.
The silent step. A run step executes a command that fails in a way the shell doesn't propagate, a piped command whose failure is masked, a script that exits 0 despite an error, a background process that dies unnoticed. The step goes green; the pipeline lies. This is the most dangerous class because nothing turns red.
Context and expression bugs. An expression evaluates to empty or the wrong value: a that references an output the upstream job never actually wrote, an that gates on a ref that isn't shaped the way you assumed, a context field that's null on this event type. The workflow runs; it just runs wrong, quietly.
The permissions/token wall. A step fails with an auth or 403 error not because the credential is wrong but because the GITHUB TOKEN was downscoped (or never scoped up) for what the step needs, or because a fork PR correctly received a read only token and no secrets, exactly as concepts §6 describes. It looks like a broken credential; it's a policy doing its job.
The environment delta bug. Works on your laptop, works in a local runner, dies on the hosted image, because the preinstalled tool is a different version, a path differs, a dependency the image used to include no longer does, or the shell is different on Windows runners. The code didn't change; the ground under it did.
Cache poisoning and staleness. A cache key that's too coarse restores a stale dependency tree, or too fine so it never hits and every run rebuilds from cold. Worse: a cache key that collides across contexts serves one job's bytes to another. The build "passes" on corrupted inputs, or is mysteriously slow forever.
Cross job state assumptions. A job assumes a file, an install, or an env var from another job, forgetting that jobs run on separate, share nothing machines and only artifacts and declared outputs cross the boundary. The needs edge sequences them; it does not share their disks.
Flaky / order dependent runs. The pipeline is green four times and red the fifth: a race between parallel jobs touching a shared external resource, a test suite with hidden inter test coupling, a network call to a flaky dependency, a schedule trigger firing later than assumed. Intermittence is the tell.
The trigger mismatch. "The workflow didn't run", but it did, on a different event, or it was filtered out by /, or it ran on the fork's context instead of the base repo's. The absence is real; the cause is a filter, not a bug.

The triage sequence.

The first fifteen minutes are about narrowing, not fixing. Do these in order, and understand why the order holds.

First: read the run header, not the logs. What event triggered this, on what ref, at what SHA? A shocking fraction of "it's broken" is "it ran on the wrong thing", a pull request from a fork with a read only token, a push to a branch your filter excludes, a stale SHA. You confirm you're even debugging the run you think you are. If the header contradicts your assumption, you may already be done.

Second: read the job tree structurally. Which jobs are green, red, and skipped? A red deploy beneath a red test is one failure and one correctly behaving gate, do not open two investigations. Find the first job that actually failed on its own merits; everything downstream of it is noise until it's fixed. This is where you cut the problem from "the pipeline is broken" down to "this one job failed."

Third: open only the failed step's log, and check whether it's loud enough to explain itself. Within the guilty job, one step is red (or one step is green but lying). Read that step. If the log names the cause, you're into fixing. If the log is too quiet, the silent step case, you don't stare harder; you re run that single job with step debug logging on to make the runner and the actions tell you what they resolved. The order matters because debug logging is expensive and noisy; you earn it by first proving the normal log can't explain the failure.

The discipline is: structure before content. You always know which job and which step before you read a single line of output, because reading logs without knowing where the failure lives is how an hour disappears.

Localizing the fault.

The whole game is cutting the search space in half. In this domain the cuts are specific.
Bisect the job graph, not the code. The DAG is a decision tree. If the failure is downstream, walk up the needs edges: is the upstream job's output actually populated? Print in the first step of the failing job. Half the time the "downstream bug" is an upstream job that emitted an empty string, and you've halved the search in one step.
Bisect step by step within the job. Because steps share the runner's filesystem, you can insert a diagnostic step between any two real steps that prints the exact state, files present, env vars set, the value about to be consumed. This is the runner equivalent of a breakpoint: you're asking "was the world correct here, before the step that failed?" Move the probe until the last good and first bad steps bracket the fault.
Bisect the environment with an interactive session. For the works locally fails on runner class, the split is your machine versus the hosted image. Don't try to reproduce locally, local already works. Get inside the live runner (an interactive session, or temporary steps that dump tool versions, paths, and the working directory) and diff the two environments until the one differing variable falls out.
Bisect time with re runs. Is it deterministic? Re run the failed job. Green on retry with zero changes means flake, now you're hunting a race or an external dependency, a completely different investigation than a hard failure. One re run cleanly splits "real bug" from "intermittent," and that split changes every subsequent move.
Bisect history with the workflow file's own commits. Workflow files are versioned like any code. If the pipeline broke and no app code should have affected it, diff the workflow file across recent commits, a changed action version, a tightened permissions block, an edited. Git bisect over the workflow file itself often names the culprit line.

The hard bugs.

The green lie (silent step false success). A step exits 0 while the thing it was supposed to do failed, a piped command whose real failure is hidden behind a successful final stage, a script missing strict error handling. It's a nightmare because nothing is red; you discover it downstream or in production. How you corner it: distrust green on any step doing real work. Make your run steps fail loudly, strict shell error handling so a mid pipe failure actually propagates, and assert on outcomes, not just exit codes (the artifact exists, the row count is right). You corner the green lie by refusing to let a step's exit code be the only witness.

The fork PR permissions trap. A workflow works on internal pushes and fails only on pull requests from forks, because fork PRs correctly get a read only token and no secrets. Someone "fixes" it by reaching for pull request target, and now, as concepts §9 warns, they've handed a write scoped token to code an attacker controls. How you corner it: recognize the pattern, "only fails on fork PRs" is a policy signal, not a bug. The fix is to redesign the trust boundary (do untrusted work with the read only token; do privileged work in a separate, gated context), never to widen the token on untrusted input. See the supply chain security guide.

The heisenbug cache. A cache key that collides or is too coarse serves stale or wrong bytes, so the build passes on inputs that don't match the source, and it reproduces only when the cache happens to be warm with the poisoned entry. How you corner it: make the failure deterministic by taking the cache out of the equation, run with the cache disabled or a busted key and see if the failure vanishes. If green with cache and red without (or vice versa) diverge, the cache is your bug. Then fix the key to be a true function of its inputs (a hash of the lockfile, scoped so it can't collide across contexts), because a cache key is a correctness claim, not just a speed one.

The parallel job race. Two matrix cells or two independent jobs touch the same external resource, a shared test database, a deploy target, a rate limited API, and clobber each other, so the pipeline fails only when the timing lines up. How you corner it: the tell is intermittence that correlates with parallelism. Serialize the suspects (a concurrency group, or make each job's external resource unique per cell) and watch the flake disappear. Then decide whether the real fix is isolation (each job gets its own resource) or a concurrency gate, sharing mutable external state across parallel jobs is the anti pattern underneath.

The clock and schedule drift. A schedule/cron workflow is assumed to fire at an exact minute and doesn't, GitHub explicitly treats scheduled runs as approximate, as concepts §2 notes, or a job's logic assumes a wall clock alignment that the runner's actual start time violates. How you corner it: stop trusting the schedule to be punctual. If timing matters, make the job read and log the actual time it started and reason from that, not from the cron expression. Anything that must happen at a precise instant does not belong on schedule alone.

False trails.

These symptoms reliably point people at the wrong cause. Recognizing them saves the hour.
"The credential must be wrong." Auth/403 failures in Actions are far more often a permissions scope or a fork PR token policy than an actually invalid secret. Check what the token was allowed to do before you rotate a single credential.
"The action is broken." When a third party action suddenly behaves differently, the action didn't break, a mutable tag moved under you, or an input you pass now resolves differently. Check the resolved version and inputs (this is exactly what step debug logging shows) before you file a bug against someone else's repo.
"The runner is slow / GitHub is having an outage." Occasionally true, usually not. A run that got slower is far more often a cold cache, a newly added job on the critical path, or redundant work that a path filter should have skipped. Blaming the platform is the comfortable answer that stops you from reading your own critical path.
"It's flaky, just re run it." A re run passing does not mean the bug is gone, it means the bug is intermittent, which is a real bug with a real cause (a race, an order dependency, a flaky external call). "Re run until green" is how a race gets normalized into a permanent tax. The green retry is a clue, not a fix.
"The YAML is fine, I checked it." Reading YAML by eye validates form, not meaning. It can be perfectly valid and still gate on the wrong ref or consume an output that's never written. Valid is not correct; run actionlint for form and trace the values for meaning.

When to stop debugging.

A red pipeline that blocks every deploy, or a broken pipeline actively shipping bad builds, is an incident, and the staff move is to separate stabilize from root cause. You stop digging and stabilize when:
The pipeline is blocking the whole team. A broken required check that no one can merge past is bleeding the org by the minute. Get people unblocked first, revert the workflow change to the last known good commit, or temporarily route around the broken check, then diagnose on your own time. Root causing a bug while forty people wait is a false economy.
A bad pipeline is deploying bad builds. Stop the line immediately: disable the deploy workflow or pause the environment so nothing else ships on the broken path. A pipeline that deploys is a loaded weapon; you make it safe before you investigate why it misfired.
You've spent your time box without narrowing. If fifteen focused minutes haven't cut "the pipeline is broken" down to a specific job and step, the failure is telling you your instrumentation is inadequate, and the fix is to revert to green and add instrumentation, not to keep staring. Stabilize, then make the next run louder.

How you preserve evidence while stabilizing. The ephemeral runner already deleted the crime scene, so evidence discipline here means capturing before you revert. Before you roll back the workflow change, save the failing run: download its full logs with the gh CLI, screenshot or link the failed job tree, and note the SHA and event from the run header. If you re run with debug logging to capture more, do that before the revert removes the trigger. The revert makes the pipeline green; the saved run is what you actually debug afterward, calmly, off the critical path. A staff engineer never has to choose between stopping the bleeding and understanding the wound, they stop the bleeding and pocket the evidence on the way out.

The judgment underneath all of this: a green pipeline that you've stabilized by reverting is a known state you can build from. A red pipeline you're heroically debugging live, with the team blocked and the evidence evaporating, is an unknown state that's costing the org the whole time. Choose the known state first. Debugging is a luxury you buy with stability, not the other way around.

See also./tools.md, the instruments this playbook puts in sequence./concepts.md, the concepts ladder these failures map onto./cicd pipelines/ index.md, the broader pipeline design context./incident response/ index.md, stabilize first judgment when a red pipeline becomes an incident./supply chain security/ index.md, the trust boundary and token scope failures, in depth


Part 16. Tools.

GitHub Actions, CI/CD: Tools.
The staff engineer's instrument panel, what you reach for to see, reproduce, and reshape a pipeline, and what to wire up before the incident so the run tells you the truth on the first read.

GitHub Actions gives you a declarative YAML surface and then runs it on machines you never see. That gap, between the workflow you wrote and the run that actually happened on an ephemeral VM, is where all the confusion lives. Your tools exist to close that gap: to make the invisible run visible, to pull it down onto your own laptop, to check the YAML before it ever fires, and to leave a trail you can read after the runner is gone. This is not the tutorial tour. This is what you actually keep on the panel.

The toolbox at a glance.

Core tools, deeply.

The Actions tab and the run view.

What it is. The web UI (and its API twin) that renders a run as the workflow becomes job becomes step tree the concepts ladder describes, with per step collapsible logs, timing on every job, the event that triggered it, and the commit SHA it ran against.

How a staff engineer actually uses it. Not by scrolling logs top to bottom. You read it structurally first: which jobs are green, which are red, which were skipped, and, critically, which never started because a needs upstream failed. A red deploy under a red test is not two bugs; it's one bug and a correctly behaving gate. You look at the timing bars before the logs, because the story of a slow pipeline is written in the critical path, not in any single step. You check the trigger and ref in the run header before you believe anything, because half of "it didn't run" is really "it ran on a different event or branch than you think." Only once you know which step failed do you open that step's log.

One power move. Open the failed step, then use the log's per line timestamps and permalink: every log line is individually linkable. When you hand a teammate "why did prod deploy pick up the old artifact," you send them the exact line, not "look at the deploy job." Precision in a link is precision in the conversation.

Blind spot. It shows you what the run emitted, not what it was. If a step swallowed an error, printed nothing on the real failure, or a secret was masked into, the UI faithfully shows you the silence. It also cannot show you state that existed on the ephemeral VM and vanished, the file that wasn't there, the env var that was empty, unless a step happened to print it.

Step and runner debug logging.

What it is. Two switches, repository/environment secrets or variables named ACTIONS STEP DEBUG and ACTIONS RUNNER DEBUG, set to true, that make the runner emit the verbose internal logging it normally suppresses: action inputs as resolved, context evaluation, the runner's own bookkeeping.

How a staff engineer actually uses it. Sparingly and temporarily. The normal log is deliberately quiet; you flip debug on when a step fails for reasons the quiet log can't explain, an action receiving an input you didn't expect, an expression evaluating to empty, a path that isn't where you think. Then you re run the single failed job with debug enabled, read what you need, and turn it back off, because debug logs are noisy and can surface more of the internal plumbing than you want sitting in run history.

One power move. Turn debug on, re run only the failed job (not the whole workflow), read the resolved inputs to the action that broke. Nine times in ten the bug is "the action got an empty string / the wrong path" and the resolved input dump names it instantly.

Blind spot. It makes actions and the runner more verbose; it does not make your run steps verbose. If your own shell script fails silently, debug logging won't save you, that's on you to instrument with or explicit echoes. And it never un masks a secret, so a bug rooted in a wrong secret value stays invisible.

Job summaries ($GITHUB STEP SUMMARY).

What it is. A file path, exposed to every step as $GITHUB STEP SUMMARY, that you append Markdown to. Whatever you write renders as a formatted panel on the run's summary page, tables, links, verdicts, separate from the raw logs.

How a staff engineer actually uses it. As the run's executive summary. Logs are for forensics; the summary is for the human who just wants to know "what did this deploy actually ship, and to where." You write the resolved version, the image tag, the target environment, the test counts, the coverage delta, the five facts someone will ask about in Slack, into the summary so nobody has to spelunk. It turns "read 4,000 log lines" into "read one panel."

One power move. Have the deploy job append the exact artifact digest and target environment to the summary. When someone asks "did the hotfix actually go out," the answer is a glance, not an investigation, and it's preserved in run history for the postmortem.

Blind spot. It's only as honest as what you choose to write. A summary that says "deploy succeeded" because the step exited 0, while the app is broken, is worse than no summary, because it looks authoritative. The summary reflects your claims, not reality; keep it to facts the run actually verified.

The gh CLI.

What it is. GitHub's official command line client. Its and command groups let you list runs, view a run and its logs, watch a run live, download its artifacts and logs, trigger a workflow dispatch, and re run failed jobs, all from the terminal.

How a staff engineer actually uses it. As the fast path that skips the browser entirely. You list recent runs to spot a pattern, view a specific run's log without clicking through the tree, watch a run stream to completion while you keep working, and pull artifacts or full logs down to your machine to grep them locally, because grep over a downloaded log beats scrolling a web pane every time. When you need to reproduce a manual trigger repeatedly with different inputs, you fire workflow dispatch from the CLI in a loop instead of filling a form ten times.

One power move. Download the run's logs to disk and grep them locally. The web UI makes you hunt one step at a time; a local grep across the whole run finds the one line where an env var was empty across every job at once.

Blind spot. It's a client over the same data the UI shows, so it inherits the UI's blind spots. It cannot show you anything the run didn't emit, and it can't reach inside a still running ephemeral VM. For that you need an interactive session.

act, running workflows locally.

What it is. A third party tool  that reads your workflow files and executes the jobs locally in Docker containers, approximating the hosted runner environment so you can run a workflow without pushing.

How a staff engineer actually uses it. To collapse the punishing edit push wait read loop when you're iterating on logic, job dependencies, conditionals, step wiring, matrix shape. Instead of burning a commit and two minutes of queue plus run per attempt, you run it on your laptop in seconds. It's the difference between ten iterations an hour and ten a day when you're debugging a stubborn expression or a needs graph that isn't sequencing the way you expect.

One power move. Reach for it when the bug is in the shape of the pipeline, not the environment: does deploy correctly wait for test, does the conditional gate fire on the right ref. Those you can nail locally in seconds and only confirm once on the real runner.

Blind spot. It is an approximation, not the real thing. The container images differ from GitHub's hosted images, OIDC and real secrets aren't there, some contexts and events are simulated, and hosted only behaviors won't reproduce. Anything that depends on the genuine runner environment, a specific preinstalled tool version, cloud auth, a platform quirk, must still be verified on GitHub. Use it to fail fast on logic; never to prove the real run works.

actionlint, static analysis for workflows.

What it is. A linter dedicated to GitHub Actions YAML. It checks workflow syntax, validates expression syntax inside, verifies context references and needs relationships, and can shellcheck your run blocks.

How a staff engineer actually uses it. As the gate that stops you spending a real run to discover a typo. A misspelled context, an expression that references a job not in needs, a shell quoting bug in a run step, actionlint catches these at edit time, before the workflow ever fires. You run it in a pre commit hook and as a required check so a broken workflow file can't merge. It is the cheapest feedback in the whole toolbox: no runner, no queue, no minutes.

One power move. Put it in CI as a required check on any PR that touches. Workflow files are the one kind of code that can't be meaningfully unit tested; a linter as a merge gate is the closest thing you have to a test suite for them.

Blind spot. It checks form, not meaning. It will bless a perfectly valid workflow that deploys to the wrong environment, grants a wildly over broad token, or caches on a key that never hits. Syntax green is not logic correct.

Interactive runner sessions ( and kin).

What it is. An action that pauses a running job and hands you an SSH/web terminal into the live hosted runner, so you can poke the actual VM mid run: inspect the filesystem, print env vars, run the failing command by hand.

How a staff engineer actually uses it. As the last resort for the "only fails on the runner" bug, the one that works on your laptop and in act but dies on GitHub's image. You add the step conditionally, trigger a run, connect, and see the real environment: is the file actually there, is the tool the version you assumed, is the working directory what you think. It answers questions the logs structurally cannot, because you're standing inside the machine while it's still alive.

One power move. Gate it behind a manual workflow dispatch input or an so it only activates when you ask, you never want an interactive pause step firing on every push, and never on a workflow exposed to fork PRs.

Blind spot. It's invasive and holds a runner (and its minutes) open while you're connected. It's a debugging instrument, not something that belongs in a normal pipeline, and on any workflow reachable by untrusted contributors it's a security hole, because it's literally remote shell access to your runner. Use it, get your answer, rip it out.

Choosing under pressure.

"A deploy just failed and I don't know why." Actions tab first, read the job tree structurally to find which step failed and confirm it isn't just a skipped job downstream of a real failure. Open that step's log. If the log is too quiet to explain it, re run the failed job with step debug logging on. Do not touch act or tmate yet; you haven't earned the cost.

"It works on my machine but fails in CI." This is an environment delta bug. Skip local reproduction, the whole point is that local works. Go to an interactive runner session (or, more cheaply, add temporary steps that print the tool versions, the working directory, and the relevant env). You're hunting the difference between your box and the hosted image.

"I'm iterating on the job graph / a conditional / a matrix and each push costs me two minutes." act locally to get the logic right in seconds, then one confirming run on GitHub. The bug is in the shape, and the shape is exactly what local execution nails.

"A workflow won't even start, or the YAML is suspect." actionlint before anything else, it's free and instant, and "won't start" is usually a syntax or context error it names immediately. Then check the run header for the trigger/ref, because the other half of "won't start" is "fired on an event you didn't expect."

Setup that pays rent.

The staff move is that the incident is not the time to add logging. You wire the instruments in while it's calm, so that when a run fails at 2am the run already tells you the truth.
Job summaries on every meaningful job, from day one. Have build and deploy jobs append the resolved version, the artifact digest, and the target environment to $GITHUB STEP SUMMARY. When the postmortem asks "what actually shipped," the answer is already sitting in run history, you don't get to add it retroactively to the run that already happened.
actionlint as a required check. Wire it before you have a workflow file bug in production, not after. It's the only test harness workflow YAML has.
Explicit permissions blocks everywhere, defaulting to. Set least privilege while nothing is on fire. When a deploy later fails on a token scope, a tight permissions block makes the missing scope obvious; a broad one hides it and hands an attacker the keys (see concepts §6 and the secrets management guide).
Concurrency groups on deploy class workflows. Configure them before two deploys race, not after a stacked deploy corrupts an environment. The staff engineer prevents the incident class that's hardest to debug after the fact.
Pin third party actions to full commit SHAs and record why. Do the pinning in the calm, as concepts §9 and the supply chain security guide argue, a supply chain compromise is not something you debug live; it's something you prevented or didn't.
A house convention for debug output. Decide in advance how your run steps signal what they're doing (a guard behind an input, structured echoes at the boundaries). The run that fails silently is the one whose author never agreed on what "loud enough" means.

See also./concepts.md for the ladder these tools serve, and./debug.md for the playbook that puts them in sequence.


Part 17. Dictionary.

GitHub Actions, CI/CD: Exhaustive Dictionary.

Alphabetically sorted. Every term of art defined plainly. Specific numeric limits (storage quotas, timeout maximums, concurrency caps) change with GitHub's pricing tiers, treat any numbers here as illustrative and verify against current GitHub docs.

A.

action
The smallest reusable unit in GitHub Actions, a single task that can be called from a step. Actions are distributed via the GitHub Marketplace or referenced directly from a repository path. There are three kinds: JavaScript actions, Docker container actions, and composite actions.

action.yml (metadata file)
The manifest that every action must include at its repository root. It declares the action's name, description, inputs, outputs, and the entrypoint (runs block). GitHub reads this file to understand how to invoke the action and what parameters it accepts.

approval gate
See required reviewer and protection rule. When a deployment environment requires a reviewer, the workflow pauses at the deployment job and cannot proceed until a designated person or team approves it in the GitHub UI.

artifact
A file or directory produced by a workflow job and uploaded so it can be shared with later jobs or downloaded after the run. Artifacts are stored temporarily on GitHub's infrastructure (retention period is configurable, with a default that varies by plan, verify current docs). Common uses: compiled binaries, test reports, coverage files.

B.

branch filter
A workflow trigger refinement that restricts which branches cause the workflow to fire. Expressed under or within an event definition. Supports glob patterns (main, ).

C.

cache
A mechanism  to save and restore directories between runs, keyed by a string you compute. Caching node modules, pip wheels, or Gradle caches dramatically reduces build time. The cache is scoped to a branch and falls back to caches from the base branch.

cache key
The string used to look up a saved cache. Typically constructed from a hash of a lockfile, so the cache is busted whenever dependencies change. Must be unique enough to prevent cross contamination between incompatible builds.

composite action
An action defined entirely in action.yml using, composing multiple run or uses steps. Unlike a reusable workflow, a composite action runs in the caller's job (same runner) and does not spin up a new execution context. Good for grouping repeated setup steps.

concurrency group
A named slot  that serializes or cancels runs competing for the same slot. Setting kills any in flight run when a newer one arrives, useful for preventing stacked deploys to the same environment on rapid pushes.

context
A structured object available inside expressions that exposes runtime metadata. Examples: github, env, secrets, steps, jobs, runner, inputs. Accessed via syntax.

continue on error
A step or job flag  that tells the runner to mark the step/job as a warning rather than a failure when it exits non zero, allowing downstream steps and jobs to proceed. Distinct from, this absorbs the failure signal rather than just bypassing the skip.

critical path
The longest chain of sequentially dependent jobs in a workflow DAG. Total wall clock time cannot be less than the critical path duration regardless of parallelism. Identifying the critical path guides optimization decisions (sharding, caching, reordering).

D.

default environment variables
Environment variables GitHub automatically injects into every step, such as GITHUB SHA, GITHUB REF, GITHUB REPOSITORY, GITHUB WORKSPACE, GITHUB RUN ID, and RUNNER OS. Read only and always present without any configuration. Full list in GitHub docs.

deployment environment
A named target (e.g., staging, production) configured in the repository settings under Environments. Jobs that reference an environment can be gated by protection rules, gain access to environment scoped secrets, and produce a deployment record visible in the GitHub UI.

download artifact
The companion action to. Used in a later job to retrieve files produced by an earlier job. The two jobs must be in the same workflow run; cross run sharing requires external storage (a registry, object store, etc.).

E.

environment secret
A secret scoped to a specific deployment environment rather than the whole repository or organization. Only jobs that reference that environment (via ) can access its secrets, adding a layer of separation between, say, staging and production credentials.

ephemeral runner
A self hosted runner configured to handle exactly one job and then be discarded. Each job gets a clean VM or container, eliminating state bleed between runs. Strongly recommended for self hosted setups because it neutralizes many supply chain and secret leakage risks.

event
The occurrence that triggers a workflow. GitHub defines a large catalog of events: code events (push, pull request), scheduled events (schedule), manual events (workflow dispatch), and API events (repository dispatch). Declared under the key.

expression
A fragment of GitHub's expression language, written inside. Used to access contexts, call built in functions (contains, startsWith, toJSON, fromJSON), and perform boolean/arithmetic logic in conditions, environment variable assignments, and anywhere a dynamic value is needed.

F.

fail fast
A matrix strategy flag (, the default) that cancels all in progress matrix jobs as soon as any one of them fails. Set to false when you want all combinations to run to completion regardless of individual failures, useful when each cell is an independent test environment.

filter pattern
A glob string used in branch, tag, or path filters to include or exclude events. Examples: matches everything, matches anything under, excludes the docs tree. Filters narrow the event surface to reduce unnecessary runs.

G.

GITHUB ENV
A special file path injected as an environment variable. A step appends lines to this file to export environment variables into all subsequent steps of the same job. Replaced the older workflow command, which was deprecated for security reasons.

GITHUB OUTPUT
A file path used to emit step outputs. A step writes lines to $GITHUB OUTPUT; subsequent steps in the same job read them via. Replaced the deprecated workflow command.

GITHUB TOKEN
An automatically generated short lived token GitHub injects into every workflow run. It authenticates as the identity with permissions scoped to the repository. Expires when the run ends. Default permissions are configurable at the repository, organization, or workflow level.

github context
The github object in expressions, exposes metadata about the triggering event: github.sha, github.ref, github.event name, github.actor, github.repository, github.event (the full webhook payload), and more.

GitHub hosted runner
A virtual machine (Ubuntu, Windows, or macOS) provisioned and managed entirely by GitHub. Comes pre installed with a broad software toolchain. Billed per minute; free minutes vary by plan. The machine is discarded after each job, inherently ephemeral. Specify with (or a specific label).

I.

id token
The OIDC permission  that allows a workflow job to request a short lived JSON Web Token from GitHub's OIDC provider. Cloud providers (AWS, GCP, Azure) can be configured to trust this token, enabling keyless authentication without storing long lived credentials as secrets.

if conditional
A property on a step or job that accepts an expression; the step/job runs only when the expression evaluates truthy. Example. When placed on a job, or status check functions allow conditional execution based on upstream job outcomes.

include/exclude
Sub keys of matrix.include and matrix.exclude that let you add one off dimension combinations (include) or remove specific cells from the generated matrix (exclude) without rewriting the entire axis definitions.

J.

job
A named unit of work inside a workflow, composed of sequential steps. Jobs run in parallel by default (unless creates ordering). Each job gets its own fresh runner environment. Data is not automatically shared between jobs, use artifacts or outputs.

job DAG
The directed acyclic graph formed by dependencies between jobs. GitHub resolves this graph to determine which jobs can run in parallel and which must wait. Cycles are not allowed and will fail validation.

job output
A value a job makes available to downstream jobs via. The value must first be set as a step output (GITHUB OUTPUT), then mapped through the job's block. Consuming jobs reference it with.

L.

least privilege
The security principle of granting only the permissions a job actually needs. Applied in GitHub Actions by setting at the workflow or job level to restrict the GITHUB TOKEN scope (e.g., ). Over permissioned tokens are a common attack surface.

M.

marketplace action
An action published to the GitHub Actions Marketplace, a public directory of community and vendor provided actions. Discoverable at github.com/marketplace/actions. Quality varies; evaluate trust before use (see SHA pinning, supply chain security).

matrix strategy
A job level configuration (strategy.matrix) that generates multiple job instances by substituting variable values across one or more axes. Example: combined with produces four parallel jobs. Enables broad compatibility testing without duplicating job definitions.

N.

needs
A job level key listing one or more job IDs that must complete successfully before this job starts. Creates an explicit dependency edge in the job DAG. A job with also implicitly gains access to the outputs of the listed jobs via the needs context.

O.

OIDC (OpenID Connect)
A token based protocol GitHub Actions supports to let workflows authenticate to external cloud providers without storing long lived credentials. The workflow requests a signed JWT from GitHub's OIDC endpoint; the cloud provider validates the token's claims (repository, branch, environment) against a configured trust policy and issues a short lived cloud credential.

P.

path filter
A trigger refinement that restricts workflow runs to events where at least one changed file matches a glob pattern. Declared under or. For example, skips runs that only touch documentation.

permissions
A workflow or job level block that sets the scopes granted to GITHUB TOKEN. Keys correspond to GitHub API resource areas (contents, issues, etc.); values are read, write, or none. Setting permissions at the job level overrides the workflow level defaults for that job only.

protection rule
A constraint attached to a deployment environment that must be satisfied before a job deploying to that environment can proceed. Current rule types include required reviewers, wait timers, and branch restrictions.

pull request
A workflow trigger that fires on pull request activity (opened, synchronize, reopened, etc., configurable via ). For PRs from forks, the workflow runs with read only permissions and no access to secrets, as a security measure. Compare with pull request target.

pull request target
A variant of the pull request trigger that runs in the context of the base branch rather than the head (PR) branch. It has access to secrets and elevated permissions, making it suitable for tasks like labeling or posting comments, but it is dangerous if it checks out and runs code from the fork without isolation.

push event
A trigger that fires when commits are pushed to a matching branch or tag. The most common trigger for CI runs. Combine with or filters to target specific refs.

R.

required reviewer
A person or team listed in a deployment environment's protection rules. When a job targets that environment, GitHub pauses the run and sends a review request. The job resumes only after an approved reviewer clicks "Approve and deploy" (or is bypassed, if configured).

restore keys
A fallback list in that GitHub tries in order when the primary key produces no hit. Each entry is a key prefix; GitHub uses the most recently created cache that starts with that prefix. Enables graceful partial cache hits when the exact key is new (e.g., after a lockfile change).

reusable workflow
A file that exposes itself as callable via. Other workflows invoke it with. It runs as its own job (on its own runner) and supports inputs and outputs, making it the right tool for sharing multi job pipelines across repositories.

runner
The machine or container that executes a job's steps. Receives jobs from GitHub's queue, executes them in order, and reports results back. Can be GitHub hosted or self hosted.

runs on
The job level key that selects which runner executes the job. Accepts a label string (, ) or a list of labels that a self hosted runner must match. Determines the OS, pre installed tools, and billing model.

S.

schedule (cron)
A trigger  that fires the workflow on a cron style schedule expressed in UTC. Uses standard five field cron syntax. Scheduled runs always target the default branch. Note: GitHub may delay or skip runs during high load periods, verify current SLA in docs.

secret
An encrypted value stored in GitHub (repository, environment, or organization scope) and injected into workflow steps as an environment variable. Secret values are masked in logs. Secrets are not accessible to workflows triggered from forked pull requests (except via pull request target with explicit configuration).

secret masking
GitHub's automatic redaction of known secret values from workflow log output. Any string that matches a registered secret is replaced with. Not foolproof, secrets split across lines or encoded differently may not be masked, which is why avoiding printing secrets to logs is still best practice.

self hosted runner
A machine (physical, VM, or container) that you register with GitHub and manage yourself. Useful for specialized hardware, private network access, custom software, or cost control on high volume workloads. Carries additional security responsibility: use ephemeral runners and network isolation to reduce risk.

setup action
An action (conventionally named ) that installs a language runtime or tool on the runner and adds it to PATH. Examples. Typically the first step in a job that needs a specific toolchain version.

SHA pinning
The practice of referencing an action at a full commit SHA  rather than a mutable tag  or branch. Prevents a compromised or changed tag from silently altering what code runs in your pipeline. Considered a supply chain security best practice for third party actions.

sharding
Splitting a large test suite across multiple parallel jobs so total wall clock time is reduced. Typically implemented with a matrix where each job receives a shard index and total shards count, then runs only its slice. The critical path job duration shrinks roughly proportionally to the number of shards.

step
A single task within a job, executed sequentially. A step is either a shell command  or an action invocation. Steps share the same runner filesystem and environment within a job; outputs flow forward via GITHUB OUTPUT or GITHUB ENV.

step output
A key value pair a step publishes by writing to the file at $GITHUB OUTPUT. Available to later steps in the same job as, and can be promoted to a job output for cross job consumption.

steps context
The steps object in expressions, scoped to the current job. Contains the outputs, result (success/failure/skipped/cancelled), and conclusion of previously completed steps. Referenced as or.

supply chain security
The practice of protecting the integrity of third party code introduced into a pipeline (actions, dependencies, base images). In GitHub Actions this includes SHA pinning, reviewing action permissions, using Dependabot for action version updates, and preferring well maintained or GitHub official actions.

T.

trigger
The configuration under that specifies which events cause a workflow to run. A workflow can listen on multiple triggers simultaneously. Each trigger can carry filters (branches, paths, types, schedules) to narrow exactly when it fires.

U.

upload artifact
An action  that packages a file or directory and stores it on GitHub's artifact storage for the duration of the run (and beyond, per the configured retention policy). Enables passing build outputs to downstream jobs or making them available for download after the run completes.

W.

wait timer
A deployment environment protection rule that introduces a mandatory delay (specified in minutes) before a waiting deployment job is allowed to proceed, even if no reviewer approval is required. Provides a window to abort an unintended deployment.

workflow
The top level automation unit in GitHub Actions, defined as a YAML file under. A workflow consists of one or more jobs, triggered by one or more events. Multiple workflows can coexist in a repository and run independently.

workflow call
The event that makes a workflow reusable. A workflow with can be invoked by other workflows using. It declares typed inputs (string, boolean, number, choice) and secrets (inherited or declared), and can expose outputs back to the caller.

workflow dispatch
A manual trigger that adds a "Run workflow" button to the GitHub Actions UI and exposes an API endpoint. Accepts typed inputs (string, boolean, choice, environment) so operators can parameterize runs without editing files. Useful for release workflows or on demand operations.

Verify specific limits, quotas, pricing, and exact syntax against the GitHub Actions documentation, details change with platform updates.
