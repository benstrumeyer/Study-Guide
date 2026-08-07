# Git — Version Control Deeply: A Standalone Mini-Course

Git rewards people who understand its internals. Most developers learn just enough porcelain to survive — add, commit, push, panic. This lesson takes you from "I commit and push" to "I understand Git internals and can rescue any repo state." By the end you will be able to: explain exactly what a commit records and why its hash is stable; read and predict `git status`/`git diff` output; treat branches as cheap movable pointers rather than folders; open `.git/objects` and hand-walk the blob/tree/commit graph; know where every ref actually lives on disk and how porcelain commands map to plumbing; resolve merge conflicts deliberately using merge-base/ours/theirs; clean up history with interactive rebase and know when that's dangerous; recover from almost any local disaster using the reflog; rewrite history safely with force-with-lease, hunt regressions with bisect, automate checks with hooks, and choose between submodules and subtrees; and finally, design and defend a team-level branching/merge/guardrail policy.

The ten levels build strictly on each other. Levels 1–3 give you the mental model (snapshots, chained identity, movable pointers). Level 4–5 crack open the actual storage — objects and refs — so nothing is "magic" anymore. Levels 6–7 teach the two ways Git combines history (merge, rebase). Levels 8–9 are the power-user rungs: recovery and safe rewriting. Level 10 zooms out to how a whole team should use all of the above.

## How to use this lesson

Read it top to bottom once, out loud if that helps retention — each level assumes the previous ones. Then use it as a voice Q&A partner: ask "why does X happen" or "quiz me on level N" and reason from the concepts here. Everything you need is in this single file — no other reference is required.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Snapshots, Not Diffs: the three states of a file (working tree / index / commit) |
| 2 | Beginner | Commits as a Chain: history, identity, authorship |
| 3 | Novice | Branches and HEAD: pointers, not folders |
| 4 | Intermediate | The Object Model: blobs, trees, commits, the DAG |
| 5 | Intermediate | Refs, the Index internals, Plumbing vs. Porcelain |
| 6 | Advanced | Merging: three-way merges and conflict resolution |
| 7 | Advanced | Rebase vs. Merge, and Interactive Rebase |
| 8 | Expert | The Reflog, Recovery, and the Stash |
| 9 | Expert | Rewriting History Safely, plus Bisect, Hooks, Submodules |
| 10 | Master | Team Workflows and Repository Architecture |

---

## Level 1 — [Beginner] Snapshots, Not Diffs: The Three States of a File

**Capability:** You understand that Git stores full snapshots, not line-by-line diffs, and you can name and reason about the three states any file passes through.

**Cluster:** What Git actually records — snapshot vs. diff, working directory, staging area (index), committed history.

**Teaching**

The foundational misconception to unlearn: Git does **not** store a history of changes. It stores a full snapshot of your tracked files at every commit. The mental model that clicks: a photographer at a crime scene. The **working directory** is the scene itself — anything can be touched, nothing is official. The **staging area** (the index) is the evidence table — you deliberately curate what belongs in the next official record. The **commit** is the photograph — an immutable, timestamped snapshot of exactly what was on the table when the shutter clicked.

Every file lives in exactly one of three places at any moment, and often in more than one simultaneously with different content: the working tree (your disk), the index (`.git/index`, a real binary file, not a metaphor), and the last commit. `git status` is not one comparison — it runs **two** comparisons at once: staged changes = index vs. last commit; unstaged changes = working tree vs. index. Untracked files are files Git has never seen at all — not in the index, not in any commit.

`git diff` (no args) shows working tree vs. index only. This is the source of the single most common beginner confusion: "I made changes but `git diff` shows nothing" — almost always because you already staged the change, so working tree and index now agree, and you need `git diff --staged` (a.k.a. `--cached`) to see index vs. last commit. `git diff HEAD` shows the combined total.

Because commits are full snapshots (not diffs), a commit doesn't care whether a given file changed — if it's unmodified, the new commit snapshot just re-references the same content (deduplicated by hash, more on that in Level 4). The diff you see in `git log -p` or `git show` is *computed at display time* by subtracting one snapshot from another; it is never stored as a diff. This is why "reverting a commit" doesn't undo a diff — it creates a new snapshot that happens to look like an older one.

The core workflow loop, which underlies everything else in Git: edit the working tree → inspect (`status`/`diff`) → choose what to record (`git add`) → confirm what's staged (`git diff --staged`) → record the snapshot (`git commit`) → verify (`git log`). The index's power is **selective staging**: you can edit two files, stage only one, and commit just that one — the other's change waits in the working tree for a future commit. `git commit -a` skips the deliberate curation step by auto-staging all already-tracked modified files; useful once you're fluent, risky before that, because it hides exactly what's about to go into the snapshot.

Distinguish "untracked" (Git has literally never seen this file) from "unstaged/modified" (the file is tracked, but working tree differs from index) — the fix (`git add`) looks the same for both but the reason differs, and conflating them is a common source of confusion.

**Prove it:** Initialize a fresh repo and produce a 5-commit history where, for each commit, you can explain in plain English which files were in the working tree vs. staged vs. committed at that moment — proven by a narrated `git log --stat` walkthrough.

---

## Level 2 — [Beginner] Commits as a Chain: History, Identity, and Authorship

**Capability:** You understand a commit as a node carrying a parent pointer, tree reference, author/committer metadata, and a message — and you can read history as a graph rather than a flat list.

**Cluster:** A commit as a data structure; parent pointers chaining commits into a DAG; hash identity; author vs. committer; commit ranges.

**Teaching**

Every commit object is a small plaintext record containing: `tree` (a pointer to the root snapshot — introduced fully in Level 4), `parent` (the hash of the preceding commit — absent for the root commit, one hash for an ordinary commit, two for a merge commit, more for a rare octopus merge), `author` (name/email/timestamp of whoever wrote the change), `committer` (name/email/timestamp of whoever recorded it into the repo — often identical to author, but they diverge), and the commit message.

The receipt-chain analogy: each commit is a stapled receipt bearing a serial number (the hash) computed from its own content plus the previous receipt's serial number. Change anything — the message, the author, even the timestamp by one second — and the hash changes completely, because the hash is computed over the entire serialized content: tree hash, every parent hash, author line, committer line, message. This is why **two commits with byte-identical file content can have completely different hashes** — if their parent, author, timestamp, or message differ, the objects differ. This is the key answer to a classic rubric anchor question.

