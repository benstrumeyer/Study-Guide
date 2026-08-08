# Lesson 6 — Modeling Change: Soft Deletes, Audit Logs, and Temporal Data

> **Most schemas store only the present**: this lesson teaches your schema to remember the past — and shows you the cost of doing it wrong.

**Tier:** Intermediate  ·  **Lesson handle:** Three levels of history for one entity: a soft-delete scheme annotated with every query and constraint it taxes, an append-only audit table recording who changed what and when, and a bitemporal version table with one real query only it can answer — ending with a written verdict on which level the entity actually needs.

---

## Intuition

Picture a paper ledger at an old-fashioned accounting firm. Every transaction is written in ink. When the firm discovers a mistake — say, a payment was recorded to the wrong client — they do not erase the entry. Erasure would be fraud. Instead they draw a thin line through the wrong entry and write the correction on the next line, signed and dated. The ledger thickens over the years. Every crossed-out line is still fully legible. An auditor arriving ten years later can reconstruct exactly what the firm believed at any moment.

Now picture what happens when you hand that ledger to a new intern and tell them to "just delete the mistake and retype it." The correction takes five seconds. The audit trail evaporates. The auditor arrives and sees only the current, clean state — with no evidence that anything was ever wrong.

A database row is exactly that ledger entry. When you issue a `DELETE` statement, you are erasing in pencil — the ink is gone. When you issue `UPDATE`, you erase and rewrite, and the old value is gone forever unless you actively preserved it. The default relational model stores only the most recent version of the world. It is a whiteboard, not a ledger.

This lesson is about building ledgers. A soft delete is the mildest form: you cross the name out in pen rather than erasing it, but it is still on the page, and from that point on everyone reading the ledger must remember it is crossed out — every query, every unique constraint, every report. An append-only audit log is more disciplined: you write each change as a new line and never touch the old ones. A bitemporal model is the full ledger: you record not just what happened but when the world made it true, and separately when your database found out — because those two moments are often not the same.

Learning when to reach for each level, and when to refuse all three and just hard-delete, is the skill this lesson builds.

---

## What's actually happening

### Hard delete vs soft delete: the baseline choice

A **hard delete** removes the row. The disk space is eventually reclaimed. Foreign keys pointing at it become violations if the constraint is enforced, or silent dangling references if it is not. The row is gone for all practical purposes.

A **soft delete** leaves the row and sets a marker — typically a nullable `deleted_at` timestamp. The row continues to occupy space in the table, in its indexes, and in the query planner's mental model. The application now treats any row with a non-null `deleted_at` as though it does not exist.

The appeal is obvious: you can undelete. The cost is less obvious until you have paid it several times.

**The soft-delete tax** accrues everywhere the table is touched.

Every `SELECT` that should see only live data must add `WHERE deleted_at IS NULL`. This is not a one-time cost — it is a per-query, per-developer, per-code-review tax that compounds indefinitely. When a new engineer joins and writes a query without the filter, they get results that include deleted rows, and the bug may be silent for weeks. ORMs can configure a global scope to add the filter automatically, but global scopes have their own failure mode: they sometimes run where you do not want them (e.g., the admin screen that is supposed to show deleted rows).

**Unique constraints break.** Suppose `users.email` has a unique constraint. A user registers, gets soft-deleted, then tries to re-register with the same email. The constraint fires because the deleted row still holds the value. You can work around this by encoding the deleted state into the unique constraint (some databases let you create a partial unique index on `WHERE deleted_at IS NULL`), but now the schema has special-case logic baked in, and you have to remember to do this for every unique column on every soft-deleted table.

**Index and tombstone bloat.** Every soft-deleted row still lives in every index on the table. If your table has millions of deletions accumulating over years, the indexes grow without bound. Queries scanning the index must touch deleted rows and filter them out. In a high-deletion workload this can make index scans dramatically slower than they would be on a hard-delete table of equivalent active-row count.

**Foreign keys pointing at deleted rows become ambiguous.** If `orders` has a foreign key to `users`, and a user is soft-deleted, the orders still point to a user that the application considers nonexistent. Joins that were clean become subtly wrong — you JOIN to users, apply the `deleted_at IS NULL` filter, and the order silently loses its user. Or you do not apply the filter and the deleted user appears in aggregate reports.

