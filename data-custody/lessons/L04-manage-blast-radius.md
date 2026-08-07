# The Third Principle: Manage Blast Radius

> `DELETE FROM claims WHERE tenant_id = 42` and `DELETE FROM claims` are one lost clause apart. Blast radius is what's left standing after that clause goes missing — and containment has to be built into the system, not into your attention span.

**Tier:** Intermediate
**Lesson handle:** data-custody/lessons/L04-manage-blast-radius.md

## TL;DR

- Blast radius is "how much can this one mistake touch" — measured before you find out the hard way.
- Containment is structural. Careful people make this mistake anyway, so the fix is a workflow that survives the moment attention lapses, not a promise to pay closer attention.
- The escalation ladder is a reflex, not a judgment call: count → sample and read → transact a 1% slice and inspect → batch the rest with a throttle and a stop condition, recording the count at every step.
- Dry-run modes and a tested kill switch are cheap insurance you build before you need them, not after.
- The credential is also blast radius: scope it to read-only, to a schema or tenant, to a checked-out window, to one environment — and in regulated finance, to someone other than the person who wrote the migration.
- These controls are the first thing proposed for removal near a deadline. That's precisely when they matter most.

## Intuition

You've probably run a query that had a `WHERE` clause you were certain was there, right up until it wasn't — a copy-paste that dropped the last line, an IDE autocomplete that silently ate a token, a rebase that resolved a conflict by keeping the wrong half. The failure isn't a skill gap. It's that a single missing character in one line of text is the entire difference between "delete this tenant's stale records" and "delete every claim in the table," and nothing about typing the query correctly the first nine times protects you on the tenth.

So the question a custody-minded engineer asks isn't "how do I avoid mistakes" — you won't, not indefinitely, not across a career of operations against production data. The question is: **given that this mistake will eventually happen to someone, including me, how much does it cost when it does?** Blast radius management is the discipline of shrinking that answer in advance, before the specific mistake even has a shape.

This is the same shift as [L02](./L02-never-destroy-the-source.md)'s copy-then-verify and [L03](./L03-every-operation-is-reversible.md)'s reversibility-by-design: don't trust the operation to go right, build the system so that when it goes wrong, the damage is small, visible, and stoppable.

## What's actually happening

Two forces make blast radius a distinct principle from "don't destroy the source" and "be reversible," worth its own discipline:

**1. Scope errors are categorically different from logic errors.** A logic error produces wrong values in the rows you meant to touch. A scope error touches rows you never meant to touch at all — and reversibility only helps if you *notice* before something downstream (a webhook, a cascading delete, a nightly export to a partner) has already acted on the bad state. The four-step ladder below exists specifically to catch scope errors before they execute at full volume, which is a different failure mode than "I can undo this after the fact."

**2. The credential you're handed is itself a blast-radius decision, made once, that governs every operation you'll ever run with it.** A superuser connection string handed to a junior engineer for a one-off report is a standing decision that every future query — including the mistyped one — gets to run at full privilege, against every schema, every tenant, every environment that credential can reach. Scoping the credential is blast-radius management applied *before* any specific query is even written.

Both halves of this lesson — the operational ladder and the credential design — are answers to the same question: when (not if) something goes wrong, what's the largest thing it can go wrong *with*?

## The principle, stated precisely

**Before an operation can affect data, its maximum possible effect must be smaller than the actual damage anyone is willing to absorb — and that ceiling must be enforced by the system, not by the operator's confidence.**

What this rules out:

- Writing a destructive query and running it directly against production because "I've checked it twice."
- Trusting a `WHERE` clause without independently confirming, via a separate read-only query, how many rows it actually matches.
- Any operation that goes from "not started" to "fully applied" in one step, with no observation point in between.
- A dry run that only exists in your head ("I mentally traced through the logic") rather than as an artifact someone else could review.
- A production credential that can do more than the task in front of you requires, "just in case," because requesting the narrower grant felt like friction.
- Treating "the person who wrote the migration also approved it" as adequate in a regulated context, because a second pair of eyes is itself a blast-radius control on human error, not a courtesy.

