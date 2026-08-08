# Investigating and Recovering Shared History: Bisect, Blame, and Safe Rewrites

> **The forensic rung**: When something broke in shared history, you need tools to find when, find why, and — only as a last resort — surgically remove it without stranding your teammates.

**Tier:** Expert  ·  **Lesson handle:** A bisect session transcript (manual then automated with `bisect run`) pinning the introducing commit, a written note connecting bisect speed to commit hygiene, and a coordinated-history-rewrite runbook for purging an accidental large file.

---

## Intuition

Imagine a twelve-story building where, sometime in the last week, a water leak began. You can see the damage on the ground floor, but the leak could have started anywhere above. One approach: inspect every floor from top to bottom. That is linear search — twelve inspections in the worst case, one in the best, eight on average. Nobody actually does that.

What a skilled plumber does is go to the sixth floor first. Is it wet up here? Yes — the leak started above floor six. Now go to floor nine. Wet again — above nine. Go to floor eleven. Dry — below eleven. Go to floor ten. Wet — you found it: the leak started at floor ten. Four inspections for twelve floors. That is binary search, and it is what `git bisect` does over your commit history.

Your commit history is the building. Each commit is a floor. "The build passes" is dry; "the build fails" is wet. You tell Git one commit where everything was fine (good) and one commit where the regression exists (bad). Git checks out the commit exactly halfway between them. You test. You tell Git whether that commit is good or bad. Git halves the remaining range again. In about log₂(n) steps — ten steps for a thousand commits, seventeen for a hundred thousand — Git hands you the precise commit that introduced the regression.

The power of this tool is almost entirely dependent on one thing you already learned at rung 2: atomic, always-green commits. If every floor of your building is either pristinely dry or obviously leaking, the plumber's test is unambiguous. If half the floors have puddles from unrelated construction, the plumber cannot tell what belongs to the leak and what does not. Broken intermediate commits make bisect misleading or impossible. The hygiene investment made earlier in the ladder pays a forensic dividend here.

Once you have found the floor where the leak started, you need to understand *why* that floor was built the way it was. That is the job of `git blame` and the pickaxe flags on `git log`. History is not just a changelog — it is a record of decisions, constraints, and workarounds that the author knew and future readers often do not. Chesterton's fence: before you tear out the code that introduced the regression, make sure you understand why it was written. It may have been trading one bug for another, and removing it blindly restores the original problem.

Finally, there are situations where history itself must change — not because the code was wrong, but because something was committed that should never have been: a private key, a credential, a database dump, a binary artifact that inflated the repository to gigabytes. In those cases you are not fixing a bug; you are performing surgery on a shared artifact. Everyone who has cloned the repository shares the old history. Rewriting it creates a clean new history with different hashes, and it orphans every teammate who has not yet re-synced. That is why coordinated history rewriting is a last resort with a ceremony around it: a freeze, a rewrite, a force-push, a broadcast, and a re-sync.

---

## What's actually happening

### git bisect — the binary search engine

When you run `git bisect start`, Git enters bisect mode. You then mark two commits:

```
git bisect bad          # the current HEAD is broken
git bisect good v2.4.0  # this tag was known-good
```

Git computes the midpoint of the commit graph between those two anchors and checks it out for you. You test — run the test suite, build the project, reproduce the failing behaviour manually — and tell Git the result:

```
git bisect good   # this midpoint was fine
# or
git bisect bad    # this midpoint is broken
```

Git records your answer, computes a new midpoint, and checks it out. Repeat until Git prints something like:

```
abc1234 is the first bad commit
```

At that point, `git bisect reset` returns you to the branch you started on, with the bisect session cleaned up. The variable `abc1234` is the commit that introduced the regression. Read it carefully — subject line, body, diff — before doing anything else.

```mermaid
flowchart TD
    A["git bisect start"] --> B["mark bad ref"]
    B --> C["mark good ref"]
    C --> D["Git checks out midpoint commit"]
    D --> E{"Test result?"}
    E -->|"good"| F["git bisect good"]
    E -->|"bad"| G["git bisect bad"]
    F --> H{"Range narrowed to one commit?"}
    G --> H
    H -->|"no"| D
    H -->|"yes"| I["First bad commit reported"]
```
*Each answer halves the remaining range until Git converges on the single introducing commit.*

