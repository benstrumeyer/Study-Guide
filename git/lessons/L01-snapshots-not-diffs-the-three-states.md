# Snapshots, Not Diffs: The Three States of a File
> **The commit is a photograph, not a changelog**: Git records a complete picture of your tracked files at every commit — understanding this makes every other command predictable.

**Tier:** Beginner  ·  **Lesson handle:** Initialize a fresh repo and produce a 5-commit history where you can, for each commit, explain in plain English which files were in the working tree vs. staged vs. committed at that moment — proven by a narrated `git log --stat` walkthrough.

---

## Intuition

Most people learn Git by doing, which means they absorb a model that goes roughly: *"I made changes, I saved them with a commit."* This works fine right up until it doesn't — until you wonder why `git diff` shows nothing even though you clearly changed a file, or why `git status` says *"nothing to commit"* when you know you did something. At that point you need the real model.

Here is the real model in one concrete analogy.

**Think of a photographer documenting a crime scene.**

1. The crime scene itself is the **working directory** — the actual files on your disk, in whatever state they're in right now. A detective can walk in and pick up anything, examine anything, change anything. Nothing is official yet. The room just exists.

2. The photographer's evidence table is the **staging area** (Git also calls it the *index*). Before clicking the shutter, the detective carefully places selected items on the table: "I want *this* knife, *this* document, and *this* shoe — not the whole room." The table lets you curate exactly what will appear in the official record. Items not on the table don't make it into the photo.

3. The **commit** is the photograph itself — a timestamped, immutable snapshot of everything on that evidence table at the moment the shutter clicked. Once taken, you can't change what's in it. You can take a new photo with different things, but the old photo is forever what it is.

Notice what this means:

- **Git does not record a list of changes.** It records a complete picture each time. Yes, the picture is stored efficiently under the hood (Git deduplicates identical file content across commits), but conceptually every commit is a full snapshot of your tracked files.
- **The staging area is not an accident or a technicality.** It is the deliberate curation step that separates "files I touched" from "files I intend to record this time."
- **The working directory is just your disk.** Git does not own it. Git watches it.

If that feels abstract, the exercise in this lesson will make it visceral.

---

## What's Actually Happening

### The three areas, named precisely

Git divides your world into exactly three places:

**1. The working tree (working directory)**

This is the directory on your filesystem where you actually edit files. When you open `README.md` in your editor and type something, you've modified the working tree. Git knows what the working tree looks like because it compares it against the index. But Git has no special ownership of the working tree — it's just a directory.

**2. The index (staging area)**

The index is a binary file Git maintains at `.git/index`. It records, for each tracked path, the blob hash that represents the "next version to commit." When you run `git add`, you are writing into the index. When you run `git commit`, Git takes the current state of the index and bakes it into a commit object. The index can hold a state that differs from both the working tree (you haven't staged all your edits) and the last commit (you've staged something new).

This is why the evidence-table analogy is apt: the index is the intermediate, mutable, curated list of what's going in. Once a commit is made, the index still sits there, now pointing at the same content as the new commit, ready for the next round of edits.

**3. The commit history (the repository)**

This is the chain of commit objects stored inside `.git/objects/`. Each commit records a tree (which describes all the file paths and their content hashes), a pointer to its parent commit(s), an author, a committer, a timestamp, and a message. Commits are immutable — you cannot change what a commit recorded. You can only add new commits on top.

### What `git status` is actually comparing

`git status` runs two comparisons and reports them side by side:

- **Staged changes** = differences between the *last commit* and the *index*. These are things you've `git add`-ed but not yet committed.
- **Unstaged changes** = differences between the *index* and the *working tree*. These are edits on disk that you haven't staged yet.
- **Untracked files** = files in the working tree that Git has never seen — they aren't in the index or any commit.

This is the critical insight: `git status` is not one comparison. It is two comparisons happening at once, displayed together.

### What `git diff` shows (and what it doesn't)

Running `git diff` with no arguments compares the working tree against the *index*. It shows you what you've edited but not yet staged. If you stage everything with `git add .`, `git diff` will show nothing — not because there are no changes relative to the last commit, but because the working tree and the index now agree.

To see what's staged (index vs. last commit), you need `git diff --staged` (also spelled `git diff --cached`).

To see total changes since the last commit (combining both), use `git diff HEAD`.