These parent pointers chain commits into a **directed acyclic graph (DAG)**: directed because edges point from child to parent (newer→older), acyclic because a commit can never be its own ancestor (enforced automatically by content addressing — a cycle would require a commit to hash to itself). Linear history is a straight chain; a merge commit is the one node type with two parent pointers, joining two previously-diverged lines back into one.

Author vs. committer diverge in real, recurring situations: email-patch workflows (contributor authors, maintainer commits via `git am`); rebase (original author/timestamp preserved, but a new commit object is created — new parent means new hash — so committer becomes whoever ran the rebase, now); amend (`git commit --amend` updates committer identity/timestamp, keeps author unless told otherwise); and platform merge buttons (squash-merge authors the PR author but commits as the bot). Filtering history "by committer" to find "Jane's commits" is a common mistake in CI-heavy repos — filter by **author** instead.

Range syntax lets you query the graph: `A..B` means "commits reachable from B but not from A" — in linear history, everything after A up to B. `git log v1.0..HEAD` answers "what landed since we tagged v1.0?" The symmetric `A...B` (three dots) means commits reachable from either but not both — useful comparing diverged branches. Note the trap: `git log A..B` walks the graph (which commits); `git diff A..B` computes a tree comparison (net content change) — semantics for `..`/`...` differ subtly between `log` and `diff`, so when in doubt use `log` with two dots for "what's new" and be deliberate with `diff`.

