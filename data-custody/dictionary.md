---
title: Data Custody — Dictionary
---

# Data Custody — Dictionary

Terms for the ethic and operating discipline of holding other people's data: the commitments you make to earn
credentials, the artifacts that prove you're keeping them, and the behaviours expected of you while you hold
access. For what PII *is* and how it flows through a system, see
[data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md). For the legal regimes, see
[privacy-compliance-law](../privacy-compliance-law/_index.md). For where secrets physically live, see
[secrets-management](../secrets-management/_index.md). For the mechanics of a safe migration, see
[processes/data-migration-safety](../processes/data-migration-safety/_index.md).

---

## Custody & duty of care

### Attributable action
Every read or write against sensitive data traces to a named individual account, not a shared login or a service
account three people know the password to. It exists so "who read this patient's record last month" has a real
answer instead of a shrug. The common failure is a shared `admin` credential used by a whole team, which makes
every access anonymous by construction. **Practice:** query session/audit logs for a specific record and confirm
a named person, not a role, comes back.

### Access grant
The technical record (an IAM policy row, a database role assignment) that permits a specific action — the
mechanical half of custody, as opposed to the trust half. An access grant proves you *can*; it says nothing about
whether you *should still* have it. See [authorization](../authorization/_index.md) for the mechanics of granting
and revoking.

### Audit log
The append-only record of who accessed what and when, the raw material any "who read this record" question is
answered from. It only functions as a control if someone actually reviews it periodically — an audit log nobody
reads is a compliance artifact, not an operating one.

### Credential
The specific key, token, or password that exercises an access grant. Distinguishing credential from grant matters
because a credential can leak independently of the grant it represents being revoked — see
[secrets-management](../secrets-management/_index.md).

### Custody
The state of holding access to data that belongs to someone else — not ownership, a temporary trust relationship
that must be continuously justified. It is distinct from access (a technical grant) because custody implies duty
of care even when no one is watching. People conflate "I have permission" with "I am trusted," and the gap between
the two is where incidents happen. **Practice:** for any system you can query, be able to state in one sentence
why you still need that access today.

### Custody statement
A short written artifact describing what data a person or job can touch, why, and for how long, reviewed and
corrected by the grantor rather than self-certified. It exists to convert an assumed permission into an examined
one. The mistake is writing it once and never revisiting it as the job's scope changes.

### Grantor
The person or team responsible for approving and periodically re-justifying an access grant — the one who signs
off on a custody statement rather than the requester self-certifying it. Naming a grantor is what stops "I
requested it" from silently becoming "I'm entitled to it."

### Duty of care
The obligation to act in the data subject's interest even in the absence of a technical control stopping you —
no browsing records out of curiosity, no `SELECT *` "just to look," no screenshot into Slack for a laugh. It is
what custody adds on top of authorization: authorization says you *can*, duty of care says what you *do* with
that. See [L01](./lessons/L01-custody-is-earned-not-granted.md).

### IAM policy
The technical machinery (roles, permissions, scopes) that implements an access grant in a cloud or database
platform. It is the concrete artifact behind the abstraction "custody" — precise, auditable, and reviewable, but
not itself a substitute for the judgment custody requires.

### Least privilege
Granting only the access required for the current task, not the access that would be convenient for future
tasks. It bounds blast radius before an incident happens rather than containing it after. The common drift is
"just give them admin, it's easier" — convenient once, expensive at audit and at incident time.

### Narrowest surface, shortest time
The operating target for any credential: the smallest set of tables/columns/rows, held for the smallest window,
not the broadest grant that would save a future ticket. It reframes access as a liability accepted, not a reward
earned. **Practice:** when requesting access, name the expiry date in the same request as the scope.

### Row-level empathy
Remembering that "the row" is a named person's treatment on a date, or their net worth and dependants — not an
abstract record. It exists to keep the discipline motivated by something other than fear of audit. The failure
mode is treating PHI or financial data as "just data" once you've seen enough of it that it stops feeling personal.

### Standing access
A grant that persists indefinitely once given, with no built-in expiry — the default pattern most systems ship
with, and the opposite of checked-out access. Standing access is the reason old employees, old contractors, and
old integrations so often turn up still able to reach production long after anyone remembers why.

