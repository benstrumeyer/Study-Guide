---
tags: [git, version-control, concepts]
---

# Git — Version Control Deeply: The CONCEPTS Ladder

Git rewards people who understand its internals. Most developers learn just enough porcelain to survive — add, commit, push, panic. This ladder takes you deeper, rung by rung, from the mental model of a snapshot to the team contracts that make shared history readable. Each rung names the cluster of ideas you need to own before the next one makes sense. The handles are the concrete demonstrations that prove you have them.

---

## Rung 1 — [Beginner] Snapshots, Not Diffs: The Three States of a File

**Cluster: What Git actually records**

Git stores full snapshots of your project at each commit, not line-by-line diffs between versions — this is the foundational misconception to unlearn. Every file you touch lives in exactly one of three places at any moment: the working directory (your actual filesystem), the staging area also called the index (a deliberate middle step where you compose the next commit), or committed history (permanent, content-addressed snapshots). The `init`/`add`/`commit` loop exists because staging is intentional: you choose *which* changes belong in this commit before sealing it. `git status` shows which state each file is in; `git diff` and `git diff --staged` tell you what changed between states; `git log --stat` shows you what each committed snapshot contains.

**Handle:** Initialize a fresh repo and produce a 5-commit history where you can, for each commit, explain in plain English which files were in the working tree vs. staged vs. committed at that moment — proven by a narrated `git log --stat` walkthrough.

---

## Rung 2 — [Beginner] Commits as a Chain: History, Identity, and Authorship

**Cluster: A commit as a node with a parent pointer**

Every commit is a data structure containing a pointer to its parent commit, a pointer to a tree snapshot, author name/email/timestamp, committer name/email/timestamp, and a message. These parent pointers chain commits into linear (or eventually branching) history. The commit hash identifies the *exact contents* of that snapshot — change anything, including the timestamp or parent, and the hash changes. Author and committer differ: the person who wrote the patch and the person who applied it can be distinct, which matters in patch-based workflows. Commit messages are an interface to future readers, including yourself — a vague message is a bug report without a stack trace.

**Handle:** Take a real project history and produce an annotated `git log --graph --oneline` reading that traces parent links by hash, identifies a merge vs. a linear stretch by eye, and explains why two commits with identical content can have different hashes.

---

## Rung 3 — [Novice] Branches and HEAD: Pointers, Not Folders

**Cluster: The realization that a branch is just a movable pointer**

A branch is not a folder, a copy, or a container — it is a single file under `.git/refs/heads/` containing one commit hash. When you commit, Git moves that pointer forward automatically. HEAD is a special pointer that tells Git which branch (or commit) you are currently on; normally HEAD contains the branch name, not a hash. Detached HEAD occurs when HEAD points directly at a commit hash rather than a branch name — useful for inspection, dangerous if you commit without capturing that work in a new branch first. Switching branches rewrites your working tree to match the snapshot at the target commit, which is why Git warns you about uncommitted changes before letting you switch.

**Handle:** Demonstrate that a branch is a one-line file under refs by creating two branches off one commit, switching between them, and entering then escaping a detached-HEAD state — narrating at each step exactly where HEAD, the branch ref, and the working tree point.

---

## Rung 4 — [Intermediate] The Object Model: Blobs, Trees, Commits, and the DAG

**Cluster: Cracking open .git**

Git's storage layer has exactly four object types: blob (raw file content), tree (a directory listing of blobs and subtrees), commit (the full snapshot node), and tag (an annotated pointer to any object). All four are stored under `.git/objects/` using the SHA-1 (or SHA-256 in newer repos) of their content — so identical content produces identical hashes and is stored exactly once, no duplication. A commit points to one tree; that tree points to blobs and subtrees; those point further down; commits point to parent commits — together these form a directed acyclic graph (DAG). `git cat-file -p <hash>` and `git ls-tree` let you inspect raw objects and see this structure directly. Understanding the DAG is the prerequisite for understanding merge, rebase, and garbage collection.

**Handle:** Hand-walk a single commit with `git cat-file -p`: from the commit object to its tree, into subtrees, down to a blob — drawing the resulting blob/tree/commit graph on paper and explaining why content addressing makes the hash both the name and the integrity check.

---

## Rung 5 — [Intermediate] Refs, the Index Internals, and Plumbing vs. Porcelain

**Cluster: Where pointers actually live**

Refs are files; the ref namespace is a directory tree under `.git/refs/` plus the `.git/packed-refs` file for performance once a repo accumulates many refs. Special refs serve specific roles: HEAD tracks the current branch, ORIG_HEAD records where HEAD was before a risky operation (merge, rebase, reset), FETCH_HEAD tracks the last-fetched remote tip, MERGE_HEAD holds the incoming branch during a merge-in-progress. Remote-tracking refs (like `refs/remotes/origin/main`) are read-only local copies of what the remote last reported. Lightweight tags are just refs; annotated tags are full objects with their own hash. The index is a real binary file at `.git/index` representing the staged snapshot — not a diff, but a full file listing. Porcelain commands (add, commit, checkout) are ergonomic wrappers around plumbing commands (update-index, write-tree, commit-tree, cat-file) — understanding the split demystifies what the friendly commands actually do.

**Handle:** Map a repo's entire ref namespace by reading the refs directory and packed-refs, then explain the role of each special ref — and show with `git update-index` or `git write-tree` how porcelain commands are plumbing underneath.

---

## Rung 6 — [Advanced] Merging: Three-Way Merges and Conflict Resolution

**Cluster: How Git combines histories**