**Reports double-count or leak.** Any report that uses `COUNT(*)`, `SUM(amount)`, or similar aggregates must account for deleted rows. A deleted order should not count toward revenue. A deleted user should not inflate monthly active user numbers. Every reporting query becomes a soft-delete-aware query.

None of these is fatal. They are a tax. The question is whether the benefit — recoverability — is worth the perpetual interest payment. For some entities it clearly is: if recovering a deleted user requires no more than clearing a flag, and accidental deletions happen regularly, the tax is worth paying. For others — ephemeral events, log entries, rows that are never truly "deleted" by users but are cleaned up by automated processes — the tax is pure waste.

```mermaid
stateDiagram-v2
    [*] --> Live
    Live --> Deleted : soft delete<br/>sets deleted_at
    Deleted --> Live : undelete<br/>clears deleted_at
    Deleted --> Purged : retention job<br/>hard-deletes after N days
    Purged --> [*]
```
*A soft-deleted row is not gone, just relocated to a state every query must know to exclude.*

### Append-only audit: facts inserted, never updated

The audit log takes a different approach. Rather than flagging the live row, you keep a separate table that accumulates one row per change. The live table remains clean and efficient. The history table grows monotonically.

The shape of an audit table is typically:

```
change_id  bigint primary key
entity_id  bigint not null
table_name text not null
operation  text not null  -- INSERT, UPDATE, DELETE
changed_by bigint         -- user or service account
changed_at timestamptz not null
old_data   jsonb
new_data   jsonb
```

The critical discipline is **append-only**: no row in the audit table is ever updated or deleted. This is what makes it tamper-evident. If an actor tries to cover their tracks by modifying the audit log, either they cannot (because the application does not expose an update path and the database role has no `UPDATE` privilege on the audit table) or the modification itself leaves evidence — a gap in the sequence, or a changed row in a row-versioned system.

The audit log answers questions like: "Who changed this order's status to 'refunded' and when?" or "What was the shipping address on this order before it was updated?" These are compliance and debugging questions, not application-runtime questions. The application reads from the live table; the audit table is consulted by support staff, security reviews, and incident investigations.

Triggers or application-level hooks can populate the audit table. Triggers run in the same transaction as the mutation, so the audit entry is atomic with the change. Application-level hooks are more portable but easier to forget — a raw SQL update that bypasses the ORM will not call an application hook.

One important design decision: do you store the full old and new row snapshots, or only the changed fields? Full snapshots are simpler to query ("what did this row look like at time T?") but grow large for wide tables. Storing only deltas is more compact but requires replaying changes forward from the initial insert to reconstruct a snapshot at a given point. Both are valid; for most audit use cases, full snapshots in a compressed JSONB column are the pragmatic choice.

### Valid-time and transaction-time: the two dimensions of when

Once you decide to model history seriously, you encounter a conceptual trap that catches most engineers the first time: there are two completely separate meanings of "when" for any stored fact.

**Valid-time** (sometimes called *application time*) is the time during which a fact was true in the real world — independent of when the database knew about it. A contract is valid from January 1 to December 31. A price is in effect from Monday through Friday. An employee holds a title starting on their promotion date. These ranges are about the world, not about the database.

**Transaction-time** (sometimes called *system time*) is the time at which the database recorded that it knew a fact. If your company learns on March 15 that an employee was promoted on February 1 (backdated), the transaction-time is March 15 and the valid-time start is February 1. These are different.

A schema that only records valid-time can answer "what was the price on July 4?" but cannot answer "what did our system show as the price on July 4 if you had queried it at the time, before the retroactive correction on July 10?" A schema that only records transaction-time (essentially, a raw audit log ordered by insert time) can answer the second question but not the first.

A **bitemporal** model records both. Each row carries four time boundaries: `valid_from`, `valid_to`, `recorded_from`, `recorded_to`. This lets you ask questions that no single-time model can answer: "What did our database believe, as of our March audit, about the contract terms that were in effect last November?" That question has a valid-time component ("in effect last November") and a transaction-time component ("as of our March audit"). Only bitemporal storage can answer it correctly.