### Pre-flight custody review
A written checklist walked through with someone before they are handed production credentials for the first time,
ending in a recorded decision rather than an informal verbal okay. It is the concrete moment custody is actually
granted, made auditable after the fact. See [L10](./lessons/L10-building-a-custody-culture.md).

### Trust as track record
Trust is an inference other people draw from your demonstrated behaviour over time, not a permission that gets
granted once and then persists. It is the reason custody must be re-earned continuously rather than assumed from
a past grant. See [L01](./lessons/L01-custody-is-earned-not-granted.md).

---

## Reversibility & recovery

### Append-only / corrections-row model
Instead of updating a value in place, insert a new correcting row and preserve the old one — the way financial
ledgers record adjustments. It makes "what did this look like at time T" answerable without a backup restore.
The common bug is UPDATE-in-place designs where the previous true value is simply gone.

### Backup-restore drill
Actually restoring a backup into a scratch database on a documented schedule, comparing row counts and spot-checking
known records, then tearing it down — as opposed to trusting that a backup job existed and "probably" succeeded.
A backup you have never restored is a hypothesis, not a control. **Practice:** the drill produces a dated log entry
with duration and pass/fail, not just a job-success email. See [L03](./lessons/L03-every-operation-is-reversible.md).

### Idempotent operation
An operation that produces the same end state no matter how many times it's run — re-running a failed migration
step doesn't double-insert rows or corrupt totals. Idempotency is a cheap form of reversibility insurance: it makes
"just run it again" a safe response to an ambiguous failure rather than a new risk.

### Kill switch
A tested, reachable mechanism to stop an in-flight batch operation immediately, distinct from a dry-run mode
(which never applies changes at all). It exists because "we can always Ctrl-C it" is not the same as a switch
someone has actually exercised under pressure. **Practice:** the kill switch has a rehearsal log entry, not just
a design doc mention.

### Point-in-time recovery (PITR)
Restoring a database to an arbitrary past timestamp rather than only to the last full backup, by replaying a
continuous change log (Postgres: base backup plus WAL archiving; MySQL: base backup plus binlog replay) forward
to the target time. It is the mechanism that makes "restore to 10:47am, one minute before the bad deploy" possible
instead of "restore to last night." `pg_verifybackup` checks a Postgres backup's integrity without a full restore.
SQL Server PITR mechanics are not asserted here — verify before relying on them.

### Restore verification
Confirming a restored database actually matches expectation — row counts, known-record spot checks — rather than
treating "the restore command exited zero" as proof. It is the same verification discipline as a migration applied
to the recovery path instead of the forward path.

### Reversible operation
A change engineered from the start with a known, written undo path, as opposed to one where reversibility is
discovered (or not) after something goes wrong. The undo is designed before the do, not improvised during a
crisis. **Practice:** if you cannot write the rollback command sequence, the operation isn't ready to run.
See [L03](./lessons/L03-every-operation-is-reversible.md).

### Restore-into-scratch
The specific technique of restoring a backup into a disposable, throwaway database (never production, never a
shared staging box) so a verification drill can compare counts and spot-check records without risking the
restored copy becoming a new, uncontrolled surface itself.

### Rollback script
The literal command sequence that undoes an operation, written and pasted into the ticket alongside the operation
itself, before either runs. It converts "we could roll this back if needed" from a hope into a checkable artifact.

### Snapshot-to-side-table
Copying the primary keys and current values of rows about to be touched into a side table before mutating them,
so the undo becomes a join back from the snapshot rather than a from-scratch reconstruction. It is a cheap daily
habit that covers most ad-hoc corrections without needing a full PITR restore.

### Soft delete
Marking a row deleted (a flag, a timestamp) rather than removing it, with a separate, later, boring job doing the
actual hard delete on a schedule. It buys a recovery window for the common "oops, wrong row" case at near-zero
cost. The mistake is never running the hard-delete job at all, which quietly turns "soft delete" into "no delete
policy," clashing with retention obligations.

### Transaction boundary
The explicit BEGIN/COMMIT wrapping around a write, with a deliberate pause to inspect results before committing —
as opposed to autocommit statements that are permanent the instant they run. It is the cheapest reversibility
control available and should be the default posture for any hand-run mutation against production.