## The workflow (copy this)

Treat this as a reflex for any operation that mutates or deletes at scale — not just the scary ones. The scary ones are exactly the ones that don't look scary until the clause goes missing.

### Step 1 — Count with the exact predicate

Before writing a single mutating statement, run the *identical* predicate as a `COUNT(*)`. Not an approximation of it — copy the `WHERE` clause verbatim.

```sql
-- Postgres / SQL Server: run this BEFORE any DELETE/UPDATE, using the
-- literal predicate you intend to mutate with.
SELECT COUNT(*)
FROM claims
WHERE tenant_id = 42
  AND status = 'void'
  AND created_at < '2025-01-01';
```

If the number returned isn't roughly what you expected — too big, too small, suspiciously round — stop. That mismatch is the cheapest signal you will ever get that the predicate doesn't mean what you think it means.

### Step 2 — Select and actually read the rows

Not "the count looked right." Pull a real sample and read it.

```sql
SELECT *
FROM claims
WHERE tenant_id = 42
  AND status = 'void'
  AND created_at < '2025-01-01'
LIMIT 10;
```

Read every column of every row. Confirm the tenant is the one you meant, the dates are the range you meant, the status values are the ones you meant. This step catches the class of bug where the count is right but the *rows* are wrong — e.g., `tenant_id = 42` matched because a join fanned out and the count coincidentally landed near your estimate.

### Step 3 — Run against a 1% slice inside an explicit transaction, and inspect before commit

```sql
BEGIN;

DELETE FROM claims
WHERE tenant_id = 42
  AND status = 'void'
  AND created_at < '2025-01-01'
  AND id IN (
    SELECT id FROM claims
    WHERE tenant_id = 42 AND status = 'void' AND created_at < '2025-01-01'
    ORDER BY id
    LIMIT (SELECT CEIL(COUNT(*) * 0.01) FROM claims
           WHERE tenant_id = 42 AND status = 'void' AND created_at < '2025-01-01')
  );

-- Do not COMMIT yet. Inspect first.
SELECT COUNT(*) FROM claims WHERE tenant_id = 42 AND status = 'void' AND created_at < '2025-01-01';
-- Confirm the drop matches ~1% of the Step 1 count and nothing unexpected changed.

COMMIT; -- or ROLLBACK if anything looks wrong
```

The transaction boundary is the point of this step: you get to look at the post-condition with the operation still undone, and only commit once it matches what Step 1 and Step 2 led you to expect.

### Step 4 — Batch the remainder, throttled, with a stop condition, recording the count each pass

Never run the full remaining volume in one statement, even after Step 3 passes clean. Batch it, log the row count affected on every batch, and give the loop an explicit stop condition — not just "until the table's empty," but a ceiling ("never process more than N batches without a human checking in") and a circuit breaker on anomaly (a batch that deletes 50x the size of every prior batch halts the run instead of continuing).

```sql
-- Illustrative batch loop (pseudo-SQL / script-driven):
-- WHILE remaining > 0 AND batches_run < MAX_BATCHES:
--   DELETE ... LIMIT 5000 RETURNING id;
--   log(batch_number, rows_affected, cumulative_total);
--   IF rows_affected > 3 * average_batch_size: HALT and page a human;
--   sleep(throttle_interval);  -- protects replication lag / lock contention too
```

Each rung raises the stakes by roughly two orders of magnitude (one predicate check → ten rows → 1% → the rest), and each rung is cheap enough that skipping it to save time is never a rational trade against what it would cost to skip it and be wrong.

### Dry-run mode and the kill switch

Any script or migration tool that runs this ladder in production should support a `--dry-run` flag that executes every read (Steps 1 and 2, and the *selection logic* of Steps 3–4) but logs the intended write instead of applying it. This is the artifact you attach to a ticket or a PR before anyone approves running it for real.

```text
[DRY RUN] Would DELETE 4,812 rows matching tenant_id=42 AND status='void' AND created_at < 2025-01-01
[DRY RUN] Batch 1/10 would affect 500 rows (sample ids: 88213, 88214, 88219...)
[DRY RUN] No rows modified. Re-run without --dry-run to apply.
```

