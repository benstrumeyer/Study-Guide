# Why a Naive Schema Change Is an Outage

> An ALTER against a live table can lock out every read and write for its full duration, and the quieter failure silently breaks downstream integrations nobody is watching.

**Tier:** Beginner · **Lesson handle:** A one-page "danger map" listing every system that reads the panelist identity table, the failure mode if it loses access for 60 seconds, and which of those failures would be silent.

---

## Intuition

Imagine a train running at full speed on a single track. Passengers are boarding and exiting at every stop: survey tools are reading seats, the incentive system is checking tickets, the rescreening job is scanning faces. Now imagine someone decides to widen the track — while the train is moving. They don't reroute passengers. They don't pause at a siding. They pull out tools and start cutting rail mid-journey. That is what a naive `ALTER TABLE` does to a live production database.

The instinct that gets people into trouble is a reasonable one: "I just need to rename this column" or "I just need to add a `NOT NULL` constraint." It feels small. It feels surgical. But the database does not see it as small — it sees a structural change to a table it must guarantee is consistent for every concurrent reader and writer. To provide that guarantee, many databases hold an exclusive lock for the entire duration of the operation. On a table with ten thousand rows, that might be milliseconds. On a panelist table with years of accumulated profiles, survey responses, consent records, and linked minor-guardian pairs — it can be minutes. During those minutes, every query that touches that table waits. Not fails gracefully. Waits, silently, until either the lock releases or a timeout fires.

The lock is the visible danger. But there is a second, quieter danger that is worse: the downstream integration that keeps running, receives no error, and starts writing garbage into a column shape it no longer understands. That failure makes no noise. It does not page anyone. It just accumulates, silently, until a research team tries to pull a cohort and discovers the data has been wrong for three weeks.

---

## What's actually happening

### The lock mechanics

Most relational databases — and Postgres (which Supabase runs on) is the specific example worth understanding — require an **Access Exclusive Lock** to execute DDL statements like `ALTER TABLE`. This is the strongest lock available. It conflicts with everything: reads (`SELECT`), writes (`INSERT`, `UPDATE`, `DELETE`), and even weaker metadata operations. While the lock is held, every query that touches the affected table is queued. They do not fail; they pile up. When the ALTER finishes and the lock releases, all those queued queries fire at once — a stampede that can overwhelm connection pools and cause secondary failures.

There is also a subtler mechanic: getting the lock in the first place. Before Postgres can acquire Access Exclusive, it must wait for all currently-running transactions that touch the table to finish. If a long-running analytics query or a slow webhook callback is in the middle of reading the panelist table, the ALTER queues behind it — and every new query queued after the ALTER also waits behind the ALTER. So the table is effectively blocked from the moment the ALTER is issued, not just the moment it starts executing. In a busy system, the wait to acquire the lock can itself be a multi-minute outage.

Some databases offer online DDL or concurrent index builds that avoid the full table lock. Postgres has `CREATE INDEX CONCURRENTLY`. MySQL's InnoDB has evolved online DDL for some operations. But these are not universal, do not cover every type of change, and have their own failure modes. The default assumption — that an ALTER is safe on a live table — is wrong.

### The cascade through a glue-stack estate

Interpret's software estate is not a monolith where one system owns the data end-to-end. It is a hub-and-satellite topology: a CRM hub holds the canonical panelist identity, and roughly five satellite SaaS tools read from it continuously — incentive/payments systems checking whether a payout is owed, behavior/profile tools enriching the record, survey tools pulling cohort filters, customer-service tools looking up contact history, video-rescreening tools verifying identity before a session.

When the panelist identity table is locked, the cascade looks like this:

- The survey tool tries to filter a cohort and times out. The researcher sees an error — or worse, sees an empty result set and assumes no panelists qualify.
- The incentive system tries to verify a payout and stalls. A participant who completed a study does not get paid on time. That is a trust issue with real humans.
- The rescreening job cannot confirm biometric identity before a session. Sessions queue, researchers wait, and the session may be abandoned and need rescheduling.
- The webhook from an external survey platform fires, cannot find the panelist record to update, and silently drops the response. Nobody knows.

