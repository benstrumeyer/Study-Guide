# The Reflog, Recovery, and the Stash
> **Nothing is truly lost**: the reflog journals every HEAD move, and unreferenced commits survive until garbage collection runs — so almost every "I destroyed my work" situation is recoverable.

**Tier:** Expert  ·  **Lesson handle:** Deliberately destroy work three ways — a hard reset, a deleted branch, and an aborted rebase — and recover each using the reflog or ORIG_HEAD, narrating why the commits survived and how `reset --soft/--mixed/--hard` differ in what they move.

---

## Intuition

Imagine you are working at a desk covered in drafts. Every time you move a sticky note from one pile to another, a security camera overhead records the exact timestamp and where the note was before and after. Now imagine you accidentally sweep a whole pile of papers into the trash. You panic — but then you remember the footage. You rewind the tape, see exactly which papers were in that pile and in what order, fish them out of the bin (they are still there, just unlabeled), and put them back.

That camera is the **reflog**. The papers in the trash are **unreferenced commits**. The key insight that makes recovery possible is this: when Git "loses" a commit — after a hard reset, after you delete a branch, after a rebase rewrites history — it does not immediately destroy the underlying commit object. It just removes the label pointing to it. The commit sits in the object database, fully intact, until Git's garbage collector decides to prune objects that nothing references. That pruning does not happen constantly; you typically have a comfortable window (weeks by default) to recover.

The reflog is the mechanism that makes the "rewind the tape" step possible. It is a local journal, private to your repository, that records every position HEAD and each branch pointer has occupied. Every checkout, every commit, every reset, every rebase step — all logged, timestamped, with a short description of what caused the move.

Once you internalize that model, `git reset --hard` stops being terrifying. It is not a shredder. It is a label-mover with a very emphatic flag.

---

## What's Actually Happening

### The reflog is a set of append-only log files

Inside `.git/logs/` you will find two things:

- `.git/logs/HEAD` — a line for every time HEAD moved, regardless of which branch it pointed at
- `.git/logs/refs/heads/<branch>` — a line for every time that specific branch tip moved

Each line has the format:

```
<old-sha> <new-sha> <author> <timestamp> <timezone>  <description>
```

For example:

```
a3f9c12 7b2e841 Ben Strumeyer <ben@example.com> 1718200001 -0500  commit: add login form validation
7b2e841 0000000 Ben Strumeyer <ben@example.com> 1718200100 -0500  Branch: renamed refs/heads/main to refs/heads/trunk
```

Git writes to this file automatically. You never have to opt in. The only time you do not have a reflog entry is in a brand-new repository with zero commits, or if you cloned with `--no-local` on some unusual setups. For every normal local workflow, the reflog is always there.

### Unreferenced commits survive garbage collection — for a while

When you run `git reset --hard HEAD~3`, Git moves your branch pointer back three commits. The three commits you "lost" are now unreferenced: no branch, no tag, no HEAD points to them. But they are still sitting in `.git/objects/` as blob/tree/commit files. Git's garbage collector (`git gc`) only removes objects that have been unreferenced for longer than a configurable grace period. The default is typically around 30 days for reflog entries and 14 days for completely unreferenced objects — but verify the current defaults (`gc.reflogExpire`, `gc.pruneExpire`) in the official docs for your Git version rather than relying on those numbers exactly.

The practical implication: unless you manually ran `git gc --prune=now` or a significant amount of time has passed, the commits you "lost" are recoverable.

### ORIG_HEAD: the single-shot recovery anchor

Several operations that move HEAD significantly — `merge`, `rebase`, `reset`, `am` — write the previous position to `.git/ORIG_HEAD` before they start. This is a one-level undo shortcut:

```bash
git reset --hard ORIG_HEAD
```

It is simpler than consulting the reflog for a single undo. The limitation is that it only stores *one* previous position. If you run two such operations in a row, the second overwrites ORIG_HEAD with the intermediate position, not your original starting point. For deeper recovery, use the reflog directly.

