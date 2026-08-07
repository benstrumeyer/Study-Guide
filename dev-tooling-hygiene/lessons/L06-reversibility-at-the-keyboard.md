# Reversibility at the Keyboard

> If a mistake costs thirty seconds to undo, you can afford to make more mistakes. Reversibility isn't the cautious choice — it's the one that lets you keep moving fast.

**Tier:** Intermediate
**Lesson handle:** `dev-tooling-hygiene/L06`

## TL;DR

Speed doesn't come from skipping safety steps — it comes from making steps cheap to reverse so you never have to slow down to double-check them. Branch even when you're solo, commit before you're sure, dry-run before the real invocation, `SELECT` before you `DELETE`, `LIMIT` before you trust a predicate. Each of these costs a few keystrokes and turns a possible disaster into a `git reset` or a re-run. The reflog is the safety net under all of this on the git side — but it's local-only, it expires, and a fresh clone doesn't have one. Know that before you lean on it.

## Intuition

Two engineers, same task: rewrite a migration script that touches 40,000 rows. Engineer A writes the `DELETE`, stares at the `WHERE` clause for a full minute, reads it three times, then runs it — total time: two minutes of held breath. Engineer B runs the identical `WHERE` clause as a `SELECT` first, sees `1,900` rows come back where they expected `19`, catches a boolean flip in four seconds, fixes it, and runs the real thing with actual confidence — total time: twenty seconds, no held breath.

Engineer B isn't more careful. Engineer B built a workflow where checking is nearly free, so they check every time instead of budgeting attention for the one time it matters. That's the whole lesson: reversibility isn't a tax on speed, it's what lets you stop paying the much larger tax of caution-as-vigilance. Careful attention is a depletable resource and it silently degrades under deadline pressure — the tenth deploy of the day gets less scrutiny than the first, and that's exactly the deploy the mistake happens on. A cheap undo doesn't degrade. It's still there at the tenth deploy same as the first.

## What's actually happening

There's a small set of local moves that convert "this is now expensive to undo" into "this is now nearly free to undo," and they all share the same shape: **do the risky thing on a copy, or preview it before you commit to it, so the real version only ever runs once it's already been proven safe.**

```mermaid
flowchart LR
    A[About to do<br/>something risky] --> B{Can I preview<br/>or copy first?}
    B -->|yes, cheaply| C[Do it on the copy /<br/>preview / dry run]
    C --> D[Confirm it looks right]
    D --> E[Now do the real thing —<br/>with evidence, not hope]
    B -->|"no (rare)"| F[Slow down for real —<br/>this is genuinely irreversible]
```
*The fork that matters: is a preview cheap here? If yes, take it — it's nearly free. If no, that's the rare case that deserves actual ceremony.*

Claude Code's Auto mode gives you a free signal for which operations land on the right side of that fork by default: it blocks `git reset --hard`, `git checkout -- .`, `git restore .`, `git clean -fd`, force-push, `git stash drop`/`clear`, and amending a commit you didn't just create — unless you explicitly ask for it in the moment. Anthropic didn't pick that list randomly. Those are the git operations that destroy local, uncommitted, or unpushed state with no prompt and no easy undo. It's a useful cross-check: if you find yourself running one of those commands as a reflex, on autopilot, that's exactly the reflex this lesson is about retraining — not because the command is forbidden, but because it's the one category where "make it reversible first" actually requires a half-second of thought instead of being automatic.

The other half of "what's actually happening" is honesty about what your safety net actually covers. The git reflog is real, and it saves people constantly — but it has three properties worth knowing cold before you rely on it under pressure:

- **Local-only.** The reflog lives in `.git/logs/` on the machine that made the commits. It doesn't get pushed, cloned, or backed up with the repo. If you `rm -rf` the repo directory or the machine dies, the reflog dies with it.
- **It expires.** Reachable commits sit in the reflog roughly 90 days by default; unreachable ones (already dropped from history) closer to 30. Past that window, `git gc` is allowed to actually delete the objects.
- **A fresh clone has none.** `git clone` gives you the branches and tags, not the history of every reset, rebase, and amend that happened on someone else's machine. If you clone a repo, do something destructive, and want to undo it, there's no reflog trail — you're relying on whatever the remote actually has refs to.

