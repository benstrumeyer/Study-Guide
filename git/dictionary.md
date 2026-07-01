---
title: "Git — Version Control Deeply: Dictionary"
tags: [git, version-control, reference, dictionary]
---

# Git — Version Control Deeply: Dictionary

Exhaustive, alphabetically sorted glossary of Git terms of art. Every entry uses plain language with a brief example where it aids understanding. Terms marked *(verify current docs)* contain qualitative guidance; do not rely on specific version numbers or limits without checking official Git documentation.

---

## A

**Amend**
Replacing the most recent commit with a new one that incorporates staged changes and/or a new message. Under the hood, `git commit --amend` creates a brand-new commit object with a different SHA, discarding the old one from the branch tip. Only amend commits that have not yet been pushed to a shared remote, or you force others to reconcile diverged history.

**Ancestry / parent pointer**
Every commit object stores the SHA of its parent commit (or two parents for a merge commit). Following these pointers backward from any commit traces its full ancestry. The root commit is the only commit with no parent.

**Annotated tag**
A full Git object stored in the object database, containing the tagger's name, email, date, an optional GPG signature, and a tagging message — distinct from the commit it points to. Created with `git tag -a v1.0 -m "Release 1.0"`. Prefer annotated tags for releases because they carry metadata and are transferred by `git fetch --tags`.

---

## B

**Bare repository**
A Git repository that contains only the object database and refs — no working directory. Bare repos are the standard form for server-side remotes (`git clone --bare`). You push to and fetch from them but never check out files directly into them.

**Bisect**
A built-in binary search (`git bisect`) that helps locate the commit that introduced a bug. You mark one commit as "good" and another as "bad"; Git checks out the midpoint, you test, and report good/bad until the first bad commit is isolated. `git bisect run <script>` can automate this.

**Blob**
The Git object type that stores raw file content — no filename, no permissions. Git derives the blob's SHA from the content itself, so two files with identical content share one blob. Blobs are the leaves of Git's content tree.

---

## C

**cat-file**
The plumbing command `git cat-file` that reads raw Git objects from the object database. `git cat-file -t <sha>` prints the object type; `git cat-file -p <sha>` pretty-prints the content. Essential for inspecting blobs, trees, commits, and tags at the storage level.

**Cherry-pick**
Applying the diff introduced by an existing commit onto the current branch as a new commit. `git cherry-pick <sha>` produces a new commit with a new SHA even if the content change is identical. Useful for backporting a bug fix to a release branch without merging the entire feature branch.

**Client-side hook**
A script in `.git/hooks/` that Git runs automatically at specific points in the local workflow — `pre-commit`, `commit-msg`, `post-commit`, `pre-push`, and others. Client-side hooks are not transferred on clone, so teams typically use a hook manager (e.g., Husky) to distribute them. They can abort operations by exiting non-zero (where supported).

**Commit object**
A Git object that records: a pointer to the root tree object of the snapshot, zero or more parent commit SHAs, author and committer identity with timestamps, and the commit message. The commit object's SHA is the identifier most users interact with daily. It is the stable "name" for a project snapshot.

**Commit range (A..B)**
The notation `A..B` means "all commits reachable from B that are not reachable from A" — i.e., commits on B's ancestry that come after the common ancestor with A. Useful in `git log A..B`, `git diff A..B`, and `git cherry A..B`. The triple-dot `A...B` means commits reachable from either but not both (symmetric difference).

**Conflict markers**
Text Git inserts into a file when an automatic merge cannot resolve differing changes to the same lines. The markers are `<<<<<<<`, `=======`, and `>>>>>>>`, delimiting your changes, the divider, and the incoming changes respectively. You resolve conflicts by editing the file to the desired state and removing all markers before staging.

**Content-addressed storage**
Git's storage model: every object is named by the SHA hash of its content. Looking up a SHA always returns exactly the content that produced that hash. This makes accidental corruption detectable and deduplication automatic — store the same content once, reference it many times.

---

## D

**Detached HEAD**
The state where HEAD points directly to a commit SHA rather than to a branch ref. You enter detached HEAD with `git checkout <sha>`. Commits made in this state are reachable only via the reflog or by creating a branch; they become candidates for garbage collection once HEAD moves away.