The cost is real. Every query gains two range predicates. Inserts and updates become more complex — an update to a bitemporal row must close the current version's `valid_to` and open a new row, atomically. Reporting over bitemporal data requires careful range overlap logic. Developers who have not worked with bitemporal schemas before find the mental model disorienting at first.

Some relational databases have added native support for temporal tables, handling the version-splitting mechanics automatically. This reduces the implementation burden but the conceptual complexity remains — you still need to understand both time axes to write correct queries.

### Event sourcing: the ambitious form

Event sourcing treats the stream of state-changing events as the canonical source of truth, deriving current state by replaying those events. Instead of a `users` table with a current `email` column, you have a `user_events` table with rows like `{type: "UserEmailChanged", user_id: 42, new_email: "...", occurred_at: ...}`. The current email is whatever the most recent `UserEmailChanged` event says.

This gives you a complete, ordered history of every state change by definition — the history is not an add-on, it is the primary model. You can replay the event stream to reconstruct the state at any point in time. You can project the stream into multiple read models optimized for different access patterns. You get bitemporal-like capabilities without a separate bitemporal layer.

The cost is equally substantial. Queries for current state require either replaying events (expensive) or maintaining a projection that is updated as events arrive (introduces eventual consistency between the event log and the projection). The event schema becomes a contract that is very hard to change — events are immutable facts, so if you modeled them incorrectly, correction is painful. The operational and conceptual overhead is significant. Event sourcing is the right answer for domains where the history of change is the primary product — financial transaction ledgers, supply chain tracking, compliance-critical workflows — and overkill for domains where you only occasionally need to know what happened.

### The spectrum: cost vs need

It helps to think of history as a spectrum with five stations.

**Station 0: Hard delete.** No history. Clean, efficient. Use when the data truly has no meaning once removed — session tokens, transient caches, rows that represent in-progress computations that are superseded rather than corrected.

**Station 1: Soft delete.** Recovery possible, no history of changes. Use when accidental deletion is a real operational risk and the tombstone tax is acceptable given the table's size and query patterns.

**Station 2: Append-only audit.** Full change history, who changed what and when. Use when regulatory, compliance, or debugging needs require an audit trail, but time-travel queries ("what did the row look like at T?") are rare enough to handle by replaying the audit log manually.

**Station 3: Valid-time temporal.** Time-windowed facts stored as ranges. Use when the domain has inherently time-bounded data — prices, contracts, employment periods — where querying "as of date X" is a routine application feature.

**Station 4: Bitemporal.** Both valid-time and transaction-time. Use when you need to distinguish between when a fact was true in the world and when your system learned it — typically in financial, regulatory, or audit-intensive domains.

**Station 5: Event sourcing.** History is the model; state is a projection. Use when the change stream itself is the primary business artifact and operational complexity is acceptable.

The mistake most teams make is defaulting to station 1 (soft delete everything) without ever asking whether they need stations 2 through 5 — or whether station 0 would serve them perfectly well.

---

## The workflow (copy this)

Follow these four decisions in order for any entity you are modeling.

**Step 1: Does deletion need to be recoverable?**

Ask the product team: if a record is deleted, will they ever need to undelete it through the application, or see it in an admin screen? If yes, soft delete is warranted. If no — if deletion is truly "this data is no longer needed and will not be missed" — hard delete is cleaner.

If you answer yes, immediately enumerate the soft-delete tax for this specific table:
- Which queries touch this table? List them. Each one needs a `WHERE deleted_at IS NULL` filter.
- Are there unique constraints on this table? List them. Each one needs a partial index scoped to non-deleted rows, or an alternative encoding.
- Are there foreign keys pointing at this table from other tables? List them. Joins in those tables now need to decide whether to include or exclude deleted rows.
- How large will this table grow with accumulated tombstones? Is that acceptable?

Write this list down. It is not hypothetical debt — it is immediate.

**Step 2: Do changes need an audit trail?**