### reset's three modes: what each one moves

`git reset` operates on up to three things: the branch pointer (which commit HEAD refers to), the index (the staging area), and the working tree (the actual files on disk). The three modes differ in how far down that stack they reach:

| Mode | Branch pointer | Index | Working tree |
|------|---------------|-------|--------------|
| `--soft` | Moved | Unchanged | Unchanged |
| `--mixed` (default) | Moved | Reset to that commit | Unchanged |
| `--hard` | Moved | Reset to that commit | Reset to that commit |

A concrete way to remember this:

- **`--soft`**: "I want to recommit these as something different." Your staged changes and working tree stay exactly as they are. The commits you reset past are now reflected as staged diffs, ready to be combined into a new commit.
- **`--mixed`**: "I want to unstage everything and reconsider." The index is wiped back to the target commit, so your changes are now in the working tree as unstaged modifications. Nothing on disk is deleted.
- **`--hard`**: "Make the working tree match this commit exactly." Everything — staged and unstaged — is overwritten to match the target. This is the mode people fear. It is the only one where untracked files are *not* touched (that is `git clean`'s job), but tracked file changes you had not committed are gone from disk.

The critical word in that last sentence: "tracked." Untracked files survive `--hard`. Only tracked files that had modifications are overwritten.

### Stash: a lightweight commit pair under the hood

`git stash` is often described as "saving work in progress." Mechanically, it creates two commit objects (occasionally three) and points a special ref at them:

1. A commit for the index state at stash time
2. A commit for the working-tree state at stash time (parent: the index commit, grandparent: HEAD)

These commits live at `refs/stash` and form a stack. `git stash list` reads that stack. `git stash pop` applies the top entry and drops the ref. Because stash entries are real commits, they appear in `git reflog refs/stash` and survive `git reset --hard` on HEAD — they are stored on a separate ref entirely.

By default, `git stash` does not include untracked files. Pass `-u` (or `--include-untracked`) to include them, or `-a` (--all) to include gitignored files as well.

---

## The Workflow (copy this)

The following exercise takes you through three deliberate "disasters" and their recoveries. Run every command in a scratch repository — do not use a repository with real work you care about.

### Setup: create a playground repository

```bash
mkdir git-rescue-lab && cd git-rescue-lab
git init
git config user.email "you@example.com"
git config user.name "You"

# Create a short history: five commits
for i in 1 2 3 4 5; do
  echo "line $i" >> story.txt
  git add story.txt
  git commit -m "commit $i"
done

git log --oneline
# You should see five commits, newest on top
```

Note the hash of commit 3 — call it `<hash3>`. Note the hash of commit 5 — call it `<hash5>`.

---

### Disaster 1: Hard reset that "loses" commits

```bash
# Blow away the last two commits with a hard reset
git reset --hard HEAD~2

git log --oneline
# Only commits 1-3 visible. Commits 4 and 5 appear gone.

cat story.txt
# Only three lines. The file content was reset too.
```

**Recovery via reflog:**

```bash
git reflog
# You will see something like:
# <hash3>  HEAD@{0}: reset: moving to HEAD~2
# <hash5>  HEAD@{1}: commit: commit 5
# <hash4>  HEAD@{2}: commit: commit 4
# <hash3>  HEAD@{3}: commit: commit 3
# ...

# The hash next to "commit: commit 5" is your target. Copy it.
git reset --hard <hash5>

git log --oneline
# All five commits are back.
cat story.txt
# Five lines. Fully restored.
```

**Why it worked:** The reset moved the branch pointer back to commit 3, but commits 4 and 5 still existed as objects in `.git/objects/`. The reflog recorded `HEAD@{1}` as the position just before the reset, which pointed straight at commit 5.

---

### Disaster 2: Deleted branch

```bash
# Create a feature branch with unique work
git checkout -b feature/experiment
echo "experimental feature" >> experiment.txt
git add experiment.txt
git commit -m "experiment: new feature"

# Note the hash
git log --oneline -1
# <hashF>  experiment: new feature

# Switch back to main and delete the branch without merging
git checkout main
git branch -D feature/experiment

# The branch ref is gone. experiment.txt never made it to main.
ls experiment.txt
# No such file.
```

**Recovery via reflog:**

```bash
git reflog
# Look for the line referencing "experiment: new feature"
# HEAD@{1}: commit: experiment: new feature   (<hashF>)

# Option A: recreate the branch pointing at that commit
git branch feature/experiment <hashF>
git checkout feature/experiment
ls experiment.txt      # back

# Option B: cherry-pick or reset to that commit directly
# git cherry-pick <hashF>
```

**Why it worked:** Deleting a branch removes the file `.git/refs/heads/feature/experiment`. But the commit object `<hashF>` is still in the object store, and `HEAD@{1}` in the reflog still names it. The ref was gone; the data was not.

---

### Disaster 3: Botched rebase

```bash
# Reset to a clean main with five commits
git checkout main   # assuming you are on feature; adjust if needed
git log --oneline   # confirm five commits

# Create a topic branch
git checkout -b topic
echo "topic work" >> topic.txt
git add topic.txt
git commit -m "topic: important work"

# Simulate a rebase gone wrong: start an interactive rebase and abort
# (We use --onto to demonstrate; in real life this might be a conflict-ridden rebase)
git rebase --onto HEAD~1 HEAD~1
# or trigger a conflict scenario. For the lesson, simulate with a hard reset mid-rebase:

# Safer simulation: just do a rebase onto an earlier point, then abort
git rebase HEAD~3
# If no conflicts, it succeeds cleanly — let's force a messier scenario instead:

# Realistic scenario: rebase that scrambles things
# Start over: hard reset topic to a known clean state with two commits
git reset --hard HEAD
# Now run a rebase that will conflict
echo "conflict bait" > story.txt
git add story.txt
git commit -m "topic: edit shared file"

git rebase main
# This will conflict because both branches modified story.txt
# When the conflict appears:
git rebase --abort

git log --oneline
# You are back to exactly where you were before the rebase started
```

**Recovery via ORIG_HEAD (when rebase completes but was wrong):**

```bash
# Suppose the rebase finished but produced wrong results
# ORIG_HEAD points to where topic was before the rebase started
git reset --hard ORIG_HEAD

# Or via reflog if ORIG_HEAD was clobbered:
git reflog
# Find the line: "rebase (start): checkout main" or similar
# The entry just before that line is your pre-rebase tip
git reset --hard HEAD@{N}   # substitute the right N
```

**Why it worked:** `git rebase` writes your branch's original tip to `ORIG_HEAD` before it begins replaying commits. If the rebase completes but you dislike the result, `reset --hard ORIG_HEAD` is a one-command undo. If another operation ran after and clobbered `ORIG_HEAD`, the reflog still has the pre-rebase position labeled with "rebase (start)" so you can find it by inspection.

---

### Disaster 4 (bonus): Stash and recover

```bash
# Simulate mid-task interruption
echo "half-finished feature" >> wip.txt
git add wip.txt
echo "unstaged scratch" >> wip.txt   # modify after staging

git stash
# Working tree is clean. The staged and unstaged changes are saved.

git status
# Clean.

# Do some other work, come back, restore
git stash pop
# wip.txt is restored with both the staged and post-stage content merged back in.
```

**List and selectively apply stashes:**

```bash
git stash list
# stash@{0}: WIP on main: <hash> commit 5
# stash@{1}: WIP on main: <hash3> commit 3  (if you stashed earlier)

git stash apply stash@{1}   # apply without dropping from the stack
git stash drop stash@{1}    # then drop manually
```

---

## Produce the Artifact

Set up the lab above and produce a **recovery log**: a plain text file where you paste the output of each reflog inspection step and annotate it with one sentence per entry explaining what you see. Your log should cover all three disaster scenarios and look like this:

```
=== DISASTER 1: Hard Reset Recovery ===

$ git reflog (excerpt)
a3f9c12 HEAD@{0}: reset: moving to HEAD~2      # This is where I landed after the reset
7b2e841 HEAD@{1}: commit: commit 5             # This is the commit I need to recover
4d81c3a HEAD@{2}: commit: commit 4             # The penultimate commit
...

Recovery command: git reset --hard 7b2e841
Result: all five commits restored, story.txt has five lines.

=== DISASTER 2: Deleted Branch Recovery ===
...

=== DISASTER 3: Botched Rebase Recovery ===
...
```

The act of annotating each reflog entry forces you to read the log as a narrative rather than a wall of hashes. Once you can narrate it, you can navigate any real incident.

---

## Pitfalls

### Pitfall 1: Confusing `reset --hard` with `clean`

`git reset --hard <commit>` resets tracked files to match the target commit, but it does not touch untracked files. If you created new files that you never staged, they survive `--hard`. Conversely, if you want to remove untracked files, you need `git clean -fd`. Conflating these two commands leads either to "I thought I cleaned up" confusion or to accidentally deleting untracked work you wanted to keep.

**Fix:** Before any destructive operation, run `git status` and `git diff` so you know exactly what is tracked, staged, and untracked. Mentally separate the three categories before you act.

### Pitfall 2: Running `git gc --prune=now` after an accident

The one way to make commits truly unrecoverable is to prune unreferenced objects immediately after losing them. `git gc --prune=now` removes every object not reachable from any ref or reflog entry, right now, skipping the grace period. Never run this when you suspect you have lost work. Run it only as deliberate maintenance when you are certain the repository is clean.

**Fix:** If you have just had an incident, resist the urge to "clean up." Find your commits first, restore the refs, then optionally clean up later.

### Pitfall 3: Stashing and forgetting

Stash entries do not appear in `git log` (they are on a separate ref). It is easy to accumulate a long stash list and then stash something important that gets buried. `git stash apply` without specifying an entry applies the most recent — which may not be the one you meant.

**Fix:** Prefer named stashes for work you will need later: `git stash push -m "half-finished payment integration"`. Use `git stash list` before applying to confirm you are applying the right entry.

### Pitfall 4: Trusting ORIG_HEAD after a chain of operations

ORIG_HEAD is a single file that gets overwritten by each major operation. If you ran a rebase, then a merge, then tried `reset --hard ORIG_HEAD`, you are reverting the merge, not the rebase.

**Fix:** After any significant operation, immediately note or copy the hash you want to be able to return to. `git log --oneline -1` before and after is a one-second habit that saves much later grief. When ORIG_HEAD is ambiguous, go straight to the reflog.

### Pitfall 5: Using `reset --hard` on a shared branch

`reset --hard` followed by `push --force` rewrites public history. Collaborators who have already fetched those commits will have their local branches diverge silently. This is a team crisis, not just a personal one.

**Fix:** On shared branches, use `git revert` to create a new commit that undoes the unwanted change — that leaves history intact and is safe to push. Reserve hard resets for local, unshared branches. This topic is covered in depth in L09 (Rewriting History Safely).

### Pitfall 6: Expecting `git stash pop` to be conflict-free

If your working tree has diverged since you stashed (someone pushed changes, you rebased, etc.), applying the stash can produce merge conflicts. `git stash pop` is equivalent to `git stash apply` + `git stash drop` — if the apply step produces conflicts, the stash entry is *still dropped* in some Git versions, meaning you need to re-stash the merged result yourself.

**Fix:** Prefer `git stash apply` over `git stash pop` when you are uncertain about conflicts. Inspect the result before manually dropping the entry with `git stash drop`.

---

## Terms Used

**reflog**
A local, append-only journal stored in `.git/logs/` that records every position HEAD (and individual branch refs) has occupied, timestamped, with a short description of the operation that caused the move. Not transmitted during push/fetch — it is strictly local.

**reflog selector (HEAD@{N})**
A syntax for naming a position in the reflog. `HEAD@{0}` is the current position. `HEAD@{1}` is the position just before the last move. You can also use time-based selectors: `HEAD@{2.hours.ago}`.

**ORIG_HEAD**
A file at `.git/ORIG_HEAD` written by Git before operations that make large moves to HEAD (rebase, merge, reset, am). Contains the SHA1 of HEAD just before the operation started. Provides a one-step undo shortcut but is overwritten by the next such operation.

**unreferenced commit**
A commit object that no branch, tag, stash, or reflog entry points to. Such commits are candidates for garbage collection but survive until the grace period expires or `gc --prune=now` is run manually.

**garbage collection (`git gc`)**
The process that compresses loose objects into packfiles and prunes objects that have been unreferenced longer than the configured grace period. Runs automatically in the background under normal use. Running it manually with `--prune=now` immediately removes objects outside any grace period.

**`git reset --soft`**
Moves the branch pointer to the target commit. Leaves the index and working tree unchanged. Commits between the old and new tip appear as staged changes ready to recommit.

**`git reset --mixed`**
The default mode. Moves the branch pointer and resets the index to match the target commit. Leaves the working tree unchanged. Commits between old and new tip appear as unstaged modifications in the working tree.

**`git reset --hard`**
Moves the branch pointer, resets the index, and overwrites tracked files in the working tree to match the target commit exactly. Untracked files are not touched. The most thorough reset and the one that appears most destructive — but commits are still in the object store until GC runs.

**stash**
A pair of commit objects (one for the index, one for the working tree) stored under `refs/stash` rather than under any branch. Acts as a stack. `git stash push` adds to the top; `git stash pop` removes and applies the top entry.

**`git stash push -m "<message>"`**
Creates a named stash entry. Without `-m`, the entry is labeled with the branch name and HEAD commit message, which can be ambiguous when you accumulate many entries.

**`git stash apply`**
Applies a stash entry without removing it from the stash stack. Safer than `pop` when there might be conflicts.

**`git stash drop`**
Removes a stash entry from the stack without applying it.

**`git reflog expire`**
The command and configuration surface that controls how long reflog entries are retained before they are eligible for pruning. The defaults are intentionally long; shortening them reduces your recovery window.

---

## Going Deeper

**Experiment further with the object store.** After running the lab, use `git cat-file -p <hash>` on the commit hashes you recovered. You will see that the commit object you "lost" was sitting there unchanged the entire time — the object model from L04 makes this tangible. Understanding that commits are content-addressed and immutable is what lets you trust the recovery model completely.

**Study `git fsck --lost-found`.** For the rare case where even the reflog does not help — perhaps you cloned without history, or the reflog was explicitly expired — `git fsck --lost-found` walks every object in the database and writes dangling commits to `.git/lost-found/commit/`. It is the last resort before giving up.

**Understand `git rerere`.** When you are repeatedly rebasing a long-lived branch onto a rapidly-moving main, you hit the same conflicts over and over. `git rerere` (reuse recorded resolution) caches your conflict resolutions and re-applies them automatically. It is a natural companion to the rebase workflows from L07.

**Next rung — L09: Rewriting History Safely, Plus Bisect, Hooks, and Submodules.** Now that you know how to recover from history rewrites, L09 teaches you to perform them *intentionally and safely* on shared branches: force-with-lease instead of blunt force-push, `filter-repo` for large-scale history surgery, `git bisect` for binary-search debugging, hooks for automation, and submodules/subtrees for composing multiple repositories. The recovery skills you built here are the safety net that makes deliberate rewriting possible without dread.
