# Data Custody — Concepts

**The load-bearing idea: custody is earned and held, not granted.** Somebody hands you a production connection string. That act creates access, not trust. Trust is the thing you demonstrate afterwards, continuously, in the shape of your operations — that you copied rather than moved, that you can undo what you did, that a mistake at 2am would have touched a thousand rows rather than a hundred million. Data custody is the discipline of holding data that belongs to other people: the principles you commit to before you touch anything, the artifacts that prove you held them, and the way you behave when you are the one person in the room with the credential. The seed for this guide is a staff engineer's framing — *you're not deleting the source; your operations are reversible; manage blast radius; ... list goes on*. Rung 5 is where that list gets completed and made defensible.

**This is engineering guidance, not legal advice.** Regimes are described qualitatively; every specific deadline, threshold, and obligation must be checked against current law and your organisation's counsel.

**Companion guides — this one does not re-teach them.** What PII is and how it flows: [data-privacy-pii-lifecycle](../data-privacy-pii-lifecycle/_index.md). Controls that protect data at rest and in transit: [data-protection](../data-protection/_index.md). The legal regimes themselves: [privacy-compliance-law](../privacy-compliance-law/_index.md). The mechanics of executing a migration safely: [processes](../processes/_index.md). Schema change: [database-migrations-schema-evolution](../database-migrations-schema-evolution/_index.md). Storing and serving secrets: [secrets-management](../secrets-management/_index.md). Building safe test fixtures: [test-data-management](../test-data-management/_index.md). What to do once an incident is declared: [incident-response](../incident-response/_index.md). This guide is the **ethic and operating discipline** that sits above all of them.

Full ladder and file map: [_index.md](./_index.md) · self-assessment: [rubric.md](./rubric.md) · vocabulary: [dictionary.md](./dictionary.md) · the one-sitting version: [high-level-lesson.md](./high-level-lesson.md).

---

## Rung 1 — [Beginner] Custody is earned, not granted

**Cluster:** Foundations — the duty of care
**Handle:** Write a one-page **custody statement** for a system you already have access to: whose data it is, what you are permitted to do with it, what you would never do without asking, and who you tell if you get it wrong. Show it to the person who granted you the access and ask them to correct it.

"I have access" and "I am trusted" are different states, and conflating them is the single most common failure of judgement among competent engineers. Access is a row in an IAM policy — it can be provisioned by a busy admin in thirty seconds and it says nothing about whether you understand what you are holding. Trust is the inference other people draw from a track record of operations that were bounded, reversible, and disclosed. The data in a telehealth database is not "the users table"; it is the fact that a specific named person sought treatment for a specific condition on a specific date, and that person never met you. In a wealth-management context the equivalent row reveals someone's net worth, their dependants, and their divorce. You are holding facts people would be harmed by having published, and you are holding them on behalf of someone who promised those people it would not happen.

The practical consequence is that custody imposes duties that exist even when nobody is watching and no rule names them. You do not browse. You do not `SELECT *` out of curiosity. You do not screenshot a record into Slack to illustrate a bug. You do not pull a copy onto your laptop because it is easier to work with locally. Each of these is legal-adjacent in ways that vary by jurisdiction and contract — [privacy-compliance-law](../privacy-compliance-law/_index.md) covers the regimes — but the reason to refuse them is not primarily legal. It is that the credential you were handed is a statement someone made about your character on your behalf, and every unnecessary read spends it. Junior engineers get this wrong by treating access as a reward. The mature framing is that access is a liability you accept, and the goal is to hold as little of it, for as short a time, over as narrow a surface as the work actually requires.

---

## Rung 2 — [Novice] Never destroy the source

**Cluster:** The three named principles
**Handle:** Take any data-moving task you own and rewrite it as three separately-runnable steps — **copy**, **verify**, **then (later, separately) remove** — where the removal step is a different script, run on a different day, gated on the verification artifact. If you cannot split it, you do not yet have a safe operation.