Ask the product team and any compliance stakeholders: do we need to know who changed this record, what it looked like before, and when? This includes not just regulatory compliance but debugging ("how did this order end up in this state?") and customer support ("the user says they did not change their plan — can we verify?").

If yes, design the audit table:
- What fields do you store? At minimum: entity_id, operation, changed_by, changed_at, old snapshot (as JSONB), new snapshot (as JSONB).
- How is the audit table populated? Trigger (atomic, transparent) or application hook (flexible, leakable)?
- Who has write access to the audit table? Ideally only the trigger or the specific application role that performs mutations, with no update or delete privilege.
- How long is audit data retained? Audit tables grow without bound unless there is a retention policy. State this in the design.

**Step 3: Do you need to query historical state as a first-class feature?**

Ask: will the application (not just an admin or auditor, but ordinary application code) ever need to ask "what was the state of this record on date X?" If yes, you need valid-time temporal modeling.

Ask further: will you ever need to distinguish between "what was true in the world on date X" versus "what did our system believe was true on date X, as of some later audit date?" If yes, you need bitemporal.

If neither of these questions comes up in normal use, the audit log (step 2) is sufficient for the rare historical investigation — an analyst can replay the log.

**Step 4: Pick the minimum level and commit.**

Do not reach for a higher station than you need. A bitemporal table maintained by a team that has never built one before will be full of bugs, and its complexity will outlast the engineers who designed it. Soft-deleting a table that does not need recovery is free debt with no equity. The right level is the lowest one that satisfies the actual requirements.

Write the verdict explicitly in a design note that lives with the schema migration: "This table uses soft deletes because product requires undelete in the admin panel. It does not use an audit log because there are no compliance requirements for this entity. The deleted_at filter must be applied in all N queries listed below."

---

## Produce the artifact

The deliverable for this lesson is a three-level history design for one entity of your choosing. Fill in every section.

```
ENTITY: ___________________________________________

═══════════════════════════════════════════════════════════════════════
LEVEL 1: SOFT DELETE
═══════════════════════════════════════════════════════════════════════

Column added:
  deleted_at  TIMESTAMPTZ  NULL  -- NULL means live; non-null means deleted

Soft-delete tax for this table:
  Queries that must add WHERE deleted_at IS NULL:
    1. _____________________________________________________
    2. _____________________________________________________
    3. _____________________________________________________
    (list all application queries that touch this table)

  Unique constraints that break and their fix:
    Constraint: _______________ on column(s): _______________
    Fix: partial unique index WHERE deleted_at IS NULL

  Foreign keys from other tables pointing here:
    Table: ________________ — join behavior on deletion: _______________

  Estimated tombstone growth (rows/month): _______________
  Acceptable? _______________

  Undelete mechanism: UPDATE <table> SET deleted_at = NULL WHERE id = ?

═══════════════════════════════════════════════════════════════════════
LEVEL 2: APPEND-ONLY AUDIT LOG
═══════════════════════════════════════════════════════════════════════

Audit table DDL:
  CREATE TABLE <entity>_audit (
    audit_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    entity_id   BIGINT       NOT NULL,
    operation   TEXT         NOT NULL CHECK (operation IN ('INSERT','UPDATE','DELETE')),
    changed_by  BIGINT       REFERENCES users(id),
    changed_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    old_data    JSONB,
    new_data    JSONB
  );

Population mechanism: [ ] Database trigger  [ ] Application hook
  Rationale: _________________________________________________

Write access: only role __________ may INSERT; no UPDATE or DELETE privilege.

Retention policy: _______________________________________________

Sample question this audit log can answer that the live table cannot:
  "___________________________________________________________"

═══════════════════════════════════════════════════════════════════════
LEVEL 3: BITEMPORAL VERSION TABLE
═══════════════════════════════════════════════════════════════════════

Version table DDL:
  CREATE TABLE <entity>_versions (
    version_id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    entity_id       BIGINT       NOT NULL,

    -- Valid-time: when this fact was true in the world
    valid_from      DATE         NOT NULL,
    valid_to        DATE,        -- NULL means currently valid in the world

    -- Transaction-time: when the database recorded this knowledge
    recorded_from   TIMESTAMPTZ  NOT NULL DEFAULT now(),
    recorded_to     TIMESTAMPTZ, -- NULL means this is the current belief

    -- Payload (the fields that change over time)
    <field_1>       ___________,
    <field_2>       ___________
  );

  -- No overlapping valid-time for the same entity in the same recorded period:
  -- enforce via exclusion constraint or application logic

The one question only this table can answer (that neither the live table
nor the audit log can answer correctly):
  "What did our system believe, as of <transaction date>,
   about the <field> that was in effect during <valid period>?"

  Concrete example for this entity:
  "___________________________________________________________"

═══════════════════════════════════════════════════════════════════════
VERDICT
═══════════════════════════════════════════════════════════════════════

Which level does this entity actually need?
  [ ] Hard delete only (no history needed)
  [ ] Soft delete (recovery needed; audit not required)
  [ ] Soft delete + audit log (recovery + change trail needed)
  [ ] Valid-time temporal (historical state is a query feature)
  [ ] Bitemporal (world-time and system-time must be distinguished)

Reason in one sentence:
  ___________________________________________________________

Queries that must be updated to respect this decision:
  1. _____________________________________________________
  2. _____________________________________________________
```

