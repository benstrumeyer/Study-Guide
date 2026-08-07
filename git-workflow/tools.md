---
tags: [git, workflow, trunk-based-development, tools, team]
---

# Git Workflow: Tools

> The staff engineer's instrument panel for keeping a team's shared history clean — the commands, platform controls, and habits you reach for when integration is on fire, and the ones you wire up *before* it is.

This is not a tour of Git the tool — that is the prerequisite [git guide](../git/_index.md). This is the workflow layer: the instruments you use to keep *many people's* history reconcilable, reviewable, and recoverable. Half of these are `git` subcommands; the other half are platform controls (branch protection, required checks, CODEOWNERS) and process instruments (the PR itself, the flag dashboard, the CI status page). A staff engineer treats all of them as one panel, because in a real team the bug is rarely "the command failed" — it is "two humans' work collided in a way nobody noticed until production."

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `git fetch` + remote-tracking branches (`origin/main`) | Where is the team's history right now, versus where I think it is? | Before every push, rebase, or "why was my push rejected" panic. |
| `git status` / ahead-behind readout | Am I ahead, behind, or *diverged* from the remote? | The first thing you read after a rejected push, before touching anything. |
| `git add -p` (patch staging) | How do I turn one messy working tree into several clean, atomic commits? | Whenever a day of mixed work needs to become reviewable, revertable units. |
| `git rebase` (onto integration branch) | How do I replay my work on top of the latest trunk for a linear history? | Updating a *private* branch; cleaning up local commits before a PR. |
| `git merge` (integration branch into feature) | How do I integrate the trunk's new work without rewriting my hashes? | Updating a *shared* branch, or when the team standard forbids rebasing. |
| `diff3` conflict style | What did *both* sides start from, so I can honor both intents? | Every non-trivial conflict — turn it on globally and never turn it off. |
| `git rerere` | Have I resolved this exact conflict before? | Long-running branches and repeated rebases where the same conflict recurs. |
| The Pull Request | Is this change safe and legible enough to enter shared history? | The universal gate — every change that lands, regardless of branching model. |
| CI status checks | Does the trunk still build and pass tests with this change applied? | Continuously; it is the load-bearing enabler of trunk-based development. |
| Feature flag / config service | Is this code *deployed* but not yet *released*? | Landing incomplete or risky work on trunk without exposing it. |
| `git bisect` (+ `bisect run`) | Which of the last N commits introduced this regression? | A regression whose cause is unknown across a wide commit range. |
| `git blame` + log archaeology | *Why* does this line exist — what problem was it solving? | Before you delete or change code whose reason has been forgotten. |
| Branch protection + required reviews + CODEOWNERS | How do I encode the workflow so it survives people forgetting it? | Set up once, up front — the guardrails that make policy automatic. |
| `--force-with-lease` | How do I rewrite shared history without clobbering a teammate's commits? | The rare, coordinated purge of a secret or giant file — last resort only. |

---

## Core tools, deeply

### Remote-tracking branches and `git fetch`

**What it is.** `origin/main` is not the remote — it is *your local snapshot of where the remote was at your last fetch*. `git fetch` refreshes that snapshot without touching your working branch. This is the single most under-used instrument on the panel, because most people only ever `git pull` (fetch *and* integrate in one motion) and therefore never get a chance to *look before they leap*.

**How a staff engineer actually uses it.** You fetch constantly and integrate deliberately as two separate acts. Before a rebase, you fetch so you are replaying onto the *actual* latest trunk, not a stale idea of it. After a rejected push, you fetch and then read the ahead/behind/diverged state before deciding whether to rebase, merge, or stop and talk to someone. The tutorial teaches `pull`; the staff move is to decouple *seeing* the team's work from *combining* it with yours, so you never blindly merge surprises into your branch.

**One power move.** When a push is rejected, fetch and *compare the two tips explicitly* — look at what commits the remote has that you don't, and what you have that it doesn't — before integrating. Divergence you can see is divergence you can reason about; divergence you paper over with a reflexive `pull` is how a teammate's commit quietly vanishes into a bad merge.