Beginners are frequently confused by "I made changes but `git diff` shows nothing." The answer is almost always: you staged your changes and then ran `git diff` without `--staged`. The working tree matches the index, so no output.

### Why "snapshot not diff" matters for identity

Because each commit is a full snapshot, Git can compute the *difference between any two commits* on the fly — it just subtracts one snapshot from another. This means:

- The diff you see in `git show` or `git log -p` is computed at display time, not stored.
- A commit does not care whether a file changed or not. If a file is tracked and was unmodified since the last commit, the new commit just re-references the same blob (Git deduplicates by content hash). Storage is cheap; the model stays simple.

This is why reverting a commit does not "undo a diff" — it creates a new snapshot that happens to look like an older one.

---

## The Workflow (Copy This)

This is the core loop you will use thousands of times. Internalize it here, and every later Git operation will make sense.

```
1. Edit files in the working tree
2. Inspect what changed        →  git status / git diff
3. Choose what to record       →  git add <files>
4. Confirm what's staged       →  git diff --staged
5. Record the snapshot         →  git commit -m "message"
6. Verify the commit landed    →  git log --oneline
```

That's it. The rest of Git is either shortcuts inside this loop or tools that navigate the history you've built with it.

### Setting up a new repository

```bash
mkdir snapshot-lab
cd snapshot-lab
git init
```

`git init` creates a `.git/` directory. Your working tree is now watched. Nothing is staged, nothing is committed.

```bash
git status
```

Output:
```
On branch main

No commits yet

nothing to commit (create/copy files and get started)
```

Three things to notice: (1) you're on a branch called `main`, (2) there's no commit history yet, (3) the working tree is empty — no tracked files.

---

## Produce the Artifact

Work through each commit below. For each one, pause after the `git add` step and answer the question in the comment before running `git commit`. This narration is the artifact — it proves you can predict what's staged vs. unstaged before the commit lands.

### Commit 1 — First tracked file

```bash
echo "# My Project" > README.md
git status
```

Expected output:
```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```

`README.md` exists in the working tree. It is not in the index. It is not in any commit. Status: **untracked**.

```bash
git add README.md
git status
```

Expected output:
```
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README.md
```

Now `README.md` is in the index (staged), but no commit has been made yet. The index says "new file." The working tree still has the same content. Status: **staged, not yet committed**.

```bash
# Narration: README.md is staged. Working tree and index agree.
# The next commit will contain exactly one file: README.md with content "# My Project".
git commit -m "init: add README"
git log --oneline
```

Expected:
```
a1b2c3d (HEAD -> main) init: add README
```

After the commit: `README.md` is in the working tree, in the index, and in the commit. All three areas agree. `git status` will say "nothing to commit."

---

### Commit 2 — A second file, staged alongside existing

```bash
echo "name=snapshot-lab" > config.txt
git status
```

Expected:
```
Untracked files:
        config.txt
```

`README.md` is tracked and unmodified — Git doesn't mention it. `config.txt` is new, untracked.

```bash
git add config.txt
git status
```

Expected:
```
Changes to be committed:
        new file:   config.txt
```

```bash
# Narration: config.txt is staged. README.md is committed and unchanged —
# it will appear in the next commit because it's in the index from before.
# The snapshot will contain BOTH README.md and config.txt.
git commit -m "config: add project config"
git log --oneline
```

Expected:
```
d4e5f6a (HEAD -> main) config: add project config
a1b2c3d init: add README
```

This is a key point: **you didn't re-stage README.md, but it's in the new commit.** The index already had it from the first commit. When you committed, Git recorded everything in the index — including files that didn't change. The snapshot is complete.

---

### Commit 3 — Editing an existing file; observing the two-level diff

```bash
echo "author=you" >> config.txt
git status
```

Expected:
```
Changes not staged for commit:
        modified:   config.txt
```

`config.txt` is in the last commit (and still in the index pointing to the old content), but the working tree version now has a second line. Status: **modified but not staged**.

```bash
git diff
```

You'll see the added line — this is the working-tree vs. index diff.

```bash
git diff --staged
```

No output. The index and the last commit agree on `config.txt`. Nothing is staged yet.

```bash
git add config.txt
git diff
```

No output now — working tree and index agree again.

```bash
git diff --staged
```

Now you see the change. Index vs. last commit.

