# The Commit as a Message to Strangers: Atomic Commits and Hygiene

> **A commit is not a save button**: it is a letter addressed to the next person who touches this code — including the version of you who forgets everything over a weekend.

**Tier:** Beginner  ·  **Lesson handle:** Take a working tree with three unrelated changes intermingled across files and, using `git add -p`, produce three atomic commits each with a proper imperative subject and a why-body, demonstrating each commit builds on its own.

---

## Intuition

Picture a room that someone has quietly rearranged while you were out. The furniture is in different places, a window is now open, and the bookshelf has been reorganized. You can see *what* changed — that much is obvious the moment you walk in. What you cannot see is *why*. Did they open the window because the room was hot, or because there is a gas leak they noticed? Did the bookshelf move to make room for a desk that is coming tomorrow, or is this permanent? Did the furniture shift because of a party, a workout, or a new cleaning routine?

A commit is you rearranging that room. The diff — the changed lines — is the furniture in its new position. Anyone reading your repository tomorrow can see the new positions perfectly well by running `git diff`. What they cannot see, unless you tell them, is why you moved things. That *why* is the entire value of a commit message.

The goal of this lesson is to make you write the note on the wall. Not the note that says "I moved the couch" — the diff already says that. The note that says "I moved the couch so the afternoon sun stops hitting the TV screen; the old position caused glare during standups." That is the message that saves the next developer ten minutes of archaeology, prevents them from undoing your change while "cleaning up," and lets them make an informed decision when the layout needs to change again.

There is a second dimension beyond the message: the *size* of the commit. If your note on the wall also describes that you fixed the stair rail, replaced a lightbulb, and repainted the guest bedroom — all in one trip — then each of those changes becomes impossible to reason about individually. You cannot undo the lightbulb without also undoing the painting. You cannot ask "which change introduced the squeak?" You cannot review the stair rail fix in isolation. This is why commits must be *atomic*: one logical change, bundled together, complete in itself.

The rest of this lesson teaches you to write the note clearly and to bundle only one room's worth of work per note.

---

## What's Actually Happening

### The Anatomy of a Good Commit Message

A commit message has two parts separated by a blank line: the **subject line** and the **body**. These are not arbitrary convention — Git itself uses this structure. When Git generates automatic messages (merge commits, revert commits), it writes a short subject and, when relevant, a body. Log commands display the subject by default and show the body on demand. Email-based patch workflows split on the blank line. The structure is load-bearing.

**The subject line** should be roughly fifty characters, starting with an imperative verb, and should complete the sentence "If applied, this commit will ___." Not "Fixed the login bug." Not "Fixing the login bug." Rather: "Fix race condition in login session expiry." Fifty characters is a soft limit that keeps one-line log views readable. Going to seventy is fine. Going to one hundred twenty means you are trying to stuff two ideas into one subject, which is a sign the commit itself may not be atomic.

**Imperative mood** is not arbitrary style. It matches the tense that Git uses for its own generated messages: "Merge branch 'feature/x' into main," "Revert 'Add user caching layer'." It reads as an instruction — applying this commit *will* fix the race condition — rather than a diary entry about what you did. This matters because you are not writing about your past; you are writing a record that future readers will apply forward in their mental model of the codebase.

**The blank line** between subject and body is mandatory if you write a body. Without it, many Git tools treat everything as the subject. `git log --oneline` will show the whole wall of text. Email patches will break. The blank line is the signal that separates the headline from the article.

**The body** is where the value lives. A good body answers:

- Why was this change necessary? What was broken, slow, confusing, or risky?
- What alternatives did you consider and why did you reject them?
- Are there side effects or follow-up actions needed?
- Is there a ticket, issue, or external reference that has more context?

The body does not need to list the files you changed. The diff already does that. It does not need to say "I updated the function in auth.js to use a different algorithm." It should say "The previous algorithm produced false positives on tokens issued across daylight-saving-time boundaries; this replaces it with HMAC-based comparison which is timezone-independent."

