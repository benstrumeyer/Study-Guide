# Merging: Three-Way Merges and Conflict Resolution
> **The DAG earns its keep**: a merge commit is the one node with two parents, and conflicts are just the points where three versions disagree.

**Tier:** Advanced  ·  **Lesson handle:** Engineer a real three-way conflict, then resolve it by explaining each conflict hunk in terms of merge-base / ours / theirs — and separately produce both a fast-forward merge and a true two-parent merge commit, articulating why each occurred.

---

## Intuition

Imagine you and a colleague are both editing the same Google Doc — except the document was frozen at some earlier point, you each got your own copy, and now someone has to combine your edits back into one authoritative version.

That frozen earlier point is the **merge base**: the last commit that both of you share in common. Your edits since then are **ours**. Your colleague's edits since then are **theirs**. The merge base is **the baseline both sets of edits diverged from**.

Most of your changes will not overlap. You edited the introduction; she edited the conclusion. Git can combine those automatically: if only one side changed a region relative to the base, that side's change wins. No conflict, no drama.

A conflict arises exactly when **both sides changed the same region relative to the base**. Git does not know which change to keep — not because it is stupid, but because both changes are equally valid edits to the same starting point. Resolving a conflict is your job: you must decide what the correct final text should be, informed by what each side was trying to accomplish.

This is why the three-way framing is so powerful. You are never just choosing between two versions of text. You are answering a question with full context: "Given what the base said, what did each side intend, and what should the result say?"

A fast-forward, by contrast, is the trivially easy case: one side has not moved at all since the divergence point, so there is no three-way decision to make. Git just slides the label forward. No merge commit needed.

---

## What's actually happening

### The merge base

Git's first job when you run `git merge <branch>` is to find the **merge base**: the most recent common ancestor of the two branch tips in the commit DAG. Git does this with a lowest-common-ancestor algorithm over the graph. You can inspect it yourself:

```
git merge-base <branch-a> <branch-b>
```

This emits the SHA of the merge base commit. That commit is the "what both sides agreed on before they diverged" snapshot. The merge base is not always the most recent commit on either branch; it is the commit where the two lines of history last touched.

### The three-way algorithm

Once Git has the merge base (call it B), and the two tips (call them A for ours, C for theirs), it performs a **three-way merge** for every file that appears in any of the three snapshots.

For each region (roughly: each contiguous block of lines) in a file, there are four possible situations:

| Base (B) | Ours (A) | Theirs (C) | Outcome |
|---|---|---|---|
| same | same | same | Keep it — trivial |
| same | changed | same | Take ours — only we touched it |
| same | same | changed | Take theirs — only they touched it |
| same | changed | changed | **Conflict** — both sides moved; you decide |

There is also the case where a file was deleted on one side and modified on the other, or added on both sides with different content. These are also conflicts, but of a structural kind.

```mermaid
flowchart TD
    Start["Region present in base, ours, theirs"] --> Q1{"Did ours change<br/>this region vs. base?"}
    Q1 -- No --> Q2{"Did theirs change<br/>this region vs. base?"}
    Q1 -- Yes --> Q3{"Did theirs also change<br/>this region vs. base?"}
    Q2 -- No --> Keep["Keep base version<br/>(trivial, no one touched it)"]
    Q2 -- Yes --> TakeTheirs["Take theirs<br/>(only theirs touched it)"]
    Q3 -- No --> TakeOurs["Take ours<br/>(only ours touched it)"]
    Q3 -- Yes --> Conflict["Emit conflict markers<br/>(both sides moved, human decides)"]
```
*The per-region logic Git runs during a three-way merge — the same four outcomes as the table above, drawn as a decision.*

The "changed" rows are where the algorithm produces conflict markers:

```
<<<<<<< HEAD
our version of the region
=======
their version of the region
>>>>>>> feature-branch
```

The `<<<<<<<` through `=======` block is **ours** (the branch you are merging into, i.e., what HEAD points to). The `=======` through `>>>>>>>` block is **theirs** (the branch you named in `git merge`). The base version — what both sides started from — is not shown by default, but you can ask for it.

