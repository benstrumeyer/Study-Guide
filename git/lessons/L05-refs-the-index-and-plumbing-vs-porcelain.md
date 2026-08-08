# Refs, the Index Internals, and Plumbing vs. Porcelain

> **The filing cabinet behind the magic**: Git's "pointers" are plain text files, the index is a real binary on disk, and every porcelain command is just orchestrated plumbing.

**Tier:** Intermediate · **Lesson handle:** Map a repo's entire ref namespace by reading the refs directory and packed-refs, then explain the role of each special ref — and show with `git update-index` or `git write-tree` how porcelain commands are plumbing underneath.

---

## Intuition

Imagine a library. The books themselves are the Git objects you studied in L04 — blobs, trees, commits, all immutable and content-addressed, sitting in `.git/objects/`. But a library without a card catalog is just a pile of books. You'd have to know the exact Dewey number of every book you wanted before you walked in.

**Refs are the card catalog.** Each ref is a tiny slip of paper that says "the thing you want is at shelf SHA-1 `a1b2c3...`." That's it. The entire ref system — branches, tags, HEAD, remote-tracking refs — is just a collection of these tiny labeled pointers. Almost all of them are stored as plain text files you can read with Notepad. None of them store content. They only point to objects that do.

The **index** is a different kind of filing cabinet: the staging area you already use every day, but stored as a real binary file at `.git/index`. It is not a folder of files. It is a sorted table that Git reads in microseconds to answer the question "what is currently staged?" Understanding it as a concrete data structure — rather than a fuzzy concept of "files you've staged" — makes `git add`, `git reset`, and `git stash` predictable rather than magical.

**Plumbing vs. porcelain** is the last piece of this rung. Every everyday command you know — `git commit`, `git merge`, `git status` — is porcelain: high-level, human-friendly, and built on top of lower-level plumbing commands like `git hash-object`, `git write-tree`, and `git update-ref`. The porcelain does many things at once and hides the steps. The plumbing does exactly one thing and shows you the mechanism. This rung teaches you to drop a level when porcelain is hiding something you need to see.

---

## What's Actually Happening

### Refs as Files

Open any Git repo and look inside `.git/refs/`. You'll see a directory tree like this:

```
.git/
  refs/
    heads/
      main
      feature/login
      bugfix/off-by-one
    tags/
      v1.0.0
      v2.0.0-rc1
    remotes/
      origin/
        main
        HEAD
```