### Recovery point objective (RPO)
The maximum acceptable amount of data loss, measured as time, if a restore is needed — "we can lose up to 5
minutes of writes" — which determines how frequent your backups or WAL archiving need to be. It is a design
input to a reversibility strategy, not a number you discover after an incident.

### Verified (as a technical term)
"The job said success" means only that nothing threw an exception — it is not verification. Real verification is
independent measurement of both sides of a copy: row counts per table/partition with variances traced to a named
transformation rule, checksums on key fields, aggregate sums on money columns, null-rate comparison, referential
integrity on the target, and spot checks of known records. **Practice:** nothing is deleted from a source until a
verification artifact exists that a second person could independently agree with. See
[L02](./lessons/L02-never-destroy-the-source.md).

---

## Blast radius & scoping

### Batch throttling
Applying a bulk change in bounded chunks with a pause and a stop condition between them, rather than one
unbounded statement, so an unexpected effect is caught at chunk 3 instead of discovered after chunk 400. It is the
last rung of the count-select-transact-batch escalation ladder.

### Blast radius
The scope of damage a single mistake — a missing WHERE clause, an over-broad credential, an unscoped migration —
can reach. `DELETE FROM claims WHERE tenant_id = 42` and `DELETE FROM claims` are one dropped clause apart; managing
blast radius means the second version is structurally impossible, not merely unlikely because everyone intends to
be careful. See [L04](./lessons/L04-manage-blast-radius.md).

### Blast-radius drift
The gradual, undocumented widening of what a credential or role can reach as tickets accumulate exceptions — "just
for this one migration" grants that never get revoked. It is why blast radius needs periodic re-audit, not a
one-time scoping exercise at role creation.

### Checked-out access
Time-bounded credential issuance for a specific task, expiring automatically, as opposed to a standing grant that
persists after the task is done. It shrinks the window an over-broad credential is exploitable and forces the
"why do I still have this" question to answer itself via expiry.

### Containment (structural)
Designing limits so a mistake *cannot* reach beyond a boundary — a scoped role, a tenant filter, a dry-run mode —
rather than relying on the operator's attentiveness in the moment. Structural containment holds when someone is
tired, rushed, or wrong about their own certainty; attentional containment does not.

### Count-select-transact-batch ladder
The four-step reflex before any bulk mutation: `COUNT(*)` with the exact predicate, then `SELECT ... LIMIT 10` and
actually read the rows, then run against roughly 1% inside an explicit transaction and inspect before commit, then
batch the remainder with a throttle and a stop condition — recording the count at each step. **Practice:** the
ticket or session log shows all four numbers, not just the final one. See
[L04](./lessons/L04-manage-blast-radius.md).

### Dry-run mode
An execution path that logs the changes an operation *would* make without applying them, used to sanity-check
scope before committing to a real run. It is distinct from a transaction rollback — a dry run never touches the
database at all.

### Environment-scoped credential
A credential valid for exactly one environment (dev, staging, prod), so a configuration mix-up cannot accidentally
point a job meant for staging at production. It is a structural fix for a class of incident that no amount of
carefulness prevents once the config is wrong. See [environments](../environments/_index.md).

### Read-only role
A database role granted SELECT and nothing else, used whenever the task is inspection, not modification. It
removes an entire category of accidental-mutation incident by making the mutating statement fail at the
permission layer rather than depending on the operator never typing UPDATE by habit.

### Schema/tenant-scoped credential
Access restricted to one schema or one tenant's rows rather than the whole database, so a mistake in one tenant's
migration cannot touch another tenant's data. See [multi-tenancy](../multi-tenancy/_index.md).

### Scoped credential
Any credential deliberately limited along one or more axes — role (read-only), environment, schema, or tenant —
as opposed to a broad, general-purpose credential reused across contexts because provisioning a narrower one felt
like extra work. Scoping is the single highest-leverage blast-radius control because it fails closed by default.

### Segregation of duties
The migration's author is not its approver — a second person reviews and signs off before a production-affecting
change runs, particularly load-bearing in regulated-finance contexts. It exists because self-review misses the
same blind spots that produced the mistake in the first place.

