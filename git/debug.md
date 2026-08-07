---
tags: [git, version-control, debugging]
---

# Git — Version Control Deeply: Debugging at Staff Level

> A playbook for the moments when the repository itself is the problem — history looks impossible, work has vanished, or a merge produced something nobody wrote — and staying calm is a technique, not a temperament.

Debugging Git is not like debugging code. There is no running process to attach to; the "bug" is a *state* — a configuration of refs, objects, and working-tree files that got there through a sequence of operations, at least one of which surprised someone. The whole discipline is reconstructing that sequence and recovering the state you wanted. This page assumes you own the [concepts ladder](./concepts.md): pointers move (Rung 3), the object store is content-addressed and durable (Rung 4, Rung 8), and the [tools page](./tools.md) is your instrument panel. Here we cover how Git states go wrong, and how a staff engineer corners each failure.

---

## How this layer fails

Git's failure modes are specific, and naming them is half the cure. The characteristic ones:

- **Lost-tip failures.** A branch pointer moved and the old tip is no longer reachable by any name — a `reset --hard`, a rebase that dropped commits, a branch deleted before its work was merged, a force-push that overwrote the remote. The work is almost always still in the object store; it just has no name pointing at it (Rung 8).

- **Wrong-state commits.** The commit captured the wrong *set* of changes — because the author misjudged what was staged versus unstaged (Rung 1). The classic shapes: a secret or a debug line rode in unnoticed; a "fix" commit is actually empty because the change was never staged; a giant commit bundled three unrelated things because nothing was reviewed before sealing.

- **Merge and rebase surprises.** History has the wrong *shape* or the wrong *content*. A fast-forward happened when a merge commit was wanted, or vice versa. A rebase silently dropped a commit, or duplicated one, or reintroduced a bug that a later commit had fixed by replaying commits in an order that undid the fix. A conflict was resolved by picking one whole side, silently discarding the other side's legitimate change.

- **Detached-HEAD orphans.** Work was committed while HEAD pointed at a hash instead of a branch (Rung 3), then a checkout moved HEAD away and the commits became unreachable — a lost-tip failure with a specific, avoidable cause.

- **Line-ending and filter drift.** Files show as modified with no visible content change, because of line-ending normalization, a clean/smudge filter, or file-mode bits differing between machines. The diff is "empty" to the eye but real to Git.

- **Distributed-view divergence.** Your local refs, your remote-tracking refs, and the actual remote disagree because a fetch is stale or someone rewrote shared history. You are debugging a *snapshot of a snapshot* and reasoning off data that is already out of date.

- **Corruption and pack failures.** Rare, but real: a truncated object, a bad pack, a repo that `fsck` complains about. This is the one failure mode where the object store itself — not your operations — is the suspect.

---

## The triage sequence

The first fifteen minutes are about *not making it worse*, and the order is deliberate.

**First: stop moving pointers.** The instant something looks wrong, resist the reflex to "fix" it with another command. Every reset, checkout, or rebase you fire in a panic writes new reflog entries, can move you further from the recoverable state, and — worst case — can trigger conditions that make lost objects prunable. The first move is to *freeze* and observe. This is the single highest-leverage habit in Git debugging: the damage is usually done by the *second* mistake, not the first.

**Second: read `git status` and `git log --graph --oneline`.** Establish the ground facts before theorizing. Status tells you what state the working tree and index are in *right now* (Rung 1); the graph log tells you the *shape* of recent history and where your refs point relative to each other (Rung 2). You are answering: where is HEAD, where is the branch, where is the remote-tracking ref, and are they where I expect? Most "impossible" states resolve the moment you can see the topology instead of imagining it.

**Third: read `git reflog`.** If anything is missing or a pointer moved unexpectedly, the reflog is the timeline of how it moved (Rung 8). You are looking for the from-hash of the operation that lost the work — that hash is your recovery anchor. Reading the reflog before acting means your *first* corrective action can be the *right* one: point a new branch at the good hash, rather than blindly trying to reverse operations.

The logic of this order: observe before touching, understand the current state before the history that produced it, and locate the recovery anchor before attempting any recovery. Each step constrains the next so you never act on a guess.

---

## Localizing the fault

Bisection is the core skill, and in Git it takes two distinct forms.

**Bisecting *behavior* across commits.** When a regression is testable but you don't know which commit caused it, `git bisect` binary-searches the range for the transition point (Rung 9). The way you cut the search space in half is by handing bisect a *deterministic* test — the entire method collapses if the test is flaky, because one wrong verdict sends the search down the wrong half. So the real localization work is upstream: build the cheapest reproduction you trust, mark the known-good and known-bad endpoints tightly (a wide range wastes steps; a range that doesn't actually bracket the change gives a garbage answer), and let the O(log n) search do what linear reading can't.

**Bisecting *content* within a commit.** When you know the offending commit but not the offending *change* inside it, cut the search space differently: use the pickaxe (`git log -S`) to find where a specific string entered or left history, or `git log -L` to isolate one line range's evolution. Diff against the merge base rather than the tip to strip away unrelated drift. To localize *which of your own changes* broke something before you commit, stage changes in halves and diff `--staged` — you are bisecting your working tree by hand.

**Bisecting *which side* of a merge.** When a merge produced a wrong result, diff each parent against the merge base separately (Rung 6). This partitions the change into "what ours did" and "what theirs did," and the fault almost always lives cleanly in one partition or in the *interaction* the resolution mishandled.

The through-line: every Git localization is about finding an axis — commits, lines, sides, staged-vs-unstaged — along which you can cut the suspect space in half with one cheap observation.

---

## The hard bugs

