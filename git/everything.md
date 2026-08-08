Git. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/git/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/git/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/git/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/git/high-level-lesson.md)
5. [Snapshots Not Diffs The Three States](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L01-snapshots-not-diffs-the-three-states.md)
6. [Commits As A Chain History And Identity](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L02-commits-as-a-chain-history-and-identity.md)
7. [Branches And Head Pointers Not Folders](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L03-branches-and-head-pointers-not-folders.md)
8. [The Object Model Blobs Trees Commits](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L04-the-object-model-blobs-trees-commits.md)
9. [Refs The Index And Plumbing Vs Porcelain](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L05-refs-the-index-and-plumbing-vs-porcelain.md)
10. [Merging Three Way And Resolving Conflicts](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L06-merging-three-way-and-resolving-conflicts.md)
11. [Rebase Vs Merge And Interactive Rebase](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L07-rebase-vs-merge-and-interactive-rebase.md)
12. [Reflog Recovery And The Stash](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L08-reflog-recovery-and-the-stash.md)
13. [Rewriting History Safely Bisect Hooks Submodules](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L09-rewriting-history-safely-bisect-hooks-submodules.md)
14. [Team Workflows And Repo Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/git/lessons/L10-team-workflows-and-repo-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/git/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/git/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/git/dictionary.md)


Part 1. Index.

Git, Version Control Deeply.
From "I commit and push" to "I understand Git internals and can rescue any repo state."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: snapshots not diffs the three states
L02: commits as a chain history and identity
L03: branches and head pointers not folders
L04: the object model blobs trees commits
L05: refs the index and plumbing vs porcelain
L06: merging three way and resolving conflicts
L07: rebase vs merge and interactive rebase
L08: reflog recovery and the stash
L09: rewriting history safely bisect hooks submodules
L10: team workflows and repo architecture


Part 2. Rubric.

Git, Version Control Deeply: Self Assessment Rubric (1, 10).

Git is deceptively easy to start and deceptively hard to master. The commands feel simple, but the mental model underneath them, a content addressed graph of immutable objects with movable named pointers, is what separates someone who memorizes incantations from someone who can reason their way out of any situation. Use this rubric honestly. The gaps between levels are where most real learning lives.

Accuracy note: this rubric describes concepts and capabilities, not command flags or version specific behavior. Git's internal formats and command syntax evolve; always verify specifics against the official Git documentation or for the version you are running.


Part 3. Concepts.

Git, Version Control Deeply: The CONCEPTS Ladder.

Git rewards people who understand its internals. Most developers learn just enough porcelain to survive, add, commit, push, panic. This ladder takes you deeper, rung by rung, from the mental model of a snapshot to the team contracts that make shared history readable. Each rung names the cluster of ideas you need to own before the next one makes sense. The handles are the concrete demonstrations that prove you have them.

Rung 1, Beginner Snapshots, Not Diffs: The Three States of a File.

Cluster: What Git actually records

Git stores full snapshots of your project at each commit, not line by line diffs between versions, this is the foundational misconception to unlearn. Every file you touch lives in exactly one of three places at any moment: the working directory (your actual filesystem), the staging area also called the index (a deliberate middle step where you compose the next commit), or committed history (permanent, content addressed snapshots). The init/add/commit loop exists because staging is intentional: you choose which changes belong in this commit before sealing it. shows which state each file is in; and tell you what changed between states; shows you what each committed snapshot contains.

Handle: Initialize a fresh repo and produce a 5 commit history where you can, for each commit, explain in plain English which files were in the working tree vs. staged vs. committed at that moment, proven by a narrated walkthrough.

Rung 2, Beginner Commits as a Chain: History, Identity, and Authorship.

Cluster: A commit as a node with a parent pointer

Every commit is a data structure containing a pointer to its parent commit, a pointer to a tree snapshot, author name/email/timestamp, committer name/email/timestamp, and a message. These parent pointers chain commits into linear (or eventually branching) history. The commit hash identifies the exact contents of that snapshot, change anything, including the timestamp or parent, and the hash changes. Author and committer differ: the person who wrote the patch and the person who applied it can be distinct, which matters in patch based workflows. Commit messages are an interface to future readers, including yourself, a vague message is a bug report without a stack trace.

Handle: Take a real project history and produce an annotated reading that traces parent links by hash, identifies a merge vs. a linear stretch by eye, and explains why two commits with identical content can have different hashes.

Rung 3, Novice Branches and HEAD: Pointers, Not Folders.

Cluster: The realization that a branch is just a movable pointer

A branch is not a folder, a copy, or a container, it is a single file under containing one commit hash. When you commit, Git moves that pointer forward automatically. HEAD is a special pointer that tells Git which branch (or commit) you are currently on; normally HEAD contains the branch name, not a hash. Detached HEAD occurs when HEAD points directly at a commit hash rather than a branch name, useful for inspection, dangerous if you commit without capturing that work in a new branch first. Switching branches rewrites your working tree to match the snapshot at the target commit, which is why Git warns you about uncommitted changes before letting you switch.

Handle: Demonstrate that a branch is a one line file under refs by creating two branches off one commit, switching between them, and entering then escaping a detached HEAD state, narrating at each step exactly where HEAD, the branch ref, and the working tree point.

Rung 4, Intermediate The Object Model: Blobs, Trees, Commits, and the DAG.

Cluster: Cracking open.git

Git's storage layer has exactly four object types: blob (raw file content), tree (a directory listing of blobs and subtrees), commit (the full snapshot node), and tag (an annotated pointer to any object). All four are stored under using the SHA 1 (or SHA 256 in newer repos) of their content, so identical content produces identical hashes and is stored exactly once, no duplication. A commit points to one tree; that tree points to blobs and subtrees; those point further down; commits point to parent commits, together these form a directed acyclic graph (DAG). and let you inspect raw objects and see this structure directly. Understanding the DAG is the prerequisite for understanding merge, rebase, and garbage collection.

Handle: Hand walk a single commit with: from the commit object to its tree, into subtrees, down to a blob, drawing the resulting blob/tree/commit graph on paper and explaining why content addressing makes the hash both the name and the integrity check.

Rung 5, Intermediate Refs, the Index Internals, and Plumbing vs. Porcelain.

Cluster: Where pointers actually live

Refs are files; the ref namespace is a directory tree under plus the file for performance once a repo accumulates many refs. Special refs serve specific roles: HEAD tracks the current branch, ORIG HEAD records where HEAD was before a risky operation (merge, rebase, reset), FETCH HEAD tracks the last fetched remote tip, MERGE HEAD holds the incoming branch during a merge in progress. Remote tracking refs (like ) are read only local copies of what the remote last reported. Lightweight tags are just refs; annotated tags are full objects with their own hash. The index is a real binary file at representing the staged snapshot, not a diff, but a full file listing. Porcelain commands (add, commit, checkout) are ergonomic wrappers around plumbing commands (update index, write tree, commit tree, cat file), understanding the split demystifies what the friendly commands actually do.

Handle: Map a repo's entire ref namespace by reading the refs directory and packed refs, then explain the role of each special ref, and show with or how porcelain commands are plumbing underneath.

Rung 6, Advanced Merging: Three Way Merges and Conflict Resolution.

Cluster: How Git combines histories

When you merge two branches, Git first identifies the merge base, the most recent common ancestor commit in the DAG. It then performs a three way merge: for each file, it compares the base version, "ours" (current branch tip), and "theirs" (incoming branch tip). If only one side changed a region, Git takes that side automatically. If both sides changed the same region differently, Git emits conflict markers and stops for you to resolve. A fast forward merge is a special case where no common ancestor computation is needed, the current branch tip is an ancestor of the incoming tip, so Git just moves the pointer. A true merge commit has two parent pointers and is the record that two lines of history were joined. Understanding conflict markers as ours/base/theirs (surfaced with ) makes resolution deliberate rather than a guess.

Handle: Engineer a real three way conflict, then resolve it by explaining each conflict hunk in terms of merge base / ours / theirs, and separately produce both a fast forward merge and a true two parent merge commit, articulating why each occurred.

Rung 7, Advanced Rebase vs. Merge, and Interactive Rebase.

Cluster: Rebase as commit replay

Rebase takes a sequence of commits and replays them, one by one, onto a new base commit, each replayed commit gets a new hash because its parent is different, even if its diff is identical. The result is a linear history as if the feature branch had been written after the base, not alongside it. Merge preserves the actual shape of the graph: parallel work, then a join point. Neither is universally correct; rebase produces cleaner linear history for code review, merge preserves the true record of when work happened. The golden rule: do not rebase commits that others have already built on, their history diverges and force push becomes necessary, which breaks collaborators. Interactive rebase  lets you squash (combine), fixup (combine and discard message), reword, reorder, edit, and drop individual commits before they become shared, it is the standard tool for polishing a branch before a pull request. Cherry pick is the same replay machinery applied to a single commit picked by hash.

Handle: Take a messy feature branch and produce a clean, reviewable history via interactive rebase (squash WIP commits, reword messages, reorder, drop a mistake), then explain why every rebased commit has a new hash and when doing this would be dangerous on a shared branch.

Rung 8, Expert The Reflog, Recovery, and the Stash.

Cluster: Commits are rarely truly lost

The reflog is a local only, append only journal stored at that records every time HEAD or a branch pointer moves, with timestamps and the hash it moved from and to. Because Git's object store is content addressed and objects are not deleted until garbage collection runs (which has a generous grace period by default), commits that are no longer reachable via any named ref still exist in the object store and are findable through the reflog. This means a hard reset, a deleted branch, or a botched rebase can almost always be undone if you act before GC. has three modes: moves only the branch pointer (staged and working tree untouched), (the default) moves the pointer and unstages (working tree untouched), moves the pointer and discards both staged and working tree changes. saves uncommitted work as a pair of commits (one for the index, one for the working tree) on a hidden stack, making it a lightweight way to context switch without committing noise.

Handle: Deliberately destroy work three ways, a hard reset, a deleted branch, and an aborted rebase, and recover each using the reflog or ORIG HEAD, narrating why the commits survived and how differ in what they move.

Rung 9, Expert Rewriting History Safely, Plus Bisect, Hooks, and Submodules.

Cluster: Power tools and team contracts

Amending the last commit, filtering entire branches, or squashing across a PR are all history rewrites, they produce new hashes for every affected commit and require force pushing, which can destroy collaborators' work if done carelessly. is the safe form: it refuses to push if the remote has commits your local copy does not know about, protecting you from overwriting work you have not seen. automates a binary search through history to find the commit that introduced a regression: you mark one commit as good and one as bad, run your test after each bisect step, and Git narrows to the culprit in O(log n) steps. Hooks are scripts in (client side) or on the server that Git runs at defined points, pre commit, commit msg, pre push, pre receive, enabling automated linting, message format enforcement, or CI gates without a platform dependency. Submodules embed another repo at a pinned commit inside your repo; subtrees merge another repo's history into a subdirectory, each trades off complexity of updates against simplicity of cloning; verify current Git docs for the precise operational differences between them before choosing.

Handle: Use to pin a bug to a single introducing commit on a seeded history, install a hook that enforces one project rule, and write a short decision memo comparing submodules vs. subtrees for one concrete vendoring scenario, plus demonstrate a safe rewrite using.

Rung 10, Master Team Workflows and Repository Architecture.

Cluster: History as a communication artifact

At scale, Git decisions are team decisions: the branching model, the merge policy, and the commit hygiene rules shape the history that engineers will read and bisect years from now. Trunk based development keeps everyone on one branch with short lived feature flags, minimizing merge complexity and maximizing integration frequency; long lived feature branch models allow slower review cycles and can accumulate painful divergence. Pull request review flow is the standard integration gate regardless of model, the question is how long branches live and how often they sync with main. Merge policy determines history shape: a regular merge commit preserves branch topology and authorship; rebase and merge produces linear history; squash merge collapses a branch to one commit, losing individual history but producing a clean main. Protected branches, required status checks, and CODEOWNERS files are the guardrails that encode team agreements in the platform rather than in memory. Good commit hygiene, atomic commits, meaningful messages in imperative mood, no broken state commits, is the difference between a history you can bisect and one you can only with regret.

Handle: Author a one page Git workflow standard for a team: the chosen branching model with its rationale, the integration/merge policy and why, the recovery playbook pointing at the reflog/force with lease practices from earlier rungs, and the guardrails (protected branches, required checks), defensible against the obvious objections.


Part 4. High Level Lesson.

Git, Version Control Deeply: A Standalone Mini Course.

Git rewards people who understand its internals. Most developers learn just enough porcelain to survive, add, commit, push, panic. This lesson takes you from "I commit and push" to "I understand Git internals and can rescue any repo state." By the end you will be able to: explain exactly what a commit records and why its hash is stable; read and predict / output; treat branches as cheap movable pointers rather than folders; open and hand walk the blob/tree/commit graph; know where every ref actually lives on disk and how porcelain commands map to plumbing; resolve merge conflicts deliberately using merge base/ours/theirs; clean up history with interactive rebase and know when that's dangerous; recover from almost any local disaster using the reflog; rewrite history safely with force with lease, hunt regressions with bisect, automate checks with hooks, and choose between submodules and subtrees; and finally, design and defend a team level branching/merge/guardrail policy.

The ten levels build strictly on each other. Levels 1, 3 give you the mental model (snapshots, chained identity, movable pointers). Level 4, 5 crack open the actual storage, objects and refs, so nothing is "magic" anymore. Levels 6, 7 teach the two ways Git combines history (merge, rebase). Levels 8, 9 are the power user rungs: recovery and safe rewriting. Level 10 zooms out to how a whole team should use all of the above.

How to use this lesson.

Read it top to bottom once, out loud if that helps retention, each level assumes the previous ones. Then use it as a voice Q&A partner: ask "why does X happen" or "quiz me on level N" and reason from the concepts here. Everything you need is in this single file, no other reference is required.

The 10 Level Map.

Level 1, Beginner Snapshots, Not Diffs: The Three States of a File.

Capability: You understand that Git stores full snapshots, not line by line diffs, and you can name and reason about the three states any file passes through.

Cluster: What Git actually records, snapshot vs. diff, working directory, staging area (index), committed history.

Teaching

The foundational misconception to unlearn: Git does not store a history of changes. It stores a full snapshot of your tracked files at every commit. The mental model that clicks: a photographer at a crime scene. The working directory is the scene itself, anything can be touched, nothing is official. The staging area (the index) is the evidence table, you deliberately curate what belongs in the next official record. The commit is the photograph, an immutable, timestamped snapshot of exactly what was on the table when the shutter clicked.

Every file lives in exactly one of three places at any moment, and often in more than one simultaneously with different content: the working tree (your disk), the index (, a real binary file, not a metaphor), and the last commit. is not one comparison, it runs two comparisons at once: staged changes = index vs. last commit; unstaged changes = working tree vs. index. Untracked files are files Git has never seen at all, not in the index, not in any commit.

(no args) shows working tree vs. index only. This is the source of the single most common beginner confusion: "I made changes but shows nothing", almost always because you already staged the change, so working tree and index now agree, and you need (a.k.a. ) to see index vs. last commit. shows the combined total.

Because commits are full snapshots (not diffs), a commit doesn't care whether a given file changed, if it's unmodified, the new commit snapshot just re references the same content (deduplicated by hash, more on that in Level 4). The diff you see in or is computed at display time by subtracting one snapshot from another; it is never stored as a diff. This is why "reverting a commit" doesn't undo a diff, it creates a new snapshot that happens to look like an older one.

The core workflow loop, which underlies everything else in Git: edit the working tree becomes inspect (status/diff) becomes choose what to record  becomes confirm what's staged  becomes record the snapshot  becomes verify. The index's power is selective staging: you can edit two files, stage only one, and commit just that one, the other's change waits in the working tree for a future commit. skips the deliberate curation step by auto staging all already tracked modified files; useful once you're fluent, risky before that, because it hides exactly what's about to go into the snapshot.

Distinguish "untracked" (Git has literally never seen this file) from "unstaged/modified" (the file is tracked, but working tree differs from index), the fix  looks the same for both but the reason differs, and conflating them is a common source of confusion.

Prove it: Initialize a fresh repo and produce a 5 commit history where, for each commit, you can explain in plain English which files were in the working tree vs. staged vs. committed at that moment, proven by a narrated walkthrough.

Level 2, Beginner Commits as a Chain: History, Identity, and Authorship.

Capability: You understand a commit as a node carrying a parent pointer, tree reference, author/committer metadata, and a message, and you can read history as a graph rather than a flat list.

Cluster: A commit as a data structure; parent pointers chaining commits into a DAG; hash identity; author vs. committer; commit ranges.

Teaching

Every commit object is a small plaintext record containing: tree (a pointer to the root snapshot, introduced fully in Level 4), parent (the hash of the preceding commit, absent for the root commit, one hash for an ordinary commit, two for a merge commit, more for a rare octopus merge), author (name/email/timestamp of whoever wrote the change), committer (name/email/timestamp of whoever recorded it into the repo, often identical to author, but they diverge), and the commit message.

The receipt chain analogy: each commit is a stapled receipt bearing a serial number (the hash) computed from its own content plus the previous receipt's serial number. Change anything, the message, the author, even the timestamp by one second, and the hash changes completely, because the hash is computed over the entire serialized content: tree hash, every parent hash, author line, committer line, message. This is why two commits with byte identical file content can have completely different hashes, if their parent, author, timestamp, or message differ, the objects differ. This is the key answer to a classic rubric anchor question.

These parent pointers chain commits into a directed acyclic graph (DAG): directed because edges point from child to parent (newer becomes older), acyclic because a commit can never be its own ancestor (enforced automatically by content addressing, a cycle would require a commit to hash to itself). Linear history is a straight chain; a merge commit is the one node type with two parent pointers, joining two previously diverged lines back into one.

Author vs. committer diverge in real, recurring situations: email patch workflows (contributor authors, maintainer commits via ); rebase (original author/timestamp preserved, but a new commit object is created, new parent means new hash, so committer becomes whoever ran the rebase, now); amend ( updates committer identity/timestamp, keeps author unless told otherwise); and platform merge buttons (squash merge authors the PR author but commits as the bot). Filtering history "by committer" to find "Jane's commits" is a common mistake in CI heavy repos, filter by author instead.

Range syntax lets you query the graph: A.B means "commits reachable from B but not from A", in linear history, everything after A up to B. answers "what landed since we tagged v1.0?" The symmetric A.B (three dots) means commits reachable from either but not both, useful comparing diverged branches. Note the trap: walks the graph (which commits); computes a tree comparison (net content change), semantics for / differ subtly between log and diff, so when in doubt use log with two dots for "what's new" and be deliberate with diff.

