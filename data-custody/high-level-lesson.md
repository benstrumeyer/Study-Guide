# Data Custody — High-Level Lesson

This is a standalone mini-course, built to be read out loud and talked through, on **data custody**: the set of
commitments you make and keep when someone hands you credentials to data that isn't yours. It is not about what
personal data is, which laws govern it, or the mechanics of running a migration safely — those live in
[data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md), [privacy-compliance-law](../privacy-compliance-law/_index.md),
[data-protection](../data-protection/_index.md), and [processes/data-migration-safety](../processes/data-migration-safety/_index.md).
This guide is the ethic underneath all of that: the discipline of holding other people's data well, and the
behavior you owe when you are the one who currently has the keys.

The teaching this guide expands comes from a staff-level engineer's own words, kept verbatim because the framing
matters: "Data Custody — principles to follow and hold when handling sensitive data... if you're moving data
between databases, you have to ensure certain things before you can be trusted with credentials... you're not
deleting the source... your operations are reversible... manage blast radius... the list goes on... how secret
custody is handled." The load-bearing idea is a single word choice: **custody**, not *access*. Access is a grant.
Custody is a standard of behavior demonstrated continuously, revocable not because a permission expired but
because trust did. This guide takes the three named principles — don't delete the source, keep operations
reversible, manage blast radius — as the seed, and completes the list he explicitly left open.

Read through once start to finish for the shape of the whole discipline. Then use it as a reference: before you
touch a production credential, before you run a migration, before you say yes to a copy of real data landing in a
lower environment, before you have to decide what to do in the twenty minutes after something goes wrong.

---

## Part 1 — Custody Is Earned, Not Granted

Start with the distinction that the rest of this guide depends on. **Access** is a row in an IAM policy, a
connection string in a secrets vault, a role granted in a database. It is binary and mechanical — you either have
the credential or you don't. **Trust** is different. Trust is an inference someone draws from a track record: this
person has handled sensitive systems before and nothing bad happened, so it's reasonable to believe nothing bad
will happen this time either. Access is granted once, in a moment. Trust is earned continuously, and it can be
spent down by a single lapse faster than it was built up over months of careful work.

Custody sits at the intersection: it is the ongoing, demonstrated exercise of access in a way that keeps earning
the trust that access was extended on. You do not get to treat a credential as a fixed possession once someone
hands it to you. Every session you use it is another data point in whether the inference "this person can be
trusted with this" continues to hold.

This matters because the failure mode custody discipline exists to prevent is not usually malice. It's drift.
Someone with legitimate access to a production database starts using `SELECT *` because it's faster than writing
an explicit column list. They screenshot a row into a Slack thread to show a teammate what a bug looks like, because
that's the fastest way to communicate it. They pull a small CSV export onto a laptop "just for this one debugging
session" and forget to delete it. None of these is a breach. All of them are the kind of behavior that, noticed as
a pattern over time, is exactly what makes someone *not* trustworthy with the next credential — because the duty
of care that applies when a system is watching (query logs, DLP scanners, review) is not different from the duty
of care that applies when nobody is watching. If your discipline changes based on whether you think you're being
observed, you don't have a discipline; you have a performance.

Concretely: no browsing rows out of curiosity when your task didn't require them, no `SELECT *` against a table
with sensitive columns when a named list would do, no screenshots of real records into chat tools even to a
trusted colleague — a screenshot is an uncontrolled copy the moment it's taken — and no copies onto a personal
laptop, ever, regardless of how temporary you intend it to be, because "temporary" is a promise about your own
future discipline and those promises erode under deadline pressure.

Ground this in the two domains you actually work in. In telehealth, the row behind the abstraction "a patient
record" is a named person's mental health visit, their medication, the date they called in scared about a
symptom. When you query that table you are not manipulating data — you are looking at somebody's Tuesday. In
wealth management, the row is someone's entire net worth, their beneficiaries, sometimes the fact that they're
quietly supporting a dependent nobody else in the family knows about. The abstraction of "PII" or "financial
data" does you a disservice if it lets you forget the query result is a fact about a specific, named human being
who did not choose you as the person who gets to see it. They chose to trust an institution, which is trusting
you with a fraction of a second of exposure to what it holds.

That reframes what a credential actually is. It is not a reward for seniority, and it is not a badge that says
you've arrived. It's a liability you have agreed to accept on behalf of someone else's data, and the correct
posture toward a liability is to hold as little of it, for as short a time, as the job in front of you actually
requires. This is the *narrowest surface, shortest time* rule, and it will come back explicitly in the blast-radius
principle later — but it starts here, as a mental stance, before it becomes a technical control.

The checkable practice: write a one-page custody statement for a system you already have access to today. What
data does it hold, in the two sentences you'd use to describe it to someone who's never seen the schema? What is
the narrowest thing you actually need to do your job in it? What would you have to justify if the person who
granted you access asked you to explain, right now, why you still have it? Then hand that page to the person who
granted the access and ask them to correct anything you got wrong about scope or duration. If they can't
articulate why you have the access either, that's a finding worth surfacing, not a technicality to let slide.

This is [lessons/L01-custody-is-earned-not-granted](./lessons/L01-custody-is-earned-not-granted.md) in the full
ladder, and it does not re-teach what personal data is or which regime governs it — for that, see
[data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md) and
[privacy-compliance-law](../privacy-compliance-law/_index.md).

---

## Part 2 — The First Principle: Never Destroy the Source

The staff engineer's first named commitment, verbatim: "you're not deleting the source." This sounds almost too
obvious to need saying until you notice how naturally a MOVE operation invites you to violate it. A MOVE is really
two operations fused into one — copy, then delete — and the fusion is exactly the problem, because it removes the
window in which you could have caught a disagreement between the two copies. Once the delete has run, there is no
"original" left to check the copy against. Whatever silent corruption happened during the copy is now the only
version of the truth that exists.