### Removal-first pressure
The predictable pattern where blast-radius controls (a scoped role, a batch throttle, a dry run) are the first
thing proposed for removal when a deadline is tight, on the reasoning that they're slowing things down. Naming this
pattern explicitly is what lets a team recognize and resist it in the moment instead of rationalizing the removal
case by case.

---

## Data classification & minimisation

### Anonymisation
Irreversible removal of identifying information with no key that could ever re-link the data to a person, which
takes the data fully outside GDPR's scope. It is a much higher bar than pseudonymisation and is frequently claimed
without being achieved — several EU supervisory authorities have taken enforcement action over data labelled
"anonymised" that was still technically re-identifiable. See [L05](./lessons/L05-completing-the-list.md) and
[privacy-compliance-law](../privacy-compliance-law/_index.md).

### Data classification
Labeling data by sensitivity tier (public, internal, confidential, restricted/PHI) so handling rules — who can
access it, where it can be copied, what masking it requires — attach to the label rather than being re-decided
per system. Without classification, "is this sensitive" gets answered inconsistently by whoever happens to be
touching the table that day.

### Data inventory
A maintained catalog of where sensitive data physically lives — which tables, which exports, which backups, which
downstream copies — as opposed to knowing it only for the systems currently top of mind. It is the prerequisite
for answering "did shadow data leak anywhere" with evidence instead of a guess.

### De-identification (HIPAA)
Removing or transforming PHI so it no longer identifies an individual, via two recognized pathways: Safe Harbor
(remove 18 defined identifier categories, plus no actual knowledge the remainder is re-identifiable) or Expert
Determination (a qualified expert formally certifies re-identification risk is very small). HHS OCR itself
acknowledges neither pathway eliminates risk — de-identification is risk reduction, not risk elimination. This is
engineering guidance, not legal advice; consult counsel for a specific determination.

### Explicit column list
Naming the exact columns a query or export needs, rather than `SELECT *`, especially against PHI or account
tables. It is the smallest, cheapest instance of least-data practice and doubles as documentation of intent in
the ticket. **Practice:** grep migration and export scripts for `SELECT \*` against sensitive tables as a review
gate.

### Lawful basis
The specific legal justification (consent, contract, legitimate interest, etc.) that permits processing a piece
of personal data for a *particular* purpose. Analytics on treatment data is a different purpose from delivering
treatment, and a lawful basis for one does not automatically cover the other. See
[privacy-compliance-law](../privacy-compliance-law/_index.md) for the regimes themselves.

### Least data
The commitment to touch, copy, and retain the minimum data needed for the task at hand, treated as a control, not
an optimisation. It shows up as explicit column lists, subsetting instead of full copies, and questioning "we
might need it later" as a justification for broader access.

### Minimisation
The general principle (GDPR Art. 5) that only the data necessary for a stated purpose should be collected,
processed, or retained. It is the umbrella term that least data, subsetting, and purpose limitation all sit under.

### Provenance
Metadata recording where a row came from and how it got here — `source_system`, `source_id`, `load_run_id` on
migrated rows, plus a run log mapping each run to an operator, timestamp, and script version. It is what lets you
answer "which migration put this value here, and can I trust it" months later. **Practice:** a migrated row
without provenance columns is a review-blocking gap, not a style preference.

### Pseudonymisation
Replacing identifiers with a token or pseudonym that *can* be reversed with additional information held
separately (GDPR Art. 4(5)). Pseudonymised data remains personal data and stays fully in scope of GDPR — it is
not a substitute for anonymisation and should never be described as "no longer personal data." See
[L05](./lessons/L05-completing-the-list.md).

### Purpose limitation
Data collected for one stated purpose should not be silently repurposed for another without a fresh lawful basis
— treatment data used for treatment is not automatically cleared for a marketing analytics pipeline. It is the
principle that makes "we already have the data" an insufficient justification on its own.

### PAN (primary account number)
The full card number on a payment card — the specific data element PCI DSS scope, tokenisation, and masking rules
in the finance domain are built around. Naming it precisely matters because "financial data" as a category is
too broad to write a control against.

