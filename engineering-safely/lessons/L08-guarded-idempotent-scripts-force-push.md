# Guarded, Idempotent Scripts and the Force-Push Class

> **Write every operational script for the sleep-deprived version of you**: the one who will run it against the wrong environment at 2 a.m. during an incident — because eventually, one will.

**Tier:** Advanced  ·  **Lesson handle:** A guard header for a destructive script (required-target check, prod-confirmation gate, dry-run flag) in pseudocode, plus (a) the exact git reflex used instead of `push --force` and why, and (b) the specific words scanned for in an infra plan before confirming, each with a one-line implication.

---

## Intuition

Picture a large industrial punch press — the kind that stamps sheet metal into parts with several tons of force. You can't accidentally start it. Every press has a two-hand start: both hands must be on dedicated buttons simultaneously, far enough apart that you physically cannot have a hand near the die when the ram comes down. Some have a foot pedal and a key switch on top of that. The machine does not care how experienced you are, how tired you are, or how sure you are that you know what you're doing. The guard is not a suggestion. It does not check your competence. It constrains the action to only be possible when the conditions are correct, by design, for everyone, always.

The people who designed those guards were not insulting the operators. They were being honest about a universal truth: skilled, competent humans get tired and distracted. The incident reports that prompted those regulations are full of experienced workers. Experience lowers average error rate; it does not reduce it to zero. The guard architecture acknowledges this without shame and builds around it.

Your operational scripts are the punch press. The data on the other end — the production database, the live infrastructure, the shared git history — is the hand. The guards you build in are the two-hand start. They do not exist because you are careless. They exist because at 2 a.m. on hour three of an incident, you will be careless, and the machine should not let that matter.

This lesson covers two complementary ideas that together make scripts survivable. The first is **idempotency** — building scripts so that running them twice produces the same end state as running them once, which means an interrupted or uncertain run can always be safely re-run. The second is **guarding** — building scripts so that they actively refuse to do the dangerous thing unless the conditions are explicitly correct. Then we turn to a specific family of operations — force-pushes, history rewrites, infra destroys and replaces — that are so wide and irreversible that they earn their own reflexes on top of ordinary script hygiene.

---

## What's actually happening

### Idempotency: the property that makes retry safe

The word comes from mathematics: an operation is idempotent if applying it multiple times has the same effect as applying it once. Setting a variable to a value is idempotent; incrementing it is not. Turning a light on is idempotent; toggling it is not.

In operational scripts, the question is: if this script is interrupted halfway through and then run again from the beginning, does the second run safely bring the system to the desired end state, or does it double-act on work already done?

Non-idempotent scripts are a trap that gets sprung during incidents. An incident is precisely the time when you most need to re-run a script — because something was wrong, because the connection dropped, because you're not sure it completed. If re-running causes double-charges, double-emails, double-inserts, or double-deletes, the script transforms a recoverable situation into a worse one.

**Check-before-act** is the foundational pattern. Before doing something, ask whether it's already been done. Before inserting a row, check if it exists. Before creating a directory, check if it's there. Before sending a notification, check if a flag marking it sent is already set. The check and the act should ideally be atomic — a database upsert (insert-or-update) is better than a separate select followed by a conditional insert, because the latter has a race window.

**Marking work done** is check-before-act for larger units. If your script processes a list of records, each record should carry state — a `processed_at` timestamp, a `status` column, a separate tracking table — so the script can skip records it's already handled. This lets the script be re-run after any failure point and pick up where it left off rather than starting over.

**Idempotency in infrastructure** means your Terraform, Ansible, or Kubernetes manifests describe desired state and the tool reconciles the current state to that desired state. A well-written Terraform module run ten times against an already-correct environment does nothing. The danger, as we'll see, is when part of the reconciliation requires destroying and recreating something — that step is not idempotent in any meaningful sense, and it demands attention.

Idempotency is a property of the **design**, not the tooling. The tooling can help (upserts, declarative state reconciliation), but the designer has to consciously choose idempotent patterns over non-idempotent ones. The default is often non-idempotent because it's simpler to write `INSERT` than `INSERT OR REPLACE` and simpler to skip the state-tracking column. Building in idempotency is a deliberate investment that pays off exactly when everything is going wrong.

### Guards: the seatbelts that catch you when you're not thinking