**Blind spot.** It tells you nothing about *semantic* compatibility. Two branches can be perfectly in sync textually and still be about to break each other's code. Fetch shows you topology, never meaning.

### `git add -p` — patch-mode staging

**What it is.** Interactive staging that lets you pick individual hunks (or split them further) so one dirty working tree becomes several separately-committed logical changes.

**How a staff engineer actually uses it.** Not as a tidiness ritual but as the mechanism that makes every *downstream* tool work. Atomic commits are what let `git revert` be a scalpel, what let `git bisect` pin a bug to one meaningful change, and what let a reviewer actually hold a PR in their head. You reach for `add -p` at the end of an exploratory session where the code arrived tangled, and you carve it into the commits you *wish* you'd written in order — each one buildable on its own.

**One power move.** Before opening a PR, replay your own history as a stranger would read it: if two commits only make sense together, squash them; if one commit does two things, split it with `add -p`. You are optimizing the *reviewer's* reading experience, not your own convenience.

**Blind spot.** It cannot verify that each carved commit actually builds — it only stages text. A clean-looking split can still hide a commit that doesn't compile in isolation, which silently sabotages a future bisect. You have to check buildability yourself.

### Rebase versus merge for keeping current

**What they are.** Two ways to close the divergence between your branch and a moving trunk. Rebase *replays* your commits on top of the latest trunk (linear history, rewritten hashes). Merge *pulls* the trunk into your branch (true topology preserved, a merge commit added, hashes untouched).

**How a staff engineer actually uses them.** As a governed choice, not a taste. The decisive rule: **rebase only what is still private; merge once it is shared.** Rewriting hashes on a branch a teammate has already based work on strands them — the same danger as rewriting shared history, in miniature. So you rebase freely while a branch is yours alone, and the moment someone else is building on it, you switch to merge. You also know your team's house standard for updating branches and you follow it, because a mixed team where half rebase and half merge produces a history nobody can read.

**One power move.** For your own local cleanup you can rebase; for integrating the *team's* movement into a branch others touch, merge. Keeping those two purposes distinct is what separates a clean private history from a corrupted shared one.

**Blind spot.** Neither operation surfaces semantic conflicts. A rebase that replays with zero conflict markers can still produce a branch that fails CI, because the trunk changed a contract your commits still assume.

### The `diff3` conflict style and `git rerere`

**What they are.** `diff3` adds the *merge base* to conflict markers, so instead of just "ours vs. theirs" you see the common ancestor both sides diverged from. `git rerere` records how you resolved a specific conflict and replays that resolution automatically if the same conflict reappears.

**How a staff engineer actually uses them.** You turn `diff3` on permanently and never resolve a non-trivial conflict without it, because it converts resolution from *guessing which side to keep* into *reasoning about what each side intended*. Seeing the base lets you reconstruct a resolution that honors both changes rather than arbitrarily deleting one. `rerere` you enable on long-lived or repeatedly-rebased branches, where the same conflict surfaces every time you re-sync — you solve it once, thoughtfully, and let Git replay it.

**One power move.** In a hairy three-way conflict, read each hunk out loud as *base → ours* and *base → theirs* — two independent edits to a shared starting point — and build a resolution that applies both. That framing catches the cases where naively picking a side would silently drop a real change.

**Blind spot.** Both are strictly *textual*. `rerere` will happily replay a resolution that is now semantically wrong because the surrounding code moved on, and `diff3` shows you text, never whether the merged result actually works. "No markers left" is never the same as "resolved."

### The Pull Request

**What it is.** The near-universal gate through which any change enters a shared branch: a self-contained diff (head branch against base branch, computed at the merge base) reviewed by a human and verified by automation before it lands.

**How a staff engineer actually uses it.** The lever they pull hardest is *size*. A small PR gets a real review in minutes; a 2,000-line PR gets a reflexive "LGTM" because no human can actually hold it, which defeats the entire point of the gate. So staff engineers *design work to be reviewable* — decomposing a big feature into a sequence of small, independently-shippable PRs before writing a line — and treat the PR description as the place to supply what the diff cannot: the why, the approach, the risks, how to test it.