The discipline is to refuse the fusion. Split every data-moving operation into three steps that can each be run,
inspected, and — critically — *stopped between*, on different days if you want: copy, verify, and only then
remove, gated on a verification artifact existing that you could show someone else. This costs more storage and
more operational ceremony than a one-shot move. That's the trade made on purpose: paying in disk space and
calendar time to buy the property that a mistake is still recoverable after you've made it, rather than gone the
moment it happened.

Mechanically, this looks different depending on the systems, but the shape repeats. Moving rows within or between
relational systems, prefer `INSERT INTO target SELECT ... FROM source` over any statement that mutates the source
as a side effect of the copy — the source table doesn't even see a write. Taking a full-database snapshot before
a schema change or an environment refresh, use `pg_dump` to a retained file that lives somewhere durable, not
piped directly into a restore with nothing kept — a streamed pipe with no artifact at rest gives you no fallback
if the restore side has a problem you don't notice until later.

    -- SQL Server -> Postgres, one table, copy step only.
    -- Nothing in the source is touched. Nothing is deleted yet.
    INSERT INTO postgres_target.claims (claim_id, member_id, amount, filed_date)
    SELECT claim_id, member_id, amount, filed_date
    FROM sqlserver_source.dbo.claims
    WHERE filed_date >= '2025-01-01';

    -- Postgres -> Mongo, same shape conceptually: read source,
    -- write target, source is untouched until a verification
    -- artifact exists and a human has looked at it.
    -- (application-level ETL job, not a single SQL statement,
    -- but the sequencing discipline is identical)

The heart of this lesson, and the place most teams quietly cheat, is what "verified" is allowed to mean. A job
that completes without throwing an exception has told you it didn't crash. It has told you nothing about whether
the data on the other side is correct. "The job said success" is the single most dangerous sentence in a data
migration, because it sounds like verification and is actually just the absence of a crash.

Real verification is independent measurement performed against both sides, not trust in what the pipeline reported
about itself. That means: per-table and per-partition row counts on source and target, with every variance
explained by a *named* transformation rule — "we filtered out soft-deleted rows, that accounts for the 340-row
difference" is a real explanation; an unexplained gap is not evidence of a bug you haven't found yet, it needs to
be treated as one until proven otherwise. It means checksums over key fields, so silent corruption in a column
that happens to preserve row count doesn't slip through. It means aggregate sums on money columns specifically —
if this is a claims table or an account-balance table, sum the amount column on both sides and diff the totals,
because a bug that misroutes a handful of individual values will often still get row counts right but never gets
the sum right. It means a per-column null-rate comparison: if a coercion silently fails partway through a
migration — a date format that doesn't parse, a type cast that swallows an error — the column doesn't error out,
it just quietly fills with nulls, and a column that was 2% null in the source and is suddenly 40% null in the
target is telling you exactly where to look. It means a referential-integrity check on the target after load,
because a migration that preserves row counts on every table individually can still produce orphaned foreign keys
if the load order was wrong. And it means end-to-end spot checks: pick a handful of records you know by name —
this member, this account, this exact claim — and manually confirm every field made the trip correctly.

The rule that ties it together: nothing is deleted from the source until a verification artifact exists that a
second person, someone who wasn't in the room while you ran the migration, could look at and independently agree
the move was clean. Not "I checked it and it looked fine" typed into a Slack message after the fact — a
reproducible artifact: the query results, the row counts, the checksum comparison, saved somewhere durable,
attached to the ticket.

```mermaid
sequenceDiagram
    participant Source
    participant Target
    participant Verifier as Verification Artifact
    Note over Source,Target: Step 1 — Copy
    Source->>Target: INSERT INTO target SELECT FROM source
    Note over Source,Target: Source is untouched. Both copies exist.
    Note over Source,Target: Step 2 — Verify (independent, not "job succeeded")
    Target->>Verifier: row counts, checksums, sums, null rates, spot checks
    Source->>Verifier: same measurements, independently
    Verifier-->>Verifier: a second person could agree these match
    Note over Source,Target: Step 3 — Remove (later, on a different day, gated)
    Verifier->>Source: only now, remove permitted
```
*The copy-verify-remove sequence, with the time gap between steps made explicit rather than collapsed.*

This is [lessons/L02-never-destroy-the-source](./lessons/L02-never-destroy-the-source.md).

---

## Part 3 — The Second Principle: Every Operation Is Reversible

The second named commitment: "your operations are reversible." The discipline here is to design the undo *before*
you run the do — write the rollback first, paste it into the ticket alongside the change, and treat "I don't know
how I'd undo this" as a hard stop, not a risk you'll accept and figure out later. If you cannot write the reversal
right now, the operation is not ready to run, full stop.

This principle exists to attack a common self-deception: "we have backups." Said in a planning meeting, it sounds
like a safety net. Interrogated, it's usually a hope rather than a fact. A backup you've never restored is not a
safety net — it's a hypothesis about one. The question that matters isn't "do backups exist" but "what's the exact
command sequence to restore one, how long does it take, and when did that sequence last actually succeed,
verified, not assumed." If nobody can answer all three with a date attached, you don't have working backups; you
have files you're hoping are backups.

Point-in-time recovery is the mechanism that makes "reversible" concrete for whole-database mistakes, and it's
worth understanding honestly rather than treating as a magic phrase. In PostgreSQL, PITR works by taking a base
backup and then continuously archiving the write-ahead log (WAL); recovery replays that WAL stream forward from
the base backup to whatever target timestamp you choose, which is what lets you say "restore to exactly 2:14pm,
one minute before the bad migration ran." `pg_verifybackup` confirms a backup's internal integrity without paying
the cost of a full restore — worth running periodically even between full restore drills. In MySQL, the
equivalent is binary-log replay: a base backup, then binlog events replayed forward to reach an arbitrary point in
time. (SQL Server supports point-in-time recovery too, via its own full-plus-log backup chain — treat the exact
mechanics as something to verify against current SQL Server documentation rather than something this guide
asserts.)