A guard is any structural feature of a script that prevents a destructive action unless certain conditions are explicitly met. The key word is structural — a guard is not a note in the README, not a comment in the code, not institutional knowledge. It is code that runs and either allows or refuses the action.

**The required target argument** is the most important guard on an environment-aware destructive script. The script should not have a default environment. If you forget to specify an argument, the script should print usage and exit, not fall back to production. This is the opposite of convenience-first design, and that is the point. The inconvenience of typing `./migrate.sh staging` is trivial. The cost of forgetting to type it and silently running against prod is not.

Concretely: at the top of the script, check that `$TARGET_ENV` or your equivalent argument is set and is a recognized value. If it isn't, print an error message that tells the user exactly what they need to provide, and exit non-zero. Never fill in a default that points somewhere dangerous.

**The prod confirmation gate** is a second layer for production specifically. Even when the user has correctly specified `production` as the target, they should have to confirm. This sounds redundant, but the two-hand start is redundant too — that's what makes it work. The confirmation should be non-trivial: not a y/n prompt that a tired person will mash enter to dismiss, but a typed phrase like `I understand this will modify production data` or the name of the environment itself. A prompt asking you to type `production` is harder to dismiss on autopilot than one asking for `y`.

**The dry-run flag** lets the script be run in an inspection mode that shows exactly what it would do without doing it. This serves two purposes: it lets users verify scope before committing, and it builds trust in the script over time. The dry-run path must actually cover the dangerous code path — a dry-run flag that causes the script to take a completely different branch may not exercise the code you're trying to preview. Ideally, dry-run mode iterates through the same logic as live mode but replaces the destructive calls with print statements showing what would have been executed.

**Fail fast on unset variables** is a lower-level guard that belongs in every shell script that touches anything consequential. In bash, `set -euo pipefail` at the top of the script causes it to exit immediately on any error (`-e`), treat unset variables as errors (`-u`), and propagate pipe failures (`-o pipefail`). The `-u` flag specifically prevents the class of bug where an empty variable expands into a destructive command. The canonical example is:

```
DIR="$SOME_VAR"
rm -rf "$DIR/"
```

If `SOME_VAR` is unset and `-u` is not set, `DIR` is empty, and the command becomes `rm -rf /`. With `set -u`, the script exits at the variable expansion with a clear error. This is not a theoretical risk — it has happened in production environments, and `set -euo pipefail` is the reflex that stops it.

**Quote your variables.** An unquoted variable that contains spaces or is empty will expand in unexpected ways. `rm -rf $DIR` and `rm -rf "$DIR"` behave differently when DIR contains spaces. Quote every variable expansion unless you specifically intend word-splitting, and even then, know why.

### The force-push and history-rewrite class

`git push --force` is the most widely misunderstood dangerous operation in everyday software development. It feels routine because it's a git command, not a database command, and because it's usually done in a familiar context. But it is categorically different from an ordinary push.

An ordinary `git push` adds to the remote history. It can only succeed if the remote contains all of your local history and you're adding on top. If someone else has pushed since your last fetch, the push is rejected with a non-fast-forward error.

`git push --force` replaces the remote with your local view, regardless of what the remote currently contains. If your teammate pushed three commits since you last fetched and you `--force` push, those three commits are gone from the remote branch. They still exist in your teammate's local repository, but anyone else who pulled them, any CI run that built them, any review comment that referenced them — all of that is now pointing at history that no longer exists on the canonical branch.