**One power move.** Sequence a large feature as a *stack* of small PRs each of which is safe to ship alone, and state the merge order and one-line rationale up front. You have turned one unreviewable blob into a series of legible decisions.

**Blind spot.** A PR shows the diff, not the *system*. It cannot reveal a semantic conflict with a change that merged onto the base an hour ago, and it cannot tell you whether the feature is a good idea. Green checks and an approval are necessary, not sufficient.

### CI status checks

**What it is.** The automated build-and-test run whose pass/fail is the real answer to "is the trunk still releasable with this change." In trunk-based development it is not a nicety — it is the load-bearing beam.

**How a staff engineer actually uses it.** They move integration risk *from a rare, huge, manual merge to a constant, tiny, automated check* — and that trade only works if the check is fast and trusted enough that people keep the trunk green rather than routing around a flaky, slow pipeline. So a staff engineer treats CI speed and reliability as first-class workflow concerns, because a CI suite people have learned to ignore is worse than none: it launders broken commits with a green badge.

**One power move.** Make the check that gates merge both fast and *trustworthy* — if it flakes, fix the flake as a priority-one problem, because every ignored red is a crack the next semantic conflict walks through.

**Blind spot.** CI only catches what it tests. The semantic conflict that no test covers merges green. Coverage of the *integration seams* — not just unit internals — is what actually closes that gap.

### Feature flags

**What it is.** A runtime conditional, controlled from outside the code (config, a flag service, a dashboard), that decides whether a code path is live — decoupling *deploying* code from *releasing* a feature.

**How a staff engineer actually uses it.** As the thing that lets incomplete work live on the trunk instead of on a long-lived branch: merge it behind an off flag (it ships *dark*), then enable for internal users, then a percentage, then everyone — with a kill switch ready — all without another deploy. Crucially, they track the *category* of every flag, because lifespans differ by an order of magnitude: a release toggle should die within days of full rollout, an ops kill-switch may live for years by design, an experiment toggle dies with the experiment. (The deeper treatment lives in the [feature-flags-and-entitlements guide](../feature-flags-and-entitlements/_index.md).)

**One power move.** Write the *cleanup* step into the rollout plan at creation time — name who removes the flag and when — so the flag is inventory with an expiry date, not permanent debris. Stale flags are the tax teams pay for skipping this.

**Blind spot.** Flags multiply paths: N live flags create up to 2^N combinations no suite fully tests. The tool that saves you from long-lived branches quietly hands you a combinatorial testing problem instead.

### `git bisect` and log forensics (`blame`, log archaeology)

**What they are.** `git bisect` binary-searches a commit range between a known-good and known-bad point to isolate the single commit that introduced a regression; `git bisect run <script>` automates the testing so the whole hunt is hands-off. `git blame` and log reading recover the *why* behind an existing line.

**How a staff engineer actually uses them.** Bisect turns "which of three hundred commits broke this" from a hopeless linear slog into a handful of tests. But its speed is *bought upstream*: it only works if commits were atomic and the build stayed green at each one — a history of thousand-line dumps and broken intermediate states makes bisect useless or actively misleading. Blame they use *before changing unfamiliar code*, to recover the reason a workaround exists so they don't delete a fix whose rationale was forgotten.

**One power move.** Write a one-line reproduction script and hand it to `bisect run` — you get the culprit commit while you get coffee, and the script doubles as the regression test you were going to need anyway.

**Blind spot.** Bisect assumes the range is *linearly testable* and the failure is deterministic. A flaky or intermittent bug fools the binary search into blaming the wrong commit, and a bug that predates your "good" marker is invisible to it.

### Platform guardrails: branch protection, required checks, required reviews, CODEOWNERS

**What they are.** The controls your hosting platform offers to *encode* the workflow: protected branches that refuse direct pushes, required status checks that block merge until CI is green, required reviews that block merge until a human approves, and CODEOWNERS that routes review of specific paths to the people who own them.