Knowing the mechanism isn't the same as trusting it in the moment you need it, which is why the restore drill is
not optional ceremony — it's the only way "we have backups" converts from hope into fact. On a documented,
recurring schedule (monthly is a common cadence), actually restore the most recent backup into a throwaway scratch
database. Compare row counts against production. Spot-check a handful of records you know by name. Confirm the
restore's timestamp is where expected. Then tear the scratch environment down. If this drill isn't happening, "we
have backups" is a belief, not a verified claim, and the distinction becomes expensive to learn mid-incident.

Full restores are the expensive, occasional insurance policy. Most of the reversibility work in ordinary day-to-day
operation is cheaper and happens far more often, and it carries most of the actual load:

**Soft delete, with a boring hard-delete later.** Mark a row deleted with a flag and a timestamp; let an actual
`DELETE` happen on a schedule, days or weeks later, as an unglamorous scheduled job, once nobody has needed the row
back.

    -- soft delete: reversible, cheap, immediate
    UPDATE accounts
    SET deleted_at = now(), deleted_by = 'svc-cleanup-job'
    WHERE account_id = 88214;

    -- the hard delete is a separate job, run on a schedule,
    -- operating only on rows soft-deleted long enough ago
    DELETE FROM accounts
    WHERE deleted_at IS NOT NULL
      AND deleted_at < now() - interval '90 days';

**Append-only / corrections-row thinking**, the way financial ledgers have always handled this problem: you never
edit a posted transaction, you append a correcting entry that nets against it, so the full history — including the
mistake — remains reconstructable. This is a durable pattern worth adopting anywhere financial correctness matters,
not just in accounting systems literally.

**Explicit transaction boundaries with an inspection step between the write and the commit** — never run an
`UPDATE` or `DELETE` against anything that matters without a transaction wrapped around it, and never commit
without looking:

    BEGIN;
    UPDATE claims SET status = 'closed' WHERE tenant_id = 42 AND status = 'pending_review';
    -- STOP. Look at the row count returned. Does it match what you expected?
    -- Select a few rows and eyeball them here, inside the open transaction.
    -- Only then:
    COMMIT;
    -- or, if anything looked wrong:
    -- ROLLBACK;

**Snapshotting affected rows by primary key into a side table before you touch them**, so the undo, if you need
it, is a join back to the snapshot rather than a reconstruction from memory:

    CREATE TABLE claims_pre_update_20260805 AS
    SELECT * FROM claims WHERE tenant_id = 42 AND status = 'pending_review';
    -- now run the update; if it's wrong, the undo is:
    -- UPDATE claims c SET status = s.status
    -- FROM claims_pre_update_20260805 s WHERE c.claim_id = s.claim_id;

The test that ties all of this together, and the question to ask yourself before running anything against data
that matters: *if this turns out to be wrong in an hour, what exactly do I run?* If you can't answer that in one
sentence, right now, before you've run anything, you're not ready to run it. Cross-link:
[resilience-failure-handling](../resilience-failure-handling/_index.md) covers the broader discipline of designing
systems that fail gracefully; this principle is specifically about designing your own operations to be undoable.

This is [lessons/L03-every-operation-is-reversible](./lessons/L03-every-operation-is-reversible.md).

---

## Part 4 — The Third Principle: Manage Blast Radius

The third named commitment: "manage blast radius." The distance between `DELETE FROM claims WHERE tenant_id = 42`
and `DELETE FROM claims` is a single missing clause — one dropped `WHERE`, one bad copy-paste, one autocomplete
that finished the statement before you meant it to. Blast-radius management starts from an uncomfortable but
important premise: everyone *intends* to be careful, and incidents happen anyway, constantly, to careful people.
That means containment has to be structural — built into the shape of how you're allowed to operate — rather than
something you achieve by trying harder or paying closer attention. Attention runs out. Structure doesn't.

The reflex worth installing is a four-step ladder, run every time before an operation that mutates or removes data
at any real scale, and run in this order without skipping a rung:

1. **Count first.** Run `SELECT COUNT(*)` with the exact predicate you're about to use to mutate or delete.
   Not an estimate, not "about a thousand rows probably" — the actual number, from the actual predicate.
2. **Look at the rows.** `SELECT ... LIMIT 10` with that same predicate, and actually read what comes back. Not
   glance — read. Does this look like the population you expected to be touching?
3. **Trial at small scale, inside a transaction, inspect before committing.** Run the real operation against
   roughly 1% of the target set, inside an explicit `BEGIN`, and look at what happened before you decide to keep
   it or roll it back.
4. **Batch the remainder with a throttle and a stop condition**, recording the count at each batch, so a bad batch
   halfway through stops the whole run rather than silently completing against everything.

    -- Step 1: count
    SELECT COUNT(*) FROM claims WHERE tenant_id = 42 AND status = 'pending_review';

    -- Step 2: look
    SELECT * FROM claims WHERE tenant_id = 42 AND status = 'pending_review' LIMIT 10;

    -- Step 3: trial, transactional, inspected
    BEGIN;
    UPDATE claims SET status = 'archived'
    WHERE tenant_id = 42 AND status = 'pending_review'
      AND claim_id IN (SELECT claim_id FROM claims
                        WHERE tenant_id = 42 AND status = 'pending_review'
                        ORDER BY random() LIMIT 50);
    -- inspect, then COMMIT or ROLLBACK

    -- Step 4: batch the rest, throttled, with a recorded count per batch,
    -- and a condition that halts the loop if a batch's affected-row count
    -- doesn't match what was expected