Every file in `refs/heads/` is a **local branch**. Its content is exactly one line: a 40-character SHA-1 (or 64-character SHA-256 if you're using a newer repo format). For example:

```
$ cat .git/refs/heads/main
a3f1c9e2b7d4e8f1a0b2c3d4e5f6a7b8c9d0e1f2
```

That's the whole branch. No metadata. No list of files. Just the SHA of the commit that branch currently points to. When you run `git commit` on `main`, Git writes a new SHA into this file. That's the entire mechanism of "advancing a branch."

Tags live in `refs/tags/`. Remote-tracking refs live in `refs/remotes/<remote-name>/`.

### packed-refs: The Compressed Card Catalog

For repos with thousands of branches and tags, having one file per ref becomes expensive — the filesystem has to open thousands of tiny files. Git solves this with **`packed-refs`**, a single file at `.git/packed-refs` that stores many refs line by line:

```
# pack-refs with: peeled fully-peeled sorted
a3f1c9e2b7d4e8f1a0b2c3d4e5f6a7b8c9d0e1f2 refs/heads/old-feature
b4e2d1a0f9c8b7a6e5d4c3b2a1f0e9d8c7b6a5f4 refs/tags/v1.0.0
^c5f3e2b1a0d9c8b7a6e5d4c3b2a1f0e9d8c7b6a5 refs/tags/v1.0.0
```

Lines starting with `^` are "peeled" refs — for an annotated tag, the `^` line gives the SHA of the commit the tag ultimately points to (unwrapping the tag object). When Git looks up a ref, it checks the loose file in `refs/` first; if not found, it falls back to `packed-refs`. Running `git pack-refs --all` compresses all loose refs into this file.

### Special Refs

Beyond the `refs/` tree, several special ref files live directly in `.git/`:

**`HEAD`** — The most important ref. It is almost always a **symbolic ref**: instead of storing a SHA, it stores the name of another ref.

```
$ cat .git/HEAD
ref: refs/heads/main
```

This is how Git knows what branch you're on. When you check out a branch, Git rewrites `HEAD` to point at that branch's ref path. When you make a commit, Git follows `HEAD` → branch ref → updates the branch ref to the new commit SHA.

When `HEAD` contains a raw SHA instead of `ref: refs/heads/...`, you are in **detached HEAD** state (covered in L03). The SHA is a commit Git found, but there's no branch name tracking it.

**`ORIG_HEAD`** — Written by operations that move HEAD dramatically: `git merge`, `git rebase`, `git reset`. It records where HEAD was *before* the operation. This is your first undo anchor. If a merge went wrong and you want to get back to exactly where you were:

```bash
git reset --hard ORIG_HEAD
```

`ORIG_HEAD` is just a file containing a SHA. When Git writes it before a merge, it's saying "if you don't like what I'm about to do, this is where you were."

**`MERGE_HEAD`** — Written when a merge is in progress but has conflicts. It holds the SHA of the commit being merged in (the "theirs" side). Git uses it to know what to finalize when you run `git commit` after resolving conflicts.

**`FETCH_HEAD`** — Written by `git fetch`. It records the SHA(s) that were just fetched from the remote. `git pull` is literally `git fetch` followed by `git merge FETCH_HEAD`. You can inspect it to see what the remote had before you decide to merge:

```bash
$ cat .git/FETCH_HEAD
d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6        branch 'main' of github.com:you/repo
```

**`CHERRY_PICK_HEAD`**, **`REVERT_HEAD`**, **`BISECT_HEAD`** — Written by their respective in-progress operations. The pattern is consistent: Git writes the "other" commit SHA to a `_HEAD` file whenever an operation might need to be completed or aborted in a later invocation.

### Remote-Tracking Refs

When you run `git fetch origin`, Git updates refs under `refs/remotes/origin/`. These are **remote-tracking refs** — local copies of where the remote's branches were the last time you talked to it. They are read-only from your side; you cannot commit directly to `refs/remotes/origin/main`. They get updated only by `git fetch` (or `git pull`, which fetches first).

```
$ cat .git/refs/remotes/origin/main
c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7
```

This is what `git status` reads when it reports "Your branch is 2 commits ahead of 'origin/main'." It compares HEAD's commit ancestry against this SHA.

`refs/remotes/origin/HEAD` is a symbolic ref that usually points to `refs/remotes/origin/main` (or whatever the remote's default branch is). It gets set by `git remote set-head` or when you clone.

### Lightweight vs. Annotated Tags

Both live in `refs/tags/`, but they point to different things:

**Lightweight tag**: A ref that points directly to a commit SHA. Nothing else is stored.

```bash
git tag v1.0-lite   # creates .git/refs/tags/v1.0-lite pointing at HEAD's commit
```

**Annotated tag**: A ref that points to a **tag object** (one of the four object types from L04). The tag object stores: the target SHA, the tag name, the tagger's name and email, a timestamp, and a message. It can be GPG-signed. The tag object then points to the commit.

```bash
git tag -a v1.0 -m "First stable release"
```

```
.git/refs/tags/v1.0  →  tag object SHA
                              ↓
                         commit SHA
```

The `^` lines in `packed-refs` "peel" annotated tags — they record the final commit SHA so Git doesn't have to dereference the tag object every time it needs to know what commit a tag points to.

Use annotated tags for releases: they carry metadata and can be signed. Use lightweight tags for private bookmarks.

### The Index as a Binary File

`.git/index` is a binary file, not a folder. Its format (documented in the Git source) is roughly:

- A 12-byte header with magic bytes, version number, and entry count
- A sorted list of **cache entries**, one per staged file. Each entry records:
  - `ctime` and `mtime` of the file (used to detect changes without hashing)
  - device and inode numbers
  - file mode (permissions)
  - the SHA-1 of the blob object the file's content is stored as
  - flags (including whether the path is a merge conflict)
  - the file path itself
- Extensions (optional sections for the directory cache, resolve undo data, etc.)
- A trailing SHA-1 checksum of the entire file

Conceptually, one cache entry looks like this:

```
CacheEntry {
  ctime:        1718200001.482193              // last metadata-change time
  mtime:        1718200001.482193              // last content-modification time
  dev:          16777220
  ino:          8603924
  mode:         100644                          // regular file, non-executable
  uid:          501
  gid:          20
  size:         2048
  sha1:         a3f1c9e2b7d4e8f1a0b2c3d4e5f6a7b8c9d0e1f2
  flags:        { stage: 0, nameLength: 12 }
  path:         "src/main.py"
}
```

You can read a human-friendly dump of the index with:

```bash
git ls-files --stage
```

Output looks like:

```
100644 a3f1c9e2b7d4e8f1a0b2c3d4e5f6a7b8c9d0e1f2 0	src/main.py
100644 b4e2d1a0f9c8b7a6e5d4c3b2a1f0e9d8c7b6a5f4 0	src/utils.py
100644 c5f3e2b1a0d9c8b7a6e5d4c3b2a1f0e9d8c7b6a5 0	README.md
```

The columns are: `mode`, `blob SHA`, `stage number`, `path`. The stage number is normally `0`. During a merge conflict it becomes `1` (base), `2` (ours), and `3` (theirs) — three simultaneous entries for the same path. That is literally how Git tracks a conflict in the index.

When you run `git add src/main.py`:
1. Git hashes the file's content, creates a blob object in `.git/objects/`
2. Git writes a new cache entry into `.git/index` with that blob's SHA

When you run `git commit`:
1. Git calls `git write-tree` internally: reads the index, builds tree objects for each directory, returns the root tree SHA
2. Git calls `git commit-tree`: creates a commit object pointing to that tree and the current HEAD commit
3. Git updates the current branch ref to the new commit SHA
4. Git updates HEAD (which already points to the branch, so HEAD is implicitly updated)

The index is the bridge between your working directory and the object database. Nothing in the working directory is "staged" until it is in the index. Nothing in the index is "committed" until a commit object is created from it.

### Plumbing vs. Porcelain

Linus Torvalds designed Git's command set in two tiers, and the names have stuck:

**Plumbing commands** are low-level, stable, scriptable, and each does one thing. Their output is designed to be parsed by programs, not read by humans. Examples:

- `git hash-object` — hash content and optionally store a blob
- `git cat-file` — read an object's type, size, or content
- `git ls-files` — list the index or working tree
- `git update-index` — directly manipulate index entries
- `git write-tree` — create a tree object from the index
- `git commit-tree` — create a commit object from a tree
- `git update-ref` — safely update a ref file
- `git rev-parse` — resolve any ref or expression to a SHA
- `git for-each-ref` — iterate over refs with formatting

**Porcelain commands** are high-level, user-friendly, and each does many things. Their output is designed for human reading and changes between Git versions. Examples:

- `git status`, `git add`, `git commit`, `git push`, `git pull`, `git merge`, `git log`

The relationship matters in two situations:

1. **Scripting**: if you are writing a shell script that processes Git output, use plumbing. Porcelain output formatting can change between Git versions; plumbing output is stable by design. `git rev-parse HEAD`, not `git log -1 --format=%H`.

2. **Debugging**: when porcelain output is ambiguous or surprising, drop to plumbing to see exactly what is happening. Confused about what's in the index? `git ls-files --stage`. Confused about what a ref resolves to? `git rev-parse refs/heads/main`. Confused about what an object contains? `git cat-file -p <sha>`.

---

## The Workflow (Copy This)

This procedure walks you through reading your repo's ref namespace from first principles, inspecting the index as a data structure, and tracing a `git commit` down to its plumbing steps.

**Prerequisites**: a Git repo with at least two commits and one remote configured. Any repo works; a personal project is fine.

### Step 1 — Map the ref namespace

```bash
# List every ref Git knows about, with its SHA and type
git for-each-ref --format='%(refname) %(objecttype) %(objectname:short)' | sort

# Or read the files directly
ls .git/refs/heads/
ls .git/refs/remotes/
cat .git/refs/heads/main        # substitute your branch name
cat .git/packed-refs            # the compressed catalog
```

Expected output from `for-each-ref` looks like:
```
refs/heads/main commit a3f1c9e
refs/heads/feature/login commit b4e2d1a
refs/remotes/origin/main commit c5f3e2b
refs/tags/v1.0.0 tag d6g4h5i
```

Note how tags show `tag` type (annotated) or `commit` type (lightweight). Annotated tags have an extra level of indirection.

### Step 2 — Inspect the special refs

```bash
cat .git/HEAD
cat .git/ORIG_HEAD   # may not exist if no merge/rebase has happened yet
cat .git/FETCH_HEAD  # may not exist if no fetch has happened yet
```

Do a fetch to populate FETCH_HEAD, then look at it:

```bash
git fetch origin
cat .git/FETCH_HEAD
```

### Step 3 — Read the index

```bash
# Human-readable dump: mode, sha, stage, path
git ls-files --stage

# Count how many entries are staged
git ls-files --stage | wc -l

# See only files in conflict (stage != 0)
git ls-files --stage | awk '$3 != "0"'
```

Modify a file without staging it, then stage it, and watch the index change:

```bash
echo "# test" >> README.md
git ls-files --stage | grep README   # sha is the old one

git add README.md
git ls-files --stage | grep README   # sha has updated to the new blob
```

### Step 4 — Trace a commit through plumbing

Do this on a scratch branch so you're not disturbing real work:

```bash
git checkout -b plumbing-demo

# Write a blob manually
echo "hello from plumbing" > plumbing-test.txt
BLOB_SHA=$(git hash-object -w plumbing-test.txt)
echo "blob SHA: $BLOB_SHA"

# Add it to the index manually (mode 100644 = regular file)
git update-index --add --cacheinfo 100644,$BLOB_SHA,plumbing-test.txt

# Verify it's in the index
git ls-files --stage | grep plumbing-test

# Create a tree from the current index
TREE_SHA=$(git write-tree)
echo "tree SHA: $TREE_SHA"

# Create a commit from that tree
# (git commit-tree needs a parent; -p HEAD provides one)
COMMIT_SHA=$(git commit-tree $TREE_SHA -p HEAD -m "Manual commit via plumbing")
echo "commit SHA: $COMMIT_SHA"

# Advance the branch to point at this commit
git update-ref refs/heads/plumbing-demo $COMMIT_SHA

# Confirm it worked
git log --oneline -3
```

You just did exactly what `git commit` does, step by step. The porcelain is orchestrating these plumbing calls (plus checking locks, running hooks, and formatting messages).

### Step 5 — Inspect ORIG_HEAD creation

```bash
# Record where HEAD is now
git rev-parse HEAD

# Do a merge that will create ORIG_HEAD
# (even merging main into itself, from a detached or other branch, writes ORIG_HEAD)
git checkout main
git merge origin/main   # or any merge

# ORIG_HEAD now holds where main was before the merge
cat .git/ORIG_HEAD
git rev-parse ORIG_HEAD
```

If the merge brought in no new commits (already up to date), ORIG_HEAD still gets written. Check it, then clean up the demo branch:

```bash
git branch -d plumbing-demo
```

---

## Produce the Artifact

For this lesson the artifact is a **ref map** of your own repo. Create a file called `ref-map.md` (in any notes location) and fill it in using the commands above. The template:

```markdown
# Ref Map: <your repo name>

## HEAD
- Current value: `ref: refs/heads/<branch>` OR `<sha>` (detached)
- Mode: symbolic / detached

## Local branches (refs/heads/)
| Branch | SHA (short) | Latest commit message |
|--------|-------------|----------------------|
| main   | a3f1c9e     | "Initial commit"     |
| ...    | ...         | ...                  |

## Remote-tracking refs (refs/remotes/)
| Ref | SHA (short) |
|-----|-------------|
| origin/main | c5f3e2b |
| ...         | ...     |

## Tags (refs/tags/)
| Tag | Type (lightweight/annotated) | Points to |
|-----|------------------------------|-----------|
| v1.0.0 | annotated | commit d6g4h5i via tag object |
| ...    | ...       | ...                           |

## Special refs present
- [ ] ORIG_HEAD — SHA: _______ (created by: merge/rebase/reset)
- [ ] FETCH_HEAD — SHA: _______ (from remote: _______)
- [ ] MERGE_HEAD — SHA: _______ (in-progress merge)

## packed-refs
- How many lines? _______
- Oldest ref in packed-refs: _______

## Index snapshot
- Total staged entries: _______
- Any conflicts (stage > 0)? yes / no
- Example entry: `100644 <sha> 0 src/main.py`

## Plumbing trace
Steps I ran to manually create a commit:
1. `git hash-object -w <file>` → blob SHA: _______
2. `git update-index --add --cacheinfo 100644,<sha>,<path>`
3. `git write-tree` → tree SHA: _______
4. `git commit-tree <tree> -p HEAD -m "..."` → commit SHA: _______
5. `git update-ref refs/heads/<branch> <commit-sha>`
```

Filling this in for your own repo makes the abstraction concrete. You should end up with a document that, if someone read it, would tell them exactly where every named pointer in your repo lives and what it points to.

---

## Pitfalls

### Pitfall 1: Editing ref files directly instead of using `git update-ref`

You *can* `echo <sha> > .git/refs/heads/main`, and it will work — mostly. But `git update-ref` uses a file lock (`refs/heads/main.lock`) to prevent concurrent writes from corrupting the ref. It also handles the loose-vs-packed-refs lookup correctly. Direct writes bypass both. Use `git update-ref` in scripts; save direct edits for emergencies and learning.

**Fix**: `git update-ref refs/heads/<branch> <new-sha>` — or for moving HEAD itself: `git reset --hard <sha>` (porcelain) or `git symbolic-ref HEAD refs/heads/<branch>` (plumbing).

### Pitfall 2: Confusing ORIG_HEAD with a permanent undo

`ORIG_HEAD` is one file. Every operation that writes it overwrites the previous value. If you do a merge, look at ORIG_HEAD, then do a rebase, ORIG_HEAD now holds the pre-rebase position, not the pre-merge position. The rescue is still valid — but only for the *most recent* operation that wrote it.

**Fix**: Before any risky operation, record your current SHA explicitly: `git rev-parse HEAD > /tmp/my-safe-sha`. The reflog (L08) is a more comprehensive rescue net, but ORIG_HEAD is the quick one.

### Pitfall 3: Assuming `git status` shows you the index directly

`git status` runs comparisons in two passes: working directory against index (to report unstaged changes), and index against HEAD commit (to report staged changes). Its output is synthesized from both comparisons. When something looks wrong in `git status`, go to the source: `git ls-files --stage` for the index, `git diff --cached` for index vs. HEAD.

**Fix**: `git ls-files --stage` is the raw truth about the index. `git status` is a derived summary. Prefer the raw truth for debugging.

### Pitfall 4: Treating lightweight and annotated tags as interchangeable

Both look the same in `git log` output. But annotated tags have a separate object with their own timestamp, which is why `git describe` and release tooling prefer them. A lightweight tag has no tagger metadata — it just points at the commit. If you delete the branch a commit was on, a lightweight tag is the only thing keeping that commit reachable. An annotated tag does the same job, but also carries signing support.

**Fix**: For anything you share (releases, version markers), use `git tag -a`. Lightweight tags are fine for private bookmarks you're not sharing or signing.

### Pitfall 5: Parsing porcelain output in scripts

`git log --oneline`, `git branch`, and `git status` output changes between Git versions. Scripts that parse them break silently on machines with a different Git version.

**Fix**: Use plumbing for anything a script will parse. For branch names: `git rev-parse --abbrev-ref HEAD`. For SHAs: `git rev-parse <ref>`. For listing refs: `git for-each-ref --format='...'`. The plumbing interface is deliberately stable.

### Pitfall 6: Forgetting that `git fetch` doesn't merge

After `git fetch`, remote-tracking refs are updated but your local branches are untouched. Developers sometimes run `git fetch` expecting their local `main` to advance, then are confused when it hasn't. The confusion comes from not distinguishing `refs/heads/main` (your local branch) from `refs/remotes/origin/main` (the remote-tracking snapshot).

**Fix**: `git log HEAD..origin/main` shows you what fetch downloaded but you haven't merged yet. `git merge origin/main` (or `git pull`) integrates it.

---

## Terms Used

**ref (reference)** — A named pointer to a Git object, stored as a plain text file containing a SHA or a symbolic path. Every branch and tag is a ref.

**symbolic ref** — A ref whose content is the path to another ref (e.g., `ref: refs/heads/main`). `HEAD` is almost always a symbolic ref. Contrast with a direct ref, which stores a raw SHA.

**packed-refs** — A single file (`.git/packed-refs`) that stores many refs as `<sha> <refname>` lines, replacing the equivalent loose files under `refs/`. Used to reduce filesystem overhead in large repos.

**peeled ref** — A `^<sha>` line in `packed-refs` that records the commit SHA an annotated tag ultimately points to after unwrapping the tag object.

**HEAD** — The special ref that identifies your current position: what branch you're on (if symbolic) or what commit you're at (if detached).

**ORIG_HEAD** — A special ref written by merge, rebase, and hard reset to record the pre-operation HEAD position. Your first-line undo anchor.

**MERGE_HEAD** — Written during an in-progress merge. Holds the SHA of the commit being merged in.

**FETCH_HEAD** — Written by `git fetch`. Records what was just downloaded from the remote.

**remote-tracking ref** — A local read-only ref under `refs/remotes/<remote>/` that mirrors the remote's branch state as of the last fetch.

**lightweight tag** — A ref in `refs/tags/` that points directly to a commit (or any other object). No separate tag object; no metadata beyond the name.

**annotated tag** — A ref in `refs/tags/` that points to a tag object. The tag object carries the tagger identity, timestamp, message, and optional GPG signature.

**index** — The staging area, stored as a binary file at `.git/index`. A sorted list of cache entries, each mapping a path to a blob SHA. The bridge between the working directory and the object database.

**cache entry** — One record in the index: a file path paired with its mode, blob SHA, timestamps, and stage number.

**stage number** — A field in each index entry: `0` for normal, `1/2/3` for the base/ours/theirs versions of a conflicted file.

**plumbing** — Low-level Git commands designed for scripting and composability. Stable output, one operation per command. Examples: `hash-object`, `cat-file`, `ls-files`, `update-ref`, `write-tree`, `commit-tree`.

**porcelain** — High-level Git commands designed for human use. May do many operations at once. Output format can change. Examples: `commit`, `status`, `merge`, `log`.

**`git for-each-ref`** — A plumbing command that iterates over every ref in the repo with a configurable output format. The correct way to list refs in scripts.

**`git ls-files --stage`** — A plumbing command that dumps the raw index contents in human-readable form.

**`git update-index`** — A plumbing command for directly manipulating index entries.

**`git write-tree`** — A plumbing command that creates tree objects from the current index and returns the root tree SHA.

**`git commit-tree`** — A plumbing command that creates a commit object from a tree SHA, parent SHA(s), and message.

**`git update-ref`** — A plumbing command for safely updating a ref file, using a lock file to prevent races.

**`git rev-parse`** — A plumbing command that resolves any ref name, expression, or special syntax to a SHA.

---

## Going Deeper

**From here, study the Git source documentation on the index format** — it is published in `Documentation/technical/index-format.txt` in the Git repository. Reading the actual binary layout makes the cache-entry concept concrete and explains extensions like the sparse-checkout table and the resolve-undo data that gets written during conflicts.

**For refs**, explore the full refspec syntax used in `git push` and `git fetch` configuration: `+refs/heads/*:refs/remotes/origin/*` is a miniature pattern language that maps namespaces between repos.

**For plumbing**, the canonical resource is the Pro Git book's chapter "Git Internals — Plumbing and Porcelain." Trace a full `git push` by reading what `send-pack` and `receive-pack` do — it decomposes an operation most people find opaque into a legible sequence of object transfer and ref updates.

**Bridge to L06 — Merging**: now that you know refs, the index's stage numbers, and MERGE_HEAD, a merge conflict is no longer mysterious. A conflict is exactly the moment when the index holds three simultaneous versions of a path (stages 1, 2, 3), `MERGE_HEAD` records what's being merged in, and Git is waiting for you to collapse those three versions into one stage-0 entry before it can call `write-tree` and create the merge commit. The next rung makes that ours/base/theirs decision systematic.