A few important subtleties:

**The graph is not always linear.** Git bisect works on the commit graph, not a simple list. If your history has merge commits, the midpoint calculation respects the graph topology. This usually works correctly, but a heavily interleaved merge history can produce surprises. Squash-merging per-PR (rung 6) keeps the graph close to linear and makes bisect more predictable.

**You can skip commits you cannot test.** If Git checks out a commit that cannot be built for unrelated reasons — a dependency the build system can no longer locate, a broken migration — you cannot give an honest good/bad answer. Use `git bisect skip` to tell Git to try a nearby commit instead. Git will still converge, but it will be less precise: it may report a small range of commits rather than a single culprit.

**The first-bad-commit is the one that introduced the regression, not the one that caused the symptom you noticed.** Those can be far apart in time. The regression might have been latent for weeks before a subsequent change triggered the visible failure. Bisect finds the structural introduction; understanding the chain of causation requires the next tools.

### bisect run — automating the test

Manual bisect is powerful but slow if you need to run a full test suite each step. `git bisect run` hands the testing to a script entirely:

```
git bisect start
git bisect bad HEAD
git bisect good v2.4.0
git bisect run ./scripts/check-regression.sh
```

The script you pass must follow a strict exit-code contract:

- Exit `0` — this commit is **good**.
- Exit `1` through `127` (except `125`) — this commit is **bad**.
- Exit `125` — **skip** this commit (cannot be tested).

Git will run your script at each midpoint, read the exit code, and advance the bisect automatically. When it converges, it prints the first bad commit and cleans up. You never touch the keyboard.

```mermaid
sequenceDiagram
    participant U as You
    participant G as Git
    participant S as check-regression.sh
    U->>G: git bisect run ./scripts/check-regression.sh
    loop until converged
        G->>G: checkout midpoint commit
        G->>S: run script
        alt exit 0
            S-->>G: good
        else exit 1-127, except 125
            S-->>G: bad
        else exit 125
            S-->>G: skip
        end
    end
    G-->>U: first bad commit
```
*Git drives the loop itself once the exit-code contract is in place, no manual good/bad calls.*

This is where the hygiene investment really pays off. If your script is `npm test` and every commit in range has a passing build except for the exact commit that introduced the bug, bisect run completes in minutes and hands you a precise answer. If the test suite is flaky or several commits in the range have broken builds for unrelated reasons, bisect run either produces false positives or skips so many commits that the answer becomes a range rather than a point.

The script does not need to be the full test suite. A focused script that exercises only the broken behaviour runs faster and is less likely to be confounded by unrelated failures. Write it like a surgeon's probe: minimal, targeted, repeatable.

### The hygiene payoff cashes in

Rung 2 argued that atomic commits are a courtesy to future readers. Rung 7 argued that always-green trunk is the foundation of continuous integration. Here at rung 9 those two arguments converge into a single forensic payoff.

A history where every commit is atomic — one logical change — and every commit leaves the build green is a history where bisect gives you an honest answer at every step. You can land on any midpoint, run the test, and get a meaningful signal. The answer bisect returns is accurate.

A history where commits bundle unrelated changes, or where intermediate commits broke the build and were fixed in a follow-up, is a history where bisect can mislead you. If the midpoint is a broken intermediate commit, you mark it bad — but it was already broken before the regression you care about was introduced. You have now constrained the search into the wrong half of the range. You might eventually find a commit that correlates with the regression, but it may not be the actual cause.

This is the only lesson in the guide that takes a direct forensic measurement of past commit discipline. When the investigation is fast and precise, the team's history hygiene was good. When it is slow, ambiguous, and full of skips, the history was messy. The measurement is objective and uncomfortable.

### git blame and log -S/-G archaeology

Once bisect has handed you a commit hash, you know *when* the change was made. But you often do not yet know *why*. `git blame` maps each line of a file back to the commit that last touched it:

```
git blame src/auth/session.ts
```

The output shows, for every line, a short hash, the author, the timestamp, and the line content. You can follow the hash into `git show <hash>` to read the full commit — its message, its diff, any linked issue. If the commit message is well-written (rung 2 again), it tells you not just what changed but why the author made that choice.

