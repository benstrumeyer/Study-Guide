# Rung 5 — Resolving Conflicts at Team Scale: Semantic, Not Just Textual

> **The hardest conflicts never show a marker**: Git catches the lines that collide; it is blind to the meaning that breaks.

**Tier:** Intermediate  ·  **Lesson handle:** Two engineered scenarios — one textual conflict resolved via diff3 narrated as ours/base/theirs, and one semantic conflict that merges cleanly but breaks the build — with a written account of how a CI gate or review step is what actually catches the second.

---

## Intuition

Picture two editors working on the same novel in separate hotel rooms, both with a printout of chapter seven. The first editor rewrites a clunky paragraph — tightening sentences, swapping the word "ran" for "sprinted." The second editor, working the same paragraph, cuts two sentences that felt redundant and adds a new one for rhythm.

When both markups come back to the manuscript room, a copy editor can see the collision immediately. Two versions of the same paragraph are sitting side by side on the desk. The clash is *visible*. The copy editor reads both, reads the original, and constructs a new version that carries both people's improvements. This is a **textual conflict**: the overlap is spatially obvious, Git flags it with markers, and a careful human can reason through it.

Now imagine a different scenario. The first editor goes through the whole novel and does a global find-and-replace: every occurrence of the character name "Thomas" becomes "Tom." Four hundred and sixty-three replacements. The second editor, meanwhile, writes three brand-new scenes in chapters nine, eleven, and fourteen — scenes where a new character named Thomas appears for the first time. Neither editor touched the same sentence. There is no overlap on the page.

When the manuscripts are merged, the copy editor sees no collision. Every paragraph looks fine. The diff is clean. And yet the novel is now broken: the new character in chapter nine is introduced as "Thomas," but every other character has been trained by four hundred previous pages to call him "Tom." The story contradicts itself — but the contradiction only becomes visible when you *read the whole thing for meaning*.

Git is the copy editor's assistant. It is extraordinarily good at the first problem and completely blind to the second. It compares text. It does not understand intent, semantics, function signatures, variable names, units of measurement, or whether two independently-green changes compose into a broken whole.

This lesson is about learning to treat conflict resolution as a reasoning problem, not a text-editing problem. "No markers remaining" is not the definition of resolved. **Build-green and tests-green is.**

---

## What's actually happening

### Conflict markers as structured data — and how diff3 surfaces the base

When Git cannot automatically merge two versions of a hunk, it writes conflict markers directly into the file. The default format looks like this:

```
<<<<<<< HEAD
sprinted down the hallway
=======
ran quickly toward the exit
>>>>>>> feature/update-verb
```

The `<<<<<<<` line labels your current branch (HEAD — "ours"). The `=======` line is the separator. The `>>>>>>>` line labels the incoming branch ("theirs"). This is the default two-way view: your version vs. their version.

The problem with the two-way view is that it tells you *what changed* but not *why*. You see two competing answers, but you do not see the shared starting point. That makes it hard to reason about what both people were actually trying to accomplish.

Git supports a three-way conflict style called **diff3** (and a refined version called **zdiff3** in newer Git releases). When you enable it, the markers expand to show a third section: the **merge base**, which is the common ancestor commit from which both branches diverged.

```
<<<<<<< HEAD
sprinted down the hallway
||||||| base
ran down the hallway
=======
ran quickly toward the exit
>>>>>>> feature/update-verb
```

Now you have structured data. The `|||||||` section is the base. Reading the three sections together:

- **Base:** "ran down the hallway" — what it said before either of you touched it.
- **Ours (HEAD):** Changed "ran" to "sprinted" — a precision/energy improvement.
- **Theirs:** Added "quickly" and changed the destination — a different flavor of the same improvement, plus a factual edit about where the character is going.

With this framing, the resolution is no longer "pick one." It's "construct the version that honors both intents." Maybe it's "sprinted quickly toward the exit." Maybe the "toward the exit" is semantically important and "sprinted down the hallway" was factually wrong. You cannot know without reading the context — but now you at least have the question framed correctly.

