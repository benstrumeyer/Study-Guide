# Read Before You Write: Dry-Runs and Scoped Selects

> **The cheapest safety technique in existence**: make the tool show you what it will do, then actually read what it shows you.

**Tier:** Novice  ·  **Lesson handle:** For one real destructive operation: the exact preview step you'd run first (scoping `SELECT COUNT(*)`/`SELECT *`, or `--dry-run`/`plan`), the specific count or diff you'd expect, and one sentence on what you'd do if the preview surprised you.

---

## Intuition

There is an old rule in carpentry that every tradesperson learns early and most learn by violating once: measure twice, cut once. The logic is almost offensively simple. Wood is cheap compared to a cabinet. Time is cheap compared to a ruined piece. The act of measuring takes three seconds. The act of cutting is irreversible. So you pay the three-second premium every single time, without exception, not because you doubt your own competence but because your competence is not the point — scope is. You might have measured the right dimension on the wrong piece. You might have misread the pencil mark. You might have the tape flush on the wrong edge. None of these failures are stupidity. They are the ordinary drift between intention and reality that exists in every human system. Measuring twice does not mean you distrust yourself. It means you understand that the world you think you're operating on and the world you're actually operating on are not always the same world.

Now apply that logic to a database. You have a DELETE statement you want to run. You know what you intend to delete. You wrote the WHERE clause yourself. You are not a junior engineer making their first mistake — you have done this a hundred times. None of that matters, because the question is not whether you are competent. The question is whether your WHERE clause selects exactly the rows you believe it selects, against this schema, with this data, in this environment, right now. The only way to answer that question with confidence — not assumption, confidence — is to run the SELECT before the DELETE. Read the label before you swallow the pill.

This is rung 4's entire lesson. Everything else is detail in service of that one idea: preview before you commit. The habit is cheap. The cost of skipping it is occasionally catastrophic. That asymmetry is why the habit exists, and why engineers who have been burned exactly once tend to follow it for the rest of their careers.

---

## What's actually happening

### Why scope errors dominate the catastrophe table

When engineers talk about data disasters — the kind that get posted as post-mortems, the kind that end production incidents, the kind that make people nauseous in retrospect — the root cause is almost never logic. It is scope. Something deleted too much, or updated the wrong rows, or removed the wrong files, because the scope of the operation was different from what the operator believed.

Consider the canonical example: `UPDATE users SET verified = true`. No WHERE clause. You meant to update one user. You just updated every user in the table. Depending on your system, that could mean a few dozen rows or a few hundred million. It could mean your entire user base now appears verified, including users who should be blocked, users in verification workflows, users under fraud review. The statement was syntactically valid. It ran without error. It did exactly what SQL says it should do when you write an unscoped UPDATE. The problem was not a bug. It was a scope error: the operator's mental model said "update one row" while the command said "update every row."

The same pattern appears in every form of destructive tooling. An `rm -rf` with an unset variable that expands to nothing — `rm -rf $MYDIR/` becomes `rm -rf /` in the worst rendering of that failure. A `kubectl delete` targeting the wrong namespace because two clusters share similar names. A Terraform `destroy` aimed at staging that is actually wired to production. A file sync that treats the destination as authoritative and deletes everything not in the source. In each case the command ran, it ran correctly according to its own logic, and it destroyed something the operator did not intend to destroy.

The pattern is consistent enough that you can treat it as a law: when something goes badly wrong in an operational context, the first hypothesis is not "the tool is broken" or "there is a bug in my logic." The first hypothesis is "I operated on a larger or different scope than I intended." And the antidote to that hypothesis is to check scope before you operate, not after.

### The dry-run family of tools

Most destructive tools — and many modern tools generally — offer a preview mode. The names vary by tool and ecosystem, but the concept is identical across all of them: run the computation, show me what would happen, do not apply any changes.

`--dry-run` is the most common flag name, appearing in utilities like `rsync`, many package managers, configuration management tools, and various CLI utilities. `rsync -n` (or `rsync --dry-run`) shows you every file that would be transferred or deleted before a single byte moves.

Terraform uses `terraform plan` as its preview step. It connects to the provider, computes the delta between current infrastructure state and desired state, and prints a diff: what will be added, what will be changed, what will be destroyed. The output has explicit markers for destruction (`-` lines, or resources marked with a `destroy` annotation). You are expected to read that output before running `terraform apply`.