**Directed acyclic graph (DAG)**
The mathematical structure of Git's commit history. Each commit is a node; each parent pointer is a directed edge from child to parent. "Acyclic" means you can never follow edges in a loop — a commit cannot be its own ancestor. Branches, merges, and rebases are all transformations of this graph.

---

## F

**Fast-forward merge**
A merge where Git simply moves the target branch pointer forward to the tip of the source branch, because the target is a direct ancestor of the source — no diverged history, no merge commit needed. `git merge --no-ff` forces a merge commit even when a fast-forward is possible, preserving explicit branch history.

**Feature branch**
A short- or medium-lived branch created to isolate work on a specific feature or fix from the main integration branch. When done, the branch is merged or rebased into the target branch and often deleted. The pattern keeps main/trunk stable and enables parallel work.

**FETCH_HEAD**
A special ref (`.git/FETCH_HEAD`) written after every `git fetch`. It records the SHA(s) of the remote branch tips that were fetched, along with the remote and branch names. `git pull` uses FETCH_HEAD internally to know what to merge or rebase after a fetch.

**Fetch vs pull**
`git fetch` downloads objects and updates remote-tracking refs without touching your working directory or current branch. `git pull` is shorthand for `git fetch` followed by an integration step (merge or rebase) that updates your current branch. Fetch is safer for inspecting incoming changes before integrating them.

**Fixup**
A special squash variant used in interactive rebase (`--fixup`). `git commit --fixup <sha>` creates a commit whose message is prefixed `fixup!`; during a subsequent `git rebase -i --autosquash`, Git automatically folds it into its target commit and discards its message. Cleaner than manual squashing because the intent is encoded in the commit message.

**Force-push**
Pushing a branch to a remote in a way that overwrites the remote's tip even if it is not a fast-forward (`git push --force`). Force-pushing rewrites shared history, which forces collaborators to reconcile diverged branches. Prefer `--force-with-lease` or protect critical branches entirely.

**Force-with-lease**
A safer alternative to `--force`: `git push --force-with-lease` aborts the push if the remote ref has moved since your last fetch — meaning someone else pushed in the meantime. It protects against accidentally overwriting others' work while still allowing you to overwrite your own previously pushed commits.

---

## G

**Garbage collection (gc)**
The process (`git gc`) that compresses loose objects into packfiles, removes unreachable objects older than a configurable expiry window, and prunes stale remote-tracking refs. Git runs a lightweight gc automatically after certain operations. Unreachable objects (e.g., from a hard reset) are retained until gc prunes them, giving a safety window for recovery via the reflog.

---

## H

**HEAD**
A symbolic ref stored in `.git/HEAD` that points to the currently checked-out branch (or directly to a commit in detached HEAD state). HEAD determines what your working directory reflects and what becomes the parent of your next commit. Moving HEAD via checkout or reset is how you navigate history.

---

## I

**Interactive rebase**
`git rebase -i <base>` opens an editor listing commits between `<base>` and HEAD, one per line, each preceded by an action keyword: `pick`, `reword`, `edit`, `squash`, `fixup`, `drop`, and others. You rearrange, combine, or delete commits before Git replays them, rewriting history. Powerful for cleaning up a branch before merging.

---

## L

**Lightweight tag**
A plain pointer to a commit object — just a ref stored in `.git/refs/tags/` with no associated tag object in the database. Created with `git tag v1.0` (no `-a`). Lightweight tags carry no metadata (no tagger, no message, no signature) and are not always transferred by default on fetch. Use annotated tags for releases.

**ls-tree**
The plumbing command `git ls-tree <tree-sha>` that lists the contents of a tree object: each entry's mode, object type (blob or tree), SHA, and filename. Analogous to `ls -l` but operates on Git's internal storage rather than the filesystem.

---

## M

**Merge base**
The most recent common ancestor commit shared by two branches. Git uses the merge base as the starting point for a three-way merge: it compares each branch's tip against the base to determine what changed on each side. `git merge-base <branch1> <branch2>` prints the SHA.