The first principle is the cheapest insurance in engineering: the source system stays intact and authoritative until the destination is *proven*. A `MOVE` is a `COPY` and a `DELETE` fused into one transaction so you cannot inspect the gap between them. Splitting them buys you the most valuable thing in any migration — time in which both copies exist and disagreement is still detectable. In practice this means `INSERT INTO target SELECT ... FROM source` rather than anything that mutates or truncates the source; it means `pg_dump` to a retained artifact rather than a streamed pipe you cannot re-run; it means that if the destination is a new Mongo collection and the source is SQL Server, the SQL Server rows are still there, unmodified, a week later. The cost is storage. Storage is cheaper than an irrecoverable loss of client records by several orders of magnitude, and that trade is not close.

The load-bearing word is **verified**, and most engineers use it far too loosely. "The job said success" is not verification — it means the job did not throw. Verification is an independent measurement of the destination compared against an independent measurement of the source: row counts per table and per partition, with any difference traced to a named transformation rule rather than shrugged at; checksums or hashes over key fields; aggregate sums over numeric columns where money or quantities are involved; null-rate comparison per column, since a silently-failed type coercion shows up as a column that is suddenly 40% null; referential integrity re-checked on the target; and a spot-check of specific known records end-to-end. Rung 6 makes this concrete. The rule that ties it back: **nothing is deleted from the source until a verification artifact exists that a second person could read and independently agree with.** If the only evidence that the copy is good is your memory of watching it run, the source stays.

---

## Rung 3 — [Novice] Every operation is reversible

**Cluster:** The three named principles
**Handle:** Before running anything that writes to production, write the **undo** first — the literal script or command you would run if this is wrong in one hour — and paste it into the ticket. If you cannot write it, the operation is not ready.

Reversibility is designed, not discovered. The discipline is to write the rollback before the roll-forward and to be honest about whether it actually works. A common self-deception is "we have backups." A backup you have never restored is a hypothesis. The question is not *does a backup exist* but *what is the exact sequence of commands, and how long does it take, and when did someone last do it successfully?* Postgres gives you point-in-time recovery via a base backup plus continuous WAL archiving, replaying to a target timestamp, with `pg_verifybackup` available to validate backup integrity without a full restore; MySQL does the equivalent through binlog replay after a base backup. Whatever the engine, the practice that converts hypothesis into fact is the same: restore into a throwaway scratch database, compare row counts, spot-check known records, then tear the scratch environment down — on a schedule, timed and documented, not the first time you need it.

Below the backup layer sit the cheaper reversibility habits, and they carry most of the daily load. Soft delete before hard delete — set `deleted_at` and let a separate, later, deliberately boring job do the physical removal, so the window between "removed from the app" and "unrecoverable" is days rather than milliseconds. Append-only thinking — a corrections row is recoverable in a way an in-place `UPDATE` is not, which is why financial ledgers do not overwrite. Explicit transaction boundaries with a deliberate inspection between the write and the commit, so a wrong row count is caught before it is durable. Snapshot the specific rows you are about to touch into a side table first, keyed by primary key, so the undo is a join rather than an archaeology project. The honest test for the whole rung: **if this is wrong in an hour, what exactly do I run?** An answer that starts with "well, we'd have to figure out..." means the operation is not reversible and should not run yet. Related failure-handling patterns live in [resilience-failure-handling](../resilience-failure-handling/_index.md).

---

## Rung 4 — [Intermediate] Manage blast radius

**Cluster:** The three named principles
**Handle:** Convert one destructive query you would otherwise run whole into the **four-step ladder**: `SELECT COUNT(*)` with the exact predicate → `SELECT ... LIMIT 10` and read the rows → run against 1% in an explicit transaction and inspect before commit → batch the remainder with a throttle and a stop condition. Record the count at each step.