Blame has a subtlety: it shows the commit that *last* changed each line. If a line was moved from one file to another, blame may point to the move commit rather than the original author. Use `git blame -C` or `git blame -C -C` to detect copied or moved content and follow it to its origin across files.

The pickaxe flags on `git log` let you search history for the addition or removal of a specific string:

```
git log -S "SESSION_SECRET"     # commits that changed the count of this string
git log -G "SESSION_SECRET"     # commits whose diff matches this regex
```

`-S` (the pickaxe) finds commits where the number of occurrences of the string changed — meaning the string was added or deleted, not just touched. `-G` finds commits where the diff text matches the regex. These are invaluable for tracing when a particular function, variable, or configuration key entered or left the codebase.

Taken together, `blame` and pickaxe give you the *provenance* of a line of code. They let you answer: who wrote this, when, in what context, and what were they trying to accomplish? That answer is the prerequisite for Chesterton's fence.

### Chesterton's fence — understand before you remove

G.K. Chesterton's argument: if you come across a fence in the middle of a road and you don't know why it was built, you should not tear it down. First understand the reason for the fence. Then, if the reason no longer applies, remove it. If you cannot determine the reason, leave it.

In a codebase, the fence is the code path bisect identified. Before you revert it, ask:

- What did this commit's message say it was fixing?
- Is there a linked issue or PR that explains the context?
- Does the blame history for the surrounding code reveal that this was a workaround for a bug in a dependency that has since been updated?
- Is there a comment that explains the intent, which the code itself obscures?

Sometimes the regression-causing commit was also fixing a worse bug. Reverting it blindly restores the worse bug. The blame and log archaeology is not optional due diligence — it is the difference between a fix and a new incident.

### Rewriting shared history — why it is a last resort

Every commit in Git has a hash that is computed from its content, its parent's hash, its author, and its timestamp. If you change any of those inputs, the hash changes. And because every child commit incorporates the parent's hash, changing one commit changes the hashes of every subsequent commit in the chain.

When you rewrite history — whether with `git commit --amend`, `git rebase`, or `git filter-repo` — you produce a parallel timeline. The old timeline still exists in every clone that has fetched it. Your teammates' branches, their local history, their `FETCH_HEAD`, all point to the old hashes. If you push the new timeline, they will find that their branches no longer fast-forward to the remote. Their history has *diverged* from the new shared history, even though the content may be nearly identical.

This is why rewriting history you have shared with others is treated as a last resort. It imposes a manual recovery cost on every person who has fetched the affected range. In a team of ten with an active repository, that is ten re-clone or reset operations that must happen in a coordinated window.

The situations that justify paying that cost are narrow:

**Leaked credentials or secrets.** A private key, API token, or password committed to history is compromised from the moment of the push, even if you delete it in the next commit. The secret is still visible in the old commit. If the secret is in a shared repository — internal or public — it must be rotated immediately regardless of what you do to history. The history rewrite is damage limitation: it prevents future cloners from seeing the secret, and it gives auditors a cleaner record. But rotation comes first.

**Accidental large binary files.** A developer accidentally committed a gigabyte video file. The repository is now inflated for everyone. New clones take ten minutes. This is a strong argument for rewriting, because the cost is borne by everyone forever if you do not act.

**Legal or compliance requirements.** Occasionally a file must be removed for intellectual property or regulatory reasons.

For anything else — wrong code, a broken commit, a commit with a bad message — the right tool is a new commit (`git revert`) or an additive fix. Do not rewrite shared history to tidy up embarrassing code. The coordination cost is not worth it.

### The coordinated operation

If you have determined that a history rewrite is justified, the operation has a ceremony:

**Step 1 — Announce a freeze.** Tell the entire team, on whatever channel everyone actually reads, that the repository is entering a rewrite window. No one pushes. No one opens PRs. No new branches from the affected history. Get acknowledgement from everyone who is actively working.

**Step 2 — Identify the scope.** If you are removing a file, you need to know every branch and tag that contains the file in their history. The rewrite must cover all of them, or the file will re-enter history when those branches are merged.