### Fast-forward vs. true merge commit

A **fast-forward** is what happens when the branch you are merging in is a direct descendant of the branch you are merging into. In graph terms: every commit on the target is already reachable from the incoming tip. The merge base IS the current tip of the target branch. There is nothing to reconcile; Git simply advances the label.

```
Before:           After (fast-forward):
A -- B -- C       A -- B -- C
^         ^                 ^
main    feature         main, feature
```

No new commit is created. The history is linear. Fast-forwards are quiet, clean, and entirely appropriate when the target has not moved while feature work was happening.

A **true merge commit** is what happens when both branches have moved since the divergence point. Git must actually reconcile two lines of work and record the result. The result is a new commit with **two parents**: the tip of the target branch and the tip of the incoming branch. This is the only kind of commit in a standard Git repo with more than one parent.

```
Before:                 After (merge commit M):
      D -- E            D -- E
     /                 /      \
A -- B -- C       A -- B -- C -- M
^         ^                      ^
feature  main                   main
```

The merge commit M has parents C and E. If you run `git log --graph`, it shows the two lines converging at M. This is the DAG earning its keep: history is not a lie about what happened; it faithfully records that two streams of work were combined at this point.

### What `git status` shows during a conflict

When a conflict exists, Git pauses the merge. Running `git status` shows:

```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   src/config.py
```

The file is in the index in a special "unmerged" state. The index actually holds **three versions** of the file simultaneously — base, ours, and theirs — at stages 1, 2, and 3 respectively. You can see them with:

```
git ls-files --stage src/config.py
```

Once you edit the file to resolve the conflict and run `git add src/config.py`, Git removes the three-stage entries and replaces them with the single resolved version at stage 0. After all conflicts are resolved and staged, `git commit` creates the merge commit.

### The diff3 conflict style

By default, conflict markers only show ours and theirs. To also see the base (which is often the most useful context), configure:

```
git config --global merge.conflictstyle diff3
```

With diff3, markers look like:

```
<<<<<<< HEAD
our version
||||||| merged common ancestors
base version
=======
their version
>>>>>>> feature-branch
```

The middle block, delimited by `|||||||` and `=======`, is what the base said. This is almost always worth having. It tells you what each side was starting from, which lets you understand *why* each side made the change it did.

---

## The workflow (copy this)

### Part A: Produce a fast-forward merge

```bash
# 1. Create a fresh repo and make an initial commit (the base).
mkdir merge-lab && cd merge-lab
git init
echo "version = 1.0" > config.txt
git add config.txt
git commit -m "Initial: version 1.0"

# 2. Create a feature branch and add a commit.
git checkout -b add-logging
echo "log_level = debug" >> config.txt
git add config.txt
git commit -m "Add log_level setting"

# 3. Return to main. main has NOT moved since the branch point.
git checkout main

# 4. Inspect the graph. Notice main and add-logging share the same base
#    and main is strictly behind add-logging.
git log --oneline --graph --all

# 5. Merge. Because main has not moved, this will fast-forward.
git merge add-logging

# 6. Confirm: no merge commit, just a pointer advance.
git log --oneline --graph --all
# You should see a linear history. The output says "Fast-forward".
```

At step 6 you will see that `main` now points to the same commit as `add-logging`. There is no extra commit. The word "Fast-forward" appears in the merge output.

### Part B: Produce a true merge commit (no conflict)

```bash
# 1. Continuing in the same repo. Reset to the initial commit
#    so both branches start from the same base.
git checkout main
git reset --hard HEAD~1     # undo the fast-forward; main is back to "version = 1.0"
git checkout add-logging    # still has "log_level" commit

# 2. On main, make a commit that does NOT touch the same lines.
git checkout main
echo "timeout = 30" >> config.txt
git add config.txt
git commit -m "Add timeout setting on main"

# 3. Now both branches have moved. Inspect the graph.
git log --oneline --graph --all
# You should see a fork: two commits diverging from the initial commit.

# 4. Merge add-logging into main.
git merge add-logging -m "Merge add-logging: combined log_level and timeout"

# 5. Inspect the result.
git log --oneline --graph --all
# You should see the fork reconverge at a merge commit with two parents.

# Confirm two parents:
git cat-file -p HEAD
# Look for two "parent" lines.
```

