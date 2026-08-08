# Branches and HEAD: Pointers, Not Folders

> **Branches are labels, not containers**: a branch is a forty-byte text file pointing at a single commit — switching branches moves a pointer, not a folder.

**Tier:** Novice  ·  **Lesson handle:** Demonstrate that a branch is a one-line file under `refs/` by creating two branches off one commit, switching between them, and entering then escaping a detached-HEAD state — narrating at each step exactly where HEAD, the branch ref, and the working tree point.

---

## Intuition

Imagine a library with a massive card catalogue. Every book in the library already exists on the shelves — none of them move. A "branch" in this library is just a sticky note you write a shelf number on. You can create a hundred sticky notes that all say "Shelf 42" and it costs you nothing: no books are copied, no shelves are duplicated. When you walk to a new sticky note and follow whatever shelf number it points to, you land in front of a different (or identical) set of books — but the books themselves never moved.

That is exactly what a Git branch is. The commits — the snapshots you created in L01 and L02 — sit permanently in the object store. A branch is just a sticky note: a plain text file containing one hash, forty hex characters, pointing at the most recent commit on that line of work.

When you run `git branch feature`, Git creates a new sticky note that currently says the same shelf number as the one you already had. Zero new commits are created. Zero files are copied. The only new thing on disk is a sixty-byte file.

When you run `git switch feature`, Git reads that sticky note, finds the commit it points to, reads the tree that commit describes, and writes those file contents into your working directory. The files appear to "change" because different commits can contain different versions of files — but the mechanism is pointer movement, not folder copying.

HEAD is a second-order sticky note: instead of pointing at a shelf number (a commit hash), it usually points at another sticky note (a branch name). HEAD says "I am currently on branch `main`", and `main` says "the latest commit is `a3f9c2b`". This chain — HEAD → branch → commit — is everything.

When HEAD points directly at a commit hash instead of at a branch name, you are in **detached HEAD state**. The warning Git prints is alarming, but the situation is harmless as long as you understand it: you are reading a book by going directly to the shelf number rather than through a sticky note. If you write new commits (new books) in this state, no sticky note tracks them, so they become hard to find later. That is the only real danger.

---

## What's Actually Happening

### The branch file on disk

Git stores branch refs in `.git/refs/heads/`. Each branch is a plain text file whose name is the branch name and whose content is a single commit hash followed by a newline.

```
.git/
  refs/
    heads/
      main          ← contains "a3f9c2b4d1e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4\n"
      feature       ← contains "a3f9c2b4d1e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4\n"
```

Right after you branch, both files contain the exact same hash — the commit they both point to. There is no duplication of history, no copying of files, no separate working tree. They are two labels on one commit.

When you commit on `feature`, Git:
1. Writes a new commit object to the object store.
2. Opens `.git/refs/heads/feature` and writes the new commit's hash into it.
3. Leaves `.git/refs/heads/main` completely untouched.

That is the entire mechanism of branch advancement. A branch "moves forward" by overwriting a single small file.

### HEAD and how it chains

`.git/HEAD` is also a plain text file. When you are on a branch it contains a symbolic ref:

```
ref: refs/heads/main
```

This is called a **symbolic ref** — it names another ref rather than naming a commit directly. When Git needs to resolve HEAD to a commit hash, it reads HEAD, sees it is a symbolic ref, then reads the file it points to. Two hops, one hash.

When you enter detached HEAD state — by checking out a commit hash directly, or a tag, or by using `git switch --detach` — Git writes the actual commit hash into HEAD instead:

```
a3f9c2b4d1e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4
```

No `ref:` prefix. HEAD is no longer chained to any branch. If you make new commits here, Git still advances HEAD — but it updates `.git/HEAD` directly (writing the new commit hash), not any branch file. When you switch away, that commit hash in `.git/HEAD` gets overwritten and those commits become reachable only if you remember their hash or find them via the reflog (covered in L08).

```mermaid
stateDiagram-v2
    [*] --> AttachedToBranch
    AttachedToBranch --> AttachedToBranch : commit<br/>(advances branch ref, HEAD unchanged)
    AttachedToBranch --> DetachedHEAD : git switch --detach &lt;hash&gt;
    DetachedHEAD --> DetachedHEAD : commit<br/>(advances HEAD directly, no ref moves)
    DetachedHEAD --> AttachedToBranch : git switch &lt;branch&gt;<br/>(unlabeled commits orphaned)
    DetachedHEAD --> AttachedToBranch : git branch rescue && git switch rescue<br/>(captures the work first)
```
*HEAD is always in exactly one of two states — the danger is only in the transition that abandons unlabeled commits.*