**Step 3 — Perform the rewrite.** The standard tool for non-trivial rewrites is `git filter-repo`. It is faster and safer than the older `git filter-branch`. Consult its documentation for the current syntax — the specifics of flags and invocation are version-dependent and worth verifying before you run it on a production repository. A typical use case is removing a path from all history:

```
git filter-repo --path path/to/large-file.bin --invert-paths
```

After this, the path will be absent from every commit in the rewritten history.

**Step 4 — Push with `--force-with-lease`.** Do not use `--force`. Even in a coordinated rewrite, `--force-with-lease` is the correct flag. It checks that the remote ref is where you expect it to be before overwriting it. If someone pushed after your freeze announcement (it happens), `--force-with-lease` will refuse and alert you, rather than silently overwriting their work. This is a safety net you do not give up even when you have permission to force-push.

**Step 5 — Communicate and re-sync.** Broadcast to the team that the rewrite is complete. Every developer who has a clone of the repository must re-sync. There are two patterns:

- **Re-clone from scratch.** Simplest, cleanest, no residual references to old hashes. Any uncommitted local work should be stashed or saved to a patch first.
- **Fetch and hard-reset.** For developers with significant local uncommitted work, fetch the new remote history and reset their branch: `git fetch origin && git checkout main && git reset --hard origin/main`. This is riskier because the local reflog still holds old hashes, but it preserves any other local branches they were working on.

**Step 6 — Verify.** After re-syncing, confirm that the file (or secret, or whatever was removed) is no longer present in the history accessible from the default branch. Search the git log for the path. Confirm that `git cat-file` on old hashes produces errors (once garbage collection runs, the old objects will be unreachable — though they may persist in the reflog for a while).

A note on garbage collection: immediately after a history rewrite, the old objects are still on disk in the repository because they are still referenced by the reflog. They will be pruned when the reflog entries expire (typically after 90 days by default, or sooner with explicit expiry and `git gc`). For sensitive data, you may want to explicitly expire and prune: consult the current documentation for `git reflog expire` and `git gc --prune` before doing this, as the exact invocation matters and misuse can corrupt the repository.

### Why --force-with-lease over --force, always

`--force` tells Git: overwrite the remote ref with my local ref, no questions asked. If a teammate pushed a commit between your last fetch and your force-push, their commit is gone. They will not receive an error. It simply disappears from the remote.

`--force-with-lease` tells Git: overwrite the remote ref, but only if it currently matches the ref I expect it to match — specifically, the ref I last fetched. If someone pushed after my last fetch, the lease check fails and the push is rejected with an error. You then fetch, inspect what you would overwrite, and decide consciously.

In a coordinated rewrite, this is not just politeness — it is a guard against the race condition where someone pushed after the freeze announcement and before your push. Without the lease check, you would silently destroy their work. With it, you get an error and an opportunity to investigate.

```mermaid
sequenceDiagram
    participant T as Teammate
    participant R as Remote main
    participant Y as You
    T->>R: push new commit, after your last fetch
    Y->>R: git push --force-with-lease
    R-->>Y: rejected, ref moved since last fetch
    Y->>R: git fetch
    Y->>Y: inspect teammate's commit
    Y->>R: git push --force-with-lease, informed retry
```
*force-with-lease fails loudly when the remote moved underneath you, instead of silently erasing the teammate's push.*

The lease is "with" lease, not "always safe." If you fetch first and then force-push, the lease check passes even if there are commits you have seen but not incorporated. The safety is specifically: "I will not overwrite history I have never fetched." That is meaningful protection for the scenario described, and it is the only case where a force-push to a shared branch is ever appropriate.

---

## The workflow (copy this)

### Part A: Bisect a regression

```
# 1. Enter bisect mode
git bisect start

# 2. Mark the current broken state as bad
git bisect bad

# 3. Mark a known-good ancestor (tag, branch, or hash)
git bisect good <known-good-ref>

# 4. Git checks out a midpoint. Test it.
#    (run your test suite, reproduce the failure, etc.)

# 5. Report the result
git bisect good   # midpoint was fine
# OR
git bisect bad    # midpoint was broken
# OR
git bisect skip   # cannot test this commit (broken build unrelated to regression)

# 6. Repeat steps 4-5 until Git prints "X is the first bad commit"

# 7. Read the commit carefully
git show <first-bad-commit-hash>

# 8. Exit bisect mode and return to your branch
git bisect reset
```