And the kill switch — a documented, *tested* way to halt a running batch job mid-flight (a flag file the loop checks between batches, a feature flag, a `SIGTERM` handler that finishes the current transaction and stops) — has to actually have been exercised at least once before you rely on it under pressure. An untested kill switch is the same self-deception as an unrestored backup (see [L03](./L03-every-operation-is-reversible.md)): a hypothesis, not a control.

## How you prove you held it

A principle nobody can check is decoration. Here's what "I managed blast radius" looks like as an artifact someone else can verify, not a claim you assert:

- **The ticket contains the Step 1 count, the Step 2 sample output, and the Step 3 transaction's pre/post counts**, pasted in — not "I checked, it's fine."
- **The batch job's log** shows a row count per batch and a final total that reconciles against the Step 1 count (accounting for any rows that changed state mid-run, explicitly noted).
- **The dry-run output exists as a file or log entry attached to the change**, generated before the real run, so a reviewer can compare "what it said it would do" against "what the batch log says it did."
- **A second person can answer, from the credential grant alone**, "what is the worst thing this credential could have done, even by accident?" — and the answer is small. That's checkable by inspecting the grant (`\du`/`SHOW GRANTS`/IAM policy document), not by trusting a description of intent.
- **In a regulated-finance context, the approver's identity in the ticket is not the author's** — a query against your change-management system for "migrations where author = approver" should return zero rows.

## Produce the artifact

Write the blast-radius record for one real (or realistic) destructive operation you have run or are about to run. It should contain, in order:

1. The exact predicate and the Step 1 count.
2. Ten sampled rows from Step 2 (redact sensitive values, keep the shape).
3. The Step 3 transaction block and the pre/post counts you inspected before commit.
4. The batch plan for Step 4: batch size, throttle interval, max batches, and the anomaly condition that halts the run.
5. One sentence stating what the kill switch is and when it was last tested.
6. The credential used to run this: its scope (schema/tenant/environment), whether it's read-only or time-boxed, and who approved it if you're in a regulated context.

That document is the checkable proof. If you can't produce items 1–6 for an operation you already ran, the operation wasn't contained — it worked, which is not the same thing.

## Pitfalls

- **Trusting the count without re-deriving the predicate.** Copy-pasting the `WHERE` clause from the mutating statement into the `COUNT(*)` is what makes Step 1 meaningful. Retyping it "from memory" reintroduces exactly the transcription risk the step exists to catch.
- **Sampling the first ten rows by insertion order instead of a representative slice.** If the table is append-only, `LIMIT 10` without an `ORDER BY` may return only recent rows and miss an entire cohort the predicate also matches.
- **Treating the transaction in Step 3 as optional once Steps 1–2 look clean.** The transaction catches interactions Steps 1–2 can't — triggers, cascading foreign keys, application-level side effects fired by the write itself.
- **A throttle with no anomaly detection.** A steady drip of `DELETE ... LIMIT 5000` still empties the wrong table completely if nothing compares each batch's size against the expected pattern.
- **A kill switch that exists in the code but was never invoked outside a demo.** The first real test of a kill switch should not be the incident it was built for.
- **Standing superuser credentials issued "temporarily" that are never revoked.** The temporary grant that outlives its task is the single most common way blast radius creeps back up after someone did the scoping work correctly once.
- **Removing the ladder "just this once" near a deadline.** Covered on its own below because it's the pitfall that undoes everything else in this lesson.

## Common misconception

> "I've run this exact kind of migration a dozen times, I don't need to step through the ladder again."

Familiarity with the *pattern* of an operation is not familiarity with *this instance* of it. The predicate is different every time — a different tenant, a different date range, a different table shape after last month's schema change. The ladder isn't there because you're inexperienced; it's there because the specific mistake that gets through is, by definition, the one your experience didn't anticipate.

> "Blast radius is about the query. If I write good SQL, I've handled it."