Kubernetes and `kubectl` accept `--dry-run=client` or `--dry-run=server` on many operations. Client-side dry-run validates your manifest locally. Server-side dry-run sends the request to the API server, which validates and admits it without persisting — giving you a more accurate preview of what would actually happen.

Ansible has `--check` mode, which executes the playbook logic but skips actual changes, reporting what would change. Chef and Puppet have analogous modes under different names.

Some tools express the concept differently: `--what-if` in PowerShell cmdlets, `--preview` in some CLIs, `--diff` to show content changes without applying them. The flag name does not matter. The habit does: before running anything destructive with an unfamiliar scope, ask the tool to show you first.

The right mental model is this: the dry-run flag costs you at most a few extra seconds. In exchange, it gives you a chance to see a four-million-row delete scope before you commit it. That is not a bad trade.

### The iron law for data work

In SQL environments, the dry-run habit has a specific, canonical form. It is not a flag — SQL does not have a `--dry-run` option on `DELETE`. Instead, the habit is: write your SELECT before your DELETE (or UPDATE or TRUNCATE). Same WHERE clause, same JOINs, same subqueries. Run the SELECT first. Confirm the count and spot-check the rows. Then change the verb.

The full sequence looks like this:

1. Write the SELECT version of your statement.
2. Run `SELECT COUNT(*)` with your WHERE clause. Look at the number.
3. Ask yourself: is that the number I expected? If your answer is "I expected about twelve and I see twelve," continue. If your answer is "I expected about twelve and I see 4,207,834," you have just caught a catastrophic scope error before it happened.
4. Run `SELECT *` (or a sample of columns) with the same WHERE, bounded with a `LIMIT` to view actual rows. Eyeball them. Do they look right? Are they from the right tenant, the right date range, the right user, the right environment?
5. If both the count and the rows look correct, swap the verb and run the destructive statement.
6. Whenever the operation touches more than a handful of rows and you have any uncertainty: wrap it in a transaction. `BEGIN` before the destructive statement, examine the row count returned by the statement, then `ROLLBACK` or `COMMIT` deliberately.

This is not paranoid. This is the workflow. Engineers who have been in the trade long enough have all either done this wrong once or watched someone else do it wrong once, and the memory is sufficiently unpleasant that the discipline sticks.

The `SELECT COUNT(*)` step deserves its own emphasis because it is the single highest-leverage moment in the whole sequence. The count is the alarm. If the count is wrong, everything downstream is wrong. Running `SELECT *` and eyeballing rows is useful but it does not substitute for the count, because a human looking at twenty rows has no reliable intuition for whether there are twelve more or four million more behind them. The count makes the scope legible.

### Transactions as an adjacent safety layer

When you are running destructive SQL that you are not fully certain about, or that involves multiple statements that need to succeed or fail together, the transaction is your second line of defense behind the preview.

`BEGIN` (or `START TRANSACTION` depending on your database dialect) opens a transaction. Anything you run inside the transaction is visible to your current session but not committed to disk. You can run your destructive statement, inspect the effect (`SELECT COUNT(*)` on the affected table, or checking the row count returned by the statement), and then decide: `COMMIT` if everything looks right, `ROLLBACK` if something looks wrong.

This is not a replacement for the SELECT-before-DELETE habit — it is a complement to it. The SELECT-before gives you a preview before you act. The transaction gives you an escape hatch after you act but before you commit. Together they create two separate checkpoints in the workflow.

One practical note: transactions do not help you if you run a long-running destructive statement that holds locks for the duration. A `DELETE` that runs for twenty minutes inside a transaction will block every other operation touching those rows for those twenty minutes. The `ROLLBACK` at the end will be correct, but the collateral damage to production availability during those twenty minutes may already be severe. Transactions are not a free pass on large, risky operations — they are one layer in a system that includes previewing scope, batching, and timing considerations (more on those in later rungs).

### The sharp edge: safety theater

This is the most important failure mode of the entire lesson, so it gets its own section.

Running `--dry-run` and then immediately running the real command without reading the output is not safety. It is the performance of safety. You have added friction to your workflow and received none of the protection. This is safety theater: the motion of a safety practice without its substance.