Add two more structural habits on top of the ladder. A **dry-run mode**, wherever the operation supports one, that
logs exactly what it *would* change without applying anything — cheap insurance that costs almost nothing to build
in and catches an enormous share of "wait, that's not what I meant" before it happens. And a **kill switch that has
actually been tested** — not a theoretical "we could stop it if we needed to," but a control you have exercised at
least once so you know it actually halts the operation mid-run rather than finishing the current batch and
pretending to stop.

The second half of managing blast radius is realizing the credential itself *is* a blast-radius control, not just
the queries you write with it. A read-only role, granted whenever the task at hand is genuinely read-only, makes
an entire category of mistake structurally impossible rather than merely unlikely. Scoping a credential to a
single schema or a single tenant means a mistake in the predicate can only ever reach that tenant's rows, never
another customer's. Checked-out, time-bounded access — granted for the duration of a specific task and expiring
automatically afterward — is a meaningfully different risk profile from a standing grant that sits active whether
or not anyone is using it that week. Separate credentials per environment, with nothing shared between staging and
production, means a config file pointed at the wrong place fails to connect rather than quietly succeeding against
production. And in a regulated-finance context specifically, segregation of duties matters structurally: the
person who authors a migration should not be the same person who approves it running, because self-approval
collapses exactly the check that catches the mistake before it ships.

```mermaid
flowchart TD
    A["Step 1: COUNT with exact predicate"] --> B["Step 2: SELECT LIMIT 10, actually read"]
    B --> C["Step 3: 1% trial, inside transaction, inspect before COMMIT"]
    C --> D["Step 4: batch remainder, throttled, stop condition, count logged per batch"]
    D --> E["Complete — every step's count was recorded and matched expectation"]
    style A fill:#2b6cb0,color:#fff
    style E fill:#2f855a,color:#fff
```
*The escalation ladder — each rung must complete and be inspected before the next begins.*

Name the pressure explicitly, because it's the actual reason this principle gets violated: these controls are
almost always the first thing someone proposes cutting when a deadline is close. "We don't have time to batch
this, let's just run it against everything" is the sentence that precedes most large-scale data incidents. The
discipline is holding the ladder specifically *when* it's inconvenient, because that's the only time it's actually
doing its job — nobody needs a blast-radius control on the easy, low-stakes day. Cross-link:
[authorization](../authorization/_index.md) for the access-control mechanics behind scoped credentials, and
[multi-tenancy](../multi-tenancy/_index.md) for how tenant isolation is supposed to hold at the schema and
application layer.

This is [lessons/L04-manage-blast-radius](./lessons/L04-manage-blast-radius.md).

---

## Part 5 — Completing the List: The Full Principle Set

The source teaching ends with "the list goes on," naming three principles explicitly and leaving the rest as an
acknowledged gap. This is the rung that closes the gap — every remaining commitment stated in the same shape as
the first three: as something you commit to, paired with a checkable artifact and a named person who could check
it, because a principle nobody can verify is decoration, not discipline.

**Least data.** Query for exactly the columns the task requires, named explicitly in the ticket before you start —
never `SELECT *` against a table with PHI or account-holder columns. Subsetting is a control here, not an
optimization; you take less because holding less is safer. *Checkable*: the column list is written in the ticket
before the query runs, and a reviewer can compare the query against it.

**Provenance.** Every migrated row carries where it came from: a `source_system`, `source_id`, and `load_run_id`
on the row itself, plus a run log mapping each `load_run_id` to the operator, timestamp, and script version.
*Checkable*: given any row in the target, you can answer "which run produced this, who ran it, what version"
without guessing.

**Minimization and masking outside production.** Anything that isn't production doesn't get unmasked real data by
default — masking or subsetting is a documented pipeline step, not an afterthought. *Checkable*: a scan of a
non-production environment for sensitive patterns (real-looking SSNs, emails, account numbers) comes back clean,
and you can point to the step that ensured it.

**No silent mutation.** A change to data that matters lives in a reviewed migration file, or an audited script
that recorded a row count — never an ad-hoc `UPDATE` typed into a GUI client against production with no record
left. *Checkable*: for any change, a file in version control or a logged execution with a row count exists, not
just memory of having done it.

**Attributable action.** Individual accounts, not shared logins, with session-level logging, such that "who read
this patient's record last month" has a specific answer. *Checkable*: run that query and get a named person back,
not "someone on the team, probably."

**Defined retention and deletion.** A written schedule, per class of data, for how long it's kept and when it's
deleted — and a job whose output shows what it deleted, covering backups, exports, logs, and analytics copies too.
*Checkable*: the schedule exists as a document, and the last deletion run produced a list of what it removed, not
a silent "done."

**Lawful basis and purpose limitation.** The reason you're allowed to hold data for one purpose doesn't
automatically extend to a different purpose — analytics on treatment data is a different use than delivering the
treatment was, and each needs its own justification. *Checkable*: for any new use of an existing dataset, someone
can name the basis, not just point back to the original collection.

**Encryption in transit and at rest, including temporary copies.** TLS enforced end to end, and — the part that
gets missed — every temporary artifact, including a `pg_dump` file sitting on a staging box for an afternoon, has
an owner and a deletion date. *Checkable*: pick any dump or export file that exists right now; it should have a
named owner and a scheduled destruction date.

**Third-party custody is still your custody.** Handing data to a vendor or downstream service does not transfer
the duty of care — its exposure through a third party is still your exposure to account for.

**The right to be forgotten has to survive denormalized copies and search indexes.** A deletion touching only the
primary table and leaving the person's data in a search index, cache, reporting table, or old export hasn't
honored the request. *Checkable*: after processing a deletion, search every downstream copy you know about.