```mermaid
flowchart TD
    Base["Base: 'ran down the hallway'"]
    Ours["Ours (HEAD): 'sprinted down the hallway'<br/>precision/energy edit"]
    Theirs["Theirs: 'ran quickly toward the exit'<br/>destination + emphasis edit"]
    Resolve{"Construct resolution<br/>honoring both intents"}
    Result["'sprinted quickly toward the exit'"]

    Base --> Ours
    Base --> Theirs
    Ours --> Resolve
    Theirs --> Resolve
    Resolve --> Result
```
*Reading base, ours, and theirs together turns "pick a side" into "reconstruct the intent."*

Enable diff3 globally like this:

```bash
git config --global merge.conflictstyle diff3
```

Or switch to zdiff3, which handles overlapping edits more cleanly:

```bash
git config --global merge.conflictstyle zdiff3
```

Once set, every conflict you open will show the base section. Make a habit of reading all three.

### Reasoning from base-plus-both-intents instead of picking a side

The two failure modes in conflict resolution are mirror images of each other. The first is panic-picking — you look at the markers, choose one side, delete the other, and move on. The second is line-by-line carpentry — you carefully stitch lines from both sides without ever asking what the code is supposed to *do*.

The correct frame is intent-first:

1. Read the base. What was here before either of you changed it?
2. Read ours. What problem were we solving? What invariant were we trying to satisfy?
3. Read theirs. What problem were they solving? Do the two problems compose, or do they contradict?
4. Write a resolution that satisfies both intents — which sometimes means neither version verbatim.

This sounds obvious but it requires discipline under pressure. Conflicts feel like obstacles to getting back to "real work." The temptation is to resolve them as quickly as possible. Rushing is where semantic breakage gets introduced: you pick a side that is syntactically fine but wrong in meaning.

A good mergetool (a three-pane diff viewer like vimdiff, IntelliJ's built-in merge editor, or VS Code's merge editor) makes this easier because it keeps all three panels visible simultaneously. You are not reading raw markers in a text file; you are navigating a structured comparison. Learn whichever tool your team uses and learn it deliberately.

### git rerere — recording and replaying resolutions for long rebases

If you are on a long-lived branch and repeatedly rebasing onto a fast-moving integration branch, you will encounter the same conflict multiple times. The same hunk, the same markers, the same resolution you already worked out — except Git has forgotten what you decided.

**git rerere** (Reuse Recorded Resolutions) solves this. When rerere is enabled, Git records the conflict state (the before) and the resolution you applied (the after) in a local database under `.git/rr-cache`. The next time the same conflict arises — same left side, same right side — Git applies your recorded resolution automatically.

Enable it globally:

```bash
git config --global rerere.enabled true
```

When rerere fires, Git will print a message telling you it reused a recorded resolution. You should still verify the result: rerere is mechanical replay, not reasoning. If the context around the conflict has changed enough that the old resolution is now wrong, you need to override it.

Rerere is especially valuable during interactive rebases of branches with many commits. Without it, you might resolve the same conflict ten times across ten replays. With it, you resolve it once, and rerere handles the repetition.

One caveat: rerere's database is local. It does not sync to the remote. If two people are collaborating on the same long branch and both rebasing, each builds their own rerere cache independently.

```mermaid
sequenceDiagram
    participant Dev
    participant Git
    participant Cache as rerere cache

    Dev->>Git: rebase, conflict appears
    Dev->>Git: resolve conflict manually
    Git->>Cache: record before and after
    Dev->>Git: rebase continues, same conflict recurs
    Git->>Cache: check for matching recorded state
    Cache-->>Git: match found
    Git-->>Dev: resolution applied automatically
    Dev->>Dev: verify result is still correct
```
*Rerere replays a resolution you already worked out — it does not reason about whether it still applies.*