When you merge two branches, Git first identifies the merge base — the most recent common ancestor commit in the DAG. It then performs a three-way merge: for each file, it compares the base version, "ours" (current branch tip), and "theirs" (incoming branch tip). If only one side changed a region, Git takes that side automatically. If both sides changed the same region differently, Git emits conflict markers and stops for you to resolve. A fast-forward merge is a special case where no common ancestor computation is needed — the current branch tip *is* an ancestor of the incoming tip, so Git just moves the pointer. A true merge commit has two parent pointers and is the record that two lines of history were joined. Understanding conflict markers as ours/base/theirs (surfaced with `git checkout --conflict=diff3`) makes resolution deliberate rather than a guess.

**Handle:** Engineer a real three-way conflict, then resolve it by explaining each conflict hunk in terms of merge-base / ours / theirs — and separately produce both a fast-forward merge and a true two-parent merge commit, articulating why each occurred.

---

## Rung 7 — [Advanced] Rebase vs. Merge, and Interactive Rebase

**Cluster: Rebase as commit replay**

Rebase takes a sequence of commits and replays them, one by one, onto a new base commit — each replayed commit gets a new hash because its parent is different, even if its diff is identical. The result is a linear history as if the feature branch had been written after the base, not alongside it. Merge preserves the actual shape of the graph: parallel work, then a join point. Neither is universally correct; rebase produces cleaner linear history for code review, merge preserves the true record of when work happened. The golden rule: do not rebase commits that others have already built on — their history diverges and force-push becomes necessary, which breaks collaborators. Interactive rebase (`git rebase -i`) lets you squash (combine), fixup (combine and discard message), reword, reorder, edit, and drop individual commits before they become shared — it is the standard tool for polishing a branch before a pull request. Cherry-pick is the same replay machinery applied to a single commit picked by hash.

**Handle:** Take a messy feature branch and produce a clean, reviewable history via interactive rebase (squash WIP commits, reword messages, reorder, drop a mistake) — then explain why every rebased commit has a new hash and when doing this would be dangerous on a shared branch.

---

## Rung 8 — [Expert] The Reflog, Recovery, and the Stash

**Cluster: Commits are rarely truly lost**

The reflog is a local-only, append-only journal stored at `.git/logs/` that records every time HEAD or a branch pointer moves, with timestamps and the hash it moved from and to. Because Git's object store is content-addressed and objects are not deleted until garbage collection runs (which has a generous grace period by default), commits that are no longer reachable via any named ref still exist in the object store and are findable through the reflog. This means a hard reset, a deleted branch, or a botched rebase can almost always be undone if you act before GC. `git reset` has three modes: `--soft` moves only the branch pointer (staged and working tree untouched), `--mixed` (the default) moves the pointer and unstages (working tree untouched), `--hard` moves the pointer and discards both staged and working-tree changes. `git stash` saves uncommitted work as a pair of commits (one for the index, one for the working tree) on a hidden stack, making it a lightweight way to context-switch without committing noise.

**Handle:** Deliberately destroy work three ways — a hard reset, a deleted branch, and an aborted rebase — and recover each using the reflog or ORIG_HEAD, narrating why the commits survived and how `reset --soft/--mixed/--hard` differ in what they move.

---

## Rung 9 — [Expert] Rewriting History Safely, Plus Bisect, Hooks, and Submodules

**Cluster: Power tools and team contracts**

Amending the last commit, filtering entire branches, or squashing across a PR are all history rewrites — they produce new hashes for every affected commit and require force-pushing, which can destroy collaborators' work if done carelessly. `--force-with-lease` is the safe form: it refuses to push if the remote has commits your local copy does not know about, protecting you from overwriting work you have not seen. `git bisect` automates a binary search through history to find the commit that introduced a regression: you mark one commit as good and one as bad, run your test after each bisect step, and Git narrows to the culprit in O(log n) steps. Hooks are scripts in `.git/hooks/` (client-side) or on the server that Git runs at defined points — pre-commit, commit-msg, pre-push, pre-receive — enabling automated linting, message format enforcement, or CI gates without a platform dependency. Submodules embed another repo at a pinned commit inside your repo; subtrees merge another repo's history into a subdirectory — each trades off complexity of updates against simplicity of cloning; verify current Git docs for the precise operational differences between them before choosing.

**Handle:** Use `git bisect` to pin a bug to a single introducing commit on a seeded history, install a hook that enforces one project rule, and write a short decision memo comparing submodules vs. subtrees for one concrete vendoring scenario — plus demonstrate a safe rewrite using `push --force-with-lease`.

---

## Rung 10 — [Master] Team Workflows and Repository Architecture

**Cluster: History as a communication artifact**

At scale, Git decisions are team decisions: the branching model, the merge policy, and the commit hygiene rules shape the history that engineers will read and bisect years from now. Trunk-based development keeps everyone on one branch with short-lived feature flags, minimizing merge complexity and maximizing integration frequency; long-lived feature branch models allow slower review cycles and can accumulate painful divergence. Pull-request review flow is the standard integration gate regardless of model — the question is how long branches live and how often they sync with main. Merge policy determines history shape: a regular merge commit preserves branch topology and authorship; rebase-and-merge produces linear history; squash-merge collapses a branch to one commit, losing individual history but producing a clean main. Protected branches, required status checks, and CODEOWNERS files are the guardrails that encode team agreements in the platform rather than in memory. Good commit hygiene — atomic commits, meaningful messages in imperative mood, no broken-state commits — is the difference between a history you can bisect and one you can only `git blame` with regret.

**Handle:** Author a one-page Git workflow standard for a team: the chosen branching model with its rationale, the integration/merge policy and why, the recovery playbook pointing at the reflog/force-with-lease practices from earlier rungs, and the guardrails (protected branches, required checks) — defensible against the obvious objections.