**1. The vanished branch after a bad rebase.** A rebase drops or reorders commits and the pre-rebase tip is unreachable; the developer's instinct — rebase *again* to fix it — buries the anchor deeper. How a staff engineer corners it: freeze immediately, read the branch's own reflog (not just HEAD's) to find the exact pre-rebase hash, and point a fresh branch at it. The rewritten branch is left untouched as evidence; recovery is additive. `range-diff` between the two then shows precisely what the bad rebase did wrong.

**2. The "it works on my machine" phantom diff.** A file shows as modified everywhere but the content looks identical, and it re-dirties itself after every checkout. This is almost always line-ending normalization, a clean/smudge filter, or a mode bit — not content (Rung 4: the blob hashes differ even though the text looks the same). Corner it by comparing the actual blob content, confirming the difference is invisible whitespace or mode, and fixing it at the *attributes* layer so every machine normalizes identically, rather than committing the churn over and over.

**3. The reintroduced bug after a rebase or cherry-pick.** A bug that was fixed reappears because replaying commits reordered a fix behind the code it fixed, or a cherry-pick pulled a commit without its dependency. The nightmare is that `git log` looks *clean* — every commit is present, just in an order that undoes the intent. Corner it by bisecting for the behavior (the graph won't show you the problem, but a test will) and by reading the replayed range against its base to see the effective net change, not the per-commit story.

**4. The force-push that ate a teammate's work.** Someone rewrote shared history and pushed over commits that existed only on the remote and on a collaborator's machine. Your reflog can't help — it never saw those commits. Corner it by finding *any* surviving pointer: the collaborator's local reflog, a CI checkout, an open PR's recorded head, the remote's own reflog if you administer it. The lesson lands after: this is precisely the failure `--force-with-lease` exists to prevent, because the lease refuses the push when the remote holds commits you haven't fetched (Rung 9).

**5. The detached-HEAD orphan.** Commits made in a detached-HEAD state (Rung 3) become unreachable the moment HEAD moves to a branch, because no ref was ever created to hold them. They look permanently gone. Corner it through the reflog while the entries survive, or through `fsck`'s report of dangling commits if the reflog has aged out — then give the recovered tip a name immediately, which is the step that was missing in the first place.

---

## False trails

These symptoms reliably point people at the *wrong* cause:

- **"My commits are gone" → history is corrupted.** Almost never. Unreachable is not deleted (Rung 8). The commits are in the object store with no name pointing at them; the fix is a ref, not a rebuild. Chasing "corruption" wastes the recovery window.

- **"The merge changed a file nobody touched" → merge is buggy.** Usually it's a fast-forward vs. true-merge confusion, or a resolution that took one whole side. The merge did exactly what its inputs specified; the surprise is in the *inputs* or the *resolution*, not the algorithm (Rung 6).

- **"`git blame` says Alice broke this line" → Alice broke it.** Blame attributes the *last commit to touch the line*, which is frequently a whitespace reformat, a mass rename, or a rebase that reassigned authorship — not the change that introduced the behavior. Confirm with `log -S` on the actual logic before pointing at a person (Rung 2: author and committer can differ, and replayed commits carry forward original authorship in confusing ways).

- **"The file keeps showing as modified" → something is re-editing it.** It's line endings or a filter, not a gremlin. The diff being invisible is the tell.

- **"The remote is missing my push" → the push failed silently.** Often your remote-tracking ref is just stale — you're reading an old snapshot. Fetch before you diagnose; you may be debugging data that was already out of date when you started.

- **"Bisect blamed this innocent-looking commit" → bisect is wrong.** Bisect found where the *test result* flipped, which can be where a latent bug *woke up*, not where it was written — and a flaky test can produce a confidently wrong answer. Distrust the result if the accused commit has no plausible connection; re-run with a more deterministic reproduction.

---

## When to stop debugging

Root-causing a repository problem is satisfying, but it is not always the priority — and knowing when to switch from *understanding* to *stabilizing* is a staff-level judgment.

**Mitigate first when the recovery window is closing.** Git's recoverability depends on unreachable objects surviving until garbage collection (Rung 8). If there is any risk that a `gc`, a `prune`, or a clone-and-replace could destroy the objects you need, *stop investigating and capture them first*: create branches or tags pointing at every hash you might want, before you understand exactly what happened. You can analyze a named commit at leisure; you cannot analyze one that's been pruned. Naming is cheap; loss is permanent.

**Roll back first when others are blocked.** If a bad shared-history rewrite or a broken main is blocking a team, restore a known-good state before you finish the forensics. On shared history the safe stabilizer is usually to *add* a corrective commit or restore the previous tip under a new name rather than to rewrite again — a second rewrite compounds the divergence for everyone who already fetched the first one.

**Preserve evidence while you stabilize.** The staff move is that stabilizing and investigating are not in conflict if you sequence them right. Before any corrective action, tag or branch the broken state so it stays reachable — the reflog is your private record but a tag is a durable, shareable one. Then stabilize. The broken state sits frozen and named, available for the post-incident analysis, while the team is unblocked. You never have to choose between fixing it now and understanding it later, as long as you *name the evidence before you touch it*.

The signal to stop root-causing: when the marginal minute spent understanding *why* costs more — in blocked teammates or in recovery-window risk — than the value of the answer. Capture, stabilize, then investigate from a position of safety.

---

## See also

- [Tools — the instrument panel](./tools.md)
- [Concepts ladder — the mental models these moves rest on](./concepts.md)
- [Git workflow — team conventions and integration policy](../git-workflow/_index.md)
- [Debugging — the general discipline of systematic fault-finding](../debugging/_index.md)
- [Incident response — stabilize-first judgment beyond the repo](../incident-response/_index.md)