Reading `git log --oneline --graph --decorate --all`: lines with a plain `*` and no branching are a linear stretch (one parent each); `|\` or `|/` marks a merge commit (two parents — verify with `git log -1 --pretty=%p <hash>`, which prints two hashes for a merge). Read top-to-bottom as newest-to-oldest; arrows point toward the past, not the future — a very common initial misreading. `--all` shows everything reachable from **any** ref; it does NOT show dangling/orphaned commits that no ref points to (that's what the reflog, Level 8, is for). Short hashes (first ~7 chars) are a display convenience Git resolves for you — never hard-code them in scripts or docs where stability matters; use `git rev-parse` for a full hash or a tag instead. Finally: write commit messages as decisions, not diffs — the subject in imperative mood, the body explaining *why*, not what (the diff already shows what).

**Prove it:** Take a real project history and produce an annotated `git log --graph --oneline` reading that traces parent links by hash, identifies a merge vs. a linear stretch by eye, and explains why two commits with identical content can have different hashes.

---

## Level 3 — [Novice] Branches and HEAD: Pointers, Not Folders

**Capability:** You've had the realization that a branch is just a lightweight movable pointer to a commit, and HEAD is a pointer to your current position — not a copy, not a container.

**Cluster:** Branch as a one-line ref file; HEAD as a symbolic ref; detached HEAD; switching mechanics; branch cost; tags vs. branches.

**Teaching**

The library-with-sticky-notes analogy: books (commits) never move or get copied. A branch is a sticky note that says "shelf number X" — literally, `.git/refs/heads/<name>` is a plain text file containing exactly one 40-character commit hash and a trailing newline. `git branch feature` costs one tiny file write. It doesn't matter whether your repo has ten commits or ten million — the branch file is always the same tiny size. This is why "branch early, branch often" is genuinely sound Git advice, unlike older VCSs where branching copied whole trees.

When you commit while a branch is checked out, Git: (1) writes a new commit object, (2) overwrites that one branch-ref file with the new hash, (3) leaves every other branch file completely untouched. That is the *entire* mechanism of "advancing a branch."

`.git/HEAD` is also a plain file. Normally it holds a **symbolic ref**: `ref: refs/heads/main` — a ref that names another ref rather than a commit directly. Resolving HEAD to an actual commit takes two hops: HEAD → branch file → hash. **Detached HEAD** is the state where `.git/HEAD` contains a raw commit hash instead of a `ref:` line — you get there via `git switch --detach <hash>` or checking out a tag/raw SHA directly. It is not dangerous by itself; the danger is committing while detached: those new commits *do* exist and *do* advance HEAD directly, but no branch label tracks them, so once you switch away they become unreachable except via the reflog (Level 8). The fix if you want to keep detached work: `git branch rescue-name` *before* switching away, capturing the tip under a real label.

Switching branches (`git switch`, the modern preferred command over `git checkout` for this purpose) does three things: resolve the target commit → compute the diff between your current tree and the target tree → apply only the differing files to the working tree and index (unchanged files aren't touched). This is why switching between branches that share history is fast. Git refuses to switch if uncommitted changes would be clobbered by files the target branch also touches; changes that don't conflict survive the switch.

Tags vs. branches: both are ref files, but a tag never moves once created (permanent label — used for releases); a branch moves forward on every commit (movable label — used for active development lines). `git branch -d` refuses to delete a branch with unmerged commits (read the refusal message — it names the at-risk commits); `-D` forces it, orphaning those commits until GC (though the reflog can still rescue them for a while). Remote-tracking branches (`origin/feature`, under `.git/refs/remotes/`) are a separate, read-only concept updated only by fetch — deleting your local branch `feature` is not the same operation as deleting the remote-tracking copy or the actual remote branch (`git push origin --delete feature`).

**Prove it:** Demonstrate that a branch is a one-line file under `refs/` by creating two branches off one commit, switching between them, and entering then escaping a detached-HEAD state — narrating at each step exactly where HEAD, the branch ref, and the working tree point.

---

## Level 4 — [Intermediate] The Object Model: Blobs, Trees, Commits, and the DAG

**Capability:** You've opened `.git/objects` and can hand-walk from a commit hash down to a blob using plumbing commands, and you understand content-addressing as the reason the whole system is trustworthy.

**Cluster:** The four object types; content-addressed storage; the DAG as a graph of these objects; plumbing commands for inspection.

**Teaching**

Git has exactly four object types, and everything it does is composed from them.

**Blob** — raw file content only. No filename, no permissions, no metadata — just bytes, hashed as `blob <length>\0<content>`. Because the filename isn't part of the blob, two files anywhere in the repo with identical content hash identically and are stored **once** — automatic, free deduplication.

**Tree** — a directory listing. Each entry records a mode (`100644` regular file, `100755` executable, `040000` subdirectory/tree, `120000` symlink), an object type (blob or tree), a 40-char SHA, and a bare filename (no path). A tree entry pointing to another tree is a subdirectory; nesting can be arbitrarily deep. One root tree captures an entire snapshot.

**Commit** — points to exactly one root tree, zero-or-more parent commit hashes, author/committer identity+timestamp, and a message. It never stores a diff or individual files — only a pointer to one complete snapshot plus pointers to previous snapshots. `git show`'s diff is computed on the fly by comparing the commit's tree to its parent's tree.

**Tag (annotated)** — a fourth object type wrapping a target hash (usually a commit) plus tagger identity, timestamp, message, and optional GPG signature. Lightweight tags are *not* objects at all — just refs (a plain file with a hash), covered fully in Level 5.

**Content-addressed storage**: every object lives under `.git/objects/<first-2-hex>/<remaining-38-hex>`, named by the SHA-1 (or SHA-256 in newer repos — verify current docs) of its own content. Git computes the hash before storing, so writing identical content twice is a no-op, and any bit-flip corruption is immediately detectable by re-hashing. This single property explains a dozen Git behaviors that otherwise look mysterious: `git status` feels instant because it compares hashes, not bytes; branches sharing history don't duplicate files because identical trees point at the same blobs; a commit is immutable because changing anything changes its hash, which cascades to every descendant hash and breaks the chain.

The **DAG**: directed (edges point child→parent only) and acyclic (guaranteed by content addressing — a commit's hash depends on its parent's hash, so a cycle would require self-hashing, which is impossible). Concretely, one commit's object graph looks like: commit → tree (root) → {blob(s), subtree(s)} → deeper blobs/trees. Editing one deeply-nested file and committing creates new objects only along the path from that file back to the root: a new blob for the changed file, a new tree for its immediate directory, a new tree for each ancestor directory up to root, and a new commit — everything else is reused by hash reference. A change to one file in five might create only four new objects, not five.

**Plumbing commands** for direct inspection: `git cat-file -t <hash>` prints an object's type; `git cat-file -p <hash>` pretty-prints its content; `git ls-tree <hash>` (add `-r` to recurse, `--name-only` for just names) lists a tree's entries; `git rev-parse <ref>` resolves any ref/expression to a full hash; `git hash-object <file>` computes (optionally stores, with `-w`) a file's hash without needing a commit at all. These are stable, scriptable, and the right tool whenever porcelain output is ambiguous.

**Prove it:** Hand-walk a single commit with `git cat-file -p`: from the commit object to its tree, into subtrees, down to a blob — drawing the resulting blob/tree/commit graph on paper and explaining why content addressing makes the hash both the name and the integrity check.

---

## Level 5 — [Intermediate] Refs, the Index Internals, and Plumbing vs. Porcelain

**Capability:** You know exactly where every named pointer in a repo lives on disk, you understand the index as a concrete binary data structure (not a fuzzy "staged files" concept), and you can explain which plumbing commands a given porcelain command calls underneath.

**Cluster:** Refs as files; packed-refs; special refs (HEAD, ORIG_HEAD, MERGE_HEAD, FETCH_HEAD, etc.); remote-tracking refs; lightweight vs. annotated tags; the index as a binary format; plumbing vs. porcelain.

**Teaching**

Refs are the "card catalog" over the object "library" from Level 4. `.git/refs/heads/` holds local branches (one file per branch, one hash inside). `.git/refs/tags/` holds tags. `.git/refs/remotes/<remote>/` holds remote-tracking refs. For repos with thousands of refs, per-file storage gets expensive, so Git compacts many into a single `.git/packed-refs` file — lines of `<sha> <refname>`, with `^<sha>` lines that "peel" an annotated tag to the commit it ultimately targets. Ref lookup checks the loose file first, falls back to packed-refs.

**Special refs**, each a small file with a specific job:
- **HEAD** — almost always symbolic (`ref: refs/heads/main`); raw SHA means detached HEAD (Level 3).
- **ORIG_HEAD** — written by merge/rebase/reset/am *before* they act, recording the pre-operation position. Your first-line, single-shot undo: `git reset --hard ORIG_HEAD`. It's overwritten by the *next* such operation, so it only rescues the most recent one.
- **MERGE_HEAD** — written during an in-progress conflicted merge; holds the incoming ("theirs") commit's SHA; used to build the merge commit's second parent.
- **FETCH_HEAD** — written by every `git fetch`; records what was just downloaded. `git pull` is literally fetch + merge/rebase against FETCH_HEAD.
- **CHERRY_PICK_HEAD / REVERT_HEAD / BISECT_HEAD** — same pattern, for their respective in-progress operations.

**Remote-tracking refs** (`refs/remotes/origin/main`) are read-only local snapshots of what the remote last reported — updated only by `fetch` (or `pull`, which fetches first). This is the source of a classic confusion: `git fetch` updates these but does **not** touch your local branch or working tree; people expect `main` to advance and are confused when it doesn't — `git log HEAD..origin/main` shows what fetch brought down that you haven't integrated yet.

**Lightweight vs. annotated tags**: both live in `refs/tags/`, but a lightweight tag is a plain ref pointing straight at a commit (no metadata); an annotated tag's ref points at a full tag *object* (from Level 4) carrying tagger identity, timestamp, message, and optional signature, which then points to the commit. Use annotated for anything shared/released; lightweight for private bookmarks.

**The index** (`.git/index`) is a real binary file, not a metaphor: a 12-byte header (magic bytes, version, entry count) followed by a sorted list of cache entries — each recording ctime/mtime (to detect changes without re-hashing), device/inode, mode, the blob SHA, flags, and the path — plus optional extensions and a trailing checksum. `git ls-files --stage` dumps it human-readably as `<mode> <blob-sha> <stage#> <path>`. The **stage number** is normally `0`; during an unresolved merge conflict a single path gets **three simultaneous entries** at stages 1 (base), 2 (ours), 3 (theirs) — this is literally how Git represents "this file is in conflict," a mechanism that becomes essential in Level 6.

