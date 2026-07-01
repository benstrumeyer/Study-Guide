# Commits as a Chain: History, Identity, and Authorship
> **History is a linked list, not a log file**: every commit points to its parent, forming a chain you can traverse by hash, range, or graph.

**Tier:** Beginner  ·  **Lesson handle:** Take a real project history and produce an annotated `git log --graph --oneline` reading that traces parent links by hash, identifies a merge vs. a linear stretch by eye, and explains why two commits with identical content can have different hashes.

---

## Intuition

Imagine a chain of paper receipts stapled together. The newest receipt is on top. Each receipt has:

- the date and time it was written
- the name of the person who wrote it
- a short description of the transaction
- a unique serial number printed at the top
- the serial number of the previous receipt stapled beneath it

You can work backward through the whole financial history of a business just by following the serial numbers. If you want "everything from last Tuesday to today," you find Tuesday's receipt and read upward from there. If someone hands you a receipt chain and claims it's authentic, you can verify it: the serial number on each receipt is computed from the content of that receipt plus the serial number it points to. Alter any receipt, and its serial number changes — and every receipt above it would need a new serial number too. The chain self-certifies.

Git commits work exactly this way. A commit is a receipt. Its hash is the serial number. Its parent field is the staple connecting it to the previous receipt. The "date and name" fields are author and committer metadata. The chain self-certifies through cryptographic hashing.

Once that model is in your head, `git log` stops being a flat list of save-points and becomes a navigable graph of causally-linked snapshots. You can ask: "what changed between these two receipts?" or "who wrote this?" or "show me only the receipts from the last week." The chain answers all of those questions naturally.

---

## What's actually happening

### The anatomy of a commit object

Under the hood, a Git commit is a small plaintext record stored in `.git/objects/`. You can print a real one:

```
$ git cat-file -p HEAD
tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
parent a3f1c9e2d4b17832f3a29d1c5a0b7e9d1f2c3a4b
author Jane Smith <jane@example.com> 1718220000 -0500
committer Jane Smith <jane@example.com> 1718220000 -0500

Add login endpoint with rate limiting

Closes #42. Uses token bucket algorithm, limit configurable via
LOGIN_RATE_LIMIT env var, defaults to 10 req/min.
```

Let's walk every field:

**`tree`** — a SHA-1 (or SHA-256 in newer repositories) reference to the root tree object that represents the complete snapshot of the project at this commit. Trees point to blobs (files) and other trees (directories). You learned in L01 that a commit is a snapshot, not a diff — this is the pointer to that snapshot. L04 will dissect the object model fully; for now, know that the hash here uniquely identifies the exact state of every tracked file.

**`parent`** — the hash of the preceding commit. This is the staple. For the very first commit in a repository, this field is absent (there is no preceding receipt). For a merge commit, there are two parent lines — one for each side of the merge. One parent = ordinary commit. Two parents = merge commit. Three or more parents = octopus merge (rare, advanced). The presence and count of parent fields is how you identify commit topology at a glance.

**`author`** — the person who wrote the change. Includes full name, email address, Unix timestamp, and UTC offset. This is the human who sat down and produced the patch.

**`committer`** — the person who recorded the commit into the repository. Includes the same four sub-fields. Often identical to author; diverges when someone else integrates your work (a maintainer who applies your emailed patch, a bot that rebases and merges your PR, or you yourself after using `git commit --amend` or `git rebase`).

**Blank line, then message** — the commit message. The first line is the subject (conventionally under 72 characters, imperative mood). A blank line separates it from the body, which can be as long as needed. The subject is what appears in `git log --oneline` and in GitHub PR titles. The body is the interface for future readers who need to understand why the change was made, not just what it does.

### How the hash is computed

The hash of a commit is computed from the full serialized text of the commit object: the tree hash, every parent hash, author line, committer line, and message. This means:

- Change the message → different hash.
- Change the author → different hash.
- Change the timestamp by one second → different hash.
- Change nothing → same hash, every time, on every machine.

This is why two commits with identical content (identical trees) can have different hashes: if the author, committer, timestamp, parent, or message differs in any way, the hash differs. SHA-1 hashes look like `a3f1c9e2d4b17832f3a29d1c5a0b7e9d1f2c3a4b`. In everyday usage you only need the first six to eight characters, enough to be unambiguous in most repositories.

### The chain