The theater failure is not hypothetical. It is common. The sequence goes like this: an engineer is making a change under time pressure. They know they should dry-run first. They run the dry-run. The output is a wall of text. They scroll to the bottom, see that the command "succeeded" (dry-runs typically exit 0 on success), and run the real command. Somewhere in the middle of that wall of text was a line indicating that 847 additional resources would be destroyed. They did not read it.

The protection offered by a dry-run is entirely conditional on the operator actually reading the output. This sounds obvious. It is violated constantly. The reasons are understandable — time pressure, familiarity with the operation, a quick scan that feels like a thorough read — but none of them change the outcome.

There are two specific things to read carefully in any dry-run output:

**The scope indicator.** How many things will be affected? Does that number match your expectation? If you expected a diff of five files and you see a diff of five hundred, stop. If you expected to destroy zero resources and you see three will be destroyed, stop.

**The surprises.** Anything unexpected in the diff output — resource types you did not touch, counts that seem off, actions you did not intend — is not noise. It is the exact payload the dry-run exists to deliver. A preview showing MORE than expected is not something to scroll past. It is a warning. The correct response to a surprising dry-run output is to stop, read carefully, and reconcile the surprise before proceeding.

The mental check is simple: before running the real command after a dry-run, be able to answer "what will this do and how many things will it affect?" If you cannot answer that question from memory based on what you just read, you did not really read it.

### The unset-variable class of scope errors

A special mention for shell scripting, because it produces a specific and particularly brutal variant of the scope error.

In shell scripts, unset variables expand to empty strings by default. This is a language behavior, not a bug, but it produces bugs in destructive contexts. The classic example is a cleanup script that looks like:

```bash
rm -rf "$BUILD_DIR/artifacts"
```

If `BUILD_DIR` is unset, this becomes `rm -rf "/artifacts"` — or in some constructions, effectively `rm -rf /` followed by `artifacts`. The shell does not warn you. The command runs. Depending on your environment and permissions, you may have just deleted a significant portion of your filesystem.

The preview habit for shell scripts takes a different form than for SQL. You cannot `--dry-run` an `rm`. Instead, the previews are:

- `echo "$BUILD_DIR"` before the destructive command, to verify the variable holds what you think it holds
- `ls "$BUILD_DIR/artifacts"` before removing it, to see what you are about to delete
- `set -u` at the top of your script, which causes the script to exit with an error when it encounters an unset variable rather than expanding to empty

The `set -u` flag is the single most protective line you can add to a shell script that will run destructive operations. It converts the unset-variable scope error from a silent catastrophe into a loud, immediate failure.

### LIMIT as a blast-radius cap

Some database systems support `DELETE ... LIMIT n` — a deletion that removes at most `n` rows matching the WHERE clause, even if more rows match. This is not a preview tool in the way that SELECT-before-DELETE is, but it is a complementary technique for situations where you want to cap the blast radius of an operation.

If you need to delete a large number of rows but you are uncertain of the exact scope, and your database supports it, running `DELETE ... WHERE ... LIMIT 1` first is a reasonable way to validate your WHERE clause against a real deletion without committing the full scope. You can inspect the effect, verify that the right row was deleted, then proceed with a higher limit or a batched loop.

Not all databases support `LIMIT` on `DELETE`, and the semantics vary across those that do. But the concept is worth knowing: when you are uncertain, you can scope down the operation to a single row as a verification step before expanding.

---

## The workflow (copy this)

**For SQL destructive operations:**

1. Write your statement as a SELECT: `SELECT COUNT(*) FROM table WHERE <your-conditions>`.
2. Run it. Note the count.
3. Ask: "Is this the count I expected?" If no — stop and investigate before going further.
4. Run `SELECT * FROM table WHERE <your-conditions> LIMIT 20`. Eyeball the rows. Do they look right?
5. If both checks pass, open a transaction: `BEGIN;`
6. Run the destructive statement: `DELETE FROM table WHERE <your-conditions>;` (or UPDATE)
7. Check the row count returned. Does it match the COUNT(*) from step 2?
8. If yes and you are confident: `COMMIT;`
9. If anything looks off: `ROLLBACK;` — you are now back to the starting state.

**For CLI / infrastructure operations:**