Blast radius is the question *how much can one mistake touch?* — and it is the principle that separates a bad afternoon from a company-ending incident. The two live one keystroke apart: `DELETE FROM claims WHERE tenant_id = 42` and `DELETE FROM claims` differ by a clause you can lose to an autocomplete. Containment is structural, not attentional. You cannot solve it by being careful, because everyone intends to be careful and the incidents happen anyway. You solve it by arranging things so that the worst outcome of a lapse is small: predicates validated by counting before executing, `LIMIT` habits so an unbounded statement is not muscle memory, dry-run modes that log intended changes without applying them, batching so a runaway job is caught after 5,000 rows rather than 50 million, throttles that leave the database responsive enough to interrupt, and a kill switch you have actually tested.

The other half of blast radius is the credential itself, and this is where custody meets [authorization](../authorization/_index.md). The surface you can touch should be the narrowest one the task requires: a read-only role when you only read; a role scoped to the specific schema or tenant; time-bounded, checked-out access rather than a standing grant; separate credentials per environment so a config mix-up cannot point a staging job at production. In a regulated-finance context this generalises to segregation of duties — the person who writes the migration is not the person who approves running it against production, so a single compromised or mistaken actor is insufficient. And note the direction of the pressure: blast radius controls are always the thing someone proposes skipping when a deadline is close, because they make the safe path slower. Holding them under that pressure is Rung 10.

```mermaid
flowchart LR
  A["COUNT with exact predicate"] --> B["SELECT LIMIT 10 — read the rows"]
  B --> C["1% in an explicit transaction — inspect, then COMMIT"]
  C --> D["Batch remainder: throttle + stop condition"]
  D --> E["Reconcile counts against step A"]
```
*The ladder that keeps a destructive statement from becoming an incident.*

---

## Rung 5 — [Intermediate] Completing the list

**Cluster:** The full principle set
**Handle:** Write the team's **custody charter**: every principle below, each paired with the concrete artifact or command that proves you held it, and each with the name of the person who checks it. A principle nobody can verify is decoration.

His three named principles are the seed; "list goes on" is an invitation. Here is the rest of the list, each stated as a commitment and paired with what makes it checkable:

- **Least data.** Take only the columns and rows the task needs. *Checkable:* the query you ran is in the ticket, and it names columns explicitly — no `SELECT *` against a table containing PHI or account data. Subsetting is a control, not an optimisation.
- **Provenance.** Every row in the destination can be traced to where it came from and which run put it there. *Checkable:* a `source_system` / `source_id` / `load_run_id` triple on migrated rows, and a run log that maps `load_run_id` to a timestamp, an operator, and a script version.
- **Minimisation and masking outside production.** Real personal data does not travel to lower environments unmasked. *Checkable:* a documented masking/subsetting step in the refresh pipeline, plus a scan of the non-prod database for known-sensitive patterns that returns clean. Rung 8 goes deep.
- **No silent mutation.** Nothing changes production data without leaving a trace. *Checkable:* the change is either in a migration file under review, or an audited script with a recorded row count; ad-hoc `UPDATE`s typed into a GUI are the thing being ruled out.
- **Attributable action.** Every action is tied to a human, not to a shared `admin` login. *Checkable:* individual accounts, session logging enabled, and a query you can run that answers "who read this patient's record last month?"
- **Defined retention and deletion.** Data has an expiry, and deletion actually happens — including in backups, exports, logs, and analytics copies. *Checkable:* a written retention schedule per data class, and a job whose output shows what it deleted last cycle.
- **Lawful basis and purpose limitation.** There is a stated reason this data is held and this use is within it. *Checkable:* you can name the purpose for the query you are about to run, and it matches what users were told. Analytics on treatment data is a different purpose from delivering treatment.
- **Encryption in transit and at rest, including the temporary copies.** *Checkable:* TLS enforced on every connection string; the dump file on disk is encrypted, has an owner, and has a deletion date on it.
- **Third-party custody is still your custody.** Handing data to a processor does not hand off the duty. *Checkable:* a contract, a defined scope, and a deletion commitment you can point at.
- **Right to be forgotten survives your architecture.** *Checkable:* you can describe, per system, how one person's data is found and removed — including denormalised copies and search indexes.