Two cautions here carry real legal weight and deserve to be stated precisely rather than glossed. **Pseudonymisation
is not anonymisation.** Under GDPR Article 4(5), pseudonymised data — identifiers swapped for tokens that *can* be
reversed given additional information held somewhere — remains personal data, fully in scope of the regulation.
Only genuinely irreversible anonymisation, where no key exists anywhere that could re-link the data to a person,
exits GDPR scope entirely. This distinction is not academic: EU supervisory authorities have taken enforcement
action against organizations that labeled data "anonymised" when re-identification was still technically feasible.
Calling something anonymised when it's actually pseudonymised is a compliance failure waiting to be discovered, not
a shortcut.

**HIPAA de-identification has two recognized paths, and neither eliminates risk.** Safe Harbor removes a defined
set of 18 identifier categories from the dataset — the categories themselves aren't itemized here since the exact
list is worth confirming against current HHS guidance directly, but the mechanism is: strip those categories, plus
have no actual knowledge that what remains could still re-identify someone. Expert Determination is the other
path: a qualified expert applies statistical methods and formally, in writing, certifies the re-identification risk
is very small — more effort, but it lets you keep more granularity (partial dates, broader-but-not-absent
geography) than Safe Harbor allows. HHS OCR itself acknowledges neither pathway eliminates re-identification risk
entirely — both reduce it to a low, acceptable level. The honest framing to hold onto: de-identification is risk
reduction, not risk elimination, and treating either pathway as a guarantee is where teams get into trouble.

None of this is legal advice — it's engineering guidance about what the legal regimes expect of the systems you
build and operate, and the specifics of any regime should be confirmed with people whose job that is. For the
regimes themselves, see [privacy-compliance-law](../privacy-compliance-law/_index.md).

The handle: write your team's custody charter — the full list above, in your own words, with the checkable
artifact named for each one, as a document your team could actually be held to.

This is [lessons/L05-completing-the-list](./lessons/L05-completing-the-list.md).

---

## Part 6 — Chain of Custody in Motion

Data is at its most exposed while it's moving, and a migration you think of as "one operation" is, in reality, a
scatter event. A single SQL Server-to-Postgres migration incidentally produces: a dump file sitting on whoever ran
it's laptop or a shared drive, an unowned staging table nobody remembers to drop, an S3 object left with whatever
permissions the bucket defaulted to, a CSV someone pasted into a Slack thread to show a colleague the shape of the
data, and a stray file in someone's Downloads folder from when they opened the export to eyeball it. Every one of
these is a full-fidelity copy of sensitive data, and none of them inherits any of the controls the original system
had — no access logging, no encryption guarantee, no retention schedule, often no owner at all once the person who
created it moves on to the next task.

The discipline against this scatter is an inventory habit: route every temporary artifact a migration produces
through one named, access-controlled, encrypted staging area — never "wherever was convenient in the moment" —
and give every artifact an owner and a destruction deadline the instant it's created, not as an afterthought once
someone notices it's still there three weeks later.

The integrity technique set that governs the actual move deserves depth beyond what fits into the row-count
example from Part 2, because at real scale it's the whole job. Row-count comparison stays the backbone, with every
variance traced to an explicit, named transformation rule (a dedup step, a filter clause) and never left as an
unexplained gap. Checksums or hash totals — SHA-256 is the commonly used choice — computed over data blocks or over
the concatenation of key fields, catch corruption that preserves row counts but silently changes values. Aggregate
sums on every numeric column that matters, not just the obviously financial ones. Per-column null-rate checks
across the whole schema, not just the columns you suspect. A referential-integrity re-check on the target once
loading finishes, since foreign-key relationships can silently break even when every individual table's row count
is correct. And business-rule or calculated-field validation — if a field is derived (an age from a birthdate, a
total from line items), recompute it independently on the target side and compare, rather than trusting that the
migration logic that produced it was correct.

    -- checksum comparison, key-field concatenation, run identically
    -- against source and target and diff the two hash values
    SELECT md5(string_agg(claim_id::text || '|' || amount::text, ',' ORDER BY claim_id))
    FROM claims;

    # pg_dump to a retained, owned artifact rather than a bare pipe
    pg_dump -Fc -f /staging/claims_2026-08-05.dump mydb
    # restore into a scratch database for verification, never directly into production
    pg_restore -d scratch_verify /staging/claims_2026-08-05.dump

Two-phase validation is the norm at any real scale: continuous checks *during* the move — live row counts as
batches complete, schema-drift detection if the source schema changes mid-migration, incremental checksums per
batch, and an all-or-nothing commit-or-rollback per batch rather than partial application — plus a full
reconciliation pass once the whole move is declared done. Automation is not optional once you're past a handful of
tables: manual reconciliation neither scales to real volume nor stays honest under time pressure, and a checklist
someone is supposed to run by hand every time is a checklist that gets skipped the one time it matters most.

The handle for this rung: produce an actual movement record for a real transfer you run — every temporary
artifact it created, who owns each one, and a timestamped confirmation that each was destroyed on schedule. The
mechanics of running the migration itself — the runbook, the tooling, the environment sequencing — belong to
[processes/data-migration-safety](../processes/data-migration-safety/_index.md); this rung owns the auditable
record of everywhere the data went and everywhere it stopped existing, not the runbook that got it there.

This is [lessons/L06-chain-of-custody-in-motion](./lessons/L06-chain-of-custody-in-motion.md).

---

## Part 7 — Secret Custody: The Keys Are Data Too

The source teaching's final line names this directly: "how secret custody is handled." A production credential is
itself sensitive data — arguably more sensitive than any single row it unlocks, because it unlocks all of them —
and it deserves the same custody discipline as the data behind it, not a lesser one. This rung is about the
posture you hold toward secrets; the mechanics of where and how they're stored belong to
[secrets-management](../secrets-management/_index.md).