This is a **one-way door** for everyone on the shared branch. Your teammate can re-push their commits, but the shared history has been rewritten. Merge commits, bisect history, blame history — all disrupted. The rule that falls out of this is simple: `--force` on a shared branch (any branch more than one person works from, any branch that's been merged into, any branch CI runs on) is essentially never correct.

The reflex that replaces it is `git push --force-with-lease`. Force-with-lease does a checked overwrite: it refuses to push if the remote ref has moved since you last fetched. Concretely, it checks the remote-tracking ref your local repository last saw (stored in `.git/refs/remotes/...`) against the current remote, and only proceeds if they match. This turns a blind overwrite into a checked overwrite. You still get to replace history — which is sometimes legitimately needed after an interactive rebase on your own feature branch — but you cannot accidentally stomp commits that were pushed after your last fetch.

When is any force-push legitimate? On branches you exclusively own and that have not been merged into any shared branch. A personal feature branch that no one else has pulled, where you want to rewrite the history before opening a pull request, is a reasonable use case. The key question is: has anyone else built on top of this history? If yes, rewriting it is a one-way door for them.

**Interactive rebase** (`git rebase -i`) and `git commit --amend` are history-rewrite operations. They are fine on commits that exist only in your local repository or on your own unshared branch. They become dangerous the moment you push the rewritten history somewhere others have pulled from. The mental model: every rewrite of already-shared history requires a `--force` push, and every `--force` push on a shared branch is a one-way door.

### The infra destroy/replace class

Terraform, Pulumi, CDK, and similar tools work by computing a diff between your declared desired state and the current actual state, then generating a plan of actions to reconcile them. Most of those actions are safe: creating a new resource, updating a tag, changing a scaling parameter. Some of them are not.

Two words in a Terraform plan demand your full attention before you type `yes`: **destroy** and **replace**.

**Destroy** means Terraform will delete a resource. For a managed DNS record or an IAM policy, deletion is often recoverable — the resource can be recreated. For a managed database instance, deletion means the data is gone unless you have a verified backup. For a Kubernetes namespace with running workloads, deletion is immediate and all resources in it go with it.

**Replace** (sometimes shown as `must be replaced` or `-/+`) is in many ways more dangerous than destroy because it's less obvious. Replace means Terraform will destroy the existing resource and create a new one. This happens when a resource attribute that cannot be updated in place is changed — the provider must delete the old resource and create a fresh one. A replace on a database instance is not an update. It is a destroy followed by a create, which means any data in the old instance that was not restored from a snapshot into the new instance is gone.

The reflex is not to refuse all destroys and replaces — sometimes they are correct and intended. The reflex is to specifically search the plan output for those words before confirming. Scan the plan. Find every line containing `destroy` or `replace`. For each one, ask: do I understand exactly what this resource is, what data or state lives in it, and what happens when it's deleted and recreated? If the answer to any of those is no, do not confirm.

Similarly, `DROP TABLE`, `DROP DATABASE`, `kubectl delete namespace`, and `DELETE FROM table` (without a WHERE clause) belong to this class. They are not wrong operations — there are correct times to use all of them. The discipline is that before you execute any of them, you have explicitly looked at what you're deleting and confirmed it's what you intend.

### Mapping back to the two axes

The lesson so far maps cleanly onto the blast radius / reversibility framework from Rung 2.

Guards primarily address **blast radius** — they reduce the chance that a destructive operation fires in a larger scope than intended, or against the wrong environment. A required target argument prevents production from being hit when you meant staging. A prod confirmation gate adds friction specifically at the widest-blast-radius target. A dry-run lets you see the scope before it's committed.

Idempotency primarily addresses **reversibility** — not by undoing what was done, but by making a re-run safe. When a script is idempotent, a partial run followed by a re-run brings you to the correct end state. The operation becomes reversible-by-retry, which is a weak but real form of recoverability.

The force-push and infra destroy/replace class sits in the **wide-and-irreversible corner** of the quadrant. Force-pushing a shared branch affects everyone downstream of that remote. Dropping a table in production affects every application reading from it. These operations earn the most careful attention: the reflex pause, the explicit check, the confirmation that you have a verified backup if data is at stake.

---

## The workflow (copy this)

**Before writing a new operational script:**

1. Ask: what is the most destructive thing this script can do, and to how many things at once? That scopes the guard investment.
2. Ask: if this script is interrupted and re-run, does it safely complete, double-act, or produce an inconsistent state? That scopes the idempotency investment.

**When writing the script:**

3. Open with `set -euo pipefail` (for shell scripts) or the equivalent fail-fast behavior for your language.
4. Parse and validate the target/environment argument at the top. If absent or unrecognized, print usage and exit non-zero. No dangerous defaults.
5. Add a dry-run flag. Structure the code so the dry-run path exercises the real logic with the destructive calls replaced by print/log statements.
6. Add a prod confirmation gate that fires when the target is production (or your highest-stakes environment). Require a typed phrase, not just y/n.
7. Implement the main logic using check-before-act patterns: look up current state before modifying it, use upserts over blind inserts, mark completed work in state that persists across runs.
8. Test the dry-run path. Confirm it covers the same branches as live mode.
9. Test interrupted-and-rerun behavior explicitly before the script goes to production use.

**When about to force-push:**

10. Stop. Ask: is this a branch only I have ever pushed, and has no one else pulled it? If yes, `--force-with-lease` is acceptable. If no, do not force-push the shared branch.
11. Use `git push --force-with-lease` instead of `git push --force`. Understand the difference: force-with-lease refuses if the remote moved since your last fetch; bare force does not.
12. After any force-push, communicate to any collaborators on that branch that history was rewritten and they need to reset.

**When about to confirm a Terraform (or equivalent) plan:**

13. Do not scan for green text and hit yes. Read the plan as a document.
14. Search specifically for the words `destroy` and `replace` (or the equivalent in your tool: `-/+`, `will be destroyed`, `forces replacement`).
15. For each destroy or replace, answer: what resource is this, what state or data lives in it, and is there a verified backup or snapshot if this turns out to be wrong?
16. Only after you have answered those questions for every destroy and replace should you confirm.

---

## Produce the artifact

### Part A: Guard header for a destructive script (pseudocode)

```
#!/usr/bin/env bash
set -euo pipefail

# ── Usage ──────────────────────────────────────────────────────────────────
# Usage: ./deploy-migrate.sh <environment> [--dry-run]
#   environment: staging | production
# ───────────────────────────────────────────────────────────────────────────

DRY_RUN=false

# 1. Parse arguments
TARGET_ENV="${1:-}"                        # no default — empty = caught below
shift || true
for arg in "$@"; do
  if [[ "$arg" == "--dry-run" ]]; then DRY_RUN=true; fi
done

# 2. Required target check
if [[ -z "$TARGET_ENV" ]]; then
  echo "ERROR: environment argument is required (staging | production)" >&2
  echo "Usage: $0 <environment> [--dry-run]" >&2
  exit 1
fi

if [[ "$TARGET_ENV" != "staging" && "$TARGET_ENV" != "production" ]]; then
  echo "ERROR: unrecognized environment '$TARGET_ENV'. Must be staging or production." >&2
  exit 1
fi

# 3. Prod confirmation gate
if [[ "$TARGET_ENV" == "production" ]]; then
  echo ""
  echo "  !! WARNING: You are about to run a destructive migration against PRODUCTION. !!"
  echo ""
  read -rp "  Type 'production' to confirm: " CONFIRM
  if [[ "$CONFIRM" != "production" ]]; then
    echo "Confirmation failed. Aborting." >&2
    exit 1
  fi
fi

# 4. Dry-run banner
if [[ "$DRY_RUN" == "true" ]]; then
  echo "[DRY RUN] No changes will be written."
fi

# ── Idempotent main logic ───────────────────────────────────────────────────

process_record() {
  local record_id="$1"

  # Check-before-act: skip if already processed
  if record_already_processed "$record_id"; then
    echo "  [SKIP] $record_id already processed"
    return 0
  fi

  if [[ "$DRY_RUN" == "true" ]]; then
    echo "  [DRY RUN] Would process record $record_id"
    return 0
  fi

  # Destructive action only here, after all guards have passed
  apply_migration "$record_id"
  mark_record_processed "$record_id"   # persists completion state for idempotency
  echo "  [DONE] $record_id"
}
```

Key properties of this header:
- `set -euo pipefail` — exits on errors, treats unset vars as errors, propagates pipe failures
- No dangerous default for `$TARGET_ENV` — missing argument aborts, not defaults to prod
- Two-layer prod protection: explicit argument + typed confirmation
- `--dry-run` flag exercises the same logic branches, only the action call is suppressed
- `record_already_processed` check makes the main loop safe to re-run

---

### Part B: Git reflex — force-with-lease instead of force

| What you might type | What you should type | Why it's safer |
|---|---|---|
| `git push --force origin feature/my-branch` | `git push --force-with-lease origin feature/my-branch` | `--force-with-lease` refuses to push if the remote ref has moved since your last fetch, preventing you from silently overwriting commits pushed by a teammate. `--force` makes no such check. |

The one-liner mental model: `--force` is a blind overwrite. `--force-with-lease` is a checked overwrite — it verifies your local view of the remote is still current before replacing it.

Only force-push branches you exclusively own and that have not been merged into any shared branch.

---

### Part C: Words to scan for in an infra plan before confirming

| Word / phrase | One-line implication |
|---|---|
| `destroy` | A resource will be permanently deleted — data, state, or config gone unless backed up. |
| `replace` / `must be replaced` / `-/+` | Resource will be destroyed and recreated — this is not an in-place update; data loss risk exists. |
| `forces replacement` | An attribute change requires full destroy+create cycle; look up which attribute triggered it. |
| `will be destroyed` | Explicit deletion phrasing in some tools; same class as `destroy`. |
| `taint` | Resource has been manually marked for forced replacement on next apply. |
| `database` / `db` in context of replace or destroy | Highest-stakes combination — confirm snapshot/backup exists and is verified before proceeding. |

Read the entire plan before confirming. Do not skim for green lines. Every line containing these words is a checkpoint, not a formality.

---

## Pitfalls

**Pitfall 1: Dangerous default target** — The script is written to default to `production` when no environment argument is supplied, on the theory that "experienced users always specify it."
The tell: the script's argument parsing has a line like `TARGET_ENV="${1:-production}"`.
Fix: Remove the default entirely. An absent argument should cause the script to print usage and exit. No default that points anywhere consequential.

**Pitfall 2: Non-idempotent script that double-acts on re-run** — A data migration script inserts rows, sends emails, or charges customers without checking whether the work was already done. Interrupted once and re-run, it does the action twice.
The tell: the main loop uses unconditional inserts or external side-effect calls (email, payment, webhook) without consulting any state that persists across runs.
Fix: Add a status/completion marker — a column, a file, a tracking table row — and check it before acting. Use database upserts over blind inserts wherever possible.

**Pitfall 3: `git push --force` as a habit** — A developer rebases their feature branch and reflexively reaches for `--force` because it's what worked last time, without thinking about whether anyone else has pulled.
The tell: `--force` appears in their shell history with no pause or verification surrounding it.
Fix: Alias `--force-with-lease` in git config so it becomes the path of least resistance. Understand that bare `--force` on any shared branch is nearly always a mistake.

**Pitfall 4: Rebasing or rewriting shared branch history** — Someone runs `git rebase -i` on a branch that other people have open PRs against, or that CI has already built, and force-pushes the result.
The tell: the team suddenly has mysterious merge conflicts on a branch no one was editing, or CI starts failing on commits that were passing before.
Fix: Treat any branch that multiple people have pulled, or that CI has run, as shared history. Rewrites on shared history require team coordination, not unilateral action.

**Pitfall 5: Confirming an infra apply without reading for destroy/replace** — An engineer runs `terraform plan`, sees mostly green additions, spots what they were expecting, and types `yes` without scrolling through the whole output.
The tell: a resource was destroyed that no one expected to be destroyed; the plan contained a `replace` notice that was skipped.
Fix: Treat the plan review as a required document read, not a visual scan. Specifically search or scroll for `destroy`, `replace`, and `-/+` before touching `yes`. For significant plans, pipe the output to a file so it can be read carefully.

**Pitfall 6: A dry-run flag that doesn't cover the destructive path** — The script's `--dry-run` mode takes a completely different branch that bypasses the dangerous logic entirely. The dry-run shows a tidy summary that doesn't reflect what the live run will actually do.
The tell: the live run hits an error or scope that the dry-run never showed.
Fix: Structure dry-run mode so it runs the same code as live mode, with only the actual write/delete calls replaced by logged descriptions. The dry-run path should be a thin wrapper around the real logic, not a parallel reimplementation.

---

## Terms used

- **Idempotency**: The property of an operation where applying it multiple times produces the same end state as applying it once. A script is idempotent if re-running it after an interruption safely completes without double-acting on work already done.

- **Check-before-act**: An idempotency pattern where each step looks up current state before modifying it, skipping the action if the desired end state is already in place.

- **Guard (guarded script)**: A structural feature of a script that prevents a destructive action unless certain conditions are explicitly met — argument present, confirmation typed, dry-run flag absent. A guard is code, not documentation.

- **Required target argument**: A script design pattern where the environment or target must be explicitly supplied as an argument; the script exits with an error if it is absent, rather than falling back to a dangerous default.

- **Confirmation prompt**: An interactive check that requires the operator to type a specific phrase before a destructive action proceeds. Meaningful confirmation prompts require a typed string (e.g., the environment name), not just `y/n`.

- **Dry-run**: A mode in which a script or tool previews what it would do without performing the destructive actions. Useful for verifying scope. Only meaningful if the dry-run path exercises the same logic as the live path.

- **Production**: The live environment serving real users or real data. The environment with the widest blast radius and the least tolerance for mistakes.

- **Force-push**: `git push --force` — replaces the remote branch with your local history regardless of what the remote currently contains. Can silently erase commits pushed by teammates.

- **`--force-with-lease`**: A git push flag that performs a checked overwrite: refuses to push if the remote ref has moved since your last fetch, preventing blind overwriting of others' commits.

- **History rewrite**: Any git operation (interactive rebase, `commit --amend`, `git reset` followed by force-push) that changes the content or ordering of already-pushed commits. A one-way door for anyone who has pulled the original history.

- **One-way door**: An action that cannot be cleanly undone — or whose undoing has significant cost or coordination burden for others. Rewriting shared history is a one-way door for every collaborator.

- **Destroy (infrastructure)**: A plan action that permanently deletes a resource. In Terraform and similar tools, shown explicitly; in SQL, equivalent to `DROP`. Data or configuration in the resource is gone unless backed up.

- **Replace (resource replacement)**: A plan action that destroys an existing resource and creates a new one in its place. Not an in-place update. Carries all the data-loss risk of a destroy.

- **Plan step (terraform plan)**: The output of a Terraform (or equivalent) dry-run that lists each action the tool will take to reconcile declared state with actual state. Must be read before confirming.

- **Blast radius**: How far the damage of a mistake spreads — how many users, records, services, or people are affected.

- **Reversibility**: How easily and completely a state change can be undone. Guards and idempotency address different aspects of reversibility.

- **Wide-and-irreversible corner**: The quadrant of the blast-radius/reversibility matrix where the most dangerous operations live — high blast radius, low reversibility. Force-pushes on shared branches and infra destroys without backups both live here.

- **Write operation**: Any operation that changes state — insert, update, delete, push, apply. Contrasted with read operations, which are generally safe to run at any time.

- **Unscoped statement (missing WHERE)**: A DELETE, UPDATE, or SELECT statement run without a WHERE clause, applying to every row in the table. A common source of catastrophic accidental wide-blast-radius operations.

- **`set -euo pipefail`**: A bash idiom that enables fail-fast behavior: exit on error (`-e`), treat unset variables as errors (`-u`), propagate failures through pipes (`-o pipefail`). Standard opening for any consequential shell script.

---

## Going deeper

**Read:**
- The git documentation on `--force-with-lease` is short and precise — read it once so you understand exactly what the lease is checking. The key detail is that it compares against your remote-tracking ref, not the live remote, which means it can be defeated if you explicitly `git fetch` right before force-pushing without reviewing what changed.
- Any post-mortem or incident report from a team that ran a non-idempotent migration during an incident will be more instructive than any theoretical description. They are not hard to find, and they follow a predictable shape.

**Practice:**
- Take a script you own that modifies state. Add `set -euo pipefail`, a required target argument with no default, and a dry-run flag. Test the dry-run path and confirm it exercises the same code branches as the live path.
- Audit your shell history: find the last time you used `git push --force` and ask whether `--force-with-lease` would have been the right call. Configure a git alias so `--force-with-lease` becomes easier to type than bare `--force`.
- The next time you run a Terraform plan or equivalent, open the raw output and specifically grep or scroll for `destroy` and `replace` before confirming. Note how many you find that you might have skimmed past.

**Bridge to Rung 9:**
Guards and idempotency are tooling-level controls. They catch a large class of accidents — the fat-finger, the wrong environment, the re-run after an interruption. But there is a class of operations where the stakes are high enough that no amount of tooling guardrails is sufficient on its own: operations that are irreversible at a scale that affects the whole business, executed in a window where mistakes compound quickly, where a single person's blind spot can be disqualifying.

For those operations, the controls that matter are human and process ones: a structured pre-mortem that asks "what would have to be true for this to go wrong?", a deliberately chosen change window that gives maximum recovery time, and a second set of eyes that is required by process — not just available if you choose to ask. Rung 9 covers when and how to layer those controls on top of the tooling guards you've built here, and why they are reserved for the specific small set of operations that earn them.