Two of these deserve a caution flag, because getting them wrong is legally consequential. **Pseudonymisation is not anonymisation.** Under GDPR, replacing identifiers with a token that can be reversed with additional information leaves the data as personal data, fully in scope; only genuinely irreversible anonymisation — no key, no realistic re-identification path — exits scope, and EU supervisory authorities have taken enforcement action against organisations that labelled data anonymised when re-identification remained feasible. "We masked it" is not "GDPR no longer applies." Similarly under HIPAA, de-identification has two recognised pathways — Safe Harbor (removing a defined set of 18 identifier categories, plus no actual knowledge that the remainder re-identifies) and Expert Determination (a qualified expert certifies re-identification risk is very small, in a documented, dated report). HHS OCR itself acknowledges neither eliminates re-identification risk; both reduce it to a level deemed acceptable. **De-identification is risk reduction, not risk elimination** — and specifics belong to counsel, not to this guide.

---

## Rung 6 — [Intermediate] Chain of custody in motion

**Cluster:** Moving data between systems
**Handle:** Produce a **movement record** for one real data transfer: what moved, from which system to which, under whose credential, when it started and finished, the source and target counts with any variance explained by a named rule, the checksum comparison, where every temporary copy landed, and the timestamped confirmation that each was destroyed.

Data is most exposed while it is moving. A migration from SQL Server to Postgres produces, in passing, a dump file on someone's disk, a staging table nobody owns, an S3 object with default permissions, a CSV in a Slack thread, and a laptop with a `\copy` output in `~/Downloads`. Each of those is a full-fidelity copy of the sensitive dataset with none of the access controls the original had. Chain of custody means the movement is a bounded operation with an inventory: you know every place a copy came to rest, and you can prove each one is gone. The discipline that makes this tractable is to route everything through a named staging area with real access controls rather than through wherever was convenient, and to give every temporary artifact an owner and a destruction deadline at the moment it is created.

Integrity verification is the other half, and the technique set is well established: row-count comparison between source and target with every variance traced to an explicit transformation rule (dedup, filter) and never left unexplained; checksums or hash totals — SHA-256 is the common choice — over data blocks or concatenated key fields; aggregate sums on numeric columns; null-rate checks per column; referential-integrity re-checks after load; and business-rule or calculated-field validation where derived values should still agree. Current practice is two-phase: continuous checks *during* the move (live counts, schema-drift detection, incremental checksums, all-or-nothing batch commit) plus a full reconciliation pass *after* completion. At any real scale this must be automated — manual reconciliation neither scales nor stays honest. The mechanics of executing such a migration are in [processes](../processes/_index.md); what this rung adds is the requirement that the movement leaves a written record someone else could audit.

```mermaid
flowchart TD
  S["Source (SQL Server)"] -->|"read-only credential"| ST["Staging — access-controlled, encrypted, owned"]
  ST -->|"transform + load"| T["Target (Postgres)"]
  S -.->|"counts, checksums, sums"| V["Reconciliation report"]
  T -.->|"counts, checksums, sums"| V
  ST --> D["Temp artifacts: dump, CSV, S3 object"]
  D -->|"destroy + confirm, dated"| X["Inventory closed"]
  V --> R["Movement record filed"]
```
*Every copy has an owner and an end; every count has a counterpart.*

---

## Rung 7 — [Advanced] Secret custody

**Cluster:** Holding the keys
**Handle:** Run a **secret custody drill**: pick one production credential, and answer in writing — where does it live, who can read it, when was it last rotated, what breaks if it rotates right now, and what is the exact command sequence to rotate it? Then actually rotate it during business hours and time it.