1. Identify whether the tool has a preview mode: `--dry-run`, `--check`, `--diff`, `--what-if`, `plan`, `-n`.
2. Run the preview version of the command.
3. Read the output. Specifically: how many things will be affected? Are there any unexpected changes in the list?
4. Ask: "Is the scope what I expected?" If no — stop and investigate.
5. Ask: "Are there any surprises in this diff?" If yes — read them carefully and reconcile before proceeding.
6. Only after answering both questions affirmatively: run the real command.

**For shell scripts with destructive operations:**

1. Add `set -u` at the top of the script to catch unset variables.
2. Before any destructive path operation, `echo` the path variables to verify they expand correctly.
3. If deleting a directory, `ls` it first to see what is in it.
4. Consider running the script in an environment where the destructive target is a throwaway (staging, test data, a local copy) before running against production.

---

## Produce the artifact

For one real destructive operation you own or are about to run, fill in this template:

```
Operation I am about to perform:
  [e.g., DELETE FROM user_sessions WHERE last_active < '2024-01-01']

Preview step I will run first:
  [e.g., SELECT COUNT(*) FROM user_sessions WHERE last_active < '2024-01-01']

Count / diff I expect to see:
  [e.g., "I expect somewhere between 5,000 and 50,000 rows — old inactive sessions"]

Spot-check step:
  [e.g., SELECT user_id, last_active FROM user_sessions WHERE last_active < '2024-01-01' LIMIT 20]

What I will check in the spot sample:
  [e.g., "Confirm these are real sessions with realistic last_active dates, not nulls or future dates"]

If the preview surprises me — e.g., count is outside expected range, or spot-check shows unexpected row types:
  [One sentence: e.g., "I will stop, share the count with a teammate, and re-examine the WHERE clause before proceeding."]

Transaction wrapper (yes/no and why):
  [e.g., "Yes — I will BEGIN, run the DELETE, verify row count, then COMMIT. This operation touches enough rows that I want the escape hatch."]
```

The artifact is not a form you fill out once and file away. It is a thinking tool. The act of writing "I expect between 5,000 and 50,000 rows" forces you to commit to an expectation, which means the preview result will either confirm or contradict a real expectation rather than landing in a vacuum where any number would feel acceptable.

---

## Pitfalls

**Pitfall 1: Safety theater — running the dry-run without reading it.**
The tell: you run `--dry-run` or `terraform plan`, scroll to the bottom to confirm exit code 0, and immediately run the real command. You could not say what the diff contained.
Fix: before running the real command, answer out loud or in writing: "This will affect N things, and the changes are X." If you cannot answer, you did not read it. Go back and read it.

**Pitfall 2: Drift between preview and real command.**
The tell: you ran the dry-run with one set of flags or on one target, then ran the real command with slightly different flags — a different `--namespace`, a different database connection string, a different environment variable set, a different time of day (affecting the data).
Fix: use the exact same command for both runs, substituting only the dry-run flag for the real flag. Copy-paste the command, do not retype it. If the environment changes between preview and execution, re-run the preview.

**Pitfall 3: Trusting the count without checking which rows.**
The tell: `SELECT COUNT(*)` returned 12, which is what you expected, so you ran the DELETE. But the 12 rows were from the wrong tenant or the wrong date range — the count was right, the scope was wrong.
Fix: always follow `COUNT(*)` with a `SELECT *` sample. The count confirms quantity; the sample confirms identity. Both checks are necessary.

**Pitfall 4: Running destructive SQL outside a transaction when uncertain.**
The tell: you ran the DELETE without `BEGIN`, it returned an unexpected row count, and now you are looking at an irreversible change with no escape hatch.
Fix: default to `BEGIN` + destructive statement + `COMMIT` or `ROLLBACK` for any operation where you have the slightest uncertainty. The overhead is two extra lines. The downside protection is complete rollback. This is an asymmetric trade.

**Pitfall 5: Ignoring an unexpectedly large diff.**
The tell: the dry-run shows 847 files that would be deleted. You expected about 20. You scroll past it and run the real command anyway because you are under time pressure or you assume it must be right.
Fix: treat any preview output that exceeds your expected scope as a hard stop. Do not proceed until you understand why the scope is larger than expected. "It's probably fine" has preceded many production incidents.