### Part C: Engineer and resolve a three-way conflict

```bash
# 1. Start fresh. Reset main back to just the initial commit.
git checkout main
git reset --hard <sha-of-initial-commit>   # use git log to find it
git branch -f add-logging <sha-of-initial-commit>  # reset add-logging too

# 2. On main, modify the version line.
git checkout main
sed -i 's/version = 1.0/version = 2.0/' config.txt
git add config.txt
git commit -m "Bump version to 2.0 on main"

# 3. On add-logging, modify the SAME version line differently.
git checkout add-logging
sed -i 's/version = 1.0/version = 1.1-beta/' config.txt
git add config.txt
git commit -m "Set version to 1.1-beta on feature branch"

# 4. Enable diff3 so you see the base in conflict markers.
git config merge.conflictstyle diff3

# 5. Return to main and attempt the merge.
git checkout main
git merge add-logging
# Git will report: CONFLICT (content): Merge conflict in config.txt

# 6. Open config.txt. You will see:
#   <<<<<<< HEAD
#   version = 2.0
#   ||||||| merged common ancestors
#   version = 1.0
#   =======
#   version = 1.1-beta
#   >>>>>>> add-logging

# 7. Understand what each section means:
#   - Base (|||||||): "version = 1.0"  -- what both sides agreed on
#   - Ours (<<<<<<< HEAD): "version = 2.0"  -- main's intent: major bump
#   - Theirs (>>>>>>>): "version = 1.1-beta" -- feature's intent: pre-release tag

# 8. Decide on the resolution. In this case, suppose the right answer
#    is that the release version is 2.0 and the beta label is no longer
#    relevant. Edit the file to read:
#   version = 2.0
#    (Remove all conflict markers entirely.)

# 9. Stage the resolved file.
git add config.txt

# 10. Confirm no unmerged paths remain.
git status

# 11. Commit the merge.
git commit -m "Merge add-logging: resolved version conflict, keeping 2.0"

# 12. Inspect the final graph.
git log --oneline --graph --all
```

At step 12 you will see a merge commit with two parents: the "Bump version" commit on main and the "Set version to 1.1-beta" commit on add-logging.

---

## Produce the artifact

The artifact for this lesson is a **conflict resolution journal**: a short written record of a merge you resolved, structured as follows. Fill in each section for the conflict you engineered in Part C.

```
## Merge Resolution Journal

### Setup
- Repository: merge-lab
- Merging: add-logging into main
- Merge base commit: <sha> ("<message>")

### Conflict: config.txt, line 1

**Base said:**
  version = 1.0

**Ours (main) changed it to:**
  version = 2.0

**Theirs (add-logging) changed it to:**
  version = 1.1-beta

**Why conflict:** Both sides modified the same line relative to the base.
  The base was the common ancestor; neither side's change was simply
  "adding" something the other side ignored.

**Resolution chosen:**
  version = 2.0

**Rationale:**
  The main branch represents the release line; 2.0 is the authoritative
  version for this release. The beta label on the feature branch was a
  pre-release designation that is superseded by the main branch decision.

### Merge commit
- SHA: <sha>
- Parents: <sha-of-main-tip>, <sha-of-feature-tip>
- Verified with: git cat-file -p HEAD

### Fast-forward vs. merge commit
- Part A produced a fast-forward because main had not moved since the
  branch point; the merge base was identical to main's tip.
- Part C produced a true merge commit because both branches had commits
  after the shared ancestor; a two-parent node was the only way to
  record the union of both lines.
```

Write this journal into a file called `merge-journal.md` in your repo. Commit it (on main) after the merge is complete. This makes the resolution reasoning part of the permanent record.

---

## Pitfalls

### Pitfall 1: Editing conflict markers instead of resolving them