Each commit's parent field forms a directed acyclic graph (DAG): directed because every edge points from child to parent (newer to older), acyclic because you can never loop back to an ancestor. In the simple case of a linear history with no branches merged in, the graph is a singly-linked list:

```
A  <--  B  <--  C  <--  D  (HEAD)
```

D's parent is C. C's parent is B. B's parent is A. A has no parent.

When you create a branch and merge it back:

```
A  <--  B  <--  C  <--  E  (merge commit, HEAD)
                ^       /
                |      /
                D  <---
```

E has two parents: C and D. That is what a merge commit is — a commit with two parent pointers, joining two lines of history back into one. Its tree represents the merged state of the project.

### Author vs. committer: when they diverge

You will see author ≠ committer in several common situations:

1. **Email patches** — the Linux kernel workflow: contributors email patches to a mailing list, a maintainer applies them with `git am`. The author is the contributor; the committer is the maintainer.

2. **Rebase** — `git rebase` replays commits onto a new base. The original author and their timestamp are preserved, but a new commit object is created (new parent, possibly new committer). The committer becomes whoever ran the rebase, and the committer timestamp becomes now. This is why after a rebase the hashes change even though the code is identical.

3. **Amend** — `git commit --amend` creates a new commit object with updated content. The committer timestamp and identity update; the author fields are preserved unless you explicitly change them.

4. **GitHub merge buttons** — "squash and merge" produces a new commit authored by the PR author but committed by GitHub's bot identity. "Rebase and merge" preserves authors but uses GitHub as committer.

Understanding this distinction matters when you're auditing history. Author tells you who wrote the code. Committer tells you who put it in the repository. In a CI/CD pipeline that auto-merges, both may differ from who approved it — that's what the commit message trailer `Reviewed-by:` or `Approved-by:` is for.

### Ranges and the `A..B` syntax

Because history is a graph, you can select subsets of it. The most common range operator is `..`:

```
git log A..B
```

This means: "all commits reachable from B that are NOT reachable from A." In linear history, that is simply "everything after A up to and including B." Practically: "what did we add since we cut the release tag?"

```
git log v1.0..HEAD
```

"Show me every commit that landed after we tagged v1.0."

The symmetric difference `A...B` (three dots) means "commits reachable from either A or B, but not both" — useful when comparing branches that have diverged. `git diff A..B` compares the trees at two points; `git log A..B` walks the path between them. Confusingly, for `git diff`, `..` and `...` have almost-opposite semantics to `git log`. When in doubt, use `git log` with `..` (two dots) for "what's new on this side," and `git diff` carefully.

---

## The workflow (copy this)

Follow this procedure in any repository with at least a few commits of history. If you don't have one handy, clone something small (the Git project itself, or any open-source repo with a long history, works well).

**Step 1 — get the one-line graph view**

```bash
git log --oneline --graph --decorate --all
```

`--oneline` collapses each commit to one line: short hash + subject.
`--graph` draws ASCII art showing parent relationships.
`--decorate` shows ref names (branches, tags, HEAD).
`--all` includes all branches, not just the current one.

You will see output like:

```
* 9a3f1c2 (HEAD -> main) Add rate limiting to login endpoint
* 7b2e4d1 Refactor auth middleware
*   5c8a0b3 Merge branch 'feature/signup-flow'
|\
| * 4d7f9e2 Add email confirmation step
| * 3e1a8c5 Scaffold signup controller
* | 2f0d6b4 Fix null pointer in session handler
|/
* 1a9c3d7 (tag: v1.0) Initial release
```

**Step 2 — identify commit types by shape**

