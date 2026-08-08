---
tags: [git, workflow, trunk-based-development, branching, team, concepts]
---

# Git Workflow & Trunk-Based Development — Integrating Cleanly With a Team: The CONCEPTS Ladder

Most teams do not have a Git problem; they have a Git *workflow* problem. The commands work fine — what breaks is how a group of people share one history without trampling each other, without week-long merge nightmares, and without producing a log nobody can read. This ladder assumes you already know Git the tool (commits, branches, merge, rebase, reflog — the prerequisite `git` guide). It climbs from the everyday push/pull loop up to designing a complete workflow for a team, treating branching strategy, commit hygiene, feature flags, and conflict resolution as the social and engineering systems they actually are. Each rung names the cluster of ideas you must own before the next makes sense; each handle is the concrete artifact that proves you own it.

---

## Rung 1 — [Beginner] The Shared Repository Loop: Pull, Commit, Push Without Stepping on Anyone

**Cluster: Reconciling local history with a moving remote**

A shared repository is not a backup of your laptop — it is a meeting point where your local history and a remote history that other people are also changing must be reconciled. The everyday loop is fetch the latest, do your work, commit, and push — but the push can be rejected, and understanding *why* is the whole lesson. A push is rejected when the remote branch has moved since you last fetched: Git refuses to let you overwrite commits you have never seen. The fix is to integrate the remote's new work into yours first (pull, which is fetch plus integrate) and then push. The distinction between `git fetch` (download remote state into remote-tracking branches, change nothing of mine) and `git pull` (fetch then merge or rebase into my current branch) is the foundation everything else builds on, because it is the difference between *looking* at what the team did and *combining* it with what you did.

```mermaid
sequenceDiagram
    participant Local as Your Clone
    participant Remote as origin

    Note over Local,Remote: git fetch, downloads only
    Local->>Remote: fetch
    Remote-->>Local: updates origin/main tracking branch

    Note over Local,Remote: git pull, fetch plus integrate
    Local->>Remote: pull
    Remote-->>Local: new commits
    Local->>Local: merge or rebase into current branch

    Note over Local,Remote: push rejected when diverged
    Local->>Remote: push
    Remote-->>Local: rejected, remote has commits you have not seen
    Local->>Local: pull to integrate, then push again
```
*`fetch` only looks; `pull` looks and combines; a rejected push means you must combine before you can push again.*

Remote-tracking branches like `origin/main` are your local snapshot of where the remote was at your last fetch — they are how Git can tell you that you are "ahead" (you have commits the remote lacks), "behind" (the remote has commits you lack), or "diverged" (both, the dangerous case). Reading these states correctly is the difference between a calm reconcile and a panicked force-push that destroys a teammate's work.

**Handle:** Simulate a two-person collision by cloning a repo twice, committing and pushing from clone A, then committing in clone B and watching the push get rejected — then narrate, using the ahead/behind/diverged language, exactly what state clone B is in and reconcile it cleanly without losing either commit.

---

## Rung 2 — [Beginner] The Commit as a Message to Strangers: Atomic Commits and Hygiene

**Cluster: A commit as communication, not a save button**

A commit is a message addressed to a future stranger — a teammate reviewing your PR, a colleague bisecting a regression in two years, or you yourself having forgotten everything. That reframing changes every habit. A commit message wants a concise imperative subject line ("Add retry to payment webhook") and, when the change is non-trivial, a body that explains *why* the change was made and what alternatives were rejected — because the diff already shows *what* changed, and the *why* is the part that evaporates from memory. The convention of the imperative mood ("Fix", "Add", "Remove") exists so the subject reads as a command describing what applying the commit will do, matching Git's own generated messages.

Atomicity is the other half. An atomic commit is one logical change — buildable, testable, and revertable entirely on its own, mixing nothing unrelated. The payoff is concrete and compounding: atomic commits make code review legible, make `git revert` a precise scalpel instead of a sledgehammer, and make `git bisect` able to pin a bug to a single meaningful change rather than a thousand-line dump. The everyday tool that makes this possible is `git add -p` (patch mode), which stages individual hunks so that a day of mixed work becomes several clean, separately-described commits instead of one undifferentiated blob.

**Handle:** Take a working tree that contains three unrelated changes intermingled across files, and using `git add -p`, produce three atomic commits each with a proper imperative subject and a body explaining why — then show that each commit builds on its own.

---

## Rung 3 — [Novice] Pull Requests as the Integration Gate: Reviewable Units of Work

**Cluster: The PR as the contract for entering shared history**