### Textual conflicts vs. semantic conflicts — Git is blind to meaning

This is the most important concept in this lesson, and it is the one most often skipped.

A **textual conflict** is one Git detects: the same lines were changed in incompatible ways by both branches. Git writes markers. You see them. You resolve them. These conflicts are annoying but legible.

A **semantic conflict** is one Git does not detect: both branches touched *different* lines, so the merge is textually clean, but the resulting code is broken because the two changes interact in a way Git cannot see.

Three concrete patterns:

**The rename-vs-new-caller.** Branch A renames a function from `calculateTotal` to `computeOrderTotal` everywhere it is called. Branch B adds a new feature that calls `calculateTotal`. The merge is clean — no overlap in the diff. But after the merge, Branch B's new feature calls a function that no longer exists. The build fails. Git never knew.

**The moved-function.** Branch A moves a utility function from `utils/math.js` into `core/arithmetic.js` and updates the import in `checkout.js`. Branch B adds a new module `cart.js` that imports the function from its old location in `utils/math.js`. Clean merge. Broken import. The file `utils/math.js` still exists (Branch A only moved the function, not deleted the file), so the error might not even be a missing-module error — it might be a subtler "function not found in this module" error that only surfaces at runtime.

**The changed-units.** Branch A refactors a pricing module to work in cents (integers) rather than dollars (floats), updating all internal arithmetic. Branch B adds a new discount calculation that feeds a dollar-amount value into the same module. The merge is clean. The arithmetic is now wrong by a factor of one hundred. No compiler, no linter, and no conflict marker will catch this. Only a test that checks the actual output will.

In all three cases, the resolution is not in the merge itself — it's in what comes after. Build the code. Run the tests. The only correct definition of "this conflict is resolved" is: **the build is green and the relevant tests pass.**

If you do not have tests that exercise the interaction between the two changes, you are relying on manual inspection of code you just merged — which means you are relying on yourself to notice the semantic problem while you are also in the middle of managing markers, pressure, and cognitive load. That is an unreliable system.

### Why "no markers left" is the wrong definition of resolved

After you edit away every `<<<<<<<` and `>>>>>>>`, Git's staging machinery is satisfied. `git status` will show the file as modified and ready to add. `git commit` will accept it. The branch will build — or it won't.

The absence of markers means only one thing: you edited the file. It does not mean:

- The logic is correct.
- Both people's intentions are honored.
- The code compiles.
- The tests pass.
- You understood what the base was trying to do.

This seems obvious when stated plainly, but under time pressure, "I cleared the markers" feels like done. The discipline is to treat marker-clearance as the *beginning* of resolution, not the end. After clearing markers, your checklist should continue: stage the file, build the project, run the affected tests, and only *then* commit.

Some teams enforce this by requiring CI to pass on rebased branches before merging. That catches textual resolutions that produced broken code. It does not catch semantic conflicts unless those conflicts are covered by tests — which is why test coverage of integration boundaries is not optional in a high-frequency integration team.

### Small frequent integration shrinks the semantic-conflict window

There is a strategic implication buried in all of this. The longer two branches diverge, the larger the surface area for both textual and semantic conflicts. Textual conflicts grow roughly linearly with divergence time — the more commits, the more lines changed, the more chances for overlap. Semantic conflicts grow faster than linearly: the more each branch changes independently, the harder it becomes to reason about their interaction.

The cleanest mitigation is not cleverer tooling. It is shorter branches. When a branch lives for hours rather than days, the delta is small, the overlap is small, and the semantic-conflict surface area is small. The reviewer can hold both changes in their head simultaneously and notice the interaction problem. When a branch lives for two weeks, no reviewer can hold that in their head, and the CI suite bears the full weight of catching semantic problems — which it only does if the relevant code paths are tested.

This is the bridge to the next rung: the question of how long branches should live is not arbitrary. It is a strategic decision with real consequences for conflict frequency, conflict severity, and the reliability of your integration process.

