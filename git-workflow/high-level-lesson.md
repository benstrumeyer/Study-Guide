# Git Workflow & Trunk-Based Development — Integrating Cleanly With a Team

Most teams do not have a Git problem; they have a Git *workflow* problem. The commands work fine — what breaks is how a group of people share one history without trampling each other, without week-long merge nightmares, and without producing a log nobody can read. This lesson assumes you already know Git the tool (commits, branches, merge, rebase, reflog). It climbs from the everyday push/pull loop up to designing a complete workflow for a team, treating branching strategy, commit hygiene, feature flags, and conflict resolution as the social and engineering systems they actually are.

By the end you will be able to: reconcile your work with a moving shared history without panic; write commits and PRs that function as real communication and real review, not rubber stamps; keep a branch current and resolve conflicts — including the invisible semantic kind Git cannot see; diagnose and choose a branching model for a team's real constraints; run trunk-based development for real, including landing large work safely with feature flags; investigate and, when truly necessary, repair shared history; and design a complete Git workflow — branching model, merge policy, conventions, guardrails — fitted to a team, with a realistic migration path off whatever is broken today.

**How to use this lesson:** Read it top to bottom once — each level builds directly on the one before it, and later levels lean hard on vocabulary and reasoning from earlier ones. After that, use it as a reference: jump to the level that matches whatever problem you're facing, and use the glossary for quick term lookups. Ask questions out loud as you go; this is designed for spoken back-and-forth.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | The shared repository loop — pull, commit, push without stepping on anyone |
| 2 | Beginner | The commit as a message to strangers — atomic commits and hygiene |
| 3 | Novice | Pull requests as the integration gate — reviewable units of work |
| 4 | Novice | Keeping a branch current — rebase-to-update vs. merge-from-main |
| 5 | Intermediate | Resolving conflicts at team scale — semantic, not just textual |
| 6 | Intermediate | The branching-strategy landscape — Git-Flow, GitHub Flow, trunk-based |
| 7 | Advanced | Trunk-based development in practice — small batches and continuous integration |
| 8 | Advanced | Feature flags — decoupling deploy from release |
| 9 | Expert | Investigating and recovering shared history — bisect, blame, safe rewrites |
| 10 | Master | Designing the workflow — fitting strategy, policy, and guardrails to the team |

---

## Level 1 — The Shared Repository Loop: Pull, Commit, Push Without Stepping on Anyone

**Capability:** Explain to a teammate why their push was rejected and walk them through resolving it without panic.

**Concepts in this cluster:** remote and remote-tracking branches, `git fetch` vs. `git pull`, non-fast-forward rejection, ahead/behind/diverged.

### Teaching

A shared repository is not a backup of your laptop — it is a meeting point where your local history and a remote history that other people are also changing must be explicitly reconciled. Git does not merge changes automatically in real time the way a live collaborative doc does; it forces reconciliation onto your own machine, on your own terms, before your work is allowed to enter the shared history. That's a deliberate design choice: automatic real-time merging is fine for prose, but it would silently corrupt code.

A **remote** (conventionally named `origin`) is just a named URL recorded in `.git/config`. When you clone, Git also creates **remote-tracking branches** like `origin/main` — a read-only local snapshot of where the remote was *at your last fetch*. They do not update live; they are only ever moved by `git fetch` (or `git pull`, which wraps it). Confusing "I fetched" with "I'm current" is the single most common beginner trap: `origin/main` could be hours stale.

`git fetch` downloads new objects and updates your remote-tracking branches — full stop. It never touches your working tree or your local branches. `git pull` is fetch plus an automatic integration step (historically a merge, though the default varies by config) — it makes a decision on your behalf. Many experienced developers prefer to fetch, look, and then explicitly choose how to integrate.

A **push** advances the remote's branch pointer to your commit, but only if it's a **fast-forward** — your commit must be a direct descendant of the remote's current tip. If the remote has moved since your last fetch, your push is a *non-fast-forward* and gets rejected. This is not an error to route around — it's the remote correctly refusing to silently discard commits you haven't seen. The fix is always: fetch, integrate, then push again. Never force-push to fix a rejection on a shared branch — that's how you destroy a teammate's work.

After fetching, `git status` tells you your position on a spectrum: **ahead** (you have commits the remote lacks — push freely), **behind** (the remote has commits you lack — integrate before you have anything to push), or **diverged** (both — you must integrate before pushing). Diverged is not a disaster; it's the normal state of two people working in the same repo at once. `git log origin/main..HEAD` shows your unshared commits; `git log HEAD..origin/main` shows the remote's commits you haven't absorbed yet.

**Prove it:** Simulate a two-person collision — clone a repo twice, push from clone A, then commit in clone B without fetching first. Watch B's push get rejected. Narrate B's state using ahead/behind/diverged language, then reconcile cleanly (fetch, rebase or merge, push) without losing either commit.

---

## Level 2 — The Commit as a Message to Strangers: Atomic Commits and Hygiene

**Capability:** Look at a diff with three unrelated changes mixed in and stage them into three clean, separately-described commits.

**Concepts in this cluster:** commit message anatomy (subject/body), imperative mood, atomic commits, `git add -p` (patch mode) and hunks.

### Teaching

A commit is a message addressed to a future stranger — a reviewer, someone bisecting a regression in two years, or you yourself having forgotten everything. The diff already shows *what* changed; the message's entire job is to carry the *why*, which otherwise evaporates.