Regardless of branching model, the pull request (or merge request) is the near-universal gate through which work enters a shared branch: a self-contained change that is reviewed by a human and verified by automation before it lands. The single biggest lever on whether this gate helps or hurts is PR *size*. A small PR gets a careful review in minutes; a 2,000-line PR gets a rubber-stamp "LGTM" because no human can actually hold it in their head, which defeats the entire purpose of review. Scoping work into small, independently-reviewable units is therefore not a nicety — it is the skill that makes the gate function. A good PR also carries a description that supplies the context the diff cannot: the why, the approach, the risks, how to test it.

Mechanically, a PR has a *base* branch and a *head* branch, and the diff a reviewer sees is computed against the merge base — which is why keeping the branch current (the next rung) matters for keeping reviews clean. Responding to feedback has a team-dependent etiquette: adding follow-up commits preserves the review conversation's chronology, while amending or rebasing produces a cleaner final history but can invalidate in-progress review threads. Knowing which your team prefers, and why, is part of integrating cleanly.

**Handle:** Take a feature large enough to be unreviewable as one PR and write a decomposition plan that splits it into a sequence of small PRs, each independently reviewable and shippable, with a one-line rationale for each split and a note on what order they merge in.

---

## Rung 4 — [Novice] Keeping a Branch Current: Rebase-to-Update vs. Merge-from-Main

**Cluster: Fighting divergence on a moving target**

The integration branch does not hold still while you work. Every commit your teammates land moves it forward and increases the distance — the divergence — between your branch and the target you must eventually merge into. A branch that never syncs becomes a time bomb: the longer it waits, the larger and more dangerous the eventual conflict resolution. So the discipline is to keep your branch current, and there are exactly two ways to do it. You can *rebase* your branch onto the latest integration branch, replaying your commits on top of it to produce a linear history as if you had started today; or you can *merge* the integration branch into yours, which preserves the true shape and adds a merge commit each time.

The choice is a real trade-off, not a style preference. Rebasing gives a clean linear history that reads well and bisects well, but it rewrites your local commit hashes (fine while the branch is private, dangerous once shared) and replays conflicts commit-by-commit. Merging never rewrites history and resolves conflicts once, but it sprays "Merge branch main into feature" commits across your history and produces a graph future readers must untangle. Most teams standardize on one for branch-updating; knowing which your team chose, why, and how to execute it cleanly — including the conflicts that surface — is the rung.

```mermaid
flowchart TD
    A["Feature branch, behind main"] --> B{"Update how?"}
    B -->|Rebase| C["Replay feature commits on top of main<br/>(linear history, hashes rewritten)"]
    B -->|Merge| D["Merge main into feature<br/>(merge commit added, hashes unchanged)"]
    C --> E["Clean, bisect-friendly log"]
    D --> F["True history preserved, extra merge commits"]
```
*Same starting point, two different shapes of history at the end.*

**Handle:** Set up a feature branch and let the integration branch advance with conflicting and non-conflicting commits, then update the branch *both* ways in separate clones — once by rebase, once by merge — and produce a side-by-side comparison of the two resulting history graphs with a written account of what a reviewer and a future bisect would see in each.

---

## Rung 5 — [Intermediate] Resolving Conflicts at Team Scale: Semantic, Not Just Textual

**Cluster: Conflicts Git catches and conflicts it cannot**

A conflict is Git telling you it cannot decide between two changes to the same region — and resolving it well means reading the markers as structured data (ours / merge-base / theirs) rather than deleting lines until the file compiles. Turning on `diff3`-style conflict output adds the merge base to the markers, which transforms resolution from guessing into reasoning: you can see what *both* sides started from and what each *intended*, so you can construct a resolution that honors both intents instead of arbitrarily picking a side. On long-running or repeated rebases, `git rerere` (reuse recorded resolution) remembers how you resolved a given conflict and replays it automatically, turning a recurring chore into a one-time decision.

The deeper and more dangerous truth is that Git only detects *textual* conflicts — two edits to the same lines. It is blind to *semantic* conflicts, where two changes merge with zero textual conflict yet break each other: one developer renames a function while another adds a new call to the old name on a different line, and the merge is clean but the build is broken. No conflict markers appear. This is why the only valid definition of "resolved" is "builds and passes tests," never "no markers left," and why a fast CI pipeline and a culture of small, frequent integration are the real defenses against semantic conflicts — they shrink the window in which two changes can silently diverge.

**Handle:** Engineer two scenarios in a repo — one textual conflict you resolve using `diff3` markers while narrating each hunk as ours/base/theirs, and one *semantic* conflict that merges cleanly but breaks the build — and write up how a CI gate or review step is what actually catches the second.