---

## The workflow (copy this)

Use this sequence every time you encounter a merge conflict.

**Step 1: Enable diff3 if you haven't already.**
```bash
git config --global merge.conflictstyle diff3
# or
git config --global merge.conflictstyle zdiff3
```
Do this once. It applies to all future conflicts.

**Step 2: Enable rerere if you haven't already.**
```bash
git config --global rerere.enabled true
```
Also a one-time setup. Particularly important if you rebase frequently.

**Step 3: When a merge or rebase halts, list conflicted files.**
```bash
git status
# Look for: "both modified: <file>"
```

**Step 4: Open each conflicted file in your mergetool or editor.**
```bash
git mergetool
# Or open the file directly in VS Code / IntelliJ's merge view
```

**Step 5: For each conflicting hunk, read all three sections.**
- Base (the `|||||||` section): what was here before either branch touched it.
- Ours (`<<<<<<<`): what our branch changed it to, and why.
- Theirs (`>>>>>>>`): what the incoming branch changed it to, and why.

If you cannot determine the intent from the code alone, look at the commits that introduced these changes: `git log --oneline <branch>` and `git show <sha>`.

**Step 6: Construct a resolution that honors both intents.**
Write the result directly. Do not just delete one side. Do not just concatenate both. Reason about what the correct outcome is given both sets of goals.

**Step 7: Stage the resolved file.**
```bash
git add <file>
```

**Step 8: Repeat for all conflicted files, then complete the merge or rebase.**
```bash
git merge --continue
# or
git rebase --continue
```

**Step 9: Build the project.**
```bash
# Whatever your build command is — npm run build, cargo build, make, etc.
```
If it fails, the conflict is not resolved yet. Diagnose the build error, which will often point directly to the semantic conflict you introduced.

**Step 10: Run the tests, especially for code near the conflict sites.**
```bash
# Your test command — npm test, pytest, cargo test, etc.
```
If tests fail, the conflict is not resolved yet.

**Step 11: Only when build and tests are green is the conflict resolved.**
Commit or push accordingly.

---

## Produce the artifact

Below is the conflict-resolution checklist followed by two engineered scenarios.

---

### Conflict Resolution Checklist

```
CONFLICT RESOLUTION CHECKLIST
==============================

SETUP (one-time)
[ ] merge.conflictstyle = diff3 or zdiff3 configured globally
[ ] rerere.enabled = true configured globally
[ ] Mergetool configured and tested (git mergetool or IDE merge view)

PER-CONFLICT PROCESS
[ ] Listed all conflicted files: git status
[ ] For each conflicted hunk:
    [ ] Read the BASE section (||||||| base) — what was here before both branches
    [ ] Read OURS (<<<<<<<) — what we changed and why
    [ ] Read THEIRS (>>>>>>>) — what they changed and why
    [ ] Constructed a resolution honoring BOTH intents (not just picking a side)
    [ ] Verified no markers remain: <<<<<<< ======= >>>>>>> ||||||| all gone
[ ] Staged all resolved files: git add <file>
[ ] Completed the operation: git merge --continue OR git rebase --continue

POST-RESOLUTION (mandatory)
[ ] Built the project — build is GREEN
[ ] Ran tests for code near conflict sites — tests are GREEN
[ ] Checked for semantic conflicts:
    [ ] Any function/method renamed in one branch called by new code in the other?
    [ ] Any module moved in one branch imported from old location in the other?
    [ ] Any data-model/type/unit changes in one branch consumed by new code in the other?
    [ ] Any interface changed in one branch implemented differently in the other?
[ ] If CI is available: pushed and waited for CI to pass before declaring done
```

---

### Scenario 1: Textual Conflict Resolved via diff3

**Setup.** A team is working on a small e-commerce codebase. The integration branch is `main`. Two developers branch off the same commit.