The posture, stated plainly: a production credential should never come to rest anywhere on your laptop. Not in a
`.env` file. Not in a saved connection profile in a database GUI client. Not sitting in your shell history because
you typed it inline on a command line. Not in a note synced by a password manager "just for convenience." The
correct shape is checked out for a specific task, scoped to that task's actual needs, and expiring on its own
without you having to remember to revoke it.

Rotation deserves to be a calendar routine, not an emergency response you only perform after a leak is discovered.
An organization that has only ever rotated credentials during an incident has never actually proven its rotation
path works, and the worst possible time to discover a broken dependency on the old credential — some forgotten
cron job, some service nobody remembers still using it — is in the middle of responding to an active breach, when
you're already under pressure and every additional surprise costs more than it would have on an ordinary Tuesday.

The single correction worth stating hard, because it's the most common and most consequential mistake in this
space: **deleting a secret from git history does not invalidate it.** Running BFG Repo-Cleaner or `git filter-repo`
to scrub a leaked key out of history, then force-pushing the cleaned history, removes the string from the repo.
It does nothing whatsoever to the credential itself, which remains fully valid at whatever system issued it, and
which is already sitting in the local clone of everyone who pulled the repo before the cleanup, and possibly
already scraped by an automated bot if the repo was ever public even briefly. History-scrubbing is invisible to
the actual holder of the leaked credential. The correct order of operations is: rotate first — revoke the old
value at the issuing system, reissue a new one, and confirm the old value genuinely no longer authenticates
anything — and clean up the git history second, as tidiness, not as the fix.

The real tooling stack in current practice, worth knowing by name rather than reinventing: Gitleaks, run as a
pre-commit hook and again in CI, catches secrets before they land and again before they merge. TruffleHog does
verified scanning across full git history, not just the current tree, and confirms whether a found string is
actually a live credential rather than a false positive. GitHub's native secret scanning runs at the platform
layer on public repos for free, and for a defined set of registered token types, partners with the issuing service
to auto-revoke a leaked credential the moment it's detected. GitGuardian sits a layer above these for enterprise
governance — dashboards, incident workflow, audit trail — appropriate where a regulated organization needs to show
its process, not just run the scan.

The scale of the problem is worth knowing as calibration: GitGuardian's 2026 report put roughly 29 million
hardcoded secrets pushed to public GitHub in 2025 alone, a 34% increase year over year, and found that 64% of
secrets confirmed valid back in 2022 were *still* unrevoked when checked again. That second number is the tell:
the gap in most organizations isn't detection — scanning tools are mature and widely deployed — it's rotation.
Finding a leaked secret and not actually revoking it is worse than not looking, because it creates a false sense
the problem was handled.

The handle for this rung: run an actual secret custody drill that ends in a real, timed rotation you perform —
not a tabletop discussion of what you'd do, the actual sequence, timed, so you know how long it takes and that it
works.

This is [lessons/L07-secret-custody](./lessons/L07-secret-custody.md).

---

## Part 8 — Non-Production Data: The Hardest Habit to Fix

Of everything in this guide, the single most normalized bad practice across the industry is a production copy
sitting in a staging environment. It's so common it barely registers as a decision anymore — someone needed
realistic test data, production data was realistic, so a snapshot got copied over, and nobody has revisited that
choice since. The problem is that lower environments carry a fraction of production's controls while holding the
same records: weaker authentication, far broader developer access (often the whole team, rather than a scoped
few), looser network exposure, thinner or absent monitoring, snapshots that live far longer than anyone intended,
and — the quiet part — essentially nobody actually reading the audit log on a staging database, because nobody
thinks anything sensitive is supposed to be there.

The legal hooks are direct rather than abstract. GDPR Article 5's minimization principle and Article 25's
protection-by-design-and-by-default both point the same direction: don't hold more personal data, in more places,
with weaker controls, than the purpose actually requires — and a staging environment used for testing has a
narrower purpose than production does. Regulators have published specifically on this pattern; Spain's AEPD, for
instance, has written about breaches originating in dev and pre-production environments as a recognized category,
not a hypothetical. The standard framing worth adopting as a norm: test environments should not contain unmasked
personal data from real users, full stop — and where real data genuinely must be used for realism, it gets masked
or pseudonymised, subsetted to reduce volume, and the reason for using it at all gets written down rather than
assumed.

The technique set, matched to the right situation rather than applied interchangeably, because they solve
different problems:

**Masking** substitutes realistic-looking fake values — names, emails, account numbers — irreversibly. It's the
right default for non-production, specifically because non-production isn't meant to be reversed back to the real
values; if you needed the real value back, masking was the wrong tool.

**Tokenisation** replaces an identifier with a token that *can* be mapped back to the real value through a vault,
given the right access. It's the standard approach for payment card numbers and other high-value identifiers, and
it's the basis for PCI scope reduction: a system that only ever holds tokens, with no ability to de-tokenise and
no ability to reach the actual cardholder data environment, can be considered outside PCI scope entirely — which
is a meaningful operational win if you can architect for it.

**Synthetic data generation** produces statistically representative fake datasets from scratch, used where even
masked real data still carries too much residual risk to be comfortable — increasingly the answer specifically for
data used to train models, where masked-but-still-structurally-real data can leak patterns a synthetic dataset
wouldn't.

**Subsetting** reduces the *volume* of what's copied, independent of how sensitive any individual row is — and it's
worth naming as its own minimization control, because it's the step teams skip most often. Masking every column
correctly on a full production-sized copy still leaves you holding a full production-sized copy; cutting the
volume down to what testing actually needs is a control in its own right, not a nice-to-have on top of masking.

Real vendors exist in this space and are worth knowing as evidence the category is mature, not as an endorsement
of specific feature claims: Tonic.ai, DATPROF, Broadcom's Test Data Manager, and Synthesized all offer some
combination of masking, synthetic generation, and subsetting aimed at this problem. What each one specifically
supports is worth checking against current first-party documentation rather than assumed from a guide.