`git add` = hash the file into a blob object + write a cache entry pointing at it into the index. `git commit` = internally, `write-tree` (read the index, build tree objects bottom-up, return the root tree SHA) → `commit-tree` (build a commit object from that tree, the parent, author/committer, message) → update the current branch ref to the new commit hash. Doing this manually with plumbing (`git hash-object -w`, `git update-index --add --cacheinfo`, `git write-tree`, `git commit-tree ... -p HEAD`, `git update-ref refs/heads/<branch> <sha>`) is exactly what porcelain `git commit` automates — proving the plumbing/porcelain split concretely.

**Plumbing vs. porcelain**, Git's two-tier command design: plumbing (`cat-file`, `ls-files`, `update-index`, `write-tree`, `commit-tree`, `update-ref`, `rev-parse`, `for-each-ref`) is low-level, stable, one-operation-per-command, and safe to parse in scripts. Porcelain (`status`, `add`, `commit`, `merge`, `log`, `push`, `pull`) is high-level, human-friendly, does many things at once, and its output format can change between Git versions — never parse it in scripts. When porcelain output is ambiguous or surprising, drop a level: confused about the index? `git ls-files --stage`. Confused what a ref resolves to? `git rev-parse`. Confused what an object holds? `git cat-file -p`.

**Prove it:** Map a repo's entire ref namespace by reading the refs directory and packed-refs, then explain the role of each special ref — and show with `git update-index` or `git write-tree` how porcelain commands are plumbing underneath.

---

## Level 6 — [Advanced] Merging: Three-Way Merges and Conflict Resolution

**Capability:** You know how Git finds a merge base and performs a three-way comparison, you can distinguish a fast-forward from a true merge commit, and you resolve conflicts deliberately by reasoning about base/ours/theirs rather than guessing.

**Cluster:** Merge base; three-way merge algorithm; fast-forward vs. true merge commit; conflict markers as structured data; the index during conflict; diff3 style.

**Teaching**

Analogy: you and a colleague each got a copy of a document frozen at some point, and now the edits must be reconciled. That frozen point is the **merge base** — the most recent common ancestor of the two branch tips (found via a lowest-common-ancestor walk of the DAG; inspect it directly with `git merge-base <a> <b>`). Your edits since then are "ours"; the colleague's are "theirs."

The **three-way merge** algorithm considers, per region of each file, four cases against base/ours/theirs: unchanged on both sides → keep; changed only on ours → take ours; changed only on theirs → take theirs; **changed differently on both sides → conflict**, and Git emits markers and stops. (There are also structural conflicts — a file deleted on one side and modified on the other, or added differently on both — but the content case is the common one.) Conflict markers: `<<<<<<< HEAD` (ours: the branch you're currently on / merging *into*) through `=======` through `>>>>>>> <branch-name>` (theirs: the branch you named in `git merge <branch>` / merging *from*). The base version isn't shown by default — enable it with `git config merge.conflictstyle diff3`, which inserts a `|||||||` block showing what both sides started from; reading it is almost always worth the extra thirty seconds because it tells you *why* each side made its change, not just *what* changed.

**Fast-forward** is the trivial case: the target branch's tip *is* the merge base (it hasn't moved since the branch point), so Git just slides the branch label forward to the incoming tip — no reconciliation, no new commit, history stays linear. A **true merge commit** happens when both branches have moved since divergence: Git creates a new commit with **two parent pointers** (the target tip and the incoming tip) recording that two lines of history were joined — the only ordinary commit type with more than one parent. `git merge --no-ff` forces a merge commit even when a fast-forward would be possible, to preserve the fact that a branch existed. A key anchor distinction: fast-forward-ness is about graph topology (is one tip an ancestor of the other?); conflict-ness is about content (did both sides touch the same region?) — they are independent axes, and a true merge commit with zero conflicts is entirely normal.

During an active conflict, `git status` reports "unmerged paths," and — tying back to Level 5 — the index literally holds three simultaneous stage entries (1=base, 2=ours, 3=theirs) for each conflicted path. Editing the file to your intended final state, removing every marker, and running `git add <file>` collapses those three stage entries back into one stage-0 entry; once all paths are resolved, `git commit` finalizes the merge commit using `MERGE_HEAD` as the second parent.

