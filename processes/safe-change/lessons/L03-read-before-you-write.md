# Read Before You Write

> Measuring exact scope with dry-runs, counts, and scoped selects so blast radius is a known number, not a guess.

**Tier:** Novice · **Lesson handle:** The COUNT result and scoped SELECT for a real mutating op, pasted alongside the intended write

---

## Intuition

Imagine you're a surgeon. Before you make an incision you look at the X-ray, you confirm the patient's name on the wristband, you count the instruments on the tray. You do not pick up the scalpel and start cutting while you are still deciding where. That pre-operative pause feels slow when you are eager to get going, but it is the entire reason the profession has a survivable error rate.

Working with a glue stack — the tangle of REST calls, webhooks, sync jobs, and AI-generated scripts that wire Interpret's SaaS tools together — is the same discipline applied to data. The participants in the GEG panel are real people. Their consent records, their payment eligibility, their demographic profiles: these are not test rows. Before you run any statement that changes them, you must know, in a real number, how many rows you are about to touch. "About forty" is not a number. Forty thousand is a number, and it is the number that will be on your mind at three in the morning if you skip this step.

This lesson is about the mandatory pause before the knife: the read that must precede every write.

---

## What's actually happening

### The anatomy of a mutating operation

Every dangerous operation in a glue stack has two parts that most engineers only write one of: the **selector** (which rows does this touch?) and the **mutation** (what happens to those rows?). The selector lives in the `WHERE` clause of a SQL statement, in the filter parameters of an API call, in the `--filter` flag of a CLI sync command. The mutation lives in the `UPDATE`, `DELETE`, `POST /bulk`, or `PUT` that follows.

Most accidents happen because the selector was written quickly, inferred from context, or copy-pasted from a slightly different previous operation — and nobody verified it before the mutation ran.

Here is the canonical failure. You want to deactivate participants from a specific research cohort that wrapped up in Q1. The cohort has roughly forty people. You write:

```sql
UPDATE participants
SET status = 'inactive'
WHERE cohort_tag = 'q1-entertainment-study';
```

You run it. The status column updates. You check a few rows. It looks right. Then, two hours later, a researcher calls: her survey invitation list just came back empty for a 40,000-person send. It turns out `cohort_tag` was populated on the cohort record but also auto-propagated to every participant who had ever *appeared* in a Q1 study — across years, across panels. Your forty became forty thousand.

This is not a hypothetical. Variants of this story happen on every team that works with relational data and moves fast. The selector felt correct. It targeted the right column. The values matched what you expected. It was still wrong.

### Why AI-generated scripts multiply the risk

When you are working in a stack that contains Lovable-scaffolded UIs, Base44 automations, Claude-generated migration scripts, or Cursor-suggested bulk updates, you have an additional surface for selector bugs. The model producing the script had your description of the intent, but it did not have the actual data distribution. It wrote a `WHERE` clause that matches what you said you wanted. It cannot know that `cohort_tag` was propagated differently than you assumed. It cannot know that `status = 'pending'` includes a sub-population of minors who have a COPPA hold flag that should exempt them.

An AI-generated script must be read by a human who understands the actual data before it is executed. That is not a slight against the tools — it is the same bar you apply to junior engineer code before it ships. The tool gave you a draft. You are the reviewer. The review step is a `SELECT` statement.

### The COUNT and the scoped SELECT

The two instruments of the pre-operative pause are:

**1. `SELECT COUNT(*)`** — run the exact `WHERE` clause from your intended mutation, but wrapped in a count. This tells you the blast radius as a number. If you expected forty and the number is forty thousand, you stop. You do not continue with "well, let me just check a few rows." You stop, you read the WHERE clause again, and you figure out why the count is wrong.

```sql
-- Before:
SELECT COUNT(*)
FROM participants
WHERE cohort_tag = 'q1-entertainment-study';
-- Expected: ~40. Actual: 41,203. STOP.

-- The mutation you intended to run:
UPDATE participants
SET status = 'inactive'
WHERE cohort_tag = 'q1-entertainment-study';
```

**2. Scoped SELECT** — pull the actual rows (or a representative sample) with a `SELECT *` or `SELECT id, name, status, ...` using the same WHERE clause. Eyeball them. Do they look like the people you meant to touch? Is there a participant ID in there you recognize as a test account when you expected real participants, or vice versa? Does the `cohort_tag` value on these rows match your mental model of the data?

```sql
SELECT id, email, status, cohort_tag, panel_id
FROM participants
WHERE cohort_tag = 'q1-entertainment-study'
LIMIT 20;
```

You are not auditing every row. You are looking for the thing that is obviously wrong: a status value you did not expect, a panel_id from the wrong cohort, an email domain that belongs to internal test accounts when you thought you were targeting real panelists.