```bash
# Narration: config.txt has been staged with its new content.
# README.md is unchanged, already in the index.
# The commit will have README.md (unchanged) and config.txt (with both lines).
git commit -m "config: add author field"
git log --stat
```

`--stat` shows a summary of which files changed in each commit and by how many lines. Notice commit 1 shows `README.md` added, commit 2 shows `config.txt` added, and commit 3 shows `config.txt` modified. Each is a distinct snapshot; `--stat` is computing diffs between adjacent snapshots for display.

---

### Commit 4 — Partial staging: one edit goes in, another waits

This commit demonstrates the index's most powerful feature: selective staging.

```bash
echo "## Usage" >> README.md
echo "version=2" >> config.txt
git status
```

Expected:
```
Changes not staged for commit:
        modified:   README.md
        modified:   config.txt
```

Both files are modified in the working tree, but neither is staged.

```bash
git add README.md
git status
```

Expected:
```
Changes to be committed:
        modified:   README.md

Changes not staged for commit:
        modified:   config.txt
```

Now you have a split state: `README.md` is staged, `config.txt` is modified but not staged.

```bash
git diff
```

Shows only the `config.txt` change — working tree vs. index for the unstaged file.

```bash
git diff --staged
```

Shows only the `README.md` change — index vs. last commit for the staged file.

```bash
# Narration: only README.md goes into this commit.
# config.txt's new line sits in the working tree, waiting for a future commit.
# The snapshot will have the updated README.md and the OLD config.txt (with two lines, not three).
git commit -m "docs: add usage section to README"
git status
```

Expected after commit:
```
Changes not staged for commit:
        modified:   config.txt
```

`config.txt`'s third line is still in the working tree. The commit you just made does not have it. This is selective history — one of Git's most useful and most misunderstood features.

---

### Commit 5 — Cleaning up: stage and commit the leftover

```bash
git diff
```

Still shows `config.txt`'s pending change from the last step.

```bash
git add config.txt
git commit -m "config: bump version to 2"
git log --stat
```

Now walk through the full `git log --stat` output and narrate each commit:

```
commit <hash5>  (HEAD -> main)
config: bump version to 2

 config.txt | 1 +
 1 file changed, 1 insertion(+)

commit <hash4>
docs: add usage section to README

 README.md | 2 +
 1 file changed, 2 insertions(+)

commit <hash3>
config: add author field

 config.txt | 1 +
 1 file changed, 1 insertion(+)

commit <hash2>
config: add project config

 config.txt | 1 +
 1 file changed, 1 insertion(+)

commit <hash1>
init: add README

 README.md | 1 +
 1 file changed, 1 insertion(+)
```

Your narration for each:

- **Commit 1**: Working tree had `README.md`. You staged it. Snapshot contains one file.
- **Commit 2**: Working tree gained `config.txt`. You staged it. Snapshot contains both files — `README.md` was already in the index from before.
- **Commit 3**: You edited `config.txt` in the working tree. `git diff` showed the change; `git diff --staged` showed nothing until you ran `git add`. Then it flipped. Snapshot contains both files with updated `config.txt`.
- **Commit 4**: You edited both files but staged only `README.md`. `config.txt`'s change sat in the working tree. Snapshot contains updated `README.md` and the version of `config.txt` from commit 3.
- **Commit 5**: The leftover `config.txt` change was staged and committed. Snapshot contains both files at their final state.

That narration is the artifact. If you can produce it without guessing, you understand the three-state model.

---

## Pitfalls

### Pitfall 1: "I made changes but `git diff` shows nothing"

**Cause:** You ran `git add` before running `git diff`. Now the working tree and the index agree, so working-tree diff is empty.

**Fix:** Run `git diff --staged` to see what you've staged. If you want to see both at once, run `git diff HEAD`.

---

### Pitfall 2: "I edited a file after staging it — will Git use the new edit?"

**No.** `git add` copies the file content into the index at that moment. If you edit the file again after staging, the working tree diverges from the index again. `git status` will show the file listed under *both* "Changes to be committed" (the staged version) and "Changes not staged for commit" (the newer edit). Only the staged version goes into the commit.

**Fix:** Run `git add` again after the additional edit, then commit.

---

### Pitfall 3: "I committed but my file doesn't show up in `git log --stat`"

**Cause:** The file was untracked (never `git add`-ed) or you staged a different file by mistake.