---

## Rung 6 — [Intermediate] The Branching-Strategy Landscape: Git-Flow, GitHub Flow, Trunk-Based

**Cluster: Models distinguished by how long a branch lives**

There is a small landscape of named branching models, and the way to understand it is to stop memorizing diagrams and find the single variable that actually separates them: *how long a branch lives before it integrates*, and therefore how much divergence and merge risk it accumulates. At one extreme, Git-Flow defines several long-lived branches — a develop branch, release branches, hotfix branches, and main — with elaborate rules for how work flows between them; it suits projects with explicit versioned releases and parallel maintenance of old versions, but it maximizes branch lifetime and merge complexity. In the middle, GitHub Flow keeps just main plus short feature branches that open a PR, get reviewed, and merge quickly. At the other extreme, trunk-based development pushes branch lifetime toward zero: everyone integrates to one trunk at least daily, branches live for hours, and the trunk is always releasable.

```mermaid
flowchart LR
    A["Git-Flow<br/>(develop, release, hotfix branches)"] -->|shorter branch life| B["GitHub Flow<br/>(main + short feature branches)"]
    B -->|shorter branch life| C["Trunk-Based Development<br/>(branches live hours, daily integration)"]
```
*The models differ on one axis: how long a branch is allowed to live before it integrates.*

Each model is a fit for a context, not a verdict on quality. Git-Flow's overhead is justified when you genuinely ship discrete versions to customers who stay on old releases; it is pure ceremony for a team deploying a web app continuously. Trunk-based development's daily integration depends on a fast, trustworthy CI pipeline and a team disciplined about small batches; without those it degrades into a broken trunk. The skill is mapping a model to the real constraints — team size, release cadence, review culture, CI maturity — and, just as usefully, *diagnosing* which model a team is actually running (often by accident) from the shape of its branch graph.

**Handle:** Produce a one-page comparison of Git-Flow, GitHub Flow, and trunk-based development organized around branch lifetime and merge risk, then examine a real or seeded repository's branch list and history graph and argue which model it is actually running and whether that fits its apparent context.

---

## Rung 7 — [Advanced] Trunk-Based Development in Practice: Small Batches and Continuous Integration

**Cluster: Discipline, not a Git trick**

Trunk-based development is not a configuration you turn on; it is a discipline built on three commitments: keep every change small, integrate to the trunk constantly (at least daily), and keep the trunk releasable at every moment. The reason it works is mechanical and follows directly from rung 4: merge pain scales with divergence, and divergence scales with how long a branch lives, so collapsing branch lifetime toward hours collapses merge pain toward zero. The merge hell that long-lived branches create — the dreaded multi-day integration of a branch that drifted for two weeks — simply cannot form when nothing diverges for more than a day. The non-negotiable enabler is a fast, trustworthy continuous-integration pipeline: trunk-based development moves the integration risk from a rare, huge, manual merge to a constant, tiny, automated check, and that only works if the check is fast and you trust it enough to keep the trunk green.

The hard part is landing *large* work this way, because a big feature does not fit in a daily increment. The techniques are real engineering, not Git commands: branch by abstraction (introduce a seam, build the new implementation behind it, switch over, remove the old one — all on trunk), splitting a change into a sequence of independently-safe increments, and keeping incomplete work invisible rather than unmerged. That last technique — shipping incomplete code to the trunk without exposing it — is exactly what the next rung, feature flags, provides.

**Handle:** Take a feature substantial enough to traditionally warrant a two-week branch and write an incremental landing plan that lands it on trunk in daily-or-smaller increments, each one keeping the trunk green and releasable, naming where you would use branch-by-abstraction and where you would need a feature flag.

---

## Rung 8 — [Advanced] Feature Flags: Decoupling Deploy From Release

**Cluster: Separating shipping code from exposing a feature**

Feature flags are the keystone that makes trunk-based development practical, because they break a coupling people assume is fundamental: that deploying code and releasing a feature to users are the same event. A flag is a runtime conditional that decides whether a code path is active, controlled from outside the code (config, a flag service, a dashboard). With flags, you can merge unfinished work to the trunk behind a flag that is off — it ships *dark*, present in production but invisible — then turn it on for internal users, then for one percent of traffic, then for everyone, all without another deploy. This is what lets a half-built feature live on the trunk instead of on a long-lived branch, and it is what lets a risky change roll out gradually with a kill switch ready if something breaks.