None of these failures are server crashes. They look like slowness, then timeouts, then missing data. In a glue-stack of AI-generated integrations — where an engineer used Lovable or Base44 to wire two APIs together without deep error handling — there may be no alerting on these failures at all. The integration just stops writing and reports nothing.

### The silent failure is worse than the lock

A lock-based outage is at least detectable. Users see errors. Support tickets come in. Someone investigates. The silent failure is harder: a downstream satellite that was reading `panelist.full_name` starts receiving a column renamed to `panelist.display_name` — or worse, the column is gone and the query now returns `null` without error because the SELECT used a wildcard or the integration silently swallowed the missing-column exception. The data looks fine. It is null. It is wrong. It accumulates.

In a PII-sensitive context like Interpret's GEG panel, "wrong data accumulating silently" is not just a data quality problem. It is a compliance exposure. If the human-to-consent link is corrupted — if a consent record no longer correctly maps to the data subject — you have a COPPA and GDPR provenance problem that may not surface until an audit or a participant dispute. The migration that felt like a quick column rename has broken the chain of custody for participant data.

### The unknown reader problem

In a grown-in-place integration estate, you do not have a complete map of everything that reads a given table or field. A column that looks "unused" in the application code may be read by:

- A BI/analytics tool connected directly to the database with a service account
- A legacy sync job scheduled at 3 AM that nobody has touched in two years
- An AI-generated integration that was wired up six months ago by a contractor and is not in any README
- A webhook consumer at a third-party SaaS that sends data shaped to the old column name

Before you change any schema element on a live table, you must answer: "Who reads this?" If you cannot answer that with confidence, you cannot call the change safe. The expand/contract pattern — which the next lesson covers — handles this by keeping the old shape and the new shape simultaneously available, so unknown readers keep working while the migration proceeds.

### Calibration: not all changes are equally dangerous

This lesson is not an argument for schema paralysis. It is an argument for calibration. Adding a nullable column with a default is low-risk on most databases — it does not require a full table rewrite and acquires a weaker lock briefly. Adding a `NOT NULL` constraint without a default on a large table is high-risk — the database must verify every existing row. Renaming a column is high-risk not because of locking but because of silent downstream breakage. Dropping a column is the highest risk of all — it is irreversible and immediately breaks any reader that references it.

The goal is to recognize which changes require ceremony — staged rollout, parallel columns, explicit backfill, downstream coordination — and which changes are genuinely low-cost. The ceremony is not bureaucracy. It is the engineering practice that keeps a live research panel's data readable, writable, and accounted for throughout the change.

---

## The workflow (copy this)

Before touching any schema element on a live table, run through this checklist:

**1. Characterize the table.**
How many rows? What is the write rate (rows per minute)? Is it the identity/PII hub or a peripheral log? The answers determine how much ceremony is required.

**2. Map every reader.**
Search application code, ETL scripts, BI tool connections, and webhook configurations for references to the table name and column name. List them. Note which ones have error handling and which ones silently swallow failures.

**3. Classify the change.**
Is this additive (new nullable column, new table, new index)? Is this a constraint tightening (adding NOT NULL, adding UNIQUE)? Is this a rename or removal? Additive changes are safest. Removal is never safe without a confirmed zero-reader check and a retention window.

**4. Estimate lock duration.**
For a full-table rewrite, rule of thumb: if the operation takes N seconds on a staging copy with production row counts, plan for N seconds of lock on production. If N > 5 seconds, the change requires the expand/contract pattern, not an in-place ALTER.

**5. Schedule and communicate.**
If the change carries any risk of visible impact, coordinate with every team whose tools read the affected table. A "quick schema change" that freezes the survey tool during a live study is not quick for the research team running it.

**6. Have a rollback plan before you start.**
What is the exact SQL or migration command that undoes this change? Can it be executed without data loss? If the rollback requires restoring from a backup, the change is high-risk and needs a maintenance window, not a casual deploy.

---

## Produce the artifact

Draw a one-page "danger map" for the panelist identity table (or the closest equivalent in your current system):

- List every system or integration that reads this table, based on your best current knowledge. Mark unknowns explicitly.
- For each reader, write one sentence: "If this table is unavailable for 60 seconds, this system will [fail visibly / fail silently / degrade gracefully]."
- Identify which of those failures would generate an immediate alert and which would accumulate silently.
- At the bottom, write one sentence: "The schema change I am considering is [additive / constraint / rename / removal] and affects approximately [N] rows. My lock estimate is [duration]. My rollback plan is [X]."