Reading: lines with a plain and no branching are a linear stretch (one parent each); or marks a merge commit (two parents, verify with, which prints two hashes for a merge). Read top to bottom as newest to oldest; arrows point toward the past, not the future, a very common initial misreading. shows everything reachable from any ref; it does NOT show dangling/orphaned commits that no ref points to (that's what the reflog, Level 8, is for). Short hashes (first 7 chars) are a display convenience Git resolves for you, never hard code them in scripts or docs where stability matters; use for a full hash or a tag instead. Finally: write commit messages as decisions, not diffs, the subject in imperative mood, the body explaining why, not what (the diff already shows what).

Prove it: Take a real project history and produce an annotated reading that traces parent links by hash, identifies a merge vs. a linear stretch by eye, and explains why two commits with identical content can have different hashes.

Level 3, Novice Branches and HEAD: Pointers, Not Folders.

Capability: You've had the realization that a branch is just a lightweight movable pointer to a commit, and HEAD is a pointer to your current position, not a copy, not a container.

Cluster: Branch as a one line ref file; HEAD as a symbolic ref; detached HEAD; switching mechanics; branch cost; tags vs. branches.

Teaching

The library with sticky notes analogy: books (commits) never move or get copied. A branch is a sticky note that says "shelf number X", literally, is a plain text file containing exactly one 40 character commit hash and a trailing newline. costs one tiny file write. It doesn't matter whether your repo has ten commits or ten million, the branch file is always the same tiny size. This is why "branch early, branch often" is genuinely sound Git advice, unlike older VCSs where branching copied whole trees.

When you commit while a branch is checked out, Git: (1) writes a new commit object, (2) overwrites that one branch ref file with the new hash, (3) leaves every other branch file completely untouched. That is the entire mechanism of "advancing a branch."

is also a plain file. Normally it holds a symbolic ref, a ref that names another ref rather than a commit directly. Resolving HEAD to an actual commit takes two hops: HEAD becomes branch file becomes hash. Detached HEAD is the state where contains a raw commit hash instead of a line, you get there via or checking out a tag/raw SHA directly. It is not dangerous by itself; the danger is committing while detached: those new commits do exist and do advance HEAD directly, but no branch label tracks them, so once you switch away they become unreachable except via the reflog (Level 8). The fix if you want to keep detached work: before switching away, capturing the tip under a real label.

Switching branches (, the modern preferred command over for this purpose) does three things: resolve the target commit becomes compute the diff between your current tree and the target tree becomes apply only the differing files to the working tree and index (unchanged files aren't touched). This is why switching between branches that share history is fast. Git refuses to switch if uncommitted changes would be clobbered by files the target branch also touches; changes that don't conflict survive the switch.

Tags vs. branches: both are ref files, but a tag never moves once created (permanent label, used for releases); a branch moves forward on every commit (movable label, used for active development lines). refuses to delete a branch with unmerged commits (read the refusal message, it names the at risk commits); forces it, orphaning those commits until GC (though the reflog can still rescue them for a while). Remote tracking branches (, under ) are a separate, read only concept updated only by fetch, deleting your local branch feature is not the same operation as deleting the remote tracking copy or the actual remote branch.

Prove it: Demonstrate that a branch is a one line file under by creating two branches off one commit, switching between them, and entering then escaping a detached HEAD state, narrating at each step exactly where HEAD, the branch ref, and the working tree point.

Level 4, Intermediate The Object Model: Blobs, Trees, Commits, and the DAG.

Capability: You've opened and can hand walk from a commit hash down to a blob using plumbing commands, and you understand content addressing as the reason the whole system is trustworthy.

Cluster: The four object types; content addressed storage; the DAG as a graph of these objects; plumbing commands for inspection.

Teaching

Git has exactly four object types, and everything it does is composed from them.

Blob, raw file content only. No filename, no permissions, no metadata, just bytes, hashed as. Because the filename isn't part of the blob, two files anywhere in the repo with identical content hash identically and are stored once, automatic, free deduplication.

Tree, a directory listing. Each entry records a mode ( regular file, executable, subdirectory/tree, symlink), an object type (blob or tree), a 40 char SHA, and a bare filename (no path). A tree entry pointing to another tree is a subdirectory; nesting can be arbitrarily deep. One root tree captures an entire snapshot.

Commit, points to exactly one root tree, zero or more parent commit hashes, author/committer identity+timestamp, and a message. It never stores a diff or individual files, only a pointer to one complete snapshot plus pointers to previous snapshots. 's diff is computed on the fly by comparing the commit's tree to its parent's tree.

Tag (annotated), a fourth object type wrapping a target hash (usually a commit) plus tagger identity, timestamp, message, and optional GPG signature. Lightweight tags are not objects at all, just refs (a plain file with a hash), covered fully in Level 5.

Content addressed storage: every object lives under, named by the SHA 1 (or SHA 256 in newer repos, verify current docs) of its own content. Git computes the hash before storing, so writing identical content twice is a no op, and any bit flip corruption is immediately detectable by re hashing. This single property explains a dozen Git behaviors that otherwise look mysterious: feels instant because it compares hashes, not bytes; branches sharing history don't duplicate files because identical trees point at the same blobs; a commit is immutable because changing anything changes its hash, which cascades to every descendant hash and breaks the chain.

The DAG: directed (edges point child becomes parent only) and acyclic (guaranteed by content addressing, a commit's hash depends on its parent's hash, so a cycle would require self hashing, which is impossible). Concretely, one commit's object graph looks like: commit becomes tree (root) becomes blob(s), subtree(s) becomes deeper blobs/trees. Editing one deeply nested file and committing creates new objects only along the path from that file back to the root: a new blob for the changed file, a new tree for its immediate directory, a new tree for each ancestor directory up to root, and a new commit, everything else is reused by hash reference. A change to one file in five might create only four new objects, not five.

Plumbing commands for direct inspection: prints an object's type; pretty prints its content; (add to recurse, for just names) lists a tree's entries; resolves any ref/expression to a full hash; computes (optionally stores, with ) a file's hash without needing a commit at all. These are stable, scriptable, and the right tool whenever porcelain output is ambiguous.

Prove it: Hand walk a single commit with: from the commit object to its tree, into subtrees, down to a blob, drawing the resulting blob/tree/commit graph on paper and explaining why content addressing makes the hash both the name and the integrity check.

Level 5, Intermediate Refs, the Index Internals, and Plumbing vs. Porcelain.

Capability: You know exactly where every named pointer in a repo lives on disk, you understand the index as a concrete binary data structure (not a fuzzy "staged files" concept), and you can explain which plumbing commands a given porcelain command calls underneath.

Cluster: Refs as files; packed refs; special refs (HEAD, ORIG HEAD, MERGE HEAD, FETCH HEAD, etc.); remote tracking refs; lightweight vs. annotated tags; the index as a binary format; plumbing vs. porcelain.

Teaching

Refs are the "card catalog" over the object "library" from Level 4. holds local branches (one file per branch, one hash inside). holds tags. holds remote tracking refs. For repos with thousands of refs, per file storage gets expensive, so Git compacts many into a single file, lines of, with lines that "peel" an annotated tag to the commit it ultimately targets. Ref lookup checks the loose file first, falls back to packed refs.

Special refs, each a small file with a specific job:
HEAD, almost always symbolic; raw SHA means detached HEAD (Level 3).
ORIG HEAD, written by merge/rebase/reset/am before they act, recording the pre operation position. Your first line, single shot undo. It's overwritten by the next such operation, so it only rescues the most recent one.
MERGE HEAD, written during an in progress conflicted merge; holds the incoming ("theirs") commit's SHA; used to build the merge commit's second parent.
FETCH HEAD, written by every; records what was just downloaded. is literally fetch + merge/rebase against FETCH HEAD.
CHERRY PICK HEAD / REVERT HEAD / BISECT HEAD, same pattern, for their respective in progress operations.

Remote tracking refs  are read only local snapshots of what the remote last reported, updated only by fetch (or pull, which fetches first). This is the source of a classic confusion: updates these but does not touch your local branch or working tree; people expect main to advance and are confused when it doesn't, shows what fetch brought down that you haven't integrated yet.

Lightweight vs. annotated tags: both live in, but a lightweight tag is a plain ref pointing straight at a commit (no metadata); an annotated tag's ref points at a full tag object (from Level 4) carrying tagger identity, timestamp, message, and optional signature, which then points to the commit. Use annotated for anything shared/released; lightweight for private bookmarks.

The index  is a real binary file, not a metaphor: a 12 byte header (magic bytes, version, entry count) followed by a sorted list of cache entries, each recording ctime/mtime (to detect changes without re hashing), device/inode, mode, the blob SHA, flags, and the path, plus optional extensions and a trailing checksum. dumps it human readably as. The stage number is normally; during an unresolved merge conflict a single path gets three simultaneous entries at stages 1 (base), 2 (ours), 3 (theirs), this is literally how Git represents "this file is in conflict," a mechanism that becomes essential in Level 6.

= hash the file into a blob object + write a cache entry pointing at it into the index. = internally, (read the index, build tree objects bottom up, return the root tree SHA) becomes (build a commit object from that tree, the parent, author/committer, message) becomes update the current branch ref to the new commit hash. Doing this manually with plumbing (, ) is exactly what porcelain automates, proving the plumbing/porcelain split concretely.

Plumbing vs. porcelain, Git's two tier command design: plumbing (, ) is low level, stable, one operation per command, and safe to parse in scripts. Porcelain (status, add, commit, merge, log, push, pull) is high level, human friendly, does many things at once, and its output format can change between Git versions, never parse it in scripts. When porcelain output is ambiguous or surprising, drop a level: confused about the index?. Confused what a ref resolves to?. Confused what an object holds?.

Prove it: Map a repo's entire ref namespace by reading the refs directory and packed refs, then explain the role of each special ref, and show with or how porcelain commands are plumbing underneath.

Level 6, Advanced Merging: Three Way Merges and Conflict Resolution.

Capability: You know how Git finds a merge base and performs a three way comparison, you can distinguish a fast forward from a true merge commit, and you resolve conflicts deliberately by reasoning about base/ours/theirs rather than guessing.

Cluster: Merge base; three way merge algorithm; fast forward vs. true merge commit; conflict markers as structured data; the index during conflict; diff3 style.

Teaching

Analogy: you and a colleague each got a copy of a document frozen at some point, and now the edits must be reconciled. That frozen point is the merge base, the most recent common ancestor of the two branch tips (found via a lowest common ancestor walk of the DAG; inspect it directly with ). Your edits since then are "ours"; the colleague's are "theirs."

The three way merge algorithm considers, per region of each file, four cases against base/ours/theirs: unchanged on both sides becomes keep; changed only on ours becomes take ours; changed only on theirs becomes take theirs; changed differently on both sides becomes conflict, and Git emits markers and stops. (There are also structural conflicts, a file deleted on one side and modified on the other, or added differently on both, but the content case is the common one.) Conflict markers: (ours: the branch you're currently on / merging into) through through (theirs: the branch you named in / merging from). The base version isn't shown by default, enable it with, which inserts a block showing what both sides started from; reading it is almost always worth the extra thirty seconds because it tells you why each side made its change, not just what changed.

Fast forward is the trivial case: the target branch's tip is the merge base (it hasn't moved since the branch point), so Git just slides the branch label forward to the incoming tip, no reconciliation, no new commit, history stays linear. A true merge commit happens when both branches have moved since divergence: Git creates a new commit with two parent pointers (the target tip and the incoming tip) recording that two lines of history were joined, the only ordinary commit type with more than one parent. forces a merge commit even when a fast forward would be possible, to preserve the fact that a branch existed. A key anchor distinction: fast forward ness is about graph topology (is one tip an ancestor of the other?); conflict ness is about content (did both sides touch the same region?), they are independent axes, and a true merge commit with zero conflicts is entirely normal.

During an active conflict, reports "unmerged paths," and, tying back to Level 5, the index literally holds three simultaneous stage entries (1=base, 2=ours, 3=theirs) for each conflicted path. Editing the file to your intended final state, removing every marker, and running collapses those three stage entries back into one stage 0 entry; once all paths are resolved, finalizes the merge commit using MERGE HEAD as the second parent.

cleanly restores the pre merge working tree and index (safe as long as you haven't manually committed mid merge). Multiple common ancestors can exist after complex rebase/merge/cherry pick history (a "criss cross merge"); the default strategy (historically "recursive," now "ort" in recent Git) synthesizes a virtual merge base automatically, you don't need the algorithm's internals, just to know can legitimately return more than one SHA.

Prove it: Engineer a real three way conflict, then resolve it by explaining each conflict hunk in terms of merge base/ours/theirs, and separately produce both a fast forward merge and a true two parent merge commit, articulating why each occurred.

Level 7, Advanced Rebase vs. Merge, and Interactive Rebase.

Capability: You understand rebase as commit replay onto a new base (producing new hashes even for identical patches), you know exactly when each approach is appropriate, and you can use interactive rebase to polish a branch before review.

Cluster: Replay mechanics; why hashes change; the golden rule; interactive rebase commands; cherry pick as the same machinery applied once.

Teaching

Merge (Level 6) records: it joins two lines of work with a two parent commit, preserving the true shape of what happened, when. Rebase replays: given a feature branch diverged from main, finds the common ancestor, collects every commit on the feature branch not reachable from main, and re applies each one's diff, in order, on top of main's current tip, producing brand new commit objects (, ) with the same patch content but new parent pointers. After rebase, integrating into main can be a plain fast forward: the result is a perfectly straight line with no branch topology visible at all.

Why new hashes are unavoidable, not a quirk: a commit's hash is computed over its full content including its parent field. Rebase changes the parent (the new base), so even a byte identical patch produces a different hash, this is the content addressed integrity guarantee from Level 4 working exactly as designed. The original commits still exist in the object database (until GC) but no ref points to them anymore, they're orphaned.

This directly produces the golden rule: never rebase commits that have already been shared with (fetched by) other people. If commit B already exists in a colleague's clone, and you rebase to produce (same patch, new hash), their repo still has B and now diverges from your rewritten history. Reconciling requires either a confusing merge on their end or a force push from yours that can silently destroy their work. The practical rule: only rebase commits that live solely on your local branch or personal fork; once something is on a shared branch, treat it as immutable.

Interactive rebase  opens an editor with a plain text todo list, one line per commit, oldest at top. Each line starts with a command: pick (use as is), reword (use, but pause to edit the message), edit (pause after applying so you can amend/split via + separate commits), squash/s (fold into the commit above, combining messages), fixup/f (fold in, silently discarding the message, good for tiny WIP corrections), drop/d (delete entirely), exec/x (run a shell command between replayed commits, e.g. to run tests at each step). Reordering lines reorders the replay, but if commit B depends on something commit A introduces, moving B above A will fail to apply (the target file doesn't exist yet at that point in history), so think about dependencies before reordering.

Cherry pick  is the identical replay machinery applied to exactly one commit, landing it on your current HEAD as a new commit, useful for backporting a single fix without merging an entire branch.

After a rebase, always push with, never bare: checks that the remote hasn't moved since your last fetch and refuses if it has (protecting a teammate's concurrent push); overwrites unconditionally. Note the subtlety carried forward from this level into Level 9: the lease is only as fresh as your last fetch, closes the gap.

A subtle, high stakes pitfall specific to rebase conflicts: the "ours"/"theirs" orientation flips compared to merge. During rebase, HEAD/"ours" is the new base you're rebasing onto; "theirs" is the commit from your branch being replayed. This is the opposite of most people's intuition and a common source of silently discarding your own change while resolving a rebase conflict. When in doubt, and read carefully, or and reconsider.

Practical heuristic: rebase before opening a PR (clean, linear, reviewable history); merge when integrating a completed, reviewed PR (especially if you want the graph to show a feature branch existed); never rebase after a PR has merged or after others have fetched your branch. Avoid over squashing, twenty commits into one giant "Implement feature X" kills granularity and makes (Level 9) useless; aim for commits you'd be comfortable reverting independently.

Prove it: Take a messy feature branch and produce a clean, reviewable history via interactive rebase (squash WIP commits, reword messages, reorder, drop a mistake), then explain why every rebased commit has a new hash and when doing this would be dangerous on a shared branch.

Level 8, Expert The Reflog, Recovery, and the Stash.

Capability: You hold the key insight that commits are almost never truly lost until garbage collection runs, and you can recover a deleted branch, a hard reset tree, or a botched rebase using the reflog or ORIG HEAD. You know exactly what each reset mode moves.

Cluster: The reflog as a local append only journal; unreferenced but surviving objects; garbage collection timing; reset soft/ mixed/ hard; stash internals.

Teaching

The security camera analogy: every time a sticky note label (HEAD or a branch ref) moves, an overhead camera records the exact old position, new position, and timestamp. Sweep a pile into the trash (a hard reset, a branch delete, a bad rebase) and the "papers" (commit objects) are still physically in the bin, Git does not delete the underlying object immediately, it only removes the label pointing to it. The reflog is that camera's footage.

Concretely: logs every HEAD move; logs every move of that specific branch, each line formatted. This is written automatically for every normal local operation, you never opt in. Crucially, the reflog is local only; it is never transmitted by push or fetch, and it doesn't exist on the remote.

Why "lost" commits survive: moves your branch pointer back three commits; those three commits become unreferenced (no branch/tag/HEAD points to them) but their objects remain in until Git's garbage collector prunes objects that have been unreferenced longer than a configurable grace period (commonly on the order of weeks by default, verify gc.reflogExpire/gc.pruneExpire in current docs rather than trusting an exact number). In practice, unless you explicitly ran (never do this right after an accident) or a long time has passed, recovery is almost always possible: find the pre disaster hash in, then (or to recreate a deleted branch, or to bring just that commit back).

ORIG HEAD (introduced in Level 5) is the quick single shot version of this: merge, rebase, reset, and am all write the pre operation HEAD position there first, so is a fast one command undo, but it's a single file, overwritten by the next qualifying operation, so a chain of operations only lets you undo the most recent one; the reflog is the deeper, multi step version of the same safety net.

's three modes, the exact anchor distinction for this level, act on up to three things (branch pointer, index, working tree):

Mnemonic: = "I want to recommit these as something different" (everything you reset past becomes staged, ready to recombine). = "unstage everything, reconsider" (changes land as unstaged modifications, nothing deleted from disk). = "make the working tree match this commit exactly" (both staged and unstaged tracked changes are overwritten). Critical nuance: does not touch untracked files, only tracked files with modifications are overwritten; removing untracked files is 's job, a completely separate operation people often conflate with reset.

Stash is not magic, under the hood creates one or two ordinary commit objects (one for the index state, one for the working tree state, parented appropriately) and points the special ref at them, forming a stack. Because these are real commits, they show up in and survive a on your main HEAD entirely (different ref). By default stash does not include untracked files (/ adds them; / adds gitignored files too). = apply + auto drop; if the apply produces conflicts, the entry may still get dropped in some Git versions, prefer (keeps the entry) when conflicts are plausible, and manually once you've verified.

Prove it: Deliberately destroy work three ways, a hard reset, a deleted branch, and an aborted rebase, and recover each using the reflog or ORIG HEAD, narrating why the commits survived and how differ in what they move.

Level 9, Expert Rewriting History Safely, Plus Bisect, Hooks, and Submodules.

Capability: You can rewrite history (amend, filter, squash) without breaking teammates by using and team communication; you can binary search a regression to its exact introducing commit with bisect; you can automate checks with hooks; and you can reason through the submodule vs subtree tradeoff for vendoring.

Cluster: Safe rewriting mechanics and team contract; vs; client side and server side hooks; submodules vs. subtrees.

Teaching

The newspaper archive analogy: once history ships to a shared branch it's a public record, quietly swapping a page breaks everyone else's photocopy. But before it ships, your local/private branch is a draft room where editorial rewriting is normal, not deceptive.

replaces the most recent commit with a new object (new message and/or newly staged changes folded in), same mechanics as any rewrite: new hash, old commit still exists in the reflog but is no longer the branch tip. Safe pre push; requires a force push if already shared.

Filter based rewriting (, the modern recommended replacement for the older built in ) replays every commit in a repo through a transformation, e.g., stripping a mistakenly committed secret file from all of history. This rewrites every hash in the repo; every existing clone diverges afterward, so you must force push, ask every teammate to re clone or carefully rebase, and, critically, rotate any exposed credential regardless, since history rewriting only protects clones you actually update; a stale fork elsewhere may still hold the leaked secret.

vs: plain overwrites the remote unconditionally, silently destroying any commits a teammate pushed since your last fetch. checks your local remote tracking ref against the actual remote state and refuses if they don't match (meaning someone else pushed in between). The trap: the lease is only as fresh as your last fetch, if you fetched an hour ago and a teammate pushed 30 minutes ago, the lease check "passes" and you overwrite them anyway. Fix: as one habitual pair, or a shell alias, to close that window. The social layer (a quick heads up message) is still required, the flag is a safety net, not a substitute for communication.

automates binary search over the commit DAG to find a regression's introducing commit in roughly log₂(n) steps, mark the current tip bad, mark a known good commit/tag good, and Git checks out successive midpoints for you to test and classify (/bad) until it reports the first bad commit; returns you to your original branch (always run this, forgetting leaves you in detached HEAD). Fully automatable with where the script's exit code (0=good, nonzero=bad) drives the search, the one hard requirement is that the test be deterministic; flaky or timing/network dependent tests will misclassify commits and produce a wrong or failed bisect. Bisect cannot find bugs that only manifest under a race condition or specific data your test doesn't exercise, it's only as good as the test you feed it.

Hooks are scripts Git runs automatically at defined lifecycle moments; a non zero exit typically aborts the operation. Client side (run locally, live in or wherever core.hooksPath points): (lint/format/secret scan before the commit is created), (validate/rewrite the message, receives the message file path as its argument), (pre populate a template before the editor opens), (run tests or block direct pushes before data is sent), / (non blocking notifications or environment setup). Server side (always run for every push, not optional client side): (reject the whole push before any ref updates, e.g. force push protection), update (per ref policy), (deploy/notify after acceptance). Because is untracked by default, hooks don't travel with clones, the fix is pointing at a tracked directory, or a hook manager (Husky, Lefthook, pre commit, verify current tooling) that installs hooks automatically on setup. bypasses /; legitimate for emergencies, a red flag if routine (it means the hook is miscalibrated, too slow or too strict).

Submodules vs. subtrees, two strategies for embedding a foreign repository inside yours:

Submodule: the parent repo stores only a "gitlink" tree entry, a pinned commit hash plus the remote URL in, not the code itself. The foreign repo remains a fully separate Git repository checked out into that subdirectory. Cloning the parent does not auto populate submodules; every developer must run. Updating means explicitly checking out a new commit inside the submodule and committing the updated pointer in the parent, a deliberate, visible upgrade decision. Common footgun: forgetting to push the submodule's own commits before pushing the parent's updated pointer, leaving teammates referencing an unreachable commit.

Subtree: imports the foreign repo's content (and, without, its full history) directly into your repository's own history. alone gives collaborators everything, no extra init step, no separate inside. condenses upstream history into one commit rather than polluting your log with someone else's entire commit history. Pulling upstream updates later uses; contributing changes back upstream  is comparatively awkward. Vendored subtree code should be treated as effectively read only, local modifications drift from upstream and make future syncs painful.

Decision axis: submodules suit tight version pinning, active upstream maintenance, and teams whose tooling handles the init step (game engines, SDKs, shared internal libs across teams); subtrees suit developer simplicity first, single team monorepos absorbing a helper library that's unlikely to be contributed back. And often the right answer is neither, a real package manager (npm, cargo, pip, Go modules) beats both Git native strategies for published packages.

Prove it: Use to pin a bug to a single introducing commit on a seeded history, install a hook that enforces one project rule, and write a short decision memo comparing submodules vs. subtrees for one concrete vendoring scenario, plus demonstrate a safe rewrite using.

Level 10, Master Team Workflows and Repository Architecture.

Capability: You choose and defend a branching/integration strategy based on team size, cadence, and review culture, not habit, and you can look at a repo's history cold and diagnose its workflow (or the lack of one).

Cluster: The three variables that drive workflow choice; trunk based development vs. feature branch+PR vs. Gitflow; merge commit vs. rebase linear vs. squash policy; protected branches and CI gates; commit hygiene as team infrastructure; team scale recovery.

Teaching

The capstone insight: Git history is read as often as it is written. Every merge policy, branch naming convention, and CI gate is a choice about how the history reads six months from now to someone who wasn't in the room. There is no universally "correct" workflow, only the one that fits your team's actual constraints.

Three variables determine the right model, and getting them wrong means borrowing a solution to someone else's problem: (1) team size / coordination cost, three co located engineers can talk through conflicts live; thirty distributed engineers cannot, and a model tuned for one will either collapse or feel like bureaucratic overhead at the other scale; (2) release cadence, continuous deploy teams need main always releasable with no half finished work; quarterly release teams need a stabilization branch to receive patches while development continues; (3) review culture, some teams treat every main commit as sacred and reviewed; others optimize for speed and accept messier history as long as the code works. Both are legitimate; each demands different policy.

Trunk based development (TBD): everyone integrates to one shared branch at least daily via short lived branches (hours to a day or two) or direct tiny commits. The structural guarantee: integration conflicts are discovered small, because divergence windows are short, conflict difficulty is not linear in divergence time, it compounds, so shortening the window disproportionately reduces pain. Feature flags are the technique that makes TBD work for large features: incomplete code ships to main behind a flag that's off in production, decoupling "ship the code" from "activate the feature," so a branch stays short lived even across months of work. TBD fits continuous deployment teams with strong CI/test coverage and roughly under fifty engineers with good communication norms; the standard objection ("one broken commit breaks everyone") is answered by making CI gates and feature flags non negotiable, not by abandoning the model, if your CI is slow or coverage weak, fix that first.

Feature branch + pull request (GitHub Flow style): each unit of work lives on a named branch; a PR opens against main; CI runs, reviewers comment, an approval gates the merge. The structural guarantee: main only changes through a human approval gate, valuable for large surfaces, compliance needs, or a "production deploys are significant events" culture. The risk it accumulates: the longer a PR lives, the larger its divergence, recreating the very problem TBD solves, this model only works well if branches stay genuinely short (PR open within a day, merged within a day or two).

Gitflow / release branches: adds develop as the integration target, merging into develop, cut from develop for stabilization, cut from main for production patches, main reserved for production ready state. Designed for versioned software needing multiple concurrent release lines (libraries/SDKs supporting v1.x patches alongside v2.x development; mobile apps with external app store review cycles; enterprise software on quarterly/annual cycles). The caution: Gitflow is frequently cargo culted onto continuously deployed SaaS products where develop's only real effect is adding coordination overhead with no corresponding benefit.

Merge policy, how branches die, chosen independently from the branching model, and the choice most teams make carelessly:
Merge commit  preserves true topology (two parents record exactly when/what integrated); the graph can look noisy, but or filter it cleanly, "noisy graph" is often an overstated objection. Use when you want one commit to answer "what was in this batch" or to revert an entire feature atomically.
Rebase + fast forward replants branch commits atop current main before fast forwarding, producing a perfectly straight line, clean to read, and every commit on main is independently self contained for bisect. Tradeoff: SHAs change during the replant (harmless, the pre rebase SHAs lived on a now deleted branch, but you can no longer match a PR description SHA to the post merge commit on main).
Squash merge collapses an entire branch into one commit on main, discarding intermediate WIP/typo/review fix commits entirely (they're gone from main's line, though preserved in the platform's PR record). Produces the cleanest main line but the least granular history; a large squashed feature commit can make bisect land on "the whole feature," eroding its usefulness, the real fix for that is smaller features, not abandoning squash.

You must pick exactly one policy and enforce it, histories where different PRs landed under different policies (some merged, some rebased, some squashed) give the reader no consistent mental model of what a unit of history means.

Protected branches and CI gates are the enforcement mechanism, not the policy itself, a written policy nobody's tooling enforces erodes under deadline pressure the first time someone needs a "just this once" exception. Typical platform settings: require passing status checks, require N reviewer approvals, disallow force pushes, disallow direct pushes (everything through PR). CI gate design matters as much as its existence: it should run the full test suite, linters/formatters (so human reviewers focus on logic, not style), security scanning, and ideally a coverage floor (raised deliberately, not ratcheted blindly on legacy code), and it must be fast, because slow CI causes engineers to batch changes to amortize the wait, producing larger PRs and worse reviews; treat CI speed itself as a workflow investment.

Commit hygiene as a team constraint: Conventional Commits (, types like feat/fix/docs/chore/etc.) makes history machine readable, changelogs and semantic version bumps can be generated automatically from // markers. Enforced via a hook (Level 9) distributed through a hook manager so every team member gets it on clone, not just the person who set it up.

Team scale recovery extends Levels 8, 9 with two added constraints: is banned on any branch another engineer might be watching (branch protection's "disallow force pushes" enforces this for main at the platform level); is fine on branches you personally own. And the reflog (Level 8) is local to each clone, it does not exist on the remote, so recovering from a bad force push to a shared branch requires finding a teammate whose local clone still has the pre incident commits in their reflog, having them create and push a recovery branch, getting a second person to confirm it looks right, and only then resetting the shared branch. The reason to ban force push to shared branches isn't "unrecoverable", it's "recovery requires coordination and wastes everyone's time." A generic incident sequence: don't panic push anything; check the affected reflog for the last known good SHA; create (don't reset onto) a recovery branch from that SHA; get a second pair of eyes; only then act on the shared branch.

The one page team standard this level produces should name: the chosen branching model + one paragraph rationale tied to your three variables; the merge policy + rationale; branch naming and lifetime targets; protected branch and CI gate settings (specific check names); the commit message convention; a recovery playbook with the exact commands for the most common accidents (accidental main commit, lost work after reset/rebase, deleted branch, corrupted force push); and anticipated objections with direct responses (e.g., "squash loses history" becomes the full history still lives in the PR record; main becomes a readable summary, not the only copy). Treat the document as living, revisit every six months, because the right policy for a 5 person team at weekly releases is not the right policy for the same team at 50 people shipping continuously.

Prove it: Author a one page Git workflow standard for a team: the chosen branching model with its rationale, the integration/merge policy and why, the recovery playbook pointing at the reflog/force with lease practices from earlier levels, and the guardrails (protected branches, required checks), defensible against the obvious objections.

Glossary.

Amend, Replacing the most recent commit with a new one (new message and/or newly staged content); produces a new hash. Only safe pre push.

Ancestry / parent pointer, The SHA(s) of preceding commit(s) stored in every commit object; following them backward traces full history. The root commit has none.

Annotated tag, A full object (tagger identity, timestamp, message, optional signature) that a tag ref points to, distinct from the commit it ultimately targets. Prefer for releases.

Bare repository, A repo with only the object database and refs, no working directory, the standard server side form.

Bisect, 's built in binary search to locate the commit that introduced a regression; automates it via exit codes.

Blob, Raw file content object, addressed by content hash; identical content across files/commits shares one blob.

cat file, Plumbing command reading raw objects ( type, pretty print content).

Cherry pick, Applying one existing commit's diff onto the current branch as a new (differently hashed) commit.

Client side hook, A local script ( or core.hooksPath) Git runs at defined moments; not transferred on clone.

Commit object, Snapshot pointer (tree) + parent(s) + author/committer + message. Never stores a diff.

Commit range (A.B), Commits reachable from B not from A. A.B is the symmetric difference.

Conflict markers, / / delimiting ours/divider/theirs in an unresolved merge region.

Content addressed storage, Object name = hash(content); identical content, identical name, automatic dedup and corruption detection.

Detached HEAD, HEAD holds a raw commit SHA instead of a branch name; new commits here are unlabeled and become reflog only once you switch away.

Directed acyclic graph (DAG), Git's history structure: directed edges (child becomes parent), no cycles possible.

Fast forward merge, Target branch pointer just advances because it's an ancestor of the incoming tip; no merge commit.

Feature branch, A short/medium lived branch isolating one unit of work, merged/rebased then typically deleted.

FETCH HEAD, Ref written by every fetch, recording the fetched tip(s).

Fetch vs. pull, Fetch downloads and updates remote tracking refs only; pull = fetch + integrate (merge/rebase) into your current branch.

Fixup, Interactive rebase squash variant that discards the folded commit's message.

Force push; overwrites the remote regardless of divergence. Prefer.

Force with lease, Safer force push: aborts if the remote moved since your last fetch.

Garbage collection (gc), Compresses objects into packfiles and prunes unreachable objects past a grace period.

HEAD, Symbolic ref to your current branch, or a raw SHA in detached state.

Interactive rebase; an editable todo list of pick/reword/edit/squash/fixup/drop before Git replays commits.

Lightweight tag, A plain ref to a commit, no metadata, no separate object.

ls tree, Plumbing command listing a tree object's entries.

Merge base, Most recent common ancestor of two branches; the three way merge's reference point.

Merge commit, Two parent commit recording that two diverged lines were joined.

ORIG HEAD, Pre operation HEAD position, written by merge/rebase/reset; a one shot undo, overwritten by the next such op.

Object database; content addressed store of all blobs/trees/commits/tags.

Plumbing command, Low level, stable, scriptable Git commands (, etc.).

Porcelain command, High level, human facing commands (commit, status, merge) whose output can change between versions.

Protected branch, Platform enforced rules (required review/checks, no force/direct push) on a branch.

Pull request (PR), Platform (not core Git) feature proposing a merge, hosting review and CI.

Rebase, Replaying a commit range onto a new base, producing new hashes for every replayed commit.

Ref, A named pointer (file) resolving to a SHA; branches, tags, and remote tracking refs are all refs.

Reflog, Local, time ordered journal of every position HEAD/branches have occupied; the primary recovery tool.

Refspec, mapping for fetch/push ref translation.

Remote tracking branch, Read only local snapshot (e.g. ) of a remote branch's last known state, updated only by fetch.

Reset soft / mixed / hard, Move branch pointer only; move pointer + reset index; move pointer + reset index + reset working tree (tracked files only).

Rev parse, Plumbing command resolving any ref/expression to a full SHA.

SHA hash, Content derived object identifier (SHA 1 historically, SHA 256 in newer repos, verify current docs).

Squash, Combining multiple commits into one, either during interactive rebase or as a platform "squash merge" policy.

Stash, Uncommitted work saved as a pair of commit objects on the stack.

Submodule, A pinned external repo embedded via a gitlink tree entry +; requires explicit init/update.

Subtree, An external repo's history merged directly into a subdirectory of the host repo; no extra metadata or init step.

Symbolic ref, A ref pointing at another ref by name rather than a raw SHA; HEAD is the canonical example.

Three way merge, Base + ours + theirs comparison; the standard merge algorithm.

Trunk based development, All devs integrating to one shared branch frequently via short lived branches or direct commits.

Upstream / tracking branch, The remote branch a local branch is configured to compare/push/pull against by default.

Working directory, The actual checked out files on disk that Git watches but does not own.


Part 5. Snapshots Not Diffs The Three States.

Snapshots, Not Diffs: The Three States of a File.
The commit is a photograph, not a changelog: Git records a complete picture of your tracked files at every commit, understanding this makes every other command predictable.

Tier: Beginner Lesson handle: Initialize a fresh repo and produce a 5 commit history where you can, for each commit, explain in plain English which files were in the working tree vs. staged vs. committed at that moment, proven by a narrated walkthrough.

Intuition.

Most people learn Git by doing, which means they absorb a model that goes roughly: "I made changes, I saved them with a commit." This works fine right up until it doesn't, until you wonder why shows nothing even though you clearly changed a file, or why says "nothing to commit" when you know you did something. At that point you need the real model.

Here is the real model in one concrete analogy.

Think of a photographer documenting a crime scene.
The crime scene itself is the working directory, the actual files on your disk, in whatever state they're in right now. A detective can walk in and pick up anything, examine anything, change anything. Nothing is official yet. The room just exists.
The photographer's evidence table is the staging area (Git also calls it the index). Before clicking the shutter, the detective carefully places selected items on the table: "I want this knife, this document, and this shoe, not the whole room." The table lets you curate exactly what will appear in the official record. Items not on the table don't make it into the photo.
The commit is the photograph itself, a timestamped, immutable snapshot of everything on that evidence table at the moment the shutter clicked. Once taken, you can't change what's in it. You can take a new photo with different things, but the old photo is forever what it is.

Notice what this means:
Git does not record a list of changes. It records a complete picture each time. Yes, the picture is stored efficiently under the hood (Git deduplicates identical file content across commits), but conceptually every commit is a full snapshot of your tracked files.
The staging area is not an accident or a technicality. It is the deliberate curation step that separates "files I touched" from "files I intend to record this time."
The working directory is just your disk. Git does not own it. Git watches it.

If that feels abstract, the exercise in this lesson will make it visceral.

What's Actually Happening.

The three areas, named precisely.

Git divides your world into exactly three places:

1. The working tree (working directory)

This is the directory on your filesystem where you actually edit files. When you open README.md in your editor and type something, you've modified the working tree. Git knows what the working tree looks like because it compares it against the index. But Git has no special ownership of the working tree, it's just a directory.

2. The index (staging area)

The index is a binary file Git maintains at. It records, for each tracked path, the blob hash that represents the "next version to commit." When you run, you are writing into the index. When you run, Git takes the current state of the index and bakes it into a commit object. The index can hold a state that differs from both the working tree (you haven't staged all your edits) and the last commit (you've staged something new).

This is why the evidence table analogy is apt: the index is the intermediate, mutable, curated list of what's going in. Once a commit is made, the index still sits there, now pointing at the same content as the new commit, ready for the next round of edits.

3. The commit history (the repository)

This is the chain of commit objects stored inside. Each commit records a tree (which describes all the file paths and their content hashes), a pointer to its parent commit(s), an author, a committer, a timestamp, and a message. Commits are immutable, you cannot change what a commit recorded. You can only add new commits on top.

What is actually comparing.

runs two comparisons and reports them side by side:
Staged changes = differences between the last commit and the index. These are things you've ed but not yet committed.
Unstaged changes = differences between the index and the working tree. These are edits on disk that you haven't staged yet.
Untracked files = files in the working tree that Git has never seen, they aren't in the index or any commit.

This is the critical insight: is not one comparison. It is two comparisons happening at once, displayed together.

What shows (and what it doesn't).

Running with no arguments compares the working tree against the index. It shows you what you've edited but not yet staged. If you stage everything with, will show nothing, not because there are no changes relative to the last commit, but because the working tree and the index now agree.

To see what's staged (index vs. last commit), you need (also spelled ).

To see total changes since the last commit (combining both), use.

Beginners are frequently confused by "I made changes but shows nothing." The answer is almost always: you staged your changes and then ran without. The working tree matches the index, so no output.

Why "snapshot not diff" matters for identity.

Because each commit is a full snapshot, Git can compute the difference between any two commits on the fly, it just subtracts one snapshot from another. This means:
The diff you see in or is computed at display time, not stored.
A commit does not care whether a file changed or not. If a file is tracked and was unmodified since the last commit, the new commit just re references the same blob (Git deduplicates by content hash). Storage is cheap; the model stays simple.

This is why reverting a commit does not "undo a diff", it creates a new snapshot that happens to look like an older one.

The Workflow (Copy This).

This is the core loop you will use thousands of times. Internalize it here, and every later Git operation will make sense.

That's it. The rest of Git is either shortcuts inside this loop or tools that navigate the history you've built with it.

Setting up a new repository.

creates a directory. Your working tree is now watched. Nothing is staged, nothing is committed.

Output:

Three things to notice: (1) you're on a branch called main, (2) there's no commit history yet, (3) the working tree is empty, no tracked files.

Produce the Artifact.

Work through each commit below. For each one, pause after the step and answer the question in the comment before running. This narration is the artifact, it proves you can predict what's staged vs. unstaged before the commit lands.

Commit 1, First tracked file.

Expected output:

README.md exists in the working tree. It is not in the index. It is not in any commit. Status: untracked.

Expected output:

Now README.md is in the index (staged), but no commit has been made yet. The index says "new file." The working tree still has the same content. Status: staged, not yet committed.

Expected:

After the commit: README.md is in the working tree, in the index, and in the commit. All three areas agree. will say "nothing to commit."

Commit 2, A second file, staged alongside existing.

Expected:

README.md is tracked and unmodified, Git doesn't mention it. config.txt is new, untracked.

Expected:

Expected:

This is a key point: you didn't re stage README.md, but it's in the new commit. The index already had it from the first commit. When you committed, Git recorded everything in the index, including files that didn't change. The snapshot is complete.

Commit 3, Editing an existing file; observing the two level diff.

Expected:

config.txt is in the last commit (and still in the index pointing to the old content), but the working tree version now has a second line. Status: modified but not staged.

You'll see the added line, this is the working tree vs. index diff.

No output. The index and the last commit agree on config.txt. Nothing is staged yet.

No output now, working tree and index agree again.

Now you see the change. Index vs. last commit.

shows a summary of which files changed in each commit and by how many lines. Notice commit 1 shows README.md added, commit 2 shows config.txt added, and commit 3 shows config.txt modified. Each is a distinct snapshot; is computing diffs between adjacent snapshots for display.

Commit 4, Partial staging: one edit goes in, another waits.

This commit demonstrates the index's most powerful feature: selective staging.

Expected:

Both files are modified in the working tree, but neither is staged.

Expected:

Now you have a split state: README.md is staged, config.txt is modified but not staged.

Shows only the config.txt change, working tree vs. index for the unstaged file.

Shows only the README.md change, index vs. last commit for the staged file.

Expected after commit:

config.txt's third line is still in the working tree. The commit you just made does not have it. This is selective history, one of Git's most useful and most misunderstood features.

Commit 5, Cleaning up: stage and commit the leftover.

Still shows config.txt's pending change from the last step.

Now walk through the full output and narrate each commit:

Your narration for each:
Commit 1: Working tree had README.md. You staged it. Snapshot contains one file.
Commit 2: Working tree gained config.txt. You staged it. Snapshot contains both files, README.md was already in the index from before.
Commit 3: You edited config.txt in the working tree. showed the change; showed nothing until you ran. Then it flipped. Snapshot contains both files with updated config.txt.
Commit 4: You edited both files but staged only README.md. config.txt's change sat in the working tree. Snapshot contains updated README.md and the version of config.txt from commit 3.
Commit 5: The leftover config.txt change was staged and committed. Snapshot contains both files at their final state.

That narration is the artifact. If you can produce it without guessing, you understand the three state model.

Pitfalls.

Pitfall 1: "I made changes but shows nothing".

Cause: You ran before running. Now the working tree and the index agree, so working tree diff is empty.

Fix: Run to see what you've staged. If you want to see both at once, run.

Pitfall 2: "I edited a file after staging it, will Git use the new edit?".

No. copies the file content into the index at that moment. If you edit the file again after staging, the working tree diverges from the index again. will show the file listed under both "Changes to be committed" (the staged version) and "Changes not staged for commit" (the newer edit). Only the staged version goes into the commit.

Fix: Run again after the additional edit, then commit.

Pitfall 3: "I committed but my file doesn't show up in ".

Cause: The file was untracked (never ed) or you staged a different file by mistake.

Fix: Before committing, always run to confirm what's staged. Run to see exactly what will be in the commit.

Pitfall 4: "I used and I don't know what happened".

stages all already tracked modified files and commits them in one step, skipping the manual. This is convenient but bypasses the deliberate curation step. You can miss the opportunity to make partial, meaningful commits.

Fix: Until you are comfortable with the three state model, avoid. Use explicitly. When you're ready to use, at least run first so you know what "all tracked modified files" means right now.

Pitfall 5: "I thought committed my files".

does exactly one thing: creates the directory. No files are staged. No commits exist. You have to and yourself.

Pitfall 6: Confusing "untracked" with "unstaged".

Untracked means Git has never seen this file, it's not in the index or any commit. Git will never include it in a commit unless you it at least once.

Unstaged (modified) means the file is tracked (it exists in the last commit and/or the index), but the working tree version differs from the index version.

These look different in output, "Untracked files" vs. "Changes not staged for commit", but beginners often conflate them. The fix is the same in both cases  but the reason is different.

Terms Used.

Working tree (working directory)
The actual directory on your filesystem where you edit files. Git watches it but does not own it.

Index (staging area)
A binary file at that records the content to be included in the next commit. Populated by. Read by.

Commit
An immutable snapshot object stored in. Records: a tree of file paths and content hashes, a pointer to the parent commit, author, committer, timestamps, and a message.

Tracked file
A file that exists in the index and/or in the commit history. Git monitors it for changes.

Untracked file
A file in the working tree that has never been ed. Git sees it but will not include it in commits.

Staged
A file (or a version of a file) that has been added to the index with and will be included in the next commit.

Unstaged
A modification in the working tree that has not yet been reflected in the index. It will not appear in the next commit unless staged.

Runs two comparisons: (1) index vs. last commit (shows staged changes), (2) working tree vs. index (shows unstaged changes). Reports untracked files separately.

Without arguments: working tree vs. index (unstaged changes only).
With /: index vs. last commit (staged changes).
With HEAD: working tree vs. last commit (all pending changes).

Displays the commit history with a per file summary of insertions and deletions for each commit. The diffs are computed at display time from adjacent snapshots.

Creates the directory in the current folder, initializing an empty repository. Does not stage or commit anything.

Copies file content from the working tree into the index. For new files, this also begins tracking them.

Reads the current index, creates a tree object and a commit object, writes them to, and advances the current branch pointer to the new commit.

Snapshot
Git's conceptual model for a commit: a complete picture of all tracked file contents at a point in time, rather than a list of changes from the previous commit.

Blob
The internal Git object type that stores raw file content. Two files with identical content share one blob, regardless of their names. (You will learn more about blobs in rung 4.)

Going Deeper.

Right now: Make your five commit narration reflexive. Before running any Git command in a real project, try to predict what will say. You'll be wrong sometimes, track when and why. Those moments are the learning.

Explore these on your own, display a single commit's snapshot as a diff from its parent. Note that the diff is computed at display time., discard working tree changes, restoring the file to its index state. (Do not confuse with, which unstages.), remove a file from the index without touching the working tree. Useful when you staged something by mistake., a file where you list patterns for files that should never be tracked. Untracked files matching these patterns will not appear in noise.

Bridge to rung 2: You now know how commits are created. The next lesson turns them into a chain, you'll learn what a commit hash is, how the parent pointer links commits into history you can navigate and reason about by range, and why two people can make the same logical change and produce different commit identities. Once you see commits as nodes in a graph rather than entries in a list, commands like, and will each click into place.


Part 6. Commits As A Chain History And Identity.

Commits as a Chain: History, Identity, and Authorship.
History is a linked list, not a log file: every commit points to its parent, forming a chain you can traverse by hash, range, or graph.

Tier: Beginner Lesson handle: Take a real project history and produce an annotated reading that traces parent links by hash, identifies a merge vs. a linear stretch by eye, and explains why two commits with identical content can have different hashes.

Intuition.

Imagine a chain of paper receipts stapled together. The newest receipt is on top. Each receipt has:
the date and time it was written
the name of the person who wrote it
a short description of the transaction
a unique serial number printed at the top
the serial number of the previous receipt stapled beneath it

You can work backward through the whole financial history of a business just by following the serial numbers. If you want "everything from last Tuesday to today," you find Tuesday's receipt and read upward from there. If someone hands you a receipt chain and claims it's authentic, you can verify it: the serial number on each receipt is computed from the content of that receipt plus the serial number it points to. Alter any receipt, and its serial number changes, and every receipt above it would need a new serial number too. The chain self certifies.

Git commits work exactly this way. A commit is a receipt. Its hash is the serial number. Its parent field is the staple connecting it to the previous receipt. The "date and name" fields are author and committer metadata. The chain self certifies through cryptographic hashing.

Once that model is in your head, stops being a flat list of save points and becomes a navigable graph of causally linked snapshots. You can ask: "what changed between these two receipts?" or "who wrote this?" or "show me only the receipts from the last week." The chain answers all of those questions naturally.

What's actually happening.

The anatomy of a commit object.

Under the hood, a Git commit is a small plaintext record stored in. You can print a real one:

Let's walk every field:

tree, a SHA 1 (or SHA 256 in newer repositories) reference to the root tree object that represents the complete snapshot of the project at this commit. Trees point to blobs (files) and other trees (directories). You learned in L01 that a commit is a snapshot, not a diff, this is the pointer to that snapshot. L04 will dissect the object model fully; for now, know that the hash here uniquely identifies the exact state of every tracked file.

parent, the hash of the preceding commit. This is the staple. For the very first commit in a repository, this field is absent (there is no preceding receipt). For a merge commit, there are two parent lines, one for each side of the merge. One parent = ordinary commit. Two parents = merge commit. Three or more parents = octopus merge (rare, advanced). The presence and count of parent fields is how you identify commit topology at a glance.

author, the person who wrote the change. Includes full name, email address, Unix timestamp, and UTC offset. This is the human who sat down and produced the patch.

committer, the person who recorded the commit into the repository. Includes the same four sub fields. Often identical to author; diverges when someone else integrates your work (a maintainer who applies your emailed patch, a bot that rebases and merges your PR, or you yourself after using or ).

Blank line, then message, the commit message. The first line is the subject (conventionally under 72 characters, imperative mood). A blank line separates it from the body, which can be as long as needed. The subject is what appears in and in GitHub PR titles. The body is the interface for future readers who need to understand why the change was made, not just what it does.

How the hash is computed.

The hash of a commit is computed from the full serialized text of the commit object: the tree hash, every parent hash, author line, committer line, and message. This means:
Change the message becomes different hash.
Change the author becomes different hash.
Change the timestamp by one second becomes different hash.
Change nothing becomes same hash, every time, on every machine.

This is why two commits with identical content (identical trees) can have different hashes: if the author, committer, timestamp, parent, or message differs in any way, the hash differs. SHA 1 hashes look like a3f1c9e2d4b17832f3a29d1c5a0b7e9d1f2c3a4b. In everyday usage you only need the first six to eight characters, enough to be unambiguous in most repositories.

The chain.

Each commit's parent field forms a directed acyclic graph (DAG): directed because every edge points from child to parent (newer to older), acyclic because you can never loop back to an ancestor. In the simple case of a linear history with no branches merged in, the graph is a singly linked list:

D's parent is C. C's parent is B. B's parent is A. A has no parent.

When you create a branch and merge it back:

E has two parents: C and D. That is what a merge commit is, a commit with two parent pointers, joining two lines of history back into one. Its tree represents the merged state of the project.

Author vs. committer: when they diverge.

You will see author ≠ committer in several common situations:
Email patches, the Linux kernel workflow: contributors email patches to a mailing list, a maintainer applies them with. The author is the contributor; the committer is the maintainer.
Rebase, replays commits onto a new base. The original author and their timestamp are preserved, but a new commit object is created (new parent, possibly new committer). The committer becomes whoever ran the rebase, and the committer timestamp becomes now. This is why after a rebase the hashes change even though the code is identical.
Amend, creates a new commit object with updated content. The committer timestamp and identity update; the author fields are preserved unless you explicitly change them.
GitHub merge buttons, "squash and merge" produces a new commit authored by the PR author but committed by GitHub's bot identity. "Rebase and merge" preserves authors but uses GitHub as committer.

Understanding this distinction matters when you're auditing history. Author tells you who wrote the code. Committer tells you who put it in the repository. In a CI/CD pipeline that auto merges, both may differ from who approved it, that's what the commit message trailer or is for.

Ranges and the A.B syntax.

Because history is a graph, you can select subsets of it. The most common range operator is:

This means: "all commits reachable from B that are NOT reachable from A." In linear history, that is simply "everything after A up to and including B." Practically: "what did we add since we cut the release tag?"

"Show me every commit that landed after we tagged v1.0."

The symmetric difference A.B (three dots) means "commits reachable from either A or B, but not both", useful when comparing branches that have diverged. compares the trees at two points; walks the path between them. Confusingly, for, and have almost opposite semantics to. When in doubt, use with (two dots) for "what's new on this side," and carefully.

The workflow (copy this).

Follow this procedure in any repository with at least a few commits of history. If you don't have one handy, clone something small (the Git project itself, or any open source repo with a long history, works well).

Step 1, get the one line graph view

collapses each commit to one line: short hash + subject.
draws ASCII art showing parent relationships.
shows ref names (branches, tags, HEAD).
includes all branches, not just the current one.

You will see output like:

Step 2, identify commit types by shape
Lines that start with and have no branches flanking them are ordinary commits in a linear stretch.
Lines with or are merge commits: the on those rows has two parents.
The annotation tells you where you are right now.
marks a named tag.

Step 3, read a commit in full

Pick a hash from the graph output, say:

Or see only the commit metadata without the diff:

shows both Author/AuthorDate and Commit/CommitDate separately, which is how you spot rebase or amend.

Step 4, check parent links explicitly

= short hash, = short parent hashes, = subject. For a merge commit you will see two hashes in the parent column, space separated. For a root commit, the parent column is blank.

Step 5, use a range to isolate work

Find two reference points, say a tag and HEAD:

This lists every commit that came after the v1.0 tag. Count them, read the subjects, understand the scope of change since that release.

Step 6, check author vs. committer

= author name/email. = committer name/email. Scan for rows where they differ, those are the commits that were rebased, amended, or applied by someone else.

Produce the artifact.

Your deliverable is an annotated reading of output. Here is a skeleton; fill in the blanks using your own repository's output.

If your repository is too small to have a merge commit, clone a public repository ( gives fifty recent commits from the Git project itself, which has abundant merges) and run the commands there.

Pitfalls.

Pitfall 1: Treating the short hash as permanent.

Short hashes (the first seven characters) are an abbreviation Git resolves for you. They are not stored anywhere, Git just finds the unique object whose full hash starts with those characters. In a large repository, seven characters may become ambiguous as more objects accumulate. Git will tell you if this happens ("short SHA 1 is ambiguous") and you can use more characters. Never hard code short hashes in scripts or documentation where they need to remain stable, use a tag or a ref instead.

Fix: For anything that needs to be stable, use a tag (v1.0) or the full 40 character hash. Short hashes are for humans reading terminal output, not for machines reading config files.

Pitfall 2: Confusing with.

walks the commit graph. compares two tree snapshots and shows a unified diff. They answer different questions. is often what you want when you're trying to understand what landed in a range: it shows each commit's summary and the files it touched.

Fix: When you want "what commits are in this range," use. When you want "what is the net change between these two points," use. They compose: followed by gives you both.

Pitfall 3: Assuming author == committer in CI environments.

In repositories using GitHub Actions, Dependabot, or merge queues, many commits will have a bot as the committer. Filtering history by committer email to find "all commits by Jane" will miss commits Jane authored but that were landed by the merge bot.

Fix: Filter by author, not committer, when you want to find a person's work. searches the author field.

Pitfall 4: Reading output bottom up.

shows newest commits at the top. The parent links point downward (toward the past). When you see the merge symbol, the merge commit is above it and the two branches diverge going downward. New readers often try to follow the graph upward (toward the future), which is the wrong direction, commits point to parents, not to children.

Fix: Read the graph from top to bottom as "newest to oldest." The arrows in your mental model point from each line toward the line below it.

Pitfall 5: Thinking shows all commits.

shows all commits reachable from all refs (branches, tags, HEAD). Commits that are no longer reachable from any ref, "dangling commits," typically the result of a reset or a deleted branch, will not appear. They still exist in until garbage collected, and you can find them with or. L08 covers this recovery mechanism in depth.

Fix: If you think you lost a commit, is your first tool, not.

Pitfall 6: Writing commit messages as diffs, not decisions.

"Changed foo to bar" describes what the diff already shows. The message should answer: why? What constraint drove this change? What would break if this commit were reverted? A commit message is the only place you can put the context that the diff cannot capture.

Fix: Write the subject in imperative mood ("Add rate limiting to login endpoint") and use the body to explain the motivation, the trade offs considered, and any relevant issue or ticket number. Future readers, including you in six months, will thank you.

Terms used.

Commit, An immutable snapshot of the repository at a moment in time, identified by a cryptographic hash and containing a pointer to a tree, zero or more parent pointers, author metadata, committer metadata, and a message.

Hash / SHA, The cryptographic digest (SHA 1 or SHA 256 depending on repository configuration) computed from the full content of a Git object. For a commit, this covers the tree, parents, author, committer, and message. Identical inputs always produce the same hash; any change in input produces a completely different hash.

Parent pointer, A field in the commit object that holds the hash of the preceding commit. A root commit has no parent. An ordinary commit has one. A merge commit has two or more.

Root commit, The first commit in a repository. It has no parent and is the oldest node in the DAG.

Merge commit, A commit with two or more parent pointers. Created by when histories are not fast forwardable. Its tree represents the merged state of the project; its two parents are the tips of the branches that were joined.

DAG (Directed Acyclic Graph), The mathematical structure formed by commits and their parent pointers. Directed because edges point from child to parent. Acyclic because no commit can be its own ancestor.

Author, The person who originally wrote the change. Stored with name, email, timestamp, and UTC offset in the commit object.

Committer, The person who recorded the commit into the repository. Often the same as the author; diverges on rebase, amend, patch application, or bot mediated merges.

Commit message, The human readable text attached to a commit. The first line (subject) is used in views and PR tooling. The body (separated by a blank line) carries context that the diff cannot convey.

Range (A.B), A commit range syntax meaning "commits reachable from B but not from A." Used with to show commits between two reference points., A compact log format printing one line per commit: the short hash followed by the subject., Adds ASCII art edges showing parent relationships, making branch and merge topology visible in the terminal., Annotates commits with the names of any refs (branches, tags, HEAD) that point to them., Flag for that includes commits reachable from all refs, not just the current branch., Displays the full commit metadata plus the diff introduced by that commit., Shows both Author/AuthorDate and Commit/CommitDate separately, exposing rebase and amend.

Going deeper.

This lesson has given you the mental model of commits as linked nodes and the practical vocabulary to read and interrogate history. There are two natural directions from here.

Branches and HEAD (L03, the next rung): Now that you can see commits as a chain, you're ready to ask: "what is a branch, really?" The answer is surprisingly simple, a branch is just a file containing one commit hash, a pointer to the tip of a chain. HEAD is a pointer to that pointer. Once you see that, the "detached HEAD" warning stops being scary. L03 makes branches feel as cheap and concrete as they are.

The Object Model (L04): If you want to go deeper on how the hash is actually computed, what a tree and blob object look like raw, and why the DAG is content addressed, L04 dissects every object type using. That rung transforms Git from "a tool I use" to "a data structure I understand."

For now, the single most important habit to build from this lesson is the annotated graph reading. Before you open GitHub, before you run any scary command, run and read the chain. Know where you are, know where the merge commits are, know the range you're working in. Every advanced Git operation, rebase, cherry pick, bisect, reset, becomes a precise, predictable action once you can read the graph fluently.


Part 7. Branches And Head Pointers Not Folders.

Branches and HEAD: Pointers, Not Folders.
Branches are labels, not containers: a branch is a forty byte text file pointing at a single commit, switching branches moves a pointer, not a folder.

Tier: Novice Lesson handle: Demonstrate that a branch is a one line file under by creating two branches off one commit, switching between them, and entering then escaping a detached HEAD state, narrating at each step exactly where HEAD, the branch ref, and the working tree point.

Intuition.

Imagine a library with a massive card catalogue. Every book in the library already exists on the shelves, none of them move. A "branch" in this library is just a sticky note you write a shelf number on. You can create a hundred sticky notes that all say "Shelf 42" and it costs you nothing: no books are copied, no shelves are duplicated. When you walk to a new sticky note and follow whatever shelf number it points to, you land in front of a different (or identical) set of books, but the books themselves never moved.

That is exactly what a Git branch is. The commits, the snapshots you created in L01 and L02, sit permanently in the object store. A branch is just a sticky note: a plain text file containing one hash, forty hex characters, pointing at the most recent commit on that line of work.

When you run, Git creates a new sticky note that currently says the same shelf number as the one you already had. Zero new commits are created. Zero files are copied. The only new thing on disk is a sixty byte file.

When you run, Git reads that sticky note, finds the commit it points to, reads the tree that commit describes, and writes those file contents into your working directory. The files appear to "change" because different commits can contain different versions of files, but the mechanism is pointer movement, not folder copying.

HEAD is a second order sticky note: instead of pointing at a shelf number (a commit hash), it usually points at another sticky note (a branch name). HEAD says "I am currently on branch main", and main says "the latest commit is a3f9c2b". This chain, HEAD becomes branch becomes commit, is everything.

When HEAD points directly at a commit hash instead of at a branch name, you are in detached HEAD state. The warning Git prints is alarming, but the situation is harmless as long as you understand it: you are reading a book by going directly to the shelf number rather than through a sticky note. If you write new commits (new books) in this state, no sticky note tracks them, so they become hard to find later. That is the only real danger.

What's Actually Happening.

The branch file on disk.

Git stores branch refs in. Each branch is a plain text file whose name is the branch name and whose content is a single commit hash followed by a newline.

Right after you branch, both files contain the exact same hash, the commit they both point to. There is no duplication of history, no copying of files, no separate working tree. They are two labels on one commit.

When you commit on feature, Git:
Writes a new commit object to the object store.
Opens and writes the new commit's hash into it.
Leaves completely untouched.

That is the entire mechanism of branch advancement. A branch "moves forward" by overwriting a single small file.

HEAD and how it chains.

is also a plain text file. When you are on a branch it contains a symbolic ref:

This is called a symbolic ref, it names another ref rather than naming a commit directly. When Git needs to resolve HEAD to a commit hash, it reads HEAD, sees it is a symbolic ref, then reads the file it points to. Two hops, one hash.

When you enter detached HEAD state, by checking out a commit hash directly, or a tag, or by using, Git writes the actual commit hash into HEAD instead:

No prefix. HEAD is no longer chained to any branch. If you make new commits here, Git still advances HEAD, but it updates directly (writing the new commit hash), not any branch file. When you switch away, that commit hash in gets overwritten and those commits become reachable only if you remember their hash or find them via the reflog (covered in L08).

HEAD is always in exactly one of two states, the danger is only in the transition that abandons unlabeled commits.

Switching and the working tree.

When you run (or the older ), Git does three things:
Resolves the target commit, reads, gets the commit hash, reads the commit object, gets the root tree hash.
Computes the diff between your current tree and the target tree, Git does not blindly overwrite everything. It calculates which files differ between the commit you are leaving and the commit you are arriving at.
Applies the diff to the working tree and index, files that differ are updated; files that are the same are left untouched on disk (not re written, not copied).

This is why switching between branches that share history is fast: only the files that actually changed between the two tip commits need to be touched.

Git will refuse to switch if you have uncommitted changes that would be overwritten by the switch. It will allow the switch if your changes do not conflict with anything the target branch touches, your edits survive the switch intact.

Branch creation is idempotent in cost.

Creating a branch costs:
Writing one small file under.
Updating the packed refs file eventually (Git compacts loose refs into for efficiency).

It does not matter if your repository has ten commits or ten million. The branch file is always the same tiny size. This is why "branch early, branch often" is sound advice in Git: the cost is genuinely negligible, unlike in some older version control systems where branching triggered copies of entire directory trees.

Tags versus branches.

A tag is also a ref file, stored under. The key difference: tags do not move. Once you create a tag pointing at a commit, it stays there forever (unless you explicitly delete and recreate it). A branch moves forward every time you commit on it. This is why tags mark releases, they are permanent labels, and branches track lines of active development, they are movable labels.

The Workflow (Copy This).

Work through this in a fresh repository. Every step shows you exactly where the pointers are before you run any high level command.

Step 0: Set up a repo with two commits.

You now have two commits. main (or master depending on your Git config) points at the second. HEAD points at main.

Step 1: Inspect the pointer files directly.

Confirm that the hash in matches the top line of. They are the same thing.

Step 2: Create two branches off the same commit.

Now inspect:

All three files contain the identical hash. Three labels, one commit. Nothing was copied.

HEAD still says, creating a branch does not switch to it.

Step 3: Switch to feature a and make a commit.

Make a change:

Now inspect all three refs:

advanced. The other two did not move. You just witnessed the entire branching mechanism.

Step 4: Switch back to main and verify the working tree.

The line "feature a work" is gone from file.txt, not deleted, just not present in the commit that main points to. Switch back to see it:

The file content follows the commit the branch points to. Git rewrote only the parts of the working tree that differed.

Step 5: Enter detached HEAD state.

Go back to main, then detach HEAD by checking out a specific commit hash:

Git prints a warning:

Inspect:

You are now reading the first commit directly. No branch points here (to HEAD's current position).

Step 6: Make a commit in detached HEAD and see the danger.

This commit exists. It is in the object store. But no branch label points to it. Run:

Now switch away:

Git warns you: "Warning: you are leaving N commits behind, not connected to any of your branches."

If you do not save that hash, finding this commit later requires the reflog (L08).

Step 7: Escape detached HEAD properly.

Two clean exits from detached HEAD:

Option A, Create a new branch to capture the work:

Option B, Abandon the detached work and return to a branch:

Option C, Go back in history read only, then return:

Step 8: Delete a branch cleanly.

Git refuses to delete a branch that has commits not merged into HEAD. Use to force delete (careful: unmerged work is orphaned). Here was never advanced, so succeeds. The ref file is removed from. The commits it pointed to still exist in the object store; they just have one fewer label pointing to them.

Produce the Artifact.

After working through the steps above, fill in this table from memory, without looking at your terminal. Then verify with and.

If you can fill this table correctly, you have internalized the pointer model. Every Git command you run for the rest of your career will map onto one of these rows.

Pitfalls.

Pitfall 1: Treating branches as copies of the codebase.

Symptom: You hesitate to create branches because it "feels heavy", or you delete old branches because you are worried about "wasted space".

Fix: Remind yourself that a branch is one text file. A repository with two hundred branches has two hundred tiny files in. The objects (blobs, trees, commits) are shared across all branches that point to common history. Run in a large project and see for yourself, it is kilobytes, not megabytes.

Pitfall 2: Committing in detached HEAD and then switching away.

Symptom: You checkout an old commit to test something, make a fix, commit it, then switch back to main. Later you realize the fix is gone. Panic.

Fix: Before switching away from detached HEAD, always decide: "Do I want to keep this?" If yes, run immediately while HEAD still points there, then switch. If no, switch away freely. And if you forgot, the reflog records every position HEAD has been in; see L08 for recovery.

Pitfall 3: Confusing (creates, does not switch) with (creates and switches).

Symptom: You run, then start coding, then realize HEAD is still on main and all your commits went to main instead of feature.

Fix: Use to create and switch in one step. If you already committed to the wrong branch by accident, the recovery in L08 covers moving commits between branches.

Pitfall 4: Expecting to delete a branch with unmerged work.

Symptom: You finish experimenting, want to clean up, and refuses. You force it with and lose the work.

Fix: Read Git's refusal message, it tells you exactly which commits are not reachable from HEAD. Either merge the branch first, or explicitly decide to abandon the work and use with intent. The commits linger in the object store until garbage collection, and the reflog can recover them for a while, but do not rely on that.

Pitfall 5: Mistaking the current branch for the only branch affected by a commit.

Symptom: You commit on main, then switch to feature and are surprised to see the commit is not there.

Fix: This is correct behavior, not a bug. Commits go to whichever branch HEAD currently points to. If you wanted the commit on feature, you should have switched first. Alternatively, can copy a commit to another branch after the fact.

Pitfall 6: Deleting a remote tracking branch when you meant to delete a local branch.

Symptom: fails or does unexpected things.

Fix: Remote tracking branches  live under and are managed by /. To delete a remote branch, use. To delete the local tracking copy, use or let clean it up. The local branch feature and the remote tracking branch are separate pointers.

Terms Used.

Branch
A movable pointer to a commit. Implemented as a plain text file under containing a single commit hash. Advances automatically when you commit while that branch is checked out.

HEAD
A pointer to your current position. Usually a symbolic ref  that chains through a branch to a commit. When HEAD contains a raw commit hash instead of a branch name, you are in detached HEAD state.

Symbolic ref
A ref whose value is the name of another ref (e.g., ) rather than a direct object hash. HEAD is the canonical example.

Detached HEAD state
The state in which contains a raw commit hash instead of a branch name. New commits advance HEAD directly without advancing any branch. Commits made here become unreachable from named branches when you switch away.

Ref
Short for "reference". Any named pointer to a Git object, stored as a file under or listed in. Branches, tags, and remote tracking branches are all refs.

The modern command (introduced in Git 2.23) for changing branches or moving HEAD. Preferred over for branch operations because it is explicit about its purpose. creates and switches in one step. enters detached HEAD intentionally.

The command for listing, creating, and deleting branch refs. creates a branch without switching to it. deletes a fully merged branch. force deletes regardless of merge status.

A single file  that Git uses to store many refs compactly instead of keeping each as its own file. Functionally identical to individual files under; Git reads both and merges them transparently.

Remote tracking branch
A local read only copy of a branch on a remote, stored under. Updated by. Not the same thing as a local branch of the same name.

Fast forward
A special case of branch advancement where the target commit is a direct ancestor of the current tip. Because no divergence exists, the branch pointer simply slides forward along the existing chain. No merge commit is needed. Relevant in L06.

Going Deeper.

Now that you can see a branch as a pointer file and HEAD as a pointer to a pointer, the next natural question is: what exactly lives at the other end of that pointer? A commit hash points at a commit object, which points at a tree object, which points at blob objects, a content addressed graph of immutable structures that Git calls its object model.

Study next: L04, The Object Model: Blobs, Trees, Commits, and the DAG. That rung takes you inside the object store with so you can read the raw commit, tree, and blob objects that branches point at. Once you have done that, every Git command, merge, rebase, reset, cherry pick, becomes a describable manipulation of a concrete data structure rather than magic. The pointer model from this lesson and the object model from L04 together constitute the complete mental model that underlies everything else in the curriculum.

Before moving on, one optional detour worth taking: run in your demo repo after completing the workflow above. The and annotations are Git rendering exactly the pointer relationships you inspected manually, HEAD chaining to, main sitting at a different commit. That display will never be mysterious again.


Part 8. The Object Model Blobs Trees Commits.

The Object Model: Blobs, Trees, Commits, and the DAG.
Git is a database: every snapshot is a graph of immutable, content addressed objects you can inspect with two commands.

Tier: Intermediate Lesson handle: Hand walk a single commit with: from the commit object to its tree, into subtrees, down to a blob, drawing the resulting blob/tree/commit graph on paper and explaining why content addressing makes the hash both the name and the integrity check.

Intuition.

Imagine a library where every book has no title on the spine. Instead, the library computes a fingerprint of the entire text and uses that fingerprint as the call number. Two books with identical content get the same call number and are stored once. A catalog card (the "commit") does not contain the books, it points to a shelf map (the "tree"), which in turn points to individual books (the "blobs"). The catalog card also lists a parent card number, so you can follow the chain backward through every edition of the collection.

That is Git's object store in one image. The directory is that library. The fingerprint algorithm is SHA 1 (with SHA 256 support arriving in modern versions, verify current docs for your Git release). Every object has a type, a size, a null byte, and its raw content hashed together to produce the 40 character hex name you see everywhere.

This is not metaphor. It is the literal implementation. Once you accept it, a dozen confusing Git behaviors become obvious:
Why does feel instant even on large repos? It compares hashes, not bytes.
Why do two branches that share history not duplicate files? Identical trees point to the same blobs.
Why is a commit immutable? Changing anything changes the hash, which changes every descendant hash, the chain breaks.
Why can Git detect corruption? Any bit flip produces a different hash; re checking is trivial.

This rung is about cracking open and reading the raw objects yourself, so the above stops being belief and becomes direct observation.

What's actually happening.

The four object types.

Git has exactly four kinds of objects. Everything the version control system does is composed from these four.

Blob

A blob stores the raw content of a single file, nothing else. No filename, no permissions, no metadata. Just bytes. The header Git prepends before hashing is:

Because the filename is not stored in the blob, two files in different directories with identical content produce the same blob hash and share one stored object. This is automatic, free deduplication.

Tree

A tree is a directory listing. It contains zero or more entries, each of which records:
a mode (file permissions in octal: for a regular file, for executable, for a subdirectory, for a symlink)
an object type (blob or tree)
a 40 character SHA hash
a filename (just the basename, no path)

A tree entry pointing to another tree represents a subdirectory. This nesting can be arbitrarily deep. The entire working directory at any commit is captured by one root tree and its descendants.

Commit

A commit object records:
the hash of the root tree it points to (exactly one)
zero or more parent commit hashes (zero for the first commit, one for a normal commit, two or more for a merge commit)
author name, email, and timestamp
committer name, email, and timestamp (differs from author after a rebase or cherry pick)
the commit message

Nothing else. The commit does not store a diff. It does not store individual files. It points to one snapshot (the root tree) and one or more previous snapshots (parent commits). The diff you see in is computed on the fly by comparing the commit's tree to its parent's tree.

Tag

An annotated tag is a fourth object type: it records a target hash (usually a commit), the tagger identity and timestamp, and a tag message. Lightweight tags are not objects at all, they are just refs (plain files containing a hash), covered in the next rung. For this lesson, tags are a footnote; blobs, trees, and commits are the core.

Content addressed storage.

Every object is stored under using its hash as the path. The first two hex characters become a subdirectory; the remaining 38 become the filename:

Git computes the hash before storing, so it always knows whether the object already exists. Writing the same content twice is a no op. This property, content determines identity, is what makes the entire system trustworthy and efficient simultaneously.

The directed acyclic graph (DAG).

"DAG" stands for directed acyclic graph. "Directed" means every edge has a direction: commits point to their parents, not the other way. "Acyclic" means there are no cycles: you can never follow parent pointers and arrive back at the same commit. This is guaranteed by content addressing, a commit's hash depends on its parent's hash, so a cycle would require a commit to hash to itself, which is impossible.

The DAG is the history of your repository. Branches (covered in rung 3) are simply named pointers to one node in this graph. When you add a commit, you add one new node and advance the pointer; the old nodes are untouched.

Every node (commit) points to exactly one root tree, and from that root tree the entire snapshot is reachable through nested trees and blobs. The graph of objects for a single commit looks like this:

When you make a second commit that only edits, Git creates a new blob for the changed file, a new tree for (pointing to the new blob and the unchanged utils.py blob), a new root tree (pointing to the new tree and the unchanged README.md and main.py blobs), and finally a new commit pointing to that new root tree. Everything unchanged is reused by hash. The second commit might create four new objects out of what looks like five files.

The plumbing commands.

Git's CLI has two layers. Porcelain commands (, ) are the polished interface for humans. Plumbing commands are the low level primitives the porcelain is built from. For object inspection, the essential plumbing commands are:

You will use and almost exclusively in this lesson. They are stable, documented plumbing, safe to use in scripts and safe to rely on.

The workflow (copy this).

Do this in any Git repository with at least one commit. A fresh with two or three files committed is ideal because the object graph will be small enough to hold in your head.

Step 1, find your starting commit hash

You will see something like:

The seven character prefix is a short hash. Git accepts any unambiguous prefix; four or more characters usually suffice in small repos.

Step 2, inspect the commit object

Output:

Write down the tree hash. If this is the very first commit, there is no parent line.

Step 3, inspect the root tree

Output (example):

You can see three entries: two blobs (files) and one subtree (directory). Write down all three hashes.

Step 4, descend into the subtree

Output:

Step 5, read a blob

This prints the raw file content, the actual bytes of. No metadata, no path, just the content.

Step 6, verify the type of anything

Step 7, list all blobs in a tree recursively

Output:

Notice that on a commit hash automatically resolves to its tree and recurses. This is a convenience; under the hood it is the same traversal you did manually above.

Step 8, resolve a branch name to a hash

These should produce the same 40 character hash if you are on main. This confirms that a branch name is just a pointer. More on that in rung 5.

Step 9, confirm deduplication

Create two files with identical content and commit both:

Now find both blob hashes:

Look at the hashes for a.txt and b.txt. They are identical. Git stored one blob, not two.

Produce the artifact.

Draw this on paper or in a text diagram. Use your actual hashes, abbreviated to 7 characters for readability.

Template:

Under each leaf blob, add a one line note about what the file contains (first line of content, or just "config file", "entry point", etc.).

Then answer these three questions in writing, using your actual objects:
If you change one line in and commit, which objects are new and which are reused? List each object type and whether it is new or reused.
What would happen to the commit hash if someone altered the author field after the fact? Why?
What does it mean that two branches can point to the same commit hash?

These are not rhetorical. Write the answers. The act of writing forces the model to become solid.

Pitfalls.

Pitfall: confusing the tree entry name with the blob

The filename lives in the tree entry, not in the blob. If you rename a file without changing its content, the blob hash is unchanged. A new tree object is created (because the tree's content changed, different filename), and a new commit is created (because its tree hash changed). The blob is reused. Many people find this surprising the first time.

Fix: whenever you think "file", split it into two questions, "what are the contents?" (blob) and "where does it live?" (tree entry). These are tracked separately.

Pitfall: using short hashes in scripts

Short hashes (7 characters) are convenient interactively but can become ambiguous as a repository grows. In scripts or CI, always use the full 40 character hash from.

Fix: always gives you the full hash. Use that.

Pitfall: assuming displays stored diffs

looks like it is printing a stored diff. It is not. It computes the diff on the fly by walking the tree of the commit and the tree of its parent, comparing blobs at each path. There is no patch stored anywhere in.

Fix: internalize "commits store snapshots; diffs are derived." When you need to inspect the actual stored object, use, not show.

Pitfall: trying to edit an object

Objects are immutable by design. You cannot reach into and change a blob. (Technically you can overwrite the file, but this corrupts the repository, the hash will no longer match the content, and will report an error.)

Fix: to change committed content, make a new commit. Every "rewrite history" operation (rebase, amend, filter branch) creates new objects and updates refs to point to them. The old objects still exist until garbage collection runs.

Pitfall: getting lost in partial hashes

will fail if abc123 is ambiguous (more than one object begins with those characters). It will also fail if you mistype a character.

Fix: copy hashes from command output rather than typing them. Use tab completion if your shell supports it (git tab completes object hashes in bash and zsh with the git completion scripts). When in doubt, pass more characters.

Pitfall: forgetting that needs a tree ish, not a file path

works (it scopes the listing to the subtree). does not give you the blob for a single file directly, use for that.

Fix: to get the hash of a specific file at a specific commit, use the colon syntax. This resolves to the blob hash directly.

Terms used.

Blob
A Git object storing the raw byte content of a single file. Contains no filename, permissions, or metadata. Two files with identical content produce one blob.

Tree
A Git object representing a directory. Contains a list of entries, each pairing a mode, object type, hash, and single component filename. Entries point to blobs (files) or other trees (subdirectories).

Commit
A Git object recording a snapshot: the hash of a root tree, zero or more parent commit hashes, author/committer identity and timestamps, and a message. Never stores diffs; always stores a pointer to a complete snapshot.

Annotated tag
A Git object wrapping another object (typically a commit) with a tagger identity, timestamp, and message. Distinguished from lightweight tags, which are refs, not objects.

Content addressed storage
A storage scheme in which the identifier of an item is derived from its content (via hashing). Any change to content produces a different identifier. Git uses this for all four object types.

SHA 1 / SHA 256
The hash functions Git uses to produce object identifiers. SHA 1 produces a 40 character hex string; SHA 256 produces a 64 character hex string. Git is migrating toward SHA 256 for new repositories, check current documentation for support status in your version.

DAG (directed acyclic graph)
A graph where edges have direction and no cycles exist. Git's commit history forms a DAG: commits point to parents (directed), and a commit cannot be its own ancestor (acyclic). Content addressing enforces acyclicity automatically.

Plumbing
Git's low level, stable command set designed for scripting and building higher level tools. Examples. Contrasted with porcelain (user facing) commands like commit, log, status.

Porcelain
Git's high level, human facing command set. Output format may change between Git versions; not designed for parsing in scripts. Examples.

Plumbing command that pretty prints the content of any Git object given its hash. The flag selects human readable output rather than raw bytes. prints only the type.

Plumbing command that lists the entries of a tree object. With, recurses into subtrees. With, prints only filenames. Accepts any tree ish (tree hash, commit hash, branch name, tag).

Plumbing command that resolves any ref, symbolic ref, short hash, or revision expression to a full 40 character object hash.

Mode
The octal permission bits stored in a tree entry. = regular file, = executable file, = directory (tree), = symbolic link. Git does not store full Unix permissions; mode is a simplified subset.

Deduplication
The automatic property of content addressed storage where identical content is stored once regardless of how many files or commits reference it. No explicit deduplication step is needed.

A plumbing command that verifies the integrity of all objects in the repository by recomputing hashes and checking that all referenced objects exist. The go to tool for diagnosing repository corruption.

Going deeper.

Experiment:

This prints the hash Git would assign if you stored "hello world" as a blob, without actually storing it. Add to store it. This confirms that hashing happens outside any repository context; the algorithm is deterministic and public.

Experiment: find the stored file on disk

No difference. The object store and the working directory agree exactly (assuming a clean working tree).

Experiment:

After creating some commits and then resetting, run. Objects that exist in the store but are not reachable from any ref appear in. This previews rung 8, how the reflog and dangling objects make recovery possible.

Read: pack files

So far you have seen loose objects, one file per object in. Git also compresses many objects together into pack files  for network transfer and storage efficiency. Pack files do store delta compressed representations, which is where diff like storage finally appears, but only as an optimization, never as the model. The logical content of every object is still the full blob/tree/commit; the pack is an implementation detail. Running triggers repacking. shows you what is inside.

Read: the index as a flat tree

The index (staging area from rung 1) is essentially a flattened, sorted list of (path, blob hash, stat data) tuples, a proto tree ready to be written as a tree object when you commit. shows the raw index. This is the bridge from the object model to everyday workflow, and it is the main topic of rung 5.

Bridge to rung 5

You now know what objects are and how they connect. Rung 5 answers: how does Git know which commit is current, how does it track branches as the graph grows, and what exactly is the index as a file on disk? The answer is refs, plain text files in, and the index internals. With objects and refs together, you have the complete static picture of a repository before any merging or rebasing enters the story.

Build the diagram for one real commit in your current project. If you cannot explain every arrow, re read the relevant section. The diagram is not decoration, it is the mental model.


Part 9. Refs The Index And Plumbing Vs Porcelain.

Refs, the Index Internals, and Plumbing vs. Porcelain.
The filing cabinet behind the magic: Git's "pointers" are plain text files, the index is a real binary on disk, and every porcelain command is just orchestrated plumbing.

Tier: Intermediate Lesson handle: Map a repo's entire ref namespace by reading the refs directory and packed refs, then explain the role of each special ref, and show with or how porcelain commands are plumbing underneath.

Intuition.

Imagine a library. The books themselves are the Git objects you studied in L04, blobs, trees, commits, all immutable and content addressed, sitting in. But a library without a card catalog is just a pile of books. You'd have to know the exact Dewey number of every book you wanted before you walked in.

Refs are the card catalog. Each ref is a tiny slip of paper that says "the thing you want is at shelf SHA 1 a1b2c3." That's it. The entire ref system, branches, tags, HEAD, remote tracking refs, is just a collection of these tiny labeled pointers. Almost all of them are stored as plain text files you can read with Notepad. None of them store content. They only point to objects that do.

The index is a different kind of filing cabinet: the staging area you already use every day, but stored as a real binary file at. It is not a folder of files. It is a sorted table that Git reads in microseconds to answer the question "what is currently staged?" Understanding it as a concrete data structure, rather than a fuzzy concept of "files you've staged", makes, and predictable rather than magical.

Plumbing vs. porcelain is the last piece of this rung. Every everyday command you know, is porcelain: high level, human friendly, and built on top of lower level plumbing commands like, and. The porcelain does many things at once and hides the steps. The plumbing does exactly one thing and shows you the mechanism. This rung teaches you to drop a level when porcelain is hiding something you need to see.

What's Actually Happening.

Refs as Files.

Open any Git repo and look inside. You'll see a directory tree like this:

Every file in is a local branch. Its content is exactly one line: a 40 character SHA 1 (or 64 character SHA 256 if you're using a newer repo format). For example:

That's the whole branch. No metadata. No list of files. Just the SHA of the commit that branch currently points to. When you run on main, Git writes a new SHA into this file. That's the entire mechanism of "advancing a branch."

Tags live in. Remote tracking refs live in.

packed refs: The Compressed Card Catalog.

For repos with thousands of branches and tags, having one file per ref becomes expensive, the filesystem has to open thousands of tiny files. Git solves this with, a single file at that stores many refs line by line:

Lines starting with are "peeled" refs, for an annotated tag, the line gives the SHA of the commit the tag ultimately points to (unwrapping the tag object). When Git looks up a ref, it checks the loose file in first; if not found, it falls back to. Running compresses all loose refs into this file.

Special Refs.

Beyond the tree, several special ref files live directly in:

HEAD, The most important ref. It is almost always a symbolic ref: instead of storing a SHA, it stores the name of another ref.

This is how Git knows what branch you're on. When you check out a branch, Git rewrites HEAD to point at that branch's ref path. When you make a commit, Git follows HEAD becomes branch ref becomes updates the branch ref to the new commit SHA.

When HEAD contains a raw SHA instead of, you are in detached HEAD state (covered in L03). The SHA is a commit Git found, but there's no branch name tracking it.

ORIG HEAD, Written by operations that move HEAD dramatically. It records where HEAD was before the operation. This is your first undo anchor. If a merge went wrong and you want to get back to exactly where you were:

ORIG HEAD is just a file containing a SHA. When Git writes it before a merge, it's saying "if you don't like what I'm about to do, this is where you were."

MERGE HEAD, Written when a merge is in progress but has conflicts. It holds the SHA of the commit being merged in (the "theirs" side). Git uses it to know what to finalize when you run after resolving conflicts.

FETCH HEAD, Written by. It records the SHA(s) that were just fetched from the remote. is literally followed by. You can inspect it to see what the remote had before you decide to merge:

CHERRY PICK HEAD, REVERT HEAD, BISECT HEAD, Written by their respective in progress operations. The pattern is consistent: Git writes the "other" commit SHA to a HEAD file whenever an operation might need to be completed or aborted in a later invocation.

Remote Tracking Refs.

When you run, Git updates refs under. These are remote tracking refs, local copies of where the remote's branches were the last time you talked to it. They are read only from your side; you cannot commit directly to. They get updated only by (or, which fetches first).

This is what reads when it reports "Your branch is 2 commits ahead of 'origin/main'." It compares HEAD's commit ancestry against this SHA.

is a symbolic ref that usually points to (or whatever the remote's default branch is). It gets set by or when you clone.

Lightweight vs. Annotated Tags.

Both live in, but they point to different things:

Lightweight tag: A ref that points directly to a commit SHA. Nothing else is stored.

Annotated tag: A ref that points to a tag object (one of the four object types from L04). The tag object stores: the target SHA, the tag name, the tagger's name and email, a timestamp, and a message. It can be GPG signed. The tag object then points to the commit.

The lines in "peel" annotated tags, they record the final commit SHA so Git doesn't have to dereference the tag object every time it needs to know what commit a tag points to.

Use annotated tags for releases: they carry metadata and can be signed. Use lightweight tags for private bookmarks.

The Index as a Binary File.

is a binary file, not a folder. Its format (documented in the Git source) is roughly:
A 12 byte header with magic bytes, version number, and entry count
A sorted list of cache entries, one per staged file. Each entry records:
ctime and mtime of the file (used to detect changes without hashing)
device and inode numbers
file mode (permissions)
the SHA 1 of the blob object the file's content is stored as
flags (including whether the path is a merge conflict)
the file path itself
Extensions (optional sections for the directory cache, resolve undo data, etc.)
A trailing SHA 1 checksum of the entire file

Conceptually, one cache entry looks like this:

You can read a human friendly dump of the index with:

Output looks like:

The columns are: mode, path. The stage number is normally. During a merge conflict it becomes (base), (ours), and (theirs), three simultaneous entries for the same path. That is literally how Git tracks a conflict in the index.

When you run:
Git hashes the file's content, creates a blob object in
Git writes a new cache entry into with that blob's SHA

When you run:
Git calls internally: reads the index, builds tree objects for each directory, returns the root tree SHA
Git calls: creates a commit object pointing to that tree and the current HEAD commit
Git updates the current branch ref to the new commit SHA
Git updates HEAD (which already points to the branch, so HEAD is implicitly updated)

The index is the bridge between your working directory and the object database. Nothing in the working directory is "staged" until it is in the index. Nothing in the index is "committed" until a commit object is created from it.

Plumbing vs. Porcelain.

Linus Torvalds designed Git's command set in two tiers, and the names have stuck:

Plumbing commands are low level, stable, scriptable, and each does one thing. Their output is designed to be parsed by programs, not read by humans. Examples, hash content and optionally store a blob, read an object's type, size, or content, list the index or working tree, directly manipulate index entries, create a tree object from the index, create a commit object from a tree, safely update a ref file, resolve any ref or expression to a SHA, iterate over refs with formatting

Porcelain commands are high level, user friendly, and each does many things. Their output is designed for human reading and changes between Git versions. Examples,

The relationship matters in two situations:
Scripting: if you are writing a shell script that processes Git output, use plumbing. Porcelain output formatting can change between Git versions; plumbing output is stable by design., not.
Debugging: when porcelain output is ambiguous or surprising, drop to plumbing to see exactly what is happening. Confused about what's in the index?. Confused about what a ref resolves to?. Confused about what an object contains?.

The Workflow (Copy This).

This procedure walks you through reading your repo's ref namespace from first principles, inspecting the index as a data structure, and tracing a down to its plumbing steps.

Prerequisites: a Git repo with at least two commits and one remote configured. Any repo works; a personal project is fine.

Step 1, Map the ref namespace.

Expected output from looks like:

Note how tags show tag type (annotated) or commit type (lightweight). Annotated tags have an extra level of indirection.

Step 2, Inspect the special refs.

Do a fetch to populate FETCH HEAD, then look at it:

Step 3, Read the index.

Modify a file without staging it, then stage it, and watch the index change:

Step 4, Trace a commit through plumbing.

Do this on a scratch branch so you're not disturbing real work:

You just did exactly what does, step by step. The porcelain is orchestrating these plumbing calls (plus checking locks, running hooks, and formatting messages).

Step 5, Inspect ORIG HEAD creation.

If the merge brought in no new commits (already up to date), ORIG HEAD still gets written. Check it, then clean up the demo branch:

Produce the Artifact.

For this lesson the artifact is a ref map of your own repo. Create a file called (in any notes location) and fill it in using the commands above. The template:

Filling this in for your own repo makes the abstraction concrete. You should end up with a document that, if someone read it, would tell them exactly where every named pointer in your repo lives and what it points to.

Pitfalls.

Pitfall 1: Editing ref files directly instead of using.

You can, and it will work, mostly. But uses a file lock  to prevent concurrent writes from corrupting the ref. It also handles the loose vs packed refs lookup correctly. Direct writes bypass both. Use in scripts; save direct edits for emergencies and learning.

Fix, or for moving HEAD itself: (porcelain) or (plumbing).

Pitfall 2: Confusing ORIG HEAD with a permanent undo.

ORIG HEAD is one file. Every operation that writes it overwrites the previous value. If you do a merge, look at ORIG HEAD, then do a rebase, ORIG HEAD now holds the pre rebase position, not the pre merge position. The rescue is still valid, but only for the most recent operation that wrote it.

Fix: Before any risky operation, record your current SHA explicitly. The reflog (L08) is a more comprehensive rescue net, but ORIG HEAD is the quick one.

Pitfall 3: Assuming shows you the index directly.

runs comparisons in two passes: working directory against index (to report unstaged changes), and index against HEAD commit (to report staged changes). Its output is synthesized from both comparisons. When something looks wrong in, go to the source: for the index, for index vs. HEAD.

Fix: is the raw truth about the index. is a derived summary. Prefer the raw truth for debugging.

Pitfall 4: Treating lightweight and annotated tags as interchangeable.

Both look the same in output. But annotated tags have a separate object with their own timestamp, which is why and release tooling prefer them. A lightweight tag has no tagger metadata, it just points at the commit. If you delete the branch a commit was on, a lightweight tag is the only thing keeping that commit reachable. An annotated tag does the same job, but also carries signing support.

Fix: For anything you share (releases, version markers), use. Lightweight tags are fine for private bookmarks you're not sharing or signing.

Pitfall 5: Parsing porcelain output in scripts., and output changes between Git versions. Scripts that parse them break silently on machines with a different Git version.

Fix: Use plumbing for anything a script will parse. For branch names. For SHAs. For listing refs. The plumbing interface is deliberately stable.

Pitfall 6: Forgetting that doesn't merge.

After, remote tracking refs are updated but your local branches are untouched. Developers sometimes run expecting their local main to advance, then are confused when it hasn't. The confusion comes from not distinguishing (your local branch) from (the remote tracking snapshot).

Fix: shows you what fetch downloaded but you haven't merged yet. (or ) integrates it.

Terms Used.

ref (reference), A named pointer to a Git object, stored as a plain text file containing a SHA or a symbolic path. Every branch and tag is a ref.

symbolic ref, A ref whose content is the path to another ref (e.g., ). HEAD is almost always a symbolic ref. Contrast with a direct ref, which stores a raw SHA.

packed refs, A single file  that stores many refs as lines, replacing the equivalent loose files under. Used to reduce filesystem overhead in large repos.

peeled ref, A line in that records the commit SHA an annotated tag ultimately points to after unwrapping the tag object.

HEAD, The special ref that identifies your current position: what branch you're on (if symbolic) or what commit you're at (if detached).

ORIG HEAD, A special ref written by merge, rebase, and hard reset to record the pre operation HEAD position. Your first line undo anchor.

MERGE HEAD, Written during an in progress merge. Holds the SHA of the commit being merged in.

FETCH HEAD, Written by. Records what was just downloaded from the remote.

remote tracking ref, A local read only ref under that mirrors the remote's branch state as of the last fetch.

lightweight tag, A ref in that points directly to a commit (or any other object). No separate tag object; no metadata beyond the name.

annotated tag, A ref in that points to a tag object. The tag object carries the tagger identity, timestamp, message, and optional GPG signature.

index, The staging area, stored as a binary file at. A sorted list of cache entries, each mapping a path to a blob SHA. The bridge between the working directory and the object database.

cache entry, One record in the index: a file path paired with its mode, blob SHA, timestamps, and stage number.

stage number, A field in each index entry: for normal, for the base/ours/theirs versions of a conflicted file.

plumbing, Low level Git commands designed for scripting and composability. Stable output, one operation per command. Examples.

porcelain, High level Git commands designed for human use. May do many operations at once. Output format can change. Examples: commit, status, merge, log., A plumbing command that iterates over every ref in the repo with a configurable output format. The correct way to list refs in scripts., A plumbing command that dumps the raw index contents in human readable form., A plumbing command for directly manipulating index entries., A plumbing command that creates tree objects from the current index and returns the root tree SHA., A plumbing command that creates a commit object from a tree SHA, parent SHA(s), and message., A plumbing command for safely updating a ref file, using a lock file to prevent races., A plumbing command that resolves any ref name, expression, or special syntax to a SHA.

Going Deeper.

From here, study the Git source documentation on the index format, it is published in in the Git repository. Reading the actual binary layout makes the cache entry concept concrete and explains extensions like the sparse checkout table and the resolve undo data that gets written during conflicts.

For refs, explore the full refspec syntax used in and configuration: is a miniature pattern language that maps namespaces between repos.

For plumbing, the canonical resource is the Pro Git book's chapter "Git Internals, Plumbing and Porcelain." Trace a full by reading what and do, it decomposes an operation most people find opaque into a legible sequence of object transfer and ref updates.

Bridge to L06, Merging: now that you know refs, the index's stage numbers, and MERGE HEAD, a merge conflict is no longer mysterious. A conflict is exactly the moment when the index holds three simultaneous versions of a path (stages 1, 2, 3), MERGE HEAD records what's being merged in, and Git is waiting for you to collapse those three versions into one stage 0 entry before it can call and create the merge commit. The next rung makes that ours/base/theirs decision systematic.


Part 10. Merging Three Way And Resolving Conflicts.

Merging: Three Way Merges and Conflict Resolution.
The DAG earns its keep: a merge commit is the one node with two parents, and conflicts are just the points where three versions disagree.

Tier: Advanced Lesson handle: Engineer a real three way conflict, then resolve it by explaining each conflict hunk in terms of merge base / ours / theirs, and separately produce both a fast forward merge and a true two parent merge commit, articulating why each occurred.

Intuition.

Imagine you and a colleague are both editing the same Google Doc, except the document was frozen at some earlier point, you each got your own copy, and now someone has to combine your edits back into one authoritative version.

That frozen earlier point is the merge base: the last commit that both of you share in common. Your edits since then are ours. Your colleague's edits since then are theirs. The merge base is the baseline both sets of edits diverged from.

Most of your changes will not overlap. You edited the introduction; she edited the conclusion. Git can combine those automatically: if only one side changed a region relative to the base, that side's change wins. No conflict, no drama.

A conflict arises exactly when both sides changed the same region relative to the base. Git does not know which change to keep, not because it is stupid, but because both changes are equally valid edits to the same starting point. Resolving a conflict is your job: you must decide what the correct final text should be, informed by what each side was trying to accomplish.

This is why the three way framing is so powerful. You are never just choosing between two versions of text. You are answering a question with full context: "Given what the base said, what did each side intend, and what should the result say?"

A fast forward, by contrast, is the trivially easy case: one side has not moved at all since the divergence point, so there is no three way decision to make. Git just slides the label forward. No merge commit needed.

What's actually happening.

The merge base.

Git's first job when you run is to find the merge base: the most recent common ancestor of the two branch tips in the commit DAG. Git does this with a lowest common ancestor algorithm over the graph. You can inspect it yourself:

This emits the SHA of the merge base commit. That commit is the "what both sides agreed on before they diverged" snapshot. The merge base is not always the most recent commit on either branch; it is the commit where the two lines of history last touched.

The three way algorithm.

Once Git has the merge base (call it B), and the two tips (call them A for ours, C for theirs), it performs a three way merge for every file that appears in any of the three snapshots.

For each region (roughly: each contiguous block of lines) in a file, there are four possible situations:

There is also the case where a file was deleted on one side and modified on the other, or added on both sides with different content. These are also conflicts, but of a structural kind.

The per region logic Git runs during a three way merge, the same four outcomes as the table above, drawn as a decision.

The "changed" rows are where the algorithm produces conflict markers:

The through block is ours (the branch you are merging into, i.e., what HEAD points to). The through block is theirs (the branch you named in ). The base version, what both sides started from, is not shown by default, but you can ask for it.

Fast forward vs. true merge commit.

A fast forward is what happens when the branch you are merging in is a direct descendant of the branch you are merging into. In graph terms: every commit on the target is already reachable from the incoming tip. The merge base IS the current tip of the target branch. There is nothing to reconcile; Git simply advances the label.

No new commit is created. The history is linear. Fast forwards are quiet, clean, and entirely appropriate when the target has not moved while feature work was happening.

A true merge commit is what happens when both branches have moved since the divergence point. Git must actually reconcile two lines of work and record the result. The result is a new commit with two parents: the tip of the target branch and the tip of the incoming branch. This is the only kind of commit in a standard Git repo with more than one parent.

The merge commit M has parents C and E. If you run, it shows the two lines converging at M. This is the DAG earning its keep: history is not a lie about what happened; it faithfully records that two streams of work were combined at this point.

What shows during a conflict.

When a conflict exists, Git pauses the merge. Running shows:

The file is in the index in a special "unmerged" state. The index actually holds three versions of the file simultaneously, base, ours, and theirs, at stages 1, 2, and 3 respectively. You can see them with:

Once you edit the file to resolve the conflict and run, Git removes the three stage entries and replaces them with the single resolved version at stage 0. After all conflicts are resolved and staged, creates the merge commit.

The diff3 conflict style.

By default, conflict markers only show ours and theirs. To also see the base (which is often the most useful context), configure:

With diff3, markers look like:

The middle block, delimited by and, is what the base said. This is almost always worth having. It tells you what each side was starting from, which lets you understand why each side made the change it did.

The workflow (copy this).

Part A: Produce a fast forward merge.

At step 6 you will see that main now points to the same commit as. There is no extra commit. The word "Fast forward" appears in the merge output.

Part B: Produce a true merge commit (no conflict).

Part C: Engineer and resolve a three way conflict.

At step 12 you will see a merge commit with two parents: the "Bump version" commit on main and the "Set version to 1.1 beta" commit on add logging.

Produce the artifact.

The artifact for this lesson is a conflict resolution journal: a short written record of a merge you resolved, structured as follows. Fill in each section for the conflict you engineered in Part C.

Write this journal into a file called in your repo. Commit it (on main) after the merge is complete. This makes the resolution reasoning part of the permanent record.

Pitfalls.

Pitfall 1: Editing conflict markers instead of resolving them.

The most common mistake is accidentally leaving a, or line in the file after you think you are done. Git does not check this for you unless you use a merge tool that highlights unconsumed markers. Before staging, search the file:

If this returns any output, you are not done.

Fix: Always grep for markers before. Some editors (VS Code, for example) highlight unresolved markers visually, but the grep is the authoritative check.

Pitfall 2: Accepting "ours" or "theirs" blindly without reading the base.

It is tempting to just pick one side and move on, especially under time pressure. But without looking at the base, you cannot know which side's change is an addition relative to a stable baseline and which side's change is a replacement of something the other side also replaced. You can accidentally discard both sides' intent by picking either one naively.

Fix: Enable globally. Make it a habit. The base section is always worth reading. If it takes more than thirty seconds to understand what each side was trying to do, that is a signal to go talk to the author of the other branch before clicking "accept."

Pitfall 3: Staging a file that still has markers because the editor auto saved.

Some editors write the file with markers still present, and if you then run out of habit, you stage the broken file and commit it. The build might not catch this if the file is a config rather than code.

Fix: Use before committing. This command flags whitespace errors and leftover conflict markers. Wire it into a pre commit hook if your team is merge heavy.

Pitfall 4: Confusing fast forward with "no conflict".

Fast forwards and conflict free merges are not the same thing. A true merge commit can be produced with zero conflicts (Part B above). And a fast forward cannot produce a conflict by definition, there is nothing to reconcile. Conflating the two leads to confusion: people think "it fast forwarded, so nothing interesting happened," or "there were no conflicts, so it must have fast forwarded."

Fix: Track these separately in your mental model. Fast forward is about graph topology (is one tip a descendant of the other?). Conflict is about content (did both sides change the same region?). They are independent dimensions.

Pitfall 5: Aborting a merge and forgetting to clean up.

If you start a merge and realize you are not ready, you can abort cleanly:

This restores your working tree and index to the pre merge state. But if you manually edit some files before aborting, or if the abort fails for some reason, you may end up with stale MERGE HEAD and MERGE MSG files in. These confuse subsequent operations.

Fix: After aborting, verify with. If it still says "you have unmerged paths," check for leftover. In extreme cases, removing that file manually and running returns you to a clean state, but do this only if failed, and be sure you understand what HEAD is pointing to before running.

Pitfall 6: Assuming the merge base is always obvious.

In a simple two branch scenario the merge base is clear. But after a series of merges, rebases, and cherry picks, the DAG can have multiple candidates. Git uses a generalized algorithm (the "recursive" strategy by default, now "ort" in recent versions) that handles criss cross merges by synthesizing a virtual merge base. You do not need to understand this deeply, but you should know that can return more than one SHA, and this is not an error, it means the history is genuinely complex.

Fix: If you suspect a complex ancestry situation, run to visualize the topology before merging. Understanding the shape of the DAG helps you predict what the merge base will be and whether conflicts are likely.

Pitfall 7: Resolving conflicts in the wrong direction under time pressure.

A resolved conflict that silently drops a feature or reverts a bug fix is worse than a build failure. The merge commit records the resolution permanently; if the resolution was wrong, someone has to notice, investigate, and fix it later, and Git history will show that the loss happened during the merge, which can be hard to untangle.

Fix: Treat each conflict hunk as a mandatory code review. If you are unsure which side is right, do not guess, reach out to the author of the other branch. A five minute conversation is cheaper than a post merge regression.

Terms used.

Merge base
The most recent commit that is a common ancestor of both branches being merged. Git finds this automatically. It is the "what both sides agreed on" snapshot against which each side's changes are measured.

Three way merge
The algorithm Git uses to combine two sets of changes. It compares three versions of each file, the base, ours, and theirs, and produces an automatic result wherever only one side changed a region, and a conflict wherever both sides changed the same region differently.

Ours
In a conflict marker, "ours" refers to the branch HEAD is currently on at the time of the merge, the branch you are merging into. Marked by.

Theirs
In a conflict marker, "theirs" refers to the branch you named in, the incoming branch. Marked by.

Fast forward
A merge where the target branch has not moved since the branch point. Git advances the target branch label to point at the incoming tip without creating a new commit. History remains linear.

Merge commit
A commit with two parents, the tip of the target branch and the tip of the incoming branch. Created when both branches have diverged since the merge base. Records the fact that two lines of history were combined.

Conflict marker
The, and delimiters Git writes into a file when it cannot automatically resolve a region. The file is not valid until all markers are removed and the file is re staged.

diff3 conflict style
A conflict marker format that adds a third block (delimited by ) showing the base version of the conflicting region. Enabled with. Provides the context needed to understand what each side was changing from.

Unmerged state
The condition of a file in the index during an in progress merge with conflicts. The index holds three versions of the file at stages 1 (base), 2 (ours), and 3 (theirs). Resolved by editing the working tree file and running.

Merge strategy
The algorithm Git uses to perform the merge. The default strategy (historically "recursive," now "ort" in recent versions) handles most cases including criss cross merges. Alternative strategies like "ours" (keep our version entirely) and "octopus" (merge more than two branches at once) exist for specialized cases.

Merge base algorithm / LCA
The lowest common ancestor algorithm used to find the merge base in the commit DAG. When multiple common ancestors exist (criss cross merge), Git synthesizes a virtual merge base by merging the candidates recursively.

MERGE HEAD
A special ref Git writes to during an in progress merge, recording the SHA of the incoming branch tip. Used to construct the merge commit's second parent. Removed automatically when the merge commit is created or when is run.

Cancels an in progress merge, restoring the working tree and index to their pre merge state. Safe to use as long as you have not manually committed anything during the merge.

Going deeper.

Merge strategies and options. The flag lets you pass strategy options: resolves all conflicts by taking our side automatically. This is a sledgehammer, useful in specific scripted scenarios, dangerous when you actually need to review conflicts. Read for the full list. Instead of editing conflict markers by hand, launches a three pane diff tool (vimdiff, kdiff3, meld, VS Code's built in merge editor, etc.) that shows base/ours/theirs side by side. Many engineers find this faster and less error prone than hand editing, especially for large conflicts.

Octopus merges. merges more than two branches simultaneously, producing a commit with three or more parents. Used in Linux kernel development. Not for everyday use, but worth knowing exists.

Rerere (reuse recorded resolutions). If you frequently rebase a long running branch onto main, you may resolve the same conflict repeatedly. records your conflict resolutions and replays them automatically next time the same conflict appears. Powerful for large, long lived branches.

The next rung, Rebase vs. Merge, and Interactive Rebase, takes the merge model you now own and asks: what if instead of recording the join in the DAG, you replayed your commits on top of the target, making history linear? Understanding the three way merge deeply is the prerequisite for understanding why rebase can produce conflicts too, why force pushing a rebased branch is necessary, and why the choice between the two is a deliberate tradeoff rather than a style preference.


Part 11. Rebase Vs Merge And Interactive Rebase.

Rebase vs. Merge, and Interactive Rebase.
Replay vs. Record: Rebase rewrites history by replaying commits onto a new base; merge preserves history by joining two lines of work into one commit.

Tier: Advanced Lesson handle: Take a messy feature branch and produce a clean, reviewable history via interactive rebase (squash WIP commits, reword messages, reorder, drop a mistake), then explain why every rebased commit has a new hash and when doing this would be dangerous on a shared branch.

Intuition.

Imagine you are writing a novel. You drafted chapter 5 on a Post it note, then scrawled chapter 6 on a napkin, then corrected chapter 5 in the margin of chapter 6. Before you hand the manuscript to your editor, you sit down and produce clean, properly sequenced pages. The content is the same, or nearly so, but the paper, the pen strokes, the sequence, and the page numbers are all new. Anyone who had photocopied your rough drafts is now holding something that no longer matches your official manuscript.

That is a rebase.

Now imagine the alternative: you hand both the rough drafts and the clean chapter to your editor along with a cover page that says "merge these together." The original rough drafts still exist in the archive. The cover page records that both lines of work happened. Anyone who had a photocopy of the rough drafts is fine, those still match real pages in the archive.

That is a merge.

Neither is wrong. They answer different questions about your history:
Merge answers: "What two lines of work came together, and when?"
Rebase answers: "What is the cleanest, most linear story of how we got here?"

The practical stakes are concrete. When a reviewer opens a pull request with forty commits, half of them "wip", "fix typo", "ugh", "actually this", they cannot understand the work without archaeology. When the same PR arrives as five well named commits, each self contained and purposeful, review is a pleasure. Interactive rebase is the tool that turns the first into the second. It is not deception; it is editing.

The flip side is the golden rule: never rebase commits that have already been shared with other people. Because rebase produces new commits with new hashes, anyone who based work on the old hashes is now stranded. You will create diverging histories that require a force push to fix, and that force push will overwrite colleagues' work. This is not a philosophical preference, it is a practical constraint with real consequences.

What's actually happening.

The merge path.

From L06 you know that a three way merge finds the common ancestor, computes two diffs, and applies both. The result is a merge commit, a commit with two parents. The DAG now has a branch and a join:

H records that C and G were joined at this moment. The history is true: it shows that feature work happened in parallel with main. The graph is permanently non linear.

Fast forward merges (where main has not moved since the branch was created) avoid a merge commit by simply advancing the pointer. But if you want to preserve the fact that a feature branch existed, forces a merge commit even when fast forward is possible.

The rebase path.

Rebase replays. Given the same starting graph:

Running while on feature tells Git:
Find the common ancestor of feature and main, that is E.
Collect every commit on feature that is not reachable from main: A, B, C.
For each of those commits in order, apply its diff on top of the new base (G), producing a new commit object.

The result, are new objects with new hashes. They carry the same patch content as A, B, C (assuming no conflicts) but they have different parent pointers, different timestamps in most workflows, and therefore different SHA 1 hashes. The originals A, B, C still exist in the object database until garbage collection runs, but no ref points to them anymore, they are orphaned.

After the rebase, a merge from feature into main can be a fast forward: main just slides its pointer forward to. The resulting history is perfectly linear:

No merge commit. No branch shape. Just a straight line. This is why rebase is so popular for keeping main readable.

Why new hashes are unavoidable.

A commit object's hash is computed from its content: the tree it points to, its parent hash(es), the author, the committer, the timestamp, and the message. When rebase moves a commit onto a new parent, the parent field changes. A different parent field means a different hash. Even if the patch is byte for byte identical to the original, the commit is a different object. There is no way around this. It is not a quirk; it is the integrity guarantee of the content addressed object model (covered in L04).

This is exactly why rebasing shared commits causes problems. If B is already in your colleague's repo, and you rebase to produce (same patch, different hash), your colleague's repo still has B, a commit that no longer appears in your branch history. Their history has diverged from yours at the point where B used to be. A will try to merge, creating a confusing mess. A will overwrite their work.

Interactive rebase: the editor opens the script.

works the same way mechanically, but before replaying anything, Git writes out a todo list, a plain text file, and opens your editor. Each line represents one commit and begins with a command word. You edit the file, save and close it, and Git executes the script top to bottom.

The available commands (verify current docs for exact syntax in your Git version):

The todo list is ordered oldest first (top = oldest, bottom = newest). Reordering lines reorders the replay. Deleting a line is equivalent to drop.

Cherry pick: the same machinery, one commit at a time.

applies one specific commit's diff onto your current HEAD, producing a new commit. This is identical to what rebase does for each commit in the range, it is the same replay machinery, just invoked manually for a single commit. You use it when you want to bring one fix from another branch without merging the whole branch.

The workflow (copy this).

This workflow assumes you have a feature branch with messy history and want to clean it before opening a pull request. main is your integration branch.

Part A, Standard rebase onto updated main.

If conflicts appear, Git stops and tells you which file is conflicted. Resolve it:

After a clean rebase, your branch is linear on top of main. A merge into main can now fast forward.

Part B, Interactive rebase to clean up history.

This is the core skill of this lesson. The goal: turn a messy sequence of WIP commits into a polished, reviewable set of commits.

Your editor opens with a todo list like:

Edit it to express your intent:

Reading this script:
Commits 1 6 will be melded into one. squash asks you to craft a combined message; fixup silently discards its message.
Commit 7 ("add logout endpoint") will pause for you to write a better message.
Commit 8 is already well named; it stays as is but gets a capital letter fix via the reword step of the previous commit's message.

Save and close the editor. Git replays. Where you used squash, it opens the editor again showing all the combined messages so you can write the final version. Where you used reword, it pauses for you to write a new message.

is the safe version of. It refuses to push if the remote branch has commits you have not seen, which protects against accidentally overwriting a teammate's push to the same branch.

Part C, Cherry pick a single commit.

Produce the artifact.

Set up the scenario yourself and work through it. These commands create a realistic messy branch:

Now your branch is behind main by one commit, and has six messy commits. Your task:
Run to see your six commits.
Run to bring in the version.py commit.
Run and craft a todo list that produces exactly two commits:
One commit: "Add authentication module (login, logout, register)"
One commit: "Fix import from config"
After the rebase, run and confirm you see exactly two commits on top of main's history.
Inspect the resulting commits with and to verify the content is intact.
Write down the two commit hashes. Then ask yourself: if a colleague had cloned this repo and run to get your original six commits, what would happen to their repo now that you have replaced all six with two new commits?

Pitfalls.

Rebasing shared commits.

Mistake: Running on a branch that colleagues have already checked out or based work on.

Why it hurts: Their repos have the old commit hashes. After your rebase, those hashes no longer appear in the branch history. When they fetch and try to merge or pull, Git sees diverged histories. Reconciling this often requires a force push, which wipes their changes, or a messy manual reset.

Fix: The rule is simple, only rebase commits that exist solely in your local branch or your personal remote fork. Once a commit is on a shared branch (especially main or develop), treat it as immutable. If you must clean up shared history, coordinate with the entire team, communicate clearly, and use.

Forgetting to update main before rebasing.

Mistake: Rebasing onto a stale local main.

Why it hurts: You appear to have a clean linear history, but when you push and CI runs, it discovers your branch is actually behind the remote main by several commits. Conflicts you thought you resolved are not resolved.

Fix: Always before starting a rebase. Make it a habit that is as automatic as saving a file.

Losing the original commits during a complex interactive rebase.

Mistake: You squash or drop commits and then realize you needed one of them.

Why it hurts: The original commits are orphaned, no ref points to them, so a normal will not show them. It feels like they are gone.

Fix: They are not gone yet. The reflog (covered in L08) records every HEAD position. Run immediately, find the pre rebase HEAD, and or to recover. The commits remain in the object database until garbage collection. This is why L08 (The Reflog, Recovery, and the Stash) is the rung that directly follows this one.

Resolving conflicts incorrectly during rebase.

Mistake: A conflict appears during replay of commit, and you resolve it by accepting "theirs" (main's version) everywhere. The change that commit B was supposed to introduce disappears.

Why it hurts: Unlike a merge conflict where both sides are clear from context, in a rebase "ours" is the new base (main) and "theirs" is your commit being replayed, which is the opposite of the intuition most people have. This is the most common source of silent data loss during rebase.

Fix: During a rebase, remember the orientation is flipped:
HEAD / "ours" = the new base you are rebasing onto
"theirs" = the commit being replayed from your branch

When in doubt, open the three way diff explicitly:

Read each conflict marker carefully. When in doubt, and study the situation before retrying.

Using instead of.

Mistake: After a rebase, running reflexively.

Why it hurts: If a teammate pushed to your branch since your last fetch (perhaps adding a review comment fix), silently overwrites their commit. You will not notice until they complain.

Fix: Default to. It checks that the remote is in the state you last saw it. If it has moved, the push is rejected and you can reconcile first. The only cost is a tiny extra network check.

Reordering commits that depend on each other.

Mistake: In the interactive rebase todo list, you move commit B above commit A, but B's patch requires a file that A created.

Why it hurts: When Git tries to replay B on top of A's parent (before A existed), the patch will fail, the target file does not exist yet. You will land in a conflict that does not make semantic sense.

Fix: Before reordering, think about dependencies. If B uses something that A introduced, A must come first. When reordering siblings that touch unrelated files, reordering is safe. When unsure, do a dry run: reorder, and if conflicts appear immediately, abort and reconsider the ordering.

Squashing too aggressively.

Mistake: Squashing twenty commits into one enormous commit with a vague message like "Implement feature X".

Why it hurts: A single giant commit is hard to review, impossible to bisect meaningfully (L09), and provides no granularity for. The whole point of cleaning history is to produce commits that are each self contained and comprehensible, not to collapse everything into one blob.

Fix: Aim for commits that answer the question "why was this change made?" A useful rule of thumb: each commit should be something you would be comfortable reverting independently if it caused a regression. That usually means five to fifteen commits for a typical feature, not one.

Terms used.

Rebase
The operation of taking a sequence of commits and replaying them on top of a new base commit. Each replayed commit is a new object with a new hash. The original commits become orphaned.

Replay
The mechanism by which rebase (and cherry pick) work: Git computes the diff introduced by each commit and applies that diff on top of the current HEAD, then records the result as a new commit.

Base commit / merge base
The most recent common ancestor of two branches, the commit from which they diverged. finds it explicitly.

Fast forward merge
A merge that simply advances a branch pointer to the tip of another branch, possible only when the target branch has no commits that the source branch does not also have. Produces no merge commit.

A merge flag that forces a merge commit even when a fast forward would be possible. Useful when you want to preserve the fact that a feature branch existed.

Interactive rebase
A mode of rebase that pauses before replaying and presents a todo list for you to edit. Each commit can be picked, reworded, edited, squashed, fixed up, dropped, or reordered.

Todo list
The plain text script that writes and opens in your editor. Each line is a command and a commit hash. Editing this file is how you direct the rebase.

pick
The default interactive rebase command: use the commit as is.

squash / s
Meld this commit into the commit above it in the todo list; prompt you to combine their messages.

fixup / f
Like squash, but silently discard this commit's message. Useful for tiny corrections that don't deserve message space.

reword / r
Replay the commit as is but pause to let you edit the commit message.

edit / e
Pause after applying this commit so you can amend it or split it into multiple commits with followed by individual and calls.

drop / d
Delete this commit from history entirely. Equivalent to removing its line from the todo list.

exec / x
Run a shell command between commits during replay. Useful for running tests after each step to ensure every intermediate commit is clean.

Cherry pick
The operation of applying a single specific commit's diff onto the current HEAD as a new commit. Uses the same replay machinery as rebase but applied to one commit rather than a range.

A safer alternative to for pushing after a rebase. Rejects the push if the remote branch has commits you have not fetched, protecting against accidentally overwriting teammates' work.

Orphaned commit
A commit that no ref (branch, tag, or stash) points to, directly or transitively. Orphaned commits are invisible to normal but remain in the object database until garbage collection.

Golden rule of rebase
Never rebase commits that have already been shared with other people (pushed to a shared branch and fetched by others). Doing so produces new hashes for commits that others have by their old hashes, causing diverged histories.

Going deeper.

Splitting a commit with edit: When a commit does too many things, use reword's cousin edit in the todo list. Git replays the commit and pauses. Run to unstage it, then stage and commit the pieces separately. Run when done.

(Reuse Recorded Resolution): If you rebase a long lived branch onto main repeatedly, you will hit the same conflict every time. records your resolutions and replays them automatically. Enable it with.: If you name a commit or, Git can automatically place and label it in the interactive rebase todo list. Pair with to create these automatically.

Rebase onto a specific commit: is the full three argument form, useful when you want to transplant a range of commits to a completely different part of the tree, not just a different tip of the same branch.

When to merge and when to rebase, a practical heuristic:
Rebase before submitting a pull request to produce clean, linear, reviewable history.
Merge when integrating a completed, reviewed pull request into the main branch, especially if you want the history to show that a feature branch existed.
Never rebase after a pull request is merged or after others have fetched your branch.

Bridge to L08: Now that you know how to rebase, and that it orphans commits and can feel irreversible, the obvious question is: what happens when you rebase badly? The next rung covers the reflog: the hidden record of every HEAD move that makes every rebase, every, and every accidental branch deletion recoverable as long as garbage collection has not run. Once you understand the reflog, no rebase is truly terminal.


Part 12. Reflog Recovery And The Stash.

The Reflog, Recovery, and the Stash.
Nothing is truly lost: the reflog journals every HEAD move, and unreferenced commits survive until garbage collection runs, so almost every "I destroyed my work" situation is recoverable.

Tier: Expert Lesson handle: Deliberately destroy work three ways, a hard reset, a deleted branch, and an aborted rebase, and recover each using the reflog or ORIG HEAD, narrating why the commits survived and how differ in what they move.

Intuition.

Imagine you are working at a desk covered in drafts. Every time you move a sticky note from one pile to another, a security camera overhead records the exact timestamp and where the note was before and after. Now imagine you accidentally sweep a whole pile of papers into the trash. You panic, but then you remember the footage. You rewind the tape, see exactly which papers were in that pile and in what order, fish them out of the bin (they are still there, just unlabeled), and put them back.

That camera is the reflog. The papers in the trash are unreferenced commits. The key insight that makes recovery possible is this: when Git "loses" a commit, after a hard reset, after you delete a branch, after a rebase rewrites history, it does not immediately destroy the underlying commit object. It just removes the label pointing to it. The commit sits in the object database, fully intact, until Git's garbage collector decides to prune objects that nothing references. That pruning does not happen constantly; you typically have a comfortable window (weeks by default) to recover.

The reflog is the mechanism that makes the "rewind the tape" step possible. It is a local journal, private to your repository, that records every position HEAD and each branch pointer has occupied. Every checkout, every commit, every reset, every rebase step, all logged, timestamped, with a short description of what caused the move.

Once you internalize that model, stops being terrifying. It is not a shredder. It is a label mover with a very emphatic flag.

What's Actually Happening.

The reflog is a set of append only log files.

Inside you will find two things, a line for every time HEAD moved, regardless of which branch it pointed at, a line for every time that specific branch tip moved

Each line has the format:

For example:

Git writes to this file automatically. You never have to opt in. The only time you do not have a reflog entry is in a brand new repository with zero commits, or if you cloned with on some unusual setups. For every normal local workflow, the reflog is always there.

Unreferenced commits survive garbage collection, for a while.

When you run, Git moves your branch pointer back three commits. The three commits you "lost" are now unreferenced: no branch, no tag, no HEAD points to them. But they are still sitting in as blob/tree/commit files. Git's garbage collector  only removes objects that have been unreferenced for longer than a configurable grace period. The default is typically around 30 days for reflog entries and 14 days for completely unreferenced objects, but verify the current defaults (gc.reflogExpire, gc.pruneExpire) in the official docs for your Git version rather than relying on those numbers exactly.

The practical implication: unless you manually ran or a significant amount of time has passed, the commits you "lost" are recoverable.

ORIG HEAD: the single shot recovery anchor.

Several operations that move HEAD significantly, merge, rebase, reset, am, write the previous position to before they start. This is a one level undo shortcut:

It is simpler than consulting the reflog for a single undo. The limitation is that it only stores one previous position. If you run two such operations in a row, the second overwrites ORIG HEAD with the intermediate position, not your original starting point. For deeper recovery, use the reflog directly.

reset's three modes: what each one moves.

operates on up to three things: the branch pointer (which commit HEAD refers to), the index (the staging area), and the working tree (the actual files on disk). The three modes differ in how far down that stack they reach:

A concrete way to remember this: "I want to recommit these as something different." Your staged changes and working tree stay exactly as they are. The commits you reset past are now reflected as staged diffs, ready to be combined into a new commit.: "I want to unstage everything and reconsider." The index is wiped back to the target commit, so your changes are now in the working tree as unstaged modifications. Nothing on disk is deleted.: "Make the working tree match this commit exactly." Everything, staged and unstaged, is overwritten to match the target. This is the mode people fear. It is the only one where untracked files are not touched (that is 's job), but tracked file changes you had not committed are gone from disk.

The critical word in that last sentence: "tracked." Untracked files survive. Only tracked files that had modifications are overwritten.

Stash: a lightweight commit pair under the hood.

is often described as "saving work in progress." Mechanically, it creates two commit objects (occasionally three) and points a special ref at them:
A commit for the index state at stash time
A commit for the working tree state at stash time (parent: the index commit, grandparent: HEAD)

These commits live at and form a stack. reads that stack. applies the top entry and drops the ref. Because stash entries are real commits, they appear in and survive on HEAD, they are stored on a separate ref entirely.

By default, does not include untracked files. Pass (or ) to include them, or ( all) to include gitignored files as well.

The Workflow (copy this).

The following exercise takes you through three deliberate "disasters" and their recoveries. Run every command in a scratch repository, do not use a repository with real work you care about.

Setup: create a playground repository.

Note the hash of commit 3, call it. Note the hash of commit 5, call it.

Disaster 1: Hard reset that "loses" commits.

Recovery via reflog:

Why it worked: The reset moved the branch pointer back to commit 3, but commits 4 and 5 still existed as objects in. The reflog recorded as the position just before the reset, which pointed straight at commit 5.

Disaster 2: Deleted branch.

Recovery via reflog:

Why it worked: Deleting a branch removes the file. But the commit object is still in the object store, and in the reflog still names it. The ref was gone; the data was not.

Disaster 3: Botched rebase.

Recovery via ORIG HEAD (when rebase completes but was wrong):

Why it worked: writes your branch's original tip to ORIG HEAD before it begins replaying commits. If the rebase completes but you dislike the result, is a one command undo. If another operation ran after and clobbered ORIG HEAD, the reflog still has the pre rebase position labeled with "rebase (start)" so you can find it by inspection.

Disaster 4 (bonus): Stash and recover.

List and selectively apply stashes:

Produce the Artifact.

Set up the lab above and produce a recovery log: a plain text file where you paste the output of each reflog inspection step and annotate it with one sentence per entry explaining what you see. Your log should cover all three disaster scenarios and look like this:

The act of annotating each reflog entry forces you to read the log as a narrative rather than a wall of hashes. Once you can narrate it, you can navigate any real incident.

Pitfalls.

Pitfall 1: Confusing with clean.

resets tracked files to match the target commit, but it does not touch untracked files. If you created new files that you never staged, they survive. Conversely, if you want to remove untracked files, you need. Conflating these two commands leads either to "I thought I cleaned up" confusion or to accidentally deleting untracked work you wanted to keep.

Fix: Before any destructive operation, run and so you know exactly what is tracked, staged, and untracked. Mentally separate the three categories before you act.

Pitfall 2: Running after an accident.

The one way to make commits truly unrecoverable is to prune unreferenced objects immediately after losing them. removes every object not reachable from any ref or reflog entry, right now, skipping the grace period. Never run this when you suspect you have lost work. Run it only as deliberate maintenance when you are certain the repository is clean.

Fix: If you have just had an incident, resist the urge to "clean up." Find your commits first, restore the refs, then optionally clean up later.

Pitfall 3: Stashing and forgetting.

Stash entries do not appear in (they are on a separate ref). It is easy to accumulate a long stash list and then stash something important that gets buried. without specifying an entry applies the most recent, which may not be the one you meant.

Fix: Prefer named stashes for work you will need later. Use before applying to confirm you are applying the right entry.

Pitfall 4: Trusting ORIG HEAD after a chain of operations.

ORIG HEAD is a single file that gets overwritten by each major operation. If you ran a rebase, then a merge, then tried, you are reverting the merge, not the rebase.

Fix: After any significant operation, immediately note or copy the hash you want to be able to return to. before and after is a one second habit that saves much later grief. When ORIG HEAD is ambiguous, go straight to the reflog.

Pitfall 5: Using on a shared branch.

followed by rewrites public history. Collaborators who have already fetched those commits will have their local branches diverge silently. This is a team crisis, not just a personal one.

Fix: On shared branches, use to create a new commit that undoes the unwanted change, that leaves history intact and is safe to push. Reserve hard resets for local, unshared branches. This topic is covered in depth in L09 (Rewriting History Safely).

Pitfall 6: Expecting to be conflict free.

If your working tree has diverged since you stashed (someone pushed changes, you rebased, etc.), applying the stash can produce merge conflicts. is equivalent to +, if the apply step produces conflicts, the stash entry is still dropped in some Git versions, meaning you need to re stash the merged result yourself.

Fix: Prefer over when you are uncertain about conflicts. Inspect the result before manually dropping the entry with.

Terms Used.

reflog
A local, append only journal stored in that records every position HEAD (and individual branch refs) has occupied, timestamped, with a short description of the operation that caused the move. Not transmitted during push/fetch, it is strictly local.

reflog selector (HEAD@ N )
A syntax for naming a position in the reflog. is the current position. is the position just before the last move. You can also use time based selectors.

ORIG HEAD
A file at written by Git before operations that make large moves to HEAD (rebase, merge, reset, am). Contains the SHA1 of HEAD just before the operation started. Provides a one step undo shortcut but is overwritten by the next such operation.

unreferenced commit
A commit object that no branch, tag, stash, or reflog entry points to. Such commits are candidates for garbage collection but survive until the grace period expires or is run manually.

garbage collection
The process that compresses loose objects into packfiles and prunes objects that have been unreferenced longer than the configured grace period. Runs automatically in the background under normal use. Running it manually with immediately removes objects outside any grace period.

Moves the branch pointer to the target commit. Leaves the index and working tree unchanged. Commits between the old and new tip appear as staged changes ready to recommit.

The default mode. Moves the branch pointer and resets the index to match the target commit. Leaves the working tree unchanged. Commits between old and new tip appear as unstaged modifications in the working tree.

Moves the branch pointer, resets the index, and overwrites tracked files in the working tree to match the target commit exactly. Untracked files are not touched. The most thorough reset and the one that appears most destructive, but commits are still in the object store until GC runs.

stash
A pair of commit objects (one for the index, one for the working tree) stored under rather than under any branch. Acts as a stack. adds to the top; removes and applies the top entry.

Creates a named stash entry. Without, the entry is labeled with the branch name and HEAD commit message, which can be ambiguous when you accumulate many entries.

Applies a stash entry without removing it from the stash stack. Safer than pop when there might be conflicts.

Removes a stash entry from the stack without applying it.

The command and configuration surface that controls how long reflog entries are retained before they are eligible for pruning. The defaults are intentionally long; shortening them reduces your recovery window.

Going Deeper.

Experiment further with the object store. After running the lab, use on the commit hashes you recovered. You will see that the commit object you "lost" was sitting there unchanged the entire time, the object model from L04 makes this tangible. Understanding that commits are content addressed and immutable is what lets you trust the recovery model completely.

Study. For the rare case where even the reflog does not help, perhaps you cloned without history, or the reflog was explicitly expired, walks every object in the database and writes dangling commits to. It is the last resort before giving up.

Understand. When you are repeatedly rebasing a long lived branch onto a rapidly moving main, you hit the same conflicts over and over. (reuse recorded resolution) caches your conflict resolutions and re applies them automatically. It is a natural companion to the rebase workflows from L07.

Next rung, L09: Rewriting History Safely, Plus Bisect, Hooks, and Submodules. Now that you know how to recover from history rewrites, L09 teaches you to perform them intentionally and safely on shared branches: force with lease instead of blunt force push, for large scale history surgery, for binary search debugging, hooks for automation, and submodules/subtrees for composing multiple repositories. The recovery skills you built here are the safety net that makes deliberate rewriting possible without dread.


Part 13. Rewriting History Safely Bisect Hooks Submodules.

Rewriting History Safely, Plus Bisect, Hooks, and Submodules.
Power tools with manners: rewrite history without breaking teammates, hunt regressions to a single commit, automate quality gates, and vendor other repos with clear eyes.

Tier: Expert Lesson handle: Use to pin a bug to a single introducing commit on a seeded history, install a hook that enforces one project rule, and write a short decision memo comparing submodules vs. subtrees for one concrete vendoring scenario, plus demonstrate a safe rewrite using.

Intuition.

Imagine your commit history as a published newspaper archive. Once a newspaper is in the library, you can't quietly swap a page without the librarian noticing, and anyone who already photocopied that page has a version that no longer matches yours. That is exactly the social contract of a shared branch: history is a public record, and rewriting it unilaterally breaks everyone else's copies.

But every journalist has a draft room. Before the edition ships, you can rearrange paragraphs, pull a bad story, or correct a byline. That is what rewriting history on a private or pre review branch is: editorial work in the draft room, not revisionism in the archive.

This rung teaches four tools for the draft room and the production floor:
Safe history rewriting, the mechanics of amend, filter based rewriting, and the social rule that makes it safe: instead of raw.
Bisect, a binary search over your commit history that narrows thousands of commits to exactly one introducing commit in logarithmic time, automatically.
Hooks, scripts Git calls at specific moments (pre commit, pre push, commit msg, post receive.) that automate quality enforcement so it cannot be forgotten.
Submodules vs. subtrees, two strategies for embedding one repository inside another, each with a distinct tradeoff between coupling and autonomy.

Together these fill the gap between "I can use Git day to day" and "I can shape, guard, and compose Git repositories at a professional level."

What's Actually Happening.

Rewriting History: What Changes and What Doesn't.

Every Git commit is immutable. Its SHA 1 (or SHA 256 in newer repositories) is a hash of its content plus its parent hash, author, message, and tree. Change anything and you get a new object with a new hash.

"Rewriting history" means creating a parallel chain of new commits and moving a ref (branch pointer) to the tip of that chain. The old commits are not deleted immediately, they still exist in the object store and in the reflog, but they are no longer reachable from any branch, so Git will eventually garbage collect them.

This is why rewriting a shared branch is disruptive: your teammate pulled commit abc123 and their local branch points to it. You rewrite to def456. Now when they, Git sees diverged histories and either refuses (if they have local commits) or fast forwards into chaos.

The team contract for safe rewrites:
Rewrite only commits that no colleague has fetched. In practice: commits on a branch that has not yet been force pushed to shared infrastructure, or a branch under an explicit "rebase before merge" policy.
When you must force push, use rather than. The difference is explained below.
Communicate. A Slack message ("rebasing now, pull fresh after") costs ten seconds and prevents an hour of confusion.

The simplest rewrite: replace the most recent commit with a new one that has a different message, different author, or a different tree (by staging changes before amending).

Because produces a new commit object (new hash), the old commit still lives in the reflog but is no longer the branch tip. If you have already pushed, you will need a force push. If you haven't pushed yet, amend freely.

Filter Based Rewriting.

When you need to rewrite many commits, remove a file that was committed by mistake, strip a secret that shouldn't be in history, rename a directory across the entire tree, you need a tool that replays every commit through a transformation.

The modern, recommended tool is (a third party script that has largely replaced the built in ). It is faster, safer, and harder to misuse. Install it separately (check the project's documentation for the current install method).

Common example, scrub a file from all history:

This rewrites every commit in the repository, producing entirely new hashes. After running it, every existing clone is now diverged. You must:
Force push (with lease is less useful here since all hashes change, coordinate with the team first).
Ask every teammate to re clone or carefully re base their local branches.
Rotate any secrets that were exposed. History rewriting is not a substitute for credential rotation.

vs.

says: "overwrite the remote branch with my local one, no matter what." If a teammate pushed two commits since your last fetch, you silently destroy their work.

says: "overwrite the remote branch only if it still points to the commit I last fetched." It checks your local remote tracking ref  against the actual remote. If someone else pushed in the meantime, the push is rejected and you must fetch first.

There is one subtle trap: if you ran recently, your remote tracking ref is up to date, so will "succeed" even if it's overwriting someone else's work. The lease is only as strong as your most recent fetch. The social layer, talking to teammates, is still required.: Binary Search Over History.

You have a test suite. A test that passed six weeks ago fails today. There are 400 commits between then and now. finds the exact introducing commit in roughly log₂(400) ≈ 9 steps.

How it works internally: bisect maintains a list of commits in the ancestry graph between the known good and known bad endpoints. At each step it checkouts the midpoint, you run your test (or let a script do it), and you mark it good or bad. The interval halves. After enough steps, bisect reports the first bad commit.

Automating bisect with a script:

The script can be anything, a shell one liner that greps a log file. As long as the exit code is 0 for "good" and non zero for "bad," bisect handles the rest.

Each round halves the candidate range, so 400 commits resolve to one culprit in about nine rounds.

One requirement: the test must be deterministic. Flaky tests will mark commits inconsistently and produce a wrong answer.

What bisect can't find: a commit where the bug was introduced as a latent defect and only manifests under a race condition or specific data. Bisect is only as good as your test.

Hooks: Scripts at the Git Lifecycle Moments.

Git hooks are executable scripts (any language, though shell is most portable) that live in. Git calls them at specific moments. If a hook exits non zero, Git aborts the operation (for most hooks).

Client side hooks (run on the developer's machine):

Server side hooks (run on the remote, like GitHub Actions can substitute for some of these):

Installing a client side hook:

Example hook that blocks commits with console.log left in JavaScript files:

The shareability problem: is not tracked by Git, so hooks don't travel with the repository. Two common solutions:
Commit hooks to a directory (e.g., or ) and tell Git to look there:

Now the directory is tracked and the config line can be set in a setup script or documented in the README.
Use a hook manager like Husky (JavaScript ecosystem) or pre commit (Python oriented but language agnostic). These install hooks automatically when developers run the setup step, and the configuration is checked in. Consult each tool's current documentation for the exact setup, the APIs evolve.

Bypassing hooks: skips and. This is legitimate in emergencies (broken hook, hotfix urgency) but should never be the default. If your hook causes so much friction that people bypass it routinely, the hook is miscalibrated, either it's too slow, too strict, or checking the wrong thing.

Submodules vs. Subtrees: Vendoring Another Repository.

When your project depends on another repository's source code directly, not a published package, but a raw repo, you have two built in Git strategies.

Git Submodules.

A submodule is a pointer: your repository stores a reference to a specific commit in a foreign repository, plus the remote URL. The foreign repo is checked out into a subdirectory but remains an entirely separate Git repository.

The file itself is plain INI text, tracked like any other file in the repo:

To update a submodule to a newer commit:

Submodule characteristics:
The parent repo stores only a commit hash, not the code. The submodule directory is a "gitlink" tree entry pointing at a foreign repo + commit.
Each developer must explicitly initialize and update submodules. alone is not enough.
The foreign repo retains its full Git identity: you can commit inside it, push to it, run its own workflows.
Updating the pinned version is a deliberate, explicit action, a conscious upgrade decision.
Forgetting to push the submodule's commits before pushing the parent is a common footgun: your teammates get a parent that references an unreachable commit.

Git Subtrees.

A subtree merge imports another repository's history directly into a subdirectory of your repository. The code becomes part of your repo's history.

The flag condenses the foreign repo's history into a single merge commit rather than importing every commit. Without it, on your repo shows the entire history of the foreign project inline, which is usually noisy.

To pull in upstream updates later:

Subtree characteristics:
The code lives directly in your repository. gives everyone everything, no extra steps.
Contributors don't need to know it came from another repo at all.
Contributing changes back upstream requires, which is possible but awkward.
The vendor code can drift from upstream, you make changes locally without the discipline of a separate repo.
History can become noisy if is not used.

The Decision Memo.

Here is the tradeoff matrix in plain language:

When to choose submodules: The foreign code is actively maintained upstream, you care about pinning versions deliberately, and you have infrastructure (CI scripts, a clone command in your README) that handles the init step. Game engines, firmware SDKs, and shared internal libraries across teams fit this shape.

When to choose subtrees: Developer simplicity matters more than bidirectional sync. The vendored code is unlikely to be contributed back, or you don't expect to track upstream closely. A single team monorepo that absorbs a helper library fits this shape.

A third option worth knowing: Many modern ecosystems have package managers (npm, cargo, pip, Go modules) that handle vendoring better than either Git strategy for published packages. Use Git submodules or subtrees only when a package manager genuinely isn't an option.

The Workflow (Copy This).

Part A: Seeded History + Bisect.

Part B: Install a commit msg Hook.

Part C: Safe Force Push After a Rebase.

Part D: Vendoring Decision Memo (Write This Down).

For any real project where you need to vendor a dependency, write one paragraph:
Scenario: What the foreign repo is
Team size: How many people touch it
Update frequency: How often you expect to pull upstream changes
Bidirectional needs: Will you contribute changes back?
Decision: submodule subtree package manager
Rationale: One or two sentences

Produce the Artifact.

Artifact 1: Bisect Session Transcript.

Run the seeded history from Part A. Capture the output of. Paste the terminal transcript. The key line will look like:

That output is your artifact, the proof that bisect identified the introducing commit.

Artifact 2: Working commit msg Hook.

Your file from Part B, plus evidence it works: two screenshots or terminal outputs, one failed attempt and one successful commit.

Artifact 3: Vendoring Decision Memo.

Fill in the template from Part D for a real or plausible scenario. Example:
Scenario: Our web app depends on an internal design system repo  maintained by the design team. We need the source files to generate CSS at build time, not a published npm package.
Team size: Our team (5 engineers) consumes it; the design team (3 people) maintains it.
Update frequency: Roughly once per month when the design team cuts a new token release.
Bidirectional needs: No, we only consume, never modify the token source.
Decision: Git submodule, pinned to tagged releases.
Rationale: Explicit version pinning matches our monthly cadence and makes "what version are we on" visible in the commit history. The design team owns the canonical source; we have no need to push changes back. We'll add to our setup script to handle the extra init step.

Artifact 4: Safe Force Push.

Run an interactive rebase on a local branch, change one commit message, then execute. Capture the push output. If the push succeeds without incident, that's the artifact. If it fails (because the remote diverged), capture that too, it's evidence the lease is working.

Pitfalls.

Pitfall 1: Amending a commit that was already pushed.

Symptom: You after and get "rejected: non fast forward."

Fix: If this is your own branch and no one else has pulled it, is appropriate. If colleagues have pulled it, apologize, undo the amend ( to find the pre amend hash, ), and make a new commit instead.

Rule: Once a commit is on a shared branch that others are actively working from, treat it as immutable.

Pitfall 2: without a backup.

Symptom: You run a history rewrite and realize you destroyed something you needed.

Fix: Always make a backup branch or a full clone before running any filter operation.

Or clone the whole repo to a temporary directory:

Pitfall 3: with a stale fetch.

Symptom: You ran an hour ago. Your lease check passes. But a teammate pushed 30 minutes ago. You overwrite their commits.

Fix: Fetch immediately before force pushing.

Making these two commands a habit (or a shell alias) closes the window.

Pitfall 4: Bisect left in a detached HEAD.

Symptom: You forget to run after a session. You're on a detached HEAD pointing at some bisect midpoint. Commits made here are not on any branch.

Fix: returns you to the branch you were on before. Always run it. If you forget and make commits in detached HEAD, use to save them before running.

Pitfall 5: Bisect with a flaky test.

Symptom: finishes but points to a commit that obviously didn't introduce the bug, or bisect gets confused and fails.

Fix: Your test must be deterministic. For network dependent or timing dependent tests, write a synthetic test that exercises only the invariant you care about, not the full system. A good bisect test is a unit test or a simple property check.

Pitfall 6: Submodule commit not pushed before parent commit.

Symptom: Teammate clones the repo, runs, and gets a "repository not found" or "object not found" error referencing a hash in the submodule.

Fix: Always push the submodule's branch before committing the updated pointer in the parent repo. Add a hook to the parent that checks:

Pitfall 7: Hooks not shared with the team.

Symptom: Your pre commit hook catches issues on your machine but teammates commit bad code freely because they never had the hook installed.

Fix: Commit hooks to a tracked directory and set core.hooksPath. Document the setup step in your contributing guide. If the team is JavaScript heavy, a hook manager that runs on is more ergonomic.

Pitfall 8: Subtree drift makes upstream sync painful.

Symptom: You added local modifications to vendored subtree code over months. Now you try to pull an upstream update and get dozens of conflicts.

Fix: Treat vendored subtree code as read only. If you need to patch it, file an issue upstream or fork properly. If you've already drifted, reconcile conflicts carefully, the subtree approach gave you autonomy but now you pay the debt. Going forward, use the package manager if one exists, or switch to a submodule with a fork you control.

Pitfall 9: Using out of habit.

Symptom: You type because you've always typed it and it's shorter.

Fix: Add a shell alias:

There are almost no situations where is wrong but is needed. Train the muscle memory.

Pitfall 10: filter repo doesn't fix already rotated forks.

Symptom: You removed a secret from history with, but a GitHub fork still has the old history. The secret is still exposed.

Fix: History rewriting only removes the secret from repositories you control and update. Rotate the credential immediately and treat it as compromised. Rewriting history is about preventing future exposure from code clones, it is never a substitute for credential rotation when the exposure window has already occurred.

Terms Used., Replace the most recent commit with a new object incorporating staged changes or a new message. Produces a new hash; requires a force push if the original was already pushed., A third party tool for rewriting every commit in a repository according to a transformation rule. The recommended replacement for the older., A push flag that refuses to overwrite the remote if it has moved since your last fetch, protecting against accidental destruction of teammates' commits.

/, A push flag that overwrites the remote branch unconditionally. Dangerous on shared branches; should be replaced by in nearly all situations., An interactive binary search session that narrows a regression to the single introducing commit by checking out midpoints and asking you (or a script) to classify each as good or bad., The automated form of bisect; runs the given script at each midpoint and uses its exit code as the good/bad signal.

Hook, An executable script in (or a configured alternative directory) that Git calls at a specific lifecycle moment. Client side hooks run locally; server side hooks run on the remote.

hook, A client side hook that runs before a commit is recorded. If it exits non zero, the commit is aborted.

hook, A client side hook that runs after the commit message is written (or supplied with ). Receives the path to the message file as its first argument. Useful for enforcing message format conventions.

hook, A client side hook that runs before transmits data. Useful for running a fast test suite or blocking direct pushes to protected branches from the local machine.

hook, A server side hook that runs after the remote has accepted all pushed refs. Commonly used to trigger deployments or notify CI systems.

core.hooksPath, A Git configuration key that redirects hook lookup from to a custom directory. Allows hooks to be committed to the repository., A flag on and that bypasses, and hooks. Legitimate in emergencies; dangerous as a habit.

Submodule, A Git mechanism that stores a reference (remote URL + commit hash) to a foreign repository inside a subdirectory of the parent repository. Code is not copied; the foreign repo is checked out separately., The tracked configuration file listing submodule names, paths, and remote URLs., The command developers must run after cloning a repo with submodules to actually populate the submodule directories.

Subtree (git subtree), A strategy that imports another repository's content (and optionally its history) directly into a subdirectory of your repository. The code becomes part of your repo's history.

(subtree), A flag on and that condenses the foreign repo's history into a single merge commit rather than importing every individual commit.

Gitlink, The internal Git tree entry type used to represent a submodule. It stores the submodule's commit hash, not a file tree.

Garbage collection, The Git process that physically removes unreachable objects (commits with no refs pointing to them) from the object store. Unreachable commits are safe for a period defined by the gc.reflogExpire configuration before GC removes them.

Going Deeper.

What to Study Next.

Interactive rebase as a prerequisite review: This lesson assumed you can run to squash, reorder, and edit commits (covered in L07). If feels uncomfortable, revisit L07's section on rebase mechanics, the "what gets rewritten and why" section there is the foundation.

Reflog as your safety net: If a force push goes wrong and you lose commits, L08 is the rescue rung. The reflog captures every HEAD movement, including the pre rewrite state, so recovery is almost always possible.

Advanced hook tooling: Hook managers like Husky, lefthook, and pre commit each have their own configuration schemas. Consult their current documentation rather than relying on any cached summary, the APIs evolve rapidly. The concepts in this lesson are stable; the specific YAML keys are not.: A lesser known mechanism for attaching metadata to commits without rewriting them. Useful for adding CI results, code review annotations, or deployment records to historical commits without changing their hashes.

BFG Repo Cleaner: An alternative to focused specifically on removing large files and sensitive data. Faster for simple cases, less flexible for complex transformations. Worth knowing by name; read its current documentation before choosing it over.

Signing commits and tags: and use GPG (or SSH keys in newer Git versions) to cryptographically sign Git objects. Relevant when you need to verify that commits on a shared branch weren't tampered with after the fact, a companion concern to history rewriting.

Bridge to L10.

This rung gave you the power to reshape, guard, and compose repositories. L10, the capstone, zooms out from individual Git operations to team level architecture: how should a ten person team structure its branches, what merge policy makes history legible for archaeology, and when is trunk based development better than long lived feature branches? The commands are the same; the decisions become organizational rather than technical.


Part 14. Team Workflows And Repo Architecture.

Team Workflows and Repository Architecture.
History is a communication artifact: the right branching model, merge policy, and guardrails depend on your team, not on what the internet argues is "correct."

Tier: Master Lesson handle: Author a one page Git workflow standard for a team: the chosen branching model with its rationale, the integration/merge policy and why, the recovery playbook pointing at the reflog/force with lease practices from earlier rungs, and the guardrails (protected branches, required checks), defensible against the obvious objections.

Intuition.

Imagine a newspaper with no editorial process. Every reporter pushes their article directly to the front page at any hour, in any format, with whatever headline they feel like. The individual articles might be excellent. But a reader who opens the paper on Tuesday cannot tell which stories are breaking news, which are corrections, and which were meant for a different section. The archive is useless because nothing is organized by intent.

A Git repository without a workflow is that newspaper. Each commit might be perfectly crafted. But a new engineer trying to understand "why did we build it this way?" or an on call engineer trying to answer "what changed between last week's deploy and tonight's incident?" will find noise instead of signal.

The capstone insight of this curriculum is that Git's history is read as often as it is written. Every merge strategy, every branch naming convention, every CI gate you put in place is a choice about how that history reads six months from now, by someone who wasn't in the room. The "correct" workflow is the one that makes future reading easiest for your specific team under your specific constraints, not the one with the most conference talks about it.

This lesson gives you the vocabulary and the reasoning to make that choice consciously, write it down, and defend it.

What's Actually Happening.

The Three Variables That Drive Every Workflow Decision.

Before comparing models, name the three variables that actually determine the right answer:

1. Team size and coordination cost.
Three engineers who sit together can talk through conflicts in real time. Thirty engineers distributed across time zones cannot. The model that works for three people will collapse at thirty: too many simultaneous branches, too many long lived divergences, too many merge conflicts that arrive as surprises. Conversely, the model that handles thirty people can feel like bureaucratic overhead for three.

2. Release cadence.
A team that deploys many times per day needs main to always be releasable, no half finished features, no long lived stabilization branches. A team that ships a mobile app once per quarter to an app store needs a release branch to receive patches while the next version is in development. These are genuinely different problems.

3. Review culture.
Some teams treat every commit to main as sacred and want a linear, curated history where each merge represents a reviewed, intentional unit of work. Others optimize for speed and accept that history will be messy as long as the code is correct. Both are defensible; they require different policies.

Get these three variables wrong and you'll borrow a model that solves someone else's problem.

Model A: Trunk Based Development (TBD).

In trunk based development, every engineer integrates to a single shared branch, conventionally called main or trunk, at least once per day, usually via a short lived feature branch (hours to a day or two at most) or direct commits for tiny changes. There are no long lived feature branches.

The structural guarantee TBD makes: integration conflicts are discovered small. If your branch diverges from trunk for two hours and you integrate, you have two hours of divergence to reconcile. If you wait two weeks, you have two weeks. The longer the divergence, the harder the conflict, this is not a linear relationship. TBD buys down conflict severity by shortening the integration window.

The technique that makes TBD work for large features: feature flags (also called feature toggles). Incomplete feature code ships to main behind a flag that is off in production. The flag is flipped when the feature is ready. This means a branch stays short lived even when the feature takes months, because "ship code" and "activate feature" are decoupled.

When TBD fits well:
Continuous deployment pipelines (deploy on every green main commit)
Teams with strong automated test coverage that make the CI gate trustworthy
Small to medium teams (roughly under fifty engineers) with good communication norms
Products where every day of delay has a real cost

The objection you will hear: "But if everyone pushes to main, one broken commit breaks everyone." The answer is: yes, which is why CI gates and feature flags are non negotiable parts of TBD. You accept some coordination cost (keeping main green is a shared responsibility) in exchange for eliminating long merge conflicts. If your CI is slow or your test coverage is weak, TBD will hurt you. Fix those first.

Model B: Feature Branch + Pull Request (GitHub Flow style).

In this model, each unit of work lives on a named branch. When the work is complete, a pull request (PR) opens against main. CI runs; reviewers comment; the author iterates; a reviewer approves; and the branch integrates. Main is only ever touched through this gate.

This is the dominant model in open source and in many product companies because it maps naturally to code review: every change has a corresponding review artifact (the PR) with discussion, iteration, and an explicit approval.

The structural guarantee this model makes: main is only ever changed through a human approval gate. No commit lands on main without review. This matters enormously for teams with large surfaces, compliance requirements, or a culture that treats production deployments as significant events.

The risk this model accumulates: the longer a PR lives, the larger the divergence from main, and the harder the eventual merge. Teams that open PRs and leave them open for days or weeks end up with the same problem TBD was designed to eliminate. Feature branch + PR works well when the team disciplines itself to keep branches short: open a PR within a day, merge within a day or two of opening.

When feature branch + PR fits well:
Open source projects where contributors are strangers and every change needs review
Teams with compliance or audit requirements (every change needs a traceable approval)
Slower cadence products where "reviewed before it lands" is more important than "lands quickly"
Teams that ship less frequently and can afford slightly longer branch lifetimes

Model C: Gitflow and Release Branches.

Gitflow (popularized by Vincent Driessen) adds a develop branch as the integration target, a set of branches that merge into develop, branches cut from develop for stabilization, branches cut from main for production patches, and main representing only production ready state.

This model was designed for versioned software with scheduled releases, desktop applications, embedded systems, libraries that must support multiple active versions simultaneously. The release branch exists precisely to absorb last minute fixes while develop continues moving forward with the next version's features.

When Gitflow fits well:
Libraries or SDKs that must maintain multiple concurrent release lines (v1.x patches alongside v2.x development)
Mobile apps where releases go through external review (App Store) and simultaneous hotfixing is a real operational need
Enterprise software with quarterly or annual release cycles

The caution: Gitflow is frequently cargo culted onto web services and SaaS products that deploy continuously. For a product that deploys to one server whenever CI passes, Gitflow adds coordination overhead (develop + release branch merges) that provides no benefit. The develop branch's only purpose in that context is to slow things down.

The Merge Policy: How Branches Land.

The branching model tells you where branches live. The merge policy tells you how they die, how they integrate into the main line. This is the choice most teams make carelessly and regret later.

Option 1: Merge commit ( no ff)

A merge commit has two parents. The DAG records exactly when the branch integrated and which commits came from it. The history is true: it preserves the full story of parallel development. shows the branch topology.

The tradeoff: the graph can become visually noisy, especially if many short lived branches integrated in a short window. But "noisy graph" is often overstated as a problem, filters to only merge commits, and shows only the main line commits, hiding branch topology. These are tools, not workarounds.

Use merge commits when: you want to be able to answer "what was in this batch of changes?" by examining one merge commit, or when you need to revert an entire feature by reverting one commit.

Option 2: Rebase and fast forward (linear history)

The commits from the feature branch are replanted on top of current main, one by one, and then main fast forwards. The resulting history is a straight line: no branch topology visible.

This is aesthetically clean and makes straightforward because every commit on main is self contained and independently revertable. The tradeoff is that it rewrites SHAs: the commits on the integrated branch now have different hashes than they did during review (because the parent changed). This is fine, the old SHAs existed on a branch that is now deleted, but it means you cannot use the SHA from a PR description to find the exact commit on main after a rebase merge.

Use linear/rebase when: your team values a clean that reads like a changelog and you are comfortable with the SHA rewrite implication.

Option 3: Squash merge

All commits from the feature branch are collapsed into one new commit on main. The branch's internal history, the "fix typo", "WIP", "address review comment" commits, is discarded. Main sees one atomic commit per feature.

This is the policy that produces the cleanest main line history but discards the most information. The intermediate commits (which often document the reasoning for specific decisions) are gone unless the branch is preserved somewhere.

Use squash when: your team's branch level commits are genuinely noisy (work in progress commits, typo fixes, "address review" commits) and the individual commits are not meaningful on their own. Teams with strong commit hygiene discipline often find squash unnecessary; teams without it often find squash liberating.

You must pick one and enforce it. The worst histories are the ones where different PRs landed with different policies: some as merge commits, some squashed, some rebased. The reader cannot develop a mental model for what a unit of history means.

Protected Branches and CI Gates.

Protected branches are the enforcement mechanism for your policy. On most Git platforms (GitHub, GitLab, Bitbucket), you can configure a branch to:
Require a passing CI status before any merge is allowed. If the test suite fails, the merge button is disabled.
Require one or more approvals from designated reviewers before merge.
Disallow force pushes. After a commit is on main, it cannot be rewritten. This protects history integrity.
Disallow direct pushes. All changes must go through the PR process; no one can bypass review by pushing directly.

On GitHub, this policy is a real API resource, not just a checkbox, it can be read and set programmatically:

These are not suggestions. They are the difference between a policy and a wish. A workflow document that says "we always review before merging" but does not enforce it via branch protection will erode under deadline pressure. Someone will push directly to main "just this once" for a hotfix and it will happen again and again.

Required status checks deserve a specific call out. The CI gate is your automated reviewer. It should:
Run the full test suite
Run linters and formatters (so reviewers spend time on logic, not style)
Run any security scanning your stack requires
Ideally enforce a test coverage floor (though be careful with coverage floor ratchets on legacy codebases, set a minimum and raise it deliberately)

The gate should be fast enough that engineers do not go do other work while waiting and lose context. If CI takes forty minutes, engineers will batch up changes to amortize the wait, which creates larger PRs, which creates worse review. Invest in CI speed as a workflow investment, not just an infrastructure investment.

Commit Hygiene as a Team Constraint.

Individual commit quality was covered in rung 2. At team scale, you need a convention so that every commit reads the same way, regardless of who wrote it.

Conventional Commits (conventionalcommits.org, verify the current spec) is a lightweight standard:

Where type is one of: feat, fix, docs, style, refactor, test, chore, perf, ci, and so on.

The payoff is that commit history becomes machine readable. Tools can automatically generate changelogs by filtering and commits. Semantic versioning can be automated: a bumps the minor version; a footer bumps the major. This is not theoretical, several release automation tools build on this.

Enforcing the convention requires a commit msg hook (covered in rung 9). Add it to the repository so it runs for every team member on clone:

Hook management tools (Husky for Node ecosystems, Lefthook for polyglot repos, verify current options) make hooks shareable without manual file management.

The Recovery Playbook for Teams.

Rungs 8 and 9 covered individual recovery. At team scale, two additional constraints apply.

Force with lease, never force push to shared branches.

From rung 9: fails if the remote has commits you have not fetched. This prevents overwriting a colleague's push. does not check, it overwrites blindly.

The rule is simple: is banned on any branch that another engineer might be watching. is allowed on your own feature branches (which you own). Neither should ever touch main in normal operation. Branch protection's "disallow force pushes" setting enforces this for main at the platform level.

The reflog is local; communicate before deleting shared branches.

The reflog (rung 8) records every HEAD move on your local clone. It does not exist on the remote. If you and overwrite commits on a shared branch, those commits are not in your teammates' reflogs, they are in theirs, if they had fetched them. Recovery from a botched force push to a shared branch requires:
Someone who had fetched the commits before the force push checks their local reflog
They recover the commits and push them back

This is recoverable but disruptive. The reason to ban force push to shared branches is not "it's impossible to undo", it is "the recovery requires coordination and wastes everyone's time."

The incident recovery script:

When someone reports "I think I lost commits" or "main looks wrong," follow this sequence:

The recovery branch approach is safer than because it creates a new artifact to inspect before making any destructive move. Under pressure, people get the SHA wrong. The extra step costs two minutes and saves hours.

The Workflow (Copy This).

This procedure takes you from "our team has no explicit workflow" to "we have a written, enforced policy." Work through it in order. Steps 1 3 are discovery; steps 4 7 are decision and documentation; steps 8 10 are enforcement.

1. Audit the current state.

Before proposing any change, understand what is actually happening:

Write down: typical branch lifetime, whether history is linear or graph shaped, whether CI is currently blocking merges, and whether direct pushes to main are happening.

2. Interview the team (even if the team is two people).

Ask each person:
What is the most frustrating thing about how we currently use Git?
Have you ever lost work or caused a problem by accident? What happened?
When you look at, does it tell you a useful story?

The answers tell you which problem to solve. "I never know if main is safe to deploy" points toward stricter CI gates. "Merge conflicts are killing us" points toward shorter branch lifetimes or TBD. "I can't understand the history" points toward commit hygiene or squash policy.

3. Identify your three variables.

Write down, explicitly:
Team size:
Release cadence: (per day / per week / per sprint / per quarter)
Review culture: (speed first or review first)

Then choose your primary model: TBD, Feature Branch + PR, or Gitflow/release branches.

4. Choose your merge policy.

Given your model:
TBD becomes lean toward squash or rebase (keeps the main line readable at high commit frequency)
Feature Branch + PR (daily ish merges) becomes merge commit or squash, team preference
Gitflow becomes merge commit (the topology is information you want to preserve)

Write down the policy in one sentence: "We always squash merge feature branches to main."

5. Draft your commit convention.

Adopt Conventional Commits or a simpler in house convention. Write down the allowed type prefixes and one example each. If you adopt Conventional Commits, decide whether you will automate changelog generation (more payoff, more setup).

6. Set up branch protection on main (and develop, if Gitflow).

On your Git platform:
Require PR before merging
Require at least one reviewer approval (two for teams over twenty engineers)
Require status checks to pass (list the specific check names)
Disallow force pushes
Optionally: require branches to be up to date before merge (prevents "the branch was green in isolation but fails against current main")

7. Write the one page workflow standard.

The artifact is in the next section. Fill it in from your decisions above.

8. Add commit msg hook.

Add a hook to the repository that validates against your convention. Use a hook manager so it is automatically installed on clone.

9. Run a team retrospective after thirty days.

Check:
Are direct pushes to main still happening? (Check the audit trail on the platform)
Are PRs staying short (under three days open)?
Is CI green more often than not?
Is the history readable?

Adjust policy as needed. The workflow document should be a living document, not a monument.

10. Document the recovery playbook.

In the same document, or linked from it: write down the exact commands for the three most common accidents: force push recovery (section above), accidental commit to main (reset + PR), and deleted branch recovery ( on the machine that had the branch). Engineers will read this under stress. Be specific.

Produce the Artifact.

Below is the one page workflow standard template. Copy it, fill in the bracketed sections, and commit it to the repository (conventionally at CONTRIBUTING.md or ). The rationale sections are load bearing, they explain why so that a new engineer who disagrees can engage with the reasoning rather than feeling like the rules are arbitrary.

bash

Immediately create a branch from the current state so the work is not lost.

git checkout b recovery/accidental main commit
git push origin recovery/accidental main commit

Reset main to before the accidental commit (requires force with lease).

git checkout main
git reset hard HEAD 1 or to the specific SHA before the accident
git push force with lease origin main

Open a PR from the recovery branch through normal process.

bash

Check your local reflog for the pre reset SHA.

git reflog date=iso head 20
git checkout b recovery/lost work
git push origin recovery/lost work

Then open a PR or cherry pick as needed.

bash

On the machine that last had the branch.

git reflog date=iso grep "checkout: moving from your branch name"

Find the last SHA on that branch, then recover it.

git checkout b recovery/deleted branch
git push origin recovery/deleted branch

Pitfalls.

Pitfall 1: Choosing a model based on what you've read, not what your team needs.

Trunk based development is correct for many continuous delivery teams. It is also frequently cargo culted onto teams that are not ready for it, teams with slow CI, weak test coverage, or a culture that has not bought in to feature flags. The result is main being broken often, confidence eroding, and engineers working around the policy with longer lived branches anyway. Diagnose your team's actual bottleneck before choosing.

Fix: Answer the three variables (team size, cadence, review culture) explicitly before deciding. Choose the model that addresses your biggest pain point.

Pitfall 2: Writing a policy and not enforcing it with tooling.

"We agreed to always squash merge" that is not enforced by platform settings will be violated the first time someone is in a hurry. The violation will be defended as an exception, and the exception will become a precedent.

Fix: Whatever the policy document says, it must be enforced by branch protection settings and status checks. Policy without enforcement is aspiration.

Pitfall 3: Setting CI gates but not investing in CI speed.

A required status check that takes forty five minutes does not prevent engineers from merging bad code, it just delays them, so they context switch to other work, forget what they were doing, and write lower quality review comments on the follow up. Slow CI also creates pressure to skip it or to find workarounds.

Fix: Treat CI speed as a first class engineering investment. Parallelize where possible. Cache aggressively. Set a target time (ten minutes is a reasonable starting aspiration for most codebases) and alert when it drifts above it.

Pitfall 4: Squash merging and then wondering why finds unhelpful commits.

Squash merging produces atomic commits per feature on main, which is good. But if features are large, each squash commit can represent days of work and hundreds of lines. When lands on that commit, "which line introduced the bug" requires inspecting the entire PR. This erodes the utility of bisect.

Fix: The real solution is smaller features, not a different merge policy. If your features are too large to bisect comfortably, that is a signal to break them down. Squash merge is not the problem; large work units are.

Pitfall 5: Having a recovery playbook but not practicing it.

A recovery document that nobody has read under calm conditions will not be followed under crisis conditions. Engineers will panic push, overwriting more history, making recovery harder.

Fix: Run a recovery drill once per quarter. Pick a non critical branch, deliberately lose some commits, and have a junior engineer follow the playbook to recover them. The drill takes thirty minutes and makes the playbook real.

Pitfall 6: Treating the workflow document as immutable.

The document you write today is based on your team's current size, tooling, and culture. All three will change. A workflow frozen at startup size will not serve a team that has grown tenfold. A workflow designed for quarterly releases will not serve a team that moves to continuous deployment.

Fix: Schedule a workflow retrospective every six months (put it on the calendar). The retrospective asks: what is the most painful thing about how we use Git right now? Then update the document.

Pitfall 7: Protecting main but leaving release branches unprotected.

If you use a release branch model and the release branches are unprotected, hotfixes and last minute changes can bypass review. The release branch is, for a moment, your production bound artifact, it deserves the same scrutiny as main.

Fix: Apply branch protection to all branches that represent a deployable state: main, release/, and develop if using Gitflow.

Terms Used.

trunk based development (TBD): A branching model where all engineers integrate to a single shared branch (trunk/main) via short lived branches, typically within a day. Designed to minimize merge conflict accumulation.

feature flag / feature toggle: A configuration switch (usually checked at runtime) that enables or disables a feature without a code deployment. Allows incomplete feature code to exist in main without being active in production.

merge commit: A commit with two parents, produced by. Records the topology of branch development in the DAG.

squash merge: An integration strategy where all commits from a branch are collapsed into one new commit on the target branch. Produces a clean linear main but discards intermediate commit history.

rebase + fast forward: An integration strategy where branch commits are replanted on top of current main (rewriting SHAs), then main fast forwards. Produces a linear history without a merge commit.

protected branch: A branch configured at the platform level (GitHub, GitLab, etc.) to require PR, CI, and/or approval before any merge, and to disallow direct or force pushes.

required status check: A CI result (test suite, linter, security scan) that must pass before a merge is allowed. Enforced by the platform, not by convention.

Conventional Commits: A specification for commit message format that structures messages as, enabling automated changelog generation and semantic version bumping.

hook manager: A tool (Husky, Lefthook, and others, verify current options) that manages Git hooks as part of the repository, automatically installing them for all team members on clone.

force with lease: A push flag  that overwrites a remote branch only if it matches the state you last fetched, preventing accidental overwrite of a colleague's commits.

Gitflow: A branching model using long lived main, develop, and branches, designed for versioned software with scheduled release cycles.

GitHub Flow: An informal name for a simplified model using only main and short lived feature branches integrated via PR, appropriate for continuous deployment.

linear history: A commit graph where every commit on main has exactly one parent, no merge commits visible. Produced by rebase + fast forward or squash merging.

DAG (directed acyclic graph): The underlying data structure of Git history. Commits point to parents; the graph is directed (parent becomes child is not bidirectional) and acyclic (no commit is its own ancestor). Introduced in rung 4.

reflog: A local log of every HEAD movement in your clone. The safety net for recovery operations. Not replicated to the remote. Covered in rung 8.

Going Deeper.

What to study next:
Platform specific features: GitHub, GitLab, and Bitbucket each have specific implementations of branch protection, merge queue, auto merge, and CODEOWNERS files. Read your platform's current documentation, these features evolve quickly.
Merge queues: Some platforms offer a merge queue that serializes PRs and runs CI against the merged result before updating main. This solves the "branch was green in isolation, fails against current main" problem without requiring "branch must be up to date" (which causes rebase churn). If your team hits this problem frequently, investigate merge queues.
Semantic release automation: Tools that read Conventional Commits from your history and automatically compute version numbers, generate changelogs, and publish releases. Once your commit convention is enforced, this is a natural next step.
Monorepo tooling: Large organizations often consolidate multiple services into a single repository (monorepo). Tools like Nx, Turborepo, Bazel, and others (verify current landscape) add build system awareness to the Git model, running CI only for the packages affected by a given PR. The Git model is the same; the CI configuration is more complex.
DORA metrics: The DevOps Research and Assessment metrics (deployment frequency, lead time for changes, change failure rate, time to restore service) give you a quantitative way to measure whether your workflow is actually improving or harming delivery. If you want to make the case to leadership that your workflow changes are working, learn to measure these.

Bridge to what comes after this curriculum:

You have now traveled from "what is a commit?" to "how does a staff engineer set version control policy for a team?" The next domain is not Git specific: it is the broader craft of platform engineering, CI/CD pipeline design, infrastructure as code, deployment strategies (blue green, canary, feature flags at the infrastructure level), and the observability practices that make frequent deployment safe. Git is the foundation; the building on top of it is a delivery platform. The same principle applies: understand the model deeply, then design the system from first principles for your specific team's constraints.

This lesson is part of the "Git, Version Control Deeply" series. Previous: L09, Rewriting History Safely, Plus Bisect, Hooks, and Submodules.


Part 15. Debug.

Git, Version Control Deeply: Debugging at Staff Level.
A playbook for the moments when the repository itself is the problem, history looks impossible, work has vanished, or a merge produced something nobody wrote, and staying calm is a technique, not a temperament.

Debugging Git is not like debugging code. There is no running process to attach to; the "bug" is a state, a configuration of refs, objects, and working tree files that got there through a sequence of operations, at least one of which surprised someone. The whole discipline is reconstructing that sequence and recovering the state you wanted. This page assumes you own the concepts ladder: pointers move (Rung 3), the object store is content addressed and durable (Rung 4, Rung 8), and the tools page is your instrument panel. Here we cover how Git states go wrong, and how a staff engineer corners each failure.

How this layer fails.

Git's failure modes are specific, and naming them is half the cure. The characteristic ones:
Lost tip failures. A branch pointer moved and the old tip is no longer reachable by any name, a, a rebase that dropped commits, a branch deleted before its work was merged, a force push that overwrote the remote. The work is almost always still in the object store; it just has no name pointing at it (Rung 8).
Wrong state commits. The commit captured the wrong set of changes, because the author misjudged what was staged versus unstaged (Rung 1). The classic shapes: a secret or a debug line rode in unnoticed; a "fix" commit is actually empty because the change was never staged; a giant commit bundled three unrelated things because nothing was reviewed before sealing.
Merge and rebase surprises. History has the wrong shape or the wrong content. A fast forward happened when a merge commit was wanted, or vice versa. A rebase silently dropped a commit, or duplicated one, or reintroduced a bug that a later commit had fixed by replaying commits in an order that undid the fix. A conflict was resolved by picking one whole side, silently discarding the other side's legitimate change.
Detached HEAD orphans. Work was committed while HEAD pointed at a hash instead of a branch (Rung 3), then a checkout moved HEAD away and the commits became unreachable, a lost tip failure with a specific, avoidable cause.
Line ending and filter drift. Files show as modified with no visible content change, because of line ending normalization, a clean/smudge filter, or file mode bits differing between machines. The diff is "empty" to the eye but real to Git.
Distributed view divergence. Your local refs, your remote tracking refs, and the actual remote disagree because a fetch is stale or someone rewrote shared history. You are debugging a snapshot of a snapshot and reasoning off data that is already out of date.
Corruption and pack failures. Rare, but real: a truncated object, a bad pack, a repo that fsck complains about. This is the one failure mode where the object store itself, not your operations, is the suspect.

The triage sequence.

The first fifteen minutes are about not making it worse, and the order is deliberate.

First: stop moving pointers. The instant something looks wrong, resist the reflex to "fix" it with another command. Every reset, checkout, or rebase you fire in a panic writes new reflog entries, can move you further from the recoverable state, and, worst case, can trigger conditions that make lost objects prunable. The first move is to freeze and observe. This is the single highest leverage habit in Git debugging: the damage is usually done by the second mistake, not the first.

Second: read and. Establish the ground facts before theorizing. Status tells you what state the working tree and index are in right now (Rung 1); the graph log tells you the shape of recent history and where your refs point relative to each other (Rung 2). You are answering: where is HEAD, where is the branch, where is the remote tracking ref, and are they where I expect? Most "impossible" states resolve the moment you can see the topology instead of imagining it.

Third: read. If anything is missing or a pointer moved unexpectedly, the reflog is the timeline of how it moved (Rung 8). You are looking for the from hash of the operation that lost the work, that hash is your recovery anchor. Reading the reflog before acting means your first corrective action can be the right one: point a new branch at the good hash, rather than blindly trying to reverse operations.

The logic of this order: observe before touching, understand the current state before the history that produced it, and locate the recovery anchor before attempting any recovery. Each step constrains the next so you never act on a guess.

Localizing the fault.

Bisection is the core skill, and in Git it takes two distinct forms.

Bisecting behavior across commits. When a regression is testable but you don't know which commit caused it, binary searches the range for the transition point (Rung 9). The way you cut the search space in half is by handing bisect a deterministic test, the entire method collapses if the test is flaky, because one wrong verdict sends the search down the wrong half. So the real localization work is upstream: build the cheapest reproduction you trust, mark the known good and known bad endpoints tightly (a wide range wastes steps; a range that doesn't actually bracket the change gives a garbage answer), and let the O(log n) search do what linear reading can't.

Bisecting content within a commit. When you know the offending commit but not the offending change inside it, cut the search space differently: use the pickaxe  to find where a specific string entered or left history, or to isolate one line range's evolution. Diff against the merge base rather than the tip to strip away unrelated drift. To localize which of your own changes broke something before you commit, stage changes in halves and diff, you are bisecting your working tree by hand.

Bisecting which side of a merge. When a merge produced a wrong result, diff each parent against the merge base separately (Rung 6). This partitions the change into "what ours did" and "what theirs did," and the fault almost always lives cleanly in one partition or in the interaction the resolution mishandled.

The through line: every Git localization is about finding an axis, commits, lines, sides, staged vs unstaged, along which you can cut the suspect space in half with one cheap observation.

The hard bugs.

1. The vanished branch after a bad rebase. A rebase drops or reorders commits and the pre rebase tip is unreachable; the developer's instinct, rebase again to fix it, buries the anchor deeper. How a staff engineer corners it: freeze immediately, read the branch's own reflog (not just HEAD's) to find the exact pre rebase hash, and point a fresh branch at it. The rewritten branch is left untouched as evidence; recovery is additive. between the two then shows precisely what the bad rebase did wrong.

2. The "it works on my machine" phantom diff. A file shows as modified everywhere but the content looks identical, and it re dirties itself after every checkout. This is almost always line ending normalization, a clean/smudge filter, or a mode bit, not content (Rung 4: the blob hashes differ even though the text looks the same). Corner it by comparing the actual blob content, confirming the difference is invisible whitespace or mode, and fixing it at the attributes layer so every machine normalizes identically, rather than committing the churn over and over.

3. The reintroduced bug after a rebase or cherry pick. A bug that was fixed reappears because replaying commits reordered a fix behind the code it fixed, or a cherry pick pulled a commit without its dependency. The nightmare is that looks clean, every commit is present, just in an order that undoes the intent. Corner it by bisecting for the behavior (the graph won't show you the problem, but a test will) and by reading the replayed range against its base to see the effective net change, not the per commit story.

4. The force push that ate a teammate's work. Someone rewrote shared history and pushed over commits that existed only on the remote and on a collaborator's machine. Your reflog can't help, it never saw those commits. Corner it by finding any surviving pointer: the collaborator's local reflog, a CI checkout, an open PR's recorded head, the remote's own reflog if you administer it. The lesson lands after: this is precisely the failure exists to prevent, because the lease refuses the push when the remote holds commits you haven't fetched (Rung 9).

5. The detached HEAD orphan. Commits made in a detached HEAD state (Rung 3) become unreachable the moment HEAD moves to a branch, because no ref was ever created to hold them. They look permanently gone. Corner it through the reflog while the entries survive, or through fsck's report of dangling commits if the reflog has aged out, then give the recovered tip a name immediately, which is the step that was missing in the first place.

False trails.

These symptoms reliably point people at the wrong cause:
"My commits are gone" becomes history is corrupted. Almost never. Unreachable is not deleted (Rung 8). The commits are in the object store with no name pointing at them; the fix is a ref, not a rebuild. Chasing "corruption" wastes the recovery window.
"The merge changed a file nobody touched" becomes merge is buggy. Usually it's a fast forward vs. true merge confusion, or a resolution that took one whole side. The merge did exactly what its inputs specified; the surprise is in the inputs or the resolution, not the algorithm (Rung 6).
" says Alice broke this line" becomes Alice broke it. Blame attributes the last commit to touch the line, which is frequently a whitespace reformat, a mass rename, or a rebase that reassigned authorship, not the change that introduced the behavior. Confirm with on the actual logic before pointing at a person (Rung 2: author and committer can differ, and replayed commits carry forward original authorship in confusing ways).
"The file keeps showing as modified" becomes something is re editing it. It's line endings or a filter, not a gremlin. The diff being invisible is the tell.
"The remote is missing my push" becomes the push failed silently. Often your remote tracking ref is just stale, you're reading an old snapshot. Fetch before you diagnose; you may be debugging data that was already out of date when you started.
"Bisect blamed this innocent looking commit" becomes bisect is wrong. Bisect found where the test result flipped, which can be where a latent bug woke up, not where it was written, and a flaky test can produce a confidently wrong answer. Distrust the result if the accused commit has no plausible connection; re run with a more deterministic reproduction.

When to stop debugging.

Root causing a repository problem is satisfying, but it is not always the priority, and knowing when to switch from understanding to stabilizing is a staff level judgment.

Mitigate first when the recovery window is closing. Git's recoverability depends on unreachable objects surviving until garbage collection (Rung 8). If there is any risk that a gc, a prune, or a clone and replace could destroy the objects you need, stop investigating and capture them first: create branches or tags pointing at every hash you might want, before you understand exactly what happened. You can analyze a named commit at leisure; you cannot analyze one that's been pruned. Naming is cheap; loss is permanent.

Roll back first when others are blocked. If a bad shared history rewrite or a broken main is blocking a team, restore a known good state before you finish the forensics. On shared history the safe stabilizer is usually to add a corrective commit or restore the previous tip under a new name rather than to rewrite again, a second rewrite compounds the divergence for everyone who already fetched the first one.

Preserve evidence while you stabilize. The staff move is that stabilizing and investigating are not in conflict if you sequence them right. Before any corrective action, tag or branch the broken state so it stays reachable, the reflog is your private record but a tag is a durable, shareable one. Then stabilize. The broken state sits frozen and named, available for the post incident analysis, while the team is unblocked. You never have to choose between fixing it now and understanding it later, as long as you name the evidence before you touch it.

The signal to stop root causing: when the marginal minute spent understanding why costs more, in blocked teammates or in recovery window risk, than the value of the answer. Capture, stabilize, then investigate from a position of safety.

See also.
Tools, the instrument panel
Concepts ladder, the mental models these moves rest on
Git workflow, team conventions and integration policy
Debugging, the general discipline of systematic fault finding
Incident response, stabilize first judgment beyond the repo


Part 16. Tools.

Git, Version Control Deeply: Tools.
The staff engineer's instrument panel for reading, rescuing, and reasoning about repository state, not the tutorial subset, the incident subset.

Most Git tutorials teach you the six commands that get code from your laptop to a remote. This page is about the other Git, the diagnostic layer you reach for when the six commands have already gone wrong, when history looks impossible, when someone force pushed over an afternoon of work, or when you need to prove which commit turned the build red. Everything here builds on the concepts ladder: a branch is a movable pointer (Rung 3), commits form a content addressed DAG (Rung 4), and objects survive until garbage collection (Rung 8). Own those and these tools stop being incantations and start being instruments you read.

The toolbox at a glance.

Core tools, deeply., the flight recorder.

What it is. A local only, append only journal (stored under ) of every position HEAD and each branch ref has held, with the from hash, to hash, and a note of the operation that moved it. It is not part of history and never leaves your machine.

How a staff engineer actually uses it. The tutorial framing is "undo a mistake." The staff framing is: the reflog is the only record of the intent of your recent operations, and it is the entry point to every commit that is no longer reachable by a branch. When work "vanishes" after a reset, rebase, or a checkout that discarded commits, you do not panic, you read the reflog to find the hash HEAD held before the destructive step, because that commit still exists in the object store (Rung 8). You can reflog a specific ref, not just HEAD, which lets you see exactly how a branch pointer walked during a rebase. The reflog is also how you tell an intentional reset from an accidental one after the fact, the operation labels are right there.

One power move. When a rebase or reset has scrambled things, find the pre operation commit in the reflog and create a new branch pointing straight at that hash. You recover by naming the lost tip, not by trying to reverse each step, the old good state becomes reachable again the instant a ref points to it.

Its blind spot. The reflog is local and time bounded. It knows nothing about what happened on a teammate's machine or on the remote, and its entries expire (unreachable ones sooner than reachable ones) and vanish entirely once garbage collection prunes them. If someone force pushed over your work and you never fetched their old tip, your reflog can't recover their lost commit, you need theirs, or the remote's, or fsck., the history reader.

What it is. A configurable walk of the commit DAG backward from a starting ref.

How a staff engineer actually uses it. Bare is nearly useless under pressure; the value is in the projections. renders the DAG shape so you can distinguish a merge from a linear run by eye (Rung 2's handle), the moment you can see topology, "why is this commit here?" often answers itself. shows which files each commit touched, so you can find the commit that first introduced a file or a directory. The pickaxe  finds commits that changed the number of occurrences of a string, the fastest way to answer "when did this config key first appear?" without reading every diff. follows the history of a single line range in a single file, which is how you trace a specific function's evolution. And A.B range notation lets you ask "what is on B that isn't on A?", the exact question behind "what does this PR actually add?"

One power move. Combine the pickaxe with a path filter to pin the birth of a bug to a change in one symbol: ask for commits that changed the count of a specific function name, restricted to the file it lives in. You often land on the introducing commit in one query, before you ever open bisect.

Its blind spot. shows you what is recorded, filtered through whatever traversal options you gave it, and those options can hide things. A default log won't show commits unreachable from your start point (the ones only the reflog or fsck can find), and simplification can collapse merge parents so a change appears to come from a merge commit when it really rode in on a side branch. Log tells you the recorded story; it does not tell you the story was rewritten., the change lens.

What it is. A comparison between any two of Git's four states: working tree, index, a commit, or the merge conflict stages.

How a staff engineer actually uses it. The discipline is knowing which two things you are comparing, because the default changes with context. Plain is working tree vs index, your unstaged changes. (a.k.a. ) is index vs HEAD, what a commit right now would capture. A.B compares two commits. Confusing these is the root of "I committed the wrong thing." Staff engineers also lean on for prose and config files where line diffs are noise, and on comparing against the merge base rather than the branch tip when reviewing, because diffing against the tip includes unrelated changes that landed on main while the branch was open.

One power move. Before resolving a conflict, diff each side against the merge base separately. Instead of staring at three way conflict markers and guessing, you see exactly what ours changed and what theirs changed relative to the common ancestor (Rung 6), resolution becomes a deliberate merge of two known intents, not a coin flip.

Its blind spot. Diff is line oriented and content only. It cannot see a move plus edit as a move (a function relocated and lightly changed reads as a big delete and a big add), it says nothing about why a change was made, and it is blind to changes in file mode, submodule pointers, or history shape unless you specifically ask. A clean diff between two commits does not mean the path between them was clean., the regression finder.

What it is. An automated binary search across a commit range for the transition point where a testable property flips.

How a staff engineer actually uses it. The naive use is manual: mark good, mark bad, click through. The staff use is scripted, you hand bisect a command that returns success or failure, and it drives the whole search unattended, landing on the first bad commit in O(log n) steps (Rung 9). The real skill is upstream of the mechanics: designing a cheap, deterministic test that reproduces the regression reliably. A flaky test poisons a bisect, one false result sends the search down the wrong half and the answer it hands you is confidently wrong. So you invest first in a reproduction you trust, then let bisect do the O(log n) work no human should do by hand.

One power move. When some commits in the range can't even be tested (they don't build, they're unrelated infra churn), mark them skippable so bisect routes around them instead of forcing a good/bad verdict you can't honestly give. You keep the search valid across a messy stretch of history.

Its blind spot. Bisect finds the commit where a test result changed, which is not always the commit where the bug was written. A latent bug can sit dormant for fifty commits until an unrelated change wakes it; bisect will hand you the waker, not the author. It also assumes monotonicity: that history is cleanly "good, then bad." A bug that comes and goes (a flapping race, an environmental dependency) breaks that assumption and bisect's result is meaningless., ground truth from the object store.

What they are. Plumbing commands (Rung 5) that read the raw object database directly: prints any object's type and content by hash, lists a tree object's entries, resolves any ref or shorthand into the concrete hash it points to.

How a staff engineer actually uses them. These are what you reach for when porcelain is lying to you, when and disagree with reality, when a ref seems to point somewhere impossible, when you suspect a corrupted or mispacked object. is the truth serum: it turns HEAD, or a stash entry into the exact 40 character hash, so you can prove what a name actually resolves to rather than what you assume. walks you from a commit to its tree to its blobs by hand (Rung 4's handle), which is how you confirm that two branches genuinely share a tree, or that a "duplicate" file is content identical and therefore stored once.

One power move. When you suspect a name and a hash have drifted apart, a branch that "should" be at a commit but behaves as if it isn't, resolve both sides with and compare the raw hashes. Names lie; content addressed hashes cannot. This collapses an hour of confusion into one comparison.

Its blind spot. Plumbing shows you the object store as it is, with zero interpretation and zero ergonomics. It won't tell you whether a state is desirable, won't reconstruct intent, and gives you no safety rails, you can read anything but you're on your own to know what it means. It is a microscope, not a map.

Choosing under pressure.

"Something I had is gone." Reflog first, always. Before you try to reconstruct or re do the lost work, find the hash HEAD held before the destructive operation and point a new branch at it. Only if the reflog has been pruned do you escalate to fsck for dangling commits. Do not start editing; start locating.

"The build broke and I don't know which change did it." If you can eyeball a short suspect range, plus targeted on candidates is faster. If the range is long or the cause is non obvious, write the cheapest reliable reproduction you can and hand it to, the binary search beats linear reading past roughly a dozen commits.

"This merge/rebase result looks wrong." Diff against the merge base, not the tip, to separate what each side actually changed from unrelated drift. If a branch was force pushed and you want to know how the rewrite differs from the version you reviewed, reach for, it aligns the old and new commit series and shows you what the rewrite really moved.

"A ref or history looks impossible." Drop to plumbing. to resolve names to hashes, to read what those hashes actually contain. When porcelain and reality disagree, the object store is the tiebreaker and it never lies.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation, the recoverability of a repo is decided by choices made long before anything goes wrong. Configure these while things are calm:
Understand your garbage collection and reflog expiry window before you need it. Recovery (Rung 8) works only because unreachable objects survive until GC prunes them, and the reflog only reaches back as far as its expiry allows. Know your defaults, and know that an aggressive manual gc or prune can destroy the very objects the reflog would have rescued. The staff instinct is to hesitate before pruning, because pruning is the one routine operation that turns a recoverable mistake into a permanent loss.
Default your pushes to the leased, safe form. Force pushing is sometimes necessary after a legitimate rewrite, but the unconditional form silently overwrites commits you never fetched. Make your reflex (and consider configuring the safer push behavior as your default), so a force push refuses when the remote has moved under you, protecting collaborators' work by default rather than by memory (Rung 9).
Turn on rerere so conflict resolutions are remembered. If you rebase or replay a branch repeatedly, Git can record how you resolved each conflict and replay that resolution automatically next time the same conflict recurs. Enabling this before a long lived branch's painful rebase turns the second, third, and fourth attempts from re litigation into a formality.
Encode team agreements in hooks and platform guardrails, not in memory. Commit message format, pre push checks, protected branches, and required status checks (Rung 10) are the difference between hygiene that holds under deadline pressure and hygiene that evaporates the moment someone is in a hurry. Install them once; they enforce themselves forever.
Make history readable at write time. Atomic commits, imperative mood messages, and no broken state commits are not aesthetics, they are what make bisect, blame, and work when you finally need them. A history written carelessly is a diagnostic tool you disabled in advance. Every tool on this page pays you back in proportion to the hygiene you invested before the incident.

See also: Debugging at staff level the concepts ladder the dictionary.


Part 17. Dictionary.

Git, Version Control Deeply: Dictionary.

Exhaustive, alphabetically sorted glossary of Git terms of art. Every entry uses plain language with a brief example where it aids understanding. Terms marked (verify current docs) contain qualitative guidance; do not rely on specific version numbers or limits without checking official Git documentation.

A.

Amend
Replacing the most recent commit with a new one that incorporates staged changes and/or a new message. Under the hood, creates a brand new commit object with a different SHA, discarding the old one from the branch tip. Only amend commits that have not yet been pushed to a shared remote, or you force others to reconcile diverged history.

Ancestry / parent pointer
Every commit object stores the SHA of its parent commit (or two parents for a merge commit). Following these pointers backward from any commit traces its full ancestry. The root commit is the only commit with no parent.

Annotated tag
A full Git object stored in the object database, containing the tagger's name, email, date, an optional GPG signature, and a tagging message, distinct from the commit it points to. Created with. Prefer annotated tags for releases because they carry metadata and are transferred by.

B.

Bare repository
A Git repository that contains only the object database and refs, no working directory. Bare repos are the standard form for server side remotes. You push to and fetch from them but never check out files directly into them.

Bisect
A built in binary search  that helps locate the commit that introduced a bug. You mark one commit as "good" and another as "bad"; Git checks out the midpoint, you test, and report good/bad until the first bad commit is isolated. can automate this.

Blob
The Git object type that stores raw file content, no filename, no permissions. Git derives the blob's SHA from the content itself, so two files with identical content share one blob. Blobs are the leaves of Git's content tree.

C.

cat file
The plumbing command that reads raw Git objects from the object database. prints the object type; pretty prints the content. Essential for inspecting blobs, trees, commits, and tags at the storage level.

Cherry pick
Applying the diff introduced by an existing commit onto the current branch as a new commit. produces a new commit with a new SHA even if the content change is identical. Useful for backporting a bug fix to a release branch without merging the entire feature branch.

Client side hook
A script in that Git runs automatically at specific points in the local workflow, and others. Client side hooks are not transferred on clone, so teams typically use a hook manager (e.g., Husky) to distribute them. They can abort operations by exiting non zero (where supported).

Commit object
A Git object that records: a pointer to the root tree object of the snapshot, zero or more parent commit SHAs, author and committer identity with timestamps, and the commit message. The commit object's SHA is the identifier most users interact with daily. It is the stable "name" for a project snapshot.

Commit range (A.B)
The notation A.B means "all commits reachable from B that are not reachable from A", i.e., commits on B's ancestry that come after the common ancestor with A. Useful in, and. The triple dot A.B means commits reachable from either but not both (symmetric difference).

Conflict markers
Text Git inserts into a file when an automatic merge cannot resolve differing changes to the same lines. The markers are, and, delimiting your changes, the divider, and the incoming changes respectively. You resolve conflicts by editing the file to the desired state and removing all markers before staging.

Content addressed storage
Git's storage model: every object is named by the SHA hash of its content. Looking up a SHA always returns exactly the content that produced that hash. This makes accidental corruption detectable and deduplication automatic, store the same content once, reference it many times.

D.

Detached HEAD
The state where HEAD points directly to a commit SHA rather than to a branch ref. You enter detached HEAD with. Commits made in this state are reachable only via the reflog or by creating a branch; they become candidates for garbage collection once HEAD moves away.

Directed acyclic graph (DAG)
The mathematical structure of Git's commit history. Each commit is a node; each parent pointer is a directed edge from child to parent. "Acyclic" means you can never follow edges in a loop, a commit cannot be its own ancestor. Branches, merges, and rebases are all transformations of this graph.

F.

Fast forward merge
A merge where Git simply moves the target branch pointer forward to the tip of the source branch, because the target is a direct ancestor of the source, no diverged history, no merge commit needed. forces a merge commit even when a fast forward is possible, preserving explicit branch history.

Feature branch
A short or medium lived branch created to isolate work on a specific feature or fix from the main integration branch. When done, the branch is merged or rebased into the target branch and often deleted. The pattern keeps main/trunk stable and enables parallel work.

FETCH HEAD
A special ref  written after every. It records the SHA(s) of the remote branch tips that were fetched, along with the remote and branch names. uses FETCH HEAD internally to know what to merge or rebase after a fetch.

Fetch vs pull
downloads objects and updates remote tracking refs without touching your working directory or current branch. is shorthand for followed by an integration step (merge or rebase) that updates your current branch. Fetch is safer for inspecting incoming changes before integrating them.

Fixup
A special squash variant used in interactive rebase. creates a commit whose message is prefixed; during a subsequent, Git automatically folds it into its target commit and discards its message. Cleaner than manual squashing because the intent is encoded in the commit message.

Force push
Pushing a branch to a remote in a way that overwrites the remote's tip even if it is not a fast forward. Force pushing rewrites shared history, which forces collaborators to reconcile diverged branches. Prefer or protect critical branches entirely.

Force with lease
A safer alternative to: aborts the push if the remote ref has moved since your last fetch, meaning someone else pushed in the meantime. It protects against accidentally overwriting others' work while still allowing you to overwrite your own previously pushed commits.

G.

Garbage collection (gc)
The process  that compresses loose objects into packfiles, removes unreachable objects older than a configurable expiry window, and prunes stale remote tracking refs. Git runs a lightweight gc automatically after certain operations. Unreachable objects (e.g., from a hard reset) are retained until gc prunes them, giving a safety window for recovery via the reflog.

H.

HEAD
A symbolic ref stored in that points to the currently checked out branch (or directly to a commit in detached HEAD state). HEAD determines what your working directory reflects and what becomes the parent of your next commit. Moving HEAD via checkout or reset is how you navigate history.

I.

Interactive rebase
opens an editor listing commits between and HEAD, one per line, each preceded by an action keyword: pick, reword, edit, squash, fixup, drop, and others. You rearrange, combine, or delete commits before Git replays them, rewriting history. Powerful for cleaning up a branch before merging.

L.

Lightweight tag
A plain pointer to a commit object, just a ref stored in with no associated tag object in the database. Created with. Lightweight tags carry no metadata (no tagger, no message, no signature) and are not always transferred by default on fetch. Use annotated tags for releases.

ls tree
The plumbing command that lists the contents of a tree object: each entry's mode, object type (blob or tree), SHA, and filename. Analogous to but operates on Git's internal storage rather than the filesystem.

M.

Merge base
The most recent common ancestor commit shared by two branches. Git uses the merge base as the starting point for a three way merge: it compares each branch's tip against the base to determine what changed on each side. prints the SHA.

Merge commit
A commit with two (or more) parent pointers, produced when Git merges two diverged branches and creates a new snapshot that joins both histories. The merge commit's first parent is the branch you were on; the second is the branch you merged in. It marks the convergence point in the DAG.

O.

Object database
The content addressed store inside where Git keeps all blobs, trees, commits, and tag objects. Objects are stored as zlib compressed files named by their SHA hash, organized into subdirectories by the first two hex characters of the hash, or compacted into packfiles. Everything in Git's history is retrievable from the object database by SHA.

ORIG HEAD
A ref written by potentially destructive operations, merge, rebase, reset, that records where HEAD was before the operation began. is a quick undo after a bad merge or rebase. Overwritten on each such operation, so it only saves the most recent previous position.

P.

Packed refs
A single file  that stores many refs as text lines instead of individual files under. Git uses packed refs to reduce filesystem overhead in repositories with many branches or tags. Reading a ref checks the per file refs first, then falls back to packed refs.

Plumbing command
Low level Git commands that operate directly on the object database and refs, and similar. Designed for scripting; their output is stable and machine readable. Contrasted with porcelain commands.

Porcelain command
High level Git commands designed for human interaction, and friends. Their output may change between Git versions and is not guaranteed to be stable for scripting. Contrasted with plumbing commands.

Protected branch
A branch configuration on a remote hosting platform (GitHub, GitLab, Bitbucket, etc.) that enforces rules: require pull request reviews, pass status checks, disallow force pushes, or restrict who can push. The rules are enforced server side and are independent of client side hooks.

Pull request (PR)
A hosting platform feature (not a core Git concept) that proposes merging one branch into another, provides a space for code review, runs CI checks, and records discussion. On GitHub it is called a pull request; on GitLab, a merge request. Closing a PR typically performs a merge, squash merge, or rebase depending on repository settings.

R.

Rebase
Replaying commits from one branch on top of another base commit, rewriting each commit's SHA in the process. takes the commits on your current branch that diverge from main and replays them one by one on top of main's tip, producing a linear history. Rewriting published commits requires force pushing and coordinating with collaborators.

Ref
A human readable name that resolves to a commit SHA. Refs live under (branches in, tags in, remote tracking refs in ). A ref is just a file containing a SHA, but it is the stable, memorable handle users use instead of raw hashes.

Reflog
A local, time ordered log of where HEAD and branch tips have pointed, stored in. The reflog captures positions that are no longer reachable in the commit graph, after a reset, rebase, or checkout. lets you find and recover commits that appear "lost." Entries expire after a configurable period (check gc.reflogExpire in docs).

Refspec
A pattern that maps remote refs to local refs, written as. For example, tells Git where fetched remote branches land locally. Refspecs are listed in under and can be customized to fetch or push only specific branches.

Remote tracking branch
A local read only ref (e.g., ) that records the last known state of a branch on a remote. Updated by. You cannot commit to a remote tracking branch directly; you merge or rebase your local branch against it. They serve as a local cache of the remote's state.

Reset hard
Moves the current branch tip to the specified commit AND updates the staging area (index) and working directory to match. All uncommitted changes and any commits between old HEAD and the target are discarded from your working tree. Recoverable via reflog within the expiry window, but dangerous for shared branches.

Reset mixed
Moves the current branch tip to the specified commit AND resets the staging area to match, but leaves the working directory untouched. Unstages changes without discarding them from disk. The default mode when no flag is given to.

Reset soft
Moves only the branch tip to the specified commit; the staging area and working directory are left exactly as they were. All changes from the commits you "undid" remain staged, ready to be recommitted. Useful for collapsing the last few commits into one.

Rev parse
The plumbing command that resolves any ref, expression, or shorthand to a full 40 character SHA. prints the current commit; prints three commits before the tip of main. Invaluable in scripts that need canonical SHAs.

S.

Server side hook
A script on the remote Git server that runs during push operations, update, and. Unlike client side hooks, server side hooks are always executed for every push regardless of client configuration. and update can reject pushes by exiting non zero; is used for deployment or notification after a successful push.

SHA hash
The SHA 1 (historically) or SHA 256 (in newer repositories; verify current Git docs for the sha256 object format) digest used to name every Git object. The hash is computed from the object's type, size, and content. Even a single character change produces a completely different hash, making accidental collisions astronomically unlikely and corruption detectable. Users typically work with the first 7, 12 hex characters as an abbreviation.

Squash
Combining multiple commits into a single commit. During interactive rebase, changing a commit's action to squash (or s) merges its changes into the preceding commit and concatenates messages; fixup does the same but discards the message. A "squash merge" on a hosting platform collapses an entire branch into one commit before merging it into the target branch.

Squash merge
A merge strategy offered by hosting platforms that compresses all commits on a feature branch into a single new commit on the target branch. The result is a linear, clean main branch history at the cost of losing individual commit granularity. The original branch commits remain in the object database but are not reachable from the target branch's history.

Stash
saves your uncommitted changes (tracked files by default; use for untracked) to a temporary stack like storage, then restores your working directory to HEAD. re applies the most recent stash and removes it from the stack; re applies without removing. Each stash entry is stored as a special commit object in the reflog.

Submodule
A mechanism for embedding one Git repository inside another at a fixed commit. The outer (superproject) repository stores a file with the submodule path and URL, plus a special "gitlink" tree entry recording the exact SHA the submodule should be at. Submodule state is not automatically updated on pull, you must run. Suitable when you need strict version pinning of a dependency.

Subtree
An alternative to submodules  that merges a foreign repository's history directly into a subdirectory of the host repository. No extra metadata files or two step workflows are needed for collaborators, the subtree looks like regular files. Trade off: the host history grows with the foreign history, and keeping the subtree in sync requires explicit push/pull subtree commands.

Symbolic ref
A ref that points to another ref rather than directly to a SHA. The canonical example is HEAD, which contains rather than a raw commit SHA when a branch is checked out. reads or writes these. Symbolic refs enable HEAD to "follow" a branch as new commits are made.

T.

Three way merge
The standard algorithm for merging two diverged branches. Git identifies the merge base (common ancestor), then computes diffs from base to each tip. Lines changed on only one side are applied automatically; lines changed on both sides in conflicting ways produce conflict markers. Named "three way" because it consults three snapshots: base, ours, theirs.

Tree object
A Git object that represents a directory snapshot. Each entry in a tree records: file mode (regular file, executable, symlink, or subdirectory), object type (blob or tree), SHA, and name. Trees reference blobs for files and other trees for subdirectories, forming the full directory hierarchy of a commit.

Trunk based development
A branching strategy where all developers commit directly to one shared branch (trunk/main), or use very short lived feature branches (hours to a day or two) that integrate frequently. Continuous integration and feature flags substitute for long lived branches. Reduces merge complexity at the cost of requiring strong CI discipline.

U.

Upstream / tracking branch
The remote branch that a local branch is configured to track, stored as and in. When set, and all know which remote branch to compare against without explicit arguments. Set with or via the flag on push.

W.

Working directory
The files Git has checked out onto your filesystem, the actual directory you edit. Git tracks differences between the working directory, the staging area, and the HEAD commit. Files in the working directory can be untracked, modified (tracked but not staged), staged, or clean (matching HEAD).

Appendix: Quick Reference Summary Table.
