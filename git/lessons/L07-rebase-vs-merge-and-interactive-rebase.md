# Rebase vs. Merge, and Interactive Rebase
> **Replay vs. Record**: Rebase rewrites history by replaying commits onto a new base; merge preserves history by joining two lines of work into one commit.

**Tier:** Advanced  ·  **Lesson handle:** Take a messy feature branch and produce a clean, reviewable history via interactive rebase (squash WIP commits, reword messages, reorder, drop a mistake) — then explain why every rebased commit has a new hash and when doing this would be dangerous on a shared branch.

---

## Intuition

Imagine you are writing a novel. You drafted chapter 5 on a Post-it note, then scrawled chapter 6 on a napkin, then corrected chapter 5 in the margin of chapter 6. Before you hand the manuscript to your editor, you sit down and produce clean, properly sequenced pages. The content is the same — or nearly so — but the paper, the pen strokes, the sequence, and the page numbers are all new. Anyone who had photocopied your rough drafts is now holding something that no longer matches your official manuscript.

That is a rebase.

Now imagine the alternative: you hand both the rough drafts and the clean chapter to your editor along with a cover page that says "merge these together." The original rough drafts still exist in the archive. The cover page records that both lines of work happened. Anyone who had a photocopy of the rough drafts is fine — those still match real pages in the archive.

That is a merge.

Neither is wrong. They answer different questions about your history:

- **Merge** answers: "What two lines of work came together, and when?"
- **Rebase** answers: "What is the cleanest, most linear story of how we got here?"

The practical stakes are concrete. When a reviewer opens a pull request with forty commits — half of them "wip", "fix typo", "ugh", "actually this" — they cannot understand the work without archaeology. When the same PR arrives as five well-named commits, each self-contained and purposeful, review is a pleasure. Interactive rebase is the tool that turns the first into the second. It is not deception; it is editing.

The flip side is the golden rule: **never rebase commits that have already been shared with other people.** Because rebase produces new commits with new hashes, anyone who based work on the old hashes is now stranded. You will create diverging histories that require a force-push to fix, and that force-push will overwrite colleagues' work. This is not a philosophical preference — it is a practical constraint with real consequences.

---

## What's actually happening

### The merge path

From L06 you know that a three-way merge finds the common ancestor, computes two diffs, and applies both. The result is a **merge commit** — a commit with two parents. The DAG now has a branch and a join:

```
      A---B---C   feature
     /         \
D---E---F---G---H   main  (H is the merge commit)
```

`H` records that `C` and `G` were joined at this moment. The history is true: it shows that feature work happened in parallel with main. The graph is permanently non-linear.

Fast-forward merges (where main has not moved since the branch was created) avoid a merge commit by simply advancing the pointer. But if you want to preserve the fact that a feature branch existed, `git merge --no-ff` forces a merge commit even when fast-forward is possible.

### The rebase path

Rebase replays. Given the same starting graph:

```
      A---B---C   feature
     /
D---E---F---G   main
```

Running `git rebase main` while on `feature` tells Git:

1. Find the common ancestor of `feature` and `main` — that is `E`.
2. Collect every commit on `feature` that is not reachable from `main`: `A`, `B`, `C`.
3. For each of those commits in order, apply its diff on top of the new base (`G`), producing a new commit object.

The result:

```
              A'--B'--C'   feature
             /
D---E---F---G   main
```

`A'`, `B'`, `C'` are **new objects** with new hashes. They carry the same patch content as `A`, `B`, `C` (assuming no conflicts) but they have different parent pointers, different timestamps in most workflows, and therefore different SHA-1 hashes. The originals `A`, `B`, `C` still exist in the object database until garbage collection runs, but no ref points to them anymore — they are orphaned.

After the rebase, a merge from feature into main can be a **fast-forward**: main just slides its pointer forward to `C'`. The resulting history is perfectly linear:

```
D---E---F---G---A'--B'--C'   main
```