### Part B: Automate bisect with a script

```
# Write a script that exits 0 for good, 1-127 for bad, 125 to skip
# Example: scripts/check-regression.sh
# #!/bin/sh
# npm test -- --testPathPattern="auth.test.ts"
# (exit code flows through naturally)

git bisect start
git bisect bad HEAD
git bisect good <known-good-ref>
git bisect run ./scripts/check-regression.sh

# Git runs automatically and prints the first bad commit
git bisect reset
```

### Part C: Investigate the why

```
# Who last touched each line of the suspect file?
git blame src/path/to/file.ts

# Follow a specific commit's full context
git show <hash>

# When was this string added or removed from the codebase?
git log -S "the-string-in-question" --source --all

# Find all commits whose diff matches a pattern
git log -G "regex-pattern" --source --all

# Restrict to a file
git log -S "string" -- src/path/to/file.ts
```

### Part D: Coordinated history rewrite (last resort)

```
# 1. Announce freeze on team channel. Wait for acknowledgements.

# 2. Verify the file appears in history
git log --all --full-history -- path/to/sensitive-file

# 3. Rewrite history to remove the file (verify current filter-repo syntax in docs)
git filter-repo --path path/to/sensitive-file --invert-paths

# 4. Push the rewritten history with lease
git push origin --force-with-lease main
# (repeat for any other affected branches/tags)

# 5. Broadcast: rewrite complete, everyone must re-sync
#    Option A: re-clone (cleanest)
#    Option B: git fetch origin && git reset --hard origin/main

# 6. Verify the file is absent from rewritten history
git log --all --full-history -- path/to/sensitive-file
# (should return nothing)
```

---

## Produce the artifact

### Artifact 1: Bisect session transcript template

Fill this in as you perform an actual bisect session on a regression in your codebase (or a seeded one in a practice repository).

```
## Bisect Session — [date]

**Repository:** <repo name>
**Symptom:** <one sentence describing the observable failure>
**Bad ref:** <branch or hash where regression is confirmed>
**Good ref:** <tag or hash known to be clean>
**Commits in range:** <approximate number>
**Expected steps (log₂):** <≈ N>

### Session log

| Step | Hash (short) | Result | Notes |
|------|-------------|--------|-------|
| 1    | abc1234     | bad    | test output: ... |
| 2    | def5678     | good   |       |
| 3    | ...         | ...    |       |
| N    | xyz9999     | FIRST BAD |    |

**First bad commit:** <full hash>
**Commit message:** <subject line>
**Author / date:** <author> — <date>
**Diff summary:** <1-2 sentences on what changed>

### Hygiene note

**Were any commits skipped?** Yes / No
**Reason for skips (if any):** <e.g., broken build on midpoint unrelated to regression>
**Actual steps taken vs. expected:** <N actual vs. ~log₂(range) expected>
**Conclusion on history quality:** <what does the bisect experience tell you about the team's commit hygiene?>
```

### Artifact 2: Coordinated history rewrite runbook

```
## History Rewrite Runbook — [date]

**Repository:** <full name, e.g. org/repo>
**Reason for rewrite:** <leaked secret / accidental large file / compliance requirement>
**File(s) to be removed:** <exact path(s)>
**Tool to be used:** git filter-repo (verify current version in docs before running)

---

### Pre-flight checklist

- [ ] Rotated / revoked the leaked credential (if applicable) — BEFORE touching history
- [ ] Confirmed the file appears in history: `git log --all --full-history -- <path>`
- [ ] Identified all branches and tags that contain the path
- [ ] Communicated freeze window to team — channel: ___ — time: ___
- [ ] Received acknowledgement from: ___
- [ ] Created a backup of the repository (bare clone or archive)

---

### Execution

```bash
# (run on a fresh clone of the repository)
git filter-repo --path <path> --invert-paths
git push origin --force-with-lease main
# repeat for each affected branch/tag:
# git push origin --force-with-lease <branch>
```

- [ ] Push completed without error
- [ ] force-with-lease passed (no unexpected remote commits)

---

### Team re-sync instructions (send to everyone)

"The repository history has been rewritten to remove [file]. You MUST re-sync before pushing.

**Option A — Re-clone (recommended):**
Save any uncommitted work first (git stash or git diff > patch.diff).
Then: git clone <url>

**Option B — Reset in place:**
git fetch origin
git checkout main
git reset --hard origin/main
Note: any local branches forked from the rewritten range will need rebasing."

---

### Verification

- [ ] `git log --all --full-history -- <path>` returns nothing on your local copy
- [ ] Confirmed with at least one teammate that their re-sync succeeded
- [ ] Repository size before: ___ MB / After: ___ MB (if large-file removal)
- [ ] Freeze lifted — announced at: ___
```

