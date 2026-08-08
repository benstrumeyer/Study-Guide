Git Workflow. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/high-level-lesson.md)
5. [The Shared Repository Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L01-the-shared-repository-loop.md)
6. [The Commit As A Message To Strangers](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L02-the-commit-as-a-message-to-strangers.md)
7. [Pull Requests As The Integration Gate](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L03-pull-requests-as-the-integration-gate.md)
8. [Keeping A Branch Current](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L04-keeping-a-branch-current.md)
9. [Resolving Conflicts At Team Scale](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L05-resolving-conflicts-at-team-scale.md)
10. [The Branching Strategy Landscape](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L06-the-branching-strategy-landscape.md)
11. [Trunk Based Development In Practice](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L07-trunk-based-development-in-practice.md)
12. [Feature Flags Decoupling Deploy From Release](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L08-feature-flags-decoupling-deploy-from-release.md)
13. [Investigating And Recovering Shared History](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L09-investigating-and-recovering-shared-history.md)
14. [Designing The Workflow](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/lessons/L10-designing-the-workflow.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/git-workflow/dictionary.md)


Part 1. Index.

Git Workflow & Trunk Based Development, Integrating Cleanly With a Team.
From the everyday pull/push loop to designing a team's whole branching strategy, commit hygiene, conflicts at scale, trunk based development, and feature flags as the alternative to long lived branches.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the shared repository loop: pull, commit, push without stepping on anyone
L02: the commit as a message to strangers: atomic commits and hygiene
L03: pull requests as the integration gate: reviewable units of work
L04: keeping a branch current: rebase to update vs. merge from main
L05: resolving conflicts at team scale: semantic, not just textual
L06: the branching strategy landscape: git flow, github flow, trunk based
L07: trunk based development in practice: small batches and continuous integration
L08: feature flags: decoupling deploy from release
L09: investigating and recovering shared history: bisect, blame, and safe rewrites
L10: designing the workflow: fitting strategy, policy, and guardrails to the team


Part 2. Rubric.

Git Workflow & Trunk Based Development, Integrating Cleanly With a Team: Self Assessment Rubric (1, 10).

Knowing Git the tool and knowing Git the team practice are two different skills. You can be fluent in rebase and reflog and still create a workflow that grinds a ten person team to a halt with merge hell, week long branches, and a history nobody can read. This rubric measures the second skill: how you use Git to integrate with other humans cleanly. It assumes you already understand commits, branches, merge, and rebase mechanically (that is the prerequisite git guide). Rate yourself on what you can do on demand, in front of teammates, under the pressure of a real deadline, not on what you have read about. The honest gaps are where the work is.

Accuracy note: this rubric describes concepts, practices, and team contracts, not specific command flags, platform UI, or version specific behavior. Git, hosting platforms (GitHub, GitLab, and others), and feature flag tooling all evolve; always verify specifics against current official documentation for the tools and versions your team actually uses.


Part 3. Concepts.

Git Workflow & Trunk Based Development, Integrating Cleanly With a Team: The CONCEPTS Ladder.

Most teams do not have a Git problem; they have a Git workflow problem. The commands work fine, what breaks is how a group of people share one history without trampling each other, without week long merge nightmares, and without producing a log nobody can read. This ladder assumes you already know Git the tool (commits, branches, merge, rebase, reflog, the prerequisite git guide). It climbs from the everyday push/pull loop up to designing a complete workflow for a team, treating branching strategy, commit hygiene, feature flags, and conflict resolution as the social and engineering systems they actually are. Each rung names the cluster of ideas you must own before the next makes sense; each handle is the concrete artifact that proves you own it.

Rung 1, Beginner The Shared Repository Loop: Pull, Commit, Push Without Stepping on Anyone.

Cluster: Reconciling local history with a moving remote

A shared repository is not a backup of your laptop, it is a meeting point where your local history and a remote history that other people are also changing must be reconciled. The everyday loop is fetch the latest, do your work, commit, and push, but the push can be rejected, and understanding why is the whole lesson. A push is rejected when the remote branch has moved since you last fetched: Git refuses to let you overwrite commits you have never seen. The fix is to integrate the remote's new work into yours first (pull, which is fetch plus integrate) and then push. The distinction between (download remote state into remote tracking branches, change nothing of mine) and (fetch then merge or rebase into my current branch) is the foundation everything else builds on, because it is the difference between looking at what the team did and combining it with what you did.

fetch only looks; pull looks and combines; a rejected push means you must combine before you can push again.

Remote tracking branches like are your local snapshot of where the remote was at your last fetch, they are how Git can tell you that you are "ahead" (you have commits the remote lacks), "behind" (the remote has commits you lack), or "diverged" (both, the dangerous case). Reading these states correctly is the difference between a calm reconcile and a panicked force push that destroys a teammate's work.

Handle: Simulate a two person collision by cloning a repo twice, committing and pushing from clone A, then committing in clone B and watching the push get rejected, then narrate, using the ahead/behind/diverged language, exactly what state clone B is in and reconcile it cleanly without losing either commit.

Rung 2, Beginner The Commit as a Message to Strangers: Atomic Commits and Hygiene.

Cluster: A commit as communication, not a save button

A commit is a message addressed to a future stranger, a teammate reviewing your PR, a colleague bisecting a regression in two years, or you yourself having forgotten everything. That reframing changes every habit. A commit message wants a concise imperative subject line ("Add retry to payment webhook") and, when the change is non trivial, a body that explains why the change was made and what alternatives were rejected, because the diff already shows what changed, and the why is the part that evaporates from memory. The convention of the imperative mood ("Fix", "Add", "Remove") exists so the subject reads as a command describing what applying the commit will do, matching Git's own generated messages.

Atomicity is the other half. An atomic commit is one logical change, buildable, testable, and revertable entirely on its own, mixing nothing unrelated. The payoff is concrete and compounding: atomic commits make code review legible, make a precise scalpel instead of a sledgehammer, and make able to pin a bug to a single meaningful change rather than a thousand line dump. The everyday tool that makes this possible is (patch mode), which stages individual hunks so that a day of mixed work becomes several clean, separately described commits instead of one undifferentiated blob.

Handle: Take a working tree that contains three unrelated changes intermingled across files, and using, produce three atomic commits each with a proper imperative subject and a body explaining why, then show that each commit builds on its own.

Rung 3, Novice Pull Requests as the Integration Gate: Reviewable Units of Work.

Cluster: The PR as the contract for entering shared history

Regardless of branching model, the pull request (or merge request) is the near universal gate through which work enters a shared branch: a self contained change that is reviewed by a human and verified by automation before it lands. The single biggest lever on whether this gate helps or hurts is PR size. A small PR gets a careful review in minutes; a 2,000 line PR gets a rubber stamp "LGTM" because no human can actually hold it in their head, which defeats the entire purpose of review. Scoping work into small, independently reviewable units is therefore not a nicety, it is the skill that makes the gate function. A good PR also carries a description that supplies the context the diff cannot: the why, the approach, the risks, how to test it.

Mechanically, a PR has a base branch and a head branch, and the diff a reviewer sees is computed against the merge base, which is why keeping the branch current (the next rung) matters for keeping reviews clean. Responding to feedback has a team dependent etiquette: adding follow up commits preserves the review conversation's chronology, while amending or rebasing produces a cleaner final history but can invalidate in progress review threads. Knowing which your team prefers, and why, is part of integrating cleanly.

Handle: Take a feature large enough to be unreviewable as one PR and write a decomposition plan that splits it into a sequence of small PRs, each independently reviewable and shippable, with a one line rationale for each split and a note on what order they merge in.

Rung 4, Novice Keeping a Branch Current: Rebase to Update vs. Merge from Main.

Cluster: Fighting divergence on a moving target

The integration branch does not hold still while you work. Every commit your teammates land moves it forward and increases the distance, the divergence, between your branch and the target you must eventually merge into. A branch that never syncs becomes a time bomb: the longer it waits, the larger and more dangerous the eventual conflict resolution. So the discipline is to keep your branch current, and there are exactly two ways to do it. You can rebase your branch onto the latest integration branch, replaying your commits on top of it to produce a linear history as if you had started today; or you can merge the integration branch into yours, which preserves the true shape and adds a merge commit each time.

The choice is a real trade off, not a style preference. Rebasing gives a clean linear history that reads well and bisects well, but it rewrites your local commit hashes (fine while the branch is private, dangerous once shared) and replays conflicts commit by commit. Merging never rewrites history and resolves conflicts once, but it sprays "Merge branch main into feature" commits across your history and produces a graph future readers must untangle. Most teams standardize on one for branch updating; knowing which your team chose, why, and how to execute it cleanly, including the conflicts that surface, is the rung.

Same starting point, two different shapes of history at the end.

Handle: Set up a feature branch and let the integration branch advance with conflicting and non conflicting commits, then update the branch both ways in separate clones, once by rebase, once by merge, and produce a side by side comparison of the two resulting history graphs with a written account of what a reviewer and a future bisect would see in each.

Rung 5, Intermediate Resolving Conflicts at Team Scale: Semantic, Not Just Textual.

Cluster: Conflicts Git catches and conflicts it cannot

A conflict is Git telling you it cannot decide between two changes to the same region, and resolving it well means reading the markers as structured data (ours / merge base / theirs) rather than deleting lines until the file compiles. Turning on diff3 style conflict output adds the merge base to the markers, which transforms resolution from guessing into reasoning: you can see what both sides started from and what each intended, so you can construct a resolution that honors both intents instead of arbitrarily picking a side. On long running or repeated rebases, (reuse recorded resolution) remembers how you resolved a given conflict and replays it automatically, turning a recurring chore into a one time decision.

The deeper and more dangerous truth is that Git only detects textual conflicts, two edits to the same lines. It is blind to semantic conflicts, where two changes merge with zero textual conflict yet break each other: one developer renames a function while another adds a new call to the old name on a different line, and the merge is clean but the build is broken. No conflict markers appear. This is why the only valid definition of "resolved" is "builds and passes tests," never "no markers left," and why a fast CI pipeline and a culture of small, frequent integration are the real defenses against semantic conflicts, they shrink the window in which two changes can silently diverge.

Handle: Engineer two scenarios in a repo, one textual conflict you resolve using diff3 markers while narrating each hunk as ours/base/theirs, and one semantic conflict that merges cleanly but breaks the build, and write up how a CI gate or review step is what actually catches the second.

Rung 6, Intermediate The Branching Strategy Landscape: Git Flow, GitHub Flow, Trunk Based.

Cluster: Models distinguished by how long a branch lives

There is a small landscape of named branching models, and the way to understand it is to stop memorizing diagrams and find the single variable that actually separates them: how long a branch lives before it integrates, and therefore how much divergence and merge risk it accumulates. At one extreme, Git Flow defines several long lived branches, a develop branch, release branches, hotfix branches, and main, with elaborate rules for how work flows between them; it suits projects with explicit versioned releases and parallel maintenance of old versions, but it maximizes branch lifetime and merge complexity. In the middle, GitHub Flow keeps just main plus short feature branches that open a PR, get reviewed, and merge quickly. At the other extreme, trunk based development pushes branch lifetime toward zero: everyone integrates to one trunk at least daily, branches live for hours, and the trunk is always releasable.

The models differ on one axis: how long a branch is allowed to live before it integrates.

Each model is a fit for a context, not a verdict on quality. Git Flow's overhead is justified when you genuinely ship discrete versions to customers who stay on old releases; it is pure ceremony for a team deploying a web app continuously. Trunk based development's daily integration depends on a fast, trustworthy CI pipeline and a team disciplined about small batches; without those it degrades into a broken trunk. The skill is mapping a model to the real constraints, team size, release cadence, review culture, CI maturity, and, just as usefully, diagnosing which model a team is actually running (often by accident) from the shape of its branch graph.

Handle: Produce a one page comparison of Git Flow, GitHub Flow, and trunk based development organized around branch lifetime and merge risk, then examine a real or seeded repository's branch list and history graph and argue which model it is actually running and whether that fits its apparent context.

Rung 7, Advanced Trunk Based Development in Practice: Small Batches and Continuous Integration.

Cluster: Discipline, not a Git trick

Trunk based development is not a configuration you turn on; it is a discipline built on three commitments: keep every change small, integrate to the trunk constantly (at least daily), and keep the trunk releasable at every moment. The reason it works is mechanical and follows directly from rung 4: merge pain scales with divergence, and divergence scales with how long a branch lives, so collapsing branch lifetime toward hours collapses merge pain toward zero. The merge hell that long lived branches create, the dreaded multi day integration of a branch that drifted for two weeks, simply cannot form when nothing diverges for more than a day. The non negotiable enabler is a fast, trustworthy continuous integration pipeline: trunk based development moves the integration risk from a rare, huge, manual merge to a constant, tiny, automated check, and that only works if the check is fast and you trust it enough to keep the trunk green.

The hard part is landing large work this way, because a big feature does not fit in a daily increment. The techniques are real engineering, not Git commands: branch by abstraction (introduce a seam, build the new implementation behind it, switch over, remove the old one, all on trunk), splitting a change into a sequence of independently safe increments, and keeping incomplete work invisible rather than unmerged. That last technique, shipping incomplete code to the trunk without exposing it, is exactly what the next rung, feature flags, provides.

Handle: Take a feature substantial enough to traditionally warrant a two week branch and write an incremental landing plan that lands it on trunk in daily or smaller increments, each one keeping the trunk green and releasable, naming where you would use branch by abstraction and where you would need a feature flag.

Rung 8, Advanced Feature Flags: Decoupling Deploy From Release.

Cluster: Separating shipping code from exposing a feature

Feature flags are the keystone that makes trunk based development practical, because they break a coupling people assume is fundamental: that deploying code and releasing a feature to users are the same event. A flag is a runtime conditional that decides whether a code path is active, controlled from outside the code (config, a flag service, a dashboard). With flags, you can merge unfinished work to the trunk behind a flag that is off, it ships dark, present in production but invisible, then turn it on for internal users, then for one percent of traffic, then for everyone, all without another deploy. This is what lets a half built feature live on the trunk instead of on a long lived branch, and it is what lets a risky change roll out gradually with a kill switch ready if something breaks.

The flag, not the deploy, controls what users actually see at each stage.

But flags are inventory, and inventory has a carrying cost. Every live flag doubles a potential code path, and N flags create up to 2 N theoretical combinations that no test suite can fully cover, so flags left in after they have served their purpose are pure technical debt and a real source of bugs. The discipline is to know the category of each flag because categories have radically different lifespans: a release toggle should be removed within days of full rollout; an ops/kill switch may live for years by design; an experiment toggle dies when the experiment concludes; a permissioning toggle is effectively permanent. Treating a short lived release toggle as if it were permanent infrastructure is how teams accumulate hundreds of stale flags and a codebase nobody can reason about.

Handle: Take a risky change (a data migration or a rewrite of a hot path) and design a complete flagged rollout, dark launch behind an off flag, gradual enable from internal to percentage to full, a kill switch, and an explicit cleanup step, categorizing the flag and stating its intended lifespan, presented as the alternative to a long lived branch.

Rung 9, Expert Investigating and Recovering Shared History: Bisect, Blame, and Safe Rewrites.

Cluster: Forensics and repair on history other people share

When a regression appears and nobody knows which of the last three hundred commits caused it, turns a hopeless linear hunt into a logarithmic one: mark a known good and a known bad commit, and Git binary searches the range, checking out midpoints for you to test until it isolates the single introducing commit, and automates the testing entirely. The crucial connection to the earlier rungs is that bisect is only fast and trustworthy if the team's commits were atomic and the build stayed green at every commit; a history full of broken intermediate states or thousand line dumps makes bisect either useless or misleading. Hygiene is not aesthetics, it is debuggability. Alongside bisect, and log archaeology let you recover the why behind a line of code before you change it, so you do not delete a workaround whose reason has been forgotten.

The rarest and most dangerous team operation is rewriting shared history, purging a leaked secret or a giant binary that was committed by accident. Because rewriting produces new hashes for every affected commit, it strands every collaborator who has the old hashes, so it is a last resort done as a coordinated operation: everyone stops, someone rewrites and force pushes with (which refuses to clobber commits the rewriter has not seen), and everyone re syncs from the new history together with clear communication. Knowing both how to do it and why to avoid it is the expert's judgment.

Handle: Run (manually and then with ) on a seeded regression to pin the introducing commit, write a short note on why atomic green commits made it fast, and separately produce a coordinated rewrite runbook for purging an accidental large file that ensures no teammate loses work.

Rung 10, Master Designing the Workflow: Fitting Strategy, Policy, and Guardrails to the Team.

Cluster: The workflow as a designed system

At the top, a Git workflow is a system you design and defend as a whole, not a pile of habits. It has four coupled layers. The branching model (rung 6) sets how work flows. The merge policy decides what the readable history becomes: a merge commit preserves branch topology and authorship, rebase and merge produces a linear history, and squash merge collapses each PR to one commit, clean main, lost intra PR granularity, and each choice has downstream consequences for review, revert, and bisect that you must own. The conventions, commit message format, PR size norms, the flag lifecycle discipline from rung 8, are the cultural agreements. And the guardrails, protected branches, required status checks, required reviews, CODEOWNERS, are how you encode all of the above in the platform so the workflow survives without depending on everyone remembering it.

Designing well means fitting these to the team's actual constraints, size, regulatory and audit needs, release cadence, monorepo versus polyrepo, and especially CI maturity, because trunk based development without fast CI is a broken trunk, rather than to whatever is fashionable. Just as important is evolution: most real work is moving a team off a workflow that is silently costing them (chronic merge hell, unreviewable PRs, hundreds of stale flags) toward a better one incrementally, without a big bang migration that nobody can absorb. The master can audit an unfamiliar team's repo and process cold, diagnose where the workflow is leaking time, and propose a defensible target state with a migration path that the team can actually walk.

Handle: Author a one page Git workflow standard for a specific team: the chosen branching model and merge policy with their rationale, the commit/PR/flag conventions, the platform guardrails that encode them, and an incremental migration path from a named broken state to the target, defensible against the obvious objections.


Part 4. High Level Lesson.

Git Workflow & Trunk Based Development, Integrating Cleanly With a Team.

Most teams do not have a Git problem; they have a Git workflow problem. The commands work fine, what breaks is how a group of people share one history without trampling each other, without week long merge nightmares, and without producing a log nobody can read. This lesson assumes you already know Git the tool (commits, branches, merge, rebase, reflog). It climbs from the everyday push/pull loop up to designing a complete workflow for a team, treating branching strategy, commit hygiene, feature flags, and conflict resolution as the social and engineering systems they actually are.

By the end you will be able to: reconcile your work with a moving shared history without panic; write commits and PRs that function as real communication and real review, not rubber stamps; keep a branch current and resolve conflicts, including the invisible semantic kind Git cannot see; diagnose and choose a branching model for a team's real constraints; run trunk based development for real, including landing large work safely with feature flags; investigate and, when truly necessary, repair shared history; and design a complete Git workflow, branching model, merge policy, conventions, guardrails, fitted to a team, with a realistic migration path off whatever is broken today.

How to use this lesson: Read it top to bottom once, each level builds directly on the one before it, and later levels lean hard on vocabulary and reasoning from earlier ones. After that, use it as a reference: jump to the level that matches whatever problem you're facing, and use the glossary for quick term lookups. Ask questions out loud as you go; this is designed for spoken back and forth.

The 10 Level Map.

Level 1, The Shared Repository Loop: Pull, Commit, Push Without Stepping on Anyone.

Capability: Explain to a teammate why their push was rejected and walk them through resolving it without panic.

Concepts in this cluster: remote and remote tracking branches, vs., non fast forward rejection, ahead/behind/diverged.

Teaching.

A shared repository is not a backup of your laptop, it is a meeting point where your local history and a remote history that other people are also changing must be explicitly reconciled. Git does not merge changes automatically in real time the way a live collaborative doc does; it forces reconciliation onto your own machine, on your own terms, before your work is allowed to enter the shared history. That's a deliberate design choice: automatic real time merging is fine for prose, but it would silently corrupt code.

A remote (conventionally named origin) is just a named URL recorded in. When you clone, Git also creates remote tracking branches like, a read only local snapshot of where the remote was at your last fetch. They do not update live; they are only ever moved by (or, which wraps it). Confusing "I fetched" with "I'm current" is the single most common beginner trap: could be hours stale.

downloads new objects and updates your remote tracking branches, full stop. It never touches your working tree or your local branches. is fetch plus an automatic integration step (historically a merge, though the default varies by config), it makes a decision on your behalf. Many experienced developers prefer to fetch, look, and then explicitly choose how to integrate.

A push advances the remote's branch pointer to your commit, but only if it's a fast forward, your commit must be a direct descendant of the remote's current tip. If the remote has moved since your last fetch, your push is a non fast forward and gets rejected. This is not an error to route around, it's the remote correctly refusing to silently discard commits you haven't seen. The fix is always: fetch, integrate, then push again. Never force push to fix a rejection on a shared branch, that's how you destroy a teammate's work.

After fetching, tells you your position on a spectrum: ahead (you have commits the remote lacks, push freely), behind (the remote has commits you lack, integrate before you have anything to push), or diverged (both, you must integrate before pushing). Diverged is not a disaster; it's the normal state of two people working in the same repo at once. shows your unshared commits; shows the remote's commits you haven't absorbed yet.

Prove it: Simulate a two person collision, clone a repo twice, push from clone A, then commit in clone B without fetching first. Watch B's push get rejected. Narrate B's state using ahead/behind/diverged language, then reconcile cleanly (fetch, rebase or merge, push) without losing either commit.

Level 2, The Commit as a Message to Strangers: Atomic Commits and Hygiene.

Capability: Look at a diff with three unrelated changes mixed in and stage them into three clean, separately described commits.

Concepts in this cluster: commit message anatomy (subject/body), imperative mood, atomic commits, (patch mode) and hunks.

Teaching.

A commit is a message addressed to a future stranger, a reviewer, someone bisecting a regression in two years, or you yourself having forgotten everything. The diff already shows what changed; the message's entire job is to carry the why, which otherwise evaporates.