The credential is itself sensitive data you hold, and it deserves the same custody as the rows behind it. The mechanics of storage — vaults, injection, scoping — belong to [secrets-management](../secrets-management/_index.md); what this rung adds is the custody posture. A production credential should never come to rest on a laptop: not in a `.env`, not in a saved DBeaver connection profile, not in shell history, not in a password manager note that syncs to a phone. It should be checked out for a task, scoped to that task, and expire. When a credential must be long-lived, rotation is a routine on a calendar, not an emergency response — because an organisation that only rotates during incidents has never proven its rotation path works, and will discover the broken service dependency at the worst possible moment.

The critical practice, and the one most often gotten backwards: **deleting a secret from git history does not invalidate it.** Rewriting history with BFG or `filter-repo` and force-pushing removes the string from the repository; it does nothing to the credential, which remains valid at the source system, and which anyone who cloned or scraped the repo already holds. The correct order is **rotate first, clean up second** — revoke and reissue at the issuing system, confirm the old value is dead, then deal with the history. The current tooling stack around this is real and worth knowing: Gitleaks for pre-commit and CI scanning, TruffleHog for verified secret scanning across git history, GitHub's native secret scanning (with partner auto-revocation for registered token types), and GitGuardian for enterprise dashboards and incident workflow in regulated organisations. GitGuardian's 2026 reporting cites on the order of 29 million hardcoded secrets pushed to public GitHub in 2025, a 34% year-over-year increase, and found that 64% of secrets valid in 2022 remained unrevoked — the gap in most organisations is not detection, it is actually rotating.

---

## Rung 8 — [Advanced] Non-production data

**Cluster:** The hardest habit to fix
**Handle:** Take one lower environment and answer: **does it contain real personal data?** Prove the answer with a query, not a belief. If yes, produce a plan with a date to replace it — masking, subsetting, or synthetic generation — and name what would have to be true for anyone to argue the current state is acceptable.

A copy of the production database in staging is the most normalised bad practice in the industry, and it is a breach waiting for a trigger. Lower environments habitually have weaker authentication, broader developer access, looser network exposure, less monitoring, longer-lived snapshots, and no one watching the audit log — which means the same records are sitting behind a fraction of the controls that were promised to the people they describe. Regulators have noticed: GDPR Articles 5 (minimisation) and 25 (protection by design and by default) are the operative hooks, and EU authorities — Spain's AEPD notably — have published specifically on breaches originating in development and pre-production environments. The standard framing in current practice is that test environments must not contain unmasked personal data from real users, and where real data must be used, it is masked or pseudonymised first, subsetted to reduce volume, and the use is documented and justified.

The technique set is mature and there is real tooling. **Masking** substitutes realistic-looking fake values irreversibly — right for non-prod, since it is not meant to be reversed. **Tokenisation** replaces identifiers with tokens that map back through a vault; reversible with the right access, standard for payment card numbers, and the basis for PCI scope reduction — systems holding only tokens, with no de-tokenisation capability and no ability to affect the cardholder environment, can be treated as out of scope. **Synthetic data generation** produces statistically representative fake datasets when even masked real data is too risky, which is increasingly the answer for AI training sets. **Subsetting** reduces the *volume* copied, not just the sensitivity — a minimisation control in its own right, and the piece teams most often skip. Vendors actively in this space include Tonic.ai, DATPROF, Broadcom Test Data Manager and Synthesized; name them as evidence the category is real, not as endorsements. Two current-practice corrections worth internalising: masking alone without subsetting or a minimisation justification is no longer treated as sufficient for non-prod copies, and **shadow data** — PII or card numbers leaking into logs, analytics tables, backups, and non-prod copies outside the intentionally scoped environment — is an active gap that annual point-in-time scope reviews do not close. Construction of useful fixtures is [test-data-management](../test-data-management/_index.md); environment boundaries are [environments](../environments/_index.md).

---

## Rung 9 — [Expert] When it goes wrong