---

## Pitfalls

**Pitfall 1: Bisecting a history full of broken commits**
The tell: Bisect keeps landing on commits where the build fails for reasons unrelated to the regression. You mark them bad because you cannot run the test. The session converges on a commit that broke *something* but not the thing you were investigating.
Fix: Use `git bisect skip` liberally when you cannot get a clean test signal. Bisect will widen its uncertainty range but will still converge — and will honestly report "unable to tell exactly" rather than giving you a false answer. After the investigation, file a note about the broken intermediate commits so someone addresses them.

**Pitfall 2: Forgetting git bisect reset**
The tell: After the session, you are in a detached HEAD state at a historical commit, and then you accidentally commit new work there, creating commits that are not reachable from any branch.
Fix: Always run `git bisect reset` when finished — even if you interrupted the session partway through. It returns you to the branch you were on and cleans up bisect's bookkeeping. If you forget and do make commits in detached HEAD, they are still recoverable via `git reflog` for a while — but it is extra work. Make resetting the last step of every bisect session.

**Pitfall 3: Rewriting shared history without coordinating**
The tell: A developer rewrites history to clean up an accidentally committed file, force-pushes, and goes to lunch. Teammates start seeing cryptic "non-fast-forward" errors. One of them force-pushes their old history back in confusion. The sensitive file is now restored.
Fix: The coordination ceremony is not bureaucracy — it is the minimum necessary to prevent the rewrite from being undone or causing data loss. No history rewrite on shared branches without a team freeze, explicit acknowledgement, and a broadcast re-sync message. If your team is large enough that coordination is slow, the history rewrite may be so disruptive that an alternative (rotating the credential, accepting the repository size) is preferable.

**Pitfall 4: Using --force instead of --force-with-lease**
The tell: You force-push the rewritten history and later discover that a colleague's commit, pushed after your last fetch, is gone from the remote. There is no error message — the commit simply vanished from the remote.
Fix: Establish a personal rule: `--force` is never the right flag for a shared branch. `--force-with-lease` either succeeds safely or tells you something unexpected has happened. The extra characters are worth the protection.

**Pitfall 5: Treating a leaked secret as fixed by adding a deletion commit**
The tell: A developer commits a private key, realizes the mistake, and immediately commits "remove accidentally committed key." They believe the problem is solved.
Fix: The key is still visible in full detail in the original commit in the git history. Anyone with access to the repository can check out or `git show` that commit and read the key. The only remediation is: rotate the key immediately (assume compromise from the moment of push), and then optionally rewrite history to prevent future cloners from seeing it. The "delete it in a new commit" approach only removes it from the working tree — it does nothing to protect the history.

**Pitfall 6: Deleting code whose purpose you did not investigate**
The tell: Bisect identifies a commit that added a strange-looking null check. You revert it. Three days later, a different bug report appears — one that was being silently suppressed by that null check. The original author, it turns out, added it to handle malformed responses from a third-party API that still misbehaves.
Fix: Before reverting or removing any code identified by bisect, do the full blame and pickaxe archaeology. Read the commit message and any linked issue. If the original author is still on the team, ask them. Chesterton's fence is not just philosophical caution — it is a practical guard against introducing a second incident while fixing the first.

---

## Terms used

- **git bisect**: A Git subcommand that performs a binary search over commit history to find the first commit that introduced a regression. You mark a known-good commit and a known-bad commit; Git checks out midpoints for you to test.

- **bisect run**: A mode of `git bisect` in which you supply an automated test script. Git runs the script at each midpoint and uses its exit code (0 = good, 1–127 = bad, 125 = skip) to advance the session without manual input.