No merge commit. No branch shape. Just a straight line. This is why rebase is so popular for keeping `main` readable.

### Why new hashes are unavoidable

A commit object's hash is computed from its content: the tree it points to, its parent hash(es), the author, the committer, the timestamp, and the message. When rebase moves a commit onto a new parent, the parent field changes. A different parent field means a different hash. Even if the patch is byte-for-byte identical to the original, the commit is a different object. There is no way around this. It is not a quirk; it is the integrity guarantee of the content-addressed object model (covered in L04).

This is exactly why rebasing shared commits causes problems. If `B` is already in your colleague's repo, and you rebase to produce `B'` (same patch, different hash), your colleague's repo still has `B` — a commit that no longer appears in your branch history. Their history has diverged from yours at the point where `B` used to be. A `git pull` will try to merge, creating a confusing mess. A `git push --force` will overwrite their work.

### Interactive rebase: the editor opens the script

`git rebase -i <base>` works the same way mechanically, but before replaying anything, Git writes out a **todo list** — a plain text file — and opens your editor. Each line represents one commit and begins with a command word. You edit the file, save and close it, and Git executes the script top to bottom.

The available commands (verify current docs for exact syntax in your Git version):

| Command | Short | What it does |
|---------|-------|--------------|
| `pick` | `p` | Use this commit as-is |
| `reword` | `r` | Use this commit, but pause to edit the message |
| `edit` | `e` | Use this commit, then pause so you can amend or split it |
| `squash` | `s` | Meld this commit into the previous one; combine both messages |
| `fixup` | `f` | Meld into previous commit; discard this commit's message |
| `drop` | `d` | Delete this commit entirely |
| `exec` | `x` | Run a shell command between commits |
| `reorder` | — | Achieved by rearranging lines in the editor |

The todo list is ordered oldest-first (top = oldest, bottom = newest). Reordering lines reorders the replay. Deleting a line is equivalent to `drop`.

### Cherry-pick: the same machinery, one commit at a time

`git cherry-pick <hash>` applies one specific commit's diff onto your current HEAD, producing a new commit. This is identical to what rebase does for each commit in the range — it is the same replay machinery, just invoked manually for a single commit. You use it when you want to bring one fix from another branch without merging the whole branch.

---

## The workflow (copy this)

This workflow assumes you have a feature branch with messy history and want to clean it before opening a pull request. `main` is your integration branch.

### Part A — Standard rebase onto updated main

```bash
# 1. Ensure main is current
git checkout main
git pull

# 2. Switch back to your feature branch
git checkout feature/my-feature

# 3. Rebase onto main
git rebase main
```

If conflicts appear, Git stops and tells you which file is conflicted. Resolve it:

```bash
# 4a. Open the conflicted file, resolve, then stage
git add path/to/resolved-file

# 4b. Continue the rebase
git rebase --continue

# Or, if you decide this patch is no longer needed
git rebase --skip

# Or, abandon the entire rebase and return to where you started
git rebase --abort
```

After a clean rebase, your branch is linear on top of main. A merge into main can now fast-forward.

### Part B — Interactive rebase to clean up history

This is the core skill of this lesson. The goal: turn a messy sequence of WIP commits into a polished, reviewable set of commits.

```bash
# 1. Identify how many commits back you want to edit.
#    To see your branch commits since main:
git log main..HEAD --oneline

# 2. Start interactive rebase against the merge base
#    (the last commit that is on main, not on your branch)
git rebase -i main