### Subsetting
Reducing the *volume* of copied data (a sample, a date range, a small tenant set) as a minimisation control in its
own right, distinct from masking (which reduces sensitivity, not volume). Combined, masking plus subsetting is the
current bar for defensible non-prod copies; masking alone is no longer treated as sufficient. See
[L08](./lessons/L08-non-production-data.md) and [test-data-management](../test-data-management/_index.md).

---

## Movement & integrity

### Aggregate sum check
Comparing the sum of a numeric column (a money total, a count total) between source and target as a
verification technique — a cheap check that catches whole classes of transformation bugs a row count alone
misses. **Practice:** run it on every money column in a financial migration before the source is retired.

### Checksum / hash total
A SHA-256 (or similar) hash computed over a data block or over concatenated key fields, compared between source
and target to detect any byte-level divergence that a row count would miss. It is the strongest single integrity
signal available and should be part of any migration's reconciliation pass.

### Business-rule validation
Checking migrated data against domain-specific rules beyond generic integrity checks — a claim's paid amount
never exceeds its billed amount, a patient's discharge date never precedes admission. It catches errors that
counts, checksums, and null rates all pass but that a domain expert would immediately spot.

### Chain of custody (in motion)
The auditable record of every place data touched while moving between systems — a dump on a disk, a staging
table, an S3 object, a CSV in a Slack thread — each one a full-fidelity copy carrying none of the original's
access controls unless deliberately given them. See [L06](./lessons/L06-chain-of-custody-in-motion.md).

### Continuous checks (during migration)
Live monitoring while a migration runs — running counts, incremental checksums, schema-drift detection, and an
all-or-nothing batch commit/rollback — as opposed to only checking at the end. It catches a failure while the
source is still intact and the fix is cheap, rather than after the source has already been retired.

### Copy-verify-remove
The three separately-runnable steps that replace a single fused MOVE: copy the data, independently verify it,
and only later — on a different day, gated on the verification artifact — remove the source. Splitting these
three steps is what creates the window in which disagreement between the two copies is still detectable. See
[L02](./lessons/L02-never-destroy-the-source.md).

### Movement record
The artifact documenting a real data transfer end to end: what moved, through what staging points, verified how,
and with a timestamped destruction confirmation for every temporary copy created along the way. It is the
deliverable that makes a migration auditable after the fact, not just successful at the time.

### Named staging area
An access-controlled, encrypted location designated in advance as where migration artifacts live, replacing
"wherever was convenient" (a laptop, a personal cloud folder, an ungoverned bucket). Every temporary artifact
placed there gets an owner and a destruction deadline at creation time.

### Null-rate comparison
Comparing the percentage of NULLs per column between source and target — a silently-failed type coercion or a
broken join often shows up as a column suddenly 30-40% NULL in the target when the source had none. It is a cheap
check that catches failures a row count or a checksum on other columns would not.

### Referential integrity check (post-load)
Confirming foreign-key relationships still resolve correctly in the target after a migration — that every
child row's parent actually exists — since a naive copy can silently orphan rows the source's constraints would
have caught. It should run as part of every reconciliation pass, not just be assumed from "the load didn't error."

### Reconciliation pass
A full post-migration verification sweep covering row counts, checksums, aggregate sums, null rates, and
referential integrity — distinct from the continuous checks that run *during* migration (live counts, schema-drift
detection). Two-phase validation — continuous during, full reconciliation after — is the current norm; manual
reconciliation alone doesn't scale and introduces human error at any real volume.

### Row-count comparison
Counting rows per table (and per partition, for large tables) on both sides of a migration and tracing every
variance to a named, explicit transformation rule (a dedup step, a filter) rather than leaving it unexplained.
An unexplained variance is a blocking finding, not a footnote. See
[L02](./lessons/L02-never-destroy-the-source.md).

### Schema-drift detection
Monitoring for the source schema changing mid-migration (a column added, a type altered) so a long-running
transfer doesn't silently start dropping or mistyping data partway through. It belongs to the continuous-checks
half of two-phase validation.

### Staging table
An intermediate, purpose-built table a load lands in before being validated and promoted into its final target —
distinct from an ungoverned "temp" table someone created ad hoc and forgot about. Anything landing outside a named
staging area is, by definition, an unowned copy.