**Merge commit**
A commit with two (or more) parent pointers, produced when Git merges two diverged branches and creates a new snapshot that joins both histories. The merge commit's first parent is the branch you were on; the second is the branch you merged in. It marks the convergence point in the DAG.

---

## O

**Object database**
The content-addressed store inside `.git/objects/` where Git keeps all blobs, trees, commits, and tag objects. Objects are stored as zlib-compressed files named by their SHA hash, organized into subdirectories by the first two hex characters of the hash, or compacted into packfiles. Everything in Git's history is retrievable from the object database by SHA.

**ORIG_HEAD**
A ref written by potentially destructive operations — merge, rebase, reset — that records where HEAD was before the operation began. `git reset --hard ORIG_HEAD` is a quick undo after a bad merge or rebase. Overwritten on each such operation, so it only saves the most recent previous position.

---

## P

**Packed-refs**
A single file (`.git/packed-refs`) that stores many refs as text lines instead of individual files under `.git/refs/`. Git uses packed-refs to reduce filesystem overhead in repositories with many branches or tags. Reading a ref checks the per-file refs first, then falls back to packed-refs.

**Plumbing command**
Low-level Git commands that operate directly on the object database and refs — `cat-file`, `ls-tree`, `rev-parse`, `hash-object`, `update-ref`, and similar. Designed for scripting; their output is stable and machine-readable. Contrasted with porcelain commands.

**Porcelain command**
High-level Git commands designed for human interaction — `git commit`, `git status`, `git log`, `git merge`, and friends. Their output may change between Git versions and is not guaranteed to be stable for scripting. Contrasted with plumbing commands.

**Protected branch**
A branch configuration on a remote hosting platform (GitHub, GitLab, Bitbucket, etc.) that enforces rules: require pull request reviews, pass status checks, disallow force-pushes, or restrict who can push. The rules are enforced server-side and are independent of client-side hooks.

**Pull request (PR)**
A hosting-platform feature (not a core Git concept) that proposes merging one branch into another, provides a space for code review, runs CI checks, and records discussion. On GitHub it is called a pull request; on GitLab, a merge request. Closing a PR typically performs a merge, squash merge, or rebase depending on repository settings.

---

## R

**Rebase**
Replaying commits from one branch on top of another base commit, rewriting each commit's SHA in the process. `git rebase main` takes the commits on your current branch that diverge from `main` and replays them one-by-one on top of `main`'s tip, producing a linear history. Rewriting published commits requires force-pushing and coordinating with collaborators.

**Ref**
A human-readable name that resolves to a commit SHA. Refs live under `.git/refs/` (branches in `heads/`, tags in `tags/`, remote-tracking refs in `remotes/`). A ref is just a file containing a SHA — but it is the stable, memorable handle users use instead of raw hashes.

**Reflog**
A local, time-ordered log of where HEAD and branch tips have pointed, stored in `.git/logs/`. The reflog captures positions that are no longer reachable in the commit graph — after a reset, rebase, or checkout. `git reflog` lets you find and recover commits that appear "lost." Entries expire after a configurable period (check `gc.reflogExpire` in docs).

**Refspec**
A pattern that maps remote refs to local refs, written as `<src>:<dst>`. For example, `refs/heads/main:refs/remotes/origin/main` tells Git where fetched remote branches land locally. Refspecs are listed in `.git/config` under `[remote "origin"]` and can be customized to fetch or push only specific branches.

**Remote-tracking branch**
A local read-only ref (e.g., `origin/main`) that records the last known state of a branch on a remote. Updated by `git fetch`. You cannot commit to a remote-tracking branch directly; you merge or rebase your local branch against it. They serve as a local cache of the remote's state.

**Reset --hard**
Moves the current branch tip to the specified commit AND updates the staging area (index) and working directory to match. All uncommitted changes and any commits between old HEAD and the target are discarded from your working tree. Recoverable via reflog within the expiry window, but dangerous for shared branches.

**Reset --mixed**
Moves the current branch tip to the specified commit AND resets the staging area to match, but leaves the working directory untouched. Unstages changes without discarding them from disk. The default mode when no flag is given to `git reset`.