Two corrections worth holding as current, not settled a decade ago: masking alone, without subsetting or a
documented justification, is no longer treated as sufficient on its own for a non-production copy — minimization
of volume is expected alongside minimization of sensitivity. And "shadow data" — personal information or payment
card numbers leaking into places nobody scoped for them: application logs, analytics tables, backup files, old
non-production copies that predate the current masking policy — is an active, ongoing gap that a once-a-year
point-in-time scope review does not close. PCI DSS 4.0.1 explicitly requires ongoing scope validation rather than
a single annual snapshot, with the fuller set of requirements phasing in through 2025 and 2026.

The handle: prove it with an actual query. Pick a lower environment you have access to and write the query that
would tell you whether it currently holds real, unmasked personal data — then run it. Cross-link:
[test-data-management](../test-data-management/_index.md) for the broader discipline of managing test data as its
own category, and [environments](../environments/_index.md) for how environment boundaries are supposed to hold.

This is [lessons/L08-non-production-data](./lessons/L08-non-production-data.md).

---

## Part 9 — When It Goes Wrong: Exceeding Your Custody

Every principle so far has been about the careful case — the migration you plan properly, the credential you scope
correctly. This rung is about the moment that actually defines whether your custody discipline is real: the
twenty minutes after you realize you ran the update against production instead of staging, or the export landed in
the wrong bucket, or a credential got pasted into the wrong window and is now sitting in a chat log somewhere.

Recognition comes first, and it's worth being honest that exceeding your custody isn't always the loud, obvious
version. You have exceeded your custody the moment you've touched data you weren't authorized to touch, or touched
authorized data in a way or a volume you didn't intend — and the quiet versions count exactly as much as the loud
ones: a query returning more rows than expected that you kept scrolling anyway, an export landing in a bucket with
looser permissions than you realized, a credential typed into the wrong window and now sitting in scrollback
somewhere you don't control.

Containment comes second, and it has a specific, disciplined shape: stop what you're doing, preserve the current
state exactly as it is, and do not start "fixing" things on your own before anyone else is involved. This feels
backwards in the moment — every instinct says to quietly undo the mistake as fast as possible before anyone
notices. Resist it, because uncoordinated remediation destroys the evidence an actual incident investigation needs
to scope what happened: the access logs that would establish exactly what was and wasn't read, the state of the
system at the moment of the mistake, the sequence of what happened before anyone started "helping." A well-meaning
quiet fix can make it structurally impossible to later prove the incident was smaller than it might have been.

The bright line, stated as plainly as this guide states anything: **containment is not cover-up.** Quietly
restoring the correct state and simply not mentioning what happened turns an honest mistake into misconduct,
because the organization may be sitting on legal notification obligations that rest on facts only you currently
hold — and in several regimes, a clock is already running from the moment the mistake occurred, whether or not
anyone but you knows about it yet.

Multiple clocks can be running simultaneously, and it's worth knowing the actual numbers rather than a vague sense
that "there's some deadline." GDPR requires notification to the relevant supervisory authority without undue
delay, and where feasible, no later than 72 hours from the point the organization becomes aware of a qualifying
breach. HIPAA gives a 60-day window from discovery for notifying affected individuals, though that can be extended
by a law-enforcement delay request or tightened by stricter state law. All 50 US states carry their own breach
notification statutes with their own deadlines — the specifics vary and change often enough that this guide won't
enumerate them, but California's move to a fixed 30-calendar-day deadline effective January 1, 2026 is a useful
example of the general trend: regulators are moving toward fixed clocks rather than the older, vaguer "most
expedient time possible" language. The practical rule that follows from several regimes potentially applying to
the same incident at once: work to the *shortest* applicable deadline, because that's the one that actually binds
you — and that rule is impossible to honor if the one engineer who knows what happened decides to sit on it.

None of this is legal advice — the exact obligations in any specific situation need a lawyer and the specific
facts, and this guide is deliberately not asserting precise trigger thresholds or the full 50-state landscape. What
it can teach honestly is the operative posture: report immediately, let people with the authority to make the
notification call actually make it, and don't be the reason the clock started running before anyone who could act
on it knew.

The cultural precondition underneath all of this, worth naming because it's the thing that actually determines
whether the honest version happens: early, honest reporting of a mistake only happens on a team where reporting a
mistake is survivable. If the organizational response to "I think I just ran this against the wrong environment"
is blame and punishment, the rational individual response next time is to quietly try to fix it and hope nobody
notices — and that's precisely the outcome this whole principle exists to prevent. The teams that actually catch
incidents early are the ones where the first instinct, trained by experience, is "I need to say something right
now," not "I need to see if I can make this go away first." Cross-link:
[incident-response](../incident-response/_index.md) for how the response process itself runs once an incident is
formally declared — this rung is specifically about the moment before that: recognizing you're in one, and
choosing to say so.

The handle: write your own disclosure trigger list before you're in the moment that needs it — the specific
conditions under which you'd stop and say something immediately — and actually rehearse the first sentence you'd
say. The sentence is harder to produce in the moment than it sounds; rehearsing it once, calmly, makes it far more
likely you say it at all when it's not calm.

This is [lessons/L09-when-it-goes-wrong](./lessons/L09-when-it-goes-wrong.md).

---

## Part 10 — Building a Custody Culture

Every principle in this guide, held only in one senior engineer's head, is a single point of failure — true even
of the engineer whose words opened this whole guide. Practices survive turnover and scale past the handful of
people you happened to train personally only once they're written down in a form specific enough to be checked,
rather than as a vague cultural feeling. "Be careful with production" checks nothing. "The undo script is pasted
into the ticket," "the row counts are recorded," "the credential used was scoped and time-bounded," "no unmasked
production data left the production boundary" — each is a yes/no question a reviewer can actually answer by
looking.