- Lines that start with `*` and have no `|` branches flanking them are ordinary commits in a linear stretch.
- Lines with `|\` or `|/` are merge commits: the `*` on those rows has two parents.
- The `(HEAD -> main)` annotation tells you where you are right now.
- `(tag: v1.0)` marks a named tag.

**Step 3 — read a commit in full**

Pick a hash from the graph output — say `5c8a0b3`:

```bash
git show 5c8a0b3
```

Or see only the commit metadata without the diff:

```bash
git log -1 --format=fuller 5c8a0b3
```

`--format=fuller` shows both Author/AuthorDate and Commit/CommitDate separately, which is how you spot rebase or amend.

**Step 4 — check parent links explicitly**

```bash
git log --pretty=format:"%h  parent:%p  %s" --all
```

`%h` = short hash, `%p` = short parent hashes, `%s` = subject. For a merge commit you will see two hashes in the parent column, space-separated. For a root commit, the parent column is blank.

**Step 5 — use a range to isolate work**

Find two reference points — say a tag and HEAD:

```bash
git log v1.0..HEAD --oneline
```

This lists every commit that came after the v1.0 tag. Count them, read the subjects, understand the scope of change since that release.

**Step 6 — check author vs. committer**

```bash
git log --format="%h  A:%an <%ae>  C:%cn <%ce>  %s"
```

`%an/%ae` = author name/email. `%cn/%ce` = committer name/email. Scan for rows where they differ — those are the commits that were rebased, amended, or applied by someone else.

---

## Produce the artifact

Your deliverable is an annotated reading of `git log --graph --oneline` output. Here is a skeleton; fill in the blanks using your own repository's output.

```
ANNOTATED HISTORY READING
Repository: ___________________________
Command run: git log --oneline --graph --decorate --all

--- RAW OUTPUT (paste yours here) ---

* [hash-A] (HEAD -> main) [subject]
* [hash-B] [subject]
*   [hash-C] Merge branch '[branch-name]'
|\
| * [hash-D] [subject]
| * [hash-E] [subject]
* | [hash-F] [subject]
|/
* [hash-G] (tag: v1.0) [subject]

--- ANNOTATIONS ---

[hash-C] is a MERGE COMMIT because:
  - The graph shows a |\  symbol, meaning two parents converge here.
  - Running `git log -1 --pretty=%p [hash-C]` returns TWO hashes:
      [hash-F] and [hash-D]
  - Its tree records the merged state of both lines of work.

[hash-G] through [hash-B] is a LINEAR STRETCH because:
  - Each commit in that range has exactly one parent.
  - The graph shows a single vertical line with no branching.

Hash identity check:
  - I changed the commit message of [hash-B] using `git commit --amend`
    and the resulting hash changed from [old-hash] to [new-hash].
  - This proves the message is an input to the hash computation.

Author != Committer example (if present):
  - [hash-X]: Author=[name], Committer=[name or bot]
  - Reason: [rebase / amend / applied patch / merge bot]

Range exercise:
  - `git log [hash-G]..[hash-A] --oneline` lists [N] commits.
  - These represent all work added after tag v1.0.
```

If your repository is too small to have a merge commit, clone a public repository (`git clone --depth=50 https://github.com/git/git` gives fifty recent commits from the Git project itself, which has abundant merges) and run the commands there.

---

## Pitfalls

### Pitfall 1: Treating the short hash as permanent

Short hashes (the first seven characters) are an abbreviation Git resolves for you. They are not stored anywhere — Git just finds the unique object whose full hash starts with those characters. In a large repository, seven characters may become ambiguous as more objects accumulate. Git will tell you if this happens ("short SHA-1 is ambiguous") and you can use more characters. Never hard-code short hashes in scripts or documentation where they need to remain stable — use a tag or a ref instead.

**Fix:** For anything that needs to be stable, use a tag (`v1.0`) or the full 40-character hash. Short hashes are for humans reading terminal output, not for machines reading config files.

### Pitfall 2: Confusing `git log A..B` with `git diff A..B`

`git log A..B` walks the commit graph. `git diff A..B` compares two tree snapshots and shows a unified diff. They answer different questions. `git log A..B --stat` is often what you want when you're trying to understand what landed in a range: it shows each commit's summary and the files it touched.

**Fix:** When you want "what commits are in this range," use `git log`. When you want "what is the net change between these two points," use `git diff`. They compose: `git log A..B` followed by `git diff A B` gives you both.

### Pitfall 3: Assuming author == committer in CI environments

In repositories using GitHub Actions, Dependabot, or merge queues, many commits will have a bot as the committer. Filtering history by committer email to find "all commits by Jane" will miss commits Jane authored but that were landed by the merge bot.

**Fix:** Filter by author, not committer, when you want to find a person's work. `git log --author="Jane Smith"` searches the author field.

### Pitfall 4: Reading `--graph` output bottom-up