```mermaid
stateDiagram-v2
    [*] --> Off: merged to trunk, dark
    Off --> Internal: enabled for internal users
    Internal --> Percentage: gradual rollout begins
    Percentage --> Full: 100% of traffic
    Full --> Removed: flag cleanup
    Removed --> [*]
    Percentage --> Off: kill switch, rollback
```
*The flag, not the deploy, controls what users actually see at each stage.*

But flags are inventory, and inventory has a carrying cost. Every live flag doubles a potential code path, and N flags create up to 2^N theoretical combinations that no test suite can fully cover — so flags left in after they have served their purpose are pure technical debt and a real source of bugs. The discipline is to know the *category* of each flag because categories have radically different lifespans: a release toggle should be removed within days of full rollout; an ops/kill switch may live for years by design; an experiment toggle dies when the experiment concludes; a permissioning toggle is effectively permanent. Treating a short-lived release toggle as if it were permanent infrastructure is how teams accumulate hundreds of stale flags and a codebase nobody can reason about.

**Handle:** Take a risky change (a data migration or a rewrite of a hot path) and design a complete flagged rollout — dark launch behind an off flag, gradual enable from internal to percentage to full, a kill switch, and an explicit cleanup step — categorizing the flag and stating its intended lifespan, presented as the alternative to a long-lived branch.

---

## Rung 9 — [Expert] Investigating and Recovering Shared History: Bisect, Blame, and Safe Rewrites

**Cluster: Forensics and repair on history other people share**

When a regression appears and nobody knows which of the last three hundred commits caused it, `git bisect` turns a hopeless linear hunt into a logarithmic one: mark a known-good and a known-bad commit, and Git binary-searches the range, checking out midpoints for you to test until it isolates the single introducing commit — and `git bisect run <script>` automates the testing entirely. The crucial connection to the earlier rungs is that bisect is only fast and trustworthy if the team's commits were atomic and the build stayed green at every commit; a history full of broken intermediate states or thousand-line dumps makes bisect either useless or misleading. Hygiene is not aesthetics — it is debuggability. Alongside bisect, `git blame` and log archaeology let you recover the *why* behind a line of code before you change it, so you do not delete a workaround whose reason has been forgotten.

The rarest and most dangerous team operation is rewriting *shared* history — purging a leaked secret or a giant binary that was committed by accident. Because rewriting produces new hashes for every affected commit, it strands every collaborator who has the old hashes, so it is a last resort done as a coordinated operation: everyone stops, someone rewrites and force-pushes with `--force-with-lease` (which refuses to clobber commits the rewriter has not seen), and everyone re-syncs from the new history together with clear communication. Knowing both how to do it and why to avoid it is the expert's judgment.

**Handle:** Run `git bisect` (manually and then with `bisect run`) on a seeded regression to pin the introducing commit, write a short note on why atomic green commits made it fast, and separately produce a coordinated-rewrite runbook for purging an accidental large file that ensures no teammate loses work.

---

## Rung 10 — [Master] Designing the Workflow: Fitting Strategy, Policy, and Guardrails to the Team

**Cluster: The workflow as a designed system**

At the top, a Git workflow is a system you design and defend as a whole, not a pile of habits. It has four coupled layers. The *branching model* (rung 6) sets how work flows. The *merge policy* decides what the readable history becomes: a merge commit preserves branch topology and authorship, rebase-and-merge produces a linear history, and squash-merge collapses each PR to one commit — clean main, lost intra-PR granularity — and each choice has downstream consequences for review, revert, and bisect that you must own. The *conventions* — commit message format, PR size norms, the flag-lifecycle discipline from rung 8 — are the cultural agreements. And the *guardrails* — protected branches, required status checks, required reviews, CODEOWNERS — are how you encode all of the above in the platform so the workflow survives without depending on everyone remembering it.

Designing well means fitting these to the team's actual constraints — size, regulatory and audit needs, release cadence, monorepo versus polyrepo, and especially CI maturity, because trunk-based development without fast CI is a broken trunk — rather than to whatever is fashionable. Just as important is evolution: most real work is moving a team *off* a workflow that is silently costing them (chronic merge hell, unreviewable PRs, hundreds of stale flags) toward a better one incrementally, without a big-bang migration that nobody can absorb. The master can audit an unfamiliar team's repo and process cold, diagnose where the workflow is leaking time, and propose a defensible target state with a migration path that the team can actually walk.

**Handle:** Author a one-page Git workflow standard for a specific team: the chosen branching model and merge policy with their rationale, the commit/PR/flag conventions, the platform guardrails that encode them, and an incremental migration path from a named broken state to the target — defensible against the obvious objections.