---

## Pitfalls

**Pitfall 1: Soft-deleting everything reflexively.**
The tell: every table in the schema has a `deleted_at` column, regardless of whether anything about the entity needs recovery or history.
Fix: Before adding `deleted_at`, answer one question: "When this record is deleted, will the application ever need to surface it again?" If the answer is "probably not, but just in case," the answer is no. Reserve soft deletes for entities where recovery is an explicit, named requirement.

**Pitfall 2: Breaking unique constraints with tombstones.**
The tell: a user is soft-deleted, tries to re-register with the same email, and gets a unique constraint violation. Support tickets arrive. Engineers add a workaround that appends `_deleted_<timestamp>` to the email on delete.
Fix: When you add a soft-delete to a table with unique constraints, immediately audit every such constraint and replace each with a partial unique index that excludes deleted rows (e.g., `CREATE UNIQUE INDEX ON users (email) WHERE deleted_at IS NULL`). Do this as part of the same migration, not later.

**Pitfall 3: A mutable audit log that defeats the purpose.**
The tell: the audit table has `UPDATE` and `DELETE` privileges granted to the application role. When an engineer wants to "clean up" audit rows older than 90 days, they run a DELETE. When a customer disputes a charge, someone edits the audit row to reflect a more favorable sequence.
Fix: The database role that the application uses should have only `INSERT` on audit tables — no `UPDATE`, no `DELETE`. Retention cleanup should run under a separate, restricted role that is only used for scheduled maintenance, with the schedule and policy written in the schema migration comment. Immutability is the entire point of the audit log; a log anyone can edit is just another mutable table.

**Pitfall 4: Conflating valid-time and transaction-time.**
The tell: a backdated correction is made — a contract start date is moved from the 5th to the 1st retroactively — and the system now shows the record as having always started on the 1st, with no trace that it was previously recorded as the 5th. An audit shows the record was corrected, but there is no way to reconstruct what the system reported before the correction.
Fix: Before modeling time, explicitly answer: "Do we ever need to distinguish between when this fact was true in the world and when we learned it?" If yes, the model needs both time axes. Do not collapse them into a single `updated_at` column and call it done.

**Pitfall 5: Adopting event sourcing where latest-value would do.**
The tell: the team is excited about event sourcing. Three months in, every query for "the current user" requires finding the most recent event per user_id, and the event table has no good index for it. Projections are perpetually stale. Onboarding new engineers takes weeks.
Fix: Event sourcing is appropriate when the change stream itself is the primary business artifact — when business rules operate on the sequence of changes, not just the current state. If the only reason for event sourcing is "we might want history someday," a bitemporal table or an audit log costs far less operationally and cognitively.

**Pitfall 6: Forgetting that deleted rows leak into aggregate reports.**
The tell: monthly revenue is slightly higher than it should be because deleted orders are included in the `SUM(amount)` query that was written before soft deletes were added. The discrepancy is small enough to go unnoticed for two reporting periods.
Fix: When you introduce soft deletes to a table, enumerate every aggregate query that uses it — not just the row-level lookups, but the `COUNT`, `SUM`, `AVG`, `GROUP BY` queries in reports, dashboards, and billing reconciliations. Each one needs the filter. Add it now, not when a discrepancy surfaces in a board presentation.