**Cluster:** Exceeding your custody
**Handle:** Write your **disclosure trigger list** before you need it — the specific observations that mean "I tell someone now, today, without waiting to understand it fully" — and the named person you tell. Then rehearse saying the first sentence out loud.

The defining moment in custody is not the careful migration; it is the twenty minutes after you realise you ran the update against the wrong environment. What you do in those minutes determines whether this is an incident that gets handled or a career-ending one. The recognition step matters first: you have exceeded your custody the moment you have touched data you were not authorised to touch, in a way you were not authorised to touch it, or in a volume you did not intend — and that includes the boring versions, like a query that returned more than you expected, an export that landed in the wrong bucket, or a credential you pasted into the wrong window. Containment comes next: stop the operation, preserve the state, and do not start "fixing" things, because uncoordinated remediation destroys the evidence needed to scope the incident — including the logs that establish what was and was not accessed.

Then disclosure, and the line that has to be drawn brightly: **containment is not cover-up.** Quietly restoring the data and not mentioning it is the failure that turns a mistake into misconduct, because the organisation may have notification obligations that depend on facts only you know, and its clock may already be running. Multiple clocks may run simultaneously — GDPR's notification to the supervisory authority is commonly cited as without undue delay and where feasible not later than 72 hours from becoming aware of a qualifying breach; HIPAA sets a 60-day window from discovery for notifying affected individuals, subject to law-enforcement delay and stricter state law; all fifty US states have their own statutes with differing deadlines, and California moved to a fixed 30-calendar-day individual-notification deadline effective 1 January 2026, illustrating a trend toward fixed clocks. Specifics change and vary — check current law — but the operative practical rule is **work to the shortest applicable deadline**, and that is impossible if the engineer who knows sits on it for a day. Handling from declaration onward is [incident-response](../incident-response/_index.md). What belongs here is the cultural precondition: honest early reporting only happens where reporting a mistake is survivable, which is a thing leadership either builds or destroys, and which Rung 10 asks you to build.

---

## Rung 10 — [Master] Building a custody culture

**Cluster:** Setting the standard
**Handle:** Run a real **pre-flight custody review** before someone on your team is handed production credentials — a written checklist they walk through with you, ending in a decision you record. Then be the person who says "not today" in a meeting where saying it costs something.

Principles that live in one senior engineer's head are a single point of failure. Making them durable means writing them down in a form that is *checkable*: not "be careful with production" but "the undo script is in the ticket," "counts before and after are recorded," "the credential used was time-bounded and scoped," "no unmasked production data left the production boundary." Checkable principles survive turnover, scale to people you have not personally trained, and — crucially — can be enforced by a pipeline rather than by vigilance. Secret scanning in CI, a non-prod scan that fails the build when sensitive patterns appear, migrations that will not run without a rollback file present, credentials that expire on their own: every principle you can move from culture into automation is one that stops depending on anyone remembering. The ones that cannot be automated go into review templates and design docs — see [design-docs-adrs](../design-docs-adrs/_index.md) and [code-review](../code-review/_index.md).

Teaching juniors is mostly about installing reflexes rather than knowledge: count before you delete, `LIMIT` before you scan, write the undo before the do, never a shared login, never a production dump on a laptop, tell someone immediately. Reflexes are built by doing the safe version enough times that the unsafe version feels wrong — which means senior engineers must perform the discipline visibly, including when it is inconvenient, because juniors calibrate on what you actually do under pressure rather than what you wrote in the wiki. And pressure is the real test. There will be a release where masking the staging refresh costs two days, or where the fastest fix is a hand-typed `UPDATE` on production during an outage. Holding the line there is not stubbornness; it is understanding that the person whose treatment record or account balance is in that table did not consent to your deadline, and that your ability to argue this credibly — with a concrete safer alternative and an honest cost, not just a refusal — is the thing that makes you the person others trust with credentials. Related: [engineering-safely](../engineering-safely/_index.md), [risk-management](../risk-management/_index.md), [engineering-communication](../engineering-communication/_index.md).