### Dry-run and plan flags

SQL is not the only place your glue stack runs mutations. Sync tools, ETL pipelines, migration CLIs, and payment-processing scripts all have analogs to the COUNT + SELECT pattern: the dry-run flag.

- `--dry-run` on most CLI sync tools prints what *would* happen without making changes.
- `terraform plan` shows every resource that will be created, modified, or destroyed.
- Migration libraries often expose a `--preview` or `--no-execute` mode.

The discipline is the same: run the dry-run first. Read the output. Count the operations listed. If the tool says it will upsert 40,000 incentive records and you expected 40, you stop.

A critical warning: dry-run output only helps if you actually read it. "I ran the dry-run" is not the same as "I read the dry-run output and the numbers matched my expectation." The dry-run is a read. It is only useful if you interpret it.

### Scoping as an active lever

The pre-operative pause does more than detect bad selectors. It also gives you a chance to deliberately narrow scope so that even a residual bug is contained.

If you must update a cohort, update one panel at a time. Add `AND panel_id = 'geg-panel-alpha'` to your WHERE clause. Run the count. Run the scoped SELECT. Execute. Verify the result. Then move to the next panel. This is slower than a bulk operation across the whole database. It is slower in the same way that a surgeon operating on one organ at a time is slower than operating on all of them simultaneously.

When your selector is narrow, a wrong write is still wrong — but it touches one panel instead of the full GEG participant list. That is the difference between a recoverable incident and a COPPA-reportable event.

Test accounts and sandbox environments are the most powerful scoping tool available. If you have a test participant record, run your mutation against that record first. Verify the result. Then widen scope. If your stack has no test data, that is its own finding — document it, because the absence of a safe target for pre-flight checks is a risk.

### The trap: verifying the count with the same buggy query

There is a subtle failure mode that looks like due diligence but is not. You write:

```sql
-- "Check"
SELECT COUNT(*) FROM participants WHERE cohort_tag = 'q1-entertainment-study';
-- Returns 41,203

-- Mutation
DELETE FROM participants WHERE cohort_tag = 'q1-entertainment-study';
```

You ran a count. The count said 41,203. You deleted 41,203 rows. You call this "I verified the scope." But you verified nothing except that the selector is internally consistent. If the selector is wrong — if `cohort_tag = 'q1-entertainment-study'` matches a population you did not intend — the count and the mutation will both be wrong in the same direction.

Verification means checking the selector independently. Pull a sample of the rows returned and ask: "Do these look right?" Look up a few participant IDs in the upstream CRM and confirm they belong to the cohort you intended. Ask a researcher who owns the panel whether the count sounds right. Run a cross-check query from a different angle:

```sql
-- Cross-check: how many of the matched rows are in the panel you intended?
SELECT panel_id, COUNT(*) as n
FROM participants
WHERE cohort_tag = 'q1-entertainment-study'
GROUP BY panel_id;
```

If you expected everything to be in one panel and you see ten panels in the output, the selector is wrong.

---

## The workflow (copy this)

Before any mutating operation on participant data, integration records, consent flags, or payment eligibility:

1. **Write the intended mutation but do not execute it.** Paste it somewhere visible: a scratch file, a comment, a shared doc.

2. **Derive the COUNT query.** Take the exact `WHERE` clause from the mutation and wrap it: `SELECT COUNT(*) FROM ... WHERE ...`. Run it. Write down the number.

3. **Gut-check the number.** Does it match your expectation? If you expected ~40 and got 40,000, stop. Re-read the WHERE clause. Identify the discrepancy before proceeding.

4. **Run the scoped SELECT.** Use the same WHERE clause with `SELECT [key columns] ... LIMIT 20`. Eyeball the rows. Do they look like the right population?

5. **Cross-check independently.** Verify the selector from a different angle — a GROUP BY, a join to the source-of-truth table, or a sanity check with a domain expert.

6. **Scope down if possible.** Add an additional filter (`AND panel_id = '...'`) to run the first pass against the smallest safe target. Verify the result before widening.

7. **Run dry-run / plan if available.** For sync tools, migration CLIs, ETL scripts: run with `--dry-run` and read the output counts.

8. **Paste the COUNT and scoped SELECT output alongside the mutation** before you execute. This is the artifact for this lesson.

9. **Execute with eyes open.** Monitor the row count returned by the mutation statement. If the database reports `41203 rows affected` and you expected 40, you have a problem — stop and assess before the next step.

---

## Produce the artifact

For a real (or realistic) mutating operation you are planning — a status update, a bulk deactivation, a sync purge, a payment eligibility change — produce the following and paste them together in a single document or comment block:

```
-- INTENDED MUTATION (do not run yet):
UPDATE participants
SET status = 'inactive'
WHERE cohort_tag = 'q1-entertainment-study'
  AND panel_id = 'geg-panel-alpha';

-- STEP 1 — COUNT (run first):
SELECT COUNT(*)
FROM participants
WHERE cohort_tag = 'q1-entertainment-study'
  AND panel_id = 'geg-panel-alpha';

-- Result: 38 rows
-- Expected: ~40. OK to proceed to step 2.

-- STEP 2 — SCOPED SELECT (eyeball these):
SELECT id, email, status, cohort_tag, panel_id
FROM participants
WHERE cohort_tag = 'q1-entertainment-study'
  AND panel_id = 'geg-panel-alpha'
LIMIT 20;

-- Result: [paste output here]
-- Looks right: all rows are panel-alpha addresses, status = 'active', cohort matches.

-- CROSS-CHECK:
SELECT panel_id, COUNT(*) FROM participants
WHERE cohort_tag = 'q1-entertainment-study'
GROUP BY panel_id;

-- Result: only geg-panel-alpha (38 rows). No unexpected panels. Safe.
```

This block is the artifact. It must exist — written down, not just executed in your head — before the mutation runs.

---

## Pitfalls

**Running the count and then modifying the WHERE clause.** The count is only valid for the exact WHERE clause that will run in the mutation. If you tweak the mutation after running the count, re-run the count.

**Trusting the count but not reading the SELECT.** A count of 38 tells you how many rows; the SELECT tells you *which* rows. Both are necessary. A count of 38 rows is alarming if the SELECT shows they are the wrong 38 people.

**Skipping the cross-check because the count looked right.** The count can be exactly correct for the wrong selector. The cross-check is what catches the "cohort_tag was propagated more broadly than I assumed" failure mode.

**Running dry-run on a different environment than you'll execute on.** If your dry-run runs against a staging database and your mutation runs against production, the counts mean nothing. Both must run against the same data.

**Letting urgency collapse the checklist.** "It's just a quick fix, the count will obviously be right" is the exact sentence that precedes the 40,000-row accident. The checklist is shortest when you are most confident. Run it anyway.

**Not documenting the artifact.** A count you ran in your head and rounded to "about 40" is not a count. The artifact — the pasted output — is evidence that the check happened. It is also the starting point for the post-mortem if something still goes wrong.

---

## Terms used

**Blast radius** — the number of records, systems, or downstream processes that a change can affect.

**COUNT query** — a `SELECT COUNT(*)` query using the exact `WHERE` clause from an intended mutation; used to measure blast radius before executing.

**Scoped SELECT** — a `SELECT` query with the same `WHERE` clause as an intended mutation, returning actual rows for visual inspection; the companion to the COUNT query.

**Dry-run** — a mode supported by many CLI tools and migration libraries that simulates an operation and reports what *would* happen, without making actual changes.

**Selector** — the `WHERE` clause or filter parameters that determine which records a mutating operation targets; the most common source of accidental over-reach.

**Scoping** — the act of deliberately narrowing a selector (e.g., adding `AND panel_id = '...'`) to limit blast radius, especially for first-pass execution.

**Cross-check** — a verification query written from a different angle than the primary selector, used to confirm the selector matches its intended population.

**Idempotent** — an operation that produces the same result whether run once or many times; relevant to re-runnable scripts and migration tools (covered in L07).

**AI-generated script** — code produced by a generative model (Lovable, Base44, Claude, Cursor, Copilot); requires human review of the selector before execution, because the model inferred intent from description rather than from actual data distribution.

---

## Going deeper

The discipline in this lesson is the SQL analog of what test-driven development forces in code: you must specify what you expect *before* you act, and the act must match the expectation. If you find yourself writing mutations without a corresponding COUNT and SELECT, you are writing untested code against production data.

For Interpret's glue stack specifically, the participant records in Supabase/Postgres are downstream of CRM records that may carry panel membership flags from multiple upstream sources. A `cohort_tag` written by one integration may be read differently by another. Before any bulk mutation against participant records, it is worth joining to the upstream source of truth — whatever table the CRM sync writes to — to confirm that the population you are about to touch matches the population defined by the business rule, not just the population that happens to carry the tag.

The same logic applies to incentive and payment eligibility records. A bulk update to a payment status field that looks like it targets 40 completed-survey participants could silently sweep in pending participants if the status column has a value you did not anticipate. The COUNT catches the number. The SELECT catches the values.

Finally: the artifact produced by this lesson — the pasted COUNT result and scoped SELECT alongside the intended mutation — is not busywork. It is the documentation that lets a future engineer (or a future you, in a post-mortem) reconstruct what you knew before you acted. An undocumented change that went right teaches nothing. A documented change that went wrong is a learning that can be made un-break-able.