The most common mistake is accidentally leaving a `<<<<<<<`, `=======`, or `>>>>>>>` line in the file after you think you are done. Git does not check this for you unless you use a merge tool that highlights unconsumed markers. Before staging, search the file:

```bash
grep -n "<<<<<<\|=======\|>>>>>>>" config.txt
```

If this returns any output, you are not done.

**Fix:** Always grep for markers before `git add`. Some editors (VS Code, for example) highlight unresolved markers visually, but the grep is the authoritative check.

### Pitfall 2: Accepting "ours" or "theirs" blindly without reading the base

It is tempting to just pick one side and move on, especially under time pressure. But without looking at the base, you cannot know which side's change is an *addition* relative to a stable baseline and which side's change is a *replacement* of something the other side also replaced. You can accidentally discard both sides' intent by picking either one naively.

**Fix:** Enable `merge.conflictstyle diff3` globally. Make it a habit. The base section is always worth reading. If it takes more than thirty seconds to understand what each side was trying to do, that is a signal to go talk to the author of the other branch before clicking "accept."

### Pitfall 3: Staging a file that still has markers because the editor auto-saved

Some editors write the file with markers still present, and if you then run `git add .` out of habit, you stage the broken file and commit it. The build might not catch this if the file is a config rather than code.

**Fix:** Use `git diff --check` before committing. This command flags whitespace errors and leftover conflict markers. Wire it into a pre-commit hook if your team is merge-heavy.

### Pitfall 4: Confusing fast-forward with "no conflict"

Fast-forwards and conflict-free merges are not the same thing. A true merge commit can be produced with zero conflicts (Part B above). And a fast-forward cannot produce a conflict by definition — there is nothing to reconcile. Conflating the two leads to confusion: people think "it fast-forwarded, so nothing interesting happened," or "there were no conflicts, so it must have fast-forwarded."

**Fix:** Track these separately in your mental model. Fast-forward is about graph topology (is one tip a descendant of the other?). Conflict is about content (did both sides change the same region?). They are independent dimensions.

### Pitfall 5: Aborting a merge and forgetting to clean up

If you start a merge and realize you are not ready, you can abort cleanly:

```bash
git merge --abort
```

This restores your working tree and index to the pre-merge state. But if you manually edit some files before aborting, or if the abort fails for some reason, you may end up with stale MERGE_HEAD and MERGE_MSG files in `.git/`. These confuse subsequent operations.

**Fix:** After aborting, verify with `git status`. If it still says "you have unmerged paths," check for leftover `.git/MERGE_HEAD`. In extreme cases, removing that file manually and running `git reset --hard HEAD` returns you to a clean state — but do this only if `git merge --abort` failed, and be sure you understand what HEAD is pointing to before running `--hard`.

### Pitfall 6: Assuming the merge base is always obvious

In a simple two-branch scenario the merge base is clear. But after a series of merges, rebases, and cherry-picks, the DAG can have multiple candidates. Git uses a generalized algorithm (the "recursive" strategy by default, now "ort" in recent versions) that handles criss-cross merges by synthesizing a virtual merge base. You do not need to understand this deeply, but you should know that `git merge-base --all <a> <b>` can return more than one SHA, and this is not an error — it means the history is genuinely complex.

**Fix:** If you suspect a complex ancestry situation, run `git log --graph --oneline --all` to visualize the topology before merging. Understanding the shape of the DAG helps you predict what the merge base will be and whether conflicts are likely.

### Pitfall 7: Resolving conflicts in the wrong direction under time pressure

A resolved conflict that silently drops a feature or reverts a bug fix is worse than a build failure. The merge commit records the resolution permanently; if the resolution was wrong, someone has to notice, investigate, and fix it later — and Git history will show that the loss happened during the merge, which can be hard to untangle.

**Fix:** Treat each conflict hunk as a mandatory code review. If you are unsure which side is right, do not guess — reach out to the author of the other branch. A five-minute conversation is cheaper than a post-merge regression.

---

## Terms used