### Spot-check (known-record)
Manually tracing a small number of specific, recognizable records end to end from source to target and confirming
every field matches, as a sanity check that automated aggregate checks can miss (a systematic-but-averages-out
error, for instance). It is cheap, fast, and catches a different failure class than the statistical checks.

---

## Secret custody

### Credential rotation
Replacing a secret's value at the issuing system on a routine calendar schedule, not only in response to an
incident. An organization that only rotates during incidents has never proven its rotation path actually works,
and discovers the broken downstream dependency at the worst possible time. See
[L07](./lessons/L07-secret-custody.md) and [secrets-management](../secrets-management/_index.md) for storage
mechanics.

### GitGuardian / Gitleaks / TruffleHog / GitHub secret scanning
The current practiced tooling stack for secret detection: Gitleaks (pre-commit and CI scanning), TruffleHog
(verified scanning across full git history), GitHub's native secret scanning (free on public repos, with
partner auto-revocation for registered token types), and GitGuardian (enterprise governance and incident workflow
in regulated orgs). Naming these is descriptive of the category, not an endorsement of any single vendor's
completeness.

### Hardcoded secret
A credential committed literally into source, config, or a notebook rather than fetched from a vault at runtime —
the specific pattern secret scanners hunt for. GitGuardian's 2026 report cites roughly 29 million hardcoded
secrets pushed to public GitHub in 2025, a 34% year-over-year increase, illustrating this is a widespread and
worsening pattern, not a rare mistake.

### History scrubbing (BFG / filter-repo)
Rewriting git history to remove a leaked secret string, followed by a force-push. It removes the string from the
repository and does **nothing** to the credential itself, which stays valid at the issuing system and is already
held by anyone who cloned or scraped it before the scrub. Rotation always comes first; history cleanup is
secondary cleanup, not the fix. See [L07](./lessons/L07-secret-custody.md).

### Secret as data
The principle that a production credential is itself sensitive data under custody, not merely an implementation
detail — it never comes to rest on a laptop (not in `.env`, a saved connection profile, shell history, or a synced
password-manager note), and is checked out scoped and expiring for a task rather than held indefinitely.

### Unrevoked leak
A secret that leaked and was detected but never actually rotated — still valid at the issuing system despite the
exposure being known. GitGuardian's 2026 report found 64% of secrets confirmed valid in 2022 were still unrevoked,
which is the concrete evidence that rotation, not detection, is the real gap in most organizations' response.

### Verified scanning
Secret-scanning that confirms a discovered string is actually a live, valid credential (as opposed to a
false-positive-prone pattern match), which is what lets an organization prioritize response instead of drowning in
noise. TruffleHog's verification step against live token endpoints is the current example of this category.

---

## Non-production data