The real leverage move is pushing as many of these as possible out of culture and into automation, because
automation stops depending on anyone remembering, under deadline pressure, at 6pm on a Friday, to do the right
thing. Secret scanning in CI catches the leaked credential whether or not the engineer who committed it was
thinking about custody in that moment. A non-production sensitivity scan that fails the build if it finds
unmasked real data removes the decision from any individual's judgment entirely. A migration tool that refuses to
run without a rollback file present makes "I didn't write the undo" a build failure instead of a bad habit.
Credentials that expire on their own remove the need for anyone to remember to revoke them. Whatever can't be
automated yet still belongs somewhere checkable — a review template, a design-doc section that has to be filled
in before sign-off — rather than left as an unwritten expectation everyone's supposed to intuit.

Teaching this to juniors is installing reflexes, not transferring facts. Count before you delete. `LIMIT` before
you scan a table you don't fully trust yourself with yet. Write the undo before you run the do. Never a shared
login, ever, for anything. Never a production dump sitting on a personal laptop. Tell someone immediately the
moment something looks wrong. These become automatic the same way any reflex does: by watching someone senior
actually perform the discipline visibly, and — this is the part that matters — *especially* when it's
inconvenient, because juniors calibrate their own future behavior on what they watch seniors actually do under
real pressure, not on what the seniors say they'd do in the abstract. A senior who talks about careful custody and
then visibly cuts corners the one time a deadline is tight has just taught the more durable lesson, and it's the
wrong one.

The pre-flight custody review deserves to be a real artifact rather than an implicit assumption: a written
checklist someone actually walks through before being handed production credentials for the first time, ending in
a recorded decision — granted, granted with conditions, or not yet — rather than an unspoken "they seem
responsible, give them access." This is the practical, concrete form of the idea from Part 1: custody is earned,
and a pre-flight review is the moment that earning becomes visible and documented rather than assumed.

And finally, holding the line — because every principle here will, at some point, cost something real, and the
test of whether it's actually a principle or just a nice idea is whether it survives contact with a deadline. The
release where masking the staging refresh properly costs two extra days the team doesn't feel it has. The outage
at 2am where the fastest fix is a hand-typed `UPDATE` against production, skipping every rung of the blast-radius
ladder because there's no time. The discipline in that moment isn't a flat refusal — a blanket "no" with no
alternative is abdication, not leadership. It's arguing the point credibly: naming a concrete, genuinely safer
alternative, and being honest about what it costs, rather than pretending the safer path is free. The person whose
account balance is sitting in that table did not consent to your deadline. Cross-link: [engineering-safely](../engineering-safely/_index.md) and
[risk-management](../risk-management/_index.md) for the broader discipline this sits inside, and
[engineering-communication](../engineering-communication/_index.md), [code-review](../code-review/_index.md), and
[design-docs-adrs](../design-docs-adrs/_index.md) for where these checkable commitments actually get written down
and enforced day to day.

This is [lessons/L10-building-a-custody-culture](./lessons/L10-building-a-custody-culture.md).

---

## The Creed — the full principle set, in one place

This is the recitable version: everything above, compressed to a list you could actually run through in your head
in the minute before you touch a production credential.

1. **Access is not trust.** I am handed a credential once; I earn the right to keep it every time I use it.
2. **I never destroy the source.** Copy, then verify — independently, not by trusting that a job didn't crash —
   and only then remove, later, deliberately.
3. **Every operation I run is reversible**, and I can state the exact undo before I run the do, or I don't run it.
4. **I manage blast radius** — count, look, trial small inside a transaction, then batch with a throttle and a
   stop condition, every time, especially when I'm in a hurry.
5. **I take the least data the task requires**, named explicitly, never a bare `SELECT *` against anything
   sensitive.
6. **Every row I move carries its provenance** — where it came from, who moved it, when, with what script.
7. **Non-production never gets real, unmasked data by default** — masked, subsetted, and justified if it must.
8. **Nothing changes silently** — it's in a reviewed file or a script with a logged row count, never a bare
   hand-typed statement against something that matters.
9. **Every action is attributable to a named person**, never a shared login.
10. **Retention and deletion are written down and enforced**, including backups, exports, logs, and analytics
    copies.
11. **The purpose I'm using data for is the purpose it was collected for**, or I have a separate basis for the
    new use.
12. **Encryption covers everything, including the temporary copy** I made an hour ago and might forget about.
13. **A vendor holding my organization's data doesn't make it not my custody anymore.**
14. **Deletion has to reach every denormalized copy and search index**, not just the system of record.
15. **Pseudonymised is not anonymised** — it's still personal data, still fully in scope, until it's genuinely
    irreversible.
16. **De-identification reduces risk; it does not eliminate it**, under either HIPAA pathway.
17. **The secret is data too** — never at rest on my laptop, rotated on a schedule, and I know that scrubbing git
    history does nothing to a credential that's already been rotated.
18. **When something goes wrong, I stop, I preserve state, and I say so immediately** — containment is not
    cover-up, and the clock that matters may already be running whether or not I've said anything yet.
19. **I write these down in checkable form** so they survive without me, and I hold them visibly, especially when
    it's inconvenient, because that's the only time holding them actually means anything.

None of this is legal advice. It's the operating discipline underneath legal compliance — the practice that makes
the compliance real rather than theoretical. For the legal regimes themselves, the specific mechanics of a safe
migration, and the storage discipline behind secrets, see
[privacy-compliance-law](../privacy-compliance-law/_index.md),
[processes/data-migration-safety](../processes/data-migration-safety/_index.md), and
[secrets-management](../secrets-management/_index.md) — this guide was the ethic and the discipline; those are
the mechanics.