- **Developer A** (branch `feature/pricing-precision`) modifies the function that formats a price for display, changing the rounding behavior from two decimal places to dynamic precision based on the currency.
- **Developer B** (branch `feature/tax-display`) modifies the same function to append a tax-inclusive label to the displayed price.

Both branches are independently merged to a staging environment, reviewed, and approved. Developer A's branch merges to `main` first. Developer B now rebases their branch onto `main`.

**The conflict.** After `git rebase main`, Git halts on `src/utils/formatPrice.js`. The diff3 markers look like this (simplified for clarity):

```javascript
function formatPrice(amount, currency) {
<<<<<<< HEAD
  const decimals = getCurrencyDecimals(currency);
  return amount.toFixed(decimals) + ' ' + currency;
||||||| base
  return amount.toFixed(2) + ' ' + currency;
=======
  return amount.toFixed(2) + ' ' + currency + ' (incl. tax)';
>>>>>>> feature/tax-display
```

**Reading the three sections.**

- **Base:** The original: two decimal places, currency appended, no tax label.
- **Ours (HEAD = main, which now has A's change):** Dynamic decimal precision based on currency type. The currency label is still appended. No tax label.
- **Theirs (Developer B's branch):** Still hardcoded two decimal places, but the tax label is appended.

**Constructing the resolution.** Neither side is "wrong." Developer A changed how precision is determined. Developer B added a label. These are independent improvements. The resolution combines both:

```javascript
function formatPrice(amount, currency) {
  const decimals = getCurrencyDecimals(currency);
  return amount.toFixed(decimals) + ' ' + currency + ' (incl. tax)';
}
```

Developer B stages the file, continues the rebase, builds the project (no errors — the function signature is unchanged), runs the tests (the existing price-formatting tests pass; the new tax-display tests also pass), and completes the rebase.

**Why this worked.** diff3 made the base visible, which made the intent of both changes clear. Without the base, Developer B might have looked at "two competing versions" and guessed wrong about what Developer A was trying to accomplish. With the base, the reasoning is mechanical: A changed the precision logic, B added a label, both improvements apply.

---

### Scenario 2: Semantic Conflict — Clean Merge, Broken Build

**Setup.** The same codebase. Two developers branch off `main`.

- **Developer C** (branch `refactor/rename-cart-helpers`) renames the utility function `applyDiscount(price, percent)` to `applyPercentDiscount(price, percent)` throughout the codebase. They update every call site they can find: `checkout.js`, `cart.js`, `order-summary.js`, and the test files. It's a careful, thorough rename. The branch passes CI before merging.
- **Developer D** (branch `feature/loyalty-points`) adds a new loyalty-points redemption flow. As part of this, they introduce a new module `loyalty.js` that calculates the final price after applying a loyalty discount. Inside that module, they call `applyDiscount(price, percent)` — the old name, because at the time they branched, that was the correct name.

Developer C's branch merges to `main` first. Developer D now opens a PR against `main`. The PR passes automated diff checks. The reviewer looks at `loyalty.js` and the new loyalty flow, which looks correct. Nobody notices the stale function name because the reviewer is not looking at `checkout.js` and `loyalty.js` simultaneously.

**The merge.** There is no textual conflict. `loyalty.js` is a brand-new file. `checkout.js`, `cart.js`, and `order-summary.js` were untouched by Developer D. Git merges the branches without any marker. The merge commit is created.

**The break.** CI runs on the merge commit. The build step fails:

```
ReferenceError: applyDiscount is not defined
    at module.exports.applyLoyaltyDiscount (loyalty.js:14:18)
```

The function `applyDiscount` no longer exists. It was renamed three days ago on Developer C's branch, which merged before Developer D's. Developer D's branch was written against an older version of the codebase, and the semantic incompatibility — a call to a renamed function — never produced a conflict marker because the two branches never touched the same lines.

```mermaid
sequenceDiagram
    participant C as Branch C, rename
    participant Main
    participant D as Branch D, loyalty.js
    participant CI

    C->>Main: merge, applyDiscount renamed everywhere
    Note over D: branched before the rename,<br/>still calls applyDiscount
    D->>Main: merge, new file, no textual overlap
    Main->>CI: build the merge commit
    CI-->>Main: ReferenceError, applyDiscount is not defined
```
*No marker ever appears because the two branches never touch the same line — only the build catches it.*

**What actually caught it.** CI. The build failed on the merge commit. If this team had no CI and simply checked "are there any markers?", this broken code would have landed on `main`. If they had CI but a slow CI pipeline that developers skip waiting for, the same. The only reliable catches for this class of error are:

1. A CI gate that builds and tests the merge commit (not just the branch tip).
2. A reviewer who happens to look at the full picture — the new module and the recent rename — simultaneously. This is unreliable at scale.
3. Tests for the loyalty redemption flow that exercise the actual function call, which would have failed immediately on first run.

**The fix and the lesson.** Developer D updates `loyalty.js` to call `applyPercentDiscount`, the build goes green, CI passes, and the PR merges cleanly. The lesson: the conflict existed from the moment Developer D's branch diverged from the point where Developer C's rename happened. Git never knew. Only a build and test run revealed it.

---

## Pitfalls

**Pitfall 1: Deleting until it compiles.**
The tell: you open a conflicted hunk, read two versions you don't fully understand, and start deleting lines until the file parses and the markers are gone.
Fix: never resolve a conflict you cannot explain. If you don't understand what the base was doing or why either branch changed it, read the commits that introduced those changes before touching anything. `git log --oneline -10 main` and `git show <sha>` are your tools.

**Pitfall 2: Accept-theirs or accept-ours wholesale, losing one side's intent.**
The tell: you use `git checkout --ours <file>` or `git checkout --theirs <file>` as a general conflict-resolution strategy, not as a deliberate choice.
Fix: wholesale side-selection is only correct when one branch's change is entirely superseded — which happens but is rarer than it feels in the moment. Before wholesale-accepting a side, explicitly verify that the other side's changes are genuinely not needed (e.g., they were reverted or the same change was made differently on your side).

**Pitfall 3: Calling it resolved after clearing markers without building.**
The tell: `git add <file>` followed immediately by `git rebase --continue` or `git commit`, with no build step in between.
Fix: make "build the project" a physical habit after every conflict resolution, not an optional check. If the build is fast (under a minute), there is no excuse. If the build is slow, at minimum run the tests most directly related to the files you just resolved.

**Pitfall 4: Ignoring semantic conflicts because CI is slow or absent.**
The tell: the team has a CI pipeline that takes twenty minutes, so developers push and move on before it finishes, treating a green merge as done once it lands.
Fix: semantic conflicts are caught by CI, not by human review alone. A slow CI pipeline that developers ignore is functionally no CI pipeline. Invest in making CI fast enough that waiting for it is not painful — or at minimum, establish a norm that merge commits are not considered "done" until CI reports green.

**Pitfall 5: Resolving the same conflict repeatedly without rerere.**
The tell: during a long rebase with many commits, you resolve the same hunk in the same way for the third time, copying your previous resolution from a terminal buffer.
Fix: enable `rerere.enabled = true` before you start the rebase. If you are already in the middle of a rebase and rerere is off, finish this rebase manually and enable it before the next one. Rerere is a one-line config change with no downside for interactive use.

**Pitfall 6: Misreading ours/theirs during a rebase.**
The tell: during a rebase, you assume `<<<<<<< HEAD` means "my branch" — but during a rebase, HEAD refers to the branch you are rebasing *onto*, not your own branch.
Fix: during a rebase, `<<<<<<< HEAD` (ours) is the upstream branch (e.g., `main`), and `>>>>>>>` (theirs) is your commit being replayed. This is counterintuitive if you are used to merge conflicts. When in doubt, check `git status` for the message "You are currently rebasing branch X onto commit Y" to orient yourself, or use a mergetool that labels the panels explicitly.

---

## Terms used

- **Merge conflict** — a state Git enters when two branches have made incompatible changes to the same region of a file, requiring human judgment to produce a single unified version.

- **Conflict markers** — the `<<<<<<<`, `=======`, and `>>>>>>>` lines (and in diff3 mode, `|||||||`) Git writes directly into conflicted files to delimit the competing versions of a hunk.

- **Ours** — in a merge conflict, the version belonging to the branch currently checked out (HEAD). During a rebase, "ours" refers to the branch being rebased *onto*, which is counterintuitive.

- **Theirs** — in a merge conflict, the version belonging to the incoming branch. During a rebase, "theirs" refers to the commit from your own branch that is being replayed.

- **Merge base** — the most recent common ancestor commit of two branches; the point at which they diverged. diff3 mode surfaces this as the middle section in a conflict marker.

- **diff3 / zdiff3 conflict style** — a Git merge conflict display mode (configured via `merge.conflictstyle`) that shows three sections in each conflicting hunk: ours, the merge base, and theirs. zdiff3 is a refined variant that handles overlapping edits more cleanly. Enabled with `git config --global merge.conflictstyle diff3`.

- **git rerere** — (Reuse Recorded Resolutions) a Git feature that records how you resolved a conflict and automatically replays that resolution the next time the identical conflict arises. Enabled with `git config --global rerere.enabled true`.

- **Textual conflict** — a conflict Git can detect: the same lines were modified by both branches in incompatible ways. Git writes markers and stops. Resolvable by human reasoning over the three sections.

- **Semantic conflict** — a conflict Git cannot detect: two branches each make changes to different lines, so the merge is textually clean, but the combined result is semantically broken — a renamed function still called by its old name, a moved module imported from its old path, a changed unit consumed by code expecting the old unit. Only a build or test run catches these.

- **Build-green definition of resolved** — the principle that a merge conflict is not resolved until the project builds successfully and the relevant tests pass. Clearing markers is a necessary but not sufficient condition.

- **Mergetool** — a graphical or terminal-based three-pane diff viewer invoked by `git mergetool` that displays the base, ours, and theirs panels simultaneously, making it easier to reason about and construct a correct resolution.

- **Hunk** — a contiguous block of changed lines within a diff or conflict. A single file may contain multiple hunks, each representing an independent region of change.

---

## Going deeper

**Read:**
- The Git documentation for `merge.conflictstyle` explains diff3 and zdiff3 options. The documentation for `git rerere` explains what is recorded, where it is stored, and how to inspect or clear the cache.
- Git's merge strategies page describes the `ort` strategy (the default since Git 2.33) and how it differs from the older `recursive` strategy, particularly around rename detection — which is directly relevant to the rename-vs-new-caller semantic conflict pattern.

**Practice:**
- Set `rerere.enabled = true` and `merge.conflictstyle = zdiff3` in your global config right now, before your next conflict.
- Engineer the two scenarios from this lesson's artifact in a toy repository: create a textual conflict deliberately (two branches editing the same function) and a semantic conflict (branch A renames a function, branch B adds a call to the old name). Merge them, observe what Git does and does not catch, and practice the checklist.
- Use `git mergetool` on a real conflict if you have been resolving conflicts in raw text. The three-pane view materially reduces the cognitive load.

**Bridge to Rung 6:**
If the root cause of severe semantic conflicts is long-lived branches that accumulate large deltas from `main`, then the natural question is: how long should a branch live? The answer is not purely a personal or team preference — it is a strategic decision with first-order consequences for conflict frequency, conflict severity, and integration reliability. Rung 6 maps the full landscape of branching models — Git-Flow, GitHub Flow, and trunk-based development — examining how they differ on exactly this variable, and what context each one fits.