### Masking
Irreversible substitution of realistic-looking fake values for sensitive fields (names, emails, account numbers),
appropriate for non-prod copies since it is not meant to be reversed. Masking alone, without subsetting or a
documented justification for any real data retained, is no longer treated as sufficient for a defensible non-prod
copy — see [subsetting](#subsetting). See [L08](./lessons/L08-non-production-data.md).

### Lower environment
Any non-production environment — dev, staging, QA, a demo instance — characterized by weaker auth, broader
developer access, looser network exposure, less monitoring, and longer-lived data snapshots than production
carries. It is treated as a distinct risk tier precisely because those weaker controls sit behind the same
sensitive records production holds.

### Non-production sensitivity scan
An automated check of a lower environment for patterns matching real personal data (SSNs, emails, PANs), run
continuously rather than as a one-time point-in-time review, because shadow data — PII leaking into logs,
analytics tables, or backups — accumulates between reviews. **Practice:** the scan fails the build or raises an
alert; it is not a manual quarterly spreadsheet exercise.

### Shadow data
Sensitive data that has leaked outside its intentionally scoped boundary — into logs, analytics tables, backups,
or non-prod copies — that an annual point-in-time scope review will not catch because it accumulates continuously.
PCI DSS 4.0.1 moves toward requiring ongoing scope validation rather than a single yearly snapshot, phased in
through 2025-2026.

### Synthetic data
Statistically representative but entirely fabricated records generated to stand in for real data, used when even
masked real data carries too much risk — increasingly the answer for AI training sets. It carries no re-identification
risk by construction, unlike masking or tokenisation, which both start from real records.

### Test data management
The overall discipline of provisioning realistic-enough data for lower environments without exposing real
production records — the umbrella that masking, synthetic generation, tokenisation, and subsetting all serve as
techniques under. See [test-data-management](../test-data-management/_index.md) for the full practice.

### Tokenisation
Replacing an identifier with a token that maps back to the real value via a vault, reversible only for holders of
vault access — the standard treatment for payment card numbers (PANs) and the basis for PCI scope reduction:
systems holding only tokens, with no de-tokenisation capability and no ability to affect the cardholder data
environment, can be considered out of PCI scope.

---

## Retention & deletion

### Checkable principle
A custody commitment phrased as something a specific command, query, or artifact can confirm — "the undo script is
in the ticket," not "be careful with production." Checkable principles are what survive team turnover and scale
past the people who were trained on them personally; unchecked principles decay into vibes. See
[L10](./lessons/L10-building-a-custody-culture.md).

### Deletion job (auditable)
A scheduled process whose output shows exactly what it deleted — including from backups, exports, logs, analytics
copies, and search indexes — as opposed to a job whose only evidence is that it ran. **Practice:** the job's log
is itself retained as proof of what left the system and when.

### Data lifecycle (custody sense)
The full path a piece of data travels from creation through every copy, backup, and export, to eventual deletion
— the scope a retention schedule and a deletion job must both cover to be meaningful. See
[data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md) for the detailed lifecycle model itself.

### Retention schedule
A written, per-data-class policy stating how long a category of data is kept before deletion, covering primary
tables and every downstream copy (backups, exports, analytics, logs). Its absence is the most common reason "right
to be forgotten" requests fail silently against denormalised copies nobody remembered existed.

### Retention gap
The mismatch between a written retention schedule and what a deletion job actually reaches — commonly, a policy
covering the primary table while backups, exports, and analytics copies quietly outlive it. Naming the gap
explicitly is what turns "we have a retention policy" into "we have a retention policy that works."

### Right to be forgotten (operational)
The requirement that a deletion request actually reach every copy of a person's data — denormalised tables,
search indexes, cached exports, analytics warehouses — not just the primary record. It is an operational
completeness problem as much as a legal one; a deletion that only touches the source table is not a deletion.

### Third-party custody
Data held by a vendor, subcontractor, or downstream processor on your behalf is still your custody obligation —
"the vendor has it, not us" does not transfer responsibility for how it is protected or how deletion requests
are honoured. It requires the same retention, minimisation, and deletion guarantees applied contractually as you'd
apply internally.

---

## Incident & disclosure

### California 30-day rule (2026)
California's breach-notification statute moved to a fixed 30-calendar-day deadline for notifying affected
individuals, effective January 1, 2026, replacing the older "most expedient time possible" standard — cited here
as an example of the broader trend toward fixed deadlines, not as a complete summary of state law. Other states'
specific deadlines are not enumerated here; check current statute for the applicable jurisdiction. This is
engineering guidance, not legal advice.

### Containment (incident)
Stopping an in-progress mistake and preserving system state — including access logs establishing what was and
wasn't read — without starting uncoordinated "fixing," because remediation can destroy the evidence needed to
scope the incident. It is distinct from cover-up: containment pauses further damage, it does not mean staying
quiet about what already happened. See [L09](./lessons/L09-when-it-goes-wrong.md) and
[incident-response](../incident-response/_index.md) for handling from declaration onward.

### Disclosure trigger list
A written, pre-prepared list of the conditions that would obligate breach notification, drafted before an
incident rather than improvised during one, so the person who discovers a problem already knows whether the clock
has started. **Practice:** write it and rehearse the literal first sentence you'd say to report a mistake, before
you ever need to say it.

### Exceeding custody
The moment you touch data you weren't authorised to touch, in a way or volume you didn't intend — including quiet
versions like a query returning more rows than expected or an export landing in the wrong bucket. Recognizing this
moment honestly, rather than rationalizing it as within scope, is the first step of the incident response; see
[L09](./lessons/L09-when-it-goes-wrong.md).

### Discovery (breach)
The moment an organization becomes aware a breach occurred — the event that starts most notification clocks (HIPAA's
60 days runs "from discovery," not from when the breach happened). Delaying the moment you tell anyone what you
found is functionally delaying discovery for the whole organization, which is why individual silence is
consequential.

### GDPR 72-hour notification
The commonly cited GDPR trigger: notify the relevant supervisory authority without undue delay and, where
feasible, no later than 72 hours after the controller becomes aware of a qualifying breach. It is one of several
notification clocks that can run simultaneously across jurisdictions on a single incident. Engineering guidance,
not legal advice.

### HIPAA 60-day notification
The HIPAA-mandated window — 60 days from discovery — for notifying affected individuals of a breach involving
PHI, subject to law-enforcement delay requests and any stricter applicable state law. It runs alongside, not
instead of, other jurisdictions' clocks that may also apply to the same incident.

### Incident-survivable reporting culture
An environment where reporting your own mistake is met with support rather than punishment, which is the actual
precondition for early honest reporting happening at all. Without it, the disclosure trigger list and the
notification clocks are moot — nobody speaks up in time to start them. See
[L10](./lessons/L10-building-a-custody-culture.md).

### Multiple simultaneous clocks
The situation where a single incident can trigger several independent notification deadlines at once (GDPR,
HIPAA, and one or more US state statutes), each with its own timer and trigger condition. The practical operating
rule is to work to the *shortest* applicable deadline rather than resolve which regime "wins."

### Quiet restoration (anti-pattern)
Fixing a mistake and not telling anyone, on the reasoning that no harm resulted — this converts an honest error
into misconduct, because the organization may hold notification obligations resting on facts only the engineer who
found the problem has. The bright line is: containment is not the same thing as staying silent.

---

## Legal-adjacent vocabulary

### Breach (operational sense)
An event where data was accessed, disclosed, or altered outside its intended authorization or purpose — the
operational trigger that starts an incident response and potentially a notification clock, regardless of whether
it was malicious or accidental. Engineering guidance, not a legal definition; consult counsel for whether a
specific event legally qualifies.

### Controller / processor
GDPR's terms for who determines the purposes of processing (controller) versus who processes data on the
controller's behalf (processor) — a distinction that matters because obligations, including breach-notification
duties, differ by role. Engineering guidance only; specific role determination is a legal question.

### Custody discipline
The complete set of commitments this guide organizes around — don't destroy the source, keep operations
reversible, manage blast radius, and the rest of the completed list — treated collectively as the standard you
demonstrate to earn and keep production access. See [L05](./lessons/L05-completing-the-list.md) for the full set.

### Engineering guidance vs. legal advice
A standing caveat applied throughout this guide: statements about GDPR, HIPAA, PCI, or breach notification
describe qualitative engineering practice and widely-cited figures, not a legal opinion on any specific
organization's obligations. Specifics always require your own counsel's review.

### Data subject
GDPR's term for the individual a piece of personal data is about — the person whose consent, rights, and
notification interests the whole custody discipline exists to protect. Keeping this word in view is a check
against treating a "row" as an abstraction.

### Personal data (GDPR sense)
Any information relating to an identified or identifiable natural person — deliberately broader than "PHI" or
"PII" as informal shorthand, and the term that determines GDPR applicability. Pseudonymised data still qualifies
as personal data; only true anonymisation removes it from this category. See
[privacy-compliance-law](../privacy-compliance-law/_index.md).

### PHI (in a custody context)
Protected Health Information — the category of data whose custody obligations this guide grounds heavily in,
given telehealth as a recurring example. What PHI legally covers and its full lifecycle are owned by
[data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md) and
[healthcare-telehealth-engineering](../healthcare-telehealth-engineering/_index.md); this guide covers only how you
behave while holding it.

### Third-party governance
Contractual and technical controls extended to a vendor or subcontractor holding your data on your behalf —
audit rights, encryption requirements, deletion SLAs — the mechanism that makes "third-party custody is still
your custody" enforceable rather than aspirational.

### Regulated-finance custody
The wealth-management/financial-services analogue to PHI custody — net worth, account, and dependant data carrying
comparable sensitivity and comparable segregation-of-duties expectations. See
[wealth-management-domain](../wealth-management-domain/_index.md) for the domain itself.