The credential is blast radius too, independent of query quality. A perfectly correct `DELETE` statement run through a connection that also has write access to every other tenant's schema is still a bigger blast radius than the same statement run through a connection scoped to tenant 42's data only — because the *next* query, or the next person who reuses that connection string, inherits whatever scope you didn't bother to narrow.

## The credential as blast radius

Everything above assumes the query itself is the risk. The other half of blast radius is what the credential running it is *capable of*, regardless of what any single query says.

**Read-only roles when only reading.** If a task is a report, an export, or an investigation, the credential used for it should not have write privileges at all — not because you distrust yourself, but because a read-only grant makes an entire category of mistake (an accidental `UPDATE` left uncommented in a scratch script) structurally impossible rather than merely unlikely.

**Scoping to a schema or tenant.** In a multi-tenant system, a credential scoped to one tenant's schema (or filtered through row-level security enforcing `tenant_id`) cannot touch another tenant's data even if the `WHERE` clause is wrong. This is the credential-level version of Step 1's predicate check — a second, independent barrier that doesn't rely on the query being correct. See [multi-tenancy](../../multi-tenancy/_index.md) for how that isolation is actually implemented.

**Time-bounded checked-out access over standing grants.** A credential that expires in four hours, checked out for a named task and automatically revoked afterward, bounds the *time* dimension of blast radius: even a compromised or misused credential is only dangerous for its checkout window, not indefinitely. This is a specific instance of the general [authorization](../../authorization/_index.md) principle that access should be granted for a purpose and expire with it, not accumulate.

**Separate credentials per environment.** Staging and production should not share a connection string, a `.env` template, or a secrets-manager path that a copy-paste error could confuse. The blast radius of "I ran the migration against the wrong environment" should be capped by the fact that staging credentials *cannot reach* production, not by the hope that nobody fat-fingers a config value. (Storing and rotating those credentials safely is its own discipline — see [secrets-management](../../secrets-management/_index.md) and [L07](./L07-secret-custody.md) for the custody angle on the credential itself.)

**Segregation of duties in a regulated-finance context.** The person who wrote the migration is not the person who approves it running against production. This isn't about trust in the author's competence — it's the same logic as the transaction-boundary inspection in Step 3, applied to humans: an independent check catches what the author's own review, run against their own blind spots, structurally cannot. In wealth-management or payments contexts this is often a compliance requirement, not just good practice, and the audit trail needs to show two distinct identities, not one person wearing two hats in the ticketing system.

```mermaid
flowchart TB
    subgraph Cred["Scoped credential — the containment boundary"]
        direction TB
        R["Read-only where reading is the task"]
        S["Scoped to one schema / tenant"]
        T["Time-boxed checkout, auto-expires"]
        E["Environment-specific — cannot reach prod from staging"]
    end
    Op["A single mistyped or misapplied operation"]
    Blast["Blast radius if the operation goes wrong"]

    Op --> Cred
    Cred --> Blast
    Blast -.->|"without the boundary"| Everything["Every tenant, every table, every environment"]
    Blast -->|"with the boundary"| Small["One tenant, read-only, four-hour window"]
```
*The scope of the credential — not the care taken with any one query — is what determines how large "wrong" can get.*

```mermaid
flowchart LR
    A["Step 1: COUNT(*) with the exact predicate"] --> B["Step 2: SELECT ... LIMIT 10, read every row"]
    B --> C["Step 3: 1% slice inside a transaction, inspect before COMMIT"]
    C --> D["Step 4: batch the rest, throttled, stop condition, count logged each pass"]
    D -->|anomaly detected| K["Kill switch halts the run"]
```
*The escalation ladder — each rung raises the volume by roughly two orders of magnitude, and each rung is an observation point before the next.*

## Name the pressure

These controls will be the first thing someone proposes cutting near a deadline. "We know the predicate is right, let's just run it" is the sentence that precedes almost every scope-error incident anyone tells stories about afterward. The ladder costs minutes; skipping it costs the minutes plus whatever the mistake actually touched, plus the time to notice, contain, and explain it. State that trade-off out loud when the pressure shows up — not as a refusal, but as the honest cost comparison, the same stance this guide asks you to hold in [L10](./L10-building-a-custody-culture.md).