None of that means the reflog is unreliable — for the case it's built for (I just did something dumb on my own machine within the last few months) it works essentially every time. It means the reflog is a recovery mechanism, not a reason to skip the cheaper move of just committing first.

## The workflow (copy this)

A short loop you can run without thinking about it, for the situations that come up constantly:

**Starting any work, solo or not:**
```bash
git checkout -b explore/whatever-idea
```
Branching costs one command and gives you a clean `master`/`main` to fall back to no matter how the experiment goes. "I'm the only one touching this repo" is not a reason to skip it — it's a reason it's even cheaper, because there's no coordination overhead.

**Mid-experiment, before you're sure it's right:**
```bash
git add -A && git commit -m "wip: attempt at X, not fully working"
```
Commit before confidence, not after. A commit you're not proud of still gives the reflog and the branch history something to recover to. You can always squash or rewrite the message later — you can't recover a state you never committed.

**Trying something in parallel without disturbing your current branch:**
```bash
git worktree add ../repo-experiment explore/whatever-idea
```
A worktree is a second working directory checked out from the same repo, running in parallel to whatever's open in your main one — no stashing, no context-switch tax, and no risk of the experiment's half-finished state bleeding into the branch you actually care about.

**Before running any command whose real invocation is destructive or hard to undo:**
```bash
some-cli --dry-run
rsync -av --dry-run src/ dest/
terraform plan          # the "dry run" for infra changes
```
If the tool has a preview mode, that preview is the actual first step of running it — not an optional extra you skip when you're confident.

**Before converting a read into a write in SQL:**
```sql
-- 1. Run this first, with the EXACT WHERE clause you intend to use
SELECT COUNT(*), * FROM orders WHERE status = 'cancelled' AND created_at < '2026-01-01' LIMIT 20;

-- 2. Confirm the row count and a few sample rows match what you expect

-- 3. Only then, same WHERE clause, verbatim:
DELETE FROM orders WHERE status = 'cancelled' AND created_at < '2026-01-01';
```
The `SELECT` and the `DELETE` should differ only in the verb. If you retype the `WHERE` clause instead of copy-pasting it, you've reintroduced the exact risk the preview was supposed to remove.

**Before trusting a predicate you just wrote, on anything with side effects:**
```sql
SELECT COUNT(*) FROM users WHERE last_login < NOW() - INTERVAL '2 years';
-- expecting ~200? seeing 40,000 means the predicate is wrong, not the data
```
```bash
find . -name "*.tmp" | wc -l   # count before you pipe to xargs rm
```
A row count or file count that's off by two orders of magnitude is usually a caught bug, not a coincidence. This is the cheapest possible check and it catches the single most common category of "I meant to touch 200 rows, I touched 40,000."

## The cheap substitute

| Risky reflex | What it costs you when it's wrong | Cheap substitute | Extra cost of the substitute |
|---|---|---|---|
| Working straight on `main`/`master` | A bad experiment is now mixed into the branch everyone (including future-you) treats as ground truth | `git checkout -b <name>` before starting | One command, forgotten instantly |
| Only committing once something "works" | A half-day of exploration with no fallback state if the last hour breaks it | Commit early, commit ugly, clean up the message later | Zero — commits are free |
| Stashing to context-switch | Stash entries are easy to forget, lose, or apply to the wrong branch | `git worktree add` for real parallel work | A second checkout on disk (cheap; not a second clone) |
| Running the real command and seeing what happens | Whatever the command actually does, done for real, on real data/infra | `--dry-run` / `plan` / preview mode first | One extra invocation, usually seconds |
| Writing the `DELETE`/`UPDATE` and trusting the `WHERE` | Wrong rows modified or gone, at whatever scale the predicate actually matched | `SELECT` with the identical `WHERE` first, check the count | One query, and you already had to write the clause anyway |
| Trusting a predicate because it "should" match the right set | Silent mismatch caught only after the write already ran | `LIMIT`/`COUNT` sanity check before trusting it in a write | Seconds |