# Or, if you know it is the last N commits:
git rebase -i HEAD~N
```

Your editor opens with a todo list like:

```
pick a1b2c3d Add authentication scaffold
pick e4f5a6b wip
pick 7c8d9e0 fix broken import
pick 1a2b3c4 more auth work
pick 5d6e7f8 typo
pick 9a0b1c2 actually finish auth
pick 3d4e5f6 add logout endpoint
pick 7a8b9c0 forgot to handle error case
```

Edit it to express your intent:

```
pick a1b2c3d Add authentication scaffold
squash e4f5a6b wip
squash 7c8d9e0 fix broken import
squash 1a2b3c4 more auth work
fixup 5d6e7f8 typo
fixup 9a0b1c2 actually finish auth
reword 3d4e5f6 add logout endpoint
pick 7a8b9c0 Handle error case in logout
```

Reading this script:
- Commits 1-6 will be melded into one. `squash` asks you to craft a combined message; `fixup` silently discards its message.
- Commit 7 ("add logout endpoint") will pause for you to write a better message.
- Commit 8 is already well-named; it stays as-is but gets a capital letter fix via the reword step of the previous commit's message.

Save and close the editor. Git replays. Where you used `squash`, it opens the editor again showing all the combined messages so you can write the final version. Where you used `reword`, it pauses for you to write a new message.

```bash
# 3. After the rebase, verify the history looks right
git log --oneline

# 4. Force-push to your remote feature branch
#    (this branch is yours alone — not yet merged)
git push --force-with-lease origin feature/my-feature
```

`--force-with-lease` is the safe version of `--force`. It refuses to push if the remote branch has commits you have not seen, which protects against accidentally overwriting a teammate's push to the same branch.

### Part C — Cherry-pick a single commit

```bash
# Bring commit abc1234 from another branch onto your current branch
git cherry-pick abc1234

# Cherry-pick a range (abc1234 through def5678, inclusive)
git cherry-pick abc1234^..def5678

# Cherry-pick without auto-committing (stage the changes only)
git cherry-pick --no-commit abc1234
```

---

## Produce the artifact

Set up the scenario yourself and work through it. These commands create a realistic messy branch:

```bash
# Create a fresh repo and an initial commit on main
mkdir rebase-practice && cd rebase-practice
git init
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"

# Simulate main moving forward
echo "config = {}" > config.py
git add config.py
git commit -m "Add config module"

# Create a feature branch
git checkout -b feature/auth

# Make a series of messy commits
echo "def login(): pass" > auth.py && git add auth.py && git commit -m "wip auth"
echo "from config import config" >> auth.py && git add auth.py && git commit -m "fix import"
echo "def logout(): pass" >> auth.py && git add auth.py && git commit -m "add logout"
echo "# typo fix" >> auth.py && git add auth.py && git commit -m "typo"
echo "def register(): pass" >> auth.py && git add auth.py && git commit -m "wip register"
echo "# done" >> auth.py && git add auth.py && git commit -m "actually done"

# Simulate main getting one more commit while you worked
git checkout main
echo "VERSION = '1.0'" > version.py && git add version.py && git commit -m "Add version file"
git checkout feature/auth
```

Now your branch is behind main by one commit, and has six messy commits. Your task:

1. Run `git log --oneline main..HEAD` to see your six commits.
2. Run `git rebase main` to bring in the version.py commit.
3. Run `git rebase -i main` and craft a todo list that produces exactly **two commits**:
   - One commit: "Add authentication module (login, logout, register)"
   - One commit: "Fix import from config"
4. After the rebase, run `git log --oneline` and confirm you see exactly two commits on top of main's history.
5. Inspect the resulting commits with `git show HEAD` and `git show HEAD~1` to verify the content is intact.
6. Write down the two commit hashes. Then ask yourself: if a colleague had cloned this repo and run `git fetch` to get your original six commits, what would happen to their repo now that you have replaced all six with two new commits?

---

## Pitfalls

### Rebasing shared commits

**Mistake:** Running `git rebase main` on a branch that colleagues have already checked out or based work on.

**Why it hurts:** Their repos have the old commit hashes. After your rebase, those hashes no longer appear in the branch history. When they fetch and try to merge or pull, Git sees diverged histories. Reconciling this often requires a force-push, which wipes their changes, or a messy manual reset.

**Fix:** The rule is simple — only rebase commits that exist solely in your local branch or your personal remote fork. Once a commit is on a shared branch (especially `main` or `develop`), treat it as immutable. If you must clean up shared history, coordinate with the entire team, communicate clearly, and use `--force-with-lease`.

### Forgetting to update main before rebasing

**Mistake:** Rebasing onto a stale local `main`.

**Why it hurts:** You appear to have a clean linear history, but when you push and CI runs, it discovers your branch is actually behind the remote `main` by several commits. Conflicts you thought you resolved are not resolved.

**Fix:** Always `git checkout main && git pull` before starting a rebase. Make it a habit that is as automatic as saving a file.

### Losing the original commits during a complex interactive rebase

**Mistake:** You squash or drop commits and then realize you needed one of them.

**Why it hurts:** The original commits are orphaned — no ref points to them — so a normal `git log` will not show them. It feels like they are gone.

**Fix:** They are not gone yet. The reflog (covered in L08) records every HEAD position. Run `git reflog` immediately, find the pre-rebase HEAD, and `git checkout <hash>` or `git reset --hard <hash>` to recover. The commits remain in the object database until garbage collection. This is why L08 (The Reflog, Recovery, and the Stash) is the rung that directly follows this one.

### Resolving conflicts incorrectly during rebase

**Mistake:** A conflict appears during replay of commit `B'`, and you resolve it by accepting "theirs" (main's version) everywhere. The change that commit `B` was supposed to introduce disappears.