`git log` shows newest commits at the top. The parent links point downward (toward the past). When you see the merge symbol `|\`, the merge commit is above it and the two branches diverge going downward. New readers often try to follow the graph upward (toward the future), which is the wrong direction — commits point to parents, not to children.

**Fix:** Read the graph from top to bottom as "newest to oldest." The arrows in your mental model point from each line toward the line below it.

### Pitfall 5: Thinking `git log --all` shows all commits

`--all` shows all commits reachable from all refs (branches, tags, HEAD). Commits that are no longer reachable from any ref — "dangling commits," typically the result of a reset or a deleted branch — will not appear. They still exist in `.git/objects/` until garbage collected, and you can find them with `git reflog` or `git fsck --lost-found`. L08 covers this recovery mechanism in depth.

**Fix:** If you think you lost a commit, `git reflog` is your first tool, not `git log`.

### Pitfall 6: Writing commit messages as diffs, not decisions

"Changed foo to bar" describes what the diff already shows. The message should answer: why? What constraint drove this change? What would break if this commit were reverted? A commit message is the only place you can put the context that the diff cannot capture.

**Fix:** Write the subject in imperative mood ("Add rate limiting to login endpoint") and use the body to explain the motivation, the trade-offs considered, and any relevant issue or ticket number. Future readers — including you in six months — will thank you.

---

## Terms used

**Commit** — An immutable snapshot of the repository at a moment in time, identified by a cryptographic hash and containing a pointer to a tree, zero or more parent pointers, author metadata, committer metadata, and a message.

**Hash / SHA** — The cryptographic digest (SHA-1 or SHA-256 depending on repository configuration) computed from the full content of a Git object. For a commit, this covers the tree, parents, author, committer, and message. Identical inputs always produce the same hash; any change in input produces a completely different hash.

**Parent pointer** — A field in the commit object that holds the hash of the preceding commit. A root commit has no parent. An ordinary commit has one. A merge commit has two or more.

**Root commit** — The first commit in a repository. It has no parent and is the oldest node in the DAG.

**Merge commit** — A commit with two or more parent pointers. Created by `git merge` when histories are not fast-forwardable. Its tree represents the merged state of the project; its two parents are the tips of the branches that were joined.

**DAG (Directed Acyclic Graph)** — The mathematical structure formed by commits and their parent pointers. Directed because edges point from child to parent. Acyclic because no commit can be its own ancestor.

**Author** — The person who originally wrote the change. Stored with name, email, timestamp, and UTC offset in the commit object.

**Committer** — The person who recorded the commit into the repository. Often the same as the author; diverges on rebase, amend, patch application, or bot-mediated merges.

**Commit message** — The human-readable text attached to a commit. The first line (subject) is used in `--oneline` views and PR tooling. The body (separated by a blank line) carries context that the diff cannot convey.

**Range (A..B)** — A commit range syntax meaning "commits reachable from B but not from A." Used with `git log` to show commits between two reference points.

**`git log --oneline`** — A compact log format printing one line per commit: the short hash followed by the subject.

**`git log --graph`** — Adds ASCII-art edges showing parent relationships, making branch and merge topology visible in the terminal.

**`git log --decorate`** — Annotates commits with the names of any refs (branches, tags, HEAD) that point to them.

**`--all`** — Flag for `git log` that includes commits reachable from all refs, not just the current branch.

**`git show <hash>`** — Displays the full commit metadata plus the diff introduced by that commit.

**`git log --format=fuller`** — Shows both Author/AuthorDate and Commit/CommitDate separately, exposing rebase and amend.

---

## Going deeper

This lesson has given you the mental model of commits as linked nodes and the practical vocabulary to read and interrogate history. There are two natural directions from here.

**Branches and HEAD (L03 — the next rung):** Now that you can see commits as a chain, you're ready to ask: "what is a branch, really?" The answer is surprisingly simple — a branch is just a file containing one commit hash, a pointer to the tip of a chain. HEAD is a pointer to that pointer. Once you see that, the "detached HEAD" warning stops being scary. L03 makes branches feel as cheap and concrete as they are.

**The Object Model (L04):** If you want to go deeper on how the hash is actually computed, what a tree and blob object look like raw, and why the DAG is content-addressed, L04 dissects every object type using `git cat-file`. That rung transforms Git from "a tool I use" to "a data structure I understand."

For now, the single most important habit to build from this lesson is the **annotated graph reading**. Before you open GitHub, before you run any scary command, run `git log --oneline --graph --decorate --all` and read the chain. Know where you are, know where the merge commits are, know the range you're working in. Every advanced Git operation — rebase, cherry-pick, bisect, reset — becomes a precise, predictable action once you can read the graph fluently.