**Fix:** Before committing, always run `git status` to confirm what's staged. Run `git diff --staged` to see exactly what will be in the commit.

---

### Pitfall 4: "I used `git commit -a` and I don't know what happened"

`git commit -a` stages all *already-tracked* modified files and commits them in one step, skipping the manual `git add`. This is convenient but bypasses the deliberate curation step. You can miss the opportunity to make partial, meaningful commits.

**Fix:** Until you are comfortable with the three-state model, avoid `-a`. Use `git add` explicitly. When you're ready to use `-a`, at least run `git status` first so you know what "all tracked modified files" means right now.

---

### Pitfall 5: "I thought `git init` committed my files"

`git init` does exactly one thing: creates the `.git/` directory. No files are staged. No commits exist. You have to `git add` and `git commit` yourself.

---

### Pitfall 6: Confusing "untracked" with "unstaged"

**Untracked** means Git has never seen this file — it's not in the index or any commit. Git will never include it in a commit unless you `git add` it at least once.

**Unstaged (modified)** means the file is tracked (it exists in the last commit and/or the index), but the working-tree version differs from the index version.

These look different in `git status` output — "Untracked files" vs. "Changes not staged for commit" — but beginners often conflate them. The fix is the same in both cases (`git add`) but the reason is different.

---

## Terms Used

**Working tree (working directory)**
The actual directory on your filesystem where you edit files. Git watches it but does not own it.

**Index (staging area)**
A binary file at `.git/index` that records the content to be included in the next commit. Populated by `git add`. Read by `git commit`.

**Commit**
An immutable snapshot object stored in `.git/objects/`. Records: a tree of file paths and content hashes, a pointer to the parent commit, author, committer, timestamps, and a message.

**Tracked file**
A file that exists in the index and/or in the commit history. Git monitors it for changes.

**Untracked file**
A file in the working tree that has never been `git add`-ed. Git sees it but will not include it in commits.

**Staged**
A file (or a version of a file) that has been added to the index with `git add` and will be included in the next commit.

**Unstaged**
A modification in the working tree that has not yet been reflected in the index. It will not appear in the next commit unless staged.

**`git status`**
Runs two comparisons: (1) index vs. last commit (shows staged changes), (2) working tree vs. index (shows unstaged changes). Reports untracked files separately.

**`git diff`**
Without arguments: working tree vs. index (unstaged changes only).
With `--staged` / `--cached`: index vs. last commit (staged changes).
With `HEAD`: working tree vs. last commit (all pending changes).

**`git log --stat`**
Displays the commit history with a per-file summary of insertions and deletions for each commit. The diffs are computed at display time from adjacent snapshots.

**`git init`**
Creates the `.git/` directory in the current folder, initializing an empty repository. Does not stage or commit anything.

**`git add`**
Copies file content from the working tree into the index. For new files, this also begins tracking them.

**`git commit`**
Reads the current index, creates a tree object and a commit object, writes them to `.git/objects/`, and advances the current branch pointer to the new commit.

**Snapshot**
Git's conceptual model for a commit: a complete picture of all tracked file contents at a point in time, rather than a list of changes from the previous commit.

**Blob**
The internal Git object type that stores raw file content. Two files with identical content share one blob, regardless of their names. (You will learn more about blobs in rung 4.)

---

## Going Deeper

**Right now:** Make your five-commit narration reflexive. Before running any Git command in a real project, try to predict what `git status` will say. You'll be wrong sometimes — track when and why. Those moments are the learning.

**Explore these on your own:**

- `git show <commit-hash>` — display a single commit's snapshot as a diff from its parent. Note that the diff is computed at display time.
- `git restore <file>` — discard working-tree changes, restoring the file to its index state. (Do not confuse with `git restore --staged`, which unstages.)
- `git restore --staged <file>` — remove a file from the index without touching the working tree. Useful when you staged something by mistake.
- `.gitignore` — a file where you list patterns for files that should never be tracked. Untracked files matching these patterns will not appear in `git status` noise.

**Bridge to rung 2:** You now know how commits are created. The next lesson turns them into a chain — you'll learn what a commit hash is, how the parent pointer links commits into history you can navigate and reason about by range, and why two people can make the same logical change and produce different commit identities. Once you see commits as nodes in a graph rather than entries in a list, commands like `git log`, `git cherry-pick`, and `git revert` will each click into place.