## Check yourself

<details>
<summary>1. Why does the ladder require running the exact predicate as a COUNT(*), rather than a rough estimate of expected row count?</summary>

Because the risk isn't "did I guess the volume right" — it's "does the predicate I'm about to mutate with mean what I think it means." Retyping or approximating the predicate reintroduces the transcription risk the count exists to catch. Copying it verbatim is what makes the count a check on the *actual statement*, not on your mental model of it.
</details>

<details>
<summary>2. What does the transaction in Step 3 catch that Steps 1 and 2 cannot?</summary>

Interactions triggered by the write itself — cascading foreign keys, database triggers, application-level side effects — that only appear once the operation actually executes. Steps 1 and 2 are read-only checks on the predicate and the matched rows; Step 3 is the first point where you observe what the *operation* does, with the option to roll back before committing.
</details>

<details>
<summary>3. Why is a standing, always-on superuser credential a blast-radius problem even if every query run through it has been correct so far?</summary>

Because blast radius is about the ceiling on possible damage, not the track record of actual damage. A superuser credential's ceiling is "everything it can reach," regardless of how careful anyone has been with it — and that ceiling governs the *next* query, including the one nobody has written yet.
</details>

<details>
<summary>4. In a regulated-finance context, why isn't a careful, competent author's self-review an adequate substitute for a separate approver?</summary>

Segregation of duties exists because an author's review of their own work shares the author's own blind spots — the missing clause they didn't notice the first time is unlikely to be noticed on a second read by the same person. An independent approver is a second, differently-biased check, functionally the same logic as the pre-commit inspection in Step 3, applied to people instead of transactions. It is often also a compliance requirement, not solely a technical best practice.
</details>

<details>
<summary>5. Why should a dry-run's output be attached to a ticket rather than just described verbally ("I dry-ran it, looks fine")?</summary>

Because a principle nobody can check is decoration. An attached dry-run log is an artifact a reviewer can independently compare against the real run's batch log after the fact — "did what it said it would do match what it actually did" — which a verbal assurance doesn't support.
</details>

<details>
<summary>6. What's the difference between "reversible" (L03) and "contained" (this lesson), and why do you need both?</summary>

Reversibility means you can undo the operation after it happens. Containment means the operation's *maximum possible scope* is small in the first place, so there's less to undo and less time before someone notices something is wrong. You need both because containment reduces how bad a mistake can get, and reversibility handles the part containment doesn't prevent — they're complementary, not substitutes for each other.
</details>

## Terms used

See the [dictionary](../dictionary.md) for: blast radius, dry run, kill switch, row-level security, segregation of duties, time-boxed access, standing grant.

## Going deeper

- [L02 — Never Destroy the Source](./L02-never-destroy-the-source.md) — the copy-verify-remove sequence this ladder's Step 3 transaction borrows its inspection habit from.
- [L03 — Every Operation Is Reversible](./L03-every-operation-is-reversible.md) — designing the undo; this lesson is about shrinking what needs undoing in the first place.
- [L05 — Completing the List](./L05-completing-the-list.md) — where blast-radius management sits among the rest of the principle set.
- [L07 — Secret Custody](./L07-secret-custody.md) — the credential itself as sensitive data, including rotation and storage.
- [authorization](../../authorization/_index.md) — the mechanics of scoped grants, time-boxed access, and least privilege that this lesson's credential half assumes.
- [multi-tenancy](../../multi-tenancy/_index.md) — how tenant-scoped isolation is actually implemented at the schema/row level.
- [secrets-management](../../secrets-management/_index.md) — where credentials live and how they're issued, distinct from the custody posture toward them.
- [environments](../../environments/_index.md) — the environment-separation half of blast radius, in more depth.
- [risk-management](../../risk-management/_index.md) — the general discipline of bounding downside before it's realized, of which this lesson is one applied instance.
