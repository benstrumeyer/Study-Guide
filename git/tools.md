---
tags: [git, version-control, tools]
---

# Git — Version Control Deeply: Tools

> The staff engineer's instrument panel for reading, rescuing, and reasoning about repository state — not the tutorial subset, the incident subset.

Most Git tutorials teach you the six commands that get code from your laptop to a remote. This page is about the other Git — the diagnostic layer you reach for when the six commands have already gone wrong, when history looks impossible, when someone force-pushed over an afternoon of work, or when you need to prove *which* commit turned the build red. Everything here builds on the [concepts ladder](./concepts.md): a branch is a movable pointer (Rung 3), commits form a content-addressed DAG (Rung 4), and objects survive until garbage collection (Rung 8). Own those and these tools stop being incantations and start being instruments you read.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `git status` | "What state is each file in right now?" | First move on any confusing working tree — before you touch anything |
| `git log` (with `--graph --oneline`, `--stat`, `-p`) | "How did history get to this shape?" | Reconstructing what happened; identifying merges vs. linear runs |
| `git reflog` | "Where did HEAD *used* to point?" | Something disappeared — a reset, a bad rebase, a deleted branch |
| `git diff` (working / `--staged` / `A..B`) | "What actually changed, between which two states?" | Before committing; before merging; when a review smells off |
| `git bisect` | "Which commit introduced this behavior?" | A regression you can test for but can't eyeball |
| `git blame` / `git log -S` / `git log -L` | "Who last touched this line, and why?" and "When did this string appear/vanish?" | Tracing the origin of a specific line, function, or literal |
| `git cat-file` / `git ls-tree` / `git rev-parse` | "What is Git *actually* storing under this hash/ref?" | When porcelain lies to you and you need ground truth from the object store |
| `git show` | "What is this one object — commit, tag, blob — in full?" | Inspecting a single ref, stash entry, or dangling commit |
| `git fsck` | "What objects exist that nothing points to?" | Deep recovery, after the reflog itself has been pruned |
| `git range-diff` | "How does this version of a branch differ from the last version?" | After a rebase or force-push, to see what a rewrite actually changed |

---

## Core tools, deeply

### `git reflog` — the flight recorder

**What it is.** A local-only, append-only journal (stored under `.git/logs/`) of every position HEAD and each branch ref has held, with the from-hash, to-hash, and a note of the operation that moved it. It is not part of history and never leaves your machine.

**How a staff engineer actually uses it.** The tutorial framing is "undo a mistake." The staff framing is: the reflog is the only record of the *intent* of your recent operations, and it is the entry point to every commit that is no longer reachable by a branch. When work "vanishes" after a reset, rebase, or a checkout that discarded commits, you do not panic — you read the reflog to find the hash HEAD held *before* the destructive step, because that commit still exists in the object store (Rung 8). You can reflog a specific ref, not just HEAD, which lets you see exactly how a branch pointer walked during a rebase. The reflog is also how you tell an *intentional* reset from an accidental one after the fact — the operation labels are right there.

**One power move.** When a rebase or reset has scrambled things, find the pre-operation commit in the reflog and create a new branch pointing straight at that hash. You recover by *naming* the lost tip, not by trying to reverse each step — the old good state becomes reachable again the instant a ref points to it.

**Its blind spot.** The reflog is local and time-bounded. It knows nothing about what happened on a teammate's machine or on the remote, and its entries expire (unreachable ones sooner than reachable ones) and vanish entirely once garbage collection prunes them. If someone force-pushed over your work and you never fetched their old tip, *your* reflog can't recover *their* lost commit — you need theirs, or the remote's, or `fsck`.

### `git log` — the history reader

**What it is.** A configurable walk of the commit DAG backward from a starting ref.