A good commit message has a subject line (roughly 50 characters, imperative mood, "Add retry to payment webhook," not "Added" or "Adds", because it mirrors Git's own generated messages and reads as an instruction) and, for anything non trivial, a body after a mandatory blank line. The body explains why the change was necessary, what alternatives were rejected, and any follow up caveats, never a restatement of the diff. "Changed the loop to use reduce" adds zero information; "switched to reduce to eliminate the mutable accumulator causing a race under concurrent calls" is a real commit body.

Atomicity is the other half. An atomic commit does exactly one logical thing, not one file or one line, but one coherent, separable concern. The test is threefold: does it build on its own, is it testable on its own, and is it revertable on its own without dragging along something unrelated? Mixing a refactor with a feature, or two unrelated bug fixes, breaks all three. The payoff compounds: atomic commits make code review legible (a PR reads as a narrative instead of a wall of diff), make a precise scalpel instead of a sledgehammer, and, critically, foreshadowing Level 9, make reliable, because bisect can only trust a commit's test result if that commit is buildable in isolation.

The everyday tool for achieving atomicity from a messy working tree is (patch mode): Git splits your diff into hunks, contiguous changed blocks, and lets you interactively stage (y), skip (n), split (s), or manually edit (e) each one. This turns a day of tangled work into several clean commits without discarding anything. lets you verify exactly what's about to be committed before you commit it.

Granularity is a spectrum with failure at both ends: one giant end of day commit defeats review, revert, and bisect entirely; committing every keystroke floods the log with noise. The right grain is "one logical change," where logical is judged by what a reviewer can hold as a standalone unit.

Prove it: Take a working tree with three unrelated changes intermingled across files. Using, produce three atomic commits, each with a proper imperative subject and a why body, and show that each one builds on its own.

Level 3, Pull Requests as the Integration Gate: Reviewable Units of Work.

Capability: Take a 2,000 line feature and explain how you'd ship it as a sequence of small, independently reviewable PRs instead.

Concepts in this cluster: the PR/merge request as gate (human review + CI), base/head branch and merge base, the review quality cliff, PR description, follow up commits vs. amend/rebase, squash on merge, draft PRs, stacked PRs.

Teaching.

The pull request (GitLab: merge request) is the near universal gate through which work enters shared history: a proposal that a head branch be merged into a base branch, gated by human review and a CI pipeline. It sits on top of whatever branching model a team uses, it isn't a branching strategy itself. The gate has two sides: humans, who read the diff and ask questions, and automation, which runs tests and checks. A green CI run means the checks that exist didn't fail, it does not certify correctness beyond what's actually tested.

The diff a reviewer sees is computed against the merge base, the most recent commit the two branches share. If your branch has sat for days while main advanced, the diff looks clean (relative to Monday's main) even though it will actually integrate on top of Thursday's main. That drift is exactly what Level 4 addresses.

Size dominates everything else. There's a review quality cliff: below some threshold a reviewer can hold the whole diff in working memory and catch real issues; above it, review degrades into scanning, and "LGTM" becomes a surrender rather than an endorsement. This isn't a criticism of reviewers, it's a cognitive load fact, and it's entirely within the author's control via scoping, not the reviewer's via diligence. Structural complexity matters as much as raw line count: a well scoped PR that does one thing is reviewable even at moderate length; a PR that mixes refactor, feature, and dependency bump is hard to review even when short, because the reviewer can't separate intentional change from side effect.

A PR description supplies context the diff physically cannot: what the change does, why, what's risky, and how to test it, a blank description forces the reviewer to reverse engineer intent, and "LGTM" on a description less PR is often the reviewer covering for having nothing meaningful to say.

Responding to review feedback has team dependent etiquette. Adding follow up commits preserves the conversation's chronology, reviewers can see what was asked and what changed. Using or rebasing mid review produces a cleaner final history but orphans comment threads pointing at now rewritten lines. Many teams resolve the tension with squash on merge: since all commits collapse into one at merge time anyway, the author can commit freely during review without anyone caring about intermediate noise.

A draft PR signals "CI should run and I want a place to track this, but don't review yet." Stacked PRs let a large feature land as a dependency chain (PR B based on PR A) so each piece gets reviewed independently without waiting on the whole chain, at the cost of needing discipline to rebase the stack when an earlier PR changes.

Prove it: Write a decomposition plan that splits an unreviewable feature into a sequence of small, independently shippable PRs, each with a one line rationale and a stated merge order.

Level 4, Keeping a Branch Current: Rebase to Update vs. Merge from Main.

Capability: Articulate the trade off between rebase to update and merge from main in terms of what a reviewer and a future bisect will see.

Concepts in this cluster: divergence, rebase to update vs. merge from main, linear vs. branching history, the ours/theirs orientation flip, force with lease, team standardized branch update strategy.

Teaching.

The integration branch doesn't hold still. Every commit your teammates land increases the divergence, the distance, between your branch and the target you'll eventually merge into. A branch that never syncs is a time bomb: the pain of the eventual reconciliation grows with how long it waited, because each commit that landed on main was a decision made without knowledge of your branch. There are exactly two ways to close that gap.

Rebase to update  replays your branch's commits, one at a time, onto the current tip of main. The result is linear history, no branch symbols, no merge nodes, as if you'd written your commits directly on today's main. This is easier for a reviewer to follow and cleaner for (Level 9) to traverse. But it rewrites your commits' SHAs, so it's only safe while the branch is genuinely private, the moment someone else has pulled it, rebasing strands their copy. Conflicts surface one commit at a time during the replay, which some find more focused and others find more tedious than a single merge session.

The single biggest trap here: ours/theirs flips during rebase. In a normal merge, "ours" is your branch and "theirs" is the incoming branch, intuitive. During a rebase, Git's frame is reversed: "ours" is the branch you're rebasing onto (main), and "theirs" is the commit of yours being replayed. Misreading this direction is the single most common source of silently discarding your own work mid rebase, you resolve confidently, and your feature logic quietly vanishes because you accepted "ours" thinking it meant your code.

Merge from main  computes the diff between the common ancestor and main's tip, applies it onto your branch, and records a merge commit with two parents. History stays non linear, it's an honest record of how the work actually happened in parallel, but repeated merges accumulate "Merge branch main into feature" commits that carry no information for a reviewer and add nodes bisect must traverse.

Neither is objectively better: rebase optimizes for a legible final history at the cost of the literal record; merge optimizes for an accurate record at the cost of legibility. This is why the choice is normally team standardized, not personal, if half the team rebases and half merges, review tools that pin comments to specific SHAs get orphaned by rebases, and rebasing a branch someone else is stacked on top of silently breaks their work.

Whichever you use, always push a rebased branch with, never plain. Lease checks that the remote hasn't moved since your last fetch before overwriting it, it fails safely instead of silently discarding a colleague's push.

Prove it: Set up a feature branch, let main advance with both conflicting and non conflicting commits, then update the branch both ways in separate clones. Produce a side by side graph comparison with a written account of what a reviewer and a future bisect would see in each.

Level 5, Resolving Conflicts at Team Scale: Semantic, Not Just Textual.

Capability: Describe a real semantic conflict that passed a clean merge, and explain how CI or review would have caught it.

Concepts in this cluster: conflict markers, diff3/zdiff3, ours/base/theirs reasoning, textual vs. semantic conflicts, the build green definition of resolved.

Teaching.

When Git can't automatically reconcile a hunk, it writes conflict markers, directly into the file. Read as structured data: everything between the first two markers is "ours" (HEAD), everything below is "theirs" (the incoming branch). But the default two way view only shows you the competing answers, not the shared starting point, which makes it hard to reason about intent.

Enabling diff3 (, or the refined zdiff3) adds a third section, showing the merge base, what the code looked like before either side touched it. With base visible, resolution stops being "pick a side" and becomes "construct a version that honors both intents": read the base, read what "ours" was trying to accomplish, read what "theirs" was trying to accomplish, then write the result that satisfies both, sometimes verbatim neither.

For long lived branches rebased repeatedly, the same conflict can recur multiple times. ("reuse recorded resolution," enabled via ) records how you resolved a conflict and replays that resolution automatically the next time the identical hunk appears, still worth spot checking, since it's mechanical replay, not renewed reasoning.

The deepest and most dangerous concept in this level: Git only detects textual conflicts, two edits to the same lines. It is completely blind to semantic conflicts, two changes that touch different lines, merge with zero markers, and still break each other. Three canonical patterns: a function renamed on one branch while a new caller on another branch still uses the old name; a utility moved to a new module while a new file elsewhere still imports it from the old location; a unit changed (dollars to cents) on one branch while a new caller on another feeds in the old unit. In every case the merge is textually clean and the build is broken, and Git never knew.

This is why "no markers remaining" is the wrong definition of resolved. Clearing markers only means you edited the file, it says nothing about correctness. The only valid definition is: the build is green and the relevant tests pass. A CI gate that builds and tests the actual merge commit, not just the branch tip in isolation, is the primary defense against semantic conflicts, because no human reviewer reliably holds "everything that changed on both sides" in their head simultaneously. The strategic implication, carried forward to Level 6: since the semantic conflict surface grows with how long branches diverge, shorter branch lifetimes are a direct structural defense, not just a stylistic preference.

Prove it: Engineer two scenarios, a textual conflict you resolve using diff3 markers, narrating each hunk as ours/base/theirs; and a semantic conflict that merges cleanly but breaks the build, then write up how a CI gate or review step actually catches the second.

Level 6, The Branching Strategy Landscape: Git Flow, GitHub Flow, Trunk Based.

Capability: Look at a repository's branch graph and remote branch list and accurately name which model the team is actually running.

Concepts in this cluster: branch lifetime as the unifying variable, Git Flow (develop/release/hotfix branches), GitHub Flow, trunk based development, GitLab Flow, diagnosing the de facto model from the graph.

Teaching.

Stop memorizing diagrams and find the one variable that actually separates the named branching models: how long a branch lives before it integrates, and therefore how much divergence and merge risk it accumulates. This follows directly from Levels 4 and 5, merge pain and semantic conflict risk both scale with branch lifetime.

Git Flow defines a permanent two branch structure: main (production, tagged releases) and develop (the ongoing "next release" integration branch). Feature branches fork from develop and merge back into it. When develop has enough for a release, a release branch forks off, freezes new features, and only accepts bug fixes during stabilization, then merges into both main (tagged) and develop. A hotfix branch forks directly from main for urgent production fixes and merges back to both. Lifetime is long, features days to weeks, release branches days, develop and main permanent, and merge ceremony is correspondingly high. The fit is genuinely versioned software with parallel version maintenance needs: mobile apps with a submission window, desktop installers, public APIs with changelogs. The misfit is a continuously deployed web app, where the release branch's stabilization window protects against a constraint that doesn't exist, and the ceremony is pure cost.

GitHub Flow dispenses with develop/release/hotfix entirely: just main plus short feature branches that PR directly into main and get deployed. Main is always deployable; every merge is a potential deployment. Lifetime is short, hours to a few days. The fit is teams deploying often where "release" simply means "deploy current main." The misfit is needing to maintain multiple live versions in parallel, which GitHub Flow has no structural answer for.

Trunk based development (TBD) pushes lifetime toward zero: everyone integrates into the single trunk at least daily, often many times a day, and branches (if used at all) live hours. TBD is the most demanding model, it requires strong CI, high test coverage, small batch discipline, and (Level 8) feature flags to let unfinished work live on trunk invisibly. The misfit is slow or flaky CI, low test coverage, or heavyweight review culture, attempting TBD there produces a perpetually broken trunk, not TBD.

GitLab Flow is worth a mention as a pragmatic middle ground: it layers environment branches (staging, production) or release branches onto a GitHub Flow style main for teams that need a promotion path without full Git Flow ceremony.

No model is objectively best, each fits a set of constraints: release cadence, team size and review culture, CI maturity (the real bottleneck most of the time), product/deployment type, and existing team habits. The most practically useful skill isn't reciting the three descriptions, it's reading a real repo's graph to diagnose what model a team is actually running, regardless of what they call it. A TBD claiming team with two week old branches isn't doing TBD. Look at branch ages, look for permanent branches named develop// (a Git Flow signal), and read the graph shape: nearly linear suggests TBD, narrow Y shapes with short branches suggest GitHub Flow, a double rail parallel track shape suggests Git Flow, and a tangled criss cross of long lived branches means there is no coherent model at all, the most common real world finding.

Prove it: Produce a one page comparison of the three models organized around branch lifetime and merge risk, then examine a real or seeded repository's branch list and history graph and argue which model it's actually running and whether that fits its apparent context.

Level 7, Trunk Based Development in Practice: Small Batches and Continuous Integration.

Capability: Take a feature that would traditionally live on a two week branch and lay out a plan to land it on trunk in daily increments without ever breaking the build.

Concepts in this cluster: the three commitments (small changes, constant integration, always releasable trunk), CI as the non negotiable enabler, branch by abstraction, splitting into safe increments, dark code and keystone commits, short lived branches as a light variant.

Teaching.

Trunk based development is a discipline, not a configuration switch, built on three mutually reinforcing commitments. Small changes: each unit landing on trunk is scoped small enough for a reviewer to hold in their head and cheap to roll back, "small" means conceptual scope and risk surface, not raw line count. Constant integration: every developer integrates at least once a day, which directly attacks the divergence variable from Level 4, a branch that lives hours accumulates almost no divergence, so conflicts stay small and get resolved while context is fresh. Always releasable trunk: at any moment, the code on trunk could actually be deployed, not "probably," definitively, as verified by CI. These three reinforce each other: small changes make daily integration feasible; daily integration keeps single days from destabilizing trunk; an always releasable trunk makes it low stakes to integrate constantly.

None of this works without a fast, trusted CI pipeline, the non negotiable enabler. TBD moves integration risk from a rare, huge, manual merge event to a constant, tiny, automated check, and that trade only pays off if the check is fast enough that developers don't batch up work waiting for it (roughly ten to fifteen minutes is a common target) and trusted enough that a red build is treated as a real signal rather than routinely re run. A flaky suite destroys the whole system, because "green" stops meaning anything the moment developers learn to ignore it.

The hard problem is landing genuinely large work, because it doesn't fit a daily increment. The naive failure, declaring "we do TBD" while running a two week branch anyway, changes nothing; divergence accumulates identically. The real answer is decomposition before writing code. Two techniques carry the weight:

Branch by abstraction replaces one implementation with another on a live, always releasable system, in four moves, each landing independently on trunk: (1) introduce a seam, wrap the old implementation behind an interface, delegating to it unchanged; (2) build the new implementation behind that seam as dark code, present in the codebase, unreachable in the live path, so trunk stays green regardless of how much of it exists; (3) switch, the keystone commit that routes real traffic to the new path, kept small because all the risk was already absorbed by steps 1, 2; (4) remove the old implementation once confidence is established.

More generally, any large feature decomposes into three commit categories: preparatory commits (schema changes, seams, test fixtures, change shape, not behavior), implementation commits (build the new behavior behind the seam, dark, unreachable), and activation commits (the keystone that exposes real behavior, often flag gated, per Level 8). An increment is independently safe only if it leaves all existing tests passing, exposes no incomplete user visible behavior unhidden, and makes real forward progress.

The philosophical center of TBD: incomplete work stays invisible not by staying off trunk (the long lived branch answer) but by being unreachable in the live path while still living on trunk continuously integrated. This is what eliminates divergence while still shipping safely.

Many teams run a light variant, short lived branches under 24 hours, used purely to run pre merge CI and a lightweight review, then merged before end of day. This satisfies the divergence constraint as long as "short lived" doesn't drift into "I'll merge it tomorrow", teams that rely on this variant often need a hard automated branch age limit to keep the definition honest.

Prove it: Write an incremental landing plan for a feature substantial enough to traditionally warrant a two week branch, landing it in daily or smaller trunk increments that each keep trunk green and releasable, naming where branch by abstraction applies and where a feature flag is needed.

Level 8, Feature Flags: Decoupling Deploy From Release.

Capability: Take a risky migration and design a flagged rollout, dark launch, gradual enable, kill switch, cleanup, as the alternative to a long lived branch.

Concepts in this cluster: deploy vs. release, the flag as a runtime conditional controlled externally, dark launch, progressive/percentage rollout and canary release, kill switch, flags as inventory with carrying cost, the four flag categories and their lifespans, flag debt.

Teaching.

Most teams treat "deploy" and "release" as synonyms because historically the gap between finishing code and users seeing it was minutes. Trunk based development breaks that assumption on purpose, you're merging things that aren't finished, daily. Feature flags are the keystone technology that makes this safe: they decouple deploy (code is running in production) from release (users can see and use it).

A flag is a runtime conditional, an if, but the crucial detail is that its value lives outside the code: a config file, environment variable, or dedicated flag service. Changing the value requires no code change, no PR, no deploy, no restart; it takes effect within seconds. This is exactly what makes a kill switch work, there's no revert to write and no deploy to wait on, just a value flip.

When first merged, a flag defaults to off everywhere: the code is physically present and deployed but invisible. This is dark launch ("shipping dark"), it validates that the deployment itself didn't break anything, with zero user facing risk. From there, rollout is progressive: first internal users (real production conditions, forgiving and technical testers who catch the embarrassing bugs), then a small percentage of real traffic (a canary release, watching error rates, latency, and business metrics before expanding), then a larger percentage, then full. The ramp schedule is a judgment call proportional to risk, not a fixed schedule. If metrics ever spike, you dim back to zero, the kill switch, instantly, with no code involved. A well designed kill switch means the team has agreed who can flip it, tested that the "off" path still actually works, and practiced the drill before they need it under pressure.

The part teams chronically underestimate: flags are inventory with a carrying cost, not free insurance. Every live flag doubles the code paths through everything it touches; N flags create up to 2 N theoretical combinations that no test suite realistically covers. A stale flag, fully ramped months ago but never removed, is pure debt: an untested combinatorial surface, an undocumented vestige in a new hire's mental model, a permanent tax on every future refactor.

The discipline is to assign each flag a category at creation, because categories carry radically different lifespans. Release toggles guard a specific rollout and should be removed within days to weeks of full rollout, they are the most common category and the most commonly orphaned. Ops toggles (including kill switches used operationally, e.g. circuit breakers) are intentionally long lived, sometimes permanent, guarding real ongoing operational risk. Experiment toggles run A/B tests and die when the experiment concludes and a winner is hardcoded. Permissioning toggles gate access by tier/role/geography and are effectively permanent product infrastructure. The failure mode that drowns teams in flag debt is treating a release toggle as though it were permanent, "we'll just leave it in case we need to roll back" sounds prudent and is actually silent debt accumulation. The fix is structural: every flag gets an owner, a category, and a cleanup ticket opened at creation time, not after rollout.

Flags are the explicit alternative to a long lived branch: the branch approach defers all integration to one scary event at the end and risks throwing away weeks of work if the direction is wrong; the flag approach integrates continuously in small reviewable pieces behind an off switch, and if the approach is wrong you delete the dark code and lose at most a few days.

Prove it: Take a risky change (a data migration or hot path rewrite) and design a complete flagged rollout, dark launch, gradual enable from internal to percentage to full, a kill switch, and an explicit cleanup step, categorizing the flag and stating its intended lifespan.

Level 9, Investigating and Recovering Shared History: Bisect, Blame, and Safe Rewrites.

Capability: Lead a bisect on a real regression and separately plan a coordinated history rewrite that costs no teammate any work.

Concepts in this cluster: and binary search, and its exit code contract, the hygiene to debuggability connection, and pickaxe (/), Chesterton's fence, history rewrite and why it's a last resort, the coordinated rewrite ceremony, over force.

Teaching.

When a regression appears somewhere in hundreds of commits, turns a hopeless linear hunt into a logarithmic one. You mark a known good and known bad commit; Git checks out the midpoint; you test it and report or; Git halves the remaining range and repeats. For 1,000 commits this converges in roughly ten steps, not a thousand. handles a midpoint you genuinely can't test (an unrelated broken build); Git still converges, just with wider uncertainty. automates the whole loop: the script must exit 0 for good, 1, 127 (except 125) for bad, and 125 to skip, Git drives the entire search with no manual intervention.

This is where the earlier levels cash out directly. Bisect's speed and honesty depend entirely on atomic, always green commits (Level 2) and an always releasable trunk (Level 7). If commits are atomic and every midpoint reliably builds and passes tests, bisect gives you a trustworthy binary answer at every step and lands precisely on the introducing commit. If commits are messy blobs or intermediate states are broken for unrelated reasons, bisect either produces a false answer or a wide, ambiguous range. Bisect is a direct, objective forensic measurement of a team's commit hygiene, a bad bisect experience is evidence of bad history, not a coincidence.

Once bisect hands you when, and log archaeology tell you why. annotates every line with the commit that last touched it, follow the hash into to read the full message. (the pickaxe, finds commits where the count of a string changed) and (finds commits whose diff matches a pattern) let you trace when something specific entered or left the codebase. Together these establish Chesterton's fence: don't tear out a fence (or revert a commit) until you understand why it was put there, the regression causing commit might have also been fixing a worse bug, and blindly reverting restores the worse bug.

The rarest and most dangerous operation is rewriting shared history, every child commit's hash depends on its parent's, so changing anything about a commit already fetched by others produces a parallel timeline that strands their local copies. This is justified only narrowly: leaked credentials (though the secret must be rotated immediately regardless, a rewrite only stops future cloners from seeing it, it does not undo the compromise), an accidentally committed giant binary, or genuine legal/compliance removal requirements. Everything else (a wrong commit, a bad message) should be fixed with a new commit, never a rewrite.

When a rewrite truly is warranted, it's a coordinated team operation with a ceremony: announce a freeze and get acknowledgement, identify every branch/tag containing the offending content, perform the rewrite (typically, verifying current syntax rather than trusting memory), push with (never plain, the lease refuses to overwrite a ref that's moved since your last fetch, so it fails safely if someone pushed during the freeze rather than silently destroying their commit), then broadcast and have every teammate re sync (re clone is cleanest; fetch + works for those with other local branches).

Prove it: Run manually and then with on a seeded regression to pin the introducing commit, write a note on why atomic green commits made it fast, and separately produce a coordinated rewrite runbook for purging an accidentally committed large file that ensures no teammate loses work.

Level 10, Designing the Workflow: Fitting Strategy, Policy, and Guardrails to the Team.

Capability: Audit an unfamiliar team's repo and process cold, diagnose where the workflow is leaking time, and propose a defensible target state with a migration path.

Concepts in this cluster: the four coupled layers (branching model, merge policy, conventions, guardrails), merge commit vs. rebase and merge vs. squash merge and their downstream costs, fitting to real constraints, incremental migration vs. big bang.

Teaching.

At the top, a Git workflow is a designed system with four coupled layers, and they must be reasoned about together because each depends on the one above it.

Layer 1, branching model (Level 6) sets the rhythm of integration. Layer 2, merge policy decides what readable history results, and this is the most underexplored decision because its costs surface late, at 2 AM during a bisect, not at merge time. A merge commit  preserves full topology and both streams' authorship, the most faithful record, essential for Git Flow's release branch visibility, but non linear (bisect must navigate a DAG, revert needs ). Rebase and merge replays commits onto the base tip, producing linear history with fast, precise bisect and normal revert, but it only delivers on that promise if the underlying commits were genuinely atomic and green; it pairs best with strong Level 2 hygiene. Squash merge collapses a PR into one commit, the cleanest main log, but it permanently discards intra PR history, meaning a regression bisect resolves only to "somewhere in this PR," not a specific line, and attributes every changed line to whoever clicked merge rather than whoever wrote it. Teams often pick squash purely for how main "looks," without pricing in what they gave up.

Layer 3, conventions are the human facing rules given the model and policy: commit format (Level 2), PR size norms stated concretely enough to be testable, "reviewable in 30 minutes," not "keep it small" (Level 3), and flag lifecycle discipline with owners and lifespans assigned at creation (Level 8). Conventions decay without enforcement, which is exactly why Layer 4, guardrails exist: platform level settings that turn "we agreed" into "the platform won't let you not." Protected branches block direct pushes to integration branches, forcing everything through review and CI. Required status checks encode the CI gate as a hard merge blocker, but only work if CI is fast enough that waiting isn't a daily frustration. Required reviews mandate a minimum approval count; the right number is a real trade against team size and reviewer throughput. CODEOWNERS scopes required review to specific paths, infra, security sensitive code, API contracts, automatically, at the cost of needing maintenance as ownership changes.

The layers are genuinely coupled: choosing squash merge (Layer 2) has a direct downstream cost on bisect resolution (Level 9) you should own explicitly; adding required reviews (Layer 4) without a PR size norm (Layer 3) creates a review bottleneck; mandating trunk based development (Layer 1) without CI investment produces a perpetually broken trunk, not TBD.

There is no universal correct workflow, only workflows well fitted to real constraints: release cadence (multiple deploys/day favors TBD; quarterly versioned releases favor Git Flow like structure), team size and review culture (small teams can run on shared context; large teams need machine enforcement), regulatory/audit requirements (which can directly rule out squash merge if a clear per change reviewer record is mandated), monorepo vs. polyrepo (monorepos need path scoped CI and CODEOWNERS to stay affordable), and, the single most determinative factor, CI maturity, since TBD without fast, trusted CI is not TBD, it's a broken trunk with a fashionable name.

Diagnosing a real team cold means reading the graph  for branch lifetimes and merge shapes, checking branch protection settings and bypass history, checking CI run time and flake rate, checking PR merge latency, and, if flags are in use, auditing flag age and ownership. From these observations, name the specific failure mode precisely: "merge hell" (long lived branches, expensive integration events), "unreviewable PRs" (consistently large diffs rubber stamped), "stale flag swamp" (undocumented flag debt), "broken trunk" (main isn't reliably green), or "guardrail bypass" (protections exist but are routinely overridden under pressure).

Moving a team off a broken state is always incremental and reversible, never big bang. A Monday announcement that everyone now uses TBD, squash merge, and Conventional Commits simultaneously guarantees a maximum confusion window and a reversion to old habits at the first deadline. Instead: identify the single most costly failure mode, fix only that, let it stabilize for a sprint, then identify the next one. Protecting main first (before touching commit conventions) or auditing flag ownership before deleting anything are both instances of this pattern, diagnosis first, one lever at a time, each step reversible, the team understanding why before it happens.

Prove it: Author a one page Git workflow standard for a specific team, chosen branching model and merge policy with rationale, the commit/PR/flag conventions, the platform guardrails that encode them, and an incremental migration path from a named broken state to the target state, defensible against the obvious objections ("squash loses history," "required CI slows us down," "small PRs are harder to write").

Glossary.
Ahead/behind/diverged, your local branch's relationship to its remote tracking counterpart: ahead (you have commits it lacks), behind (it has commits you lack), diverged (both).
Atomic commit, a commit encapsulating exactly one logical change, buildable, testable, and revertable on its own.
Base branch, the branch a PR targets for merging; defines the merge base used to compute the shown diff.
Binary search (bisect), the halving algorithm uses; finds a bad commit among n in roughly log₂(n) steps.
Branch by abstraction, introduce a seam over old code, build the new implementation behind it, switch, remove the old, all in small trunk landing commits.
Branch lifetime, how long a branch lives before merging back; the single variable that most determines merge/conflict risk.
Branch update strategy, a team's chosen way (rebase or merge) of syncing a feature branch with the integration branch.
Branching model, the named policy governing how branches are created, named, merged, deleted (Git Flow, GitHub Flow, trunk based).
Build green definition of resolved, a conflict is resolved only when the build and tests pass, not merely when markers are cleared.
Canary release, rolling a new version out to a small slice of traffic first, monitored before wider expansion.
Chesterton's fence, don't remove something until you understand why it was put there; use blame/log to find out first.
CI gate, an automated check that must pass before a PR merges; enforces the team's definition of "green."
CODEOWNERS, a file mapping paths to required reviewers, auto added when a PR touches an owned path.
Commit body / commit message / subject line, the why explaining free text, the full message, and its 50 char imperative headline, respectively.
Commit convention, a team agreed commit message format, often Conventional Commits, enabling automated changelogs.
Conflict markers, // (plus for base under diff3) that Git writes into a file it can't auto merge.
Continuous integration, integrating to a shared branch frequently with automated build/test verification on each integration.
Dark launch / ship dark, deploying a flagged feature with the flag off, so it's present but invisible to users.
Deploy vs. release, deploy = code running in production; release = feature visible to users. Flags decouple these.
Develop branch, Git Flow's long lived "next release" integration branch, between feature branches and main.
diff3 / zdiff3, a conflict marker style adding the merge base section, enabled via merge.conflictstyle.
Divergence, the accumulated gap between two branches that each have commits the other lacks.
Draft pull request, a PR explicitly marked not yet ready for full review.
Experiment toggle, a flag running an A/B test; short lived, retired when the experiment concludes.
Fast forward, a merge/push that just advances a pointer because there's no divergence to reconcile.
Feature flag / feature toggle, a runtime conditional, value controlled outside the code, gating a code path on or off.
Fetch, downloads remote objects and updates remote tracking branches; never touches your working tree or local branches.
Flag debt / flag inventory / flag lifespan, the accumulated cost of un retired flags; the full set of live flags; a flag's intended lifetime from creation.
force with lease, a safer variant that fails if the remote ref moved since your last fetch.
git add p (patch mode), interactive hunk by hunk staging, the tool for building atomic commits from a messy tree.
git bisect / bisect run, binary search regression hunting; automates it via a pass/fail script.
git blame, annotates each line of a file with the commit that last changed it.
git rerere, records a conflict resolution and replays it automatically if the identical conflict recurs.
Git Flow, permanent main+develop plus feature/release/hotfix branches; suited to versioned releases.
GitHub Flow, main plus short feature branches via PR; suited to continuous deployment.
GitLab Flow, GitHub Flow plus optional environment/release branches as a promotion path.
Green build, a CI run where all required checks pass; the team's threshold for "safe to merge."
Guardrails, platform enforced settings (protected branches, required checks/reviews, CODEOWNERS) that encode workflow rules automatically.
Head branch, the branch carrying a PR's proposed changes.
History rewrite, any operation changing already pushed commit SHAs; requires coordination on shared branches.
Hotfix branch, a Git Flow branch cut from main for urgent production fixes, merged back to both main and develop.
Hunk, a contiguous block of changed lines in a diff, the unit operates on.
Imperative mood, the commanding grammatical form ("Add," "Fix") used for commit subject lines.
Integration branch / integration frequency, the shared branch everyone merges into; how often work is merged into it.
Kill switch, a flag whose sole purpose is instantly disabling a feature in production, no gradual rollout.
Linear history, a commit graph with no merge commits, produced by rebase or squash workflows.
LGTM, "looks good to me," shorthand PR approval.
Merge / merge commit / merge base, combining two histories; the resulting two parent commit; their most recent common ancestor.
Merge conflict / textual conflict / semantic conflict, Git's inability to auto reconcile overlapping edits; the visible, marker producing kind; the invisible kind where clean merging changes still break each other.
Merge policy, the team rule for how PRs land: merge commit, squash merge, or rebase and merge.
Mergetool, a three pane visual diff tool for resolving conflicts.
Migration path, the sequence of incremental, reversible steps moving a team from a broken workflow state to a target one.
Monorepo / polyrepo, one repository holding multiple projects vs. one repository per project.
Non fast forward rejection, the push error when the remote has moved beyond your local copy.
Ops toggle, a flag controlling runtime operational behavior; typically long lived or permanent by design.
Origin / remote / remote tracking branch / upstream, the conventional primary remote name; a named repo reference; a read only local snapshot of a remote branch; the remote tracking branch a local branch is configured against.
ours / theirs, the conflict side labels; flip meaning between merge (ours=your branch) and rebase (ours=the base you're rebasing onto).
Permissioning toggle, a flag gating a feature by user identity/role/plan; effectively permanent.
Pickaxe (log S/ G), search modes finding when a string's occurrence count changed, or when a diff matched a regex.
Progressive / percentage rollout, enabling a flag for a growing traffic fraction, watching metrics at each step.
Protected branch, a branch setting blocking direct pushes and requiring checks/review before merge.
Pull / pull request (merge request), fetch plus an integration step; the platform object proposing a head into base merge with review and CI gating.
Push, sending local commits to a remote and asking it to advance its branch pointer.
Rebase / rebase and merge, replaying commits onto a new base, producing new SHAs; a PR merge strategy doing the same at merge time, preserving individual commits linearly.
Release branch / release cadence / release toggle, Git Flow's stabilization branch; how often a team ships; a short lived flag guarding an in progress feature's exposure.
Releasable trunk, the property that trunk could be deployed to production at any moment.
Required review / required status check, platform rules mandating human approval / passing CI before merge.
Revert, a new commit that undoes a prior commit's changes without rewriting history.
Short lived branch, a branch merged within hours to a day or two, the hallmark of TBD and its light variants.
Small batch, a unit of work scoped to be completed, reviewed, and integrated in a single short session.
Squash merge, collapsing all of a PR's commits into one on merge, at the cost of intra PR history and blame granularity.
Stacked PRs, a chain of dependent PRs, each based on the previous, reviewed and merged in order.
Staging area / index, Git's holding layer between working tree and commit history; what populates.
Trunk / trunk based development, the single shared integration branch; the discipline of integrating into it at least daily while keeping it always releasable.
Working tree, the actual files on disk you edit, distinct from the index and the object store.

Accuracy note: this lesson describes concepts, practices, and team contracts, not frozen command syntax or platform UI. Git, hosting platforms, and flag tooling all evolve, verify exact flags and current behavior against official docs before relying on them in a live incident.


Part 5. The Shared Repository Loop.

Lesson 1, The Shared Repository Loop: Pull, Commit, Push Without Stepping on Anyone.
The remote is not a backup: it is a shared meeting point where two independent histories must be explicitly reconciled before either one can move forward.

Tier: Beginner Lesson handle: Simulate a two person collision, clone a repo twice, push from clone A, commit in clone B, watch B's push get rejected, narrate B's ahead/behind/diverged state, then reconcile without losing either commit.

Intuition.

Picture a document that three colleagues need to write together. There are two fundamentally different ways to manage that.

The email and Word file approach: Alice writes a draft, emails it to Bob. Bob edits it, emails it back. Meanwhile, Carol asked Alice for the draft too, made her own edits, and emailed that back. Now Alice has two inboxes, two diverged files, and a Saturday afternoon of manually patching one document back together, hoping she doesn't accidentally overwrite something. Every person has their own private copy, and reconciliation is a manual, error prone ceremony that happens at the end.

The shared Google Doc approach: There is one canonical document in the cloud. Everyone sees the same thing. If Bob and Carol type in the same paragraph at the same time, Google Docs resolves the conflict live, character by character, and both edits survive. Reconciliation is continuous and mostly invisible.

Git is neither of these, and that is exactly the point. The remote repository is the shared document, there is one canonical history that everyone treats as truth. But Git does not reconcile changes automatically in real time. Instead, it forces you to reconcile explicitly, on your own machine, before your changes are allowed to enter the shared history. That is not a bug; it is the design. Automatic real time merging works fine for prose but would silently corrupt code. You need to understand what you're combining before you combine it.

So the mental model is: the remote is the shared Google Doc, but every time you want to push a change into it, Git first asks you to download the current state, reconcile any differences on your own machine, prove you haven't lost any history, and then it will accept your update.

This reconciliation requirement is why pushes get rejected. It is why exists as a separate command from. It is why there is a concept called a "remote tracking branch." And it is the thread that every other lesson in this guide pulls on. Understand this loop, and almost everything else in Git becomes an instance of it.

What's actually happening.

A remote is just another repo's refs, named.

When you run, Git copies the entire repository history to your machine and sets up a remote, a named pointer to the URL you cloned from. By convention the first remote is called origin. That name is completely arbitrary; you could rename it to anything. "Origin" is just a tradition that means "the place this repo came from."

A remote is not magical. It is a small entry in that records a name, a URL, and a set of refspecs that describe how remote branch names map to local names. When you interact with origin, Git is simply opening a network connection to that URL, speaking the Git protocol, and exchanging objects.

You can have multiple remotes. A fork based open source workflow typically has origin pointing to your fork and upstream pointing to the original project. Both are just named URLs. Neither is inherently authoritative, the "canonical" one is purely a social agreement among the team.

Remote tracking branches are your last fetched snapshot, read only.

After a clone, your local repo contains not just your branches (main, etc.) but also a parallel set of remote tracking branches, and so on. These are stored under.

Remote tracking branches are snapshots. They represent what Git last heard from the remote, the last time you communicated with it. They are not live connections. If your colleague pushes three commits to main on the remote right now, your does not update automatically. It still points at the same commit it did when you last ran or.

This is a crucial distinction that trips up beginners constantly. When you run, you are looking at a cached snapshot. It could be hours or days stale. The remote could have moved significantly since then.

Remote tracking branches are also read only in a practical sense. You never directly commit to. You can check it out in a detached state, you can inspect it, you can diff against it, but it only updates in one way: by fetching from the remote.

Fetch downloads and updates origin/ without touching your work.

opens a connection to origin, asks "what do you have that I don't?", downloads any new objects (commits, trees, blobs), and then updates all your remote tracking branches to point at the new tips. That is all it does. It does not touch your working tree. It does not touch your local main. It does not create a merge commit. It does not rebase anything.

This makes the safe way to see reality. You can run it at any time, on any branch, and nothing in your working directory will change. Afterward, you look at the gap between where you are and where the remote is, and you decide what to do.

is, by default, shorthand for followed by an automatic integration step, historically a merge, though this default varies by Git version and configuration. The integration step is convenient but it hides what is happening, and it makes decisions on your behalf. Many experienced developers prefer to and then explicitly choose how to integrate, rather than letting decide for them.

The distinction matters especially when you're diverged. If you run while diverged, Git will automatically create a merge commit that records the reconciliation. That merge commit might be exactly what you want, or it might be clutter in a team that prefers linear history. gives you the information; the decision about how to integrate stays with you.

Why a push gets rejected: the non fast forward case.

When you run, you are asking the remote to advance its main pointer from wherever it currently sits to your commit. The remote will only do this if the operation is a fast forward, meaning your commit is a direct descendant of the remote's current tip. In other words: the remote's history is a strict prefix of your history.

If the remote's main has moved since your last fetch, because someone else pushed, then your commit is not a direct descendant of the remote's current tip. Your histories have diverged. The remote refuses to advance its pointer to your commit, because doing so would silently discard the commits that someone else pushed. The remote has no idea whether you've seen those commits. The safest assumption is that you haven't, so it rejects the push with a message along the lines of:

This rejection is a safety feature. The remote is saying: "I have commits you don't have. Go get them, reconcile, and try again." It is not an error. It is exactly the right behavior. The fix is not to force push, that would discard your colleague's commits. The fix is to fetch, integrate, and then push the combined result.

The remote refuses to advance because your history and its history have already diverged.

Ahead/behind/diverged: reading your position on the spectrum.

After you fetch, gives you a one line summary of your relationship to the remote tracking branch. Understanding this line tells you exactly what to do next.

"Your branch is up to date with 'origin/main'." Your local main and point at the same commit. There is nothing to integrate. You may push freely.

"Your branch is ahead of 'origin/main' by N commits." You have N commits that the remote doesn't have, and the remote has nothing you don't have. The remote's history is a strict prefix of yours. A push will fast forward the remote and will be accepted without drama.

"Your branch is behind 'origin/main' by N commits." The remote has N commits you don't have, and you have nothing that the remote doesn't have. You haven't committed anything new. You need to integrate those remote commits, pull, rebase, or merge, before you have anything worth pushing.

"Your branch and 'origin/main' have diverged, and have M and N different commits each, respectively." Both you and the remote have commits the other doesn't have. This is the full collision scenario. You must fetch (if you haven't), integrate the remote's commits into your history, and only then push. The push will succeed as a fast forward of the newly merged or rebased result.

Diverged is not a disaster. It is the normal, expected state when two people are working in the same repo. The workflow below walks you through it step by step.

Only two of the four positions let you push immediately, the other two require integrating first.

The workflow (copy this).

This is the everyday loop. Follow it every time you're about to push.
Fetch to see reality.

This downloads any new commits from the remote and updates (and any other remote tracking branches) to their current state. Your working tree is untouched.
Read your position.

Read the "Your branch is." line. This tells you whether you're up to date, ahead, behind, or diverged.

You can also see the commits you have that the remote doesn't, and vice versa:
If you are behind or diverged, integrate the remote's commits.

Choose one of:

If conflicts arise during the rebase or merge, Git will pause and tell you which files have conflicts. Open the files, resolve the markers, the resolved files, then continue:

Rung 4 covers the rebase vs merge trade off in depth. For now, either works.
Make your changes, stage, and commit.

Or, if you already committed before fetching (the diverged scenario), you've already done this step, your commits exist locally, you just integrated the remote's commits on top of or below them in step 3.
Push.

Because you integrated in step 3, your local main is now a direct descendant of. The push fast forwards the remote. Accepted.
If the push is still rejected: you raced someone. Someone else pushed between your fetch and your push. Go back to step 1. This is uncommon but normal. The loop is cheap to run again.

What to absolutely not do when push is rejected: do not run. On a shared branch, force pushing replaces the remote's history with yours, destroying commits your colleagues pushed. Other people's local repos will be in a broken, inconsistent state. This is one of the genuinely catastrophic mistakes in Git. The fix for a rejected push is always to integrate, never to force.

Produce the artifact.

Below is the two clone collision walkthrough, a fenced command sequence you can run on any machine to see the whole scenario play out in your own terminal, followed by a cheat sheet you can keep open while you work.

Bob's push fails because he never fetched Alice's second commit, fetching and rebasing puts him back on a fast forward path.

Two clone collision walkthrough.

Shared repo loop cheat sheet.

Pitfalls.

Pitfall 1: Blind creating surprise merge commits

The tell: you run, it silently succeeds, but now shows a merge commit with the message "Merge branch 'main' of." that you never consciously created. It appears in code review. Your teammates wonder what you were merging and why.

Fix: get in the habit of followed by an explicit or. You can also configure Git to always rebase on pull. This makes behave as fetch + rebase rather than fetch + merge. Either way, you're making a conscious choice rather than accepting whatever the default happens to be.

Pitfall 2: Force pushing a shared branch to "fix" a rejected push

The tell: push is rejected, you Google the error, you find a StackOverflow answer suggesting, you run it, push succeeds. The next morning your colleague messages you: "why does my repo say I'm 3 commits behind on main, and when I fetch and look at the log those commits are gone?"

Fix: never force push main, master, develop, or any branch that more than one person has checked out. The correct response to a non fast forward rejection is always to fetch and integrate. If you legitimately need to overwrite shared history (extremely rare, treated in rung 9), use after coordinating with the whole team, and never on a protected branch.

Pitfall 3: Confusing fetch with pull

The tell: a colleague says "did you pull the latest?" and you say "yes", but you actually only ran. Your local main still points at the old commit. You're now coding against stale data without realizing it.

Fix: understand the distinction firmly. updates your remote tracking branches  but does not move your local main. You still need to rebase or merge to bring your local branch up to the new tip. After a fetch, is your friend: it tells you exactly how far behind you are and prompts the next action.

Pitfall 4: Not fetching before assuming you're up to date

The tell: you look at and see "Your branch is up to date with 'origin/main'." You feel confident to push. But the "up to date" message is based on the last fetched snapshot of, which might be an hour old. The remote could have moved. You push, and it's rejected because someone else pushed in that window.

Fix: treat 's "up to date" message as "up to date as of my last fetch." Always fetch just before you push, especially if you've been working for a while. The fetch is cheap, it downloads only new objects. Running it often costs almost nothing.

Pitfall 5: Committing on the wrong branch and then pushing

The tell: you meant to create a feature branch, but you forgot. You committed directly to main, pushed, and now code that wasn't reviewed is on the shared integration branch. Or worse: you committed to someone else's feature branch.

Fix: before you commit, run or check the prompt in your terminal (most developer prompts display the current branch). It takes two seconds. Establish a habit: before every, every time. If you already committed to the wrong branch, (before pushing) will undo the commit and leave your changes staged. Create the right branch, then commit there.

Pitfall 6: Treating as an editable branch

The tell: you run and Git puts you in "detached HEAD" state. You make some commits. Then you try to push and nothing happens, or things go very wrong when you try to get back to your actual main.

Fix: is a remote tracking reference, not a local branch. It is read only in any practical sense, it only moves when you fetch. If you want to work from the remote's current state, checkout your local main and fetch (or use to create a new local branch starting from that snapshot). Never commit into detached HEAD with the intention of pushing to directly.

Terms used.
Remote: a named reference to another Git repository, stored as a URL in. The most common remote is called origin. You can have multiple remotes.
Origin: the conventional name for the primary remote, usually the server you cloned from. Not magical; just a name by convention.
Remote tracking branch: a local read only reference that records the last known state of a branch on a remote. Named, e.g. Only updated by (or ). Never directly committed to.
Upstream: in the context of a local branch, the remote tracking branch that the local branch is configured to track. When you run or without arguments, Git uses the upstream to know where to push to or pull from. Often set automatically when you clone or when you push with.
Fetch, downloads new objects from the remote and updates remote tracking branches. Does not touch the working tree or local branches. Safe to run at any time.
Pull, shorthand for followed by an integration step (merge by default, or rebase if configured). Convenient but makes choices on your behalf; understanding what it does under the hood is important.
Push, sends local commits to the remote and asks the remote to advance its branch pointer. Rejected if the operation would be a non fast forward.
Fast forward: an advance of a branch pointer where the new commit is a direct descendant of the current tip. No new merge commit is created. The simplest possible history advancement. A push to a remote is accepted as a fast forward when the remote's tip is an ancestor of your commit.
Non fast forward rejection: the error you see when a push is rejected because the remote's branch has commits your local branch doesn't have. The remote refuses to overwrite those commits. The fix is to fetch and integrate, not to force push.
Ahead/behind/diverged: the three relative states of a local branch compared to its remote tracking counterpart. Ahead: you have commits the remote lacks. Behind: the remote has commits you lack. Diverged: both sides have commits the other lacks, you've both moved independently since the last common ancestor.
Working tree: the files on disk in your local repository that you actually edit. Distinct from the staging area (index) and from Git's object store. never modifies the working tree.

Going deeper.

Read:
Git's documentation on tracking branches ( and, the flag) explains how local branches know which remote tracking branch to compare against.
The push.default configuration option controls what pushes when you don't specify a branch. The simple value (current default) only pushes the current branch to its upstream. Understanding this prevents surprising pushes to the wrong branch.

Practice:
Configure globally. Then run through the two clone collision walkthrough again. Notice that now does a rebase instead of a merge. Observe the log shape afterward.
Try the walkthrough a second time and intentionally create a conflict: have both clones modify the same line in notes.txt before reconciling. Follow the conflict markers, resolve, continue the rebase, and push. Conflicts at this scale are trivial, the goal is to make the mechanical process automatic.
After reconciling, run to see the full picture of both histories and how they were combined.

Bridge to rung 2: Now that you can reliably move commits into and out of the shared repo without stepping on anyone, the next question becomes: what does a good commit look like once it's in there? Every commit you push is a permanent message to your teammates and to your future self. Rung 2, "The Commit as a Message to Strangers", covers atomic commits, the imperative subject line convention, and the discipline of staging partial changes with so that each commit represents exactly one logical change. The shared repository loop gets commits into the remote; good commit hygiene makes those commits useful once they're there.


Part 6. The Commit As A Message To Strangers.

The Commit as a Message to Strangers: Atomic Commits and Hygiene.
A commit is not a save button: it is a letter addressed to the next person who touches this code, including the version of you who forgets everything over a weekend.

Tier: Beginner Lesson handle: Take a working tree with three unrelated changes intermingled across files and, using, produce three atomic commits each with a proper imperative subject and a why body, demonstrating each commit builds on its own.

Intuition.

Picture a room that someone has quietly rearranged while you were out. The furniture is in different places, a window is now open, and the bookshelf has been reorganized. You can see what changed, that much is obvious the moment you walk in. What you cannot see is why. Did they open the window because the room was hot, or because there is a gas leak they noticed? Did the bookshelf move to make room for a desk that is coming tomorrow, or is this permanent? Did the furniture shift because of a party, a workout, or a new cleaning routine?

A commit is you rearranging that room. The diff, the changed lines, is the furniture in its new position. Anyone reading your repository tomorrow can see the new positions perfectly well by running. What they cannot see, unless you tell them, is why you moved things. That why is the entire value of a commit message.

The goal of this lesson is to make you write the note on the wall. Not the note that says "I moved the couch", the diff already says that. The note that says "I moved the couch so the afternoon sun stops hitting the TV screen; the old position caused glare during standups." That is the message that saves the next developer ten minutes of archaeology, prevents them from undoing your change while "cleaning up," and lets them make an informed decision when the layout needs to change again.

There is a second dimension beyond the message: the size of the commit. If your note on the wall also describes that you fixed the stair rail, replaced a lightbulb, and repainted the guest bedroom, all in one trip, then each of those changes becomes impossible to reason about individually. You cannot undo the lightbulb without also undoing the painting. You cannot ask "which change introduced the squeak?" You cannot review the stair rail fix in isolation. This is why commits must be atomic: one logical change, bundled together, complete in itself.

The rest of this lesson teaches you to write the note clearly and to bundle only one room's worth of work per note.

What's Actually Happening.

The Anatomy of a Good Commit Message.

A commit message has two parts separated by a blank line: the subject line and the body. These are not arbitrary convention, Git itself uses this structure. When Git generates automatic messages (merge commits, revert commits), it writes a short subject and, when relevant, a body. Log commands display the subject by default and show the body on demand. Email based patch workflows split on the blank line. The structure is load bearing.

The subject line should be roughly fifty characters, starting with an imperative verb, and should complete the sentence "If applied, this commit will." Not "Fixed the login bug." Not "Fixing the login bug." Rather: "Fix race condition in login session expiry." Fifty characters is a soft limit that keeps one line log views readable. Going to seventy is fine. Going to one hundred twenty means you are trying to stuff two ideas into one subject, which is a sign the commit itself may not be atomic.

Imperative mood is not arbitrary style. It matches the tense that Git uses for its own generated messages: "Merge branch 'feature/x' into main," "Revert 'Add user caching layer'." It reads as an instruction, applying this commit will fix the race condition, rather than a diary entry about what you did. This matters because you are not writing about your past; you are writing a record that future readers will apply forward in their mental model of the codebase.

The blank line between subject and body is mandatory if you write a body. Without it, many Git tools treat everything as the subject. will show the whole wall of text. Email patches will break. The blank line is the signal that separates the headline from the article.

The body is where the value lives. A good body answers:
Why was this change necessary? What was broken, slow, confusing, or risky?
What alternatives did you consider and why did you reject them?
Are there side effects or follow up actions needed?
Is there a ticket, issue, or external reference that has more context?

The body does not need to list the files you changed. The diff already does that. It does not need to say "I updated the function in auth.js to use a different algorithm." It should say "The previous algorithm produced false positives on tokens issued across daylight saving time boundaries; this replaces it with HMAC based comparison which is timezone independent."

A commit message without a body is often fine, for a one liner fix that is genuinely obvious from the diff, a single subject is enough. The discipline is: if there is any non obvious why, write a body. The cost is thirty seconds of typing. The benefit compounds over the lifetime of the repository.

Atomicity Defined.

An atomic commit does exactly one logical thing. "Logical" is the operative word, it does not mean one file, one function, or one line. Fixing a bug might touch twelve files if the fix is consistent and the bug spans a layer. That is still one logical change. What atomic rules out is bundling distinct, separable concerns into a single commit:
A refactor bundled with a new feature
A formatting sweep bundled with a bug fix
Two unrelated bug fixes in the same commit
A dependency upgrade bundled with the code that uses the new API

Each of those combinations makes the commit harder to reason about in every downstream operation: code review, revert, bisect, blame.

The test for atomicity is threefold:
Does it build on its own? If you check out just this commit, none of the commits that come after it, does the code compile or parse without errors? If not, you have a broken in isolation commit that will defeat automated bisect.
Is it testable on its own? When continuous integration runs against this commit alone, does it pass? A commit that can only pass tests when paired with the next commit in sequence is not a unit, it is a fragment.
Is it revertable on its own? If a future team member runs, does the result make sense? If reverting the "bug fix" also reverts an unrelated refactor, you have fused two things that should have been separate.

None of this requires perfection. In practice, "builds on its own" is the floor. "Tests pass on its own" is the standard you should aim for. "Perfectly self contained with no shared context with siblings" is an ideal, not a mandate.

The threefold atomicity test: fail any question and the commit is not yet a unit.

The Compounding Payoff.

Atomic commits with good messages are not a formality. They are infrastructure that pays dividends across the lifetime of the repository.

Code review becomes legible. When a pull request contains ten atomic commits, a reviewer can read them in sequence as a narrative. Each commit is a paragraph in the story of the change. Contrast this with a single mega commit containing two thousand changed lines: the reviewer must mentally diff the entire PR to understand intent. Small atomic commits are not just easier to write, they are dramatically easier to review.

becomes precise. If a feature was introduced in one atomic commit, reverting it is one command. If the feature was spread across three commits mixed with unrelated changes, reverting requires manual surgery. Teams that practice atomic commits can revert a specific change in seconds. Teams that do not must spend hours untangling.

becomes fast and reliable. Bisect is a binary search tool for regressions (covered in depth at rung 9). It checks out commits between "last known good" and "first known bad" and asks you, or a test script, to classify each one. Bisect is only useful if commits are buildable in isolation. If half your commits are "WIP," "fix," or "asdf," and many of them do not build on their own, bisect cannot narrow the regression to a single commit. You end up with a range of ten broken commits and no answer. Atomic commits are the prerequisite for bisect to work at all.

surfaces intent, not noise. When you run on a file, every line shows the commit that last touched it. If your commits are atomic with good messages, blame gives you a rich audit trail: "this line was changed because of the DST token bug, see commit abc123." If your commits are mega blobs or WIP saves, blame shows "wip commit from three months ago", useless. The message attached to a blame hit is the primary way future engineers understand the historical reason for a line of code.

The Spectrum: From One Giant Blob to Over Splitting.

Commit granularity is a spectrum, and failure exists at both ends.

Too coarse: a single commit for an entire feature branch, or a daily "end of day save" commit. These defeat review, revert, and bisect. They are essentially the same as working without version control.

Too fine: a commit for each line edited, for each typo corrected, for each moment of uncertainty. Over splitting makes the log noisy and forces reviewers to read dozens of micro commits to understand a single idea. It also makes revert harder in a different way, reverting "change variable name from x to y" when that variable rename was part of a larger refactor creates a broken state.

The right granularity is one logical change per commit, where logical is defined by the reviewer's ability to understand it as a standalone unit. Some heuristics:
A commit that fixes one bug: one commit.
A commit that renames a function across the entire codebase for clarity: one commit (even if it touches thirty files).
A commit that renames a function AND adds a new feature that uses the renamed function: two commits, the rename first, the feature second.
A formatting sweep: one commit, explicitly labeled as such, separate from any behavioral changes.
A dependency bump: one commit, with a body explaining why this version and what changed.

Patch Mode Mechanics.

The main practical obstacle to atomic commits is that real working sessions are messy. You sit down to fix bug A, notice something adjacent, patch it, then realize a refactor makes bug A easier to fix, do some of that, and end up with a working tree containing three logically distinct changes spread across six files. If you and commit, you get a mega commit. Patch mode is the solution.

(equivalently ) enters an interactive hunk by hunk staging session. Git splits your diff into hunks, contiguous blocks of changed lines, and asks you what to do with each one. The primary options at each prompt:
y, stage this hunk
n, skip this hunk (no, do not stage yet)
s, split the hunk into smaller hunks (when a single diff block contains two independent changes)
e, manually edit the hunk (for cases where the automatic split is not fine grained enough)
q, quit the session (staged changes remain staged; unstaged remain unstaged), show the full list of options

The mental model: your working tree contains all changes. The staging area (also called the index) is a separate layer between your working tree and the repository. lets you move hunks selectively from the working tree to the staging area. Once you have staged exactly the hunks that constitute one logical change, you run, write the message for that logical change, and then repeat for the next logical group.

Each hunk gets one of four dispositions before the group is ready to commit.

Splitting hunks (s) works when a contiguous block of diff has two independent sub changes separated by at least one unchanged context line. If they are truly adjacent with no unchanged lines between them, s will tell you the hunk cannot be split further, in that case you can use e to manually edit the diff patch, removing lines you do not want to stage from the hunk. This is more advanced and requires care, but it is the escape hatch when automatic splitting is insufficient.

Editing hunks (e) opens the diff in your $EDITOR. Lines beginning with are removals; lines beginning with are additions; lines beginning with a space are context. To un stage a removal from this hunk, change the to a space. To un stage an addition, delete the line entirely. Save and exit; Git applies your edited patch to the staging area. This takes practice, but it makes any granularity achievable.

A complementary tool: shows what is currently staged, exactly what will go into the next commit. Use it to verify before committing.

The Workflow (Copy This).

This is the repeatable procedure for turning a messy working tree into a series of clean atomic commits.
Review the full diff first. Before touching the staging area, run to see everything you have changed. Read it end to end. Your goal in this step is purely mental: understand what changed and start grouping it into logical buckets. Name the buckets in your head ("the DST fix," "the variable rename," "the log statement I added for debugging").
Mentally group changes into logical units. If you have three buckets, you will make three commits. Order them so each one leaves the codebase in a buildable state (usually: infrastructure/refactor first, feature second, fix third, but this depends on context).
Run to stage the first logical group. Walk through each hunk. Stage (y) the hunks that belong to your first logical unit. Skip (n) everything else. Split (s) or edit (e) hunks that straddle a boundary. When you have staged exactly the first group, stop.
Verify what is staged. Run to confirm the staged diff contains only the first logical change and nothing else. If something crept in, use or re run to clean it up.
Commit with a subject and body. Run (without ). Your editor opens. Write the subject on line 1. Leave line 2 blank. Write the body starting on line 3. Save and close. The commit is now recorded.
Verify the commit builds in isolation (optional but ideal). Run your build command or test suite. If it passes, you have a genuinely atomic commit. If it does not, you may need to amend the commit before pushing (see the Pitfalls section).
Repeat for the remaining logical groups. Go back to step 3 for each remaining bucket. After all commits are made, run, it should be empty or show only intentionally un staged work.
Final check. Run to review the messages you wrote. Ask yourself: would a stranger understand the purpose of each commit from the subject alone?

Produce the Artifact.

Commit Message Template.

Examples of subject lines that follow the template:

Examples that violate the template (and why):

Three Changes Into Three Commits Exercise.

Imagine a working tree where you have made three unrelated changes during a single session:
Fixed a null pointer bug in and
Renamed a confusingly named variable tmp to pendingTransactions in
Added a console log for debugging in that you now want to keep as a permanent info log

Three logical buckets in one messy working tree become three independent commits.

Here is the command sequence with narration:

At this point you have three commits, each of which:
Builds on its own
Can be reverted independently
Has a message that explains the why behind the change

Pitfalls.

Pitfall 1: "fix stuff" / "WIP" / "asdf" messages
The tell: your reads like a stream of consciousness, "wip," "fix," "more fixes," "finally working," "cleanup." These messages are useless to reviewers, future debuggers, and your own future self. They tell a reader nothing about why any change was made.
Fix: adopt a personal rule that a commit does not get created until you can write a real imperative subject. If you are genuinely not ready to commit, use to save in progress work rather than creating a WIP commit on a shared or reviewed branch.

Pitfall 2: Describing what instead of why
The tell: your commit body says "Changed the loop in processItems to use reduce instead of forEach", which is exactly what the diff already shows. A body that mirrors the diff adds zero information.
Fix: ask yourself "why did I make this change?" before writing a single word. The diff shows the what. The message is for the why. "Switched to reduce to eliminate the mutable accumulator variable that was causing a race condition under concurrent calls" is a body.

Pitfall 3: Mega commits that mix concerns
The tell: a single commit that touches a refactor, a new feature, a bug fix, and a dependency upgrade all at once. The PR description has to cover four different topics. would undo all four. points to a commit that "does everything."
Fix: use to separate concerns before they are committed. If you realize the mega commit is already in your local history but not yet pushed, you can use to split it, but that is a rung 4 technique. The easier fix is to not create the mega commit in the first place.

Pitfall 4: Commits that do not build in isolation
The tell: "I'll clean up the type errors in the next commit" or "the tests will pass once I add the migration in the commit after this one." Each of these creates a commit that breaks CI if checked out alone.
Fix: the current commit must leave the codebase in a passing state. If your change logically requires two steps that must happen together for things to pass, consider whether they can be restructured so step 1 is backward compatible and passes on its own before step 2 is added. If they genuinely cannot be separated, they are one logical change and belong in one commit.

Pitfall 5: Using for everything so bodies never get written
The tell: every commit in your history was created with. The log is full of one liners with no body, even for changes that needed explanation.
Fix: break the habit of. Run without flags. Your editor opens. The momentary friction of opening an editor is a feature, it creates space to actually think about what you are communicating. Reserve for genuinely trivial changes ("Fix typo in README").

Pitfall 6: Amending a commit that has already been pushed to a shared branch
The tell: you realize your last commit has a bad message or included too much, so you run, but you already pushed that commit. Now you need, which rewrites shared history and breaks your teammates' local copies.
Fix: never amend a commit that exists on a remote branch that others have pulled. If the commit is local only (not yet pushed), amend freely. Once it is pushed, create a new follow up commit to fix what needs fixing. The message "Fix typo in previous commit message" is not beautiful, but it is safe. Shared history is a contract; rewriting it unilaterally is a violation.

Terms Used.
Atomic commit: A commit that contains exactly one logical change, buildable, testable, and revertable in isolation, independent of adjacent commits.
Commit: A snapshot of the repository at a point in time, together with a pointer to its parent commit(s) and a message describing the change. The fundamental unit of Git history.
Commit body: The free form text that follows the blank line after the subject line in a commit message. Explains why the change was made, what alternatives were considered, and any caveats or follow up actions.
Commit message: The full text attached to a commit: subject line, optional blank line, optional body. The primary mechanism for communicating the intent of a change to future readers.
Hunk: A contiguous block of changed lines within a diff, surrounded by context lines. presents changes one hunk at a time, allowing selective staging.
Imperative mood: A grammatical form expressing a command or instruction ("Fix the bug," "Add the feature"). Git's own generated messages use imperative mood, and commit subject lines should match this convention.
(patch mode): An interactive staging mode that presents diff hunks one at a time and lets you selectively stage, skip, split, or edit each hunk before committing. The primary tool for creating atomic commits from a messy working tree.
Staging area / index: A layer between your working tree and the repository where changes are assembled before being committed. moves changes into the staging area; records the staging area as a new commit.
Subject line: The first line of a commit message, ideally around fifty characters, written in imperative mood. Serves as the headline of the commit and is displayed in one line log views.
Revert: The operation of creating a new commit that exactly undoes the changes introduced by a specific prior commit. Precise reverts depend on atomic commits; a revert of a mixed commit undoes all bundled changes at once.
Blame: The Git operation  that annotates each line of a file with the commit that last modified it. The commit message attached to a blame hit is the primary audit trail for understanding why a line of code exists.
Buildable commit: A commit that, when checked out in isolation, allows the project to compile and its tests to pass without needing any subsequent commit to complete it.

Going Deeper.

Read:
The Conventional Commits specification (conventionalcommits.org) describes a structured subject line format, that enables automated changelog generation. Not universal, but worth understanding as one popular convention.
Your project's CONTRIBUTING.md or COMMITS.md (if it exists). Many mature open source projects have explicit commit message policies. Reading one closely will sharpen your intuition.
Tim Pope's "A Note About Git Commit Messages" (available via web search) is the canonical short essay on the fifty character / blank line / body convention. It is worth reading in full once.

Practice:
Go through your last ten commit messages on any local project. For each one: Does it use imperative mood? Does it explain why, not just what? Could a stranger understand the intent from the subject alone? Rewrite all ten, not in Git history, just as a writing exercise, and notice where your habits break down.
Find a real change you made recently that touched two unrelated things. Using on the working tree before committing is hard to practice retroactively, but you can practice on a new branch: make two intentionally mixed changes, then use to separate them into two commits. Run at the end to confirm they are clean.

Bridge to rung 3: Atomic commits with good messages are the raw material that makes pull requests useful. A pull request is a container, it holds a set of commits that, taken together, represent a complete unit of work ready for review and integration. When the commits inside that container are atomic and well described, a reviewer can read the PR as a narrative: each commit is a step in an argument. When the commits are blobs of mixed work, the PR is a wall of noise. Rung 3 teaches you what makes a PR itself reviewable, its scope, its description, its connection to the task it is meant to accomplish, building directly on the commit hygiene you practice here.


Part 7. Pull Requests As The Integration Gate.

Rung 3, Pull Requests as the Integration Gate: Reviewable Units of Work.
The PR is a contract, not a formality: every line entering shared history passed through human eyes and automated checks, but only if the unit of work was small enough to actually read.

Tier: Novice Lesson handle: A large feature decomposition plan that splits one unreviewable PR into a sequence of small, independently reviewable and shippable PRs, with a one line rationale per split and the merge order.

Intuition.

Imagine you are a peer reviewer for an academic journal. A researcher submits a paper: eight focused pages, a clear abstract, a methods section you can follow, and a conclusion that maps back to the claims. You read it over a long lunch. You find a methodological flaw in section three and a citation that needs updating. You write useful comments. The paper gets better.

Now imagine a different researcher submits a 400 page manuscript. Same journal, same process. Nominally you are supposed to review it. You skim the abstract. You read the first chapter closely, skim the middle, and glance at the conclusion. You send back two vague comments. You approve it because you have four other papers in your queue, because you cannot hold four hundred pages in your head simultaneously, and because somewhere around page two hundred you stopped believing you could catch anything meaningful anyway. The 400 page manuscript ships with its flaws intact, not because reviewers are lazy, but because cognition has hard limits.

A pull request is peer review for code. The same cognitive physics apply. A reviewer can hold maybe two or three hundred lines of change in their working memory at once, enough to trace the logic, notice the edge case, ask the question that catches the bug. When a PR reaches a thousand lines of diff, the reviewer's brain crosses a threshold. The review stops being intellectual engagement and starts being a scroll. The "LGTM" that comes back is not an endorsement; it is a surrender. The bugs ride through.

This is not a criticism of reviewers. It is a structural observation. The size of the unit of work is the dominant variable in review quality, and it is entirely within the author's control. Everything else, how the description is written, how feedback is handled, what CI checks run, matters, but it all operates in the shadow of that one lever. Small PR, real review. Big PR, rubber stamp.

The pull request (or merge request, as GitLab calls it) is now the near universal gate through which code enters a shared branch. It is the mechanism by which a team imposes two checks before integration: human review and automated CI. Understanding how it works mechanically, and why size dominates its effectiveness, is the core skill of this rung.

What's actually happening.

The PR as gate: human review plus CI before code enters shared history.

A pull request is a proposal. You are saying: "I have made changes on this branch. I would like those changes to enter this other branch. Before they do, I am asking for review." The platform, GitHub, GitLab, Bitbucket, Azure DevOps, gives reviewers a structured interface for reading your diff, leaving comments, and ultimately approving or blocking the merge.

The gate has two sides. The human side is review: one or more teammates read the diff, ask questions, suggest changes, and eventually approve. The automated side is CI: a pipeline runs tests, linters, type checkers, security scanners, and whatever else the team has configured. Only when both sides are satisfied does the merge happen.

The merge happens only when both the human side and the automated side agree.

This gate exists independent of what branching model the team uses. A team following Git Flow has feature branches and release branches and hotfix branches, but every one of those merges can go through a PR. A team doing trunk based development merges short lived branches directly to trunk, through a PR. A team with no formal branching model at all, just "everyone branches off main," uses PRs. The PR is not a branching strategy; it is an integration mechanism that sits on top of whatever branching strategy the team has chosen. You will study branching strategies properly at Rung 6. For now, understand that whatever shape the branches take, the PR is the door.

One important nuance: the CI gate is only as good as what it checks. A green build means the automated checks passed. It does not mean the code is correct, it means the tests that exist did not fail. A PR gate with no tests is a gate with no lock. Building the habit of keeping CI green is valuable precisely because CI only pays off when you trust it, and you only trust it when it is always green.

Base branch, head branch, and the merge base diff.

Every PR involves two branches. The base branch is where you want your changes to land, typically main, master, develop, or some integration branch. The head branch is the branch carrying your changes, the one you created and pushed.

When a platform renders your PR's diff, it does not simply show you "everything on the head branch." It shows you the changes introduced by the head branch relative to the point where it diverged from the base branch. That divergence point is called the merge base, the most recent commit that both branches share in their ancestry.

This matters for a reason that will become very concrete at Rung 4. Imagine your base branch is main. You branched off on Monday. It is now Thursday. Since Monday, three other developers have merged work into main. The merge base is still Monday's commit. Your diff looks clean, it shows only your changes, computed against the Monday state of the codebase.

The diff looks clean because it is computed against Monday, not against what main actually looks like now.

But if one of those three developers changed a file you also changed, or introduced a behavior your code depends on, the diff is showing you a fiction: it looks like your changes stand alone, but they will be integrated on top of Thursday's main, not Monday's. The risk of conflict, or worse, a silent semantic clash, is real. The platform cannot resolve this for you. Keeping your branch current by regularly bringing in what has landed on main keeps the merge base close to the present and the diff honest. That is the subject of Rung 4. For now, simply notice that the diff you see is always relative to a merge base, and that merge base drifts further from reality the longer your branch lives.

Why size dominates: the review quality cliff.

There is a rough empirical shape to code review effectiveness as PR size increases, and while the exact numbers vary by team and codebase, the shape is consistent: quality stays reasonably high for small diffs, then falls off sharply once the diff crosses a size threshold that reviewers cannot hold in their heads. The falloff is not gradual. It is a cliff. Below it, reviewers catch real issues. Above it, they predominantly scan for obvious errors and approve.

The mechanism is simple. Code review requires the reviewer to build a mental model of what the code does, compare it to what it should do, and identify discrepancies. Building that mental model takes working memory. Working memory is limited. A 150 line PR changes a bounded region of the codebase. A reviewer can trace every path, notice every edge case, and ask meaningful questions. A 2,000 line PR changes dozens of files across multiple subsystems. No reviewer can hold all of that simultaneously. They focus on what they can understand and approve the rest on faith.

Beyond raw line count, structural complexity matters as much as size. A 500 line PR that introduces one new isolated module is easier to review than a 200 line PR that threads a change through twenty existing files. What reviewers are actually trying to hold in their heads is the scope of change, not just the quantity of text. A well scoped PR, one that does one logical thing, is reviewable even when it is moderately long. A poorly scoped PR, one that mixes refactoring with behavior change with dependency upgrades, is hard to review even when it is small, because the reviewer cannot tell what is intentional and what is side effect.

The practical implication is that the author bears most of the responsibility for review quality. A reviewer cannot make a 3,000 line PR reviewable by being more diligent. The author can make it reviewable by splitting it.

The description supplies context the diff can't.

A diff shows what changed. It cannot show why. It cannot tell the reviewer what alternatives you considered and rejected, what the risk surface is, what they should test manually, or what ticket this work closes. The PR description is where that context lives.

A description less PR forces the reviewer to reverse engineer intent from code, which is slow, error prone, and annoying. An "lgtm" comment on a description less PR is often not laziness, it is the reviewer covering for the fact that without context, there is nothing meaningful to say.

A good description has a few components. It states what the change does, briefly, in plain language. It explains why, what problem is being solved, or what ticket this closes. It identifies where the risk is: "the migration in is irreversible; test on staging before merging." It tells the reviewer how to test: "spin up locally, create an account, and verify that the email confirmation arrives." It notes any known gaps: "I punted on error handling for the edge case in PaymentService; that is tracked in number 412."

None of this needs to be long. A well scoped, well named PR with a description that answers "why" in three sentences and notes the risk in one is immeasurably better than the same code with a blank description field.

Responding to feedback: conversation chronology vs. clean final history.

When a reviewer leaves a comment on your PR, you have a choice about how to address it. The straightforward approach is to make the fix as a new commit on your branch. The conversation thread in the PR interface shows the comment, the new commit, and the reviewer's eventual approval. The chronology is preserved. Anyone reading the PR history after the fact can see what was asked, what changed, and why. This is particularly valuable on teams where PRs function as lightweight decision records.

The alternative is to use or interactive rebase to fold the fix into the original commit and force push the branch. This produces a cleaner final history, the merged commit looks like the fix was there from the start, but it has a cost: any comment threads that referred to specific lines in the original commit are now orphaned, pointing at code that no longer exists. Reviewers who had started to follow the conversation must re orient.

Whether to prefer clean history or preserved conversation is genuinely team dependent. Some teams value a pristine commit history in main above all else. Others prefer to see the review conversation intact. Many teams resolve this tension with a third option: squash on merge. When the platform squashes all the commits in a PR into a single commit at merge time, the intra PR commit history becomes moot. It never enters the main branch. So the author can commit freely during review, fix, address comment, fix, address another comment, without anyone caring about the intermediate state, because all of those commits will be collapsed into one before they land. If your team uses squash on merge, use follow up commits during review without guilt. If your team prefers rebase and merge or a plain merge commit, check what the convention is before force pushing mid review.

The workflow (copy this).
Scope before you branch. Before writing a line of code, ask: "What is the smallest shippable unit here?" If the answer is one coherent change, proceed. If the answer is "there are really three separate changes here," plan three PRs. The PR is easier to scope before you write the code than after.
Branch off the current base. Create your branch off the latest commit on the integration branch (usually main). This gives you the most recent merge base and minimizes the drift problem.
Make atomic, well named commits as you go. Even if the team uses squash on merge, you benefit from clear commits during development because they help you track your own work and write the PR description later.
Open the PR with a description. Use the template in the artifact section below. At minimum: what, why, risk, how to test. Link the ticket. If the PR is not ready for review, open it as a draft PR, most platforms support this; it signals "I want CI to run and I want a place to track this, but don't review yet."
Check CI before requesting review. If CI is failing on your own branch, fix it before asking humans to spend time on the PR. A failing CI is a signal the code is not ready; reviewers seeing a red build will (rightly) wait.
Request review explicitly. Most platforms let you assign reviewers. Do it. "I opened the PR" is not the same as "I asked someone to review it."
Respond to every comment. Even if you are not making the requested change, acknowledge it. "Good catch, fixed in the follow up commit" or "I considered this, left a note explaining why I went the other way" are both valid responses. Silence is not.
Keep CI green throughout. If your base branch has moved and now conflicts with your branch, or if a newly merged change breaks your tests, resolve this promptly. A PR that sits with a broken CI is a PR that stalls.
Merge per team policy. Check whether the team uses squash merge, rebase and merge, or merge commits. Follow the policy; consistency in how history is written is the point of having a policy.
Delete the branch after merge. Most platforms offer this automatically. A merged branch is a historical artifact; leaving it around clutters the branch list and confuses future developers about whether it is active.

Produce the artifact.

PR description template.

Large feature decomposition plan template.

When you are facing a feature that is too large to review as one PR, write a decomposition plan before you branch. The plan has three columns: the PR, a one line rationale for why this is a separate unit, and any dependencies (what must merge before this can open).

Each PR is independently shippable at the point it merges, not just at the end of the chain.

Fill this plan in before you write code. Adjust the number of rows to fit the feature, there is nothing magic about five. The discipline is in asking, for each row: "Could this ship to production without the rows that follow it, without breaking anything?" If yes, it is a genuine split. If no, rethink the boundary.

Pitfalls.

Pitfall 1: The unreviewable mega PR
The tell: your PR has more than roughly 500 lines of diff across more than a handful of files, and the description says something like "implements the new billing system." Reviewers approve it in under ten minutes without a single substantive comment.
Fix: decompose before you code, not after. Writing a decomposition plan as the first artifact of any feature larger than a day's work prevents this. If you have already written a mega PR, the fix is to split it, which is painful but still worth doing. Most of the time you can cherry pick or rework the commits into a sequence of smaller branches.

Pitfall 2: The empty description
The tell: the description field contains "see title" or is completely blank. Reviewers leave comments asking basic questions about what the PR does or why.
Fix: treat the description as a required artifact, not optional boilerplate. Even two sentences, "This adds email validation to the registration form. Closes number 88.", is vastly better than nothing. Blank descriptions signal to reviewers that the author did not think the review was worth their time; reviewers respond in kind.

Pitfall 3: Mixing refactor and behavior change in one PR
The tell: your PR renames a module, reorganizes some files, and also adds a new feature. The diff is a wall of green and red in which the actual new behavior is buried. Reviewers cannot tell what is a rename, what is a restructure, and what is new logic.
Fix: refactor then feature in sequence. A pure refactoring PR, one that changes no behavior, only structure, is trivially reviewable because the reviewer's only question is "does this change any behavior?" A feature PR on top of a clean refactor is easy to review because there is no noise. Mixed PRs are hard to review because there is no clean signal.

Pitfall 4: Stacking unrelated changes
The tell: your PR adds a new feature and also fixes a pre existing bug you noticed while working, and also upgrades a dependency that was bothering you. Three separate concerns, one PR.
Fix: separate unrelated changes into separate PRs. The bug fix might be urgent and should ship fast, it cannot if it is trapped in a feature PR still awaiting review. The dependency upgrade might introduce a risk worth discussing on its own merits. Bundling them together slows all three down and makes each harder to reason about.

Pitfall 5: Ignoring or arguing with review comments
The tell: a reviewer leaves a substantive comment. The author does not respond, or responds with "this is fine as is" without explanation, or argues at length in the comments rather than making a change and explaining the rationale.
Fix: every comment deserves a reply. "Fixed in the latest commit" is a reply. "I considered this and decided against it because X; happy to discuss" is a reply. Silence or dismissal corrodes the review culture. Even when you disagree, acknowledge the comment and explain your reasoning. That explanation often belongs as a code comment anyway, future readers have the same question the reviewer did.

Pitfall 6: Force pushing mid review and orphaning comment threads
The tell: a reviewer leaves comments on specific lines. You amend your commits and force push. The reviewer's comments now point at lines that no longer exist in the same form. They have to re read the whole diff to find what they were commenting on.
Fix: during active review, add new commits rather than rewriting history. Save the rebase and clean up for after approval, or rely on squash on merge to clean up for you at merge time. If your team absolutely requires a clean history and you must rebase, communicate to reviewers before you force push and be prepared to re request review on the new version.

Terms used.
Pull request / merge request, A proposal to merge one branch (the head branch) into another (the base branch), submitted through a platform interface that enables human review and CI checks before the merge happens. GitHub and Bitbucket call it a pull request; GitLab calls it a merge request. They are the same concept.
Base branch, The branch a PR targets; the branch into which the head branch's commits will be merged if the PR is approved. Typically main, master, or an integration branch.
Head branch, The branch carrying the proposed changes; the branch the author created and pushed. The diff is computed as: what the head branch introduces relative to the merge base.
Merge base, The most recent common ancestor commit of the base branch and the head branch. The PR diff shows changes on the head branch since this point. As the base branch accumulates new commits, the merge base grows stale.
Code review, The process of a teammate reading a proposed change before it merges, with the goal of catching bugs, improving readability, sharing knowledge, and enforcing standards.
LGTM, "Looks good to me." Shorthand approval in a review comment. When earned by genuine review of a small, well described PR, it carries weight. When applied reflexively to a large, opaque PR, it is a rubber stamp.
CI gate, The automated pipeline (continuous integration) that runs against a PR, tests, linters, type checks, security scans, etc., and must pass before merge is allowed. A required CI gate is a status check enforced by the platform.
Draft PR, A PR marked as not yet ready for review. CI runs, the PR is visible, comments are welcome, but it signals to teammates that formal review has not been requested yet.
Stacked PRs, A pattern in which multiple PRs are opened in a dependency chain: PR 2 is based on PR 1's branch, PR 3 is based on PR 2's branch. Allows parallel review of a sequence of dependent changes. Requires care when any PR in the stack is revised, as subsequent PRs must be rebased.
CODEOWNERS, A file (typically or similar) that maps paths in the repository to one or more required reviewers. When a PR touches a path with a CODEOWNERS entry, the corresponding owners are automatically added as required reviewers. You will see this more at Rung 10 when discussing guardrails.
Squash merge / squash on merge, A merge strategy in which all commits on the head branch are collapsed into a single new commit before it lands on the base branch. Makes the intra PR commit history irrelevant to the main branch's history; the author can commit freely during review without polluting the permanent record.

Going deeper.

Read:
Look up writing on the "small PR culture" at companies like Google and Meta. Both have published on their internal review tooling and the philosophy behind it, the core insight, across very different codebases and review tools, is the same: small units enable real review.
Search for writing on "stacked diffs" and tools like Graphite or the older Phabricator workflow. These are systems built explicitly around the idea that a feature should arrive as a sequence of small, reviewable patches, each one landing before the next is reviewed. The workflow is more demanding to manage but produces dramatically cleaner review history.

Practice:
Take the next feature you are about to implement and write a decomposition plan before you branch. Even if you end up merging it all as one PR because the feature is genuinely small, the discipline of asking "what is the smallest shippable unit here?" reshapes how you design code. Features that are easy to split are often features that are well designed.
On your next PR, fill out the description template fully, including the risk and how to test sections. Notice whether you get different kinds of review comments.

Bridge to Rung 4, Keeping a Branch Current:
A PR's branch doesn't sit still while it waits for review. Your teammates keep merging work into the base branch. The merge base grows stale. The diff starts to lie, showing your changes against a state of the codebase that no longer exists. Conflicts accumulate. The risk of a silent semantic clash rises.

Rung 4 addresses this directly: how to bring your branch back into sync with a moving base branch, and what the two main strategies, rebasing onto the new base, or merging the base into your branch, each do to the shape of history and why the choice matters. The skill you built here (open small, reviewable PRs) and the skill you will build at Rung 4 (keep those PRs current) are the two hands of branch hygiene. One controls the scope of the change; the other controls how long it drifts.


Part 8. Keeping A Branch Current.

Keeping a Branch Current: Rebase to Update vs. Merge from Main.
The integration branch keeps moving: every hour your branch sits still, the gap between your work and the shared baseline grows, and that gap is exactly what you have to close before your code can merge.

Tier: Novice Lesson handle: A side by side graph comparison of the same feature branch updated via rebase vs. merge, plus a written team decision note explaining which approach the team uses and why.

Intuition.

Picture a moving walkway at an airport, one of those flat escalators that glides you from Gate A to Gate C while you stand still. Now imagine you stepped off to tie your shoe. The walkway kept moving. Everyone else is now fifty metres ahead of you. When you step back on, you are not where the walkway is; you have to jog to catch up, and the longer you spent off the belt, the longer the jog.

Your feature branch is you, standing still. The integration branch, main, master, trunk, whatever your team calls the shared baseline, is the moving walkway. Every commit that lands on main while you are working on your branch is distance between you and the baseline. A single commit of distance is trivial to close. A week's worth of commits from four other engineers is a full sprint's worth of conflict archaeology.

This is divergence. It is not a catastrophic event; it is an ordinary, inevitable force that works on every branch from the moment it is created. The branch that was cut from a perfectly clean SHA will, within hours on any active team, be slightly behind. Within days it is measurably stale. Within two weeks it is the thing your teammates groan about when they see your PR open.

The lesson is not "divergence is evil, avoid branches." Branches are how parallel work happens. The lesson is that you have two ways to close that gap, rebase and merge, and understanding what each one does to the shape of history will let you choose deliberately and avoid the specific failure modes that come with each.

What's Actually Happening.

Why divergence is the time bomb.

When you create a branch, Git records the SHA of the commit you branched from. That commit is the merge base, the common ancestor between your branch and main. As long as main has not moved, your branch and main share that commit as their most recent shared ancestor, and any future merge or rebase is trivially fast: Git applies your changes on top of the same base, conflicts are impossible unless you edited the exact same bytes as someone else editing the same file.

But main moves. Alice lands a refactor of the auth module. Bob lands a schema migration. Carol lands a dependency bump that changes three lock files. Each of those commits pushes main's tip forward, which means the merge base between your branch and main is now older. The more commits that have accumulated on main since your branch point, the more "history" Git has to reconcile when you eventually try to bring the two lines together.

The pain scales non linearly in practice, not just mathematically. It is not merely that there are more diffs to reconcile. It is that each commit on main represents a decision made without your code in mind. Alice's auth refactor moved the function you are calling. Bob's migration renamed a column your new endpoint queries. Carol's dependency bump changed the API of a library you are also using. None of those people did anything wrong; they just could not see your work because it was not on main yet. The gap between your branch and main is exactly the window during which independent decisions can accumulate into contradictions.

This is why the advice "keep branches short lived" exists, not as an arbitrary style preference, but as the direct solution to this problem. A branch that lives for two days accumulates two days of divergence. A branch that lives for two weeks accumulates two weeks of it. Rung 7 will show you how teams practicing trunk based development push this to its logical conclusion: branches measured in hours, not days. For now, the takeaway is: the longer your branch lives before integrating, the more expensive the sync operation becomes. Knowing how to perform that sync well is what this lesson is about.

Rebase to update.

Rebasing your branch onto the current tip of main means you are asking Git to do this: take every commit on my branch that is not on main, lift each one off the history it was built on, and replay it, one at a time, on top of the latest commit on main.

Concretely, imagine main is at commit M3 and your branch has commits F1, F2, F3 built on top of M1 (the commit you branched from). Main has since advanced to M3 via commits M2 and M3. After, your branch history becomes: M1 becomes M2 becomes M3 becomes F1' becomes F2' becomes F3'. Note the primes: F1, F2, F3 are gone. Git computed new commits, same diffs, same messages, same authors, but with new parent hashes. They are logically the same work but cryptographically different objects.

The result is a linear history. Anyone looking at the log after a rebase sees a single clean line of commits from the beginning of the project to the present. No branch symbols, no merge nodes. From the outside, it looks as if you wrote F1', F2', F3' directly on top of M3 without ever having worked in parallel.

Rebase discards F1, F2, F3 and replays new commits F1', F2', F3' on top of main's latest tip.

This linearity has real consequences for two audiences: the reviewer and the future debugger.

For the reviewer, a linear branch is easier to follow because every commit stands on its own against the context of what existed just before it. There is no need to mentally reconstruct which commits came from main and which came from the feature branch.

For the future debugger using, a linear history is a much cleaner search space. Bisect works by binary searching commits to find the one that introduced a regression. If commits are atomic, green on their own, and laid out linearly, bisect can move through history quickly and confidently. Merge commits and branch tangles do not break bisect, but they add noise that slows the search and can make the "first bad commit" less obvious. Rung 9 covers this in depth.

The conflict experience during rebase is different from merge. When you replay commit F1 onto M3 and there is a conflict, Git pauses and asks you to resolve it before continuing. You resolve the conflict and run. Then it replays F2. If F2 also conflicts, you resolve that one too. This means conflicts during a rebase can happen multiple times, once per commit that touches code that changed on main. In a merge you resolve everything in a single session. Whether this feels better or worse depends on the person and the situation: some engineers prefer the per commit granularity of rebase conflicts (each resolution is focused and small) while others prefer the single session nature of merge conflicts.

The ours/theirs orientation flips during rebase, and this is a known trap. In a standard, "ours" means your branch and "theirs" means the branch being merged in. In, the orientation is reversed: "ours" refers to the branch you are rebasing onto (main), and "theirs" refers to the commits being replayed (your feature commits). If you have learned conflict resolution in a merge context and then switch to rebase, you will resolve conflicts backwards until someone teaches you this fact. Always pause before accepting a conflict tool's default to verify which direction "ours" and "theirs" are pointing. This is covered in detail in Rung 5.

Rebase is safe while your branch is private. The moment someone else has pulled your branch, or you have pushed it to origin and it appears in their local remote tracking refs, rebasing rewrites the shared history they are depending on. If they then try to pull after you force pushed, Git will see that the commits they have locally no longer exist on origin and will either reject the pull or require them to perform their own reconciliation. The rule is: rebase only commits that live only in your local repository. Once a commit has been shared, treat it as immutable.

Merge from main.

Merging the integration branch into yours means you are asking Git to do this: find the common ancestor of your branch and main, compute the diffs that took main from that ancestor to its current tip, and apply those diffs on top of your branch, recording a new "merge commit" whose parents are both your branch's tip and main's current tip.

Using the same example: main is at M3, your branch has F1, F2, F3 built on M1. After, your branch history becomes: M1 becomes F1, F2, F3 (your work) + M2, M3 (main's advances) becomes Merge commit MC. The merge commit MC has two parents: F3 and M3. The shape of the history is non linear, if you draw the graph, you see two tracks converging.

The result preserves the real shape of how the work happened. Main's commits appear in their original positions; your commits appear in theirs. The merge commit records exactly when the two lines of work were reconciled.

The merge commit ties both tracks together without rewriting either one.

Conflict handling in a merge is a single event. Git resolves all conflicts between your branch's state and main's state in one pass. You fix all conflicts, run on each resolved file, and then (or ) to create the merge commit. If the merge is clean, no conflicting changes, Git can fast forward (no merge commit at all) or create a merge commit automatically.

Merge commits are honest but noisy. A team that regularly pulls main into long lived branches accumulates a lot of merge commits that say "Merge branch 'main' into feature x". These commits carry no new information for a reviewer; they are bookkeeping. In a log, they appear as nodes where two tracks join, which makes harder to read and makes traverse more nodes than necessary.

The ours/theirs orientation is intuitive in merge context. When you run, "ours" is your branch (the branch you are on) and "theirs" is main (the branch being merged in). This matches most engineers' natural expectation. The flip during rebase is all the more surprising because the merge context feels so natural.

The trade off table.

Neither column is objectively better. They represent different values: rebase values a legible final history over a literal record of how work happened. Merge values accuracy of record over legibility.

Why this is usually a team standardized choice, not a per person one.

This is the subtlest point in the lesson, and it matters. Rebase and merge are not merely personal preferences that coexist harmlessly on a shared repository. They interact in ways that create friction when different people use different strategies on the same codebase.

If half the team rebases and half the team merges, the resulting log is inconsistent and harder to reason about. Code review tools and CI systems expect consistency in how branches relate to main. Some code review platforms record inline comments on specific commit SHAs; if you rebase after a review cycle, those comments are orphaned because the SHAs changed.

More concretely: if you and a colleague are both working off branches from the same base, and you rebase your branch (creating new SHA s), and your colleague is building on top of your branch (perhaps you are in a stacked PR workflow), your rebase just broke their branch. This is not a corner case; it is a normal working pattern that rebase makes dangerous.

For these reasons, most teams pick a strategy and apply it consistently. The choice is usually documented in a CONTRIBUTING file or onboarding guide. When you join a team, you adopt the team's strategy. When you are setting up a new repository, you make a deliberate choice and record it. Rung 10 covers how to design and encode workflow decisions like this as policy.

The ours/theirs orientation flip as a known trap.

This deserves its own focused paragraph because it is the single most common source of silent data loss during rebase conflict resolution.

When you are on your feature branch and run, Git's internal framing is: I am trying to incorporate "theirs" (main) into "ours" (my branch). If a conflict marker shows at the top and at the bottom, HEAD is your code (ours) and main is the incoming change (theirs). The conflict tools label their panels accordingly.

When you are on your feature branch and run, Git internally detaches your commits and replays them on top of main. During the replay of each commit, Git's framing is: the base I am replaying onto is "ours" and the commit I am currently applying is "theirs." So in a rebase conflict is main's code (the base), and the section at the bottom is your feature work being applied. Ours and theirs have swapped relative to what you are used to in a merge.

If you are using a three panel merge tool, the panel labels will reflect this. If you are resolving by hand in a text editor, you can misread which side is which and accept the wrong version. The usual tell is that after resolving, your feature's changes are gone and the file looks like it came directly from main. Always double check: after a rebase conflict resolution, does my feature's logic actually appear in the resolved file?

The fix is awareness. Before resolving any rebase conflict, remind yourself: in a rebase, "ours" is the branch being rebased onto (main), and "theirs" is my work. The flag and rerere (covered in Rung 5) can reduce how often you face this, but they do not eliminate the need to understand the orientation.

The Workflow (copy this).

This is the procedure to run whenever you want to sync your feature branch with the current state of the integration branch. Do this before opening a PR, before a code review, whenever CI is failing on stale base reasons, or on any working day your branch has been idle.

Step 1: Fetch without merging.

Fetch downloads all new commits and updates your remote tracking refs (for example, ) without changing any local branch. This is the safe first move. You now have the latest state of main locally without having disturbed anything.

Step 2: Check the divergence.

This shows every commit on that is not on your branch. If the output is empty, you are up to date and nothing needs to be done. If there are commits, these are the ones you need to absorb.

It is also useful to look at it from the other direction:

This shows your commits that are not on main yet. Together these two commands give you the full picture: X commits you are behind, Y commits you are ahead.

Step 3: Update your local main (optional but tidy).

This fast forwards your local main branch to match origin without creating a merge commit ( fails if a fast forward is not possible, which protects you from accidentally creating a merge on main). Then you return to your feature branch.

Step 4a: If your team uses rebase to update.

Git replays your commits one at a time on top of. If there are no conflicts, it completes silently. If there are conflicts, it pauses at the first conflicting commit and asks you to resolve.

For each conflict:
Open the conflicting file. Read the markers carefully, remembering the orientation: is main's version, is your work.
Edit the file to reflect the correct final state (your work applied correctly on top of main's changes).
Stage the resolution:
Continue the rebase:

If at any point you want to abort and return to exactly where you started:

After a successful rebase, your branch's commits have new SHAs. Your local branch has moved but has not. You must force push (see Step 6).

Step 4b: If your team uses merge from main.

Git performs the merge in a single operation. If there are conflicts, it stages the conflicting files and pauses. Resolve each conflict, the files, and then (or ) to complete the merge commit.

The ours/theirs orientation here is intuitive: HEAD (your branch) is ours, is theirs.

Steps 1 through 6 collapse into one decision point, and how you push at the end depends on which side you took.

Step 5: Verify the build.

Before pushing, verify that the sync did not introduce a broken state:

If the build is green, you are safe to push. If it is red, you have a semantic conflict, the code merged cleanly but the resulting behavior is broken. This situation is covered in Rung 5.

Step 6: Push your updated branch.

If you merged (Step 4b), a regular push is fine because you only added commits; you did not rewrite history:

If you rebased (Step 4a), your branch's history has been rewritten. A regular push will be rejected because the remote history and local history have diverged. You must force push, but use rather than:

checks that is still at the SHA you last fetched before it overwrites. If someone else pushed to your branch in the meantime (which should not happen on a private feature branch, but does happen if you are working across machines), the push will fail safely rather than silently discarding their work. skips that check and is a footgun. Always use.

Produce the Artifact.

The lesson handle is two things: a graph comparison and a decision note.

Part 1: The graph comparison.

Set up a minimal repository with a main branch that advances while a feature branch sits idle, then update the feature branch both ways (in separate clones or by resetting and replaying). Run in each case and capture the output. It will look approximately like this:

Annotate the graph with two observations per scenario:
What a code reviewer sees when looking at the PR's commit list.
What would encounter if it searched this range.

Part 2: The team decision note.

Write a short prose document (one page, plain text or markdown) in the following shape:

This document is the artifact. It forces you to state the choice, reason about it, and handle the edge case, which is the full cognitive loop of this lesson.

Pitfalls.

Pitfall 1: Never syncing until the pull request is open.

The tell: you open a PR and it immediately shows dozens of conflicts with main. Reviewers have to sift through conflict resolution noise in addition to your actual changes. The PR takes two days to merge because the conflicts touch files that are also being edited by others, creating a race against further divergence.

Fix: sync at the start of every working session on a feature branch. Do not wait until you are "done." Running takes five seconds and tells you exactly how far behind you are. Absorb divergence when it is small, a few commits, rather than when it is a wall.

Pitfall 2: Rebasing a branch others have pulled.

The tell: a colleague sends a message saying "my branch is broken, all my commits are now showing as duplicates" or "I pulled and now I have a bunch of conflicts with my own work." You realize you force pushed a rebase after they had already pulled the branch.

Fix: if anyone other than you has pulled your branch, do not rebase it. Merge from main is the safe option on a shared branch. If you are unsure whether someone has pulled your branch, ask or check your team's communication history before rebasing. For branches that are genuinely private (you are the only one who has ever pushed or pulled them), rebasing is safe.

Pitfall 3: Using instead of.

The tell: you pushed a rebase with and later discovered that a commit your colleague pushed to your branch (perhaps a small fix from a code review) had been silently discarded. Nothing warned you; the push succeeded.

Fix: alias out of your workflow. Use whenever you need to force push. The lease checks that you are overwriting exactly what you last fetched; if the remote has moved (someone pushed since your last fetch), the push is rejected and you can decide how to proceed with full information.

Pitfall 4: Resolving rebase conflicts backwards because of the ours/theirs flip.

The tell: after finishing a rebase, you discover that the file looks exactly like main's version. Your feature code is gone. Or: you accepted "ours" in a conflict tool intending to keep your feature work, but "ours" in a rebase context means main, so you accepted main's version and discarded your own.

Fix: before resolving any conflict during a rebase, say aloud (or in a comment): "In a rebase, ours = main, theirs = my feature work." Open the conflict markers and verify which side contains your feature logic before choosing. If your merge tool has labeled panels, verify the label to content mapping matches this orientation before clicking "accept ours" or "accept theirs."

Pitfall 5: Merging main into the feature branch so frequently that the history becomes unreadable.

The tell: on the feature branch shows a dozen "Merge branch 'main' into feature x" commits. Reviewers cannot follow the feature's logical progression because every two or three feature commits is interrupted by a merge commit. The PR diff is clean, but the commit history is a mess.

Fix: if you are on a team that uses merge from main, merge less frequently, once per session, or once when main has moved far enough to matter, not automatically every morning. If cleaner history is a priority, the team may want to adopt rebase to update instead. Squash merging at PR time (squashing all branch commits into one commit on main) is another escape hatch, though it loses commit granularity permanently.

Pitfall 6: Rebasing a branch that was branched off another feature branch (stacked branches).

The tell: you have a branch B based on branch A (a stacked PR setup). Someone asks you to rebase B onto main. You do so. Now B's history begins at main's tip, not A's tip, and if B shared commits with A, you may have duplicated or lost work.

Fix: be careful with stacked branches. Rebasing a mid stack branch onto main requires rebasing with to specify exactly where the replayed commits should land, not a simple. Before doing any rebase in a stacked branch setup, draw the DAG on paper or in your terminal with and confirm what you expect to happen. When in doubt, create a backup branch before rebasing  so you can recover if the rebase produces an unexpected result.

Terms Used.
Divergence: The state where two branches share a common ancestor but each has commits the other does not. Divergence grows over time as main advances and your branch stays still.
Integration branch: The branch everyone merges into and pulls from as the shared baseline, typically main, master, or trunk. The authoritative record of the project's current state.
Rebase: A Git operation that lifts commits off their current base and replays them on top of a different base. Used to update a feature branch by replaying its commits on top of the latest main, producing a linear result.
Merge: A Git operation that combines the histories of two branches into a new merge commit with two parents. Preserves the original shape of both branches' histories.
Merge commit: A commit with two parent commits, created when two lines of history are joined. Contains no new code changes, its content is the reconciled state of both parents. Recorded permanently in the history.
Fast forward: A merge where the target branch has no commits the source branch does not already contain. Git can advance the pointer forward without creating a merge commit. The result is identical to a rebase in terms of history shape.
Linear history: A commit graph where every commit has exactly one parent, a single unbroken chain from the beginning of the project to the present. Produced by rebase workflows.
force with lease: A safer variant of that fails if the remote branch has moved since you last fetched. Prevents silently overwriting commits that someone else pushed after your last fetch.
ours / theirs (rebase orientation): In a rebase conflict, "ours" refers to the branch being rebased onto (the base, usually main) and "theirs" refers to the commits being replayed (your feature work). This is the opposite of the merge orientation, where "ours" is your current branch.
Branch update strategy: The team's documented decision about whether to use rebase to update or merge from main when syncing feature branches with the integration branch. Should be consistent across the team and recorded in onboarding materials.

Going Deeper.

Read:
The Git documentation for pull.rebase (a config option that makes rebase instead of merge by default) and rebase.autoStash (which automatically stashes and re applies uncommitted changes around a rebase). Understanding these helps you decide how to configure your local environment to match your team's strategy without extra manual steps.
The documentation for in. The exact semantics of the lease check and when it can still be fooled (in particular: if you ran recently, the lease reflects the fetched state, which may already differ from what your colleague sees) are worth understanding precisely.

Practice:
Set up a test repository with two branches that have diverged by at least three commits each. Update the feature branch first by rebase, run, and capture the output. Then reset the feature branch to its original state (before the rebase) using to find the pre rebase SHA, and update it by merge. Capture that output too. Put them side by side. This concretely shows what each strategy produces, which is the lesson's artifact.
Practice introducing a conflict intentionally: edit the same line in the same file on both main and your feature branch, then perform both a rebase based sync and a merge based sync and observe how the conflict resolution experience differs, especially the ours/theirs orientation.
Look up (Reuse Recorded Resolution). After practicing conflict resolution, rerere can record your resolutions and replay them automatically if the same conflict appears again (common on long lived branches that are synced repeatedly). You will use rerere more formally in Rung 5.

Bridge to Rung 5:

Both rebase and merge can surface conflicts, hunks where Git cannot automatically reconcile two versions of a file. Rung 4 taught you how to decide which sync strategy to use and how to reach the conflict. Rung 5 teaches you how to resolve conflicts well once you are in them: reading the diff3 format that shows the common ancestor alongside both sides, using rerere to avoid re resolving the same conflict twice, and, most importantly, recognizing that a clean merge is not the same as a correct one. Git can merge two branches without any conflict markers and still produce a codebase that does not compile, fails tests, or has contradictory business logic. Rung 5 calls these semantic conflicts, and they are the ones Git cannot see.


Part 9. Resolving Conflicts At Team Scale.

Rung 5, Resolving Conflicts at Team Scale: Semantic, Not Just Textual.
The hardest conflicts never show a marker: Git catches the lines that collide; it is blind to the meaning that breaks.

Tier: Intermediate Lesson handle: Two engineered scenarios, one textual conflict resolved via diff3 narrated as ours/base/theirs, and one semantic conflict that merges cleanly but breaks the build, with a written account of how a CI gate or review step is what actually catches the second.

Intuition.

Picture two editors working on the same novel in separate hotel rooms, both with a printout of chapter seven. The first editor rewrites a clunky paragraph, tightening sentences, swapping the word "ran" for "sprinted." The second editor, working the same paragraph, cuts two sentences that felt redundant and adds a new one for rhythm.

When both markups come back to the manuscript room, a copy editor can see the collision immediately. Two versions of the same paragraph are sitting side by side on the desk. The clash is visible. The copy editor reads both, reads the original, and constructs a new version that carries both people's improvements. This is a textual conflict: the overlap is spatially obvious, Git flags it with markers, and a careful human can reason through it.

Now imagine a different scenario. The first editor goes through the whole novel and does a global find and replace: every occurrence of the character name "Thomas" becomes "Tom." Four hundred and sixty three replacements. The second editor, meanwhile, writes three brand new scenes in chapters nine, eleven, and fourteen, scenes where a new character named Thomas appears for the first time. Neither editor touched the same sentence. There is no overlap on the page.

When the manuscripts are merged, the copy editor sees no collision. Every paragraph looks fine. The diff is clean. And yet the novel is now broken: the new character in chapter nine is introduced as "Thomas," but every other character has been trained by four hundred previous pages to call him "Tom." The story contradicts itself, but the contradiction only becomes visible when you read the whole thing for meaning.

Git is the copy editor's assistant. It is extraordinarily good at the first problem and completely blind to the second. It compares text. It does not understand intent, semantics, function signatures, variable names, units of measurement, or whether two independently green changes compose into a broken whole.

This lesson is about learning to treat conflict resolution as a reasoning problem, not a text editing problem. "No markers remaining" is not the definition of resolved. Build green and tests green is.

What's actually happening.

Conflict markers as structured data, and how diff3 surfaces the base.

When Git cannot automatically merge two versions of a hunk, it writes conflict markers directly into the file. The default format looks like this:

The line labels your current branch (HEAD, "ours"). The line is the separator. The line labels the incoming branch ("theirs"). This is the default two way view: your version vs. their version.

The problem with the two way view is that it tells you what changed but not why. You see two competing answers, but you do not see the shared starting point. That makes it hard to reason about what both people were actually trying to accomplish.

Git supports a three way conflict style called diff3 (and a refined version called zdiff3 in newer Git releases). When you enable it, the markers expand to show a third section: the merge base, which is the common ancestor commit from which both branches diverged.

Now you have structured data. The section is the base. Reading the three sections together:
Base: "ran down the hallway", what it said before either of you touched it.
Ours (HEAD): Changed "ran" to "sprinted", a precision/energy improvement.
Theirs: Added "quickly" and changed the destination, a different flavor of the same improvement, plus a factual edit about where the character is going.

With this framing, the resolution is no longer "pick one." It's "construct the version that honors both intents." Maybe it's "sprinted quickly toward the exit." Maybe the "toward the exit" is semantically important and "sprinted down the hallway" was factually wrong. You cannot know without reading the context, but now you at least have the question framed correctly.

Reading base, ours, and theirs together turns "pick a side" into "reconstruct the intent."

Enable diff3 globally like this:

Or switch to zdiff3, which handles overlapping edits more cleanly:

Once set, every conflict you open will show the base section. Make a habit of reading all three.

Reasoning from base plus both intents instead of picking a side.

The two failure modes in conflict resolution are mirror images of each other. The first is panic picking, you look at the markers, choose one side, delete the other, and move on. The second is line by line carpentry, you carefully stitch lines from both sides without ever asking what the code is supposed to do.

The correct frame is intent first:
Read the base. What was here before either of you changed it?
Read ours. What problem were we solving? What invariant were we trying to satisfy?
Read theirs. What problem were they solving? Do the two problems compose, or do they contradict?
Write a resolution that satisfies both intents, which sometimes means neither version verbatim.

This sounds obvious but it requires discipline under pressure. Conflicts feel like obstacles to getting back to "real work." The temptation is to resolve them as quickly as possible. Rushing is where semantic breakage gets introduced: you pick a side that is syntactically fine but wrong in meaning.

A good mergetool (a three pane diff viewer like vimdiff, IntelliJ's built in merge editor, or VS Code's merge editor) makes this easier because it keeps all three panels visible simultaneously. You are not reading raw markers in a text file; you are navigating a structured comparison. Learn whichever tool your team uses and learn it deliberately.

git rerere, recording and replaying resolutions for long rebases.

If you are on a long lived branch and repeatedly rebasing onto a fast moving integration branch, you will encounter the same conflict multiple times. The same hunk, the same markers, the same resolution you already worked out, except Git has forgotten what you decided.

git rerere (Reuse Recorded Resolutions) solves this. When rerere is enabled, Git records the conflict state (the before) and the resolution you applied (the after) in a local database under. The next time the same conflict arises, same left side, same right side, Git applies your recorded resolution automatically.

Enable it globally:

When rerere fires, Git will print a message telling you it reused a recorded resolution. You should still verify the result: rerere is mechanical replay, not reasoning. If the context around the conflict has changed enough that the old resolution is now wrong, you need to override it.

Rerere is especially valuable during interactive rebases of branches with many commits. Without it, you might resolve the same conflict ten times across ten replays. With it, you resolve it once, and rerere handles the repetition.

One caveat: rerere's database is local. It does not sync to the remote. If two people are collaborating on the same long branch and both rebasing, each builds their own rerere cache independently.

Rerere replays a resolution you already worked out, it does not reason about whether it still applies.

Textual conflicts vs. semantic conflicts, Git is blind to meaning.

This is the most important concept in this lesson, and it is the one most often skipped.

A textual conflict is one Git detects: the same lines were changed in incompatible ways by both branches. Git writes markers. You see them. You resolve them. These conflicts are annoying but legible.

A semantic conflict is one Git does not detect: both branches touched different lines, so the merge is textually clean, but the resulting code is broken because the two changes interact in a way Git cannot see.

Three concrete patterns:

The rename vs new caller. Branch A renames a function from calculateTotal to computeOrderTotal everywhere it is called. Branch B adds a new feature that calls calculateTotal. The merge is clean, no overlap in the diff. But after the merge, Branch B's new feature calls a function that no longer exists. The build fails. Git never knew.

The moved function. Branch A moves a utility function from into and updates the import in checkout.js. Branch B adds a new module cart.js that imports the function from its old location in. Clean merge. Broken import. The file still exists (Branch A only moved the function, not deleted the file), so the error might not even be a missing module error, it might be a subtler "function not found in this module" error that only surfaces at runtime.

The changed units. Branch A refactors a pricing module to work in cents (integers) rather than dollars (floats), updating all internal arithmetic. Branch B adds a new discount calculation that feeds a dollar amount value into the same module. The merge is clean. The arithmetic is now wrong by a factor of one hundred. No compiler, no linter, and no conflict marker will catch this. Only a test that checks the actual output will.

In all three cases, the resolution is not in the merge itself, it's in what comes after. Build the code. Run the tests. The only correct definition of "this conflict is resolved" is: the build is green and the relevant tests pass.

If you do not have tests that exercise the interaction between the two changes, you are relying on manual inspection of code you just merged, which means you are relying on yourself to notice the semantic problem while you are also in the middle of managing markers, pressure, and cognitive load. That is an unreliable system.

Why "no markers left" is the wrong definition of resolved.

After you edit away every and, Git's staging machinery is satisfied. will show the file as modified and ready to add. will accept it. The branch will build, or it won't.

The absence of markers means only one thing: you edited the file. It does not mean:
The logic is correct.
Both people's intentions are honored.
The code compiles.
The tests pass.
You understood what the base was trying to do.

This seems obvious when stated plainly, but under time pressure, "I cleared the markers" feels like done. The discipline is to treat marker clearance as the beginning of resolution, not the end. After clearing markers, your checklist should continue: stage the file, build the project, run the affected tests, and only then commit.

Some teams enforce this by requiring CI to pass on rebased branches before merging. That catches textual resolutions that produced broken code. It does not catch semantic conflicts unless those conflicts are covered by tests, which is why test coverage of integration boundaries is not optional in a high frequency integration team.

Small frequent integration shrinks the semantic conflict window.

There is a strategic implication buried in all of this. The longer two branches diverge, the larger the surface area for both textual and semantic conflicts. Textual conflicts grow roughly linearly with divergence time, the more commits, the more lines changed, the more chances for overlap. Semantic conflicts grow faster than linearly: the more each branch changes independently, the harder it becomes to reason about their interaction.

The cleanest mitigation is not cleverer tooling. It is shorter branches. When a branch lives for hours rather than days, the delta is small, the overlap is small, and the semantic conflict surface area is small. The reviewer can hold both changes in their head simultaneously and notice the interaction problem. When a branch lives for two weeks, no reviewer can hold that in their head, and the CI suite bears the full weight of catching semantic problems, which it only does if the relevant code paths are tested.

This is the bridge to the next rung: the question of how long branches should live is not arbitrary. It is a strategic decision with real consequences for conflict frequency, conflict severity, and the reliability of your integration process.

The workflow (copy this).

Use this sequence every time you encounter a merge conflict.

Step 1: Enable diff3 if you haven't already.

Do this once. It applies to all future conflicts.

Step 2: Enable rerere if you haven't already.

Also a one time setup. Particularly important if you rebase frequently.

Step 3: When a merge or rebase halts, list conflicted files.

Step 4: Open each conflicted file in your mergetool or editor.

Step 5: For each conflicting hunk, read all three sections.
Base (the section): what was here before either branch touched it.
Ours: what our branch changed it to, and why.
Theirs: what the incoming branch changed it to, and why.

If you cannot determine the intent from the code alone, look at the commits that introduced these changes: and.

Step 6: Construct a resolution that honors both intents.
Write the result directly. Do not just delete one side. Do not just concatenate both. Reason about what the correct outcome is given both sets of goals.

Step 7: Stage the resolved file.

Step 8: Repeat for all conflicted files, then complete the merge or rebase.

Step 9: Build the project.

If it fails, the conflict is not resolved yet. Diagnose the build error, which will often point directly to the semantic conflict you introduced.

Step 10: Run the tests, especially for code near the conflict sites.

If tests fail, the conflict is not resolved yet.

Step 11: Only when build and tests are green is the conflict resolved.
Commit or push accordingly.

Produce the artifact.

Below is the conflict resolution checklist followed by two engineered scenarios.

Conflict Resolution Checklist.

Scenario 1: Textual Conflict Resolved via diff3.

Setup. A team is working on a small e commerce codebase. The integration branch is main. Two developers branch off the same commit.
Developer A (branch ) modifies the function that formats a price for display, changing the rounding behavior from two decimal places to dynamic precision based on the currency.
Developer B (branch ) modifies the same function to append a tax inclusive label to the displayed price.

Both branches are independently merged to a staging environment, reviewed, and approved. Developer A's branch merges to main first. Developer B now rebases their branch onto main.

The conflict. After, Git halts on. The diff3 markers look like this (simplified for clarity):

Reading the three sections.
Base: The original: two decimal places, currency appended, no tax label.
Ours (HEAD = main, which now has A's change): Dynamic decimal precision based on currency type. The currency label is still appended. No tax label.
Theirs (Developer B's branch): Still hardcoded two decimal places, but the tax label is appended.

Constructing the resolution. Neither side is "wrong." Developer A changed how precision is determined. Developer B added a label. These are independent improvements. The resolution combines both:

Developer B stages the file, continues the rebase, builds the project (no errors, the function signature is unchanged), runs the tests (the existing price formatting tests pass; the new tax display tests also pass), and completes the rebase.

Why this worked. diff3 made the base visible, which made the intent of both changes clear. Without the base, Developer B might have looked at "two competing versions" and guessed wrong about what Developer A was trying to accomplish. With the base, the reasoning is mechanical: A changed the precision logic, B added a label, both improvements apply.

Scenario 2: Semantic Conflict, Clean Merge, Broken Build.

Setup. The same codebase. Two developers branch off main.
Developer C (branch ) renames the utility function to throughout the codebase. They update every call site they can find: checkout.js, cart.js, and the test files. It's a careful, thorough rename. The branch passes CI before merging.
Developer D (branch ) adds a new loyalty points redemption flow. As part of this, they introduce a new module loyalty.js that calculates the final price after applying a loyalty discount. Inside that module, they call, the old name, because at the time they branched, that was the correct name.

Developer C's branch merges to main first. Developer D now opens a PR against main. The PR passes automated diff checks. The reviewer looks at loyalty.js and the new loyalty flow, which looks correct. Nobody notices the stale function name because the reviewer is not looking at checkout.js and loyalty.js simultaneously.

The merge. There is no textual conflict. loyalty.js is a brand new file. checkout.js, cart.js, and were untouched by Developer D. Git merges the branches without any marker. The merge commit is created.

The break. CI runs on the merge commit. The build step fails:

The function applyDiscount no longer exists. It was renamed three days ago on Developer C's branch, which merged before Developer D's. Developer D's branch was written against an older version of the codebase, and the semantic incompatibility, a call to a renamed function, never produced a conflict marker because the two branches never touched the same lines.

No marker ever appears because the two branches never touch the same line, only the build catches it.

What actually caught it. CI. The build failed on the merge commit. If this team had no CI and simply checked "are there any markers?", this broken code would have landed on main. If they had CI but a slow CI pipeline that developers skip waiting for, the same. The only reliable catches for this class of error are:
A CI gate that builds and tests the merge commit (not just the branch tip).
A reviewer who happens to look at the full picture, the new module and the recent rename, simultaneously. This is unreliable at scale.
Tests for the loyalty redemption flow that exercise the actual function call, which would have failed immediately on first run.

The fix and the lesson. Developer D updates loyalty.js to call applyPercentDiscount, the build goes green, CI passes, and the PR merges cleanly. The lesson: the conflict existed from the moment Developer D's branch diverged from the point where Developer C's rename happened. Git never knew. Only a build and test run revealed it.

Pitfalls.

Pitfall 1: Deleting until it compiles.
The tell: you open a conflicted hunk, read two versions you don't fully understand, and start deleting lines until the file parses and the markers are gone.
Fix: never resolve a conflict you cannot explain. If you don't understand what the base was doing or why either branch changed it, read the commits that introduced those changes before touching anything. and are your tools.

Pitfall 2: Accept theirs or accept ours wholesale, losing one side's intent.
The tell: you use or as a general conflict resolution strategy, not as a deliberate choice.
Fix: wholesale side selection is only correct when one branch's change is entirely superseded, which happens but is rarer than it feels in the moment. Before wholesale accepting a side, explicitly verify that the other side's changes are genuinely not needed (e.g., they were reverted or the same change was made differently on your side).

Pitfall 3: Calling it resolved after clearing markers without building.
The tell: followed immediately by or, with no build step in between.
Fix: make "build the project" a physical habit after every conflict resolution, not an optional check. If the build is fast (under a minute), there is no excuse. If the build is slow, at minimum run the tests most directly related to the files you just resolved.

Pitfall 4: Ignoring semantic conflicts because CI is slow or absent.
The tell: the team has a CI pipeline that takes twenty minutes, so developers push and move on before it finishes, treating a green merge as done once it lands.
Fix: semantic conflicts are caught by CI, not by human review alone. A slow CI pipeline that developers ignore is functionally no CI pipeline. Invest in making CI fast enough that waiting for it is not painful, or at minimum, establish a norm that merge commits are not considered "done" until CI reports green.

Pitfall 5: Resolving the same conflict repeatedly without rerere.
The tell: during a long rebase with many commits, you resolve the same hunk in the same way for the third time, copying your previous resolution from a terminal buffer.
Fix: enable before you start the rebase. If you are already in the middle of a rebase and rerere is off, finish this rebase manually and enable it before the next one. Rerere is a one line config change with no downside for interactive use.

Pitfall 6: Misreading ours/theirs during a rebase.
The tell: during a rebase, you assume means "my branch", but during a rebase, HEAD refers to the branch you are rebasing onto, not your own branch.
Fix: during a rebase, (ours) is the upstream branch (e.g., main), and (theirs) is your commit being replayed. This is counterintuitive if you are used to merge conflicts. When in doubt, check for the message "You are currently rebasing branch X onto commit Y" to orient yourself, or use a mergetool that labels the panels explicitly.

Terms used.
Merge conflict, a state Git enters when two branches have made incompatible changes to the same region of a file, requiring human judgment to produce a single unified version.
Conflict markers, the, and lines (and in diff3 mode, ) Git writes directly into conflicted files to delimit the competing versions of a hunk.
Ours, in a merge conflict, the version belonging to the branch currently checked out (HEAD). During a rebase, "ours" refers to the branch being rebased onto, which is counterintuitive.
Theirs, in a merge conflict, the version belonging to the incoming branch. During a rebase, "theirs" refers to the commit from your own branch that is being replayed.
Merge base, the most recent common ancestor commit of two branches; the point at which they diverged. diff3 mode surfaces this as the middle section in a conflict marker.
diff3 / zdiff3 conflict style, a Git merge conflict display mode (configured via merge.conflictstyle) that shows three sections in each conflicting hunk: ours, the merge base, and theirs. zdiff3 is a refined variant that handles overlapping edits more cleanly. Enabled with.
git rerere, (Reuse Recorded Resolutions) a Git feature that records how you resolved a conflict and automatically replays that resolution the next time the identical conflict arises. Enabled with.
Textual conflict, a conflict Git can detect: the same lines were modified by both branches in incompatible ways. Git writes markers and stops. Resolvable by human reasoning over the three sections.
Semantic conflict, a conflict Git cannot detect: two branches each make changes to different lines, so the merge is textually clean, but the combined result is semantically broken, a renamed function still called by its old name, a moved module imported from its old path, a changed unit consumed by code expecting the old unit. Only a build or test run catches these.
Build green definition of resolved, the principle that a merge conflict is not resolved until the project builds successfully and the relevant tests pass. Clearing markers is a necessary but not sufficient condition.
Mergetool, a graphical or terminal based three pane diff viewer invoked by that displays the base, ours, and theirs panels simultaneously, making it easier to reason about and construct a correct resolution.
Hunk, a contiguous block of changed lines within a diff or conflict. A single file may contain multiple hunks, each representing an independent region of change.

Going deeper.

Read:
The Git documentation for merge.conflictstyle explains diff3 and zdiff3 options. The documentation for explains what is recorded, where it is stored, and how to inspect or clear the cache.
Git's merge strategies page describes the ort strategy (the default since Git 2.33) and how it differs from the older recursive strategy, particularly around rename detection, which is directly relevant to the rename vs new caller semantic conflict pattern.

Practice:
Set and in your global config right now, before your next conflict.
Engineer the two scenarios from this lesson's artifact in a toy repository: create a textual conflict deliberately (two branches editing the same function) and a semantic conflict (branch A renames a function, branch B adds a call to the old name). Merge them, observe what Git does and does not catch, and practice the checklist.
Use on a real conflict if you have been resolving conflicts in raw text. The three pane view materially reduces the cognitive load.

Bridge to Rung 6:
If the root cause of severe semantic conflicts is long lived branches that accumulate large deltas from main, then the natural question is: how long should a branch live? The answer is not purely a personal or team preference, it is a strategic decision with first order consequences for conflict frequency, conflict severity, and integration reliability. Rung 6 maps the full landscape of branching models, Git Flow, GitHub Flow, and trunk based development, examining how they differ on exactly this variable, and what context each one fits.


Part 10. The Branching Strategy Landscape.

Lesson 6, The Branching Strategy Landscape: Git Flow, GitHub Flow, Trunk Based.
One variable rules them all: branching models differ on how long a branch lives before it integrates, and that single choice cascades into merge risk, review culture, CI demands, and release ceremony.

Tier: Intermediate Lesson handle: A one page comparison table of Git Flow, GitHub Flow, and trunk based development organized by branch lifetime and merge risk, plus a written diagnosis of a real or seeded repo's de facto model and whether it fits.

Intuition.

Picture a professional kitchen during dinner service. The head chef needs food moving from raw ingredients to plated dishes, and there are always several cooks working at once. How the kitchen coordinates that parallel work is a design decision, and there are at least three recognizably different ways to run it.

Kitchen One assigns each cook a dedicated prep station. Cook A owns sauce. Cook B owns proteins. Cook C owns garnish. Each station works independently, building up a full prep load before anything gets combined. Once a week, or once a release cycle, all the stations merge their output together at the pass, the head chef reconciles whatever doesn't fit, and food goes out. This kitchen can manage very complex menus with predictable release windows. The cost is that by the time work merges, each station has been operating in isolation long enough that the sauce was sized for a dish that the protein cook slightly changed. Integration is a real event. This is Git Flow.

Kitchen Two has one main pass line and no separate stations. Every cook plates directly off the pass, but each one picks up a ticket, disappears to a small side counter for twenty minutes, and brings back a finished plate for the expediter to inspect before it hits the pass. The side counter sessions are short, one dish, one ticket, one review. Rejected plates come right back. The pass keeps moving because nothing sits on the side counter long enough to go cold. This is GitHub Flow.

Kitchen Three is a high volume counter service operation. Every cook works the single line, continuously. There are no side counters. Changes happen in real time, in place. The line only works because every cook is highly skilled, communication is constant, and a quality check runs automatically after every single action. If anything goes wrong, the whole line stops until it's fixed. This is trunk based development.

Notice the variable that changes across all three: how long food sits before it hits the pass. That is branch lifetime. Everything else, merge complexity, review ceremony, release predictability, CI requirements, flows from that one number. A week of isolation produces a week's worth of divergence. Twenty minutes of isolation produces almost none. Zero isolation means you need other mechanisms to stay safe.

This is the lesson. The models are not competitors in a beauty contest. They are different points on a single spectrum, each optimized for a different set of real constraints.

What's actually happening.

The unifying lens: branch lifetime drives divergence drives merge risk.

Rungs 4 and 5 established the mechanics behind this. When you branch off main (or develop, or trunk), you start accumulating divergence the moment anyone else commits to the integration branch. The longer your branch lives, the more divergence accumulates. The more divergence accumulates, the higher the probability of a conflict, textual or semantic. Semantic conflicts (rung 5) are the dangerous kind: they merge cleanly, they pass text level checks, and they break the build or produce wrong behavior. The only reliable defense against semantic conflicts is keeping branches short enough that the gap between your change and the base never grows large.

This is not an opinion. It is a consequence of how diff and three way merge work. Merge tools can detect that two changes touched the same lines (textual conflict). They cannot detect that your refactored function signature and their new call site are now mismatched when they happened to land on different lines (semantic conflict). The shorter the branch lifetime, the smaller the semantic gap, the lower the probability that a silent semantic conflict exists.

Every branching model is a different answer to the question: how do we manage this divergence over time problem while still shipping useful software and maintaining code quality?

Git Flow.

Git Flow is a branching model first described by Vincent Driessen around 2010 and widely adopted for desktop software, mobile apps, libraries, and any product where versioned releases are the norm. It is worth understanding as a historical artifact and as the right answer for a specific class of problems, not as a universal default, which it became for many teams by cargo culting.

The model defines a permanent two branch structure: main (sometimes called master) represents what is currently in production, tagged with version numbers. develop is the ongoing integration branch, it represents the "next release" under construction. All feature work branches from develop, not from main. When a feature is complete, it merges back into develop. When develop accumulates enough finished features to warrant a release, a release branch forks from develop. The release branch is frozen for new features, only bug fixes are merged in, while QA, documentation, and release preparation happen. When the release branch is declared ready, it merges into both main (getting a version tag) and back into develop (picking up any bug fixes made during the release window). Hotfix branches fork from main when a production bug needs an immediate fix, are fixed there, and merge back into both main and develop.

Feature work always lands on develop first; only a release or hotfix branch ever touches main.

The lifetime profile is long. Feature branches might live days or weeks. Release branches can live days. The develop branch is permanent. Main is permanent.

The merge ceremony is high. Merging long lived branches back into develop produces real conflicts, especially when multiple feature branches have been touching overlapping areas of the codebase. Code review happens at the PR level but also implicitly during release branch stabilization.

The fit is versioned software with a predictable release cadence. If you ship a mobile app with a submission review window, a desktop application with an installer, a public API with a changelog, or an embedded firmware that goes through hardware QA, Git Flow's overhead buys you something real: the ability to freeze a release branch for stabilization while the next version is already under development on develop. Two versions in flight simultaneously is a genuine capability, and Git Flow's topology supports it structurally.

The misfit is any team deploying continuously to the web. A web application that ships ten times a day has no use for a release branch. It has no submission review window. The stabilization period that release branches exist to protect is simply not a constraint. Running Git Flow in that context means paying all the ceremony overhead for a benefit you are not collecting.

GitHub Flow.

GitHub Flow emerged as a simplification for continuously deployed web applications, popularized by GitHub's own engineering blog around 2011. It dispenses with the develop/release/hotfix structure entirely. There are two kinds of things: main and short lived feature branches.

The model: branch from main, make a focused change, open a pull request against main, get reviewed, merge into main, deploy. Main is always in a deployable state. Every merged commit is potentially a deployment.

Every merge to main is a deployable, and often deployed, unit of work.

The lifetime profile is short, typically hours to a few days. Review is the gate. CI runs on the branch before merge. If CI fails, the branch does not merge.

The fit is teams deploying often, teams where main is always shippable, and teams where "release" means "deploy the current main." The model is simple enough that it requires minimal tooling and almost no explanation. New engineers understand it immediately.

The misfit is products that need parallel version maintenance. If you need to patch version 2.3 of a library while version 3.0 is in active development, GitHub Flow gives you no structural answer. You can improvise long lived maintenance branches, but now you are operating something closer to a simplified Git Flow without the vocabulary for it.

Trunk Based Development.

Trunk based development (TBD) is the most demanding model and the one most directly aligned with the practices of continuous integration as originally conceived. The defining characteristic: all developers integrate into a single shared branch, the trunk, at least once a day, often many times a day. Branches, when they exist at all, are extremely short lived: hours, not days.

In a strict TBD team, a developer starts work in the morning, makes a small, focused change, pushes to trunk by midday, and starts the next change. Nothing sits unintegrated overnight. Some TBD practitioners go further and commit directly to trunk without a branch at all, relying on pair programming and pre push hooks rather than asynchronous PR review.

The lifetime profile is the shortest of the three: measured in hours. Some practitioners measure it as "a change small enough to describe in one sentence."

The fit is teams with strong CI, high test coverage, a culture of small commits, and either synchronous review (pair programming, mob programming) or very fast asynchronous review. TBD does not work without a trusted CI gate that runs fast. If your test suite takes forty five minutes and a broken trunk blocks the whole team, you will feel every false negative acutely. TBD also relies heavily on feature flags (rung 8) to let unfinished work live on trunk without being visible to users, the ability to ship code dark is load bearing infrastructure for this model.

The misfit is teams where CI is slow or flaky, where test coverage is low, where review culture is heavyweight, or where engineers are geographically distributed across many time zones in ways that make synchronous review impractical at the frequency required.

GitLab Flow deserves a mention here as a pragmatic middle ground: it layers environment branches (staging, production) or release branches onto a GitHub Flow style main, acknowledging that some teams need a staging environment gate without the full Git Flow ceremony. It is not a third major model so much as a recognized variant.

No model is "best", each is a fit for constraints.

This point is worth hammering because teams make real mistakes from treating model choice as a matter of taste or tribal identity. A team that adopts Git Flow because they heard large companies use it, while shipping a SaaS product continuously, will accumulate long lived feature branches and suffer regular merge events that no tooling can fully automate away. A team that adopts trunk based development because it sounds progressive, while their test suite is fragile and their trunk breaks twice a week, will spend more time in "trunk is red, hold your pushes" states than in productive flow.

The actual constraints to evaluate are:

Release cadence. How often do you ship? Multiple times per day favors shorter branch lifetimes. Once per quarter favors longer lived stabilization infrastructure.

Team size and review culture. Very small teams (two or three engineers) can often move fast enough to keep branches naturally short. Large teams with many concurrent workstreams need explicit conventions to avoid the "my branch has been open for three weeks" failure mode. Review culture matters too: if your organization treats PR review as a lightweight async signal, short branches and frequent PRs are low cost. If review is heavy, synchronous, and slow, reducing branch lifetime requires changing the review culture first.

CI maturity. This is often the real bottleneck. TBD is effectively impossible without a fast, reliable, high coverage CI pipeline. GitHub Flow works with moderate CI. Git Flow can survive weak CI because the merge ceremony provides a human quality gate that partially compensates for automated testing gaps.

Product type and deployment model. Web apps, versioned libraries, mobile apps, embedded firmware, and internal tooling all have different deployment constraints. Versioned things, anything that ships as an artifact someone else pins to, need some analog of Git Flow's release branch concept.

Existing team habits. A team that has been running Git Flow for three years will not successfully adopt trunk based development by renaming a branch. The cultural and tooling changes required are real. Model transitions should be explicit, gradual, and accompanied by investment in CI and test coverage.

Reading a repo's graph to diagnose the de facto model.

The most practically useful skill in this lesson is not knowing the three model descriptions, it is being able to look at a real repo and determine what model the team is actually operating, as opposed to what they call it. Many teams claim to be "doing TBD" while running branches that live for two weeks. Many teams claim to be "doing GitHub Flow" while operating what is structurally Git Flow without the vocabulary.

The graph tells the truth.

Open your repository's branch list and sort by last activity date. This immediately surfaces branch lifetime patterns. Branches with last commits from more than a week ago are long lived by most definitions. If you see dozens of stale branches, the team is not integrating frequently.

Now look at the graph shape. In a tool like, or in your host's network graph, the visual shape is diagnostic.

A TBD graph is nearly linear. There is one trunk with a continuous stream of commits. Short lived branches, if they existed, have already merged and their branch labels are gone. The graph looks like a river with very small eddies that quickly rejoin.

A GitHub Flow graph has more branching structure, you can see diverging lines that converge back at PR merge points, but the branch lifetimes are short. The branches are plentiful but each one is compact. The "Y" shapes are narrow. After merge, branches are deleted and the merged commits appear on main.

A Git Flow graph has a distinctive double rail appearance when develop and main diverge over long periods. You will see a long develop rail running parallel to main, with feature branches sprouting off develop and merging back in, plus periodic merge commits where develop collapses into main for a release. If hotfixes are present, you will see a branch forking off main and merging back to both main and develop.

Same underlying commits, three very different silhouettes, the shape alone tells you which model is really running.

If the graph looks like a tangled web, many long lived branches, messy criss cross merges, branches diverging for months, the team has no coherent model. This is the "accidental model" and it is the most common finding in practice.

After reading the graph, the question is not "which model are we using?" but "which model should we be using, given our actual constraints?" and then "what is the gap?"

The workflow (copy this).

Use this sequence whenever you need to diagnose a repo's branching model and assess its fit.

Step 1: Inventory remote branches and their ages.

The ensures you are not seeing branches that were deleted on remote but cached locally. The sort by committer date puts the most recently active branches first. Note: how many are older than one week? Two weeks? A month?

Step 2: Count branches and spot permanent ones.

Look for branches named develop, staging, or named environment branches (qa, uat, prod). Their presence signals which model family the repo belongs to. A repo with a develop branch is operating some variant of Git Flow. A repo with only main and a scattered set of feature branches is operating some variant of GitHub Flow or TBD.

Step 3: Read the graph shape.

Observe: is the graph nearly linear (TBD tendency), Y shaped with short branches (GitHub Flow tendency), or double railed with long parallel tracks (Git Flow tendency)?

Step 4: Check integration frequency.

A rough count of merge commits in the past 30 days gives you an integration frequency signal. A TBD team touching trunk dozens of times per day will show very differently from a Git Flow team merging a feature branch every few days.

Step 5: Check trunk health (if CI data is accessible).

If your CI system exposes a badge or API, look at the history of trunk builds. A trunk that goes red for hours at a time is a signal that the team is either not running TBD (despite claiming to) or is running TBD without adequate CI investment.

Step 6: Match what you see against the three models.

Write down: what model does the graph and branch list suggest? What model does the team say they are using? Is there a gap?

Step 7: Assess fit against real constraints.

Answer five questions: How often do you deploy? How fast is CI? How long do PRs sit open? Do you maintain multiple live versions? How much do semantic conflicts cost when they appear? The answers will tell you whether the current model (actual or aspirational) fits.

Produce the artifact.

Produce two things: the comparison table and a short written diagnosis.

Part A, Model comparison table (one page).

Part B, Repo diagnosis writeup (template).

Fill this in for the repo you are examining. Use a real repo if you have access to one; use the linux kernel, React, or any large open source project as a seeded subject if not.

Pitfalls.

Pitfall 1: Cargo culting Git Flow onto a continuously deployed web app.
The tell: the team has a develop branch and periodic merge events, but they deploy after every merge to develop or directly from feature branches. The release branch exists but is always "just main, basically." Engineers complain about merge conflicts being expensive and frequent.
Fix: recognize that Git Flow's overhead, the develop rail, release branches, the double merge back ceremony, exists to protect a stabilization window. If you have no stabilization window (because you deploy continuously), the overhead is pure cost. Move to GitHub Flow: delete develop, treat main as the integration branch, and deploy from main. The migration is a one time conversation, not a long project.

Pitfall 2: Running "trunk based" with weak CI and a perpetually broken trunk.
The tell: the team calls their main branch "trunk" and discourages long lived feature branches, but the build is red multiple times per week for hours at a time. Engineers have an informal rule: "check if trunk is green before you push." Velocity suffers whenever trunk is broken because nobody can confidently merge.
Fix: TBD is only as good as its CI gate. Before adopting the model, invest in test coverage and build speed. A broken trunk is not a TBD problem to manage, it is a signal that the prerequisites for TBD are not yet in place. Consider GitHub Flow as an intermediate step: branch level CI gives you a review gate that protects main even before your test suite is fully trustworthy.

Pitfall 3: Long lived release branches that drift from main.
The tell: a branch was cut six weeks ago for a QA window that keeps extending. Meanwhile, main has accumulated several weeks of commits. When the release finally ships, merging release back into main produces a large, difficult conflict. The team dreads this merge event.
Fix: release branch lifetime should be measured in days, not weeks. If a release branch is staying open for more than a week, something is wrong with the process, QA is underpowered, the release scope keeps growing, or the stabilization criteria are unclear. Address those root causes rather than tolerating long lived release branches as normal.

Pitfall 4: Having no model and pretending it's a model.
The tell: when asked "what branching strategy do you use?" the team says "we're pretty flexible" or "it depends on the change." Branches have no consistent naming conventions. Some features were done directly on main. Some have open pull requests that are weeks old. The graph looks tangled. Engineers from different parts of the team have different mental models of how work flows.
Fix: name the reality. An explicit conversation that produces even a rough shared model, even something as simple as "short branches, PRs to main, delete after merge", is vastly better than every engineer operating from their own private mental model. Explicit shared conventions reduce the cognitive load of collaboration more than almost any tooling change.

Pitfall 5: Equating "we use GitHub" with "we use GitHub Flow."
The tell: the team hosts on GitHub (or GitLab, or Bitbucket) and opens pull requests, so they assume they are doing GitHub Flow. But they have a develop branch, long lived feature branches, and irregular deployments. The hosting platform and the branching model are orthogonal concepts.
Fix: recognize that "GitHub Flow" is a specific named model (main + short branches + continuous deploy), not a generic term for "using GitHub." You can run Git Flow, GitHub Flow, TBD, or any other model on any hosting platform. Clarify the distinction explicitly with your team. The model is the policy, not the tool.

Pitfall 6: Mixing models incoherently across teams.
The tell: the frontend team is doing something close to TBD with daily integration. The backend team is running Git Flow with two week feature branches. They share an API contract, and when the frontend merges against an API that the backend changed in an unreleased feature branch three days ago, things break in confusing ways. Each team blames the other's model.
Fix: shared interfaces and contracts need shared integration points. If two teams share a boundary, their integration models need to be compatible. This usually means the team with higher ceremony needs to increase integration frequency at the boundary, or the two teams need an explicit contract versioning strategy (an API version, a shared interface repository, or something equivalent). The mismatch itself is the signal that a cross team conversation is overdue.

Terms used.
Branching model, A named convention defining which branches exist, how long they live, when they are created, and how they are merged. Examples: Git Flow, GitHub Flow, trunk based development.
Git Flow, A branching model by Vincent Driessen featuring permanent main and develop branches, with feature branches off develop, release branches for stabilization, and hotfix branches off main. Optimized for versioned software with a defined release cadence.
Develop branch, In Git Flow, the long lived integration branch representing the "next release" under construction. Feature branches merge back here; release branches fork from here.
Release branch, In Git Flow, a branch forked from develop to freeze scope and perform QA before a release. Bug fixes land here and merge back to both main and develop. Should be short lived (days, not weeks).
Hotfix branch, In Git Flow, a branch forked directly from main to fix a production bug immediately. Merges back to both main and develop.
GitHub Flow, A simplified branching model with a single long lived branch (main) and short lived feature branches that merge to main via pull request. Main is always deployable. Optimized for continuously deployed web applications.
GitLab Flow, A variant of GitHub Flow that adds environment branches (staging, production) or release branches to handle deployment pipeline stages. A pragmatic middle ground between GitHub Flow and Git Flow.
Trunk, In trunk based development, the single shared branch (usually named main or master or trunk) into which all developers integrate. There is one trunk and it is always in a shippable state.
Trunk based development, A branching model where all developers integrate into trunk at least daily, often multiple times per day. Feature branches, when used, are extremely short lived (hours). Requires fast, reliable CI and often feature flags for in progress work.
Branch lifetime, The duration from when a branch is created off its base to when it is merged back in. The single most important variable in branching model choice; longer lifetime means more divergence and higher merge risk.
Integration frequency, How often a branch's work is merged into the shared integration branch. High integration frequency (multiple times per day) is associated with lower merge risk and faster feedback.
Release cadence, How often a product ships to users. A key constraint in choosing a branching model: versioned, infrequent releases suit Git Flow; continuous deployment suits GitHub Flow or TBD.
Continuous integration, The practice of integrating code into a shared branch frequently and verifying each integration with an automated build and test suite. A prerequisite for trunk based development; a strong enabler for any model.
Short lived branch, A branch that exists for hours or a few days before merging. The defining characteristic of GitHub Flow feature branches and TBD branches.
Releasable trunk, A trunk (main branch) that is always in a state ready to ship to production. Maintained through CI gates, code review, and feature flags for in progress work.
Merge policy, The team convention governing how branches are merged: squash, rebase and merge, or merge commit. Interacts with branching model choice, TBD with squash merges produces a clean linear main; Git Flow with merge commits preserves full branch topology.

Going deeper.

Read:
Vincent Driessen's original "A Successful Git Branching Model" post (2010) is widely available and worth reading in its original context. Note particularly his own 2020 footnote, added to the post years later, where he observes that the model was designed for versioned software and that continuous delivery web apps may not need it. That note is the whole lesson in miniature.
The trunkbaseddevelopment.com site is the canonical reference for TBD practices. It covers branch by abstraction, feature flags, and the CI requirements in depth. Read the "5 minute overview" section and the "Short Lived Feature Branches" section specifically.

Practice:
Pick three open source projects of different types, a popular library, a web application, and a CLI tool. For each, look at the branch list and network graph on GitHub (or equivalent). Write a one paragraph diagnosis for each: what model are they running, what's the evidence, does it fit their release pattern?
If you have access to a work repository, run the workflow steps in "The workflow (copy this)" against it. Fill in the diagnosis template honestly. Share it with a teammate and see if they agree.

Classify by graph shape:
Find a repo with a visible Git Flow double rail graph (many library projects show this pattern). Screenshot or sketch the shape. Then find a TBD leaning repo (React, for instance, has historically integrated frequently). Compare the two graphs side by side. The visual difference is immediately apparent once you know what to look for.

Bridge to Rung 7:
This lesson located trunk based development at the short lifetime extreme of the branching model spectrum and noted that it requires fast, reliable CI and feature flags for in progress work. Rung 7 goes inside TBD and asks: what does "always releasable trunk" actually require in daily practice? The answer involves small batch discipline, branch by abstraction for large changes that cannot fit in a single short branch, and the specific ways a CI gate has to be designed to be trustworthy enough to be load bearing. If you found TBD appealing but abstract in this lesson, Rung 7 is where it becomes concrete and operational.


Part 11. Trunk Based Development In Practice.

Trunk Based Development in Practice: Small Batches and Continuous Integration.
The merge debt compounds invisibly: every day a branch lives apart from trunk, it accrues interest, and unlike credit card debt, you don't see the bill until the moment you try to pay it all at once.

Tier: Advanced Lesson handle: An incremental landing plan for a substantial feature, decomposed into daily or smaller trunk increments, each keeping the build green and the trunk releasable, with explicit annotations for where branch by abstraction applies and where a feature flag is needed.

Intuition.

Picture two approaches to paying off a credit card.

In the first approach, you make one payment a month, you spend freely all month, then sit down on the 30th and write one large check. Some months you have plenty of cash and it's fine. Other months something unexpected happened and the balance has ballooned, and you're scrambling to cover it. Occasionally you miss the due date entirely and the interest penalty is brutal. This is the long lived branch model: you work freely for weeks, then on merge day you sit down and pay all the accumulated divergence debt at once.

In the second approach, you pay a small amount every single day. Most days the payment is trivial, three dollars, seven dollars. The balance never compounds because you never let it grow. You always know roughly where you stand. There are no surprise bills. This is trunk based development: you integrate so frequently, daily or more, that divergence never has time to accumulate into something painful.

The analogy holds in a less obvious way, too. With daily payments you build a habit of discipline. You naturally spend a little more carefully because you're settling the account that same evening. Developers who integrate daily naturally scope their changes more carefully because they know each change has to land cleanly tonight. The practice shapes the work.

That shaping is the real payoff. Trunk based development is not just a branching rule. It is a forcing function that drives smaller, cleaner, better understood changes, which are independently valuable regardless of the branching policy.

But the analogy also reveals the hard part. Some purchases are unavoidable and large. You can't always pay the rent in daily installments. In software, some features are genuinely substantial: replacing a core subsystem, adding a new authentication provider, overhauling a data model. You cannot finish those in a day. So the central skill of trunk based development, the one this lesson teaches, is learning how to decompose large work into a sequence of small, independently safe landings, each of which keeps the trunk green and releasable, even while the feature as a whole is incomplete.

What's actually happening.

The three commitments.

Trunk based development rests on three mutually reinforcing commitments. Violate any one of them and the system degrades toward the long lived branch problems it was designed to avoid.

Commitment one: small changes. Each unit of work that lands on trunk is small enough that a reviewer can hold it in their head, an automated suite can verify it quickly, and a rollback is cheap if needed. "Small" is not a line count, a ten line migration can be large, a hundred line refactor can be small. Smallness is about conceptual scope and risk surface. A change is small if it does one thing, if the diff tells a coherent story, and if it leaves the system in a valid state when it lands.

Commitment two: constant integration. Every developer integrates their work to trunk at least once per day, ideally more. This is not a soft suggestion. It is the mechanism by which the divergence math from rung 4 is kept favorable. When you integrate once a day, your branch is at most a few hours old when it merges. The set of changes trunk has accumulated since you branched is small. The probability of a conflict is low. The conflict, if it exists, is small. You resolve it immediately, while the context is fresh, rather than two weeks later when you've forgotten what you were even doing.

Commitment three: always releasable trunk. At any point in time, the code on trunk could be deployed to production. Not "probably could", definitively could. Trunk is not a staging area for incomplete features; it is a perpetually shippable artifact. This commitment is what makes continuous deployment possible, what allows a hotfix to ship in minutes rather than waiting for the next scheduled release, and what forces incomplete work to be hidden rather than left half assembled in user visible paths.

These three commitments are not independent. Small changes make constant integration feasible because there is always something small enough to finish in a day. Constant integration keeps trunks releasable because no single day's changes are large enough to destabilize it. Always releasable trunk makes it safe to integrate constantly because landing on trunk is a low stakes event.

The mechanism: divergence math.

Rung 4 established that merge pain scales with divergence. Divergence is a function of two variables: the rate of change on the target branch, and the time since you branched from it. Trunk based development attacks the time variable directly. When a branch lives for less than a day, divergence is bounded by however much trunk moved in those hours, typically a modest number of commits, rarely touching the same files.

This matters more than it might seem. Merge conflicts are not uniformly distributed. They cluster around high traffic files, the ones everyone touches. In a long lived branch environment, those files are almost guaranteed to conflict after two weeks. In trunk based development, the window is so short that most days those files haven't moved at all since you branched. The rare days they have, the conflict is a handful of lines rather than a wall.

There is a subtler benefit. The real risk in merging is not textual conflict, it's semantic conflict. Rung 5 covered this: code that merges cleanly but breaks behavior. Semantic conflicts are hard to detect even with good tests, and they compound when multiple long lived branches are merged in sequence. Trunk based development shrinks the semantic surface the same way it shrinks the textual surface. When you're integrating daily, the behavioral assumptions baked into your changes are hours old, not weeks old. The semantic gap between your model and trunk's model is small.

The colloquial name for what trunk based development prevents is "merge hell", the state where two branches have diverged so far that merging them is an open ended engineering project. Merge hell cannot form in a properly run trunk based system because the conditions that create it (time + divergence) are structurally prevented.

Divergence compounds when it's paid off once at the end; it never accumulates when it's paid off daily.

CI as the non negotiable enabler.

None of the three commitments is enforceable without a fast, trusted continuous integration system. This is the most underappreciated prerequisite for trunk based development, and it is the most common reason trunk based attempts fail in practice.

Here is what CI does in a trunk based system: it takes the risk that in a traditional model was concentrated in rare, large, manual merge events and spreads it across constant, tiny, automated checks. Every commit to trunk triggers a build. If the build fails, the team stops and fixes it before anything else. Trunk is only green when every commit passes. The green build is not a milestone, it is the normal, continuous state.

For this to work, the CI pipeline must meet two requirements that are easy to state and hard to achieve.

First, it must be fast. If your pipeline takes forty five minutes, developers will not wait for it before pushing their next change. They'll queue up work, batch it, and you've effectively re created the long lived branch problem in a different form. The target is a pipeline short enough that a developer can push, watch the result, and respond within the time they'd naturally spend on something else, roughly ten to fifteen minutes for the core suite. Achieving this often requires significant investment: parallelization, test sharding, smart change detection, fast failing on the most likely failure modes.

Second, it must be trusted. A flaky test suite, one that fails intermittently for reasons unrelated to the code change, destroys the entire system. When tests fail randomly, developers learn to re run rather than investigate. They start merging despite red signals. Trunk green stops meaning anything. The green build is only a meaningful signal if a red build reliably indicates a real problem. Maintaining that reliability requires treating flaky tests as production incidents: fix them or delete them immediately.

When CI is fast and trusted, the risk profile of trunk based development is excellent. Each individual integration event is tiny, automated, and fast to catch. When something breaks, it broke within the last commit, which was small, and the author is still at their desk. Compare this to discovering a regression during a quarterly release from a three week old branch: the author has long since moved on, the diff is enormous, and the cause is buried somewhere in thousands of lines.

The hard problem: landing large work.

The three commitments work cleanly for small features. The challenge is large work: a feature that genuinely takes weeks to build. This is where trunk based development is most often misapplied or abandoned.

The naive failure mode is to declare "we do trunk based development" while running a two week branch for the large feature. This is not trunk based development. It is long lived branching with a different name. The divergence accumulates the same way. The merge day is the same size. Nothing has changed except the terminology.

The correct answer is that large work must be decomposed. Not decomposed as an afterthought, decomposed as a prerequisite to starting. Before writing code, you answer: what sequence of individually safe steps gets me from the current state to the finished feature, each step landing on trunk without breaking anything? The incremental landing plan is the artifact this lesson asks you to produce.

Two techniques carry most of the weight here.

Branch by abstraction.

Branch by abstraction is the technique for replacing one implementation with another on a running, always releasable system. It applies whenever you have existing code doing something (the old implementation) and you want to replace it with new code doing the same thing differently, and you cannot do it in one commit.

The pattern has four moves, each landing independently on trunk:

Move one: introduce a seam. Wrap the existing implementation behind an interface, abstract class, or indirection layer. The indirection does nothing yet, it just delegates to the old code. Trunk is green. Nothing has changed from the user's perspective.

Move two: build the new implementation behind the seam. Write the new code, but don't route anything to it yet. You can land this incrementally over multiple commits. Each commit adds a piece of the new implementation. Trunk stays green because the new code isn't called anywhere in the live path. The old code keeps running. This is dark code, it exists in the codebase but has no live effect.

Move three: switch. Route one or more callers to the new implementation. This is the keystone commit, the moment the new path goes live. In a well prepared branch by abstraction, this commit should be small: it's just a routing change. The risk is contained because the seam exists, the new implementation has been in the codebase and tested for days, and rolling back is as simple as switching the routing back.

Move four: remove the old implementation. Once you're confident the new path is correct, delete the old code and the indirection layer. Trunk is now fully migrated.

The power of branch by abstraction is that it turns a high risk big bang replacement into a sequence of low risk incremental landings. Each move is individually small and leaves trunk in a valid state. The migration lives on trunk the whole time, there is no long lived branch accumulating divergence.

The seam lets the caller's route be switched with a one line change, so the risky moment is small even though the migration behind it isn't.

A concrete example helps. Suppose you're replacing a synchronous in process job processing system with an asynchronous queue. Move one: extract a JobDispatcher interface that wraps the current synchronous dispatch call. Move two: write the queue backed implementation of JobDispatcher, this can take several days of commits, none of which affect live behavior. Move three: swap the concrete implementation to the queue backed one (possibly behind a feature flag for safety, but potentially directly if the new implementation is well tested). Move four: delete the synchronous implementation and the indirection interface.

Each of these four moves lands on trunk. None of them individually makes trunk un releasable. The total migration, which might have warranted a two week branch in a traditional model, is now a series of daily commits spanning the same two weeks, but trunk never breaks, any increment is independently rollbackable, and the team can ship other work in parallel without waiting for your branch to land.

Splitting into independently safe increments.

Branch by abstraction handles the structural replacement pattern. The more general skill is learning to decompose any large feature into a sequence of independently safe increments.

An increment is independently safe when: it leaves all existing tests passing, it does not expose any incomplete user visible behavior without hiding it behind a flag or dead code path, and it makes forward progress toward the finished feature. Every increment must satisfy all three conditions.

This decomposition is genuinely difficult. It requires thinking about the feature differently than you would if you were just going to branch for two weeks. You have to understand the dependency order of the work, which pieces must exist before other pieces can land. You have to identify the points where incomplete work would be user visible, and plan flags or seams to hide them. You have to distinguish preparatory work (adding data model fields, writing tests, extracting interfaces) from the behavioral changes that expose the feature.

A useful mental model: think of your incremental plan as having three categories of commit.

Preparatory commits change the shape of the code without changing its behavior. They add the seam, add the schema migration, add the helper functions, add the test fixtures. These land early and are the lowest risk. They also make subsequent increments easier because the groundwork is laid.

Implementation commits build the new behavior, but behind the seam, untriggered in the live path. These are dark code. They can be substantial, and they can land over multiple days. Because they're unreachable in production, they don't affect releasability.

Activation commits are the keystone commits that route real traffic or real users to the new code path. These are the highest risk individual commits, not because they're large (they shouldn't be, if preparation was thorough), but because they change live behavior. This is often where a feature flag lives: the activation is gated by a flag, so you can enable it for internal users first, watch for problems, and expand incrementally.

Keeping incomplete work invisible, not unmerged.

This is the philosophical center of trunk based development, and the thing that most surprises developers coming from a long lived branch background.

In the long lived branch model, incomplete work stays invisible by staying off trunk. You don't merge until it's done. Trunk never sees half finished work.

In trunk based development, incomplete work stays invisible by being unreachable in the live path, even though it lives on trunk. The code is there. It's even being integrated continuously. But it doesn't affect any user because it's either dark code with no callers, or behind a flag that's off in production.

This distinction matters because keeping work off trunk until it's done is what creates divergence. Keeping work on trunk but invisible is what eliminates divergence while still shipping safely.

Dark code, code that exists on trunk but is unreachable in production, carries some risk. If a developer accidentally adds a call to a half finished function, things break. The mitigation is tests: the dark code should have its own tests that run in CI, so any accidental wiring is caught immediately. And the flag approach, rung 8's subject, is more explicit: the code is reachable but only when a flag is enabled, and you don't enable it in production until you're ready.

The term "keystone commit" is useful here. In architecture, the keystone is the last stone placed in an arch, the one that locks all the others into place and makes the structure self supporting. In an incremental landing plan, the keystone commit is the one that makes the feature live: the routing switch, the flag enable, the final activation. Everything before it is preparatory. Everything after it is cleanup.

Nothing here needs a branch to hide in, invisibility comes from the state the code is in, not from where it lives.

Short lived branches as a light variant.

Pure trunk based development means committing directly to trunk. Many teams operate a light variant: short lived branches that live less than a day, created for the sole purpose of running CI before landing, and merged (often via a fast forward or squash) before end of day.

This variant satisfies the divergence constraint, a branch that lives four hours and is merged before the end of the working day accumulates almost no divergence. It adds the benefit of a pre merge CI check on an isolated branch, and it allows for a lightweight PR based code review even within a trunk based discipline.

The risk is definitional drift. "Short lived branch" must mean what it says. Teams that allow short lived branches often find the definition softens over time: "well, this one needs a bit more work, I'll merge it tomorrow." Then the day after. Short lived branches become long lived branches. The enforcement mechanism is social and tooling based: teams that use short lived branches often set hard automation that flags or blocks branches older than 24 hours.

Whether the team commits straight to trunk or uses sub day branches is largely a matter of team culture and comfort. The integration frequency constraint, daily or more, applies either way.

The workflow (copy this).

Use this sequence every time you start work on a feature substantial enough that you can't finish it in one sitting.

Step 1, Decompose before you code. Before writing a single line, produce the incremental landing plan (the artifact below). List every increment. For each increment, identify: what it lands, how it keeps trunk green, and whether any user visible behavior is exposed (if yes, how is it hidden). If you cannot write this plan without hand waving, the decomposition is not complete. Keep decomposing.

Step 2, Identify seam opportunities. Find the places where branch by abstraction applies: anywhere you're replacing an existing implementation, swapping a dependency, or routing callers to new code. Mark those in your plan as four move sequences: introduce seam / build new behind seam / switch / remove old.

Step 3, Identify activation points. Find the commits where incomplete work would become user visible without hiding. Those are your activation points. Decide whether each one is safe to land directly (because nothing user facing changes) or needs a flag. Mark them in your plan.

Step 4, Execute one increment per session. Sit down with the goal of landing exactly one increment, one coherent, independently safe chunk of work. Write the code. Write or update the tests. Verify locally that nothing breaks. Push.

Step 5, Integrate before leaving. Before you stop working for the day, before you go to lunch, before you close the laptop, your work is on trunk. Not "mostly done and I'll finish tomorrow morning." On trunk, green, releasable. If you cannot finish the current increment today, scope it down until you can. If you truly cannot scope it down, the decomposition in step 1 was wrong, revisit it.

Step 6, Watch CI. After pushing, watch the pipeline. If it goes red, stop everything and fix it immediately. A red trunk is a team emergency, not a personal annoyance. The five minutes you spend fixing it now saves everyone else the overhead of working around a broken build.

Step 7, Pull before every session. Every time you sit down to work, pull trunk first. You want the smallest possible gap between your branch point and your current work.

Step 8, Never let a branch outlive a day. If you are using short lived branches, they must merge today. If a branch is going to slip past end of day, it is not a short lived branch, it is a long lived branch with aspirations. Merge what you have (even if it's just preparatory work) and replan.

Produce the artifact.

The output of this lesson is an incremental landing plan for a substantial feature. Below is the template. Fill it in for a real feature you are currently working on or a representative hypothetical. The example in the template is a payment method overhaul (replacing a direct Stripe integration with an abstracted payment provider layer), but substitute whatever makes the work concrete for you.

When you have filled this in for a real feature, read it aloud to yourself. If any increment leaves trunk in a state you would not be comfortable deploying to production, the plan is not done. Identify the problem and add the preparatory work to fix it.

Pitfalls.

Pitfall 1: "Trunk based" with a slow or flaky CI pipeline nobody trusts.

The tell: the team claims trunk based development but CI takes 40+ minutes, or the build fails regularly on tests unrelated to the change, and people have learned to merge despite red signals.

Fix: Trunk based development without fast, trusted CI is not trunk based development, it is a fast accumulation of undetected regressions. Fix the CI first. Parallelize the suite. Delete or fix flaky tests; treat them as production incidents. If you cannot fix CI right now, be honest: you are operating a long lived branch model, and the first priority is CI improvement before changing the branching policy.

Pitfall 2: Landing a half finished feature unflagged and breaking users.

The tell: a developer lands a partial implementation of a user visible feature because "it's mostly done" and "I'll finish it tomorrow." Users see a broken UI element, a non functional form, or an error from an unimplemented handler.

Fix: Incomplete user visible behavior must be hidden before it lands on trunk. Either the code path is unreachable (no caller routes to it), or it is behind a flag that is off in production. "Mostly done" is not a sufficient condition for landing. The question is not "is this mostly done?" but "can trunk be deployed to production right now?" If yes, land it. If no, do not land it.

Pitfall 3: Increments that individually land but leave trunk un releasable in aggregate.

The tell: each commit technically passes CI, but the combined effect of the last three commits has left trunk in a state where a feature is half assembled, or a database migration has run but the code that depends on it hasn't landed yet, or an interface exists but no implementation does.

Fix: The unit of releasability is not the individual commit in isolation, it is trunk at the tip of every commit. After each commit, ask: if we deployed this exact SHA right now, would it work? This catches migration/code ordering issues (always deploy code that handles both old and new schema before running the migration) and interface/implementation mismatches (never introduce a call to something that doesn't exist yet).

Pitfall 4: Treating short lived branches as long lived by sneaking past "daily."

The tell: A branch named was created on Monday. It is now Thursday. There are open comments in the PR saying "I'll address these tomorrow." The author's plan is to merge it "by end of week."

Fix: Short lived branches must merge today. If the branch is not ready to merge today, it has already failed the short lived constraint. The response is not to wait until it's ready, it's to land what is ready (even if it's purely preparatory), delete the branch, and replan the remaining work as new increments. Automating this with a hard branch age limit (alerting or blocking on branches older than 24 hours) turns a social norm into an enforced policy.

Pitfall 5: Big bang replacement instead of branch by abstraction.

The tell: a developer wants to replace subsystem A with subsystem B. They spend two weeks on a branch building B. On merge day, they delete all of A and replace it with B in a single enormous diff. Code review takes a day. Conflicts are extensive. Something in the old system's behavior is missing in the new one, discovered only in production.

Fix: Any replacement that takes more than a day should use branch by abstraction. The seam makes the migration incremental, each step reversible, and the final switch small and well tested. The additional setup cost of introducing the seam (usually a few hours) is paid back many times over in reduced merge risk, faster code review, and ability to keep shipping other work in parallel.

Pitfall 6: No automated tests, so "trunk green" is a lie.

The tell: CI passes because it builds successfully, but there are no meaningful test assertions. Every commit is "green" regardless of whether the behavior is correct. Regressions accumulate silently.

Fix: A green build only means something when the test suite actually asserts meaningful behavior. Trunk based development raises the stakes on test quality because green is used as a proxy for releasable. If your tests don't catch regressions, "always releasable trunk" is an aspiration, not a reality. This doesn't mean 100% coverage, it means the behaviors you care about most have tests that fail when those behaviors break.

Terms used.
Trunk based development, A branching discipline in which developers integrate to the main branch (trunk) at least once per day, trunk is always releasable, and long lived feature branches are avoided entirely.
Trunk, The main integration branch, known variously as main, master, or trunk. In trunk based development, this is the single source of truth for the releasable state of the software.
Small batch, A unit of work small enough to be completed, reviewed, and integrated within a single day, ideally shorter. Smallness is about conceptual scope and risk surface, not just line count.
Continuous integration, The practice of integrating every developer's work to a shared branch frequently (at minimum daily), with automated build and test verification on each integration. Note: CI in this lesson refers to the practice, not merely the tooling.
Releasable trunk, The property that the current tip of trunk could be deployed to production at any moment. Not "probably could", definitively could, as verified by passing CI.
Green build, The state where all automated checks (compile, lint, tests) pass on a given commit. In trunk based development, trunk is expected to be in this state continuously.
Branch by abstraction, A technique for replacing one implementation with another on a live, always releasable codebase. The four moves: introduce a seam (interface/indirection), build the new implementation behind the seam (dark code), switch callers to the new implementation (keystone commit), remove the old implementation.
Short lived branch, A branch that is created for a single increment of work and merged to trunk within the same working day, typically within a few hours. Distinguished from a long lived branch by the hard constraint on lifetime, not by intention.
Integration frequency, How often a developer's local work is merged into the shared branch. In trunk based development, the minimum is once per day; the goal is continuous.
Dark code, Code that exists in the codebase and is deployed to production but is unreachable in the live execution path. Not triggered by any real user action. Used in branch by abstraction to build new implementations on trunk before activating them, and more formally managed with feature flags (rung 8).
Keystone commit, The commit in an incremental landing plan that activates previously dark code, making a new behavior live for real users. Analogous to the architectural keystone that locks an arch: everything prior is preparatory, this commit makes the feature load bearing.
CI gate, An automated check (build, test suite, lint) that runs on every commit or pull request and blocks merging if it fails. In trunk based development, the CI gate's pass/fail is the definition of whether trunk is green.
Divergence, The measure of how far a branch has moved away from trunk since branching. Quantified by the number of commits or file changes on each side that the other side doesn't have. Merge pain scales with divergence.

Going deeper.

Read:
Continuous Delivery by Jez Humble and David Farley, the foundational text on always releasable software, with extended treatment of deployment pipelines and the relationship between integration frequency and delivery risk.
Accelerate by Nicole Forsgren, Jez Humble, and Gene Kim, DORA research quantifying the relationship between trunk based development, integration frequency, and elite software delivery performance. The data behind the practice.
The trunkbaseddevelopment.com site (by Paul Hammant) is a dense, free reference on the practice with detailed treatment of branch by abstraction and the short lived branch variant.

Practice:
Take a non trivial module in your codebase that you've been meaning to rewrite or replace. Write an incremental landing plan using the artifact template in this lesson. Don't execute it yet, just write the plan. Notice where the hard decomposition problems are. That difficulty is the practice.
Find one place in your codebase where you could apply branch by abstraction to a small swap (a logger, a caching layer, a serialization dependency). Execute all four moves over a week of commits, each landing on trunk. This builds the muscle memory before you need it on a larger migration.
If your team's CI pipeline is over fifteen minutes, profile it. Find the three slowest test stages. Investigate whether they can be parallelized, cached, or split into required vs optional checks.

Bridge to rung 8:
This lesson introduced dark code and mentioned feature flags in passing. The incremental landing plan template above shows a flag gating the keystone commit, but treating flags as one line notes in a landing plan understates both their power and their cost. Rung 8 is entirely about feature flags: how they decouple the act of deploying code from the act of releasing a feature to users, the different flag types (release toggles, ops toggles, experiment toggles, permissioning toggles), and the carrying cost of flag inventory, because flags are not free, they accumulate as debt, and a codebase with fifty unretired flags from three years ago has a serious maintenance problem. The technique that makes trunk based development viable for genuinely large, long running features is the feature flag, and rung 8 teaches you to use it deliberately rather than reactively.


Part 12. Feature Flags Decoupling Deploy From Release.

L08, Feature Flags: Decoupling Deploy From Release.
The dimmer switch principle: deploying code and releasing a feature are not the same event, flags let you do the first long before the second, and reverse the second instantly without touching the first.

Tier: Advanced Lesson handle: A complete flagged rollout design for a risky change, category, lifespan, kill switch plan, and cleanup ticket, as the explicit alternative to a long lived branch.

Intuition.

Picture a dimmer switch wired into the ceiling light of a room that is still under construction. The electrician runs the wire, mounts the fixture, and installs the dimmer plate while the room is full of sawdust and scaffolding. The light is physically connected to the circuit, the wiring is done, deployed, present in the wall, but the switch sits at zero. The room is dark. Workers move in and out. Nobody outside the building knows the light exists.

Then, when the room is ready, someone turns the dimmer up from zero to ten percent. A few people walk in to verify it actually works. They nod. The dial goes to fifty. Complaints? Dim back immediately, no rewiring, no calling the electrician, just a hand on the switch. Everything fine? All the way up. The whole building is lit.

Later, and this is the part teams forget, you come back, pull the dimmer switch out of the wall, and wire the circuit directly. The switch was a temporary construction tool, not a permanent part of the building.

Feature flags work exactly this way. The code is the wiring. The flag is the dimmer. Deploying is running the wire. Releasing is turning the dial. The kill switch is the instant dim back. And flag removal is pulling the temporary switch out of the wall when construction is permanently done.

The reason this matters in a trunk based team is that every alternative to flags is a long lived branch. Long lived branches accumulate integration debt every hour they live, require a single scary merge at the end, and give you zero ability to dim back without reverting an entire merged history. Flags move that risk earlier, into small, reviewable commits on trunk, and they give you a runtime dial instead of a git revert scramble at 2 AM.

What's actually happening.

The coupling flags break.

Most teams treat "deploy" and "release" as synonyms because, for most of their history, they were. You finished the feature, merged it, deployed, and users saw it. The gap between finishing and exposing was measured in minutes.

Trunk based development breaks this assumption in a useful direction. The goal is to merge to trunk continuously, sometimes daily, sometimes multiple times a day per developer, which means you are merging things that are not finished. A feature that takes three weeks of work cannot wait three weeks to merge; that would be a three week branch, and three week branches are exactly the problem trunk based development was invented to solve.

So you need a way to merge code that is present in production but invisible. That is the core job of a feature flag: it introduces a gap between the two events. Deploy means "this code is running in production." Release means "users can see and interact with this feature." Flags make these independent axes. You can deploy without releasing. You can release to a subset before releasing to everyone. You can release and un release without a new deploy.

This is not a minor convenience. It is a structural change to how risk is managed.

A flag is a runtime conditional controlled from outside the code.

At its simplest, a feature flag is an if statement. Something like: if this flag is on, run the new code path; otherwise run the old code path. The critical word is "runtime." The condition is not evaluated at compile time or merge time or deploy time. It is evaluated when a request comes in, when a function is called, when a page renders.

What makes it powerful is that the value of the condition, on or off, percentage, user segment, is controlled from outside the code itself. The code ships with the flag check baked in. The value of the flag lives somewhere else: a config file, an environment variable, a dedicated flag management service, a database row. Changing the flag value does not require a code change, a PR, a deploy, or a restart. You flip a switch in a dashboard or push a config change, and the behavior changes in production within seconds.

This is why the kill switch works. There is no code to revert. There is no deploy to roll back. You change a value in a config store, and requests that were hitting the new code path start hitting the old one.

Dark launch, merged but off, present but invisible.

When you first merge a flagged change to trunk, the flag starts at off everywhere. The code is physically present in every running instance of the application. If you deployed and opened the flag dashboard, you could flip it on right now. But nothing in the user facing product has changed. Users see exactly what they saw before the deploy.

This state has a name: dark launch, or shipping dark. The feature is dark, it is there, it is wired, but no light is coming out. You are running a dimmer at zero.

Dark launch is a legitimate and useful state to sit in for a while. It gives you confidence that the deployment itself did not break anything. The new code paths are dormant but present, and if your flag logic has a bug that prevents the flag from being read at all, you will see it immediately without user impact. You can also use dark launch for read only "shadow" testing, running both paths and comparing outputs without showing users the new one, though that is an advanced technique that requires care.

Progressive rollout, internal to percentage to full, all without redeploy.

Once you are ready to actually start releasing, you do not flip from zero to one hundred. You ramp.

The first gate is usually internal users, your own company's employees, or a set of test accounts. You flip the flag on for them specifically. They use the feature in real production conditions, against real data, with real load. This is not a staging environment. This is the production system with the feature visible only to a controlled audience.

Internal users tend to be forgiving, tend to report bugs, and tend to be sophisticated enough to describe what they see. They catch the embarrassing things: the button that goes nowhere, the error message that exposes a stack trace, the UI that looks fine in Chrome but breaks in Firefox. They catch them before customers do.

When internal users are happy, you open the flag to a small percentage of real users, one percent, five percent, whatever feels proportionate to the risk. This is a canary release. The canary users get the new experience. You watch your metrics: error rates, latency, business conversions, support tickets. If the metrics stay healthy, you ramp. If something spikes, you dim back to zero. No deploy. No revert. Just a number change in your flag configuration.

The ramp schedule is not fixed. You make a judgment call based on what you see. Risky database migrations might ramp slowly over several days. A pure UI change might go from zero to one hundred in an afternoon. The flag gives you the control; you supply the judgment.

When you have seen enough to be confident, you flip to one hundred percent. The feature is now fully released.

Kill switch, instant disable when something breaks.

The kill switch is what you reach for when something goes wrong after a release. It is the flag in its fully off position, and the design discipline of a kill switch means you have thought, before you ever turned the flag on, about how you would turn it off.

Not all problems are detectable automatically. Some require a human to notice a trend, read a support ticket, or see a post on social media. The kill switch is your ability to act on that signal immediately, without waiting for an on call engineer to write a revert commit, get it reviewed, and deploy it. The response time from "we see a problem" to "the problem is dimmed" should be seconds, not minutes. For a problem that affects a meaningful percentage of users, that difference matters enormously.

A well designed kill switch means the team has agreed on who can flip it, where the dashboard is, and what the safe state (flag off, old behavior) actually does to the system. It means you have tested what happens when you flip the flag mid session, mid transaction, mid page load. It means the "off" code path is maintained and actually works, not a dusty fallback that rotted while you were building the new thing.

The flag is a dimmer with one extra move: from any lit state, the kill switch drops it straight back to zero.

Flags as inventory with a carrying cost.

Here is the part teams almost always underestimate until they are drowning in it: every live flag is a permanent increase in the complexity of your system, for as long as it lives.

A flag with two states, on and off, means your code has two paths through every piece of logic it touches. Two paths means two things to test, two things to reason about, two things that can disagree. If you have two flags that interact, you potentially have four paths. Three flags means eight paths. Four flags means sixteen. This is not theoretical: the interactions are real, and automated test suites almost never cover all of them, because nobody thinks to write a test for "what happens if flag A is on, flag B is off, and flag C is at fifty percent."

Two independent flags already fork into four paths, a third flag doubles that again.

Stale flags, flags that have been fully ramped for months but never removed, are not neutral. They are debt. They are code paths that exist in your mental model of the system but are never actually exercised by users. They are conditions in your logic that your new teammates do not know are vestigial. They are tests that test the wrong thing. They accumulate, and teams that do not aggressively retire their flags eventually find themselves maintaining a system that is twice as complex as it needs to be, with no clear record of which flags are live infrastructure and which are ancient ghosts.

The carrying cost of a flag is real from the moment you create it. Every day the flag lives past its intended retirement date, it is accruing interest. The discipline is not just to create flags but to schedule their death upfront.

The categories and their radically different lifespans.

Not all flags are the same. One of the most clarifying things you can do when creating a flag is to assign it a category, because the category determines the expected lifespan and the appropriate level of engineering investment.

Release toggles are the flags you use to ship dark and ramp. They are explicitly temporary. Their job is to protect the team during a rollout of a specific change. Once the change is fully ramped and the team is confident, the flag should be removed, typically within days to a few weeks of full rollout. A release toggle that is still live six months after the feature shipped is a stale flag. Release toggles are the most common category and the most commonly orphaned.

Ops toggles (also called kill switches when used in that mode) are flags that control operational behavior, circuit breakers, rate limiters, fallback behaviors for external dependencies that might become unavailable. These are intentionally long lived. They are not about releasing a feature; they are about controlling a production system. An ops toggle protecting a call to a third party payment processor might be appropriate to keep live indefinitely, because the scenario it guards against (the processor going down) is a permanent risk. The key distinction is that an ops toggle's long life is intentional and documented, not accidental.

Experiment toggles are the flags that run A/B tests and multivariate experiments. Their lifespan is the duration of the experiment, typically measured in days to weeks, whatever the statistical significance target requires. Once the experiment is concluded and the winning variant is known, the toggle should be retired and the winning behavior should be the permanent code path. Experiment toggles that linger past the conclusion of the experiment are dead weight.

Permissioning toggles (sometimes called entitlement toggles) control which users or accounts have access to which features based on their tier, their plan, their role, or their geography. These are effectively permanent infrastructure. A "this feature is only visible to enterprise customers" toggle is not going away when you finish a rollout; it is a product decision that might be stable for years. Permissioning toggles require the same engineering hygiene as any long lived feature: they need to be readable, maintainable, and centrally managed.

The failure mode that causes stale flag swamps is treating a release toggle as though it were a permissioning toggle. "We'll just leave the flag in place in case we need to roll back" sounds prudent but is actually a quiet accumulation of debt. Release toggles are meant to be removed. If you are afraid to remove one, that fear is a signal that the feature rollout is not actually complete and confident.

Why mislabeling a release toggle as permanent is how teams drown.

The mislabeling happens gradually and entirely understandably. You ship a feature behind a flag. The ramp goes fine. You flip to one hundred percent. Someone says "let's keep the flag in case we need to roll back." That sounds reasonable. Nobody files the cleanup ticket. A quarter passes. The engineer who owned the flag leaves the team. Now nobody is sure which of the twenty live flags are safe to remove and which are load bearing. The new hire reads the codebase and sees branching logic in every critical path, half of it behind flags whose purpose is undocumented. Every refactor has to reason about all the flag states. Every test matrix doubles.

The discipline is simple in theory: every flag gets an owner, a category, and a documented expiry expectation at creation. Release toggles get a ticket created immediately for their removal, pointed at the milestone or sprint after full rollout. That ticket is not optional. It is part of the flag's birth certificate.

Flags as the explicit alternative to long lived branches.

Rung 7 argued for trunk based development, small batches, daily integration, always releasable trunk. The obvious objection is: "What if the feature takes three weeks? What if it requires touching ten files? What if it's a major rewrite of a hot path?" The answer is flags.

A long lived branch is what you get when you cannot safely merge unfinished work to trunk. A flag is what makes it safe to merge unfinished work to trunk. They solve the same problem in opposite ways.

The branch based approach defers integration until the feature is done. All the divergence between your branch and trunk accumulates silently. The merge at the end can be enormous. The conflict surface grows every day the branch lives. The review surface at the end is too large to review meaningfully. And if the feature turns out to be wrong, if product pivots, if a competitor ships, if the approach has a fundamental flaw, you throw away weeks of work in a single operation.

The flag based approach integrates continuously. Every few days, or more often, you merge to trunk behind an off flag. The change is small, reviewable, and independently deployable. The integration pain is distributed across many small merges instead of concentrated in one enormous one. If the approach turns out to be wrong, you delete the flag and the dark code paths, losing at most a few days of work. And you have been running your test suite against the real trunk the whole time, with no surprise merge conflicts to unwind at the end.

The workflow (copy this).

This is the complete sequence for landing a risky change, a database migration, a hot path rewrite, a new third party integration, using a feature flag instead of a long lived branch.

Step 1: Design the flag before writing the code.

Before you write a single line of the feature, decide:
What is the flag's name? (Prefer something like enable new payment processor, a verb phrase that reads clearly in a boolean context.)
What category is it? (Release toggle, ops toggle, experiment, permissioning?)
What is the expected lifespan? (For a release toggle: "remove two weeks after full rollout.")
Who owns it? (Name a person or team.)
What does "off" mean? (Old behavior, not "crash." Verify the fallback path is real.)
What is the kill switch procedure? (Who can flip it, in what dashboard, and how fast?)

Write this down. Put it in the PR description, in a comment in the code, or in your team's flag registry. Do not keep it in your head.

Step 2: Create a flag entry in your flag management system.

Whether this is a dedicated flag service, an environment variable in a config file, or a simple boolean in a database table, create the entry before the first commit that checks it. Give it the off state as the default. Document the category and owner there.

Step 3: Wrap the change behind the flag.

Write the conditional. The new code path runs only when the flag is on. The old code path runs when the flag is off. Keep the conditional as shallow and centralized as possible, one entry point, not scattered checks throughout a call stack. Ideally, the flag check happens once per request at the boundary of the feature, and the result is passed inward as a plain boolean or a resolved strategy object.

Step 4: Merge to trunk dark.

The flag default is off everywhere. Open a PR in the normal way. The review is of the new code path and of the flag wiring. Merge. Deploy. Confirm that the deploy succeeded and that nothing broke, error rates stable, no surprise flag evaluation errors, old behavior unchanged for all users.

Step 5: Enable internally.

Flip the flag on for internal users or a test account segment. Use the feature yourself. Have teammates use it. Verify the on path works end to end in production. This is real production, not staging. Watch the logs. Watch the error rates. Look for anything surprising.

Step 6: Ramp by percentage.

Open the flag to a small percentage of real users, one to five percent is a common starting point for risky changes. Watch your metrics for a meaningful observation window. What counts as meaningful depends on your traffic: a high traffic service might get statistical confidence in hours; a low traffic service might need days. You are looking for changes in error rates, latency, business metrics, and support signals.

If anything is wrong, flip to zero. Diagnose. Fix. Re merge. Ramp again.

Step 7: Watch and ramp to full.

If the small percentage looks clean, ramp further, twenty five, fifty, one hundred percent. The increments and timing are a judgment call. Some teams ramp linearly over a week; some ramp in two jumps; some go straight to one hundred if the risk is low and the internal test was thorough. When you reach one hundred percent, all users are on the new path.

Step 8: Declare the feature released.

The feature is now fully released. Update the flag status in your flag registry or tracking system. Notify stakeholders. This is also the moment to ensure the kill switch is still in working order, someone should be able to flip back to zero within seconds if a problem surfaces in the days after full rollout.

Step 9: Remove the flag and dead code.

After a stability window, typically a few days to a couple of weeks of full rollout, depending on the risk level, the old code path should be deleted and the flag check should be removed. This means:
Deleting the old code path (the "off" branch of the conditional).
Removing the flag check itself.
Removing the flag entry from the flag management system.
Deleting any tests that test the off state behavior.
Opening and resolving the cleanup ticket you created at flag creation.

This PR should be small and easy. If it is large and scary, that is a signal that the flag was poorly structured, too many scattered checks, too much logic tangled with the toggle.

Steps 4 through 9 collapsed into one exchange, the flag system is the only thing standing between the engineer and the users at every stage.

Step 10: Record and retrospect.

After the cleanup commit merges, do a one sentence retrospective: did the ramp go as expected? Was the flag lifespan accurate? Did the kill switch ever get used? This is not bureaucracy; it is calibration. Teams that track flag lifespans improve their estimates over time.

Produce the artifact.

Here is the flagged rollout design template for a risky change. Fill this in before writing the first line of code. Include it in your PR description and your flag registry.

Pitfalls.

Pitfall 1: Flags that never get removed (the stale flag swamp)

The tell: your codebase has flags that reference features that shipped six months ago. Nobody knows which ones are safe to remove. Engineers add workarounds rather than touch the flag logic because the blast radius is unclear.

Fix: create the cleanup ticket at flag creation, not after rollout. Make the cleanup ticket a blocking requirement for closing the feature ticket. Assign a flag owner who is responsible for retirement, not just activation. Add flag age to your technical debt review: any release toggle older than its declared lifespan is automatically triaged.

Pitfall 2: No kill switch on a risky rollout

The tell: the team has turned a flag on for twenty percent of users but has not verified they can flip it back. The flag dashboard is something one person set up six months ago and nobody else has logged into. The off path code has not been tested since the flag was created.

Fix: before enabling any flag beyond internal users, do a dry kill switch drill. Flip it to zero, verify behavior, flip it back. Confirm the procedure is documented and that multiple team members can execute it independently. Verify the off path code works. The kill switch is useless if it exists but nobody has practiced it.

Pitfall 3: Flag logic scattered instead of centralized

The tell: the flag check appears in eight different places across the codebase, in the controller, in the service layer, in the template, in a helper function, in a middleware. When you try to remove the flag, you find conditional logic interleaved with business logic in ways that are hard to untangle.

Fix: check the flag once, at the entry point of the feature. Pass the result inward as a plain value or a resolved strategy object. The rest of the code should not know flags exist; it should see only a clean interface. When you remove the flag, you remove one check and one branch, not a dozen.

Pitfall 4: Testing only the on state, never the off state

The tell: your test suite tests the new feature thoroughly but has no tests for the old code path. You disable the flag in a production incident and discover that the off path breaks in ways that were not visible because nobody ran those tests after the flag was created.

Fix: test both states. If the flag is a release toggle, the off state tests should mirror whatever coverage existed before the feature was built. Run the full suite against both states in CI. When you remove the flag, delete the off state tests as part of the cleanup, but not before.

Pitfall 5: Treating a release toggle as permanent infrastructure

The tell: "we'll leave it in for rollback insurance." The flag is still live a year later. It is now referenced in architectural diagrams. Someone has built monitoring dashboards around it. It has become a permanent knob in the system even though the feature it guarded has been fully shipped and never rolled back.

Fix: enforce the lifespan discipline ruthlessly. "Rollback insurance" for a fully ramped, stable feature is not a real risk, you have git history, you have revert commits, you have a deploy pipeline. The flag is not providing insurance; it is providing complexity. Remove it.

Pitfall 6: Combinatorial flag interactions nobody reasons about

The tell: you have twelve live flags, and a production bug only reproduces when flags A, C, and G are all on simultaneously. The on call engineer cannot reproduce it because their test environment has flag B on instead of C, and flag G is off by default. The incident drags for hours.

Fix: keep the number of live flags small. Retire flags aggressively. Document which flags interact in your flag registry. For high risk combinations, add explicit integration tests that exercise those specific permutations. The exponential blowup is real, twelve independent flags is four thousand ninety six potential states. You cannot test them all, so the answer is fewer flags.

Pitfall 7: Behavior or data leaking while dark

The tell: a feature is behind an off flag, but analytics events are still firing. Or API responses are including new fields that clients are not supposed to see yet. Or a background job is processing data in the new format even though the user facing feature is dark.

Fix: the flag must guard all observable effects, not just the visible UI. Audit every output of the feature: API responses, analytics events, background jobs, emails, webhooks, database schema changes. Anything that crosses a boundary should be gated by the flag. Dark launch means dark to the outside world, not just dark in the browser.

Terms used.
Feature flag / feature toggle: a runtime conditional whose value is controlled outside the code, used to turn code paths on or off without a deploy. "Flag" and "toggle" are interchangeable; both appear in common usage.
Dark launch / ship dark: merging code to trunk and deploying it with the flag in the off state, so the feature is physically present in production but invisible and inaccessible to users.
Deploy vs release: deploy means code is running in the production environment; release means users can access the new behavior. Feature flags introduce a gap between these two events.
Progressive rollout / percentage rollout: enabling a flag for an incrementally increasing fraction of users or traffic, one percent, five percent, twenty five percent, one hundred percent, to observe metrics at each step before expanding.
Canary release: enabling a new behavior for a small, representative subset of users (the "canaries") as an early warning system before a wider rollout.
Kill switch: a flag in its fully off position, used to instantly disable a misbehaving feature in production without a code change or deploy. The "off" state is the safe, known good state.
Release toggle: a feature flag used specifically to guard a feature during its rollout. Explicitly short lived, should be removed after the feature reaches full rollout and is confirmed stable.
Ops toggle: a feature flag used to control operational behavior, circuit breakers, fallback modes, rate limiters. Intentionally long lived; its permanent presence is deliberate and documented.
Experiment toggle: a feature flag used to gate an A/B or multivariate experiment. Lives for the duration of the experiment; should be removed when results are conclusive and the winning variant is hardcoded.
Permissioning toggle: a feature flag used to control access by user tier, role, plan, or geography. Effectively permanent infrastructure; its removal would require a product decision, not just a cleanup task.
Flag lifespan: the intended duration a flag will remain in the codebase, from creation to removal. Lifespan varies dramatically by category, hours for a broken release toggle, indefinitely for an ops toggle.
Flag debt: the accumulated complexity cost of live flags past their useful life, analogous to technical debt. Stale flags create unmaintained code paths, confusing logic, and untested combinations.
Flag inventory: the set of all live flags in a system at any moment. Keeping the inventory small and well documented is an active maintenance discipline, not a passive one.

Going deeper.

Read:
Pete Hodgson's article "Feature Toggles (aka Feature Flags)" on martinfowler.com is the canonical taxonomy that the release/ops/experiment/permissioning framework comes from. It is detailed, qualitative, and accurate. Verify it is still current at time of reading, as web content evolves.
The documentation for any flag management platform your team uses (LaunchDarkly, Unleash, Flipt, Statsig, or your own internal system), look specifically at how that platform handles flag targeting, percentage rollouts, and flag archival.

Practice:
Take an existing feature in your codebase and trace backward: could it have been shipped behind a release toggle? What would the flag check have looked like? Where would the single entry point have been? This reverse engineering exercise builds the habit of seeing the flag seam before you write the code.
Add a flag to a real change end to end: design it, name it, categorize it, merge dark, enable internally, ramp, remove. Do the full cycle at least once before you need to do it under pressure.
Audit your team's current live flags. Categorize each one. For each release toggle, ask: should it already be retired? For each unowned flag, ask: who should own it? This audit is often humbling and always useful.

Bridge to Rung 9:
Trunk based development with feature flags means your shared history on trunk is made up of many small, focused commits, atomic changes that each represent one logical step, landing continuously rather than accumulating on a branch. That is exactly the shape of history that makes the next layer of skills possible: when something regresses in that dense, well structured history, you can find the culprit commit with surgical precision. Rung 9 covers, a logarithmic binary search over commit history, along with for understanding why code was written the way it was, and the rare but important skill of rewriting shared history when you absolutely must. All three tools work best when the commits they traverse are small, atomic, and reliably green, which is the very thing flags make possible on trunk.


Part 13. Investigating And Recovering Shared History.

Investigating and Recovering Shared History: Bisect, Blame, and Safe Rewrites.
The forensic rung: When something broke in shared history, you need tools to find when, find why, and, only as a last resort, surgically remove it without stranding your teammates.

Tier: Expert Lesson handle: A bisect session transcript (manual then automated with ) pinning the introducing commit, a written note connecting bisect speed to commit hygiene, and a coordinated history rewrite runbook for purging an accidental large file.

Intuition.

Imagine a twelve story building where, sometime in the last week, a water leak began. You can see the damage on the ground floor, but the leak could have started anywhere above. One approach: inspect every floor from top to bottom. That is linear search, twelve inspections in the worst case, one in the best, eight on average. Nobody actually does that.

What a skilled plumber does is go to the sixth floor first. Is it wet up here? Yes, the leak started above floor six. Now go to floor nine. Wet again, above nine. Go to floor eleven. Dry, below eleven. Go to floor ten. Wet, you found it: the leak started at floor ten. Four inspections for twelve floors. That is binary search, and it is what does over your commit history.

Your commit history is the building. Each commit is a floor. "The build passes" is dry; "the build fails" is wet. You tell Git one commit where everything was fine (good) and one commit where the regression exists (bad). Git checks out the commit exactly halfway between them. You test. You tell Git whether that commit is good or bad. Git halves the remaining range again. In about log₂(n) steps, ten steps for a thousand commits, seventeen for a hundred thousand, Git hands you the precise commit that introduced the regression.

The power of this tool is almost entirely dependent on one thing you already learned at rung 2: atomic, always green commits. If every floor of your building is either pristinely dry or obviously leaking, the plumber's test is unambiguous. If half the floors have puddles from unrelated construction, the plumber cannot tell what belongs to the leak and what does not. Broken intermediate commits make bisect misleading or impossible. The hygiene investment made earlier in the ladder pays a forensic dividend here.

Once you have found the floor where the leak started, you need to understand why that floor was built the way it was. That is the job of and the pickaxe flags on. History is not just a changelog, it is a record of decisions, constraints, and workarounds that the author knew and future readers often do not. Chesterton's fence: before you tear out the code that introduced the regression, make sure you understand why it was written. It may have been trading one bug for another, and removing it blindly restores the original problem.

Finally, there are situations where history itself must change, not because the code was wrong, but because something was committed that should never have been: a private key, a credential, a database dump, a binary artifact that inflated the repository to gigabytes. In those cases you are not fixing a bug; you are performing surgery on a shared artifact. Everyone who has cloned the repository shares the old history. Rewriting it creates a clean new history with different hashes, and it orphans every teammate who has not yet re synced. That is why coordinated history rewriting is a last resort with a ceremony around it: a freeze, a rewrite, a force push, a broadcast, and a re sync.

What's actually happening.

git bisect, the binary search engine.

When you run, Git enters bisect mode. You then mark two commits:

Git computes the midpoint of the commit graph between those two anchors and checks it out for you. You test, run the test suite, build the project, reproduce the failing behaviour manually, and tell Git the result:

Git records your answer, computes a new midpoint, and checks it out. Repeat until Git prints something like:

At that point, returns you to the branch you started on, with the bisect session cleaned up. The variable abc1234 is the commit that introduced the regression. Read it carefully, subject line, body, diff, before doing anything else.

Each answer halves the remaining range until Git converges on the single introducing commit.

A few important subtleties:

The graph is not always linear. Git bisect works on the commit graph, not a simple list. If your history has merge commits, the midpoint calculation respects the graph topology. This usually works correctly, but a heavily interleaved merge history can produce surprises. Squash merging per PR (rung 6) keeps the graph close to linear and makes bisect more predictable.

You can skip commits you cannot test. If Git checks out a commit that cannot be built for unrelated reasons, a dependency the build system can no longer locate, a broken migration, you cannot give an honest good/bad answer. Use to tell Git to try a nearby commit instead. Git will still converge, but it will be less precise: it may report a small range of commits rather than a single culprit.

The first bad commit is the one that introduced the regression, not the one that caused the symptom you noticed. Those can be far apart in time. The regression might have been latent for weeks before a subsequent change triggered the visible failure. Bisect finds the structural introduction; understanding the chain of causation requires the next tools.

bisect run, automating the test.

Manual bisect is powerful but slow if you need to run a full test suite each step. hands the testing to a script entirely:

The script you pass must follow a strict exit code contract:
Exit, this commit is good.
Exit through (except ), this commit is bad.
Exit, skip this commit (cannot be tested).

Git will run your script at each midpoint, read the exit code, and advance the bisect automatically. When it converges, it prints the first bad commit and cleans up. You never touch the keyboard.

Git drives the loop itself once the exit code contract is in place, no manual good/bad calls.

This is where the hygiene investment really pays off. If your script is and every commit in range has a passing build except for the exact commit that introduced the bug, bisect run completes in minutes and hands you a precise answer. If the test suite is flaky or several commits in the range have broken builds for unrelated reasons, bisect run either produces false positives or skips so many commits that the answer becomes a range rather than a point.

The script does not need to be the full test suite. A focused script that exercises only the broken behaviour runs faster and is less likely to be confounded by unrelated failures. Write it like a surgeon's probe: minimal, targeted, repeatable.

The hygiene payoff cashes in.

Rung 2 argued that atomic commits are a courtesy to future readers. Rung 7 argued that always green trunk is the foundation of continuous integration. Here at rung 9 those two arguments converge into a single forensic payoff.

A history where every commit is atomic, one logical change, and every commit leaves the build green is a history where bisect gives you an honest answer at every step. You can land on any midpoint, run the test, and get a meaningful signal. The answer bisect returns is accurate.

A history where commits bundle unrelated changes, or where intermediate commits broke the build and were fixed in a follow up, is a history where bisect can mislead you. If the midpoint is a broken intermediate commit, you mark it bad, but it was already broken before the regression you care about was introduced. You have now constrained the search into the wrong half of the range. You might eventually find a commit that correlates with the regression, but it may not be the actual cause.

This is the only lesson in the guide that takes a direct forensic measurement of past commit discipline. When the investigation is fast and precise, the team's history hygiene was good. When it is slow, ambiguous, and full of skips, the history was messy. The measurement is objective and uncomfortable.

git blame and log S/ G archaeology.

Once bisect has handed you a commit hash, you know when the change was made. But you often do not yet know why. maps each line of a file back to the commit that last touched it:

The output shows, for every line, a short hash, the author, the timestamp, and the line content. You can follow the hash into to read the full commit, its message, its diff, any linked issue. If the commit message is well written (rung 2 again), it tells you not just what changed but why the author made that choice.

Blame has a subtlety: it shows the commit that last changed each line. If a line was moved from one file to another, blame may point to the move commit rather than the original author. Use or to detect copied or moved content and follow it to its origin across files.

The pickaxe flags on let you search history for the addition or removal of a specific string:

(the pickaxe) finds commits where the number of occurrences of the string changed, meaning the string was added or deleted, not just touched. finds commits where the diff text matches the regex. These are invaluable for tracing when a particular function, variable, or configuration key entered or left the codebase.

Taken together, blame and pickaxe give you the provenance of a line of code. They let you answer: who wrote this, when, in what context, and what were they trying to accomplish? That answer is the prerequisite for Chesterton's fence.

Chesterton's fence, understand before you remove.

G.K. Chesterton's argument: if you come across a fence in the middle of a road and you don't know why it was built, you should not tear it down. First understand the reason for the fence. Then, if the reason no longer applies, remove it. If you cannot determine the reason, leave it.

In a codebase, the fence is the code path bisect identified. Before you revert it, ask:
What did this commit's message say it was fixing?
Is there a linked issue or PR that explains the context?
Does the blame history for the surrounding code reveal that this was a workaround for a bug in a dependency that has since been updated?
Is there a comment that explains the intent, which the code itself obscures?

Sometimes the regression causing commit was also fixing a worse bug. Reverting it blindly restores the worse bug. The blame and log archaeology is not optional due diligence, it is the difference between a fix and a new incident.

Rewriting shared history, why it is a last resort.

Every commit in Git has a hash that is computed from its content, its parent's hash, its author, and its timestamp. If you change any of those inputs, the hash changes. And because every child commit incorporates the parent's hash, changing one commit changes the hashes of every subsequent commit in the chain.

When you rewrite history, whether with, or, you produce a parallel timeline. The old timeline still exists in every clone that has fetched it. Your teammates' branches, their local history, their FETCH HEAD, all point to the old hashes. If you push the new timeline, they will find that their branches no longer fast forward to the remote. Their history has diverged from the new shared history, even though the content may be nearly identical.

This is why rewriting history you have shared with others is treated as a last resort. It imposes a manual recovery cost on every person who has fetched the affected range. In a team of ten with an active repository, that is ten re clone or reset operations that must happen in a coordinated window.

The situations that justify paying that cost are narrow:

Leaked credentials or secrets. A private key, API token, or password committed to history is compromised from the moment of the push, even if you delete it in the next commit. The secret is still visible in the old commit. If the secret is in a shared repository, internal or public, it must be rotated immediately regardless of what you do to history. The history rewrite is damage limitation: it prevents future cloners from seeing the secret, and it gives auditors a cleaner record. But rotation comes first.

Accidental large binary files. A developer accidentally committed a gigabyte video file. The repository is now inflated for everyone. New clones take ten minutes. This is a strong argument for rewriting, because the cost is borne by everyone forever if you do not act.

Legal or compliance requirements. Occasionally a file must be removed for intellectual property or regulatory reasons.

For anything else, wrong code, a broken commit, a commit with a bad message, the right tool is a new commit  or an additive fix. Do not rewrite shared history to tidy up embarrassing code. The coordination cost is not worth it.

The coordinated operation.

If you have determined that a history rewrite is justified, the operation has a ceremony:

Step 1, Announce a freeze. Tell the entire team, on whatever channel everyone actually reads, that the repository is entering a rewrite window. No one pushes. No one opens PRs. No new branches from the affected history. Get acknowledgement from everyone who is actively working.

Step 2, Identify the scope. If you are removing a file, you need to know every branch and tag that contains the file in their history. The rewrite must cover all of them, or the file will re enter history when those branches are merged.

Step 3, Perform the rewrite. The standard tool for non trivial rewrites is. It is faster and safer than the older. Consult its documentation for the current syntax, the specifics of flags and invocation are version dependent and worth verifying before you run it on a production repository. A typical use case is removing a path from all history:

After this, the path will be absent from every commit in the rewritten history.

Step 4, Push with. Do not use. Even in a coordinated rewrite, is the correct flag. It checks that the remote ref is where you expect it to be before overwriting it. If someone pushed after your freeze announcement (it happens), will refuse and alert you, rather than silently overwriting their work. This is a safety net you do not give up even when you have permission to force push.

Step 5, Communicate and re sync. Broadcast to the team that the rewrite is complete. Every developer who has a clone of the repository must re sync. There are two patterns:
Re clone from scratch. Simplest, cleanest, no residual references to old hashes. Any uncommitted local work should be stashed or saved to a patch first.
Fetch and hard reset. For developers with significant local uncommitted work, fetch the new remote history and reset their branch. This is riskier because the local reflog still holds old hashes, but it preserves any other local branches they were working on.

Step 6, Verify. After re syncing, confirm that the file (or secret, or whatever was removed) is no longer present in the history accessible from the default branch. Search the git log for the path. Confirm that on old hashes produces errors (once garbage collection runs, the old objects will be unreachable, though they may persist in the reflog for a while).

A note on garbage collection: immediately after a history rewrite, the old objects are still on disk in the repository because they are still referenced by the reflog. They will be pruned when the reflog entries expire (typically after 90 days by default, or sooner with explicit expiry and ). For sensitive data, you may want to explicitly expire and prune: consult the current documentation for and before doing this, as the exact invocation matters and misuse can corrupt the repository.

Why force with lease over force, always.

tells Git: overwrite the remote ref with my local ref, no questions asked. If a teammate pushed a commit between your last fetch and your force push, their commit is gone. They will not receive an error. It simply disappears from the remote.

tells Git: overwrite the remote ref, but only if it currently matches the ref I expect it to match, specifically, the ref I last fetched. If someone pushed after my last fetch, the lease check fails and the push is rejected with an error. You then fetch, inspect what you would overwrite, and decide consciously.

In a coordinated rewrite, this is not just politeness, it is a guard against the race condition where someone pushed after the freeze announcement and before your push. Without the lease check, you would silently destroy their work. With it, you get an error and an opportunity to investigate.

force with lease fails loudly when the remote moved underneath you, instead of silently erasing the teammate's push.

The lease is "with" lease, not "always safe." If you fetch first and then force push, the lease check passes even if there are commits you have seen but not incorporated. The safety is specifically: "I will not overwrite history I have never fetched." That is meaningful protection for the scenario described, and it is the only case where a force push to a shared branch is ever appropriate.

The workflow (copy this).

Part A: Bisect a regression.

Part B: Automate bisect with a script.

Part C: Investigate the why.

Part D: Coordinated history rewrite (last resort).

Produce the artifact.

Artifact 1: Bisect session transcript template.

Fill this in as you perform an actual bisect session on a regression in your codebase (or a seeded one in a practice repository).

Artifact 2: Coordinated history rewrite runbook.

bash

(run on a fresh clone of the repository).

git filter repo path invert paths
git push origin force with lease main

repeat for each affected branch/tag.

git push origin force with lease.

Pitfalls.

Pitfall 1: Bisecting a history full of broken commits
The tell: Bisect keeps landing on commits where the build fails for reasons unrelated to the regression. You mark them bad because you cannot run the test. The session converges on a commit that broke something but not the thing you were investigating.
Fix: Use liberally when you cannot get a clean test signal. Bisect will widen its uncertainty range but will still converge, and will honestly report "unable to tell exactly" rather than giving you a false answer. After the investigation, file a note about the broken intermediate commits so someone addresses them.

Pitfall 2: Forgetting git bisect reset
The tell: After the session, you are in a detached HEAD state at a historical commit, and then you accidentally commit new work there, creating commits that are not reachable from any branch.
Fix: Always run when finished, even if you interrupted the session partway through. It returns you to the branch you were on and cleans up bisect's bookkeeping. If you forget and do make commits in detached HEAD, they are still recoverable via for a while, but it is extra work. Make resetting the last step of every bisect session.

Pitfall 3: Rewriting shared history without coordinating
The tell: A developer rewrites history to clean up an accidentally committed file, force pushes, and goes to lunch. Teammates start seeing cryptic "non fast forward" errors. One of them force pushes their old history back in confusion. The sensitive file is now restored.
Fix: The coordination ceremony is not bureaucracy, it is the minimum necessary to prevent the rewrite from being undone or causing data loss. No history rewrite on shared branches without a team freeze, explicit acknowledgement, and a broadcast re sync message. If your team is large enough that coordination is slow, the history rewrite may be so disruptive that an alternative (rotating the credential, accepting the repository size) is preferable.

Pitfall 4: Using force instead of force with lease
The tell: You force push the rewritten history and later discover that a colleague's commit, pushed after your last fetch, is gone from the remote. There is no error message, the commit simply vanished from the remote.
Fix: Establish a personal rule: is never the right flag for a shared branch. either succeeds safely or tells you something unexpected has happened. The extra characters are worth the protection.

Pitfall 5: Treating a leaked secret as fixed by adding a deletion commit
The tell: A developer commits a private key, realizes the mistake, and immediately commits "remove accidentally committed key." They believe the problem is solved.
Fix: The key is still visible in full detail in the original commit in the git history. Anyone with access to the repository can check out or that commit and read the key. The only remediation is: rotate the key immediately (assume compromise from the moment of push), and then optionally rewrite history to prevent future cloners from seeing it. The "delete it in a new commit" approach only removes it from the working tree, it does nothing to protect the history.

Pitfall 6: Deleting code whose purpose you did not investigate
The tell: Bisect identifies a commit that added a strange looking null check. You revert it. Three days later, a different bug report appears, one that was being silently suppressed by that null check. The original author, it turns out, added it to handle malformed responses from a third party API that still misbehaves.
Fix: Before reverting or removing any code identified by bisect, do the full blame and pickaxe archaeology. Read the commit message and any linked issue. If the original author is still on the team, ask them. Chesterton's fence is not just philosophical caution, it is a practical guard against introducing a second incident while fixing the first.

Terms used.
git bisect: A Git subcommand that performs a binary search over commit history to find the first commit that introduced a regression. You mark a known good commit and a known bad commit; Git checks out midpoints for you to test.
bisect run: A mode of in which you supply an automated test script. Git runs the script at each midpoint and uses its exit code (0 = good, 1, 127 = bad, 125 = skip) to advance the session without manual input.
good/bad commit (in bisect): The bisect terms for commits that pass or fail your test. "Good" means the regression is absent; "bad" means it is present. These are relative to the specific regression you are hunting, a "good" commit may have other bugs.
regression: A change in behaviour where something that previously worked correctly stops working. The term implies that the code was correct at some prior point and became incorrect as a result of a specific change.
binary search (in bisect): An algorithm that repeatedly halves the search space. Given n commits, binary search finds the target in approximately log₂(n) steps, about 10 steps for 1,000 commits, about 17 for 100,000.
git blame: A Git command that annotates each line of a file with the commit hash, author, and timestamp of the last commit to modify that line. Used to trace the provenance of specific code.
pickaxe (log S / G): The informal name for the and flags on. finds commits that changed the number of occurrences of the string (added or removed it). finds commits whose diff text matches the regex. Together they let you trace when a specific string or pattern entered or left the codebase.
Chesterton's fence: A principle of caution before removal: do not tear down a fence (or delete code) until you understand why it was built. Applied to code archaeology: understand why a workaround or construct exists before reverting or deleting it.
history rewrite: Any operation that changes past commits, altering their content, messages, or structure, producing new commits with different hashes. Operations that rewrite history include, and. Rewriting history that has been shared with others requires coordination.
force with lease: A flag for that acts like but adds a safety check: the push only proceeds if the remote ref matches what you last fetched. If someone else pushed after your last fetch, the push is rejected, preventing you from silently overwriting their work.
garbage collection (reference): Git's process of pruning unreachable objects (commits, trees, blobs that no branch, tag, or reflog entry points to) and packing remaining objects for efficiency. After a history rewrite, old objects remain on disk until garbage collection runs and removes them.
reflog (reference): A log that Git maintains locally recording every time a ref (branch, HEAD) has moved, including movements caused by rebases, resets, and bisect sessions. The reflog makes it possible to recover commits that appear to have been lost, as long as enough time has not passed for them to be garbage collected.
filter repo (mention): is the currently recommended tool for large scale history rewrites, such as removing a file from all commits or rewriting author information across a repository. It is a third party Python script that produces correct results faster and more safely than the older. Verify its current documentation before use, as invocation details change across versions.

Going deeper.

Read:
The documentation (run or consult the official Git documentation), pay particular attention to the section and the explanation of.
The project documentation (available on its GitHub repository), before any real rewrite, read the current usage examples and the section on large repositories. Do not rely on memory or training data for exact flag syntax.
The documentation, specifically the flag for detecting code movement across files.

Practice:
Seed a regression in a practice repository: create a branch with fifty or a hundred small commits, introduce a deliberate bug at a known commit, then bisect to find it manually. Record your session using the transcript template above.
Write a script for the same seeded repository. Measure how many steps the automated session takes versus the log₂ of the commit count.
Practice the coordinated rewrite ceremony with a teammate: create a test repository, commit a file that should not be there, then rewrite it out and have your teammate re sync. Notice where the procedure is slow or confusing, and annotate the runbook accordingly.

Bridge to rung 10:
Every technique in this guide, atomic commits (rung 2), always green trunk (rung 7), feature flags (rung 8), bisect and rewrite discipline (this lesson), is a practice a team can follow or ignore. A team that follows them informally is fragile: practices erode under deadline pressure, new members do not know them, and there is no mechanism to enforce them. Rung 10 moves from doing these practices to designing the system that makes them the default. That means choosing and encoding a branching model, writing merge policies, setting up platform guardrails (protected branches, required status checks, CODEOWNERS), and deciding how the team evolves those choices over time. Everything you have learned as a practitioner becomes the raw material for the workflow you design as an architect.


Part 14. Designing The Workflow.

Rung 10, Designing the Workflow: Fitting Strategy, Policy, and Guardrails to the Team.
A workflow is a designed system, not a preference: the branching model, merge policy, conventions, and platform guardrails must be fitted to each other and to your team, then encoded in the platform so they survive the people who designed them.

Tier: Master Lesson handle: A one page Git workflow standard for a specific team: the chosen branching model and merge policy with rationale, the commit/PR/flag conventions, the platform guardrails that encode them, and an incremental migration path from a named broken state to the target, defensible against the obvious objections.

Intuition.

Picture a city's building code. Nobody reads it for fun. Most contractors find it annoying. But the building code is not written for the contractor who built the original structure, it is written for the inspector who shows up fifteen years later, for the emergency crew that has to modify load bearing walls at two in the morning, for the next owner who has no idea what the first owner did. The building code is the crystallized agreement of everyone who ever had to deal with a building that ignored it.

A Git workflow standard is exactly that. It is not written for the senior engineer who already knows the team's rules by osmosis. It is written for the new hire on day two, for the contractor who joins for six weeks, for the team that inherits the repo after a reorg, and, most pressingly, for the automated system (CI, branch protection, CODEOWNERS) that has to enforce the rules when no senior engineer is watching. A workflow that lives only in the memory of a few experienced people is not a workflow at all. It is a rumor.

The master level skill is not knowing that trunk based development is good or that squash merging looks clean. Every intermediate engineer has opinions about those things. The master level skill is knowing how to reason about the tradeoffs, how to fit them together into a coherent system for a specific team with specific constraints, how to encode that system so it enforces itself, and how to move a broken team toward it without causing a panic.

This lesson synthesizes every rung of the ladder into one design act: building a workflow from first principles, hardening it into the platform, and migrating off whatever broken state currently exists.

What's actually happening.

The four coupled layers.

A Git workflow is not one decision. It is four decisions that constrain each other, and they must be made in the right order because each layer depends on the one above it.

Layer 1, Branching model. This is the architectural frame: how many long lived branches exist, how long feature branches live before they integrate, and what the promotion path to production looks like. The choices covered in Rung 6, Git Flow, GitHub Flow, trunk based, sit here. The branching model determines the rhythm of integration and the surface area of merge conflicts. A team that integrates weekly has a fundamentally different conflict exposure than one that integrates hourly.

Layer 2, Merge policy. Once you know your branching model, you choose how work moves between branches: merge commit, rebase and merge, or squash merge. This is not aesthetic. It is a decision about what history you need to be able to read, bisect, and revert later. Each option gives you something and takes something away, and the tradeoffs interact with the branching model in non obvious ways.

Layer 3, Conventions. Given the branching model and merge policy, you define the human facing rules: what a commit message must look like (Rung 2), what a PR must contain and how large it can be (Rung 3), how feature flags are named and when they are removed (Rung 8). Conventions are the rules that humans follow voluntarily, or that they follow because the platform enforces them, which is why Layer 4 exists.

Layer 4, Guardrails. Platform settings encode the agreement from Layers 1, 3 so they do not depend on memory or goodwill. Protected branches, required status checks, required reviews, and CODEOWNERS are the building code's equivalent of a municipal inspector. They turn "we agreed to do this" into "the platform won't let you not do this."

The coupling matters. A team that decides to do trunk based development (Layer 1) but picks squash merge (Layer 2) needs to think carefully about bisect granularity (Layer 2 affects Rung 9). A team that writes a commit convention (Layer 3) but doesn't run a linter in CI (Layer 4) will watch the convention decay in six months. A team that adds required reviews (Layer 4) without defining PR size norms (Layer 3) will create a bottleneck where large PRs block on review for days. The layers are a system. You cannot optimize one in isolation.

Each layer constrains the ones below it, so the design order runs top to bottom.

Merge policy and what each choice does to history.

This deserves depth because it is the most underexplored decision in most teams' workflows, and the one whose costs appear late, not at merge time, but at 11 PM when someone is trying to bisect a regression or revert a bad deploy.

Merge commit  preserves the full topology of development. When you look at the graph with, you can see every branch, every parallel track of development, every point where two streams of work met. The merge commit itself carries the authorship of both streams. This is the most faithful historical record. The cost is that the history is non linear: must navigate a DAG, and of a merge commit requires specifying a parent with, which trips up engineers who haven't done it before. In a team running Git Flow with long lived feature branches, merge commits are almost mandatory, without them you lose the ability to see what was in a given release branch. In a team practicing trunk based development with short lived branches, merge commits add topology noise with little benefit.

Rebase and merge takes the commits from the feature branch and replays them onto the tip of the integration branch, producing a linear history with no merge commit. The PR's individual commits appear in the main branch's log in sequence, as if the work had been done directly on trunk. Bisect is fast and straightforward, every commit is atomic and the history is a straight line. Revert of a single commit works exactly as expected. The cost: the replayed commits have new SHAs, so the relationship between the PR branch and the integration branch is severed after merge. If the PR branch's commits were not individually clean and green, a bisect that lands on a mid PR commit may find a broken state. This option pairs best with strong commit hygiene (Rung 2) and a team that writes atomic commits by habit or by using.

Squash merge takes all commits from the PR and collapses them into a single commit on the integration branch. The main branch's history becomes maximally clean: one commit per logical unit of work, with a message you usually write at merge time. The cost is significant and irreversible. The intra PR commit history, the exploratory commits, the fixup commits, the "got it working" commits, disappears from the main branch permanently (it survives on the PR branch if you don't delete it, but the branch is not the canonical history). If a regression is introduced somewhere in the middle of a large squash merged PR, bisect will land on that squash commit and tell you "somewhere in this PR", not "this specific change." For a PR that is small and atomic (as it should be under good conventions), this is a minor loss. For a PR that is large and complex, squash merge makes bisect nearly useless at the granular level. Squash merge also breaks provenance: the author of every line in a squash commit is the person who merged, not the person who wrote each change. Teams often choose squash merge because main "looks clean" without realizing they have traded bisect resolution for aesthetics.

The practical guide for choosing:
Trunk based + atomic PRs + strong commit hygiene becomes rebase and merge is the most powerful choice; squash merge is a reasonable fallback if the team cannot maintain atomic commits.
GitHub Flow with moderate PR size becomes either rebase and merge or squash merge; choose based on whether you care about intra PR bisect granularity.
Git Flow with long lived feature and release branches becomes merge commit is usually right because it preserves the topology you need to understand what was in each release.
Regulated environments requiring a clear audit trail of who merged what and when becomes merge commit with required reviews gives you the most legally defensible record.

The same factors that shaped the branching model also decide which merge policy fits.

Whatever you choose, own the downstream effects. Document them explicitly in your workflow standard so future engineers understand why a squash commit doesn't have granular blame, or why a rebase and merge means the branch's SHAs don't appear in main.

Conventions as shared cognitive load reduction.

A convention is a decision made once so it does not have to be made again every time. Conventions are only valuable when they are consistent, a half followed convention is worse than no convention, because it creates the illusion of clarity while actually producing noise.

Commit format (Rung 2) is the foundation. An imperative subject line of 72 characters or fewer, a blank line, a body explaining why the change was made and what tradeoffs were accepted. The subject line tells you what changed; the body tells you why it was safe to change it, and what the alternatives were. In a team with a semantic commit convention (like Conventional Commits), the type prefix (, ) enables automated changelog generation and semantic versioning, which is worth the overhead only if the team actually uses those downstream tools. Don't adopt the format without adopting the payoff.

PR size norms (Rung 3) are the most powerful lever for review quality and integration speed. A PR that changes more than a few hundred lines of code is almost impossible to review well. The reviewer is context switching across too much surface area, the review comment thread becomes a negotiation rather than a focused check, and the merge window is wide enough for the main branch to diverge significantly. The norm should be concrete: "PRs should be reviewable in under 30 minutes" is more useful than "keep PRs small" because it is testable. Stacked PRs (a sequence of dependent PRs where each builds on the previous) are a valid tool for large features that cannot be broken into independent units, but they require tooling discipline to rebase correctly as the stack shifts.

Flag lifecycle discipline (Rung 8) is the convention that decays fastest without enforcement. Flags that are not retired create a compounding maintenance burden: every new piece of code must be written with awareness of every live flag, and the number of reachable code paths grows exponentially with the number of simultaneously active flags. The convention must include: a maximum flag lifespan per flag type (release flags shorter than experiment flags), a process for flagging flags as stale (a linter, a dashboard, a ticket automatically opened), and explicit ownership of removal. If no one owns the removal, no one removes it.

Guardrails: encoding agreement in the platform.

The transition from "we agreed to do this" to "the platform enforces this" is the most important step in a workflow design, and the one most often skipped. Agreement without enforcement is aspirational documentation. The moment a team is under deadline pressure, aspirational documentation is ignored, and once ignored, it is harder to follow next time.

Protected branches prevent direct pushes to integration branches. On any major Git platform (GitHub, GitLab, Bitbucket), you can configure a branch as protected so that even repository administrators cannot push to it directly (or must explicitly bypass the protection with an override that is logged). This is the single most impactful guardrail: it forces all changes through the review and CI gate, with no exceptions.

Required status checks encode the CI gate. You specify which checks (build, test suite, linter, security scanner) must pass before a PR can be merged. This is where CI maturity becomes load bearing: if your test suite takes 45 minutes, required checks are a bottleneck that will generate pressure to bypass them or to split work into chunks too small to be meaningful. The target is a CI gate that runs in under 10 minutes for the common case. This is not always achievable immediately, it is a goal to migrate toward, but it determines whether trunk based development is viable.

Required reviews specify how many approvals a PR needs before merge, and optionally from which teams. One required review is the standard floor. Two reviews catch more issues but doubles the review queue load for reviewers. The right number depends on team size, code criticality, and regulatory requirements. A team of three engineers requiring two reviews means no one can merge without two thirds of the team looking at every PR, which is appropriate for a safety critical system and suffocating for a fast moving startup feature team. Be honest about what your team can actually sustain at throughput.

CODEOWNERS maps paths in the repository to the GitHub teams or users who must review changes to those paths. It is a form of required review that is scoped to specific areas of the codebase rather than applied uniformly. CODEOWNERS is the right tool for cross cutting concerns: infrastructure as code directories that should always be reviewed by the platform team, API contract files that should always be reviewed by the API owners, security sensitive directories that require a security reviewer. The cost is maintenance: CODEOWNERS goes stale as ownership changes, and a stale CODEOWNERS file that assigns reviews to departed engineers is a merge blocker that no one knows how to resolve.

The guardrails, taken together, should form a coherent enforcement of the layers above them. Protected branches enforce the branching model. Required checks enforce the CI gate that makes trunk based development viable. Required reviews enforce the PR review convention. CODEOWNERS enforces ownership of sensitive paths. If a guardrail does not correspond to a decision in Layers 1, 3, ask why it exists.

Fitting to real constraints.

There is no universally correct workflow. There are workflows that are well fitted to their context and workflows that are not. The most common mistake is choosing a workflow because it is fashionable, trunk based development is currently in fashion, without asking whether the team's constraints make it viable.

Team size matters primarily for review bandwidth and convention compliance. A team of two or three engineers can maintain complex conventions through shared context; a team of thirty needs machine enforcement. Very large teams (hundreds of engineers) often develop sub team workflows within a monorepo, where the top level guardrails apply universally but team specific CODEOWNERS create sub workflows within paths.

Regulatory and audit requirements can constrain merge policy directly. Some compliance frameworks require that every change to a main branch be associated with an approved ticket, a named reviewer, and a timestamped approval. Merge commits with required reviews create a record that satisfies many of these requirements. Squash merging with one reviewer does not necessarily. Know your compliance obligations before choosing a merge policy.

Release cadence is closely coupled to branching model. A team that releases once a quarter needs long lived release branches, hardening periods, and a Git Flow like structure to manage cherry picks and hotfixes across active releases. A team that deploys to production ten times a day needs trunk based development with feature flags because any branching model with long lived branches creates a collision course with that cadence. A team that releases weekly is in the middle: GitHub Flow (short lived feature branches off trunk, merge to main triggers deploy) usually fits well.

Monorepo vs. polyrepo changes the scope of every guardrail. In a polyrepo, each repository has its own workflow, and a team owns each repository end to end. In a monorepo, many teams share one repository, which means CODEOWNERS becomes essential, required checks must be scoped to changed paths rather than running the entire test suite on every PR (otherwise CI costs become prohibitive), and branch naming conventions must encode team ownership. The branching model question also becomes more complex: a monorepo might run trunk based for product code while a subdirectory of infrastructure code uses a slower review cadence.

CI maturity is the single most determinative factor for whether trunk based development is viable. Trunk based development with a slow, flaky, or untrusted CI pipeline is not trunk based development, it is a broken trunk. Engineers stop waiting for CI, bypass the gate when under pressure, and the releasable trunk property collapses. The investment required to make trunk based development viable, a fast, reliable test suite, good test coverage, a linter that catches regressions before they reach review, a deploy pipeline that can roll back atomically, is substantial. A team that has not made this investment but mandates trunk based development will experience more pain than a team that runs GitHub Flow with a slower CI gate. Acknowledge this honestly. Choose the model that fits your current CI maturity and plan a path to the one you want.

Evolution over revolution: moving a team off a broken workflow.

Most teams are not starting from a blank slate. They are starting from a broken workflow: a main branch that receives direct pushes, a Jira ticket that is technically a branch name, a feature branch that has been alive for four months, a flag inventory that no one has audited since the product manager who created it left the company, a CI pipeline that takes forty minutes and nobody trusts. The question is not "what is the ideal workflow?" but "how do we move from here to there without destroying productivity?"

The answer is always incremental, reversible steps. Never a big bang migration.

A big bang migration ("starting Monday, everyone uses trunk based development and squash merge and Conventional Commits") requires every engineer to change their habits simultaneously, creates a window of maximum confusion, and usually fails when the first deadline arrives and the old habits return under pressure. It also produces resentment: engineers who disagree with the new workflow have no path to raise concerns, because the decision was already made and announced.

An incremental migration looks like this: identify the single most painful failure mode in the current workflow. Fix that one thing first. Let the fix stabilize. Then identify the next most painful failure mode.

If the most painful thing is that main breaks constantly because engineers push directly to it, the first step is protecting main and requiring one passing CI check. You do not need to also change the commit convention and the flag policy and the CODEOWNERS on day one. Protect main. Watch what happens. After a sprint, the team has internalized "you cannot push to main directly." Now add the next thing.

If the most painful thing is that PRs are enormous and reviews are perfunctory because no one has time to actually read them, the first step is not to mandate small PRs, mandates without tooling create resentment. The first step is to have a conversation about what makes a reviewable PR, agree on a soft norm, and track PR size as a team metric. Once the team sees its own data, the conversation about hard norms becomes easier.

If the most painful thing is flag debt, dozens of flags with unknown owners and unknown expiry, the first step is an audit, not a deletion. Map every flag, assign a current owner, and set a review date. Delete only the flags that every stakeholder agrees are safe to delete. Build the process for cleanup before you need to use it at scale.

In each case, the migration path has these properties: it starts with diagnosis, it makes one change at a time, each change is reversible (you can un protect a branch, you can roll back a CI requirement), and the team understands why the change is happening before it happens.

Auditing an unfamiliar team cold.

When you join a new team or inherit a repo, you need to diagnose the current workflow before you can improve it. The workflow's real state is not what the wiki says, it is what the graph shows.

Start with the graph. This tells you how many long lived branches exist, how frequently they integrate, what the merge commits look like, and whether the merge policy matches what the docs say. A team that claims to do trunk based development but has feature branches with dozens of commits that are three months old is not doing trunk based development.

Check the branch protection settings on the platform. Are there protected branches? What checks are required? Are the required checks actually running and passing, or are they consistently bypassed? A bypass history in GitHub's branch protection audit log is a sign that the guardrails are too heavy, that CI is too slow, or that the culture doesn't support the policy.

Look at CI run times and failure rates. A CI pipeline with a high flake rate (intermittently failing tests unrelated to the change under review) is a CI pipeline that engineers have learned to ignore. This is one of the most corrosive forces in a workflow: once the team learns to re run CI until it passes rather than investigating failures, the green build loses its meaning.

Look at PR merge latency. How long does a PR sit open from creation to merge? A median latency of more than two days on a team that claims to be agile is a sign of either review bottleneck, PR size problems, or both. Look at the distribution too: a median of one day with a tail of ten days often means most PRs are fine but a small class of large or controversial PRs is rotting in the queue.

Look at flag inventory if the codebase uses flags. How many flags exist? When were they created? Are any of them older than two release cycles? Who owns them?

From these observations, you can name the specific failure modes: "merge hell" (long lived branches with massive merge conflicts at integration time), "unreviewable PRs" (consistently large PRs that receive LGTM without real review), "stale flag swamp" (accumulated flag debt that makes every code path conditional), "broken trunk" (main is not always green), "guardrail bypass" (the protection rules are routinely bypassed under pressure). Name the one that is costing the team the most time and start there.

The workflow (copy this).

This is the design process, end to end. It is a sequence of six steps that you can apply to any team.

Step 1: Inventory the current state.

Run on the main repository. Write down: how many long lived branches exist, the average lifetime of feature branches, how the merge commits look (merge commits, squash commits, or replayed commits?), and whether main is consistently green. Check the platform's branch protection settings. Record what is protected, what checks are required, and whether bypasses exist. List the PR size distribution from the platform's analytics. Record CI median run time and flake rate. List the flag inventory and flag ages.

Step 2: Name the pain.

From the inventory, identify the top one or two failure modes that are costing the team the most time or causing the most frustration. Be specific: not "our workflow is bad" but "main breaks twice a week because engineers push directly to it" or "PRs sit open for five days on average because they are too large to review efficiently." You will sequence the migration around these.

Step 3: Choose branching model and merge policy fitted to your constraints.

Answer these questions in order:
What is your release cadence? (Multiple times per day becomes trunk based. Weekly or faster becomes GitHub Flow or trunk based. Less than weekly or multiple active releases becomes Git Flow or release branches.)
What is your current CI maturity? (Fast, trusted CI becomes trunk based is viable. Slow or flaky CI becomes stabilize CI before mandating trunk based.)
Do you have regulatory or audit requirements that constrain your merge record? (If yes becomes merge commit with required reviews is safest.)
Are your PRs consistently small and atomic? (If yes becomes rebase and merge maximizes bisect power. If PRs are often large becomes squash merge may be acceptable but document the bisect cost.)

Write your choice with rationale. Not "we use squash merge" but "we use squash merge because our PRs are consistently reviewed as single logical units and we prioritize a clean main log over intra PR bisect granularity; we accept that bisect will resolve to the PR level rather than the commit level."

Step 4: Define conventions.

Write the commit format rule. Write the PR size norm (in terms of review time or line count, whichever the team will track). Write the flag lifecycle policy: maximum age per flag type, ownership requirement, removal process. Write the branch naming convention if you need one. Each convention should be one sentence that a new engineer can follow without interpretation.

Step 5: Encode guardrails.

Translate each convention into a platform setting:
Protect main (and any other integration branches). Block direct pushes.
Add required status checks for the CI gate. If CI is not fast enough to be a required check yet, add it as a non required check and set a target date for making it required as part of the migration.
Add required review counts appropriate to team size and code criticality.
Add CODEOWNERS for high sensitivity paths.
Add a commit message linter to CI if you are enforcing a commit format.
Add PR size checks (most platforms support this via a GitHub Action or equivalent).

Document each guardrail with the reason it exists and the convention it encodes.

Step 6: Write the migration path.

List the current broken state by name. List the target state by name. Write the sequence of reversible steps from one to the other, ordered from highest pain to lowest. For each step: what changes, what the team needs to do differently, how you will know the step has landed (what does success look like after one sprint?), and what the rollback is if it creates more pain than it resolves.

Each step depends on the output of the one before it, you can't choose guardrails before conventions exist to enforce.

Produce the artifact.

The one page workflow standard. Fill this template in for your team.

Pitfalls.

Pitfall 1: Choosing a merge policy for aesthetics without owning its bisect and revert cost.
The tell: the team picks squash merge because "main looks clean" but has never discussed what happens when a regression bisect lands on a squash commit spanning two hundred lines of change across a dozen files.
Fix: Before finalizing merge policy, walk through a realistic bisect and revert scenario with the team. Write the bisect cost into the workflow standard explicitly: "bisect resolves to PR level, not commit level." Owning the cost means you have weighed it; it does not mean you made the wrong choice.

Pitfall 2: Squash merge erasing history the team silently needed.
The tell: a month after switching to squash merge, someone is trying to blame a line and discovers the author of every changed line in the squash commit is the person who clicked "merge," not the engineer who wrote the logic.
Fix: If blame provenance matters to your team (it often does in large codebases), this is a hard argument against squash merge. Document the blame behavior in your workflow standard. Consider rebase and merge if individual commit authorship is important for your audit or review practices.

Pitfall 3: Guardrails so heavy they route around the process.
The tell: engineers start merging to a secondary integration branch that has no protection, or they request bypass approvals routinely because the required checks are too slow to wait for.
Fix: Every guardrail you add should be accompanied by an honest question: "Can the team sustainably operate under this constraint?" Required checks only work if CI is fast enough that waiting for them is not a daily frustration. Required reviews only work if reviewers have time to actually review. If a guardrail is consistently bypassed, the guardrail is wrong for the context, or the context needs to change (invest in CI speed, add reviewers) before the guardrail is added.

Pitfall 4: Trunk based development mandated without CI investment.
The tell: a manager reads about trunk based development and announces it at the next all hands. Within two sprints, main is broken three times because engineers integrating frequently are integrating broken work, and the CI pipeline takes 40 minutes and has a 20% flake rate so no one waits for it.
Fix: Trunk based development is a lagging indicator of CI maturity, not a leading one. The sequence is: invest in CI speed and reliability, then shorten branch lifetimes, then formalize trunk based as the model. Never in the other order. If you are mandated to move to trunk based before CI is ready, be explicit about the risk and make CI investment the first priority.

Pitfall 5: Big bang migration that nobody absorbs.
The tell: the workflow standard is announced on a Friday, the new branch protection rules go live on Monday, and by Wednesday three engineers have submitted bypass requests and two have asked whether the rules apply to hotfixes.
Fix: Sequence the migration as described above, one change at a time, each reversible, with a clear success signal before the next change. Give the team a sprint to internalize each change before adding the next. The goal is behavior change, not rule addition. Rules without behavior change are noise.

Pitfall 6: A beautiful standard that decays because it was never encoded in the platform.
The tell: there is a lovely workflow document in Confluence or Notion with forty stars on it, and the actual repository has no branch protection, no required checks, and no CODEOWNERS.
Fix: The workflow document is a description of the platform settings. Every item in the "Conventions" section of the workflow standard should have a corresponding entry in the "Guardrails" section, even if the guardrail is currently "not yet enforced, see migration plan." The standard should be live: whenever the platform settings change, the document updates.

Pitfall 7: Copying another company's workflow without mapping your constraints.
The tell: "We should do what well known tech company does, I read their engineering blog."
Fix: The engineering blog describes a workflow that fits that company's constraints: their team size, their CI investment, their release cadence, their regulatory environment. Your constraints are different. Use their workflow as a reference, not a template. The design process in this lesson exists precisely to produce a workflow fitted to your context, not theirs.

Terms used.
Workflow standard: A documented and platform encoded specification of a team's branching model, merge policy, conventions, and guardrails, the building code for collaborative development.
Branching model: The architectural pattern governing how many long lived branches exist, how long feature branches live, and how work is promoted toward production. Examples: Git Flow, GitHub Flow, trunk based development.
Merge policy: The rule for how commits move from a feature branch to an integration branch. The three primary options are merge commit, rebase and merge, and squash merge.
Merge commit: A commit created by that joins two branch tips and preserves the full topology of the development history. Requires flag when reverting.
Rebase and merge: A merge strategy that replays the feature branch's commits onto the tip of the integration branch, producing linear history without a merge commit. The replayed commits have new SHAs.
Squash merge: A merge strategy that collapses all commits from a feature branch into a single commit on the integration branch. Produces the cleanest main log but loses intra PR commit granularity for bisect and blame.
Protected branch: A branch configured on the hosting platform to reject direct pushes and require that all changes pass through pull requests with specified checks and reviews.
Required status check: A CI check (build, test, lint, etc.) that must pass before a pull request can be merged into a protected branch.
Required review: A platform setting that mandates a minimum number of approvals from specified reviewers before a pull request can be merged.
CODEOWNERS: A file (typically ) that maps repository paths to teams or individuals who are automatically added as required reviewers for pull requests touching those paths.
Monorepo: A version control strategy where multiple projects or services share a single repository. Requires path scoped CI, careful CODEOWNERS, and branch naming conventions that encode team ownership.
Polyrepo: A version control strategy where each project or service has its own repository. Simplifies per team workflow autonomy but complicates cross service changes.
CI maturity: The reliability, speed, and coverage of a team's continuous integration pipeline. High CI maturity (fast, trusted, low flake rate) is a prerequisite for trunk based development. Low CI maturity makes short branch integration painful.
Commit convention: A team agreed format for commit messages, typically specifying structure (subject line, body), mood (imperative), and optionally a type prefix (feat, fix, chore). Enforced via CI linter.
Migration path: A sequenced plan for moving a team from a named broken workflow state to a named target state, using incremental and reversible steps.
Guardrails: Platform encoded settings that enforce workflow agreements automatically, without depending on human memory or goodwill. Includes protected branches, required checks, required reviews, and CODEOWNERS.

Going deeper.

Read:
Your hosting platform's documentation on branch protection rules (GitHub's "protected branches," GitLab's "protected branches and push rules," Bitbucket's "branch restrictions"). These are the concrete levers for Layer 4. Read the full feature set, most teams use only 20% of what is available.
The DORA research program's findings (summarized in the book Accelerate by Forsgren, Humble, and Kim) on the relationship between trunk based development, short lived branches, and software delivery performance. This is the closest the field has to empirical grounding for workflow choices. Note the constraints: the findings apply to the contexts studied, not universally.
Paul Hammant's writing on trunk based development at trunkbaseddevelopment.com, which is the most thorough practitioner reference for the model and its supporting practices (branch by abstraction, feature flags, ship day cadences).

Practice:
Audit your current team's repository using the cold audit process from this lesson: graph, branch protection settings, CI metrics, PR latency, flag inventory. Write down the two most costly failure modes. Draft the first step of the migration path.
Write a one page workflow standard for your current team using the template from this lesson. Share it with one senior engineer and two junior engineers. The senior engineer will tell you what you got wrong about the constraints. The junior engineers will tell you what is unclear. Revise based on both.
Run a retrospective specifically on the workflow: "What in our current Git process slowed you down last sprint?" Collect specific examples, not feelings. Map each example to a layer (branching model, merge policy, conventions, guardrails). The layer with the most examples is where to start.

Bridge, capstone synthesis:
This is the top rung of the ladder, and the lesson's loop back is important: a designed workflow is not a static artifact. It is a living system that only stays alive if every earlier rung habit is practiced by every engineer on the team. A beautiful workflow standard with protected branches and required CI means nothing if the engineers merging PRs write commit messages that say "fix stuff" (Rung 2), open PRs that are five hundred lines across fourteen files (Rung 3), or never clean up the feature flags they shipped six months ago (Rung 8). The workflow standard describes what the platform enforces; the habits of the team determine whether the platform's enforcement is sufficient or whether it is constantly fighting the current.

The highest leverage thing a master level practitioner can do is not design a better workflow document. It is build a team culture in which the earlier rung habits are internalized to the point that the guardrails feel redundant, where commits are atomic not because a linter checks them but because the engineers understand why atomic commits matter for bisect (Rung 9) and blame and review quality (Rung 3). The guardrails are training wheels that encode current agreements. The goal is a team that no longer needs training wheels, and that updates the workflow standard when the training wheels can be removed.


Part 15. Debug.

Git Workflow: Debugging at Staff Level.
Most "Git problems" are not Git problems, they are workflow failures wearing a Git costume. This is the playbook for diagnosing when a team's shared history machine is malfunctioning, in what order to look, and when to stop root causing and stabilize the trunk instead.

The bugs at this layer are rarely a broken command. They are a teammate's commit that vanished, a trunk that has been red for two days, a "clean" merge that shipped a broken build, or a hundred stale feature flags nobody dares remove. Debugging here means reading the social and mechanical system, who integrated what, when, against which base, not just the diff in front of you. What follows assumes you own the tools on the instrument panel; this is how you point them at a failure.

How this layer fails.

The characteristic failure modes of team Git workflow, the ones specific to this domain, not generic bugs:
The lost commit. Someone's work is simply gone from the trunk. Almost always the fingerprint of a force push over diverged history, or a bad conflict resolution that silently chose one side and dropped the other. The commit usually still exists in the reflog or a stale remote tracking branch, it was orphaned, not destroyed, but the team experiences it as data loss.
The clean merge that broke the build. No conflict markers, a green looking merge, and a broken trunk. This is the semantic conflict: two changes that don't touch the same lines but break each other's meaning, a function renamed on one branch, a new call to the old name added on another. Git is textual; it cannot see this. It is the single most dangerous failure mode in the whole domain precisely because nothing warns you.
The persistently red trunk. The build has been failing for hours or days and people have started working around it, merging on top of red, ignoring the badge. In trunk based development this is not an inconvenience; it is the core discipline collapsing. Every commit landed on a red trunk compounds the problem and hides which change is actually at fault.
The unreviewable PR. A 2,000 line change that got a rubber stamp "LGTM" because no human could hold it. The bug it contains was never really reviewed; the gate was open. This is a process failure that only surfaces later, as a production incident whose PR "was reviewed."
The long lived branch's merge hell. A branch that drifted from trunk for two weeks now cannot be integrated without days of conflict resolution, and each resolution risks introducing new semantic breaks. The failure was created the day the branch was allowed to live that long; the pain is just deferred and compounded.
Flag combinatorics bugs. A bug that appears only when flag A is on and flag B is off and the user is in cohort C, a path no test exercised because N flags create up to 2 N combinations. The code "works" in every configuration anyone checked and fails in the one nobody did.
The rebase that stranded collaborators. Someone rebased a shared branch, rewriting hashes that teammates had already based work on. Now everyone's local history and the remote disagree, and naive pulls produce duplicated commits and tangled graphs across the whole team.

Notice the through line: nearly every one is a divergence or a coupling problem, two histories, or two changes, that drifted apart or were wrongly assumed independent. That is the lens.

The triage sequence.

When something is wrong with the shared history, the first fifteen minutes have an order, and the order is chosen to answer the cheapest, most disqualifying questions first.
First: read the state, don't act on it. and look at ahead/behind/diverged before touching anything. The most destructive workflow mistakes happen when someone reacts to a rejected push or a weird graph by force pushing or hard resetting before they understand what state they are in. Establish ground truth first. Why first: every subsequent decision depends on knowing whether history diverged, and acting blind is how a recoverable situation becomes real data loss.
Second: is the trunk red, and since when? Look at CI on the trunk before you look at anyone's branch. If the trunk itself is broken, that is the emergency, everything built on top of it is suspect, and individual branch debugging is premature. Find the commit where green turned red. Why second: a red trunk poisons every diagnosis downstream; you cannot trust any branch's CI while its base is broken.
Third: did this merge clean but wrong, or did it conflict? If there were no conflict markers but the build broke, you are hunting a semantic conflict, and the culprit is the interaction between two changes, not either one alone. If it conflicted and someone resolved it, suspect the resolution dropped a side. Why third: this fork determines your entire search strategy, a semantic conflict needs the pair of commits, a bad resolution needs the one merge commit.
Fourth: whose history, and is it shared? Before any repair that rewrites history, determine whether the affected commits are private to one person or already shared. Why fourth: the safe repair for private history (rebase, reset) is catastrophic on shared history, it strands everyone. This question gates whether you can fix it alone or must coordinate.

The order is cheapest and most disqualifying first: you read state before acting (cheap, prevents catastrophe), check the trunk before branches (disqualifies whole subtrees), classify the failure before hunting (picks your tool), and check shared ness before repairing (picks your blast radius).

Localizing the fault.

The core question is always how do I cut the search space in half, and this domain has sharp, specific bisection strategies.
Bisect the commit range for a regression. The canonical move: between a known good and known bad commit turns "which of 300 commits" into a handful of tests, and automates it entirely. This is only fast if commits were atomic and green at each step, a history of thousand line dumps makes each bisect step ambiguous and can point you at the wrong commit. When bisect is unreliable, that unreliability is itself a diagnosis: your history hygiene is the deeper bug.
Bisect the pair, not the commit, for a semantic conflict. A clean merge that broke the build usually breaks because of two commits that were individually green. Standard bisect assumes a single culprit and can mislead you. The move is to test each parent of the merge in isolation, if both parents are green and only the merge is red, you have confirmed a semantic conflict, and now you diff the two changes looking for a shared symbol one renamed and the other still calls.
Bisect the flag space for a combinatoric bug. When a bug appears only in some configurations, hold the code fixed and bisect the flag combinations: toggle one flag at a time from a known good configuration until the bug appears. The flag whose flip reproduces it is your seam.
Narrow "when did the commit vanish" with the reflog and remote tracking branches. A lost commit is rarely destroyed; it is orphaned. The reflog records where branch tips used to point, and a stale snapshot from before someone's force push may still hold the dropped commit. You are bisecting time, not commits, find the last moment the commit was reachable.
Localize a bad conflict resolution by re reading the merge with the base. With diff3 output you can reconstruct what each side intended (base becomes ours, base becomes theirs) and see which intent the resolution silently dropped. The dropped side is your fault.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each.

The semantic conflict (the clean merge heisenbug). Two changes merge with zero markers and break each other, the domain's signature bug, because nothing warns you. You corner it by refusing to trust "no conflicts" as "safe": you test each merge parent in isolation to confirm both were green, then diff the two changes for a shared contract one side changed and the other still depends on (a renamed symbol, a changed signature, an altered invariant). The real fix is upstream, fast CI and small, frequent integration shrink the window in which two changes can silently diverge, so the semantic conflict has less room to form. You cannot make Git see meaning; you can only shorten the fuse.

The lost commit after a force push. A teammate's work is gone from the trunk. You corner it by treating it as orphaned, not deleted: check the reflog for where the tip pointed before the force push, check whether anyone still has a local branch or stale remote tracking snapshot holding the commit, and recover it from there. The lesson you install afterward is that (which refuses to clobber commits the pusher hasn't seen) should have been the only force allowed, and that shared branches should be protected against force push entirely.

The two week branch's merge hell. A long lived branch cannot be integrated without days of conflict resolution, and every resolution risks a new semantic break. You cannot "debug" your way out cleanly, the bug was created by letting it diverge. You corner it by stopping the bleeding first (freeze the branch, rebase or merge trunk in now before it drifts further) and then decomposing the integration into a sequence of small, individually testable merges rather than one heroic all at once resolution. The permanent fix is the discipline that prevents it: collapse branch lifetime toward hours so divergence never accumulates.

The flag combinatorics bug. A failure that only appears in one untested combination of flags and cohorts. You corner it by reconstructing the exact runtime configuration from the incident, which flags were on, which cohort, then reproducing it deterministically by pinning those flags, because the bug is invisible in every other configuration. The deeper fix is inventory hygiene: fewer live flags means fewer combinations, so aggressively retiring stale flags is a debugging investment, not just tidiness.

The stranded team rebase. Someone rebased a shared branch; now everyone's history disagrees with the remote and naive pulls duplicate commits. You corner it by coordinating, not by everyone independently thrashing: agree on the single canonical history, have everyone reset their local branch to it in a controlled way, and communicate clearly so no one force pushes their stale version back over it. This is the same protocol as an intentional shared history rewrite, run in reverse to clean up an accidental one.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The merge is broken" becomes blaming the merge. A clean merge that breaks the build was almost never caused by the merge mechanics; it was caused by two changes that were semantically incompatible before they ever met. Staring at the merge commit for a bug in its logic wastes the first hour. Look at the two parents' interaction, not the merge itself.
"My push was rejected, Git is broken" becomes force pushing. A rejected push is Git correctly protecting a teammate's commit you haven't seen. The reflexive "fix" is what actually causes the lost commit incident three paragraphs up. The rejection is the system working, not failing.
"The conflict is resolved, no markers left" becomes shipping it. "No markers" means the text is reconciled, never that the result is correct. Treating marker absence as done is exactly how a resolution that dropped a real change sails through. The only valid definition of resolved is builds and passes tests.
"CI is flaky, just re run it" becomes ignoring a real intermittent bug. Sometimes the red is flake, but "flaky" is also the label teams slap on a genuine race or ordering bug they don't want to investigate. A test that fails intermittently on the trunk can be a real defect hiding behind the flake excuse, and it will also silently corrupt any bisect you run through that range.
"This engineer keeps causing conflicts" becomes blaming the person. Chronic conflicts are usually a structural signal, branches living too long, batches too large, no fast CI, not an individual's carelessness. The workflow is leaking; the person is just where it happens to surface.
"The trunk is red because of the last commit" becomes reverting the last commit. On a trunk that's been red for a while, the last commit is often just the newest thing piled on top of an earlier break. Find where green actually turned red before you revert anything.

When to stop debugging.

The staff level judgment is knowing when root causing is the wrong use of the next hour, when you should stabilize first and diagnose later.

Mitigate first when the trunk is red and blocking the team. A broken trunk stops everyone, and every commit landed on top compounds the mess. The move is to get the trunk green now, revert the offending merge, or roll forward with a trivial fix if one is obvious and safe, and root cause afterward, off the critical path. Reverting to restore green is not giving up on the diagnosis; it is buying the whole team back their ability to work while you investigate calmly.

Rollback first when a flagged rollout is misbehaving in production. This is where feature flags earn their keep: if a gradual rollout is causing incidents, flip the kill switch before you debug. You have decoupled deploy from release precisely so that mitigation is a config change, not a redeploy. Turn it off, stabilize, then diagnose the disabled code path at your leisure.

Stop and coordinate, don't solo repair, when shared history is tangled. If the fix requires rewriting history that other people share, the failure mode of "just fix it quietly" is stranding the whole team. Stop, communicate, and run it as a coordinated operation, everyone pauses, one person repairs and force pushes with, everyone re syncs together. The debugging can wait; the coordination cannot.

How you preserve evidence while stabilizing. Mitigating must not destroy the forensic trail. Before you revert or reset, capture the failing state: note the exact commit hashes involved, the reflog entries, the CI logs, and the flag configuration at the time of failure. A revert is itself a recorded commit, so the original bad merge remains in history to bisect later, that is a feature. The rule is that stabilization and investigation are sequential, not exclusive: you restore the team's ability to work, and you keep enough breadcrumbs that the calm post incident diagnosis is still possible.

The meta skill: a staff engineer separates stopping the bleeding from understanding the wound. Under pressure, less experienced engineers conflate them and try to root cause while the team is blocked and production is degraded. You stabilize first, with the discipline to preserve evidence, and you do the real diagnosis once the clock is no longer against you.

See also.
Tools, the instrument panel these debugging moves reach for
Concepts ladder, the underlying model, rung by rung
L05: resolving conflicts at team scale, where semantic conflicts get their full treatment
L09: investigating and recovering shared history, bisect, blame, and safe rewrites in depth
cicd pipelines, the fast, trusted CI that most of this debugging depends on
debugging, general systematic debugging discipline this specializes
incident response, the mitigate first, preserve evidence posture at full scale


Part 16. Tools.

Git Workflow: Tools.
The staff engineer's instrument panel for keeping a team's shared history clean, the commands, platform controls, and habits you reach for when integration is on fire, and the ones you wire up before it is.

This is not a tour of Git the tool, that is the prerequisite git guide. This is the workflow layer: the instruments you use to keep many people's history reconcilable, reviewable, and recoverable. Half of these are git subcommands; the other half are platform controls (branch protection, required checks, CODEOWNERS) and process instruments (the PR itself, the flag dashboard, the CI status page). A staff engineer treats all of them as one panel, because in a real team the bug is rarely "the command failed", it is "two humans' work collided in a way nobody noticed until production."

The toolbox at a glance.

Core tools, deeply.

Remote tracking branches and.

What it is. is not the remote, it is your local snapshot of where the remote was at your last fetch. refreshes that snapshot without touching your working branch. This is the single most under used instrument on the panel, because most people only ever (fetch and integrate in one motion) and therefore never get a chance to look before they leap.

How a staff engineer actually uses it. You fetch constantly and integrate deliberately as two separate acts. Before a rebase, you fetch so you are replaying onto the actual latest trunk, not a stale idea of it. After a rejected push, you fetch and then read the ahead/behind/diverged state before deciding whether to rebase, merge, or stop and talk to someone. The tutorial teaches pull; the staff move is to decouple seeing the team's work from combining it with yours, so you never blindly merge surprises into your branch.

One power move. When a push is rejected, fetch and compare the two tips explicitly, look at what commits the remote has that you don't, and what you have that it doesn't, before integrating. Divergence you can see is divergence you can reason about; divergence you paper over with a reflexive pull is how a teammate's commit quietly vanishes into a bad merge.

Blind spot. It tells you nothing about semantic compatibility. Two branches can be perfectly in sync textually and still be about to break each other's code. Fetch shows you topology, never meaning., patch mode staging.

What it is. Interactive staging that lets you pick individual hunks (or split them further) so one dirty working tree becomes several separately committed logical changes.

How a staff engineer actually uses it. Not as a tidiness ritual but as the mechanism that makes every downstream tool work. Atomic commits are what let be a scalpel, what let pin a bug to one meaningful change, and what let a reviewer actually hold a PR in their head. You reach for at the end of an exploratory session where the code arrived tangled, and you carve it into the commits you wish you'd written in order, each one buildable on its own.

One power move. Before opening a PR, replay your own history as a stranger would read it: if two commits only make sense together, squash them; if one commit does two things, split it with. You are optimizing the reviewer's reading experience, not your own convenience.

Blind spot. It cannot verify that each carved commit actually builds, it only stages text. A clean looking split can still hide a commit that doesn't compile in isolation, which silently sabotages a future bisect. You have to check buildability yourself.

Rebase versus merge for keeping current.

What they are. Two ways to close the divergence between your branch and a moving trunk. Rebase replays your commits on top of the latest trunk (linear history, rewritten hashes). Merge pulls the trunk into your branch (true topology preserved, a merge commit added, hashes untouched).

How a staff engineer actually uses them. As a governed choice, not a taste. The decisive rule: rebase only what is still private; merge once it is shared. Rewriting hashes on a branch a teammate has already based work on strands them, the same danger as rewriting shared history, in miniature. So you rebase freely while a branch is yours alone, and the moment someone else is building on it, you switch to merge. You also know your team's house standard for updating branches and you follow it, because a mixed team where half rebase and half merge produces a history nobody can read.

One power move. For your own local cleanup you can rebase; for integrating the team's movement into a branch others touch, merge. Keeping those two purposes distinct is what separates a clean private history from a corrupted shared one.

Blind spot. Neither operation surfaces semantic conflicts. A rebase that replays with zero conflict markers can still produce a branch that fails CI, because the trunk changed a contract your commits still assume.

The diff3 conflict style and.

What they are. diff3 adds the merge base to conflict markers, so instead of just "ours vs. theirs" you see the common ancestor both sides diverged from. records how you resolved a specific conflict and replays that resolution automatically if the same conflict reappears.

How a staff engineer actually uses them. You turn diff3 on permanently and never resolve a non trivial conflict without it, because it converts resolution from guessing which side to keep into reasoning about what each side intended. Seeing the base lets you reconstruct a resolution that honors both changes rather than arbitrarily deleting one. rerere you enable on long lived or repeatedly rebased branches, where the same conflict surfaces every time you re sync, you solve it once, thoughtfully, and let Git replay it.

One power move. In a hairy three way conflict, read each hunk out loud as base becomes ours and base becomes theirs, two independent edits to a shared starting point, and build a resolution that applies both. That framing catches the cases where naively picking a side would silently drop a real change.

Blind spot. Both are strictly textual. rerere will happily replay a resolution that is now semantically wrong because the surrounding code moved on, and diff3 shows you text, never whether the merged result actually works. "No markers left" is never the same as "resolved."

The Pull Request.

What it is. The near universal gate through which any change enters a shared branch: a self contained diff (head branch against base branch, computed at the merge base) reviewed by a human and verified by automation before it lands.

How a staff engineer actually uses it. The lever they pull hardest is size. A small PR gets a real review in minutes; a 2,000 line PR gets a reflexive "LGTM" because no human can actually hold it, which defeats the entire point of the gate. So staff engineers design work to be reviewable, decomposing a big feature into a sequence of small, independently shippable PRs before writing a line, and treat the PR description as the place to supply what the diff cannot: the why, the approach, the risks, how to test it.

One power move. Sequence a large feature as a stack of small PRs each of which is safe to ship alone, and state the merge order and one line rationale up front. You have turned one unreviewable blob into a series of legible decisions.

Blind spot. A PR shows the diff, not the system. It cannot reveal a semantic conflict with a change that merged onto the base an hour ago, and it cannot tell you whether the feature is a good idea. Green checks and an approval are necessary, not sufficient.

CI status checks.

What it is. The automated build and test run whose pass/fail is the real answer to "is the trunk still releasable with this change." In trunk based development it is not a nicety, it is the load bearing beam.

How a staff engineer actually uses it. They move integration risk from a rare, huge, manual merge to a constant, tiny, automated check, and that trade only works if the check is fast and trusted enough that people keep the trunk green rather than routing around a flaky, slow pipeline. So a staff engineer treats CI speed and reliability as first class workflow concerns, because a CI suite people have learned to ignore is worse than none: it launders broken commits with a green badge.

One power move. Make the check that gates merge both fast and trustworthy, if it flakes, fix the flake as a priority one problem, because every ignored red is a crack the next semantic conflict walks through.

Blind spot. CI only catches what it tests. The semantic conflict that no test covers merges green. Coverage of the integration seams, not just unit internals, is what actually closes that gap.

Feature flags.

What it is. A runtime conditional, controlled from outside the code (config, a flag service, a dashboard), that decides whether a code path is live, decoupling deploying code from releasing a feature.

How a staff engineer actually uses it. As the thing that lets incomplete work live on the trunk instead of on a long lived branch: merge it behind an off flag (it ships dark), then enable for internal users, then a percentage, then everyone, with a kill switch ready, all without another deploy. Crucially, they track the category of every flag, because lifespans differ by an order of magnitude: a release toggle should die within days of full rollout, an ops kill switch may live for years by design, an experiment toggle dies with the experiment. (The deeper treatment lives in the feature flags and entitlements guide.)

One power move. Write the cleanup step into the rollout plan at creation time, name who removes the flag and when, so the flag is inventory with an expiry date, not permanent debris. Stale flags are the tax teams pay for skipping this.

Blind spot. Flags multiply paths: N live flags create up to 2 N combinations no suite fully tests. The tool that saves you from long lived branches quietly hands you a combinatorial testing problem instead.

and log forensics (blame, log archaeology).

What they are. binary searches a commit range between a known good and known bad point to isolate the single commit that introduced a regression; automates the testing so the whole hunt is hands off. and log reading recover the why behind an existing line.

How a staff engineer actually uses them. Bisect turns "which of three hundred commits broke this" from a hopeless linear slog into a handful of tests. But its speed is bought upstream: it only works if commits were atomic and the build stayed green at each one, a history of thousand line dumps and broken intermediate states makes bisect useless or actively misleading. Blame they use before changing unfamiliar code, to recover the reason a workaround exists so they don't delete a fix whose rationale was forgotten.

One power move. Write a one line reproduction script and hand it to, you get the culprit commit while you get coffee, and the script doubles as the regression test you were going to need anyway.

Blind spot. Bisect assumes the range is linearly testable and the failure is deterministic. A flaky or intermittent bug fools the binary search into blaming the wrong commit, and a bug that predates your "good" marker is invisible to it.

Platform guardrails: branch protection, required checks, required reviews, CODEOWNERS.

What they are. The controls your hosting platform offers to encode the workflow: protected branches that refuse direct pushes, required status checks that block merge until CI is green, required reviews that block merge until a human approves, and CODEOWNERS that routes review of specific paths to the people who own them.

How a staff engineer actually uses them. As the mechanism that makes the workflow survive without depending on everyone remembering it. Conventions written in a wiki decay; guardrails encoded in the platform do not. A staff engineer's instinct on any recurring "someone forgot to X" is to ask whether X can become a required check rather than a reminder.

One power move. Turn every rule people keep breaking by accident into a guardrail, a required check, a protected branch, an owned path, so the workflow enforces itself and code review can spend its attention on judgment instead of policing.

Blind spot. Guardrails encode policy, not wisdom. They can require an approval but not a good one; they can require green CI but not meaningful tests. Over tighten them and you get theater, rubber stamp approvals and gamed checks, that looks like rigor and isn't.

Choosing under pressure.

"My push was rejected." Do not reach for. Fetch first, then read the ahead/behind/diverged state. If you are simply behind, integrate (rebase if private, merge if shared) and push. If you have diverged, look at exactly which commits each side has before integrating, so you reconcile without dropping anyone's work. Force push is never the answer to a routine rejection.

"There's a merge conflict." Reach for diff3 markers and resolve by reasoning about base/ours/theirs, not by deleting until it compiles. Then, non negotiably, build and run the tests, because "no markers left" is not "resolved." If the same conflict keeps recurring across rebases, turn on rerere so you only decide it once.

"A regression appeared and nobody knows the cause." Reach for, ideally with a reproduction script, to pin the introducing commit logarithmically. If bisect blames something implausible, suspect a flaky bug or a semantic conflict that CI didn't cover, and widen your good/bad markers.

"This feature is too big to land safely." Reach for the decomposition instruments before any Git command: a stack of small PRs, branch by abstraction on the trunk, and a feature flag to hide the incomplete parts. The mistake is reaching for a long lived branch, the tool that feels safe and is actually the one that manufactures merge hell.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation, the tools that save you have to be wired up before the emergency, when nobody is panicking. Configure these up front:
Turn on diff3 conflict style globally, now. The first time you need the merge base is mid conflict, and that is exactly when you cannot afford to be reconfiguring Git. Set it once and every future conflict is easier to reason about.
Enable before the long rebase, not during it. It can only replay resolutions it recorded while enabled, so switching it on after the conflicts start buys you nothing on this round.
Encode the workflow in platform guardrails before you rely on it. Protected trunk, required CI checks, required reviews, CODEOWNERS on the paths that need domain eyes. Every rule that lives only in a wiki is a rule that will be forgotten under deadline pressure; every rule that is a required check enforces itself.
Make CI fast and trustworthy before you go trunk based. Trunk based development without fast, reliable CI is a broken trunk. If the pipeline is slow or flaky before you adopt daily integration, adopting it just spreads the pain. Fix CI first; it is the precondition, not a detail.
Establish the flag lifecycle before you have a hundred flags. Agree on categories and default lifespans, and make "remove the flag" a tracked task at creation, so flag debt never compounds into a codebase nobody can reason about.
Standardize commit and PR conventions in writing before the team grows. Small PR norms and imperative commit messages are cheap to adopt at five engineers and brutal to retrofit at fifty, when the history is already an unreadable pile.

The pattern across all of these: the calm, deliberate five minutes you spend configuring a tool today is worth an hour of it during an outage, when you have neither the calm nor the five minutes.

See also.
Debugging at staff level, when the workflow itself goes wrong, and how to corner it
The concepts ladder, the route up, rung by rung
git, the prerequisite tool guide (commits, branches, merge, rebase, reflog)
cicd pipelines, the CI that trunk based development leans its whole weight on
code review, the human half of the integration gate


Part 17. Dictionary.

Git Workflow & Trunk Based Development, Integrating Cleanly With a Team, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English and sorted roughly alphabetically.
Ahead/behind/diverged: Describes the relationship between a local branch and its remote tracking counterpart. "Ahead" means your local branch has commits the remote does not yet have. "Behind" means the remote has commits your local branch is missing. "Diverged" means both are true simultaneously, each side has commits the other lacks, so a simple fast forward is impossible.
Atomic commit: A commit that encapsulates exactly one logical change, the smallest unit of work that is coherent on its own, leaves the codebase in a working state, and can be understood, reviewed, or reverted without touching anything else. Atomicity is what makes bisect reliable and blame meaningful.
Base branch: The branch a pull request targets for merging, usually main or trunk. The base branch defines which history the new work will be appended to, and it is the reference point for generating the diff shown in the PR.
Binary search (in bisect): The algorithm applies to find a bad commit. Given a known good and a known bad commit, bisect checks out the midpoint, you mark it good or bad, and bisect halves the search space again. This means a regression hiding in thousands of commits is found in roughly a dozen steps rather than thousands.
Branch by abstraction: A technique for making large, long lived changes on trunk without a long lived feature branch. You introduce an abstraction layer (an interface or seam) over the old code, incrementally migrate callers to the new implementation behind that seam, then remove the old code, all in small commits that land on trunk and stay green throughout.
Branch lifetime: How long a branch lives before it is merged back into the integration branch. Short lived branches (hours to a day or two) are the hallmark of trunk based development; long lived branches (days to weeks) characterize Git Flow feature branches and carry higher merge conflict risk.
Branch update strategy: The choice between rebasing your branch onto the latest base branch versus merging the base branch into your branch to keep it current. Each produces different history shapes and different conflict resolution experiences; the choice is a real trade off, not a style preference.
Branching model: The named, documented set of rules that govern how branches are created, named, merged, and deleted in a repository. Examples include Git Flow, GitHub Flow, and trunk based development. A branching model is a policy, not a Git feature.
Build green definition of resolved: The standard that a conflict is not truly resolved until the build (compilation, lint, and tests) passes, not merely when conflict markers are removed. Git only verifies that markers are gone; "green build" is the team's definition of correctness.
Canary release: A progressive rollout strategy where a new version is deployed to a small slice of production traffic or users first, monitored for errors or regressions, and then expanded if the metrics look healthy. The name comes from the historical use of canaries in coal mines as early warning systems.
Chesterton's fence: The principle that you should not remove (or rewrite) something until you understand why it was put there. In a git context, and the commit body of the original change are the tools you use to understand why code exists before you touch it.
CI gate: An automated check, typically a continuous integration pipeline, that must pass before a pull request can be merged. A CI gate enforces the team's definition of "green" and prevents broken code from landing on the integration branch.
CODEOWNERS: A file (typically on GitHub) that maps file paths or glob patterns to the team members or groups who own them. When a PR touches an owned path, those owners are automatically added as required reviewers.
Commit body: The optional text that follows the blank line after a commit's subject line. The body is where you explain why the change was made, the reasoning, the context, the alternatives considered, rather than describing what the diff already shows. A good body is a gift to the future reader using.
Commit convention: A team agreement on commit message format, often a named standard such as Conventional Commits (, etc.). Conventions make changelogs automatable and history scannable at a glance.
Commit message: The full text attached to a commit, consisting of a required subject line and an optional blank line followed by a body. The message is the primary human readable record of intent in the repository's history.
Conflict markers: The, and delimiters Git inserts into a file when it cannot automatically merge two sets of changes. Everything between and is your version ("ours"); everything between and is the incoming version ("theirs"). With diff3 style a third section shows the common ancestor ("base").
Continuous integration: The practice of integrating code changes into a shared branch frequently, ideally multiple times per day, and running automated builds and tests on every integration. CI catches breakage while the context is still fresh and prevents long lived divergence between developers.
Dark launch / ship dark: Deploying code to production so that it runs (or at minimum is present in the binary) but is invisible to users because it is behind a feature flag that is off. Dark launches let you validate infrastructure, performance, or correctness in the real environment before any user ever sees the feature.
Deploy vs release: Two distinct events. Deploy means putting new code onto production servers. Release means making a feature visible and available to users. Trunk based development with feature flags decouples these: you can deploy daily while releasing only when the product is ready.
Develop branch: In Git Flow, the long lived integration branch that sits between main (which tracks production releases) and individual feature branches. Feature branches merge into develop; develop merges into main only at release time. Not present in simpler models like GitHub Flow or trunk based development.
diff3 / zdiff3 conflict style: A Git configuration option ( or zdiff3) that adds a third section to conflict markers showing the common ancestor (base) state. Seeing what both sides started from is usually the fastest way to understand what each side intended and how to combine them correctly. zdiff3 is a newer variant that collapses hunks that did not actually conflict.
Divergence: The state where two branches (or a local branch and its remote) have each accumulated commits the other lacks, meaning their histories have forked from a common ancestor. A diverged pair cannot be reconciled with a fast forward; it requires either a merge commit or a rebase.
Draft pull request: A pull request explicitly marked as not yet ready for review or merge. Draft PRs allow early visibility, CI feedback, and async discussion without signalling that the author wants a full review. Most platforms block merging a draft without explicit promotion to "ready."
Experiment toggle: A feature flag used to run A/B tests or multivariate experiments, routing different user cohorts to different code paths and measuring the outcome. Unlike release toggles, experiment toggles are designed to be short lived and data driven.
Fast forward: A merge that simply moves a branch pointer forward along a linear chain of commits, because the target branch has no commits that diverged from the source. No merge commit is created. A fast forward is only possible when the base branch has not advanced since the feature branch was created (or was rebased to the tip).
Feature flag / feature toggle: A conditional in code that gates a feature behind a runtime configuration value, allowing the feature to be enabled or disabled without a deployment. The term "feature flag" and "feature toggle" are used interchangeably; sub types include release toggles, experiment toggles, ops toggles, kill switches, and permissioning toggles.
Fetch: The Git operation that downloads objects and ref updates from a remote into your local repository without modifying your working tree or current branch. After a fetch, remote tracking branches (e.g. ) are updated; you decide separately whether to merge or rebase.
Flag debt: The accumulated cost of feature flags that have outlived their intended lifespan, flags whose conditions are spread across the codebase, whose intended state (on or off) is unclear, and whose removal requires understanding a tangled history. Flag debt is technical debt of a specific kind.
Flag inventory: The complete list of feature flags currently present in a codebase, along with their state, owner, and intended lifespan. Managing flag inventory is the operational discipline that prevents flag debt from accumulating invisibly.
Flag lifespan: The planned duration a feature flag is expected to exist before being removed. Release toggles should be short lived (weeks); ops toggles and kill switches may be permanent by design. Assigning a lifespan at creation time is the primary tool for keeping flag inventory clean.
force with lease: A safer alternative to that rejects the push if the remote ref has been updated since your last fetch. This prevents you from accidentally overwriting commits pushed by a teammate while you were rebasing. Always prefer over on shared branches.
git add p (patch mode): An interactive mode that splits the working tree changes in a file into hunks and asks you to stage, skip, or manually edit each one. Patch mode is the primary tool for crafting atomic commits from a messy working tree without discarding any work.
git bisect: A Git subcommand that uses binary search to find the commit that introduced a regression. You mark a known good and a known bad commit; bisect checks out the midpoint for you to test; you mark it good or bad; repeat until the culprit is isolated. automates the testing step.
bisect run: An extension of that accepts a shell script or command as the test oracle. Git runs the script at each bisect step and uses its exit code (zero = good, non zero = bad) to drive the search automatically, requiring no manual intervention per step.
git blame: A Git command that annotates every line of a file with the commit SHA, author, and date of the last change to that line. Used primarily to find the commit (and its body) that explains why a line of code exists in its current form, not merely who wrote it.
git rerere: "Reuse recorded resolution." When enabled, Git records how you resolved each conflict. If the same conflict recurs, common when rebasing a long lived branch repeatedly, Git replays the recorded resolution automatically, saving repeated manual work.
Git Flow: A branching model with two permanent branches (main and develop) and three types of short lived branches (, ). Suited to projects with discrete version releases and longer integration cycles; less suited to continuous deployment or small teams moving fast.
GitHub Flow: A lightweight branching model where main is always deployable and all work happens on short lived feature branches that are opened as PRs and merged directly into main when approved. Popularized by GitHub; simpler than Git Flow and works well for teams deploying continuously.
GitLab Flow: A branching model that extends GitHub Flow with optional environment branches (staging, production) or release branches, providing a promotion path for teams that do not deploy main directly to production on every merge.
Green build: A CI pipeline run in which all required automated checks, compilation, lint, unit tests, integration tests, and any other configured steps, pass. "Green" is the team's agreed upon threshold for a change being safe to merge.
Guardrails: Platform level or tooling level enforcements that make workflow rules automatic rather than relying on human memory. Examples include protected branches, required status checks, CODEOWNERS, and merge policies configured in the repository host.
Head branch: The branch being merged from in a pull request, the branch that contains the new work. Contrasted with the base branch, which is the branch being merged into.
History rewrite: Any operation that changes commit SHAs that have already been pushed to a shared remote, rebases, amends, interactive rebases, filter branch, or git filter repo runs on public commits. History rewrites on shared branches force everyone else to reconcile their local copies and should be treated as coordinated, last resort operations.
Hotfix branch: In Git Flow, a short lived branch cut directly from main (the production branch) to patch a critical bug. Hotfix branches bypass develop to allow fast production fixes; they are merged back into both main and develop when complete.
Hunk: A contiguous block of changed lines within a diff. presents changes as hunks; you can stage, skip, split, or manually edit each hunk to compose precise atomic commits.
Imperative mood: The grammatical form used for commit subject lines: "Add login validation," not "Added login validation" or "Adds login validation." The convention mirrors Git's own generated messages ("Merge branch.") and reads as a command applied to the codebase.
Integration branch: The shared branch that all developers target with their pull requests, commonly main, trunk, or develop. The integration branch is the authoritative shared history; its health determines whether the team can deploy at any moment.
Integration frequency: How often a developer's in progress work is merged into the shared integration branch. High integration frequency (daily or more) is the core discipline of continuous integration and trunk based development; low frequency is the root cause of large, painful merges.
Kill switch: A feature flag whose sole purpose is to turn off a feature instantly in production if it causes an incident, no gradual rollout, no experiment, just an emergency off switch. Kill switches are typically permanent flags and should be low latency to evaluate.
Linear history: A commit graph with no merge commits, every commit is a direct ancestor of the next. Linear history is produced by rebase and merge or squash merge policies. It is easier to bisect and read with but loses the parallelism information that merge commits record.
LGTM: "Looks good to me." Shorthand used in pull request review comments or approvals to signal that the reviewer approves the change. In many workflows, a set number of LGTM approvals is a required gate before merge.
Merge: The Git operation that combines the histories of two branches. A true merge produces a merge commit with two parents; a fast forward merge simply moves the pointer. Merging preserves the full topology of parallel development in the commit graph.
Merge base: The most recent common ancestor commit of two branches, the point at which their histories last diverged. Git uses the merge base to compute what each side changed independently, which is the foundation for three way merge and rebase.
Merge commit: A commit with two (or more) parent commits, produced by a non fast forward merge. Merge commits record the fact that two lines of development were joined at a specific point; they are visible in the graph as branch and rejoin nodes.
Merge conflict: The situation where Git cannot automatically reconcile changes from two branches because both sides modified the same region of a file (or one deleted a file the other modified). Git pauses the merge and requires a human to resolve the conflict before the operation can complete.
Merge policy: The rule a team enforces for how PRs are merged, merge commit, squash merge, or rebase and merge. Merge policy is the primary knob controlling whether the shared branch has a linear or graph history and how granular individual commits are.
Mergetool: A program or editor integration that presents the ours/base/theirs sections of a conflict side by side, letting you resolve conflicts visually rather than editing raw conflict markers. Examples include vimdiff, VS Code's merge editor, and IntelliJ's three way diff view.
Migration path: In branch by abstraction, the sequence of steps that moves callers from the old implementation to the new one incrementally, each step landing on trunk and staying green. Planning the migration path before starting is what keeps a large change from becoming a big bang rewrite.
Monorepo: A repository that contains multiple projects, services, or packages. Monorepos centralize history and make cross cutting changes atomic but require more sophisticated CI and ownership tooling (such as CODEOWNERS and path scoped CI) to stay manageable at scale.
Non fast forward rejection: The error Git returns when you attempt to push to a remote branch whose tip has advanced beyond your local copy. Git refuses because accepting the push would silently discard the remote commits. The fix is to fetch, reconcile, and re push.
Ops toggle: A feature flag controlled by operators or on call engineers to adjust system behavior at runtime, throttle a subsystem, disable an expensive query, or change a timeout, without a code deployment. Ops toggles are typically long lived or permanent.
Origin: The conventional name for the primary remote of a cloned repository. origin is set automatically by; it is just a name, but most tooling defaults to it. A repository can have multiple remotes with different names.
Orphaned commit: A commit that is no longer reachable from any branch, tag, or other ref. Orphaned commits occur after a rebase or reset moves a branch pointer. Git's garbage collector eventually deletes orphaned commits; the reflog preserves them temporarily.
ours / theirs: The two sides of a conflict as Git labels them. In a merge, "ours" is the branch you are merging into (the current HEAD) and "theirs" is the branch being merged in. In a rebase, the labels swap: "ours" is the branch being rebased onto (the upstream) and "theirs" is the commit being replayed. This inversion trips up experienced developers.
Permissioning toggle: A feature flag that gates a feature by user identity, role, or account attributes, showing a feature to beta users, internal staff, or specific customers while keeping it off for everyone else. Also called an entitlement flag or user targeting flag.
Pickaxe (log S/ G): A search mode that finds commits where the count of a given string changed (, the true pickaxe) or where a line matching a regex was added or removed. Useful for tracing when a specific function, constant, or call site was introduced or removed across history.
Polyrepo: An architecture where each service or project lives in its own repository. Polyrepos give teams independent deploy cadences and clear ownership boundaries but make cross cutting changes more complex, requiring coordinated PRs across multiple repositories.
Progressive / percentage rollout: A feature flag strategy that enables a feature for an incrementally growing percentage of users, for example, 1%, then 5%, then 25%, then 100%, monitoring health metrics at each stage before expanding. Limits blast radius if a problem emerges.
Protected branch: A repository setting that restricts who can push directly to a branch and what must be true before a merge is allowed. Common protections include requiring passing CI, requiring approved reviews, and blocking force pushes. The primary guardrail for keeping the integration branch healthy.
Pull: The Git operation that fetches from a remote and then immediately merges (or, with, rebases) the remote tracking branch into your current branch. is a convenience shorthand for fetch + integrate; understanding the two steps separately prevents surprises.
Pull request / merge request: A platform level object (not a Git concept) that proposes merging a head branch into a base branch, surfaces the diff for review, collects comments and approvals, and enforces CI gates before merging. GitHub and Bitbucket call it a pull request; GitLab calls it a merge request.
Push: The Git operation that sends your local branch's commits to a remote, advancing the remote's ref. A push is rejected if it is non fast forward (the remote has commits you lack), requiring you to fetch and reconcile first.
Rebase: An operation that replays a sequence of commits onto a new base commit, producing new (rewritten) commits with the same changes but different SHAs and a different parent. Rebase produces linear history and avoids merge commits but rewrites history, making it dangerous on commits already pushed to a shared branch.
Rebase and merge: A PR merge strategy that replays the head branch's commits one by one onto the tip of the base branch and then fast forwards, producing linear history without a merge commit. Each original commit is rewritten (new SHA) but kept individually, unlike squash merge which collapses them into one.
Release branch: In Git Flow (and GitLab Flow), a branch cut from develop when a release is being stabilized. Only bug fixes are committed to the release branch; when stable, it merges into both main and develop. Absent in trunk based development and GitHub Flow.
Release cadence: How frequently a team ships software to users. Cadence is a key input to branching model choice: teams shipping multiple times per day tend toward trunk based development; teams shipping versioned releases tend toward Git Flow or release branch models.
Release toggle: A feature flag used to hide an in progress or finished feature from users until the team decides to release it. Release toggles decouple deploy from release and are intended to be short lived, removed once the feature is fully rolled out.
Releasable trunk: The property that the main/trunk branch is always in a state that could be deployed to production. Releasability is the central invariant of trunk based development; it is maintained through small batches, required CI gates, and feature flags that keep unfinished work dark.
Remote: A named reference to another Git repository, typically hosted on a server. Remotes allow you to fetch from and push to other copies of the repository. The most common remote is origin, but a repository can reference many remotes (e.g., upstream for a fork's source).
Remote tracking branch: A local reference that records the last known state of a branch on a remote, named as (e.g., ). Remote tracking branches are updated by fetch but are read only; you do not commit directly to them.
Required review: A protected branch rule requiring that one or more humans approve a pull request before it can be merged. Often combined with CODEOWNERS to ensure that the right people, not just any approver, have signed off on changes to sensitive paths.
Required status check: A protected branch rule that prevents merging a pull request until a specific CI check (or set of checks) has passed. Required status checks are the automated half of the merge gate; required reviews are the human half.
Revert: A Git operation that creates a new commit that undoes the changes introduced by a previous commit, without rewriting history. Revert is the safe way to undo work on a shared branch; it is the opposite of cherry pick and leaves a clear audit trail.
Semantic conflict: A class of problem where two changes merge cleanly at the textual level, Git produces no conflict markers, but the combined result is logically broken. For example, one branch renames a function while another adds a call to the old name; the merge succeeds but the build fails. CI is the primary defense.
Short lived branch: A branch that is opened, developed, and merged within a short window, typically hours to one or two days in trunk based development. Short lived branches minimize merge conflicts and integration risk by keeping divergence small.
Small batch: A change sized so that it can be understood, reviewed, and merged in a single short session, typically touching one concern, one service, or one layer. Small batches are the delivery unit of trunk based development; they are what makes daily integration tractable.
Squash merge: A PR merge strategy that collapses all commits on the head branch into a single new commit on the base branch, discarding the original commit sequence. Produces a clean linear history at the cost of losing the granular commit story of the branch.
Stacked PRs: A workflow where PR B is based on PR A, which is based on PR C, forming a chain of dependent pull requests, each reviewed and merged in order. Stacked PRs allow incremental review of large changes without waiting for the entire chain to be ready, but require tooling or discipline to rebase cleanly when an earlier PR changes.
Staging area / index: Git's holding area between the working tree and the commit history. Changes must be explicitly staged (added to the index) before a commit captures them. The staging area is what makes possible, you can stage part of your working tree changes.
Subject line: The first line of a commit message, 50 characters or fewer by convention, written in the imperative mood, with no trailing period. The subject line is what appears in, GitHub PR lists, and most tooling; it must stand alone as a self contained summary.
Textual conflict: A conflict that Git surfaces with conflict markers because both sides modified the same lines. Textual conflicts are the visible kind; they must be resolved before the merge or rebase can complete. Contrast with semantic conflicts, which are invisible to Git.
Trunk: The single shared integration branch in trunk based development, usually named main or master. All developers integrate their work here frequently; trunk is the definitive version of the codebase and must be kept releasable at all times.
Trunk based development: A branching strategy where all developers integrate into a single shared branch (trunk) at least once per day, branches are short lived, and the trunk is kept perpetually releasable. Feature flags handle work that is not yet ready to expose to users.
Upstream: In the context of a fork, the original repository that your fork was derived from, typically added as a remote named upstream so you can pull in changes from the source project. More loosely, "upstream" means the branch or repository that yours is derived from or tracks.
Working tree: The actual files on disk that you edit, the checkout of a particular commit, plus any uncommitted modifications. The working tree is distinct from the staging area (index) and the commit history; shows the relationship among all three.