A commit message without a body is often fine — for a one-liner fix that is genuinely obvious from the diff, a single subject is enough. The discipline is: if there is any non-obvious *why*, write a body. The cost is thirty seconds of typing. The benefit compounds over the lifetime of the repository.

---

### Atomicity Defined

An **atomic commit** does exactly one logical thing. "Logical" is the operative word — it does not mean one file, one function, or one line. Fixing a bug might touch twelve files if the fix is consistent and the bug spans a layer. That is still one logical change. What atomic *rules out* is bundling distinct, separable concerns into a single commit:

- A refactor bundled with a new feature
- A formatting sweep bundled with a bug fix
- Two unrelated bug fixes in the same commit
- A dependency upgrade bundled with the code that uses the new API

Each of those combinations makes the commit harder to reason about in every downstream operation: code review, revert, bisect, blame.

The test for atomicity is threefold:

1. **Does it build on its own?** If you check out just this commit — none of the commits that come after it — does the code compile or parse without errors? If not, you have a broken-in-isolation commit that will defeat automated bisect.

2. **Is it testable on its own?** When continuous integration runs against this commit alone, does it pass? A commit that can only pass tests when paired with the next commit in sequence is not a unit — it is a fragment.

3. **Is it revertable on its own?** If a future team member runs `git revert <this-sha>`, does the result make sense? If reverting the "bug fix" also reverts an unrelated refactor, you have fused two things that should have been separate.

None of this requires perfection. In practice, "builds on its own" is the floor. "Tests pass on its own" is the standard you should aim for. "Perfectly self-contained with no shared context with siblings" is an ideal, not a mandate.

```mermaid
flowchart TD
    A["Check out this commit alone"] --> B{"Builds/parses<br/>without errors?"}
    B -->|No| X["Not atomic<br/>(broken in isolation)"]
    B -->|Yes| C{"Tests pass<br/>on their own?"}
    C -->|No| Y["Fragment, not a unit"]
    C -->|Yes| D{"Does a revert<br/>make sense alone?"}
    D -->|No| Z["Fused concerns, split it"]
    D -->|Yes| OK["Atomic commit"]
```
*The threefold atomicity test: fail any question and the commit is not yet a unit.*

---

### The Compounding Payoff

Atomic commits with good messages are not a formality. They are infrastructure that pays dividends across the lifetime of the repository.

**Code review becomes legible.** When a pull request contains ten atomic commits, a reviewer can read them in sequence as a narrative. Each commit is a paragraph in the story of the change. Contrast this with a single mega-commit containing two thousand changed lines: the reviewer must mentally diff the entire PR to understand intent. Small atomic commits are not just easier to write — they are dramatically easier to review.

**`git revert` becomes precise.** If a feature was introduced in one atomic commit, reverting it is one command: `git revert <sha>`. If the feature was spread across three commits mixed with unrelated changes, reverting requires manual surgery. Teams that practice atomic commits can revert a specific change in seconds. Teams that do not must spend hours untangling.

**`git bisect` becomes fast and reliable.** Bisect is a binary-search tool for regressions (covered in depth at rung 9). It checks out commits between "last known good" and "first known bad" and asks you — or a test script — to classify each one. Bisect is only useful if commits are buildable in isolation. If half your commits are "WIP," "fix," or "asdf," and many of them do not build on their own, bisect cannot narrow the regression to a single commit. You end up with a range of ten broken commits and no answer. Atomic commits are the prerequisite for bisect to work at all.

**`git blame` surfaces intent, not noise.** When you run `git blame` on a file, every line shows the commit that last touched it. If your commits are atomic with good messages, blame gives you a rich audit trail: "this line was changed because of the DST token bug, see commit abc123." If your commits are mega-blobs or WIP saves, blame shows "wip commit from three months ago" — useless. The message attached to a blame hit is the primary way future engineers understand the historical reason for a line of code.

---

### The Spectrum: From One Giant Blob to Over-Splitting

Commit granularity is a spectrum, and failure exists at both ends.

**Too coarse:** a single commit for an entire feature branch, or a daily "end of day save" commit. These defeat review, revert, and bisect. They are essentially the same as working without version control.