**How a staff engineer actually uses it.** Bare `git log` is nearly useless under pressure; the value is in the projections. `--graph --oneline` renders the DAG shape so you can distinguish a merge from a linear run *by eye* (Rung 2's handle) — the moment you can see topology, "why is this commit here?" often answers itself. `--stat` shows which files each commit touched, so you can find the commit that first introduced a file or a directory. The pickaxe (`-S<string>`) finds commits that changed the *number of occurrences* of a string — the fastest way to answer "when did this config key first appear?" without reading every diff. `-L` follows the history of a single line range in a single file, which is how you trace a specific function's evolution. And `A..B` range notation lets you ask "what is on B that isn't on A?" — the exact question behind "what does this PR actually add?"

**One power move.** Combine the pickaxe with a path filter to pin the birth of a bug to a change in one symbol: ask `git log` for commits that changed the count of a specific function name, restricted to the file it lives in. You often land on the introducing commit in one query, before you ever open `bisect`.

**Its blind spot.** `git log` shows you *what* is recorded, filtered through whatever traversal options you gave it — and those options can hide things. A default log won't show commits unreachable from your start point (the ones only the reflog or `fsck` can find), and simplification can collapse merge parents so a change *appears* to come from a merge commit when it really rode in on a side branch. Log tells you the recorded story; it does not tell you the story was rewritten.

### `git diff` — the change lens

**What it is.** A comparison between any two of Git's four states: working tree, index, a commit, or the merge-conflict stages.

**How a staff engineer actually uses it.** The discipline is knowing *which two things* you are comparing, because the default changes with context. Plain `git diff` is working-tree-vs-index — your unstaged changes. `--staged` (a.k.a. `--cached`) is index-vs-HEAD — what a commit right now would capture. `A..B` compares two commits. Confusing these is the root of "I committed the wrong thing." Staff engineers also lean on `--word-diff` for prose and config files where line diffs are noise, and on comparing against the *merge base* rather than the branch tip when reviewing — because diffing against the tip includes unrelated changes that landed on main while the branch was open.

**One power move.** Before resolving a conflict, diff each side against the merge base separately. Instead of staring at three-way conflict markers and guessing, you see exactly what *ours* changed and what *theirs* changed relative to the common ancestor (Rung 6) — resolution becomes a deliberate merge of two known intents, not a coin flip.

**Its blind spot.** Diff is line-oriented and content-only. It cannot see a move-plus-edit as a move (a function relocated and lightly changed reads as a big delete and a big add), it says nothing about *why* a change was made, and it is blind to changes in file mode, submodule pointers, or history shape unless you specifically ask. A clean diff between two commits does not mean the *path* between them was clean.

### `git bisect` — the regression finder

**What it is.** An automated binary search across a commit range for the transition point where a testable property flips.

**How a staff engineer actually uses it.** The naive use is manual: mark good, mark bad, click through. The staff use is *scripted* — you hand bisect a command that returns success or failure, and it drives the whole search unattended, landing on the first bad commit in O(log n) steps (Rung 9). The real skill is upstream of the mechanics: designing a *cheap, deterministic* test that reproduces the regression reliably. A flaky test poisons a bisect — one false result sends the search down the wrong half and the answer it hands you is confidently wrong. So you invest first in a reproduction you trust, then let bisect do the O(log n) work no human should do by hand.

**One power move.** When some commits in the range can't even be tested (they don't build, they're unrelated infra churn), mark them skippable so bisect routes around them instead of forcing a good/bad verdict you can't honestly give. You keep the search valid across a messy stretch of history.

**Its blind spot.** Bisect finds the commit where a *test result* changed — which is not always the commit where the *bug* was written. A latent bug can sit dormant for fifty commits until an unrelated change wakes it; bisect will hand you the waker, not the author. It also assumes monotonicity: that history is cleanly "good, then bad." A bug that comes and goes (a flapping race, an environmental dependency) breaks that assumption and bisect's result is meaningless.

### `git cat-file`, `git ls-tree`, `git rev-parse` — ground truth from the object store

**What they are.** Plumbing commands (Rung 5) that read the raw object database directly: `cat-file` prints any object's type and content by hash, `ls-tree` lists a tree object's entries, `rev-parse` resolves any ref or shorthand into the concrete hash it points to.

**How a staff engineer actually uses them.** These are what you reach for when porcelain is *lying to you* — when `git log` and `git status` disagree with reality, when a ref seems to point somewhere impossible, when you suspect a corrupted or mispacked object. `rev-parse` is the truth serum: it turns `HEAD`, `origin/main`, `v2.1^{commit}`, or a stash entry into the exact 40-character hash, so you can prove what a name actually resolves to rather than what you assume. `cat-file -p` walks you from a commit to its tree to its blobs by hand (Rung 4's handle), which is how you confirm that two branches genuinely share a tree, or that a "duplicate" file is content-identical and therefore stored once.

**One power move.** When you suspect a name and a hash have drifted apart — a branch that "should" be at a commit but behaves as if it isn't — resolve both sides with `rev-parse` and compare the raw hashes. Names lie; content-addressed hashes cannot. This collapses an hour of confusion into one comparison.

**Its blind spot.** Plumbing shows you the object store as it *is*, with zero interpretation and zero ergonomics. It won't tell you whether a state is *desirable*, won't reconstruct intent, and gives you no safety rails — you can read anything but you're on your own to know what it means. It is a microscope, not a map.

---

## Choosing under pressure

**"Something I had is gone."** Reflog first, always. Before you try to reconstruct or re-do the lost work, find the hash HEAD held before the destructive operation and point a new branch at it. Only if the reflog has been pruned do you escalate to `fsck` for dangling commits. Do not start editing; start locating.

**"The build broke and I don't know which change did it."** If you can eyeball a short suspect range, `git log --graph --oneline` plus targeted `git show` on candidates is faster. If the range is long or the cause is non-obvious, write the cheapest reliable reproduction you can and hand it to `git bisect` — the binary search beats linear reading past roughly a dozen commits.

**"This merge/rebase result looks wrong."** Diff against the *merge base*, not the tip, to separate what each side actually changed from unrelated drift. If a branch was force-pushed and you want to know how the rewrite differs from the version you reviewed, reach for `range-diff` — it aligns the old and new commit series and shows you what the rewrite really moved.

**"A ref or history looks impossible."** Drop to plumbing. `rev-parse` to resolve names to hashes, `cat-file -p` to read what those hashes actually contain. When porcelain and reality disagree, the object store is the tiebreaker and it never lies.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add instrumentation** — the recoverability of a repo is decided by choices made long before anything goes wrong. Configure these while things are calm:

- **Understand your garbage-collection and reflog-expiry window before you need it.** Recovery (Rung 8) works only because unreachable objects survive until GC prunes them, and the reflog only reaches back as far as its expiry allows. Know your defaults — and know that an aggressive manual `gc` or `prune` can *destroy* the very objects the reflog would have rescued. The staff instinct is to hesitate before pruning, because pruning is the one routine operation that turns a recoverable mistake into a permanent loss.

- **Default your pushes to the leased, safe form.** Force-pushing is sometimes necessary after a legitimate rewrite, but the unconditional form silently overwrites commits you never fetched. Make `--force-with-lease` your reflex (and consider configuring the safer push behavior as your default), so a force-push refuses when the remote has moved under you — protecting collaborators' work by default rather than by memory (Rung 9).

- **Turn on rerere so conflict resolutions are remembered.** If you rebase or replay a branch repeatedly, Git can record how you resolved each conflict and replay that resolution automatically next time the same conflict recurs. Enabling this before a long-lived branch's painful rebase turns the second, third, and fourth attempts from re-litigation into a formality.

- **Encode team agreements in hooks and platform guardrails, not in memory.** Commit-message format, pre-push checks, protected branches, and required status checks (Rung 10) are the difference between hygiene that holds under deadline pressure and hygiene that evaporates the moment someone is in a hurry. Install them once; they enforce themselves forever.

- **Make history readable at write time.** Atomic commits, imperative-mood messages, and no broken-state commits are not aesthetics — they are what make `bisect`, `blame`, and `log -S` *work* when you finally need them. A history written carelessly is a diagnostic tool you disabled in advance. Every tool on this page pays you back in proportion to the hygiene you invested before the incident.

---

See also: [Debugging at staff level](./debug.md) · [the concepts ladder](./concepts.md) · [the dictionary](./dictionary.md).