**Pitfall 6: Skipping the preview on familiar operations.**
The tell: you have run this DELETE a dozen times before, so you skip the SELECT-before. This time the data has changed — a JOIN behaves differently, a new index affects the query plan, someone added rows to the table since last week — and the scope is not what it was before.
Fix: the preview habit is not for unfamiliar operations only. It is reflexive. The fact that you have done something before does not mean the scope is the same. Familiarity is not scope knowledge.

---

## Terms used

- **Blast radius**: The scope of damage if an operation goes wrong — how many rows, resources, users, or systems are affected.

- **Check-before-act**: The general habit of verifying scope or state before committing a destructive action.

- **Dry-run**: A preview mode offered by many CLI tools (`--dry-run`, `--check`, `-n`, `--what-if`) that computes what a command would do and reports it without applying any changes.

- **Plan step (terraform plan)**: Terraform's specific preview command — connects to the provider, computes the delta between current and desired state, and reports what will be created, changed, or destroyed before `apply` touches anything.

- **Preview mode**: The general concept: any mechanism that shows you what an operation will do before it does it. Includes `--dry-run` flags, `terraform plan`, `kubectl --dry-run`, `rsync -n`, and the SQL SELECT-before-DELETE habit.

- **Production**: The live environment serving real users, where mistakes have real consequences. The environment where the preview habit matters most.

- **Read operation**: An operation that only observes state without changing it. `SELECT`, `ls`, `describe`, `show` — these are safe to run freely.

- **Scoped SELECT**: A `SELECT` statement that uses the same `WHERE` clause as a planned `DELETE` or `UPDATE`, used to preview the rows that would be affected.

- **Theater (safety theater)**: Running a safety practice (like a dry-run) without actually engaging with its output. The form of safety without the substance.

- **Transaction (BEGIN/ROLLBACK)**: A database mechanism that groups one or more statements into an atomic unit. Changes are not committed until you explicitly `COMMIT`; running `ROLLBACK` undoes everything since `BEGIN`.

- **Unscoped statement (missing WHERE)**: A `DELETE`, `UPDATE`, or similar SQL statement that lacks a `WHERE` clause, causing it to affect every row in the table.

- **WHERE clause**: The filtering condition in a SQL statement that determines which rows are selected, updated, or deleted. A missing or incorrect WHERE clause is the most common cause of SQL scope errors.

- **Write operation**: An operation that changes state — `DELETE`, `UPDATE`, `INSERT`, `DROP`, `rm`, `kubectl apply`, `terraform apply`. These are the operations that require preview habits.

---

## Going deeper

**Read:**
- Study your primary database's documentation on transactions: specifically how `BEGIN`, `COMMIT`, and `ROLLBACK` behave, whether auto-commit is on by default, and what happens to locks during a long-running transaction. Understanding lock behavior is important before you make transactions a reflexive habit on large operations.
- Look up `set -u`, `set -e`, and `set -o pipefail` for shell scripting. These three flags together catch a large class of scope and error-propagation failures in destructive scripts.
- Read Terraform's documentation on `plan` output, specifically how to read the resource action symbols (create, update in-place, replace, destroy). Being able to parse a plan output quickly is the entire skill.

**Practice:**
- Pick a database you work with regularly. Find a table with test data. Write a DELETE for a specific subset of rows. Before running it, go through the full SELECT-COUNT / SELECT-sample / BEGIN / DELETE / COMMIT sequence. Notice what the row count returned by DELETE matches against your COUNT(*). Do this three or four times until the sequence is automatic.
- On your next infrastructure change with Terraform or a similar tool, before running `apply`, read the `plan` output completely. Write down (or say out loud): how many resources will be created, how many changed, how many destroyed. Verify your answer against the summary line at the bottom.
- Find a shell script in your codebase that does `rm` or a similar operation. Check whether `set -u` is present. Trace every path variable used in destructive operations back to where it is set, and consider what would happen if it were unset or empty.

**Bridge to Rung 5:**
This lesson is about knowing what will happen before it happens. Rung 5 takes the next logical question: what if it happens anyway, and it goes wrong? A dry-run and a scoped SELECT protect you before the operation. Rung 5 — backups, snapshots, and rollback-first thinking — protects you after the operation, in the scenario where something unexpected slips past your preview and you need to get back to where you started. The lesson there is that "I can roll back" is not a plan until you have verified what roll back actually means: rolling back code, data, or both, through a restore path you have actually tested.