**Too fine:** a commit for each line edited, for each typo corrected, for each moment of uncertainty. Over-splitting makes the log noisy and forces reviewers to read dozens of micro-commits to understand a single idea. It also makes revert harder in a different way — reverting "change variable name from x to y" when that variable rename was part of a larger refactor creates a broken state.

The right granularity is one *logical change* per commit, where logical is defined by the reviewer's ability to understand it as a standalone unit. Some heuristics:

- A commit that fixes one bug: one commit.
- A commit that renames a function across the entire codebase for clarity: one commit (even if it touches thirty files).
- A commit that renames a function AND adds a new feature that uses the renamed function: two commits — the rename first, the feature second.
- A formatting sweep: one commit, explicitly labeled as such, separate from any behavioral changes.
- A dependency bump: one commit, with a body explaining why this version and what changed.

---

### Patch Mode Mechanics: `git add -p`

The main practical obstacle to atomic commits is that real working sessions are messy. You sit down to fix bug A, notice something adjacent, patch it, then realize a refactor makes bug A easier to fix, do some of that, and end up with a working tree containing three logically distinct changes spread across six files. If you `git add .` and commit, you get a mega-commit. Patch mode is the solution.

`git add -p` (equivalently `git add --patch`) enters an interactive hunk-by-hunk staging session. Git splits your diff into **hunks** — contiguous blocks of changed lines — and asks you what to do with each one. The primary options at each prompt:

- `y` — stage this hunk (yes)
- `n` — skip this hunk (no, do not stage yet)
- `s` — split the hunk into smaller hunks (when a single diff block contains two independent changes)
- `e` — manually edit the hunk (for cases where the automatic split is not fine-grained enough)
- `q` — quit the session (staged changes remain staged; unstaged remain unstaged)
- `?` — show the full list of options

The mental model: your working tree contains all changes. The staging area (also called the index) is a separate layer between your working tree and the repository. `git add -p` lets you move hunks selectively from the working tree to the staging area. Once you have staged exactly the hunks that constitute one logical change, you run `git commit`, write the message for that logical change, and then repeat `git add -p` for the next logical group.

```mermaid
flowchart TD
    H["Next hunk presented"] --> Q{"Stage this hunk?"}
    Q -->|"y - yes"| S["Hunk moves to staging area"]
    Q -->|"n - no"| Skip["Hunk stays in working tree"]
    Q -->|"s - split"| Sub["Hunk splits into smaller hunks"]
    Sub --> H
    Q -->|"e - edit"| Ed["Manually edit hunk in editor"]
    Ed --> S
    S --> More{"More hunks left?"}
    Skip --> More
    More -->|Yes| H
    More -->|No| Done["Run git commit"]
```
*Each hunk gets one of four dispositions before the group is ready to commit.*

**Splitting hunks** (`s`) works when a contiguous block of diff has two independent sub-changes separated by at least one unchanged context line. If they are truly adjacent with no unchanged lines between them, `s` will tell you the hunk cannot be split further — in that case you can use `e` to manually edit the diff patch, removing lines you do not want to stage from the hunk. This is more advanced and requires care, but it is the escape hatch when automatic splitting is insufficient.

**Editing hunks** (`e`) opens the diff in your `$EDITOR`. Lines beginning with `-` are removals; lines beginning with `+` are additions; lines beginning with a space are context. To un-stage a removal from this hunk, change the `-` to a space. To un-stage an addition, delete the `+` line entirely. Save and exit; Git applies your edited patch to the staging area. This takes practice, but it makes any granularity achievable.

A complementary tool: `git diff --staged` shows what is currently staged — exactly what will go into the next commit. Use it to verify before committing.

---

## The Workflow (Copy This)

This is the repeatable procedure for turning a messy working tree into a series of clean atomic commits.

1. **Review the full diff first.** Before touching the staging area, run `git diff` to see everything you have changed. Read it end to end. Your goal in this step is purely mental: understand what changed and start grouping it into logical buckets. Name the buckets in your head ("the DST fix," "the variable rename," "the log statement I added for debugging").