**How a staff engineer actually uses them.** As the mechanism that makes the workflow survive *without depending on everyone remembering it*. Conventions written in a wiki decay; guardrails encoded in the platform do not. A staff engineer's instinct on any recurring "someone forgot to X" is to ask whether X can become a required check rather than a reminder.

**One power move.** Turn every rule people keep breaking by accident into a guardrail — a required check, a protected branch, an owned path — so the workflow enforces itself and code review can spend its attention on judgment instead of policing.

**Blind spot.** Guardrails encode *policy*, not *wisdom*. They can require an approval but not a *good* one; they can require green CI but not *meaningful* tests. Over-tighten them and you get theater — rubber-stamp approvals and gamed checks — that looks like rigor and isn't.

---

## Choosing under pressure

**"My push was rejected."** Do not reach for `--force`. Fetch first, then read the ahead/behind/diverged state. If you are simply *behind*, integrate (rebase if private, merge if shared) and push. If you have *diverged*, look at exactly which commits each side has before integrating, so you reconcile without dropping anyone's work. Force-push is never the answer to a routine rejection.

**"There's a merge conflict."** Reach for `diff3` markers and resolve by reasoning about base/ours/theirs, not by deleting until it compiles. Then — non-negotiably — build and run the tests, because "no markers left" is not "resolved." If the same conflict keeps recurring across rebases, turn on `rerere` so you only decide it once.

**"A regression appeared and nobody knows the cause."** Reach for `git bisect` — ideally `bisect run` with a reproduction script — to pin the introducing commit logarithmically. If bisect blames something implausible, suspect a *flaky* bug or a *semantic* conflict that CI didn't cover, and widen your good/bad markers.

**"This feature is too big to land safely."** Reach for the *decomposition* instruments before any Git command: a stack of small PRs, branch-by-abstraction on the trunk, and a feature flag to hide the incomplete parts. The mistake is reaching for a long-lived branch — the tool that *feels* safe and is actually the one that manufactures merge hell.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add instrumentation** — the tools that save you have to be wired up before the emergency, when nobody is panicking. Configure these up front:

- **Turn on `diff3` conflict style globally, now.** The first time you need the merge base is mid-conflict, and that is exactly when you cannot afford to be reconfiguring Git. Set it once and every future conflict is easier to reason about.
- **Enable `git rerere` before the long rebase, not during it.** It can only replay resolutions it recorded *while enabled*, so switching it on after the conflicts start buys you nothing on this round.
- **Encode the workflow in platform guardrails before you rely on it.** Protected trunk, required CI checks, required reviews, CODEOWNERS on the paths that need domain eyes. Every rule that lives only in a wiki is a rule that will be forgotten under deadline pressure; every rule that is a required check enforces itself.
- **Make CI fast and trustworthy before you go trunk-based.** Trunk-based development without fast, reliable CI is a broken trunk. If the pipeline is slow or flaky *before* you adopt daily integration, adopting it just spreads the pain. Fix CI first; it is the precondition, not a detail.
- **Establish the flag lifecycle before you have a hundred flags.** Agree on categories and default lifespans, and make "remove the flag" a tracked task at creation, so flag debt never compounds into a codebase nobody can reason about.
- **Standardize commit and PR conventions in writing before the team grows.** Small-PR norms and imperative commit messages are cheap to adopt at five engineers and brutal to retrofit at fifty, when the history is already an unreadable pile.

The pattern across all of these: the calm, deliberate five minutes you spend configuring a tool today is worth an hour of it during an outage, when you have neither the calm nor the five minutes.

---

## See also

- [Debugging at staff level](./debug.md) — when the workflow itself goes wrong, and how to corner it
- [The concepts ladder](./concepts.md) — the route up, rung by rung
- [git](../git/_index.md) — the prerequisite tool guide (commits, branches, merge, rebase, reflog)
- [cicd-pipelines](../cicd-pipelines/_index.md) — the CI that trunk-based development leans its whole weight on
- [code-review](../code-review/_index.md) — the human half of the integration gate