**Why it hurts:** Unlike a merge conflict where both sides are clear from context, in a rebase "ours" is the new base (main) and "theirs" is your commit being replayed — which is the opposite of the intuition most people have. This is the most common source of silent data loss during rebase.

**Fix:** During a rebase, remember the orientation is flipped:
- `HEAD` / "ours" = the new base you are rebasing onto
- "theirs" = the commit being replayed from your branch

When in doubt, open the three-way diff explicitly:

```bash
git diff --ours    # what the base has
git diff --theirs  # what your commit tried to introduce
git diff           # the current unresolved conflict
```

Read each conflict marker carefully. When in doubt, `git rebase --abort` and study the situation before retrying.

### Using `--force` instead of `--force-with-lease`

**Mistake:** After a rebase, running `git push --force origin feature-branch` reflexively.

**Why it hurts:** If a teammate pushed to your branch since your last fetch (perhaps adding a review comment fix), `--force` silently overwrites their commit. You will not notice until they complain.

**Fix:** Default to `git push --force-with-lease`. It checks that the remote is in the state you last saw it. If it has moved, the push is rejected and you can reconcile first. The only cost is a tiny extra network check.

### Reordering commits that depend on each other

**Mistake:** In the interactive rebase todo list, you move commit `B` above commit `A`, but `B`'s patch requires a file that `A` created.

**Why it hurts:** When Git tries to replay `B` on top of `A`'s parent (before `A` existed), the patch will fail — the target file does not exist yet. You will land in a conflict that does not make semantic sense.

**Fix:** Before reordering, think about dependencies. If `B` uses something that `A` introduced, `A` must come first. When reordering siblings that touch unrelated files, reordering is safe. When unsure, do a dry run: reorder, and if conflicts appear immediately, abort and reconsider the ordering.

### Squashing too aggressively

**Mistake:** Squashing twenty commits into one enormous commit with a vague message like "Implement feature X".

**Why it hurts:** A single giant commit is hard to review, impossible to bisect meaningfully (L09), and provides no granularity for `git blame`. The whole point of cleaning history is to produce commits that are each self-contained and comprehensible — not to collapse everything into one blob.

**Fix:** Aim for commits that answer the question "why was this change made?" A useful rule of thumb: each commit should be something you would be comfortable reverting independently if it caused a regression. That usually means five to fifteen commits for a typical feature, not one.

---

## Terms used

**Rebase**
The operation of taking a sequence of commits and replaying them on top of a new base commit. Each replayed commit is a new object with a new hash. The original commits become orphaned.

**Replay**
The mechanism by which rebase (and cherry-pick) work: Git computes the diff introduced by each commit and applies that diff on top of the current HEAD, then records the result as a new commit.

