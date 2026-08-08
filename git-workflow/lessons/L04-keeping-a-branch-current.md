# Keeping a Branch Current: Rebase-to-Update vs. Merge-from-Main

> **The integration branch keeps moving**: every hour your branch sits still, the gap between your work and the shared baseline grows — and that gap is exactly what you have to close before your code can merge.

**Tier:** Novice  ·  **Lesson handle:** A side-by-side graph comparison of the same feature branch updated via rebase vs. merge, plus a written team decision note explaining which approach the team uses and why.

---

## Intuition

Picture a moving walkway at an airport — one of those flat escalators that glides you from Gate A to Gate C while you stand still. Now imagine you stepped off to tie your shoe. The walkway kept moving. Everyone else is now fifty metres ahead of you. When you step back on, you are not where the walkway is; you have to jog to catch up, and the longer you spent off the belt, the longer the jog.

Your feature branch is you, standing still. The integration branch — `main`, `master`, `trunk`, whatever your team calls the shared baseline — is the moving walkway. Every commit that lands on main while you are working on your branch is distance between you and the baseline. A single commit of distance is trivial to close. A week's worth of commits from four other engineers is a full sprint's worth of conflict archaeology.

This is divergence. It is not a catastrophic event; it is an ordinary, inevitable force that works on every branch from the moment it is created. The branch that was cut from a perfectly clean SHA will, within hours on any active team, be slightly behind. Within days it is measurably stale. Within two weeks it is the thing your teammates groan about when they see your PR open.

The lesson is not "divergence is evil, avoid branches." Branches are how parallel work happens. The lesson is that you have two ways to close that gap — rebase and merge — and understanding what each one does to the shape of history will let you choose deliberately and avoid the specific failure modes that come with each.

---

## What's Actually Happening

### Why divergence is the time bomb

When you create a branch, Git records the SHA of the commit you branched from. That commit is the merge base — the common ancestor between your branch and main. As long as main has not moved, your branch and main share that commit as their most recent shared ancestor, and any future merge or rebase is trivially fast: Git applies your changes on top of the same base, conflicts are impossible unless you edited the exact same bytes as someone else editing the same file.

But main moves. Alice lands a refactor of the auth module. Bob lands a schema migration. Carol lands a dependency bump that changes three lock files. Each of those commits pushes main's tip forward, which means the merge base between your branch and main is now older. The more commits that have accumulated on main since your branch point, the more "history" Git has to reconcile when you eventually try to bring the two lines together.

The pain scales non-linearly in practice, not just mathematically. It is not merely that there are more diffs to reconcile. It is that each commit on main represents a decision made without your code in mind. Alice's auth refactor moved the function you are calling. Bob's migration renamed a column your new endpoint queries. Carol's dependency bump changed the API of a library you are also using. None of those people did anything wrong; they just could not see your work because it was not on main yet. The gap between your branch and main is exactly the window during which independent decisions can accumulate into contradictions.

This is why the advice "keep branches short-lived" exists — not as an arbitrary style preference, but as the direct solution to this problem. A branch that lives for two days accumulates two days of divergence. A branch that lives for two weeks accumulates two weeks of it. Rung 7 will show you how teams practicing trunk-based development push this to its logical conclusion: branches measured in hours, not days. For now, the takeaway is: the longer your branch lives before integrating, the more expensive the sync operation becomes. Knowing how to perform that sync well is what this lesson is about.

---

### Rebase-to-update

Rebasing your branch onto the current tip of main means you are asking Git to do this: take every commit on my branch that is not on main, lift each one off the history it was built on, and replay it — one at a time — on top of the latest commit on main.

Concretely, imagine main is at commit M3 and your branch has commits F1, F2, F3 built on top of M1 (the commit you branched from). Main has since advanced to M3 via commits M2 and M3. After `git rebase main`, your branch history becomes: M1 → M2 → M3 → F1' → F2' → F3'. Note the primes: F1, F2, F3 are gone. Git computed new commits — same diffs, same messages, same authors — but with new parent hashes. They are logically the same work but cryptographically different objects.

The result is a linear history. Anyone looking at the log after a rebase sees a single clean line of commits from the beginning of the project to the present. No branch symbols, no merge nodes. From the outside, it looks as if you wrote F1', F2', F3' directly on top of M3 without ever having worked in parallel.