**Reset --soft**
Moves only the branch tip to the specified commit; the staging area and working directory are left exactly as they were. All changes from the commits you "undid" remain staged, ready to be recommitted. Useful for collapsing the last few commits into one.

**Rev-parse**
The plumbing command `git rev-parse` that resolves any ref, expression, or shorthand to a full 40-character SHA. `git rev-parse HEAD` prints the current commit; `git rev-parse main~3` prints three commits before the tip of main. Invaluable in scripts that need canonical SHAs.

---

## S

**Server-side hook**
A script on the remote Git server that runs during push operations — `pre-receive`, `update`, and `post-receive`. Unlike client-side hooks, server-side hooks are always executed for every push regardless of client configuration. `pre-receive` and `update` can reject pushes by exiting non-zero; `post-receive` is used for deployment or notification after a successful push.

**SHA hash**
The SHA-1 (historically) or SHA-256 (in newer repositories; verify current Git docs for the sha256 object format) digest used to name every Git object. The hash is computed from the object's type, size, and content. Even a single character change produces a completely different hash, making accidental collisions astronomically unlikely and corruption detectable. Users typically work with the first 7–12 hex characters as an abbreviation.

**Squash**
Combining multiple commits into a single commit. During interactive rebase, changing a commit's action to `squash` (or `s`) merges its changes into the preceding commit and concatenates messages; `fixup` does the same but discards the message. A "squash merge" on a hosting platform collapses an entire branch into one commit before merging it into the target branch.

**Squash merge**
A merge strategy offered by hosting platforms that compresses all commits on a feature branch into a single new commit on the target branch. The result is a linear, clean main branch history at the cost of losing individual commit granularity. The original branch commits remain in the object database but are not reachable from the target branch's history.

**Stash**
`git stash` saves your uncommitted changes (tracked files by default; use `--include-untracked` for untracked) to a temporary stack-like storage, then restores your working directory to HEAD. `git stash pop` re-applies the most recent stash and removes it from the stack; `git stash apply` re-applies without removing. Each stash entry is stored as a special commit object in the reflog.

**Submodule**
A mechanism for embedding one Git repository inside another at a fixed commit. The outer (superproject) repository stores a `.gitmodules` file with the submodule path and URL, plus a special "gitlink" tree entry recording the exact SHA the submodule should be at. Submodule state is not automatically updated on pull — you must run `git submodule update`. Suitable when you need strict version pinning of a dependency.

**Subtree**
An alternative to submodules (`git subtree`) that merges a foreign repository's history directly into a subdirectory of the host repository. No extra metadata files or two-step workflows are needed for collaborators — the subtree looks like regular files. Trade-off: the host history grows with the foreign history, and keeping the subtree in sync requires explicit push/pull subtree commands.

**Symbolic ref**
A ref that points to another ref rather than directly to a SHA. The canonical example is HEAD, which contains `ref: refs/heads/main` rather than a raw commit SHA when a branch is checked out. `git symbolic-ref HEAD` reads or writes these. Symbolic refs enable HEAD to "follow" a branch as new commits are made.

---

## T

**Three-way merge**
The standard algorithm for merging two diverged branches. Git identifies the merge base (common ancestor), then computes diffs from base to each tip. Lines changed on only one side are applied automatically; lines changed on both sides in conflicting ways produce conflict markers. Named "three-way" because it consults three snapshots: base, ours, theirs.

**Tree object**
A Git object that represents a directory snapshot. Each entry in a tree records: file mode (regular file, executable, symlink, or subdirectory), object type (blob or tree), SHA, and name. Trees reference blobs for files and other trees for subdirectories, forming the full directory hierarchy of a commit.

**Trunk-based development**
A branching strategy where all developers commit directly to one shared branch (trunk/main) — or use very short-lived feature branches (hours to a day or two) that integrate frequently. Continuous integration and feature flags substitute for long-lived branches. Reduces merge complexity at the cost of requiring strong CI discipline.

---

## U