`git merge --abort` cleanly restores the pre-merge working tree and index (safe as long as you haven't manually committed mid-merge). Multiple common ancestors can exist after complex rebase/merge/cherry-pick history (a "criss-cross merge"); the default strategy (historically "recursive," now "ort" in recent Git) synthesizes a virtual merge base automatically — you don't need the algorithm's internals, just to know `git merge-base --all` can legitimately return more than one SHA.

**Prove it:** Engineer a real three-way conflict, then resolve it by explaining each conflict hunk in terms of merge-base/ours/theirs — and separately produce both a fast-forward merge and a true two-parent merge commit, articulating why each occurred.

---

## Level 7 — [Advanced] Rebase vs. Merge, and Interactive Rebase

**Capability:** You understand rebase as commit replay onto a new base (producing new hashes even for identical patches), you know exactly when each approach is appropriate, and you can use interactive rebase to polish a branch before review.

**Cluster:** Replay mechanics; why hashes change; the golden rule; interactive rebase commands; cherry-pick as the same machinery applied once.

**Teaching**

Merge (Level 6) *records*: it joins two lines of work with a two-parent commit, preserving the true shape of what happened, when. Rebase *replays*: given a feature branch diverged from main, `git rebase main` finds the common ancestor, collects every commit on the feature branch not reachable from main, and re-applies each one's diff, in order, on top of main's current tip — producing brand-new commit objects (`A'`, `B'`, `C'`) with the same patch content but new parent pointers. After rebase, integrating into main can be a plain fast-forward: the result is a perfectly straight line with no branch topology visible at all.

**Why new hashes are unavoidable, not a quirk**: a commit's hash is computed over its full content including its parent field. Rebase changes the parent (the new base), so even a byte-identical patch produces a different hash — this is the content-addressed integrity guarantee from Level 4 working exactly as designed. The original commits still exist in the object database (until GC) but no ref points to them anymore — they're orphaned.

This directly produces **the golden rule**: never rebase commits that have already been shared with (fetched by) other people. If commit `B` already exists in a colleague's clone, and you rebase to produce `B'` (same patch, new hash), their repo still has `B` and now diverges from your rewritten history. Reconciling requires either a confusing merge on their end or a force-push from yours that can silently destroy their work. The practical rule: only rebase commits that live solely on your local branch or personal fork; once something is on a shared branch, treat it as immutable.

**Interactive rebase** (`git rebase -i <base>`) opens an editor with a plain-text todo list, one line per commit, oldest at top. Each line starts with a command: `pick` (use as-is), `reword` (use, but pause to edit the message), `edit` (pause after applying so you can amend/split via `git reset HEAD~` + separate commits), `squash`/`s` (fold into the commit above, combining messages), `fixup`/`f` (fold in, silently discarding the message — good for tiny WIP corrections), `drop`/`d` (delete entirely), `exec`/`x` (run a shell command between replayed commits, e.g. to run tests at each step). Reordering lines reorders the replay — but if commit B depends on something commit A introduces, moving B above A will fail to apply (the target file doesn't exist yet at that point in history), so think about dependencies before reordering.

**Cherry-pick** (`git cherry-pick <hash>`) is the identical replay machinery applied to exactly one commit, landing it on your current HEAD as a new commit — useful for backporting a single fix without merging an entire branch.

After a rebase, always push with **`--force-with-lease`**, never bare `--force`: `--force-with-lease` checks that the remote hasn't moved since your last fetch and refuses if it has (protecting a teammate's concurrent push); `--force` overwrites unconditionally. Note the subtlety carried forward from this level into Level 9: the lease is only as fresh as your last fetch — `git fetch && git push --force-with-lease` closes the gap.

A subtle, high-stakes pitfall specific to rebase conflicts: the "ours"/"theirs" orientation **flips** compared to merge. During rebase, `HEAD`/"ours" is the new base you're rebasing *onto*; "theirs" is the commit from your branch being replayed. This is the opposite of most people's intuition and a common source of silently discarding your own change while resolving a rebase conflict. When in doubt: `git diff --ours`, `git diff --theirs`, and read carefully, or `git rebase --abort` and reconsider.

Practical heuristic: rebase before opening a PR (clean, linear, reviewable history); merge when integrating a completed, reviewed PR (especially if you want the graph to show a feature branch existed); never rebase after a PR has merged or after others have fetched your branch. Avoid over-squashing — twenty commits into one giant "Implement feature X" kills `git blame` granularity and makes `git bisect` (Level 9) useless; aim for commits you'd be comfortable reverting independently.

**Prove it:** Take a messy feature branch and produce a clean, reviewable history via interactive rebase (squash WIP commits, reword messages, reorder, drop a mistake) — then explain why every rebased commit has a new hash and when doing this would be dangerous on a shared branch.

---

## Level 8 — [Expert] The Reflog, Recovery, and the Stash

**Capability:** You hold the key insight that commits are almost never truly lost until garbage collection runs, and you can recover a deleted branch, a hard-reset tree, or a botched rebase using the reflog or ORIG_HEAD. You know exactly what each `reset` mode moves.

**Cluster:** The reflog as a local append-only journal; unreferenced-but-surviving objects; garbage collection timing; reset --soft/--mixed/--hard; stash internals.

**Teaching**

The security-camera analogy: every time a sticky-note label (HEAD or a branch ref) moves, an overhead camera records the exact old position, new position, and timestamp. Sweep a pile into the trash (a hard reset, a branch delete, a bad rebase) and the "papers" (commit objects) are still physically in the bin — Git does not delete the underlying object immediately, it only removes the *label* pointing to it. The reflog is that camera's footage.

Concretely: `.git/logs/HEAD` logs every HEAD move; `.git/logs/refs/heads/<branch>` logs every move of that specific branch, each line formatted `<old-sha> <new-sha> <author> <timestamp> <tz> <description>`. This is written automatically for every normal local operation — you never opt in. Crucially, **the reflog is local only**; it is never transmitted by push or fetch, and it doesn't exist on the remote.

**Why "lost" commits survive**: `git reset --hard HEAD~3` moves your branch pointer back three commits; those three commits become unreferenced (no branch/tag/HEAD points to them) but their objects remain in `.git/objects/` until Git's garbage collector prunes objects that have been unreferenced longer than a configurable grace period (commonly on the order of weeks by default — verify `gc.reflogExpire`/`gc.pruneExpire` in current docs rather than trusting an exact number). In practice, unless you explicitly ran `git gc --prune=now` (never do this right after an accident) or a long time has passed, recovery is almost always possible: find the pre-disaster hash in `git reflog`, then `git reset --hard <hash>` (or `git branch <name> <hash>` to recreate a deleted branch, or `git cherry-pick <hash>` to bring just that commit back).

**ORIG_HEAD** (introduced in Level 5) is the quick single-shot version of this: merge, rebase, reset, and `am` all write the pre-operation HEAD position there first, so `git reset --hard ORIG_HEAD` is a fast one-command undo — but it's a single file, overwritten by the *next* qualifying operation, so a chain of operations only lets you undo the most recent one; the reflog is the deeper, multi-step version of the same safety net.

**`git reset`'s three modes** — the exact anchor distinction for this level — act on up to three things (branch pointer, index, working tree):

| Mode | Branch pointer | Index | Working tree |
|---|---|---|---|
| `--soft` | moved | unchanged | unchanged |
| `--mixed` (default) | moved | reset to target | unchanged |
| `--hard` | moved | reset to target | reset to target |

Mnemonic: `--soft` = "I want to recommit these as something different" (everything you reset past becomes staged, ready to recombine). `--mixed` = "unstage everything, reconsider" (changes land as unstaged modifications, nothing deleted from disk). `--hard` = "make the working tree match this commit exactly" (both staged and unstaged tracked changes are overwritten). Critical nuance: **`--hard` does not touch untracked files** — only tracked files with modifications are overwritten; removing untracked files is `git clean -fd`'s job, a completely separate operation people often conflate with reset.

**Stash** is not magic — under the hood `git stash` creates one or two ordinary commit objects (one for the index state, one for the working-tree state, parented appropriately) and points the special ref `refs/stash` at them, forming a stack. Because these are real commits, they show up in `git reflog refs/stash` and survive a `reset --hard` on your main HEAD entirely (different ref). By default stash does not include untracked files (`-u`/`--include-untracked` adds them; `-a`/`--all` adds gitignored files too). `git stash pop` = apply + auto-drop; if the apply produces conflicts, the entry may still get dropped in some Git versions — prefer `git stash apply` (keeps the entry) when conflicts are plausible, and `git stash drop` manually once you've verified.

**Prove it:** Deliberately destroy work three ways — a hard reset, a deleted branch, and an aborted rebase — and recover each using the reflog or ORIG_HEAD, narrating why the commits survived and how `reset --soft/--mixed/--hard` differ in what they move.

---

## Level 9 — [Expert] Rewriting History Safely, Plus Bisect, Hooks, and Submodules

**Capability:** You can rewrite history (amend, filter, squash) without breaking teammates by using `--force-with-lease` and team communication; you can binary-search a regression to its exact introducing commit with bisect; you can automate checks with hooks; and you can reason through the submodule-vs-subtree tradeoff for vendoring.

**Cluster:** Safe rewriting mechanics and team contract; `--force-with-lease` vs `--force`; `git bisect`; client-side and server-side hooks; submodules vs. subtrees.

**Teaching**

The newspaper-archive analogy: once history ships to a shared branch it's a public record — quietly swapping a page breaks everyone else's photocopy. But before it ships, your local/private branch is a draft room where editorial rewriting is normal, not deceptive.

**`git commit --amend`** replaces the most recent commit with a new object (new message and/or newly staged changes folded in) — same mechanics as any rewrite: new hash, old commit still exists in the reflog but is no longer the branch tip. Safe pre-push; requires a force-push if already shared.

**Filter-based rewriting** (`git filter-repo`, the modern recommended replacement for the older built-in `filter-branch`) replays every commit in a repo through a transformation — e.g., stripping a mistakenly committed secret file from all of history. This rewrites *every* hash in the repo; every existing clone diverges afterward, so you must force-push, ask every teammate to re-clone or carefully rebase, and — critically — **rotate any exposed credential regardless**, since history rewriting only protects clones you actually update; a stale fork elsewhere may still hold the leaked secret.

**`--force-with-lease` vs `--force`**: plain `--force` overwrites the remote unconditionally, silently destroying any commits a teammate pushed since your last fetch. `--force-with-lease` checks your local remote-tracking ref against the actual remote state and refuses if they don't match (meaning someone else pushed in between). The trap: the lease is only as fresh as your last `fetch` — if you fetched an hour ago and a teammate pushed 30 minutes ago, the lease check "passes" and you overwrite them anyway. Fix: `git fetch && git push --force-with-lease` as one habitual pair, or a shell alias, to close that window. The social layer (a quick heads-up message) is still required — the flag is a safety net, not a substitute for communication.

**`git bisect`** automates binary search over the commit DAG to find a regression's introducing commit in roughly log₂(n) steps: `git bisect start`, mark the current tip `bad`, mark a known-good commit/tag `good`, and Git checks out successive midpoints for you to test and classify (`git bisect good`/`bad`) until it reports the first bad commit; `git bisect reset` returns you to your original branch (always run this — forgetting leaves you in detached HEAD). Fully automatable with `git bisect run <script>` where the script's exit code (0=good, nonzero=bad) drives the search — the one hard requirement is that the test be **deterministic**; flaky or timing/network-dependent tests will misclassify commits and produce a wrong or failed bisect. Bisect cannot find bugs that only manifest under a race condition or specific data your test doesn't exercise — it's only as good as the test you feed it.

**Hooks** are scripts Git runs automatically at defined lifecycle moments; a non-zero exit typically aborts the operation. Client-side (run locally, live in `.git/hooks/` or wherever `core.hooksPath` points): `pre-commit` (lint/format/secret-scan before the commit is created), `commit-msg` (validate/rewrite the message, receives the message file path as its argument), `prepare-commit-msg` (pre-populate a template before the editor opens), `pre-push` (run tests or block direct pushes before data is sent), `post-commit`/`post-checkout` (non-blocking notifications or environment setup). Server-side (always run for every push, not optional client-side): `pre-receive` (reject the whole push before any ref updates, e.g. force-push protection), `update` (per-ref policy), `post-receive` (deploy/notify after acceptance). Because `.git/hooks/` is untracked by default, hooks don't travel with clones — the fix is `git config core.hooksPath .githooks` pointing at a tracked directory, or a hook manager (Husky, Lefthook, pre-commit — verify current tooling) that installs hooks automatically on setup. `git commit --no-verify` bypasses `pre-commit`/`commit-msg`; legitimate for emergencies, a red flag if routine (it means the hook is miscalibrated — too slow or too strict).

**Submodules vs. subtrees** — two strategies for embedding a foreign repository inside yours:

*Submodule* (`git submodule add <url> path`): the parent repo stores only a "gitlink" tree entry — a pinned commit hash plus the remote URL in `.gitmodules` — not the code itself. The foreign repo remains a fully separate Git repository checked out into that subdirectory. Cloning the parent does **not** auto-populate submodules; every developer must run `git submodule update --init --recursive`. Updating means explicitly checking out a new commit inside the submodule and committing the updated pointer in the parent — a deliberate, visible upgrade decision. Common footgun: forgetting to push the submodule's own commits before pushing the parent's updated pointer, leaving teammates referencing an unreachable commit.

*Subtree* (`git subtree add --prefix=path <remote> <branch> --squash`): imports the foreign repo's content (and, without `--squash`, its full history) directly into your repository's own history. `git clone` alone gives collaborators everything — no extra init step, no separate `.git` inside. `--squash` condenses upstream history into one commit rather than polluting your log with someone else's entire commit history. Pulling upstream updates later uses `git subtree pull --prefix=... --squash`; contributing changes back upstream (`git subtree push`) is comparatively awkward. Vendored subtree code should be treated as effectively read-only — local modifications drift from upstream and make future syncs painful.

Decision axis: submodules suit tight version pinning, active upstream maintenance, and teams whose tooling handles the init step (game engines, SDKs, shared internal libs across teams); subtrees suit developer-simplicity-first, single-team monorepos absorbing a helper library that's unlikely to be contributed back. And often the right answer is neither — a real package manager (npm, cargo, pip, Go modules) beats both Git-native strategies for published packages.

**Prove it:** Use `git bisect` to pin a bug to a single introducing commit on a seeded history, install a hook that enforces one project rule, and write a short decision memo comparing submodules vs. subtrees for one concrete vendoring scenario — plus demonstrate a safe rewrite using `push --force-with-lease`.

---

## Level 10 — [Master] Team Workflows and Repository Architecture

**Capability:** You choose and defend a branching/integration strategy based on team size, cadence, and review culture — not habit — and you can look at a repo's history cold and diagnose its workflow (or the lack of one).

**Cluster:** The three variables that drive workflow choice; trunk-based development vs. feature-branch+PR vs. Gitflow; merge-commit vs. rebase-linear vs. squash policy; protected branches and CI gates; commit hygiene as team infrastructure; team-scale recovery.

**Teaching**

The capstone insight: **Git history is read as often as it is written.** Every merge policy, branch-naming convention, and CI gate is a choice about how the history reads six months from now to someone who wasn't in the room. There is no universally "correct" workflow — only the one that fits your team's actual constraints.

**Three variables determine the right model**, and getting them wrong means borrowing a solution to someone else's problem: (1) **team size / coordination cost** — three co-located engineers can talk through conflicts live; thirty distributed engineers cannot, and a model tuned for one will either collapse or feel like bureaucratic overhead at the other scale; (2) **release cadence** — continuous-deploy teams need main always releasable with no half-finished work; quarterly-release teams need a stabilization branch to receive patches while development continues; (3) **review culture** — some teams treat every main commit as sacred and reviewed; others optimize for speed and accept messier history as long as the code works. Both are legitimate; each demands different policy.

**Trunk-based development (TBD)**: everyone integrates to one shared branch at least daily via short-lived branches (hours to a day or two) or direct tiny commits. The structural guarantee: integration conflicts are discovered small, because divergence windows are short — conflict difficulty is not linear in divergence time, it compounds, so shortening the window disproportionately reduces pain. **Feature flags** are the technique that makes TBD work for large features: incomplete code ships to main behind a flag that's off in production, decoupling "ship the code" from "activate the feature," so a branch stays short-lived even across months of work. TBD fits continuous-deployment teams with strong CI/test coverage and roughly under fifty engineers with good communication norms; the standard objection ("one broken commit breaks everyone") is answered by making CI gates and feature flags non-negotiable, not by abandoning the model — if your CI is slow or coverage weak, fix that first.

**Feature branch + pull request (GitHub Flow style)**: each unit of work lives on a named branch; a PR opens against main; CI runs, reviewers comment, an approval gates the merge. The structural guarantee: main only changes through a human approval gate — valuable for large surfaces, compliance needs, or a "production deploys are significant events" culture. The risk it accumulates: the longer a PR lives, the larger its divergence, recreating the very problem TBD solves — this model only works well if branches stay genuinely short (PR open within a day, merged within a day or two).

**Gitflow / release branches**: adds `develop` as the integration target, `feature/*` merging into `develop`, `release/*` cut from `develop` for stabilization, `hotfix/*` cut from `main` for production patches, `main` reserved for production-ready state. Designed for versioned software needing multiple concurrent release lines (libraries/SDKs supporting v1.x patches alongside v2.x development; mobile apps with external app-store review cycles; enterprise software on quarterly/annual cycles). The caution: Gitflow is frequently cargo-culted onto continuously-deployed SaaS products where `develop`'s only real effect is adding coordination overhead with no corresponding benefit.

**Merge policy** — how branches die, chosen independently from the branching model, and the choice most teams make carelessly:
- **Merge commit** (`--no-ff`) preserves true topology (two parents record exactly when/what integrated); the graph can look noisy, but `git log --merges` or `--first-parent` filter it cleanly — "noisy graph" is often an overstated objection. Use when you want one commit to answer "what was in this batch" or to revert an entire feature atomically.
- **Rebase + fast-forward** replants branch commits atop current main before fast-forwarding, producing a perfectly straight line — clean to read, and every commit on main is independently self-contained for `bisect`. Tradeoff: SHAs change during the replant (harmless — the pre-rebase SHAs lived on a now-deleted branch — but you can no longer match a PR-description SHA to the post-merge commit on main).
- **Squash merge** collapses an entire branch into one commit on main, discarding intermediate WIP/typo/review-fix commits entirely (they're gone from main's line, though preserved in the platform's PR record). Produces the cleanest main-line but the least granular history; a large squashed feature commit can make `bisect` land on "the whole feature," eroding its usefulness — the real fix for that is smaller features, not abandoning squash.

**You must pick exactly one policy and enforce it** — histories where different PRs landed under different policies (some merged, some rebased, some squashed) give the reader no consistent mental model of what a unit of history means.

**Protected branches and CI gates** are the *enforcement* mechanism, not the policy itself — a written policy nobody's tooling enforces erodes under deadline pressure the first time someone needs a "just this once" exception. Typical platform settings: require passing status checks, require N reviewer approvals, disallow force pushes, disallow direct pushes (everything through PR). CI gate design matters as much as its existence: it should run the full test suite, linters/formatters (so human reviewers focus on logic, not style), security scanning, and ideally a coverage floor (raised deliberately, not ratcheted blindly on legacy code) — and it must be **fast**, because slow CI causes engineers to batch changes to amortize the wait, producing larger PRs and worse reviews; treat CI speed itself as a workflow investment.

**Commit hygiene as a team constraint**: Conventional Commits (`type(scope): description`, types like `feat`/`fix`/`docs`/`chore`/etc.) makes history machine-readable — changelogs and semantic version bumps can be generated automatically from `feat:`/`fix:`/`BREAKING CHANGE:` markers. Enforced via a `commit-msg` hook (Level 9) distributed through a hook manager so every team member gets it on clone, not just the person who set it up.

**Team-scale recovery** extends Levels 8–9 with two added constraints: `--force` is banned on any branch another engineer might be watching (branch protection's "disallow force pushes" enforces this for main at the platform level); `--force-with-lease` is fine on branches you personally own. And the reflog (Level 8) is **local to each clone** — it does not exist on the remote, so recovering from a bad force-push to a shared branch requires finding a teammate whose local clone still has the pre-incident commits in *their* reflog, having them create and push a recovery branch, getting a second person to confirm it looks right, and only then resetting the shared branch. The reason to ban force-push to shared branches isn't "unrecoverable" — it's "recovery requires coordination and wastes everyone's time." A generic incident sequence: don't panic-push anything; check the affected reflog for the last known-good SHA; create (don't reset onto) a recovery branch from that SHA; get a second pair of eyes; only then act on the shared branch.

The one-page team standard this level produces should name: the chosen branching model + one-paragraph rationale tied to your three variables; the merge policy + rationale; branch-naming and lifetime targets; protected-branch and CI-gate settings (specific check names); the commit-message convention; a recovery playbook with the exact commands for the most common accidents (accidental main commit, lost work after reset/rebase, deleted branch, corrupted force-push); and anticipated objections with direct responses (e.g., "squash loses history" → the full history still lives in the PR record; main becomes a readable summary, not the only copy). Treat the document as living — revisit every six months, because the right policy for a 5-person team at weekly releases is not the right policy for the same team at 50 people shipping continuously.

**Prove it:** Author a one-page Git workflow standard for a team: the chosen branching model with its rationale, the integration/merge policy and why, the recovery playbook pointing at the reflog/force-with-lease practices from earlier levels, and the guardrails (protected branches, required checks) — defensible against the obvious objections.

---

## Glossary

**Amend** — Replacing the most recent commit with a new one (new message and/or newly staged content); produces a new hash. Only safe pre-push.

**Ancestry / parent pointer** — The SHA(s) of preceding commit(s) stored in every commit object; following them backward traces full history. The root commit has none.

**Annotated tag** — A full object (tagger identity, timestamp, message, optional signature) that a tag ref points to, distinct from the commit it ultimately targets. Prefer for releases.

**Bare repository** — A repo with only the object database and refs, no working directory — the standard server-side form.

**Bisect** — `git bisect`'s built-in binary search to locate the commit that introduced a regression; `git bisect run <script>` automates it via exit codes.

**Blob** — Raw file content object, addressed by content hash; identical content across files/commits shares one blob.

**cat-file** — Plumbing command reading raw objects (`-t` type, `-p` pretty-print content).

**Cherry-pick** — Applying one existing commit's diff onto the current branch as a new (differently-hashed) commit.

**Client-side hook** — A local script (`.git/hooks/` or `core.hooksPath`) Git runs at defined moments; not transferred on clone.

**Commit object** — Snapshot pointer (tree) + parent(s) + author/committer + message. Never stores a diff.

**Commit range (A..B)** — Commits reachable from B not from A. `A...B` is the symmetric difference.

**Conflict markers** — `<<<<<<<` / `=======` / `>>>>>>>` delimiting ours/divider/theirs in an unresolved merge region.

**Content-addressed storage** — Object name = hash(content); identical content, identical name, automatic dedup and corruption detection.

**Detached HEAD** — HEAD holds a raw commit SHA instead of a branch name; new commits here are unlabeled and become reflog-only once you switch away.

**Directed acyclic graph (DAG)** — Git's history structure: directed edges (child→parent), no cycles possible.

**Fast-forward merge** — Target branch pointer just advances because it's an ancestor of the incoming tip; no merge commit.

**Feature branch** — A short/medium-lived branch isolating one unit of work, merged/rebased then typically deleted.

**FETCH_HEAD** — Ref written by every `fetch`, recording the fetched tip(s).

**Fetch vs. pull** — Fetch downloads and updates remote-tracking refs only; pull = fetch + integrate (merge/rebase) into your current branch.

**Fixup** — Interactive-rebase squash variant that discards the folded commit's message.

**Force-push** — `push --force`; overwrites the remote regardless of divergence. Prefer `--force-with-lease`.

**Force-with-lease** — Safer force-push: aborts if the remote moved since your last fetch.

**Garbage collection (gc)** — Compresses objects into packfiles and prunes unreachable objects past a grace period.

**HEAD** — Symbolic ref to your current branch, or a raw SHA in detached state.

**Interactive rebase** — `rebase -i`; an editable todo list of pick/reword/edit/squash/fixup/drop before Git replays commits.

**Lightweight tag** — A plain ref to a commit, no metadata, no separate object.

**ls-tree** — Plumbing command listing a tree object's entries.

**Merge base** — Most recent common ancestor of two branches; the three-way merge's reference point.

**Merge commit** — Two-parent commit recording that two diverged lines were joined.

**ORIG_HEAD** — Pre-operation HEAD position, written by merge/rebase/reset; a one-shot undo, overwritten by the next such op.

**Object database** — `.git/objects/`; content-addressed store of all blobs/trees/commits/tags.

**Plumbing command** — Low-level, stable, scriptable Git commands (`cat-file`, `update-ref`, `write-tree`, etc.).

**Porcelain command** — High-level, human-facing commands (`commit`, `status`, `merge`) whose output can change between versions.

**Protected branch** — Platform-enforced rules (required review/checks, no force/direct push) on a branch.

**Pull request (PR)** — Platform (not core-Git) feature proposing a merge, hosting review and CI.

**Rebase** — Replaying a commit range onto a new base, producing new hashes for every replayed commit.

**Ref** — A named pointer (file) resolving to a SHA; branches, tags, and remote-tracking refs are all refs.

**Reflog** — Local, time-ordered journal of every position HEAD/branches have occupied; the primary recovery tool.

**Refspec** — `<src>:<dst>` mapping for fetch/push ref translation.

**Remote-tracking branch** — Read-only local snapshot (e.g. `origin/main`) of a remote branch's last-known state, updated only by fetch.

**Reset --soft / --mixed / --hard** — Move branch pointer only; move pointer + reset index; move pointer + reset index + reset working tree (tracked files only).

**Rev-parse** — Plumbing command resolving any ref/expression to a full SHA.

**SHA hash** — Content-derived object identifier (SHA-1 historically, SHA-256 in newer repos — verify current docs).

**Squash** — Combining multiple commits into one, either during interactive rebase or as a platform "squash merge" policy.

**Stash** — Uncommitted work saved as a pair of commit objects on the `refs/stash` stack.

**Submodule** — A pinned external repo embedded via a gitlink tree entry + `.gitmodules`; requires explicit init/update.

**Subtree** — An external repo's history merged directly into a subdirectory of the host repo; no extra metadata or init step.

**Symbolic ref** — A ref pointing at another ref by name rather than a raw SHA; HEAD is the canonical example.

**Three-way merge** — Base + ours + theirs comparison; the standard merge algorithm.

**Trunk-based development** — All devs integrating to one shared branch frequently via short-lived branches or direct commits.

**Upstream / tracking branch** — The remote branch a local branch is configured to compare/push/pull against by default.

**Working directory** — The actual checked-out files on disk that Git watches but does not own.