```mermaid
flowchart TD
    subgraph Before["Before rebase"]
        M1a[M1] --> M2a[M2] --> M3a[M3]
        M1a --> F1a[F1] --> F2a[F2] --> F3a[F3]
    end
    subgraph After["After git rebase main"]
        M1b[M1] --> M2b[M2] --> M3b[M3] --> F1b["F1'"] --> F2b["F2'"] --> F3b["F3'"]
    end
```

*Rebase discards F1, F2, F3 and replays new commits F1', F2', F3' on top of main's latest tip.*

This linearity has real consequences for two audiences: the reviewer and the future debugger.

For the reviewer, a linear branch is easier to follow because every commit stands on its own against the context of what existed just before it. There is no need to mentally reconstruct which commits came from main and which came from the feature branch.

For the future debugger using `git bisect`, a linear history is a much cleaner search space. Bisect works by binary-searching commits to find the one that introduced a regression. If commits are atomic, green-on-their-own, and laid out linearly, bisect can move through history quickly and confidently. Merge commits and branch tangles do not break bisect, but they add noise that slows the search and can make the "first bad commit" less obvious. Rung 9 covers this in depth.

**The conflict experience during rebase is different from merge.** When you replay commit F1 onto M3 and there is a conflict, Git pauses and asks you to resolve it before continuing. You resolve the conflict and run `git rebase --continue`. Then it replays F2. If F2 also conflicts, you resolve that one too. This means conflicts during a rebase can happen multiple times — once per commit that touches code that changed on main. In a merge you resolve everything in a single session. Whether this feels better or worse depends on the person and the situation: some engineers prefer the per-commit granularity of rebase conflicts (each resolution is focused and small) while others prefer the single-session nature of merge conflicts.

**The ours/theirs orientation flips during rebase, and this is a known trap.** In a standard `git merge`, "ours" means your branch and "theirs" means the branch being merged in. In `git rebase`, the orientation is reversed: "ours" refers to the branch you are rebasing onto (main), and "theirs" refers to the commits being replayed (your feature commits). If you have learned conflict resolution in a merge context and then switch to rebase, you will resolve conflicts backwards until someone teaches you this fact. Always pause before accepting a conflict tool's default to verify which direction "ours" and "theirs" are pointing. This is covered in detail in Rung 5.

**Rebase is safe while your branch is private.** The moment someone else has pulled your branch — or you have pushed it to origin and it appears in their local remote-tracking refs — rebasing rewrites the shared history they are depending on. If they then try to pull after you force-pushed, Git will see that the commits they have locally no longer exist on origin and will either reject the pull or require them to perform their own reconciliation. The rule is: rebase only commits that live only in your local repository. Once a commit has been shared, treat it as immutable.

---

### Merge-from-main

Merging the integration branch into yours means you are asking Git to do this: find the common ancestor of your branch and main, compute the diffs that took main from that ancestor to its current tip, and apply those diffs on top of your branch, recording a new "merge commit" whose parents are both your branch's tip and main's current tip.