### Switching and the working tree

When you run `git switch main` (or the older `git checkout main`), Git does three things:

1. **Resolves the target commit** — reads `.git/refs/heads/main`, gets the commit hash, reads the commit object, gets the root tree hash.
2. **Computes the diff between your current tree and the target tree** — Git does not blindly overwrite everything. It calculates which files differ between the commit you are leaving and the commit you are arriving at.
3. **Applies the diff to the working tree and index** — files that differ are updated; files that are the same are left untouched on disk (not re-written, not copied).

This is why switching between branches that share history is fast: only the files that actually changed between the two tip commits need to be touched.

Git will refuse to switch if you have uncommitted changes that would be overwritten by the switch. It will allow the switch if your changes do not conflict with anything the target branch touches — your edits survive the switch intact.

### Branch creation is idempotent in cost

Creating a branch costs:
- Writing one small file under `.git/refs/heads/`.
- Updating the packed-refs file eventually (Git compacts loose refs into `.git/packed-refs` for efficiency).

It does not matter if your repository has ten commits or ten million. The branch file is always the same tiny size. This is why "branch early, branch often" is sound advice in Git: the cost is genuinely negligible, unlike in some older version control systems where branching triggered copies of entire directory trees.

### Tags versus branches

A tag is also a ref file, stored under `.git/refs/tags/`. The key difference: tags do not move. Once you create a tag pointing at a commit, it stays there forever (unless you explicitly delete and recreate it). A branch moves forward every time you commit on it. This is why tags mark releases — they are permanent labels — and branches track lines of active development — they are movable labels.

---

## The Workflow (Copy This)

Work through this in a fresh repository. Every step shows you exactly where the pointers are before you run any high-level command.

### Step 0: Set up a repo with two commits

```bash
mkdir branch-demo && cd branch-demo
git init
echo "first" > file.txt
git add file.txt
git commit -m "first commit"

echo "second" >> file.txt
git commit -am "second commit"
```

You now have two commits. `main` (or `master` depending on your Git config) points at the second. HEAD points at `main`.

### Step 1: Inspect the pointer files directly

```bash
cat .git/HEAD
# ref: refs/heads/main

cat .git/refs/heads/main
# <some 40-character hash>

git log --oneline
# <hash2> second commit
# <hash1> first commit
```

Confirm that the hash in `.git/refs/heads/main` matches the top line of `git log --oneline`. They are the same thing.

### Step 2: Create two branches off the same commit

```bash
git branch feature-a
git branch feature-b
```

Now inspect:

```bash
ls .git/refs/heads/
# feature-a  feature-b  main

cat .git/refs/heads/feature-a
cat .git/refs/heads/feature-b
cat .git/refs/heads/main
```

All three files contain the identical hash. Three labels, one commit. Nothing was copied.

HEAD still says `ref: refs/heads/main` — creating a branch does not switch to it.

### Step 3: Switch to feature-a and make a commit

```bash
git switch feature-a

cat .git/HEAD
# ref: refs/heads/feature-a   ← HEAD now chains to feature-a
```

Make a change:

```bash
echo "feature-a work" >> file.txt
git commit -am "feature-a: add work"
```

Now inspect all three refs:

```bash
cat .git/refs/heads/feature-a
# <new hash — the commit you just made>

cat .git/refs/heads/feature-b
# <original hash — unchanged>

cat .git/refs/heads/main
# <original hash — unchanged>
```

`feature-a` advanced. The other two did not move. You just witnessed the entire branching mechanism.

### Step 4: Switch back to main and verify the working tree

```bash
git switch main

cat file.txt
# first
# second
```

The line "feature-a work" is gone from `file.txt` — not deleted, just not present in the commit that `main` points to. Switch back to see it:

```bash
git switch feature-a
cat file.txt
# first
# second
# feature-a work
```

The file content follows the commit the branch points to. Git rewrote only the parts of the working tree that differed.

### Step 5: Enter detached HEAD state

Go back to `main`, then detach HEAD by checking out a specific commit hash:

```bash
git switch main

FIRST_HASH=$(git log --oneline | tail -1 | cut -d' ' -f1)
git switch --detach $FIRST_HASH
```