**Merge base**
The most recent commit that is a common ancestor of both branches being merged. Git finds this automatically. It is the "what both sides agreed on" snapshot against which each side's changes are measured.

**Three-way merge**
The algorithm Git uses to combine two sets of changes. It compares three versions of each file — the base, ours, and theirs — and produces an automatic result wherever only one side changed a region, and a conflict wherever both sides changed the same region differently.

**Ours**
In a conflict marker, "ours" refers to the branch HEAD is currently on at the time of the merge — the branch you are merging into. Marked by `<<<<<<< HEAD`.

**Theirs**
In a conflict marker, "theirs" refers to the branch you named in `git merge <branch>` — the incoming branch. Marked by `>>>>>>> <branch-name>`.

**Fast-forward**
A merge where the target branch has not moved since the branch point. Git advances the target branch label to point at the incoming tip without creating a new commit. History remains linear.

**Merge commit**
A commit with two parents — the tip of the target branch and the tip of the incoming branch. Created when both branches have diverged since the merge base. Records the fact that two lines of history were combined.

**Conflict marker**
The `<<<<<<<`, `=======`, and `>>>>>>>` delimiters Git writes into a file when it cannot automatically resolve a region. The file is not valid until all markers are removed and the file is re-staged.

**diff3 conflict style**
A conflict marker format that adds a third block (delimited by `|||||||`) showing the base version of the conflicting region. Enabled with `git config merge.conflictstyle diff3`. Provides the context needed to understand what each side was changing from.

**Unmerged state**
The condition of a file in the index during an in-progress merge with conflicts. The index holds three versions of the file at stages 1 (base), 2 (ours), and 3 (theirs). Resolved by editing the working-tree file and running `git add`.

**Merge strategy**
The algorithm Git uses to perform the merge. The default strategy (historically "recursive," now "ort" in recent versions) handles most cases including criss-cross merges. Alternative strategies like "ours" (keep our version entirely) and "octopus" (merge more than two branches at once) exist for specialized cases.

**Merge base algorithm / LCA**
The lowest-common-ancestor algorithm used to find the merge base in the commit DAG. When multiple common ancestors exist (criss-cross merge), Git synthesizes a virtual merge base by merging the candidates recursively.

**MERGE_HEAD**
A special ref Git writes to `.git/MERGE_HEAD` during an in-progress merge, recording the SHA of the incoming branch tip. Used to construct the merge commit's second parent. Removed automatically when the merge commit is created or when `git merge --abort` is run.

**`git merge --abort`**
Cancels an in-progress merge, restoring the working tree and index to their pre-merge state. Safe to use as long as you have not manually committed anything during the merge.

---

## Going deeper

**Merge strategies and options.** The `-X` flag lets you pass strategy options: `git merge -X ours` resolves all conflicts by taking our side automatically. This is a sledgehammer — useful in specific scripted scenarios, dangerous when you actually need to review conflicts. Read `git help merge` for the full list.

**`git mergetool`.** Instead of editing conflict markers by hand, `git mergetool` launches a three-pane diff tool (vimdiff, kdiff3, meld, VS Code's built-in merge editor, etc.) that shows base/ours/theirs side by side. Many engineers find this faster and less error-prone than hand-editing, especially for large conflicts.

**Octopus merges.** `git merge branch-a branch-b branch-c` merges more than two branches simultaneously, producing a commit with three or more parents. Used in Linux kernel development. Not for everyday use, but worth knowing exists.

**Rerere (reuse recorded resolutions).** If you frequently rebase a long-running branch onto main, you may resolve the same conflict repeatedly. `git config rerere.enabled true` records your conflict resolutions and replays them automatically next time the same conflict appears. Powerful for large, long-lived branches.

**The next rung — Rebase vs. Merge, and Interactive Rebase — takes the merge model you now own and asks: what if instead of recording the join in the DAG, you replayed your commits on top of the target, making history linear? Understanding the three-way merge deeply is the prerequisite for understanding why rebase can produce conflicts too, why force-pushing a rebased branch is necessary, and why the choice between the two is a deliberate tradeoff rather than a style preference.**