Using the same example: main is at M3, your branch has F1, F2, F3 built on M1. After `git merge main`, your branch history becomes: M1 → F1, F2, F3 (your work) + M2, M3 (main's advances) → Merge commit MC. The merge commit MC has two parents: F3 and M3. The shape of the history is non-linear — if you draw the graph, you see two tracks converging.

The result preserves the real shape of how the work happened. Main's commits appear in their original positions; your commits appear in theirs. The merge commit records exactly when the two lines of work were reconciled.

```mermaid
flowchart TD
    M1[M1] --> F1[F1] --> F2[F2] --> F3[F3]
    M1 --> M2[M2] --> M3[M3]
    F3 --> MC["Merge commit MC<br/>(parents: F3, M3)"]
    M3 --> MC
```

*The merge commit ties both tracks together without rewriting either one.*

**Conflict handling in a merge is a single event.** Git resolves all conflicts between your branch's state and main's state in one pass. You fix all conflicts, run `git add` on each resolved file, and then `git commit` (or `git merge --continue`) to create the merge commit. If the merge is clean — no conflicting changes — Git can fast-forward (no merge commit at all) or create a merge commit automatically.

**Merge commits are honest but noisy.** A team that regularly pulls main into long-lived branches accumulates a lot of merge commits that say "Merge branch 'main' into feature-x". These commits carry no new information for a reviewer; they are bookkeeping. In a log, they appear as nodes where two tracks join, which makes `git log --oneline` harder to read and makes `git bisect` traverse more nodes than necessary.

**The ours/theirs orientation is intuitive in merge context.** When you run `git merge main`, "ours" is your branch (the branch you are on) and "theirs" is main (the branch being merged in). This matches most engineers' natural expectation. The flip during rebase is all the more surprising because the merge context feels so natural.

---

### The trade-off table

| Dimension | Rebase-to-update | Merge-from-main |
|---|---|---|
| History shape | Linear — one straight line of commits | Branching — preserves parallel tracks |
| Reviewer experience | Easier to follow (clean stack) | Noisier log with merge commits |
| Bisect cleanliness | Better — no merge commit noise | Workable but more nodes to traverse |
| Conflict experience | Repeated — once per replayed commit | Once — all conflicts in a single session |
| Conflict orientation | Flipped — ours=main, theirs=your work | Intuitive — ours=your branch |
| Safe when shared? | No — rewrites hashes, breaks others | Yes — merge commit is additive |
| Safe on private branch? | Yes | Yes |
| Audit trail of sync | Hidden — no record that sync happened | Visible — merge commit timestamps the sync |

Neither column is objectively better. They represent different values: rebase values a legible final history over a literal record of how work happened. Merge values accuracy of record over legibility.

---

### Why this is usually a team-standardized choice, not a per-person one

This is the subtlest point in the lesson, and it matters. Rebase and merge are not merely personal preferences that coexist harmlessly on a shared repository. They interact in ways that create friction when different people use different strategies on the same codebase.

If half the team rebases and half the team merges, the resulting log is inconsistent and harder to reason about. Code review tools and CI systems expect consistency in how branches relate to main. Some code review platforms record inline comments on specific commit SHAs; if you rebase after a review cycle, those comments are orphaned because the SHAs changed.

More concretely: if you and a colleague are both working off branches from the same base, and you rebase your branch (creating new SHA s), and your colleague is building on top of your branch (perhaps you are in a stacked-PR workflow), your rebase just broke their branch. This is not a corner case; it is a normal working pattern that rebase makes dangerous.

For these reasons, most teams pick a strategy and apply it consistently. The choice is usually documented in a CONTRIBUTING file or onboarding guide. When you join a team, you adopt the team's strategy. When you are setting up a new repository, you make a deliberate choice and record it. Rung 10 covers how to design and encode workflow decisions like this as policy.

---

### The ours/theirs orientation flip as a known trap

This deserves its own focused paragraph because it is the single most common source of silent data loss during rebase conflict resolution.

When you are on your feature branch and run `git merge main`, Git's internal framing is: I am trying to incorporate "theirs" (main) into "ours" (my branch). If a conflict marker shows `<<<<<<< HEAD` at the top and `>>>>>>> main` at the bottom, HEAD is your code (ours) and main is the incoming change (theirs). The conflict tools label their panels accordingly.

When you are on your feature branch and run `git rebase main`, Git internally detaches your commits and replays them on top of main. During the replay of each commit, Git's framing is: the base I am replaying onto is "ours" and the commit I am currently applying is "theirs." So `<<<<<<< HEAD` in a rebase conflict is main's code (the base), and the `>>>>>>> <commit-SHA>` section at the bottom is your feature work being applied. Ours and theirs have swapped relative to what you are used to in a merge.

If you are using a three-panel merge tool, the panel labels will reflect this. If you are resolving by hand in a text editor, you can misread which side is which and accept the wrong version. The usual tell is that after resolving, your feature's changes are gone and the file looks like it came directly from main. Always double-check: after a rebase conflict resolution, does my feature's logic actually appear in the resolved file?

The fix is awareness. Before resolving any rebase conflict, remind yourself: in a rebase, "ours" is the branch being rebased onto (main), and "theirs" is my work. The `--rebase-merges` flag and rerere (covered in Rung 5) can reduce how often you face this, but they do not eliminate the need to understand the orientation.

---

## The Workflow (copy this)

This is the procedure to run whenever you want to sync your feature branch with the current state of the integration branch. Do this before opening a PR, before a code review, whenever CI is failing on stale-base reasons, or on any working day your branch has been idle.

**Step 1: Fetch without merging.**

```
git fetch origin
```

Fetch downloads all new commits and updates your remote-tracking refs (for example, `origin/main`) without changing any local branch. This is the safe first move. You now have the latest state of main locally without having disturbed anything.

**Step 2: Check the divergence.**

```
git log HEAD..origin/main --oneline
```

This shows every commit on `origin/main` that is not on your branch. If the output is empty, you are up to date and nothing needs to be done. If there are commits, these are the ones you need to absorb.

It is also useful to look at it from the other direction:

```
git log origin/main..HEAD --oneline
```

This shows your commits that are not on main yet. Together these two commands give you the full picture: X commits you are behind, Y commits you are ahead.

**Step 3: Update your local main (optional but tidy).**

```
git checkout main
git merge --ff-only origin/main
git checkout -
```

This fast-forwards your local `main` branch to match origin without creating a merge commit (`--ff-only` fails if a fast-forward is not possible, which protects you from accidentally creating a merge on main). Then you return to your feature branch.

**Step 4a: If your team uses rebase-to-update.**

```
git rebase origin/main
```

Git replays your commits one at a time on top of `origin/main`. If there are no conflicts, it completes silently. If there are conflicts, it pauses at the first conflicting commit and asks you to resolve.

For each conflict:
- Open the conflicting file. Read the markers carefully, remembering the orientation: `<<<<<<< HEAD` is main's version, `>>>>>>> <sha>` is your work.
- Edit the file to reflect the correct final state (your work applied correctly on top of main's changes).
- Stage the resolution: `git add <file>`
- Continue the rebase: `git rebase --continue`

If at any point you want to abort and return to exactly where you started: `git rebase --abort`

After a successful rebase, your branch's commits have new SHAs. Your local branch has moved but `origin/<your-branch>` has not. You must force-push (see Step 6).

**Step 4b: If your team uses merge-from-main.**

```
git merge origin/main
```

Git performs the merge in a single operation. If there are conflicts, it stages the conflicting files and pauses. Resolve each conflict, `git add` the files, and then `git merge --continue` (or `git commit`) to complete the merge commit.

The ours/theirs orientation here is intuitive: HEAD (your branch) is ours, `origin/main` is theirs.

```mermaid
flowchart TD
    A["git fetch origin"] --> B["git log HEAD..origin/main<br/>(check divergence)"]
    B --> C{"Team strategy?"}
    C -->|Rebase-to-update| D["git rebase origin/main<br/>(resolve conflicts per commit)"]
    C -->|Merge-from-main| E["git merge origin/main<br/>(resolve conflicts once)"]
    D --> F["Run tests"]
    E --> F
    F --> G{"Build green?"}
    G -->|Yes| H{"Rebased or merged?"}
    H -->|Rebased| I["git push --force-with-lease"]
    H -->|Merged| J["git push origin branch"]
```

*Steps 1 through 6 collapse into one decision point, and how you push at the end depends on which side you took.*

**Step 5: Verify the build.**

Before pushing, verify that the sync did not introduce a broken state:

```
# Whatever your project's check command is — examples:
npm test
./gradlew test
make test
```

If the build is green, you are safe to push. If it is red, you have a semantic conflict — the code merged cleanly but the resulting behavior is broken. This situation is covered in Rung 5.

**Step 6: Push your updated branch.**

If you merged (Step 4b), a regular push is fine because you only added commits; you did not rewrite history:

```
git push origin <your-branch>
```

If you rebased (Step 4a), your branch's history has been rewritten. A regular push will be rejected because the remote history and local history have diverged. You must force-push, but use `--force-with-lease` rather than `--force`:

```
git push --force-with-lease origin <your-branch>
```

`--force-with-lease` checks that `origin/<your-branch>` is still at the SHA you last fetched before it overwrites. If someone else pushed to your branch in the meantime (which should not happen on a private feature branch, but does happen if you are working across machines), the push will fail safely rather than silently discarding their work. `--force` skips that check and is a footgun. Always use `--force-with-lease`.

---

## Produce the Artifact

The lesson handle is two things: a graph comparison and a decision note.

**Part 1: The graph comparison.**

Set up a minimal repository with a main branch that advances while a feature branch sits idle, then update the feature branch both ways (in separate clones or by resetting and replaying). Run `git log --oneline --graph --all` in each case and capture the output. It will look approximately like this:

```
SCENARIO A — updated by rebase
================================

* a3f1bc2 (HEAD -> feature-x) Add input validation
* 9c84d1a Add endpoint skeleton
* f2a0e71 (origin/main, main) Fix login timeout bug        <- main's latest
* 88b3c0d Add rate limiting middleware
* c441210 Initial setup

(Note: the two feature commits now sit cleanly on top of main.
 Their original SHAs — before the rebase — no longer exist.)


SCENARIO B — updated by merge
==============================

*   d70f119 (HEAD -> feature-x) Merge branch 'main' into feature-x
|\
| * f2a0e71 (origin/main, main) Fix login timeout bug
| * 88b3c0d Add rate limiting middleware
* | 7c931da Add input validation
* | 4b820fa Add endpoint skeleton
|/
* c441210 Initial setup

(Note: main's commits appear on one track, feature commits on the other.
 The merge commit at the top shows when the sync happened.)
```

Annotate the graph with two observations per scenario:
1. What a code reviewer sees when looking at the PR's commit list.
2. What `git bisect` would encounter if it searched this range.

**Part 2: The team decision note.**

Write a short prose document (one page, plain text or markdown) in the following shape:

```markdown
# How [Team Name] Keeps Feature Branches Current

## Our choice
We use [rebase-to-update / merge-from-main] when syncing feature branches
with the integration branch.

## Why
[2-4 sentences. E.g.: We value a linear history because our team does
 post-merge bisect investigations regularly and merge-commit noise slows
 those searches. We have agreed that feature branches are private until
 the PR is opened, so rebasing is always safe.]

## When this rule does NOT apply
[Edge cases where you deviate. E.g.: Shared spike branches used by more
 than one engineer are synced by merge-from-main only, because rebasing
 a shared branch breaks other engineers' local copies.]

## How to do it
[Point to the step-by-step procedure or paste the commands here.]

## How to handle conflicts during a rebase
[One paragraph on the ours/theirs orientation flip. Link to the conflict
 resolution guide if you have one.]
```

This document is the artifact. It forces you to state the choice, reason about it, and handle the edge case — which is the full cognitive loop of this lesson.

---

## Pitfalls

**Pitfall 1: Never syncing until the pull request is open.**

The tell: you open a PR and it immediately shows dozens of conflicts with main. Reviewers have to sift through conflict-resolution noise in addition to your actual changes. The PR takes two days to merge because the conflicts touch files that are also being edited by others, creating a race against further divergence.

Fix: sync at the start of every working session on a feature branch. Do not wait until you are "done." Running `git fetch origin && git log HEAD..origin/main --oneline` takes five seconds and tells you exactly how far behind you are. Absorb divergence when it is small — a few commits — rather than when it is a wall.

---

**Pitfall 2: Rebasing a branch others have pulled.**

The tell: a colleague sends a message saying "my branch is broken, all my commits are now showing as duplicates" or "I pulled and now I have a bunch of conflicts with my own work." You realize you force-pushed a rebase after they had already pulled the branch.

Fix: if anyone other than you has pulled your branch, do not rebase it. Merge-from-main is the safe option on a shared branch. If you are unsure whether someone has pulled your branch, ask or check your team's communication history before rebasing. For branches that are genuinely private (you are the only one who has ever pushed or pulled them), rebasing is safe.

---

**Pitfall 3: Using `--force` instead of `--force-with-lease`.**

The tell: you pushed a rebase with `git push --force` and later discovered that a commit your colleague pushed to your branch (perhaps a small fix from a code review) had been silently discarded. Nothing warned you; the push succeeded.

Fix: alias `push --force` out of your workflow. Use `git push --force-with-lease origin <branch>` whenever you need to force-push. The lease checks that you are overwriting exactly what you last fetched; if the remote has moved (someone pushed since your last fetch), the push is rejected and you can decide how to proceed with full information.

---

**Pitfall 4: Resolving rebase conflicts backwards because of the ours/theirs flip.**

The tell: after finishing a rebase, you discover that the file looks exactly like main's version. Your feature code is gone. Or: you accepted "ours" in a conflict tool intending to keep your feature work, but "ours" in a rebase context means main, so you accepted main's version and discarded your own.

Fix: before resolving any conflict during a rebase, say aloud (or in a comment): "In a rebase, ours = main, theirs = my feature work." Open the conflict markers and verify which side contains your feature logic before choosing. If your merge tool has labeled panels, verify the label-to-content mapping matches this orientation before clicking "accept ours" or "accept theirs."

---

**Pitfall 5: Merging main into the feature branch so frequently that the history becomes unreadable.**

The tell: `git log --oneline --graph` on the feature branch shows a dozen "Merge branch 'main' into feature-x" commits. Reviewers cannot follow the feature's logical progression because every two or three feature commits is interrupted by a merge commit. The PR diff is clean, but the commit history is a mess.

Fix: if you are on a team that uses merge-from-main, merge less frequently — once per session, or once when main has moved far enough to matter, not automatically every morning. If cleaner history is a priority, the team may want to adopt rebase-to-update instead. Squash-merging at PR time (squashing all branch commits into one commit on main) is another escape hatch, though it loses commit granularity permanently.

---

**Pitfall 6: Rebasing a branch that was branched off another feature branch (stacked branches).**

The tell: you have a branch B based on branch A (a stacked PR setup). Someone asks you to rebase B onto main. You do so. Now B's history begins at main's tip, not A's tip, and if B shared commits with A, you may have duplicated or lost work.

Fix: be careful with stacked branches. Rebasing a mid-stack branch onto main requires rebasing with `--onto` to specify exactly where the replayed commits should land, not a simple `git rebase main`. Before doing any rebase in a stacked branch setup, draw the DAG on paper or in your terminal with `git log --oneline --graph --all` and confirm what you expect to happen. When in doubt, create a backup branch before rebasing (`git branch backup-feature-b`) so you can recover if the rebase produces an unexpected result.

---

## Terms Used

- **Divergence**: The state where two branches share a common ancestor but each has commits the other does not. Divergence grows over time as main advances and your branch stays still.

- **Integration branch**: The branch everyone merges into and pulls from as the shared baseline — typically `main`, `master`, or `trunk`. The authoritative record of the project's current state.

- **Rebase**: A Git operation that lifts commits off their current base and replays them on top of a different base. Used to update a feature branch by replaying its commits on top of the latest main, producing a linear result.

- **Merge**: A Git operation that combines the histories of two branches into a new merge commit with two parents. Preserves the original shape of both branches' histories.

- **Merge commit**: A commit with two parent commits, created when two lines of history are joined. Contains no new code changes — its content is the reconciled state of both parents. Recorded permanently in the history.

- **Fast-forward**: A merge where the target branch has no commits the source branch does not already contain. Git can advance the pointer forward without creating a merge commit. The result is identical to a rebase in terms of history shape.

- **Linear history**: A commit graph where every commit has exactly one parent — a single unbroken chain from the beginning of the project to the present. Produced by rebase workflows.

- **force-with-lease**: A safer variant of `git push --force` that fails if the remote branch has moved since you last fetched. Prevents silently overwriting commits that someone else pushed after your last fetch.

- **ours / theirs (rebase orientation)**: In a rebase conflict, "ours" refers to the branch being rebased onto (the base, usually main) and "theirs" refers to the commits being replayed (your feature work). This is the opposite of the merge orientation, where "ours" is your current branch.

- **Branch update strategy**: The team's documented decision about whether to use rebase-to-update or merge-from-main when syncing feature branches with the integration branch. Should be consistent across the team and recorded in onboarding materials.

---

## Going Deeper

**Read:**

- The Git documentation for `pull.rebase` (a config option that makes `git pull` rebase instead of merge by default) and `rebase.autoStash` (which automatically stashes and re-applies uncommitted changes around a rebase). Understanding these helps you decide how to configure your local environment to match your team's strategy without extra manual steps.

- The documentation for `--force-with-lease` in `git push --help`. The exact semantics of the lease check and when it can still be fooled (in particular: if you ran `git fetch` recently, the lease reflects the fetched state, which may already differ from what your colleague sees) are worth understanding precisely.

**Practice:**

- Set up a test repository with two branches that have diverged by at least three commits each. Update the feature branch first by rebase, run `git log --oneline --graph --all`, and capture the output. Then reset the feature branch to its original state (before the rebase) using `git reflog` to find the pre-rebase SHA, and update it by merge. Capture that output too. Put them side by side. This concretely shows what each strategy produces, which is the lesson's artifact.

- Practice introducing a conflict intentionally: edit the same line in the same file on both main and your feature branch, then perform both a rebase-based sync and a merge-based sync and observe how the conflict resolution experience differs — especially the ours/theirs orientation.

- Look up `git rerere` (Reuse Recorded Resolution). After practicing conflict resolution, rerere can record your resolutions and replay them automatically if the same conflict appears again (common on long-lived branches that are synced repeatedly). You will use rerere more formally in Rung 5.

**Bridge to Rung 5:**

Both rebase and merge can surface conflicts — hunks where Git cannot automatically reconcile two versions of a file. Rung 4 taught you how to decide which sync strategy to use and how to reach the conflict. Rung 5 teaches you how to resolve conflicts well once you are in them: reading the diff3 format that shows the common ancestor alongside both sides, using `rerere` to avoid re-resolving the same conflict twice, and — most importantly — recognizing that a clean merge is not the same as a correct one. Git can merge two branches without any conflict markers and still produce a codebase that does not compile, fails tests, or has contradictory business logic. Rung 5 calls these semantic conflicts, and they are the ones Git cannot see.