2. **Mentally group changes into logical units.** If you have three buckets, you will make three commits. Order them so each one leaves the codebase in a buildable state (usually: infrastructure/refactor first, feature second, fix third — but this depends on context).

3. **Run `git add -p` to stage the first logical group.** Walk through each hunk. Stage (`y`) the hunks that belong to your first logical unit. Skip (`n`) everything else. Split (`s`) or edit (`e`) hunks that straddle a boundary. When you have staged exactly the first group, stop.

4. **Verify what is staged.** Run `git diff --staged` to confirm the staged diff contains only the first logical change and nothing else. If something crept in, use `git restore --staged <file>` or re-run `git add -p` to clean it up.

5. **Commit with a subject and body.** Run `git commit` (without `-m`). Your editor opens. Write the subject on line 1. Leave line 2 blank. Write the body starting on line 3. Save and close. The commit is now recorded.

6. **Verify the commit builds in isolation (optional but ideal).** Run your build command or test suite. If it passes, you have a genuinely atomic commit. If it does not, you may need to amend the commit before pushing (see the Pitfalls section).

7. **Repeat for the remaining logical groups.** Go back to step 3 for each remaining bucket. After all commits are made, run `git diff` — it should be empty or show only intentionally un-staged work.

8. **Final check.** Run `git log --oneline -10` to review the messages you wrote. Ask yourself: would a stranger understand the purpose of each commit from the subject alone?

---

## Produce the Artifact

### Commit Message Template

```
<imperative verb, ~50 chars, no period>

Why this change was necessary — what was broken, risky, or misleading
about the previous behavior. What the reader needs to know that the
diff cannot tell them.

Alternatives considered and why they were rejected (optional but valuable
for non-obvious choices).

Follow-up actions or caveats, if any.

Refs: #<issue-number> or https://link-to-external-context
```

**Examples of subject lines that follow the template:**

```
Fix race condition in session token expiry across DST boundaries
Add retry backoff to outbound payment processor calls
Extract UserPermissions into its own module for testability
Remove legacy CSV import path superseded by JSON pipeline
Bump lodash to 4.17.21 to resolve prototype-pollution advisory
```

**Examples that violate the template (and why):**

```
fixed bug                    # past tense, no specifics
WIP                          # not a commit, a save point
updates                      # describes nothing
misc fixes                   # bundles multiple things
refactor + fix login         # two subjects — two commits
```

---

### Three-Changes-Into-Three-Commits Exercise

Imagine a working tree where you have made three unrelated changes during a single session:

1. Fixed a null-pointer bug in `src/auth/session.js` and `src/auth/middleware.js`
2. Renamed a confusingly named variable `tmp` to `pendingTransactions` in `src/payments/queue.js`
3. Added a console log for debugging in `src/api/router.js` that you now want to keep as a permanent info log

```mermaid
flowchart TD
    W["Working tree<br/>3 unrelated changes"] --> B1["Bucket 1: null-pointer fix<br/>(session.js, middleware.js)"]
    W --> B2["Bucket 2: rename tmp to pendingTransactions<br/>(queue.js)"]
    W --> B3["Bucket 3: debug log promoted to info log<br/>(router.js)"]
    B1 --> C1["Commit 1"]
    B2 --> C2["Commit 2"]
    B3 --> C3["Commit 3"]
```
*Three logical buckets in one messy working tree become three independent commits.*

Here is the command sequence with narration:

```bash
# Step 1: See everything at once
git diff

# --- You read through it and identify the three buckets. ---

# Step 2: Stage the null-pointer fix (bucket 1)
git add -p src/auth/session.js
# At each hunk prompt:
#   y = this hunk belongs to the null-pointer fix
#   n = this hunk is something else (unlikely in this file, but stay alert)

git add -p src/auth/middleware.js
# Same process

# Step 3: Verify the staging area contains only the fix
git diff --staged
# Read carefully — confirm only auth changes are staged

# Step 4: Commit with subject + body
git commit
# Editor opens. Type:
#
#   Fix null-pointer panic when session token is absent from request
#
#   middleware.js was dereferencing req.session.token without checking
#   for its existence. Requests without a session header caused an
#   uncaught TypeError that crashed the process rather than returning
#   a 401. Added a presence check before access in both the middleware
#   guard and the downstream session validator.
#
# Save and close.

# Step 5: Verify this commit builds alone (run your test suite or build)
npm test   # or whatever your project uses

# Step 6: Stage the variable rename (bucket 2)
git add -p src/payments/queue.js
# y for all hunks here — they are all part of the rename

git diff --staged
# Confirm: only queue.js changes involving tmp -> pendingTransactions

git commit
# Editor:
#
#   Rename `tmp` to `pendingTransactions` in payment queue
#
#   The variable name `tmp` was misleading — it implied ephemeral
#   scratch space, but this value persists across the retry loop and
#   is read by the telemetry reporter. Renaming it to its actual
#   semantic role removes a source of confusion for new contributors.
#
# Save and close.

# Step 7: Stage the debug log conversion (bucket 3)
git add src/api/router.js
# (or git add -p if only some hunks in this file belong here)

git diff --staged
git commit
# Editor:
#
#   Promote request-routing debug log to permanent info level
#
#   The console.log added during the Nov performance investigation
#   turned out to be useful in production for tracing slow routes.
#   Converted to logger.info so it appears in the structured log
#   pipeline and can be filtered by request ID.
#
# Save and close.

# Step 8: Confirm working tree is clean
git diff
# Should be empty

git log --oneline -5
# Should show three clean subject lines
```

At this point you have three commits, each of which:
- Builds on its own
- Can be reverted independently
- Has a message that explains the *why* behind the change

---

## Pitfalls

**Pitfall 1: "fix stuff" / "WIP" / "asdf" messages**
The tell: your `git log` reads like a stream of consciousness — "wip," "fix," "more fixes," "finally working," "cleanup." These messages are useless to reviewers, future debuggers, and your own future self. They tell a reader nothing about why any change was made.
Fix: adopt a personal rule that a commit does not get created until you can write a real imperative subject. If you are genuinely not ready to commit, use `git stash` to save in-progress work rather than creating a WIP commit on a shared or reviewed branch.

**Pitfall 2: Describing what instead of why**
The tell: your commit body says "Changed the loop in processItems() to use reduce() instead of forEach()" — which is exactly what the diff already shows. A body that mirrors the diff adds zero information.
Fix: ask yourself "why did I make this change?" before writing a single word. The diff shows the what. The message is for the why. "Switched to reduce() to eliminate the mutable accumulator variable that was causing a race condition under concurrent calls" is a body.

**Pitfall 3: Mega-commits that mix concerns**
The tell: a single commit that touches a refactor, a new feature, a bug fix, and a dependency upgrade all at once. The PR description has to cover four different topics. `git revert` would undo all four. `git blame` points to a commit that "does everything."
Fix: use `git add -p` to separate concerns before they are committed. If you realize the mega-commit is already in your local history but not yet pushed, you can use `git rebase -i` to split it — but that is a rung-4 technique. The easier fix is to not create the mega-commit in the first place.

**Pitfall 4: Commits that do not build in isolation**
The tell: "I'll clean up the type errors in the next commit" or "the tests will pass once I add the migration in the commit after this one." Each of these creates a commit that breaks CI if checked out alone.
Fix: the current commit must leave the codebase in a passing state. If your change logically requires two steps that must happen together for things to pass, consider whether they can be restructured so step 1 is backward-compatible and passes on its own before step 2 is added. If they genuinely cannot be separated, they are one logical change and belong in one commit.

**Pitfall 5: Using `-m` for everything so bodies never get written**
The tell: every commit in your history was created with `git commit -m "..."`. The log is full of one-liners with no body, even for changes that needed explanation.
Fix: break the habit of `-m`. Run `git commit` without flags. Your editor opens. The momentary friction of opening an editor is a feature — it creates space to actually think about what you are communicating. Reserve `-m` for genuinely trivial changes ("Fix typo in README").