- **good/bad commit** (in bisect): The bisect terms for commits that pass or fail your test. "Good" means the regression is absent; "bad" means it is present. These are relative to the specific regression you are hunting — a "good" commit may have other bugs.

- **regression**: A change in behaviour where something that previously worked correctly stops working. The term implies that the code was correct at some prior point and became incorrect as a result of a specific change.

- **binary search (in bisect)**: An algorithm that repeatedly halves the search space. Given n commits, binary search finds the target in approximately log₂(n) steps — about 10 steps for 1,000 commits, about 17 for 100,000.

- **git blame**: A Git command that annotates each line of a file with the commit hash, author, and timestamp of the last commit to modify that line. Used to trace the provenance of specific code.

- **pickaxe (log -S / -G)**: The informal name for the `-S` and `-G` flags on `git log`. `-S <string>` finds commits that changed the number of occurrences of the string (added or removed it). `-G <regex>` finds commits whose diff text matches the regex. Together they let you trace when a specific string or pattern entered or left the codebase.

- **Chesterton's fence**: A principle of caution before removal: do not tear down a fence (or delete code) until you understand why it was built. Applied to code archaeology: understand why a workaround or construct exists before reverting or deleting it.

- **history rewrite**: Any operation that changes past commits — altering their content, messages, or structure — producing new commits with different hashes. Operations that rewrite history include `git commit --amend`, `git rebase`, and `git filter-repo`. Rewriting history that has been shared with others requires coordination.

- **force-with-lease**: A flag for `git push` that acts like `--force` but adds a safety check: the push only proceeds if the remote ref matches what you last fetched. If someone else pushed after your last fetch, the push is rejected, preventing you from silently overwriting their work.

- **garbage collection** (reference): Git's process of pruning unreachable objects (commits, trees, blobs that no branch, tag, or reflog entry points to) and packing remaining objects for efficiency. After a history rewrite, old objects remain on disk until garbage collection runs and removes them.

- **reflog** (reference): A log that Git maintains locally recording every time a ref (branch, HEAD) has moved, including movements caused by rebases, resets, and bisect sessions. The reflog makes it possible to recover commits that appear to have been lost, as long as enough time has not passed for them to be garbage-collected.

- **filter-repo** (mention): `git filter-repo` is the currently recommended tool for large-scale history rewrites, such as removing a file from all commits or rewriting author information across a repository. It is a third-party Python script that produces correct results faster and more safely than the older `git filter-branch`. Verify its current documentation before use, as invocation details change across versions.

---

## Going deeper

**Read:**
- The `git bisect` documentation (run `git help bisect` or consult the official Git documentation) — pay particular attention to the `bisect run` section and the explanation of `git bisect skip`.
- The `git filter-repo` project documentation (available on its GitHub repository) — before any real rewrite, read the current usage examples and the section on large repositories. Do not rely on memory or training data for exact flag syntax.
- The `git blame` documentation, specifically the `-C` flag for detecting code movement across files.

**Practice:**
- Seed a regression in a practice repository: create a branch with fifty or a hundred small commits, introduce a deliberate bug at a known commit, then bisect to find it manually. Record your session using the transcript template above.
- Write a `bisect run` script for the same seeded repository. Measure how many steps the automated session takes versus the log₂ of the commit count.
- Practice the coordinated rewrite ceremony with a teammate: create a test repository, commit a file that should not be there, then rewrite it out and have your teammate re-sync. Notice where the procedure is slow or confusing, and annotate the runbook accordingly.

**Bridge to rung 10:**
Every technique in this guide — atomic commits (rung 2), always-green trunk (rung 7), feature flags (rung 8), bisect and rewrite discipline (this lesson) — is a practice a team can follow or ignore. A team that follows them informally is fragile: practices erode under deadline pressure, new members do not know them, and there is no mechanism to enforce them. Rung 10 moves from *doing* these practices to *designing the system* that makes them the default. That means choosing and encoding a branching model, writing merge policies, setting up platform guardrails (protected branches, required status checks, CODEOWNERS), and deciding how the team evolves those choices over time. Everything you have learned as a practitioner becomes the raw material for the workflow you design as an architect.