**Upstream / tracking branch**
The remote branch that a local branch is configured to track — stored as `branch.<name>.remote` and `branch.<name>.merge` in `.git/config`. When set, `git pull`, `git push`, and `git status` all know which remote branch to compare against without explicit arguments. Set with `git branch --set-upstream-to=origin/main` or via the `-u` flag on push.

---

## W

**Working directory**
The files Git has checked out onto your filesystem — the actual directory you edit. Git tracks differences between the working directory, the staging area, and the HEAD commit. Files in the working directory can be untracked, modified (tracked but not staged), staged, or clean (matching HEAD).

---

## Appendix: Quick-Reference Summary Table

| Term | One-liner |
|------|-----------|
| Blob | Raw file content object, addressed by SHA |
| Tree object | Directory snapshot object listing blobs and subtrees |
| Commit object | Snapshot pointer + parents + author + message |
| Annotated tag | Signed, metadata-rich tag object in the database |
| Lightweight tag | Plain ref pointing to a commit, no tag object |
| SHA hash | Content-derived identifier for every Git object |
| Content-addressed storage | Name = hash(content); same content, same name |
| DAG | Commit graph; directed, no cycles |
| Working directory | Checked-out files on disk |
| Staging area / index | Proposed next commit state, `.git/index` |
| HEAD | Pointer to current branch or commit |
| Detached HEAD | HEAD points to a SHA, not a branch |
| Ref | Human-readable name resolving to a SHA |
| Symbolic ref | Ref that points to another ref |
| Packed-refs | Consolidated ref storage file |
| Remote-tracking branch | Local cache of a remote branch (`origin/main`) |
| Upstream / tracking branch | Remote branch a local branch is linked to |
| ORIG_HEAD | Previous HEAD before a merge/rebase/reset |
| FETCH_HEAD | Tips fetched in the most recent fetch |
| Fast-forward merge | Branch tip moves forward; no merge commit |
| Three-way merge | Base + ours + theirs; may produce conflicts |
| Merge base | Most recent common ancestor of two branches |
| Merge commit | Commit with two+ parents joining diverged history |
| Conflict markers | `<<<<<<<` / `=======` / `>>>>>>>` in conflicted files |
| Rebase | Replay commits on a new base, rewriting SHAs |
| Interactive rebase | Editor-driven commit reordering/squashing/editing |
| Squash | Collapse multiple commits into one |
| Fixup | Squash variant that discards the folded message |
| Cherry-pick | Apply a specific commit's diff to current branch |
| Reflog | Local time-ordered log of where refs have been |
| Garbage collection | Compress objects, prune unreachable ones |
| Reset --soft | Move branch tip only; index + WD untouched |
| Reset --mixed | Move tip + reset index; WD untouched |
| Reset --hard | Move tip + reset index + reset WD |
| Stash | Temporarily shelve uncommitted changes |
| Bisect | Binary search through history to find a bad commit |
| Client-side hook | Local script triggered by Git operations |
| Server-side hook | Remote script that can accept/reject pushes |
| Submodule | Pinned external repo embedded as a gitlink |
| Subtree | External repo merged into a subdirectory |
| Amend | Replace last commit with a new one |
| Force-with-lease | Safe force-push; aborts if remote moved |
| Force-push | Overwrite remote ref regardless of divergence |
| Trunk-based development | All devs integrate to one main branch frequently |
| Feature branch | Short-lived branch for isolated work |
| Pull request | Platform feature for proposing a merge |
| Squash merge | Collapse branch into one commit on target |
| Protected branch | Platform-enforced rules on a branch |
| Plumbing command | Low-level, script-stable Git commands |
| Porcelain command | Human-facing, higher-level Git commands |
| cat-file | Read raw objects from the object database |
| ls-tree | List contents of a tree object |
| rev-parse | Resolve any ref/expression to a full SHA |
| Refspec | `src:dst` mapping for fetch/push ref translation |
| Bare repository | Repo with no working directory (server form) |
| Fetch vs pull | Fetch downloads; pull fetches then integrates |
| Commit range (A..B) | Commits on B not reachable from A |
| Ancestry / parent pointer | Link from child commit back to parent commit(s) |
| Object database | `.git/objects/` — all blobs, trees, commits, tags |