## Produce the artifact

Two small, durable things — a project-level checklist you actually keep near the terminal, and one settings tweak that makes the cheap habit the default instead of something you have to remember.

**1. A "before I run this for real" checklist** — drop this in a repo's `docs/` or just keep it as a gist you paste from:

```markdown
## Before the real invocation

- [ ] Is there a --dry-run / plan / preview mode? Run it first.
- [ ] Am I about to convert a SELECT into a DELETE/UPDATE? Run the SELECT
      with the *identical* WHERE clause and check the row count first.
- [ ] Does the predicate's expected match count look like the actual
      match count, within an order of magnitude?
- [ ] Am I on a branch, not main? (git branch --show-current)
- [ ] Is there an uncommitted pile of work that would vanish if this
      goes wrong? Commit it first, even ugly.
```

**2. A settings nudge, not a workflow change.** If you're on Claude Code, check that Auto mode's default git-safety blocklist isn't something you've overridden with a broad allowlist rule. A rule like `"Bash(git *)"` in `permissions.allow` defeats the exact protection described above — it means force-push and `reset --hard` stop prompting even in Auto mode. Scope it instead:

```json
{
  "permissions": {
    "allow": [
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git checkout -b *)",
      "Bash(git worktree *)",
      "Bash(git diff *)",
      "Bash(git log *)"
    ]
  }
}
```
That allowlist covers the moves this lesson is about — branching, committing, worktrees — without silently re-enabling the destructive ones Auto mode already blocks for a reason. See [L05 — Agentic Workflow Hygiene](./L05-agentic-workflow-hygiene.md) for the full allow/deny/ask mechanism this is built on.

## What this costs you

Honestly: almost nothing, for the specific moves in this lesson. A branch, a commit, a `SELECT`, a `--dry-run` invocation — each is seconds, and each one you'd have spent anyway thinking about whether to trust the real thing. The entire pitch of this lesson is that these particular habits are net speed gains, not a tradeoff — the checking they replace was slower than the checking they add.

Where it's a real tradeoff: a genuine solo throwaway prototype — a script you'll run once, on synthetic data, that you'll delete in an hour — doesn't need a branch or a dry run. Ceremony there is pure overhead with no offsetting risk. The judgment call is just "does this touch anything I'd be sad to lose or embarrassed to have gotten wrong" — if no, skip the workflow, that's what "contextual" means. The habits in this lesson earn their keep specifically on real data, real infra, or anything more than a few minutes from being thrown away.

## Pitfalls

- **Retyping the WHERE clause "from memory" for the DELETE instead of reusing exactly what you ran as the SELECT.** This is the single most common way the whole technique fails — the preview and the real thing have to be the *same query*, or you've previewed something other than what you're about to run.
- **Treating the reflog as a backup instead of a recovery mechanism.** It's for "I just did something dumb a minute ago on this machine," not "I need last month's history back" or "I need this from a machine that isn't the one in front of me."
- **Branching but never committing.** A branch with nothing committed on it protects nothing — the risky move was leaving work uncommitted, and the branch alone doesn't fix that.
- **Dry-running a command whose dry-run mode doesn't actually exercise the failure path** (some `--dry-run` flags skip validation that only runs for real). Worth a quick skim of what the flag actually claims to check before trusting it fully for something high-stakes.
- **Using a worktree but editing the same untracked files (like a local `.env`) that both checkouts share on disk.** Worktrees isolate the git state, not necessarily every file outside git's view.

## Common misconception

> "Being reversible means being slow and careful."

Backwards. Reversibility is what lets you stop being slow and careful, because the failure mode it protects against is cheap to fix instead of requiring you to have prevented it in the first place. The engineer who commits constantly, branches for everything, and previews before every destructive command isn't the cautious one in the room — they're usually the fastest, because they're not the one who has to stop and reconstruct three hours of lost work.