This artifact is not a ticket or a spec. It is a forcing function: if you cannot fill it in with confidence, you are not ready to make the change.

---

## Pitfalls

**"It worked fine on staging."** Staging rarely has production row counts. A 2-second lock on 10,000 staging rows becomes a 4-minute lock on 12 million production rows. Always test DDL performance against a production-sized copy.

**"The column is nullable so there's no rewrite."** True for column addition in Postgres 11+, but constraint changes, type changes, and index additions have their own cost profiles. Do not generalize from the safe case.

**"Nobody is using that column."** Grep the application repo is not sufficient. Service accounts, BI tools, external webhooks, and scheduled jobs may not appear in the application codebase. Ask the question out loud to the people who own those integrations.

**"I'll just do it during off-hours."** Off-hours reduces human impact but does not reduce technical risk. Scheduled jobs, nightly syncs, and third-party webhook retries often run during off-hours. Verify the actual quiet window, do not assume it.

**"The error handling will catch it."** AI-generated integrations frequently have optimistic error handling — they log and continue, or they swallow exceptions entirely. Assume glue code will not surface failures loudly. Design the migration so that failure is visible, not hoped-away.

---

## Terms used

**DDL (Data Definition Language):** SQL statements that change database structure — `CREATE`, `ALTER`, `DROP`, `RENAME`. These are distinct from DML (data manipulation: `SELECT`, `INSERT`, `UPDATE`, `DELETE`) and carry different locking implications.

**Access Exclusive Lock:** The strongest lock level in Postgres. Held during most DDL operations. Conflicts with all other operations on the same table, blocking every read and write until released.

**Lock queue:** When an ALTER waits for existing transactions to finish, all subsequent queries queue behind it, even if they could have run concurrently with each other. The ALTER becomes a bottleneck for everything that arrives after it.

**Hub-and-satellite topology:** An integration pattern where one system (the hub, typically a CRM or identity store) holds canonical records and multiple satellite tools read from or write to it. A failure in the hub cascades to all satellites.

**Silent failure:** A failure mode where a system continues operating and emits no error signal but produces wrong or missing data. Harder to detect than a crash; potentially higher impact because it accumulates unnoticed.

**Glue-stack:** An integration estate composed of AI-generated connectors, no-code automation, and lightweight scripts wiring together SaaS tools — as opposed to a centrally-engineered integration platform. Glue-stacks are fast to build and fragile under schema change because error handling is often minimal.

**Expand/contract (parallel change):** A migration pattern where the new shape is added alongside the old shape, both are maintained simultaneously, readers are migrated to the new shape, and only then is the old shape removed. Covered in detail in L03.

**Nullable column:** A column that accepts NULL as a value. Adding a nullable column with a default is generally the lowest-risk DDL operation because it does not require rewriting existing rows.

**Schema provenance:** The traceable history of how a data structure has changed over time — who changed it, when, why, and what downstream systems were affected. Critical for compliance audits when PII or consent data is involved.

---

## Going deeper

The expand/contract pattern (L03) is the direct answer to the problem this lesson names. Before reading it, sit with the danger map artifact — the act of listing unknown readers is often the most valuable part of the process.

For the locking mechanics specifically: the Postgres documentation on explicit locking and the lock compatibility matrix is worth reading once. It demystifies why some operations are safe and others are not, and gives you the vocabulary to have the conversation with a DBA or a platform team.

For the silent-failure concern: the right long-term answer is observability at the integration layer — monitoring that detects when a downstream system stops receiving expected data shapes, not just when it returns HTTP 500. That is an advanced topic, but the beginner version is simply: after any schema change, manually verify that each known downstream integration is still writing correct data. Do not assume. Check.

The throughline for this entire guide applies from rung one: a migration is never a single edit you flip on — it is a sequence of small, individually reversible steps where the old shape and the new shape coexist until reconciliation proves the new one is correct, so at no instant is the live panel's data unreadable, unwritable, or unaccounted for. This lesson is about understanding why that principle exists. Every subsequent lesson is about how to live it.