**Base commit / merge base**
The most recent common ancestor of two branches — the commit from which they diverged. `git merge-base branch1 branch2` finds it explicitly.

**Fast-forward merge**
A merge that simply advances a branch pointer to the tip of another branch, possible only when the target branch has no commits that the source branch does not also have. Produces no merge commit.

**`--no-ff`**
A merge flag that forces a merge commit even when a fast-forward would be possible. Useful when you want to preserve the fact that a feature branch existed.

**Interactive rebase (`rebase -i`)**
A mode of rebase that pauses before replaying and presents a todo list for you to edit. Each commit can be picked, reworded, edited, squashed, fixed up, dropped, or reordered.

**Todo list**
The plain-text script that `git rebase -i` writes and opens in your editor. Each line is a command and a commit hash. Editing this file is how you direct the rebase.

**`pick`**
The default interactive rebase command: use the commit as-is.

**`squash` / `s`**
Meld this commit into the commit above it in the todo list; prompt you to combine their messages.

**`fixup` / `f`**
Like squash, but silently discard this commit's message. Useful for tiny corrections that don't deserve message space.

**`reword` / `r`**
Replay the commit as-is but pause to let you edit the commit message.

**`edit` / `e`**
Pause after applying this commit so you can amend it or split it into multiple commits with `git reset HEAD~` followed by individual `git add` and `git commit` calls.

**`drop` / `d`**
Delete this commit from history entirely. Equivalent to removing its line from the todo list.

**`exec` / `x`**
Run a shell command between commits during replay. Useful for running tests after each step to ensure every intermediate commit is clean.

**Cherry-pick**
The operation of applying a single specific commit's diff onto the current HEAD as a new commit. Uses the same replay machinery as rebase but applied to one commit rather than a range.

**`--force-with-lease`**
A safer alternative to `--force` for pushing after a rebase. Rejects the push if the remote branch has commits you have not fetched, protecting against accidentally overwriting teammates' work.

**Orphaned commit**
A commit that no ref (branch, tag, or stash) points to, directly or transitively. Orphaned commits are invisible to normal `git log` but remain in the object database until garbage collection.

**Golden rule of rebase**
Never rebase commits that have already been shared with other people (pushed to a shared branch and fetched by others). Doing so produces new hashes for commits that others have by their old hashes, causing diverged histories.

---

## Going deeper

**Splitting a commit with `edit`:** When a commit does too many things, use `reword`'s cousin `edit` in the todo list. Git replays the commit and pauses. Run `git reset HEAD~` to unstage it, then stage and commit the pieces separately. Run `git rebase --continue` when done.

**`git rerere` (Reuse Recorded Resolution):** If you rebase a long-lived branch onto main repeatedly, you will hit the same conflict every time. `git rerere` records your resolutions and replays them automatically. Enable it with `git config --global rerere.enabled true`.

**`--autosquash`:** If you name a commit `fixup! <original message>` or `squash! <original message>`, Git can automatically place and label it in the interactive rebase todo list. Pair with `git commit --fixup=<hash>` to create these automatically.

**Rebase onto a specific commit:** `git rebase --onto <newbase> <upstream> <branch>` is the full three-argument form, useful when you want to transplant a range of commits to a completely different part of the tree — not just a different tip of the same branch.

**When to merge and when to rebase — a practical heuristic:**
- Rebase before submitting a pull request to produce clean, linear, reviewable history.
- Merge when integrating a completed, reviewed pull request into the main branch, especially if you want the history to show that a feature branch existed.
- Never rebase after a pull request is merged or after others have fetched your branch.

**Bridge to L08:** Now that you know how to rebase — and that it orphans commits and can feel irreversible — the obvious question is: what happens when you rebase badly? The next rung covers the reflog: the hidden record of every HEAD move that makes every rebase, every `reset --hard`, and every accidental branch deletion recoverable as long as garbage collection has not run. Once you understand the reflog, no rebase is truly terminal.