---

## Terms used

- **Hard delete** — physically removing a row from the table; the row is gone and its space is eventually reclaimed.
- **Soft delete** — flagging a row as deleted (typically via a `deleted_at` timestamp) rather than removing it, leaving the row in place and taxing every query, constraint, and index that touches the table.
- **Tombstone** — the marker left by a soft delete; the row that remains after logical deletion, occupying index space and requiring filters.
- **Audit log** — a record of who changed what and when; most effective when append-only and immutable, with no update or delete privilege granted to the application role.
- **Append-only** — a modeling discipline where facts are only ever inserted, never updated or deleted, preserving an immutable history of all past states.
- **Temporal data** — data modeled with time as a first-class dimension so historical states can be queried directly, rather than reconstructed from a log.
- **Valid-time** — the time during which a fact was true in the real world, independent of when the database recorded it.
- **Transaction-time** — the time at which the database recorded that it knew a fact; distinct from valid-time when backdated corrections occur.
- **Bitemporal** — a modeling approach that records both valid-time and transaction-time, enabling queries of the form "what did our system believe, as of date X, about the state of the world at time Y?"
- **Event sourcing** — storing the ordered stream of state-changing events as the canonical source of truth, deriving current state by replaying or projecting the stream.
- **Partial unique index** — a unique index that applies only to rows satisfying a predicate (e.g., `WHERE deleted_at IS NULL`), enabling unique constraints that exclude soft-deleted rows.
- **Aggregate** — a cluster of data that changes together, owned by one transaction; relevant here because the aggregate boundary determines what goes into the same version record vs. separate audit entries.

---

## Going deeper

**Read:**
- The SQL:2011 standard introduced native temporal table support; look at how your specific database engine implements `PERIOD FOR SYSTEM_TIME` and `PERIOD FOR APPLICATION_TIME` if it does — the syntax varies significantly, but understanding the native mechanism helps you avoid reinventing it poorly by hand.
- Richard Snodgrass's work on bitemporal databases is the academic foundation; his writing is dense, but the core insight about the two time axes is worth absorbing before designing a bitemporal table of any consequence.
- The Martin Fowler pattern catalog entry on "Temporal Patterns" covers valid-time modeling in an application context without requiring a bitemporal system; useful for domain modeling when full bitemporality is overkill.

**Practice:**
- Take one table from a project you know well and write the three-level artifact from the lesson. Go through the soft-delete tax checklist honestly — count the actual queries that would need filters. The number is usually higher than your first guess.
- Take the audit table design and actually build it: create the table, write a trigger that fires on INSERT, UPDATE, and DELETE, and then make several changes through your application. Query the audit table. Verify the old_data and new_data columns are accurate. Notice what the trigger does and does not capture (hint: raw SQL bypassing the ORM will still fire the trigger; in-application logic that calls the trigger via the ORM will too).
- Design a bitemporal prices table for a simple e-commerce scenario: a price is set to a value effective on a future date, then a correction is made before that date arrives. Write the query that answers "what was our system showing as the price on December 15, if you had queried it on December 12?" Verify the query produces a different answer than "what was the price that was in effect on December 15?"

**Bridge to Rung 7 — Polymorphism, Hierarchies, and Hard Relationships:**
You have now modeled entities that change over time. Rung 7 confronts a different structural challenge: entities that do not fit cleanly into a single type. An audit log entry might need to reference a user, or an API key, or a service account — all "things that can take an action" — without a clean common foreign key. A content hierarchy might be a category that contains categories, categories that contain products, and products that contain variants, all with different attributes. These are the relationships the textbook one-to-many ignores: polymorphic associations, self-referential trees, and multi-level hierarchies. The design decisions at rung 7 carry the same cost-vs-integrity tradeoff you saw here: the cleanest SQL structure is not always the fastest, and the most flexible structure is usually the weakest on constraints. Rung 7 forces you to price each option.