Git prints a warning:

```
HEAD is now at <hash> first commit
```

Inspect:

```bash
cat .git/HEAD
# <hash>   ← raw hash, no "ref:" prefix

cat file.txt
# first     ← working tree matches the first commit
```

You are now reading the first commit directly. No branch points here (to HEAD's current position).

### Step 6: Make a commit in detached HEAD and see the danger

```bash
echo "detached experiment" >> file.txt
git commit -am "detached: experiment"

cat .git/HEAD
# <new hash>   ← HEAD moved forward, but no branch file was updated
```

This commit exists. It is in the object store. But no branch label points to it. Run:

```bash
git log --oneline
# <new detached hash> detached: experiment
# <first hash>        first commit
```

Now switch away:

```bash
git switch main
```

Git warns you: "Warning: you are leaving N commits behind, not connected to any of your branches."

If you do not save that hash, finding this commit later requires the reflog (L08).

### Step 7: Escape detached HEAD properly

Two clean exits from detached HEAD:

**Option A — Create a new branch to capture the work:**

```bash
# While still detached (or immediately after noticing the warning):
git branch detached-rescue
git switch detached-rescue
# Now detached-rescue points at your experimental commit. Safe.
```

**Option B — Abandon the detached work and return to a branch:**

```bash
git switch main
# The warning appears; acknowledge it and move on.
# Your detached commits will eventually be garbage-collected.
```

**Option C — Go back in history read-only, then return:**

```bash
git switch --detach <old-hash>   # look around, change nothing
git switch main                  # return cleanly; nothing lost
```

### Step 8: Delete a branch cleanly

```bash
git switch main
git branch -d feature-b
```

Git refuses to delete a branch that has commits not merged into HEAD. Use `-D` to force-delete (careful: unmerged work is orphaned). Here `feature-b` was never advanced, so `-d` succeeds. The ref file is removed from `.git/refs/heads/`. The commits it pointed to still exist in the object store; they just have one fewer label pointing to them.

---

## Produce the Artifact

After working through the steps above, fill in this table from memory — without looking at your terminal. Then verify with `cat .git/HEAD` and `cat .git/refs/heads/<branch>`.

```
State                                  | .git/HEAD contains       | Which branch file advanced?
---------------------------------------|--------------------------|-----------------------------
Just after git init (first commit)     |                          | N/A
After git branch feature-a             |                          |
After git switch feature-a             |                          |
After committing on feature-a          |                          |
After git switch main                  |                          |
After git switch --detach <hash>       |                          |
After committing while detached        |                          |
After git switch main (from detached)  |                          |
```

If you can fill this table correctly, you have internalized the pointer model. Every Git command you run for the rest of your career will map onto one of these rows.

---

## Pitfalls

### Pitfall 1: Treating branches as copies of the codebase

**Symptom:** You hesitate to create branches because it "feels heavy", or you delete old branches because you are worried about "wasted space".

**Fix:** Remind yourself that a branch is one text file. A repository with two hundred branches has two hundred tiny files in `.git/refs/heads/`. The objects (blobs, trees, commits) are shared across all branches that point to common history. Run `du -sh .git/refs/` in a large project and see for yourself — it is kilobytes, not megabytes.

### Pitfall 2: Committing in detached HEAD and then switching away

**Symptom:** You checkout an old commit to test something, make a fix, commit it, then switch back to `main`. Later you realize the fix is gone. Panic.

**Fix:** Before switching away from detached HEAD, always decide: "Do I want to keep this?" If yes, run `git branch rescue-branch` immediately while HEAD still points there, then switch. If no, switch away freely. And if you forgot — the reflog records every position HEAD has been in; see L08 for recovery.

### Pitfall 3: Confusing `git branch` (creates, does not switch) with `git switch -c` (creates and switches)

**Symptom:** You run `git branch feature`, then start coding, then realize HEAD is still on `main` and all your commits went to `main` instead of `feature`.

**Fix:** Use `git switch -c feature` to create-and-switch in one step. If you already committed to the wrong branch by accident, the recovery in L08 covers moving commits between branches.

### Pitfall 4: Expecting `git branch -d` to delete a branch with unmerged work

**Symptom:** You finish experimenting, want to clean up, and `git branch -d` refuses. You force it with `-D` and lose the work.

**Fix:** Read Git's refusal message — it tells you exactly which commits are not reachable from HEAD. Either merge the branch first, or explicitly decide to abandon the work and use `-D` with intent. The commits linger in the object store until garbage collection, and the reflog can recover them for a while, but do not rely on that.

### Pitfall 5: Mistaking the current branch for the only branch affected by a commit

**Symptom:** You commit on `main`, then switch to `feature` and are surprised to see the commit is not there.

**Fix:** This is correct behavior, not a bug. Commits go to whichever branch HEAD currently points to. If you wanted the commit on `feature`, you should have switched first. Alternatively, `git cherry-pick` can copy a commit to another branch after the fact.

### Pitfall 6: Deleting a remote-tracking branch when you meant to delete a local branch

**Symptom:** `git branch -d origin/feature` fails or does unexpected things.

**Fix:** Remote-tracking branches (`origin/feature`) live under `.git/refs/remotes/` and are managed by `git fetch`/`git push`. To delete a remote branch, use `git push origin --delete feature`. To delete the local tracking copy, use `git remote prune origin` or let `git fetch --prune` clean it up. The local branch `feature` and the remote-tracking branch `origin/feature` are separate pointers.

---

## Terms Used

**Branch**
A movable pointer to a commit. Implemented as a plain text file under `.git/refs/heads/` containing a single commit hash. Advances automatically when you commit while that branch is checked out.

**HEAD**
A pointer to your current position. Usually a symbolic ref (`ref: refs/heads/<branch>`) that chains through a branch to a commit. When HEAD contains a raw commit hash instead of a branch name, you are in detached HEAD state.

**Symbolic ref**
A ref whose value is the name of another ref (e.g., `ref: refs/heads/main`) rather than a direct object hash. HEAD is the canonical example.

**Detached HEAD state**
The state in which `.git/HEAD` contains a raw commit hash instead of a branch name. New commits advance HEAD directly without advancing any branch. Commits made here become unreachable from named branches when you switch away.

**Ref**
Short for "reference". Any named pointer to a Git object, stored as a file under `.git/refs/` or listed in `.git/packed-refs`. Branches, tags, and remote-tracking branches are all refs.

**`git switch`**
The modern command (introduced in Git 2.23) for changing branches or moving HEAD. Preferred over `git checkout` for branch operations because it is explicit about its purpose. `git switch -c <name>` creates and switches in one step. `git switch --detach <hash>` enters detached HEAD intentionally.

**`git branch`**
The command for listing, creating, and deleting branch refs. `git branch <name>` creates a branch without switching to it. `git branch -d <name>` deletes a fully-merged branch. `git branch -D <name>` force-deletes regardless of merge status.

**`packed-refs`**
A single file (`.git/packed-refs`) that Git uses to store many refs compactly instead of keeping each as its own file. Functionally identical to individual files under `.git/refs/`; Git reads both and merges them transparently.

**Remote-tracking branch**
A local read-only copy of a branch on a remote, stored under `.git/refs/remotes/<remote>/`. Updated by `git fetch`. Not the same thing as a local branch of the same name.

**Fast-forward**
A special case of branch advancement where the target commit is a direct ancestor of the current tip. Because no divergence exists, the branch pointer simply slides forward along the existing chain. No merge commit is needed. Relevant in L06.

---

## Going Deeper

Now that you can see a branch as a pointer file and HEAD as a pointer to a pointer, the next natural question is: what exactly lives at the other end of that pointer? A commit hash points at a commit object, which points at a tree object, which points at blob objects — a content-addressed graph of immutable structures that Git calls its **object model**.

**Study next:** L04 — The Object Model: Blobs, Trees, Commits, and the DAG. That rung takes you inside the object store with `git cat-file` so you can read the raw commit, tree, and blob objects that branches point at. Once you have done that, every Git command — merge, rebase, reset, cherry-pick — becomes a describable manipulation of a concrete data structure rather than magic. The pointer model from this lesson and the object model from L04 together constitute the complete mental model that underlies everything else in the curriculum.

Before moving on, one optional detour worth taking: run `git log --oneline --decorate --graph --all` in your demo repo after completing the workflow above. The `(HEAD -> feature-a)` and `(main)` annotations are Git rendering exactly the pointer relationships you inspected manually — HEAD chaining to `feature-a`, `main` sitting at a different commit. That display will never be mysterious again.