> "The reflog has my back, so I don't need to commit until I'm done."

The reflog only has entries for things you actually did — commits, resets, checkouts. Work that was never committed never entered the reflog at all. It recovers you from destructive git operations on committed history; it does not recover uncommitted changes in your working directory.

## Check yourself

<details>
<summary>You're about to run a DELETE with a WHERE clause you just wrote. What's the one-line habit that catches most mistakes here, and why does it have to be the identical clause rather than a similar one?</summary>

Run a `SELECT` (or `SELECT COUNT(*)`) with the exact same `WHERE` clause first, and check the row count/sample against what you expect. It has to be identical, not similar, because the whole point is previewing what the real statement will actually match — if you retype the clause "close enough," you've validated a different query than the one you're about to run.
</details>

<details>
<summary>Why doesn't cloning a repo give you the previous owner's reflog, and what does that mean practically?</summary>

The reflog lives in `.git/logs/` on the machine where the operations happened — it's not part of the objects or refs that `git clone` transfers. Practically: if you clone a repo and do something destructive, you can't reflog your way back to a state that only ever existed on someone else's machine (or your own machine before a fresh clone) — you're limited to whatever the remote's actual refs still point to.
</details>

<details>
<summary>Name three git operations Claude Code's Auto mode blocks by default, and what they have in common.</summary>

Examples: `git reset --hard`, `git clean -fd`, force-push, `git checkout -- .`/`git restore .`, amending a commit you didn't just create, `git stash drop`/`clear`. They have in common that they destroy local, uncommitted, or unpushed state, typically with no prompt of their own and no easy undo once run.
</details>

<details>
<summary>You're prototyping something you'll delete in an hour, on fake data. Do you still branch and commit constantly?</summary>

Not necessarily — this is the contextual case. If there's genuinely nothing here you'd be sad to lose or embarrassed to have gotten wrong, the ceremony is pure overhead with no offsetting risk, and it's fine to skip it. The habits earn their keep on real data, real infra, or anything you'd actually mind losing.
</details>

<details>
<summary>What's wrong with a Claude Code allowlist rule like "Bash(git *)" in the context of this lesson?</summary>

It's too broad — it re-enables auto-approval for the destructive git operations (force-push, `reset --hard`, etc.) that Auto mode deliberately blocks by default, undoing exactly the safety signal this lesson leans on. Scope the allowlist to the specific safe subcommands you actually want auto-approved (`git add`, `git commit`, `git checkout -b`, `git worktree`, `git diff`, `git log`) instead of the whole `git` surface.
</details>

<details>
<summary>You ran a predicate expecting it to match ~200 rows and it matched 40,000. What do you do before running the write?</summary>

Treat the mismatch as a caught bug, not a coincidence — stop and re-examine the predicate rather than proceeding. An order-of-magnitude gap between expected and actual matches is one of the cheapest and most reliable signals that something in the `WHERE` clause is wrong (a boolean flip, a missing condition, a join fan-out), and it's exactly what the `SELECT`-before-`DELETE` habit is designed to surface.
</details>

## Terms used

See [dictionary](../dictionary.md) for: reflog, worktree, dry-run, allowlist, Auto mode.

## Going deeper

- [L02 — The YOLO Catalogue](./L02-the-yolo-catalogue.md) — the broader family of skip-the-check affordances this lesson's git/SQL moves are specific instances of
- [L05 — Agentic Workflow Hygiene](./L05-agentic-workflow-hygiene.md) — the allow/deny/ask mechanism behind the settings artifact above, and why bypass belongs in a container
- [L07 — The Verification Habit](./L07-the-verification-habit.md) — what to do once the reversible step has run: actually reading the output, not just trusting it worked
- [../git-workflow/_index.md](../../git-workflow/_index.md) — team-level git conventions (this lesson is the solo-keyboard habits, not the team process)
- [../production-access-discipline/_index.md](../../production-access-discipline/_index.md) — the human-approval path to prod this lesson's local moves are building toward