**Pitfall 6: Amending a commit that has already been pushed to a shared branch**
The tell: you realize your last commit has a bad message or included too much, so you run `git commit --amend` — but you already pushed that commit. Now you need `git push --force`, which rewrites shared history and breaks your teammates' local copies.
Fix: never amend a commit that exists on a remote branch that others have pulled. If the commit is local-only (not yet pushed), amend freely. Once it is pushed, create a new follow-up commit to fix what needs fixing. The message "Fix typo in previous commit message" is not beautiful, but it is safe. Shared history is a contract; rewriting it unilaterally is a violation.

---

## Terms Used

- **Atomic commit:** A commit that contains exactly one logical change — buildable, testable, and revertable in isolation, independent of adjacent commits.

- **Commit:** A snapshot of the repository at a point in time, together with a pointer to its parent commit(s) and a message describing the change. The fundamental unit of Git history.

- **Commit body:** The free-form text that follows the blank line after the subject line in a commit message. Explains *why* the change was made, what alternatives were considered, and any caveats or follow-up actions.

- **Commit message:** The full text attached to a commit: subject line, optional blank line, optional body. The primary mechanism for communicating the intent of a change to future readers.

- **Hunk:** A contiguous block of changed lines within a diff, surrounded by context lines. `git add -p` presents changes one hunk at a time, allowing selective staging.

- **Imperative mood:** A grammatical form expressing a command or instruction ("Fix the bug," "Add the feature"). Git's own generated messages use imperative mood, and commit subject lines should match this convention.

- **`git add -p` (patch mode):** An interactive staging mode that presents diff hunks one at a time and lets you selectively stage, skip, split, or edit each hunk before committing. The primary tool for creating atomic commits from a messy working tree.

- **Staging area / index:** A layer between your working tree and the repository where changes are assembled before being committed. `git add` moves changes into the staging area; `git commit` records the staging area as a new commit.

- **Subject line:** The first line of a commit message, ideally around fifty characters, written in imperative mood. Serves as the headline of the commit and is displayed in one-line log views.

- **Revert:** The operation of creating a new commit that exactly undoes the changes introduced by a specific prior commit. Precise reverts depend on atomic commits; a revert of a mixed commit undoes all bundled changes at once.

- **Blame:** The Git operation (`git blame`) that annotates each line of a file with the commit that last modified it. The commit message attached to a blame hit is the primary audit trail for understanding why a line of code exists.

- **Buildable commit:** A commit that, when checked out in isolation, allows the project to compile and its tests to pass without needing any subsequent commit to complete it.

---

## Going Deeper

**Read:**
- The Conventional Commits specification (conventionalcommits.org) describes a structured subject-line format — `fix(auth): ...`, `feat(payments): ...` — that enables automated changelog generation. Not universal, but worth understanding as one popular convention.
- Your project's `CONTRIBUTING.md` or `COMMITS.md` (if it exists). Many mature open-source projects have explicit commit message policies. Reading one closely will sharpen your intuition.
- Tim Pope's "A Note About Git Commit Messages" (available via web search) is the canonical short essay on the fifty-character / blank-line / body convention. It is worth reading in full once.

**Practice:**
- Go through your last ten commit messages on any local project. For each one: Does it use imperative mood? Does it explain why, not just what? Could a stranger understand the intent from the subject alone? Rewrite all ten — not in Git history, just as a writing exercise — and notice where your habits break down.
- Find a real change you made recently that touched two unrelated things. Using `git add -p` on the working tree before committing is hard to practice retroactively, but you can practice on a new branch: make two intentionally mixed changes, then use `git add -p` to separate them into two commits. Run `git log --oneline` at the end to confirm they are clean.

**Bridge to rung 3:** Atomic commits with good messages are the raw material that makes pull requests useful. A pull request is a container — it holds a set of commits that, taken together, represent a complete unit of work ready for review and integration. When the commits inside that container are atomic and well-described, a reviewer can read the PR as a narrative: each commit is a step in an argument. When the commits are blobs of mixed work, the PR is a wall of noise. Rung 3 teaches you what makes a PR itself reviewable — its scope, its description, its connection to the task it is meant to accomplish — building directly on the commit hygiene you practice here.