A good commit message has a **subject line** (roughly 50 characters, **imperative mood** — "Add retry to payment webhook," not "Added" or "Adds" — because it mirrors Git's own generated messages and reads as an instruction) and, for anything non-trivial, a **body** after a mandatory blank line. The body explains why the change was necessary, what alternatives were rejected, and any follow-up caveats — never a restatement of the diff. "Changed the loop to use reduce()" adds zero information; "switched to reduce() to eliminate the mutable accumulator causing a race under concurrent calls" is a real commit body.

**Atomicity** is the other half. An **atomic commit** does exactly one logical thing — not one file or one line, but one coherent, separable concern. The test is threefold: does it *build* on its own, is it *testable* on its own, and is it *revertable* on its own without dragging along something unrelated? Mixing a refactor with a feature, or two unrelated bug fixes, breaks all three. The payoff compounds: atomic commits make code review legible (a PR reads as a narrative instead of a wall of diff), make `git revert` a precise scalpel instead of a sledgehammer, and — critically, foreshadowing Level 9 — make `git bisect` reliable, because bisect can only trust a commit's test result if that commit is buildable in isolation.

The everyday tool for achieving atomicity from a messy working tree is **`git add -p`** (patch mode): Git splits your diff into **hunks** — contiguous changed blocks — and lets you interactively stage (`y`), skip (`n`), split (`s`), or manually edit (`e`) each one. This turns a day of tangled work into several clean commits without discarding anything. `git diff --staged` lets you verify exactly what's about to be committed before you commit it.

Granularity is a spectrum with failure at both ends: one giant end-of-day commit defeats review, revert, and bisect entirely; committing every keystroke floods the log with noise. The right grain is "one logical change," where logical is judged by what a reviewer can hold as a standalone unit.

**Prove it:** Take a working tree with three unrelated changes intermingled across files. Using `git add -p`, produce three atomic commits, each with a proper imperative subject and a why-body, and show that each one builds on its own.

---

## Level 3 — Pull Requests as the Integration Gate: Reviewable Units of Work

**Capability:** Take a 2,000-line feature and explain how you'd ship it as a sequence of small, independently-reviewable PRs instead.

**Concepts in this cluster:** the PR/merge request as gate (human review + CI), base/head branch and merge base, the review-quality cliff, PR description, follow-up commits vs. amend/rebase, squash-on-merge, draft PRs, stacked PRs.

### Teaching

The **pull request** (GitLab: merge request) is the near-universal gate through which work enters shared history: a proposal that a **head branch** be merged into a **base branch**, gated by human review and a CI pipeline. It sits on top of whatever branching model a team uses — it isn't a branching strategy itself. The gate has two sides: humans, who read the diff and ask questions, and automation, which runs tests and checks. A green CI run means the checks that exist didn't fail — it does not certify correctness beyond what's actually tested.

The diff a reviewer sees is computed against the **merge base** — the most recent commit the two branches share. If your branch has sat for days while main advanced, the diff looks clean (relative to Monday's main) even though it will actually integrate on top of Thursday's main. That drift is exactly what Level 4 addresses.

**Size dominates everything else.** There's a review-quality cliff: below some threshold a reviewer can hold the whole diff in working memory and catch real issues; above it, review degrades into scanning, and "LGTM" becomes a surrender rather than an endorsement. This isn't a criticism of reviewers — it's a cognitive-load fact, and it's entirely within the *author's* control via scoping, not the reviewer's via diligence. Structural complexity matters as much as raw line count: a well-scoped PR that does one thing is reviewable even at moderate length; a PR that mixes refactor, feature, and dependency bump is hard to review even when short, because the reviewer can't separate intentional change from side effect.

A PR **description** supplies context the diff physically cannot: what the change does, why, what's risky, and how to test it — a blank description forces the reviewer to reverse-engineer intent, and "LGTM" on a description-less PR is often the reviewer covering for having nothing meaningful to say.

Responding to review feedback has team-dependent etiquette. Adding **follow-up commits** preserves the conversation's chronology — reviewers can see what was asked and what changed. Using `--amend` or rebasing mid-review produces a cleaner final history but orphans comment threads pointing at now-rewritten lines. Many teams resolve the tension with **squash-on-merge**: since all commits collapse into one at merge time anyway, the author can commit freely during review without anyone caring about intermediate noise.

A **draft PR** signals "CI should run and I want a place to track this, but don't review yet." **Stacked PRs** let a large feature land as a dependency chain (PR B based on PR A) so each piece gets reviewed independently without waiting on the whole chain — at the cost of needing discipline to rebase the stack when an earlier PR changes.

**Prove it:** Write a decomposition plan that splits an unreviewable feature into a sequence of small, independently-shippable PRs, each with a one-line rationale and a stated merge order.

---

## Level 4 — Keeping a Branch Current: Rebase-to-Update vs. Merge-from-Main

**Capability:** Articulate the trade-off between rebase-to-update and merge-from-main in terms of what a reviewer and a future bisect will see.

**Concepts in this cluster:** divergence, rebase-to-update vs. merge-from-main, linear vs. branching history, the ours/theirs orientation flip, force-with-lease, team-standardized branch update strategy.

### Teaching

The integration branch doesn't hold still. Every commit your teammates land increases the **divergence** — the distance — between your branch and the target you'll eventually merge into. A branch that never syncs is a time bomb: the pain of the eventual reconciliation grows with how long it waited, because each commit that landed on main was a decision made without knowledge of your branch. There are exactly two ways to close that gap.

**Rebase-to-update** (`git rebase main`) replays your branch's commits, one at a time, onto the current tip of main. The result is linear history — no branch symbols, no merge nodes — as if you'd written your commits directly on today's main. This is easier for a reviewer to follow and cleaner for `git bisect` (Level 9) to traverse. But it rewrites your commits' SHAs, so it's only safe while the branch is genuinely private — the moment someone else has pulled it, rebasing strands their copy. Conflicts surface one commit at a time during the replay, which some find more focused and others find more tedious than a single merge session.

The single biggest trap here: **ours/theirs flips during rebase.** In a normal merge, "ours" is your branch and "theirs" is the incoming branch — intuitive. During a rebase, Git's frame is reversed: "ours" is the branch you're rebasing *onto* (main), and "theirs" is the commit of yours being replayed. Misreading this direction is the single most common source of silently discarding your own work mid-rebase — you resolve confidently, and your feature logic quietly vanishes because you accepted "ours" thinking it meant your code.

**Merge-from-main** (`git merge main`) computes the diff between the common ancestor and main's tip, applies it onto your branch, and records a **merge commit** with two parents. History stays non-linear — it's an honest record of how the work actually happened in parallel — but repeated merges accumulate "Merge branch main into feature" commits that carry no information for a reviewer and add nodes bisect must traverse.

Neither is objectively better: rebase optimizes for a legible final history at the cost of the literal record; merge optimizes for an accurate record at the cost of legibility. This is why the choice is normally **team-standardized, not personal** — if half the team rebases and half merges, review tools that pin comments to specific SHAs get orphaned by rebases, and rebasing a branch someone else is stacked on top of silently breaks their work.

Whichever you use, always push a rebased branch with `git push --force-with-lease`, never plain `--force`. Lease checks that the remote hasn't moved since your last fetch before overwriting it — it fails safely instead of silently discarding a colleague's push.

**Prove it:** Set up a feature branch, let main advance with both conflicting and non-conflicting commits, then update the branch both ways in separate clones. Produce a side-by-side graph comparison with a written account of what a reviewer and a future bisect would see in each.

---

## Level 5 — Resolving Conflicts at Team Scale: Semantic, Not Just Textual

**Capability:** Describe a real semantic conflict that passed a clean merge, and explain how CI or review would have caught it.

**Concepts in this cluster:** conflict markers, diff3/zdiff3, ours/base/theirs reasoning, `git rerere`, textual vs. semantic conflicts, the build-green definition of resolved.

### Teaching

When Git can't automatically reconcile a hunk, it writes **conflict markers** — `<<<<<<<`, `=======`, `>>>>>>>` — directly into the file. Read as structured data: everything between the first two markers is "ours" (HEAD), everything below is "theirs" (the incoming branch). But the default two-way view only shows you the competing *answers*, not the shared starting point, which makes it hard to reason about intent.

Enabling **diff3** (`git config --global merge.conflictstyle diff3`, or the refined **zdiff3**) adds a third section, `|||||||`, showing the **merge base** — what the code looked like before either side touched it. With base visible, resolution stops being "pick a side" and becomes "construct a version that honors both intents": read the base, read what "ours" was trying to accomplish, read what "theirs" was trying to accomplish, then write the result that satisfies both — sometimes verbatim neither.

For long-lived branches rebased repeatedly, the same conflict can recur multiple times. **`git rerere`** ("reuse recorded resolution," enabled via `rerere.enabled true`) records how you resolved a conflict and replays that resolution automatically the next time the identical hunk appears — still worth spot-checking, since it's mechanical replay, not renewed reasoning.

The deepest and most dangerous concept in this level: Git only detects **textual conflicts** — two edits to the *same lines*. It is completely blind to **semantic conflicts** — two changes that touch *different* lines, merge with zero markers, and still break each other. Three canonical patterns: a function renamed on one branch while a new caller on another branch still uses the old name; a utility moved to a new module while a new file elsewhere still imports it from the old location; a unit changed (dollars to cents) on one branch while a new caller on another feeds in the old unit. In every case the merge is textually clean and the build is broken, and Git never knew.

This is why "no markers remaining" is the *wrong* definition of resolved. Clearing markers only means you edited the file — it says nothing about correctness. The only valid definition is: **the build is green and the relevant tests pass.** A CI gate that builds and tests the actual merge commit — not just the branch tip in isolation — is the primary defense against semantic conflicts, because no human reviewer reliably holds "everything that changed on both sides" in their head simultaneously. The strategic implication, carried forward to Level 6: since the semantic-conflict surface grows with how long branches diverge, shorter branch lifetimes are a direct structural defense, not just a stylistic preference.

**Prove it:** Engineer two scenarios — a textual conflict you resolve using diff3 markers, narrating each hunk as ours/base/theirs; and a semantic conflict that merges cleanly but breaks the build — then write up how a CI gate or review step actually catches the second.

---

## Level 6 — The Branching-Strategy Landscape: Git-Flow, GitHub Flow, Trunk-Based

**Capability:** Look at a repository's branch graph and remote branch list and accurately name which model the team is actually running.

**Concepts in this cluster:** branch lifetime as the unifying variable, Git-Flow (develop/release/hotfix branches), GitHub Flow, trunk-based development, GitLab Flow, diagnosing the de-facto model from the graph.

### Teaching

Stop memorizing diagrams and find the one variable that actually separates the named branching models: **how long a branch lives before it integrates**, and therefore how much divergence and merge risk it accumulates. This follows directly from Levels 4 and 5 — merge pain and semantic-conflict risk both scale with branch lifetime.

**Git-Flow** defines a permanent two-branch structure: `main` (production, tagged releases) and `develop` (the ongoing "next release" integration branch). Feature branches fork from develop and merge back into it. When develop has enough for a release, a **release branch** forks off, freezes new features, and only accepts bug fixes during stabilization, then merges into both main (tagged) and develop. A **hotfix branch** forks directly from main for urgent production fixes and merges back to both. Lifetime is long — features days to weeks, release branches days, develop and main permanent — and merge ceremony is correspondingly high. The fit is genuinely versioned software with parallel-version maintenance needs: mobile apps with a submission window, desktop installers, public APIs with changelogs. The misfit is a continuously-deployed web app, where the release branch's stabilization window protects against a constraint that doesn't exist, and the ceremony is pure cost.

**GitHub Flow** dispenses with develop/release/hotfix entirely: just `main` plus short feature branches that PR directly into main and get deployed. Main is always deployable; every merge is a potential deployment. Lifetime is short — hours to a few days. The fit is teams deploying often where "release" simply means "deploy current main." The misfit is needing to maintain multiple live versions in parallel, which GitHub Flow has no structural answer for.

**Trunk-based development (TBD)** pushes lifetime toward zero: everyone integrates into the single trunk at least daily, often many times a day, and branches (if used at all) live hours. TBD is the most demanding model — it requires strong CI, high test coverage, small-batch discipline, and (Level 8) feature flags to let unfinished work live on trunk invisibly. The misfit is slow or flaky CI, low test coverage, or heavyweight review culture — attempting TBD there produces a perpetually broken trunk, not TBD.

**GitLab Flow** is worth a mention as a pragmatic middle ground: it layers environment branches (staging, production) or release branches onto a GitHub-Flow-style main for teams that need a promotion path without full Git-Flow ceremony.

No model is objectively best — each fits a set of constraints: release cadence, team size and review culture, CI maturity (the real bottleneck most of the time), product/deployment type, and existing team habits. The most practically useful skill isn't reciting the three descriptions — it's reading a real repo's graph to diagnose what model a team is *actually* running, regardless of what they call it. A TBD-claiming team with two-week-old branches isn't doing TBD. Look at branch ages (`git branch -r --sort=-committerdate`), look for permanent branches named `develop`/`release/*`/`hotfix/*` (a Git-Flow signal), and read the graph shape: nearly linear suggests TBD, narrow Y-shapes with short branches suggest GitHub Flow, a double-rail parallel-track shape suggests Git-Flow, and a tangled criss-cross of long-lived branches means there is no coherent model at all — the most common real-world finding.

**Prove it:** Produce a one-page comparison of the three models organized around branch lifetime and merge risk, then examine a real or seeded repository's branch list and history graph and argue which model it's actually running and whether that fits its apparent context.

---

## Level 7 — Trunk-Based Development in Practice: Small Batches and Continuous Integration

**Capability:** Take a feature that would traditionally live on a two-week branch and lay out a plan to land it on trunk in daily increments without ever breaking the build.

**Concepts in this cluster:** the three commitments (small changes, constant integration, always-releasable trunk), CI as the non-negotiable enabler, branch by abstraction, splitting into safe increments, dark code and keystone commits, short-lived branches as a light variant.

### Teaching

Trunk-based development is a discipline, not a configuration switch, built on three mutually reinforcing commitments. **Small changes**: each unit landing on trunk is scoped small enough for a reviewer to hold in their head and cheap to roll back — "small" means conceptual scope and risk surface, not raw line count. **Constant integration**: every developer integrates at least once a day, which directly attacks the divergence variable from Level 4 — a branch that lives hours accumulates almost no divergence, so conflicts stay small and get resolved while context is fresh. **Always-releasable trunk**: at any moment, the code on trunk could actually be deployed — not "probably," definitively, as verified by CI. These three reinforce each other: small changes make daily integration feasible; daily integration keeps single days from destabilizing trunk; an always-releasable trunk makes it low-stakes to integrate constantly.

None of this works without a **fast, trusted CI pipeline** — the non-negotiable enabler. TBD moves integration risk from a rare, huge, manual merge event to a constant, tiny, automated check, and that trade only pays off if the check is fast enough that developers don't batch up work waiting for it (roughly ten to fifteen minutes is a common target) and trusted enough that a red build is treated as a real signal rather than routinely re-run. A flaky suite destroys the whole system, because "green" stops meaning anything the moment developers learn to ignore it.

The hard problem is landing genuinely large work, because it doesn't fit a daily increment. The naive failure — declaring "we do TBD" while running a two-week branch anyway — changes nothing; divergence accumulates identically. The real answer is decomposition *before* writing code. Two techniques carry the weight:

**Branch by abstraction** replaces one implementation with another on a live, always-releasable system, in four moves, each landing independently on trunk: (1) introduce a seam — wrap the old implementation behind an interface, delegating to it unchanged; (2) build the new implementation behind that seam as **dark code** — present in the codebase, unreachable in the live path, so trunk stays green regardless of how much of it exists; (3) switch — the **keystone commit** that routes real traffic to the new path, kept small because all the risk was already absorbed by steps 1–2; (4) remove the old implementation once confidence is established.

More generally, any large feature decomposes into three commit categories: **preparatory** commits (schema changes, seams, test fixtures — change shape, not behavior), **implementation** commits (build the new behavior behind the seam, dark, unreachable), and **activation** commits (the keystone that exposes real behavior — often flag-gated, per Level 8). An increment is independently safe only if it leaves all existing tests passing, exposes no incomplete user-visible behavior unhidden, and makes real forward progress.

The philosophical center of TBD: incomplete work stays invisible not by staying off trunk (the long-lived-branch answer) but by being unreachable in the live path while still living on trunk continuously integrated. This is what eliminates divergence while still shipping safely.

Many teams run a light variant — **short-lived branches** under 24 hours, used purely to run pre-merge CI and a lightweight review, then merged before end of day. This satisfies the divergence constraint as long as "short-lived" doesn't drift into "I'll merge it tomorrow" — teams that rely on this variant often need a hard automated branch-age limit to keep the definition honest.

**Prove it:** Write an incremental landing plan for a feature substantial enough to traditionally warrant a two-week branch, landing it in daily-or-smaller trunk increments that each keep trunk green and releasable, naming where branch-by-abstraction applies and where a feature flag is needed.

---

## Level 8 — Feature Flags: Decoupling Deploy From Release

**Capability:** Take a risky migration and design a flagged rollout — dark launch, gradual enable, kill switch, cleanup — as the alternative to a long-lived branch.

**Concepts in this cluster:** deploy vs. release, the flag as a runtime conditional controlled externally, dark launch, progressive/percentage rollout and canary release, kill switch, flags as inventory with carrying cost, the four flag categories and their lifespans, flag debt.

### Teaching

Most teams treat "deploy" and "release" as synonyms because historically the gap between finishing code and users seeing it was minutes. Trunk-based development breaks that assumption on purpose — you're merging things that aren't finished, daily. Feature flags are the keystone technology that makes this safe: they decouple **deploy** (code is running in production) from **release** (users can see and use it).

A flag is a **runtime conditional** — an `if` — but the crucial detail is that its value lives *outside the code*: a config file, environment variable, or dedicated flag service. Changing the value requires no code change, no PR, no deploy, no restart; it takes effect within seconds. This is exactly what makes a **kill switch** work — there's no revert to write and no deploy to wait on, just a value flip.

When first merged, a flag defaults to off everywhere: the code is physically present and deployed but invisible. This is **dark launch** ("shipping dark") — it validates that the deployment itself didn't break anything, with zero user-facing risk. From there, rollout is **progressive**: first internal users (real production conditions, forgiving and technical testers who catch the embarrassing bugs), then a small percentage of real traffic (a **canary release** — watching error rates, latency, and business metrics before expanding), then a larger percentage, then full. The ramp schedule is a judgment call proportional to risk, not a fixed schedule. If metrics ever spike, you dim back to zero — the **kill switch** — instantly, with no code involved. A well-designed kill switch means the team has agreed who can flip it, tested that the "off" path still actually works, and practiced the drill before they need it under pressure.

The part teams chronically underestimate: **flags are inventory with a carrying cost**, not free insurance. Every live flag doubles the code paths through everything it touches; N flags create up to 2^N theoretical combinations that no test suite realistically covers. A **stale flag** — fully ramped months ago but never removed — is pure debt: an untested combinatorial surface, an undocumented vestige in a new hire's mental model, a permanent tax on every future refactor.

The discipline is to assign each flag a **category** at creation, because categories carry radically different lifespans. **Release toggles** guard a specific rollout and should be removed within days to weeks of full rollout — they are the most common category and the most commonly orphaned. **Ops toggles** (including kill switches used operationally, e.g. circuit breakers) are intentionally long-lived, sometimes permanent, guarding real ongoing operational risk. **Experiment toggles** run A/B tests and die when the experiment concludes and a winner is hardcoded. **Permissioning toggles** gate access by tier/role/geography and are effectively permanent product infrastructure. The failure mode that drowns teams in **flag debt** is treating a release toggle as though it were permanent — "we'll just leave it in case we need to roll back" sounds prudent and is actually silent debt accumulation. The fix is structural: every flag gets an owner, a category, and a cleanup ticket opened at *creation* time, not after rollout.

Flags are the explicit alternative to a long-lived branch: the branch approach defers all integration to one scary event at the end and risks throwing away weeks of work if the direction is wrong; the flag approach integrates continuously in small reviewable pieces behind an off switch, and if the approach is wrong you delete the dark code and lose at most a few days.

**Prove it:** Take a risky change (a data migration or hot-path rewrite) and design a complete flagged rollout — dark launch, gradual enable from internal to percentage to full, a kill switch, and an explicit cleanup step — categorizing the flag and stating its intended lifespan.

---

## Level 9 — Investigating and Recovering Shared History: Bisect, Blame, and Safe Rewrites

**Capability:** Lead a bisect on a real regression and separately plan a coordinated history rewrite that costs no teammate any work.

**Concepts in this cluster:** `git bisect` and binary search, `bisect run` and its exit-code contract, the hygiene-to-debuggability connection, `git blame` and pickaxe (`log -S`/`-G`), Chesterton's fence, history rewrite and why it's a last resort, the coordinated rewrite ceremony, `force-with-lease` over `force`.

### Teaching

When a regression appears somewhere in hundreds of commits, **`git bisect`** turns a hopeless linear hunt into a logarithmic one. You mark a known-good and known-bad commit; Git checks out the midpoint; you test it and report `git bisect good` or `git bisect bad`; Git halves the remaining range and repeats. For 1,000 commits this converges in roughly ten steps, not a thousand. `git bisect skip` handles a midpoint you genuinely can't test (an unrelated broken build); Git still converges, just with wider uncertainty. **`git bisect run <script>`** automates the whole loop: the script must exit 0 for good, 1–127 (except 125) for bad, and 125 to skip — Git drives the entire search with no manual intervention.

This is where the earlier levels cash out directly. Bisect's speed and honesty depend entirely on **atomic, always-green commits** (Level 2) and an **always-releasable trunk** (Level 7). If commits are atomic and every midpoint reliably builds and passes tests, bisect gives you a trustworthy binary answer at every step and lands precisely on the introducing commit. If commits are messy blobs or intermediate states are broken for unrelated reasons, bisect either produces a false answer or a wide, ambiguous range. Bisect is a direct, objective forensic measurement of a team's commit hygiene — a bad bisect experience is evidence of bad history, not a coincidence.

Once bisect hands you *when*, `git blame` and log archaeology tell you *why*. `git blame <file>` annotates every line with the commit that last touched it — follow the hash into `git show` to read the full message. `git log -S "<string>"` (the pickaxe — finds commits where the count of a string changed) and `git log -G "<regex>"` (finds commits whose diff matches a pattern) let you trace when something specific entered or left the codebase. Together these establish **Chesterton's fence**: don't tear out a fence (or revert a commit) until you understand why it was put there — the regression-causing commit might have also been fixing a worse bug, and blindly reverting restores the worse bug.

The rarest and most dangerous operation is **rewriting shared history** — every child commit's hash depends on its parent's, so changing anything about a commit already fetched by others produces a parallel timeline that strands their local copies. This is justified only narrowly: leaked credentials (though the secret must be *rotated* immediately regardless — a rewrite only stops future cloners from seeing it, it does not undo the compromise), an accidentally-committed giant binary, or genuine legal/compliance removal requirements. Everything else (a wrong commit, a bad message) should be fixed with a new commit (`git revert`), never a rewrite.

When a rewrite truly is warranted, it's a coordinated team operation with a ceremony: announce a freeze and get acknowledgement, identify every branch/tag containing the offending content, perform the rewrite (typically `git filter-repo`, verifying current syntax rather than trusting memory), push with **`--force-with-lease`** (never plain `--force` — the lease refuses to overwrite a ref that's moved since your last fetch, so it fails safely if someone pushed during the freeze rather than silently destroying their commit), then broadcast and have every teammate re-sync (re-clone is cleanest; `fetch` + `reset --hard` works for those with other local branches).

**Prove it:** Run `git bisect` manually and then with `bisect run` on a seeded regression to pin the introducing commit, write a note on why atomic green commits made it fast, and separately produce a coordinated-rewrite runbook for purging an accidentally-committed large file that ensures no teammate loses work.

---

## Level 10 — Designing the Workflow: Fitting Strategy, Policy, and Guardrails to the Team

**Capability:** Audit an unfamiliar team's repo and process cold, diagnose where the workflow is leaking time, and propose a defensible target state with a migration path.

**Concepts in this cluster:** the four coupled layers (branching model, merge policy, conventions, guardrails), merge commit vs. rebase-and-merge vs. squash-merge and their downstream costs, fitting to real constraints, incremental migration vs. big-bang.

### Teaching

At the top, a Git workflow is a designed system with four coupled layers, and they must be reasoned about together because each depends on the one above it.

**Layer 1, branching model** (Level 6) sets the rhythm of integration. **Layer 2, merge policy** decides what readable history results, and this is the most underexplored decision because its costs surface late — at 2 AM during a bisect, not at merge time. A **merge commit** (`--no-ff`) preserves full topology and both streams' authorship — the most faithful record, essential for Git-Flow's release-branch visibility, but non-linear (bisect must navigate a DAG, revert needs `-m`). **Rebase-and-merge** replays commits onto the base tip, producing linear history with fast, precise bisect and normal revert — but it only delivers on that promise if the underlying commits were genuinely atomic and green; it pairs best with strong Level-2 hygiene. **Squash-merge** collapses a PR into one commit — the cleanest main log, but it permanently discards intra-PR history, meaning a regression bisect resolves only to "somewhere in this PR," not a specific line, and `git blame` attributes every changed line to whoever clicked merge rather than whoever wrote it. Teams often pick squash purely for how main "looks," without pricing in what they gave up.

**Layer 3, conventions** are the human-facing rules given the model and policy: commit format (Level 2), PR size norms stated concretely enough to be testable — "reviewable in 30 minutes," not "keep it small" (Level 3), and flag lifecycle discipline with owners and lifespans assigned at creation (Level 8). Conventions decay without enforcement, which is exactly why **Layer 4, guardrails** exist: platform-level settings that turn "we agreed" into "the platform won't let you not." **Protected branches** block direct pushes to integration branches, forcing everything through review and CI. **Required status checks** encode the CI gate as a hard merge blocker — but only work if CI is fast enough that waiting isn't a daily frustration. **Required reviews** mandate a minimum approval count; the right number is a real trade against team size and reviewer throughput. **CODEOWNERS** scopes required review to specific paths — infra, security-sensitive code, API contracts — automatically, at the cost of needing maintenance as ownership changes.

The layers are genuinely coupled: choosing squash-merge (Layer 2) has a direct downstream cost on bisect resolution (Level 9) you should own explicitly; adding required reviews (Layer 4) without a PR-size norm (Layer 3) creates a review bottleneck; mandating trunk-based development (Layer 1) without CI investment produces a perpetually broken trunk, not TBD.

There is no universal correct workflow — only workflows well-fitted to real constraints: release cadence (multiple deploys/day favors TBD; quarterly versioned releases favor Git-Flow-like structure), team size and review culture (small teams can run on shared context; large teams need machine enforcement), regulatory/audit requirements (which can directly rule out squash-merge if a clear per-change reviewer record is mandated), monorepo vs. polyrepo (monorepos need path-scoped CI and CODEOWNERS to stay affordable), and — the single most determinative factor — **CI maturity**, since TBD without fast, trusted CI is not TBD, it's a broken trunk with a fashionable name.

Diagnosing a real team cold means reading the graph (`git log --oneline --graph --all --since=3.months.ago`) for branch lifetimes and merge shapes, checking branch-protection settings and bypass history, checking CI run time and flake rate, checking PR merge latency, and — if flags are in use — auditing flag age and ownership. From these observations, name the specific failure mode precisely: "merge hell" (long-lived branches, expensive integration events), "unreviewable PRs" (consistently large diffs rubber-stamped), "stale-flag swamp" (undocumented flag debt), "broken trunk" (main isn't reliably green), or "guardrail bypass" (protections exist but are routinely overridden under pressure).

Moving a team off a broken state is always **incremental and reversible, never big-bang**. A Monday announcement that everyone now uses TBD, squash-merge, and Conventional Commits simultaneously guarantees a maximum-confusion window and a reversion to old habits at the first deadline. Instead: identify the single most costly failure mode, fix only that, let it stabilize for a sprint, then identify the next one. Protecting main first (before touching commit conventions) or auditing flag ownership before deleting anything are both instances of this pattern — diagnosis first, one lever at a time, each step reversible, the team understanding why before it happens.

**Prove it:** Author a one-page Git workflow standard for a specific team — chosen branching model and merge policy with rationale, the commit/PR/flag conventions, the platform guardrails that encode them, and an incremental migration path from a named broken state to the target state — defensible against the obvious objections ("squash loses history," "required CI slows us down," "small PRs are harder to write").

---

## Glossary

- **Ahead/behind/diverged** — your local branch's relationship to its remote-tracking counterpart: ahead (you have commits it lacks), behind (it has commits you lack), diverged (both).
- **Atomic commit** — a commit encapsulating exactly one logical change, buildable, testable, and revertable on its own.
- **Base branch** — the branch a PR targets for merging; defines the merge base used to compute the shown diff.
- **Binary search (bisect)** — the halving algorithm `git bisect` uses; finds a bad commit among n in roughly log₂(n) steps.
- **Branch by abstraction** — introduce a seam over old code, build the new implementation behind it, switch, remove the old — all in small trunk-landing commits.
- **Branch lifetime** — how long a branch lives before merging back; the single variable that most determines merge/conflict risk.
- **Branch update strategy** — a team's chosen way (rebase or merge) of syncing a feature branch with the integration branch.
- **Branching model** — the named policy governing how branches are created, named, merged, deleted (Git-Flow, GitHub Flow, trunk-based).
- **Build-green definition of resolved** — a conflict is resolved only when the build and tests pass, not merely when markers are cleared.
- **Canary release** — rolling a new version out to a small slice of traffic first, monitored before wider expansion.
- **Chesterton's fence** — don't remove something until you understand why it was put there; use blame/log to find out first.
- **CI gate** — an automated check that must pass before a PR merges; enforces the team's definition of "green."
- **CODEOWNERS** — a file mapping paths to required reviewers, auto-added when a PR touches an owned path.
- **Commit body / commit message / subject line** — the why-explaining free text, the full message, and its ~50-char imperative headline, respectively.
- **Commit convention** — a team-agreed commit message format, often Conventional Commits, enabling automated changelogs.
- **Conflict markers** — `<<<<<<<`/`=======`/`>>>>>>>` (plus `|||||||` for base under diff3) that Git writes into a file it can't auto-merge.
- **Continuous integration** — integrating to a shared branch frequently with automated build/test verification on each integration.
- **Dark launch / ship dark** — deploying a flagged feature with the flag off, so it's present but invisible to users.
- **Deploy vs. release** — deploy = code running in production; release = feature visible to users. Flags decouple these.
- **Develop branch** — Git-Flow's long-lived "next release" integration branch, between feature branches and main.
- **diff3 / zdiff3** — a conflict-marker style adding the merge-base section, enabled via `merge.conflictstyle`.
- **Divergence** — the accumulated gap between two branches that each have commits the other lacks.
- **Draft pull request** — a PR explicitly marked not-yet-ready for full review.
- **Experiment toggle** — a flag running an A/B test; short-lived, retired when the experiment concludes.
- **Fast-forward** — a merge/push that just advances a pointer because there's no divergence to reconcile.
- **Feature flag / feature toggle** — a runtime conditional, value controlled outside the code, gating a code path on or off.
- **Fetch** — downloads remote objects and updates remote-tracking branches; never touches your working tree or local branches.
- **Flag debt / flag inventory / flag lifespan** — the accumulated cost of un-retired flags; the full set of live flags; a flag's intended lifetime from creation.
- **force-with-lease** — a safer `push --force` variant that fails if the remote ref moved since your last fetch.
- **git add -p (patch mode)** — interactive hunk-by-hunk staging, the tool for building atomic commits from a messy tree.
- **git bisect / bisect run** — binary-search regression hunting; `bisect run` automates it via a pass/fail script.
- **git blame** — annotates each line of a file with the commit that last changed it.
- **git rerere** — records a conflict resolution and replays it automatically if the identical conflict recurs.
- **Git-Flow** — permanent main+develop plus feature/release/hotfix branches; suited to versioned releases.
- **GitHub Flow** — main plus short feature branches via PR; suited to continuous deployment.
- **GitLab Flow** — GitHub Flow plus optional environment/release branches as a promotion path.
- **Green build** — a CI run where all required checks pass; the team's threshold for "safe to merge."
- **Guardrails** — platform-enforced settings (protected branches, required checks/reviews, CODEOWNERS) that encode workflow rules automatically.
- **Head branch** — the branch carrying a PR's proposed changes.
- **History rewrite** — any operation changing already-pushed commit SHAs; requires coordination on shared branches.
- **Hotfix branch** — a Git-Flow branch cut from main for urgent production fixes, merged back to both main and develop.
- **Hunk** — a contiguous block of changed lines in a diff, the unit `git add -p` operates on.
- **Imperative mood** — the commanding grammatical form ("Add," "Fix") used for commit subject lines.
- **Integration branch / integration frequency** — the shared branch everyone merges into; how often work is merged into it.
- **Kill switch** — a flag whose sole purpose is instantly disabling a feature in production, no gradual rollout.
- **Linear history** — a commit graph with no merge commits, produced by rebase or squash workflows.
- **LGTM** — "looks good to me," shorthand PR approval.
- **Merge / merge commit / merge base** — combining two histories; the resulting two-parent commit; their most recent common ancestor.
- **Merge conflict / textual conflict / semantic conflict** — Git's inability to auto-reconcile overlapping edits; the visible, marker-producing kind; the invisible kind where clean-merging changes still break each other.
- **Merge policy** — the team rule for how PRs land: merge commit, squash-merge, or rebase-and-merge.
- **Mergetool** — a three-pane visual diff tool for resolving conflicts.
- **Migration path** — the sequence of incremental, reversible steps moving a team from a broken workflow state to a target one.
- **Monorepo / polyrepo** — one repository holding multiple projects vs. one repository per project.
- **Non-fast-forward rejection** — the push error when the remote has moved beyond your local copy.
- **Ops toggle** — a flag controlling runtime operational behavior; typically long-lived or permanent by design.
- **Origin / remote / remote-tracking branch / upstream** — the conventional primary remote name; a named repo reference; a read-only local snapshot of a remote branch; the remote-tracking branch a local branch is configured against.
- **ours / theirs** — the conflict-side labels; flip meaning between merge (ours=your branch) and rebase (ours=the base you're rebasing onto).
- **Permissioning toggle** — a flag gating a feature by user identity/role/plan; effectively permanent.
- **Pickaxe (log -S/-G)** — `git log` search modes finding when a string's occurrence count changed, or when a diff matched a regex.
- **Progressive / percentage rollout** — enabling a flag for a growing traffic fraction, watching metrics at each step.
- **Protected branch** — a branch setting blocking direct pushes and requiring checks/review before merge.
- **Pull / pull request (merge request)** — fetch plus an integration step; the platform object proposing a head-into-base merge with review and CI gating.
- **Push** — sending local commits to a remote and asking it to advance its branch pointer.
- **Rebase / rebase-and-merge** — replaying commits onto a new base, producing new SHAs; a PR-merge strategy doing the same at merge time, preserving individual commits linearly.
- **Release branch / release cadence / release toggle** — Git-Flow's stabilization branch; how often a team ships; a short-lived flag guarding an in-progress feature's exposure.
- **Releasable trunk** — the property that trunk could be deployed to production at any moment.
- **Required review / required status check** — platform rules mandating human approval / passing CI before merge.
- **Revert** — a new commit that undoes a prior commit's changes without rewriting history.
- **Short-lived branch** — a branch merged within hours to a day or two, the hallmark of TBD and its light variants.
- **Small batch** — a unit of work scoped to be completed, reviewed, and integrated in a single short session.
- **Squash-merge** — collapsing all of a PR's commits into one on merge, at the cost of intra-PR history and blame granularity.
- **Stacked PRs** — a chain of dependent PRs, each based on the previous, reviewed and merged in order.
- **Staging area / index** — Git's holding layer between working tree and commit history; what `git add` populates.
- **Trunk / trunk-based development** — the single shared integration branch; the discipline of integrating into it at least daily while keeping it always releasable.
- **Working tree** — the actual files on disk you edit, distinct from the index and the object store.

---

*Accuracy note: this lesson describes concepts, practices, and team contracts, not frozen command syntax or platform UI. Git, hosting platforms, and flag tooling all evolve — verify exact flags and current behavior against official docs before relying on them in a live incident.*
