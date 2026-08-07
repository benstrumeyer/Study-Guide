# Data Modeling & Consistency: Tools

> The instruments that let you see a model's true shape — the constraints it actually enforces, the queries it actually serves, and the guarantees it actually holds under concurrency — instead of trusting the diagram in your head.

Modeling has a peculiar trap: the schema *looks* finished the moment the tables exist, so people stop looking. But a data model is only as good as what it enforces at 3am under load, and none of that is visible in a diagram. The tools below are how a staff engineer replaces belief with evidence — how you find out whether a foreign key is really there, whether that "cheap" migration takes a table-freezing lock, and whether the aggregate boundary you drew survives concurrent writes. None of this is exotic. It is the standard instrumentation of any relational engine, used with intent.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **System catalog / `information_schema`** | What does the schema *actually* declare — which columns, keys, constraints, indexes, defaults truly exist right now? | Before you trust any diagram, ORM model, or migration file; when reconciling "what we think we shipped" against production |
| **Constraint definitions (FK, UNIQUE, CHECK, NOT NULL)** | Which invariants does the database itself guarantee, versus which are only hoped for in app code? | Whenever integrity matters — auditing a model, reviewing a PR, chasing "how did this bad row get in?" |
| **`EXPLAIN` / `EXPLAIN ANALYZE` (query plans)** | How does the engine execute this query against this shape — what does it join, scan, sort, and how much does that cost? | Validating that a model serves its access pattern (Rung 3); confirming a denormalization actually paid off (Rung 4) |
| **Slow-query log / statement statistics** | Which queries are the real workload, and which shape decisions are hurting the most? | Reading the workload before you touch the schema; finding N+1 storms and the queries a redesign should target |
| **Live activity & lock views** | What is running right now, what is blocked, and who holds the lock? | During a migration; diagnosing stalls; catching a long transaction pinning old row versions |
| **Isolation level & transaction controls** | Under concurrency, which anomalies are possible on this operation? | Reasoning about Rung 8; reproducing a race in two sessions; choosing per-operation guarantees |
| **Migration tooling (versioned DDL + history table)** | What changes have been applied, in what order, and can this one be undone? | Every schema change (Rung 9); reconstructing how the current shape came to be |
| **Schema-diff / drift detection** | Does the schema in code match the schema in each environment? | Before a release; when prod behaves unlike staging; auditing an inherited system |
| **Two-session psql/CLI (or equivalent)** | Can I *construct* this concurrency anomaly on purpose, step by step? | Turning an abstract isolation argument into a reproducible timeline |

---

## Core tools, deeply

### The system catalog and `information_schema`

**What it is.** Every relational engine keeps a machine-readable description of itself — the tables, columns, types, defaults, keys, indexes, and constraints that truly exist — queryable through the standard `information_schema` views and the engine's own system catalogs. It is the schema's ground truth, not the diagram, not the ORM class, not the migration file someone forgot to run.

**How a staff engineer actually uses it.** The tutorial use is "look up a column type." The staff use is *reconciliation*: you never trust three sources that claim to describe the same schema (the ERD, the ORM models, the running database) until you've made the database itself the tiebreaker. When someone says "we have a unique constraint on email," you don't nod — you query the catalog and read the constraint out of the engine's mouth. Inherited a system with no documentation? The catalog *is* the documentation; you reconstruct the real model from it, including the constraints that no diagram ever captured. This is how you catch the migration that was written, reviewed, merged, and never actually applied to production.

**One power move.** Diff the catalog across environments programmatically. Pull the full constraint-and-index inventory from staging and from production and compare them line by line; the drift you find — an index that exists in staging but not prod, a `NOT NULL` that was quietly dropped — is exactly the drift that produces "works on staging, dies in prod."

**Blind spot.** The catalog tells you what is *declared*, not what is *true of the data*. It will happily report a column as nullable while every row happens to be populated, or show a foreign key that was added `NOT VALID` and never validated, so old rows may violate it. Declaration and data can disagree; the catalog only sees one side.

### Constraints as the model's real spine

**What it is.** Foreign keys, `UNIQUE`, `CHECK`, `NOT NULL`, and exclusion constraints are the invariants the database enforces on your behalf — the promises from Rung 1 that the engine will physically refuse to break. Reading them is how you learn what the model actually guarantees.

**How a staff engineer actually uses it.** You treat "where does this invariant live?" as the central question of any integrity review. For every rule the business cares about — an order must have a customer, a username must be unique, a status must be one of a fixed set — you locate exactly one of two homes: a constraint in the database, or a check in application code. Constraints hold under every write path, including the migration script, the admin console, and the one-off `UPDATE` someone runs by hand at 2am; application checks hold only on the paths that remember to run them. When you find an invariant that lives *only* in app code, you've found the future bad-data incident. The polymorphic-association work at Rung 7 is entirely a conversation about this: the exclusive-arc keeps the FK; the generic `parent_type`/`parent_id` pair surrenders it to app code, and you must know you made that trade.

**One power move.** When you must add a constraint to a large live table, add it in the "not yet validated" mode your engine supports so new writes are checked immediately without a long blocking scan, then validate the existing rows as a separate, low-lock step — and use that validation pass as a free audit that surfaces every pre-existing violation instead of hiding it.

**Blind spot.** A constraint tells you the rule is enforced *going forward*; it cannot tell you the data was clean *before* the constraint existed, nor can it express multi-row or cross-table invariants (like "the sum of these line items equals the order total") without triggers or careful transaction design. Some truths are simply outside what a declarative constraint can say.

### `EXPLAIN` and query plans

**What it is.** The planner's explanation of how it will (or did) execute a query against your current schema and statistics: which indexes it uses, which tables it scans fully, how it joins, sorts, and estimates row counts. `EXPLAIN` shows the plan; the analyze variant runs the query and shows real timing and actual row counts beside the estimates.

**How a staff engineer actually uses it.** This is the instrument that connects Rung 3 to reality. A model doesn't "serve an access pattern" as an opinion — it does or doesn't, and the plan shows you which. You read plans to validate that the query you designed the schema *for* actually uses the index you built, and to catch the moment a "small" query silently became a full scan because a predicate wasn't sargable or statistics went stale. Crucially, you read the *gap* between estimated and actual rows: when the planner thinks it'll touch 10 rows and touches 10 million, its whole plan is built on a lie, and no amount of query rewriting fixes a bad estimate — you fix the statistics or the model. After a denormalization (Rung 4), the plan is your proof the read got cheaper, and it's how you show the reviewer the join you removed is really gone.

**One power move.** Capture the plan of your key queries *before* a model change and diff it against the plan *after*. A migration that "shouldn't affect performance" that flips a nested-loop-over-index into a hash-join-over-scan is caught here, in review, instead of in an incident.

**Blind spot.** A plan describes one query in isolation, on the data distribution present when you ran it. It cannot tell you the plan will hold at 100x the data, under a different parameter value that hits a skewed key, or under concurrency where lock waits dominate the timing the analyze run never saw. It is a snapshot, and snapshots lie about the future.

### Slow-query logs and statement statistics

**What it is.** The engine's record of which statements ran, how often, and how expensively — either as a log of statements over a threshold or as aggregated per-statement counters. It is the workload, measured, rather than the workload you imagine.

**How a staff engineer actually uses it.** Rung 3 says model for the access pattern; this is where you *learn* the access pattern instead of guessing it. Before proposing a schema change you rank statements by total cost (frequency times per-call cost, not per-call cost alone — the cheap query run a million times outweighs the expensive one run twice), because that ranking tells you where redesign pays and where it's wasted rigor. This is also the surest N+1 detector in existence: the signature of N+1 is one identical parameterized query executed thousands of times per screen render, and it leaps out of the aggregated stats in a way no code read reliably does.

**One power move.** Sort by *total* time consumed and look only at the top handful; in almost every system a tiny number of statement shapes dominate the entire database load, and fixing the model around those two or three is worth more than any general "normalize everything" or "denormalize everything" instinct.

**Blind spot.** These stats show what *is* queried, not what *should* be. A missing feature, a query the app avoids because it's too slow to attempt, a report someone runs by hand in a spreadsheet because the schema can't answer it — none of that appears. The log is silent about the queries your model made too painful to write.

### Live activity and lock views

**What it is.** The engine's view of currently executing sessions, their state, how long they've run, and — critically — which sessions are waiting on locks held by which other sessions. This is your window into the *dynamic* behavior a static schema hides.

**How a staff engineer actually uses it.** During any migration (Rung 9) this view is open on a second screen, because the difference between a safe online change and a table-freezing one is visible here as a queue of sessions blocked behind your DDL. You watch for the specific danger of a schema change waiting on a brief lock that itself gets stuck behind a long-running transaction, silently blocking every query that arrives after it — a self-inflicted outage that the lock view predicts seconds before it happens. Outside migrations, this is where you catch the long-open transaction that (per Rung 8's MVCC discussion) is holding back cleanup of old row versions and bloating the table.

**One power move.** Before running risky DDL, check for the oldest running transaction first; if something has been open for minutes, your "instant" `ALTER` will queue behind it and then block the world. Kill or wait out the old transaction *before* you start, not after you've already jammed the queue.

**Blind spot.** It is a live, flickering view — by the time you read a row it may be gone. It shows contention happening *now*; it cannot show you the nightly job that causes it at 2am, or reconstruct the lock storm that already resolved. For that you need to have been logging (see Setup, below).

### Isolation levels and two-session testing

**What it is.** The transaction isolation setting is the dial from Rung 8 that decides which concurrency anomalies are possible for a given operation. Two database sessions run side by side are the microscope that lets you *see* those anomalies as concrete, reproducible timelines.

**How a staff engineer actually uses it.** You do not argue about isolation from memory; you open two sessions and construct the anomaly. Begin a transaction in each, interleave the reads and writes step by step, and watch whether session B sees session A's uncommitted change (dirty read), a value that shifted under it (non-repeatable read), a new row matching its predicate (phantom), or the write-skew case where each transaction's decision is individually safe and jointly wrong. Doing this once, by hand, converts isolation from a table of level names you half-remember into behavior you've watched happen. When a production data-corruption bug smells like a race, this is how you reproduce it deterministically instead of chasing a heisenbug.

**One power move.** Reproduce your specific suspected anomaly in two sessions *first*, then raise the isolation level (or add the constraint, or take the explicit lock) and re-run the exact same interleaving to prove the fix actually closes it. A fix you can't demonstrate closing the timeline is a guess.

**Blind spot.** Two hand-run sessions prove an anomaly is *possible*; they say nothing about how *likely* it is at production concurrency, or whether your fix's added contention will itself become the bottleneck. And the engine's real behavior may differ from the standard's label — snapshot isolation branded "repeatable read" still permits write skew — so you must test the engine you actually run, not the spec.

### Migration tooling and schema-diff

**What it is.** A migration framework applies ordered, versioned DDL changes and records which have run in a history table; a schema-diff tool compares two schemas (code-vs-database, or environment-vs-environment) and reports the delta. Together they are how a model's *evolution* stays legible and reversible.

**How a staff engineer actually uses it.** Every schema change is a reviewable, ordered, reversible artifact — never a hand-typed `ALTER` in a production console that no history remembers. The Rung 9 expand-contract discipline lives inside this tool: each additive step is its own migration, each with the rollback written beside it, so a teammate can execute the runbook at 3am. Schema-diff is your drift alarm: you run it before a release to confirm the schema you're deploying against is the schema you tested against, and when prod misbehaves unlike staging, the diff is the first thing you read because environment drift is the likeliest culprit.

**One power move.** Treat "can this migration be rolled back cleanly?" as a review gate. For every change, write and *test* the down-path on a copy before shipping the up-path; the migrations that have no safe rollback (a dropped column, a destructive type change) are exactly the ones you split into additive steps so you never need the rollback you can't perform.

**Blind spot.** Migration history tells you what DDL the framework ran; it cannot see changes made *outside* it — the manual index someone added by hand, the constraint dropped in a hotfix. The framework believes its own history; only a schema-diff against the live catalog reveals the reality it can't account for.

---

## Choosing under pressure

- **"Is this model even serving its queries, or is it fighting them?"** Start with the slow-query stats to find the statements that dominate, then `EXPLAIN ANALYZE` the top few. Stats tell you *where* the pain is; the plan tells you *why*. Only then look at the schema. Reaching for the diagram first is how you optimize the query nobody runs.

- **"Bad data got in — how?"** Start with the constraints, not the app code. Read what the database actually enforces on that table; the invariant that was violated almost always turns out to have lived only in application code, or in a constraint added `NOT VALID` and never validated. The catalog answers "was this even possible to prevent?" before you spend an hour reading services.

- **"The migration is about to run on the live table."** Open the live-activity and lock views *first*, and check the oldest running transaction. The question is not "is my DDL fast?" but "will it block, and is anything already in front of it?" You want the lock view predicting the outcome, not narrating the outage.

- **"Concurrent writes are corrupting state and I can't see how."** Reproduce it in two sessions before touching anything. Construct the interleaving by hand until the corruption appears deterministically; a race you can reproduce is a race you can fix and prove fixed. A race you're theorizing about is a race you'll ship twice.

---

## Setup that pays rent

The incident is not the time to add logging. The staff move is to instrument the model's behavior *before* you need to read it.

- **Turn on statement statistics and a slow-query threshold on day one.** The workload map that Rung 3 asks for is only trustworthy when it's measured over real traffic, and you cannot measure history you didn't record. Aggregated per-statement stats are the single highest-leverage thing to have running before you ever need them.

- **Log lock waits and long transactions automatically.** Configure the engine to log when a session waits on a lock beyond a short threshold, and to flag transactions open longer than they should be. Lock storms and version-bloat from a forgotten open transaction are invisible after they resolve; you want them written down when they happen, not reconstructed from user complaints.

- **Put schema-diff in the deploy pipeline, not in your head.** An automated check that the schema in code matches each environment turns "works on staging, dies in prod" from a recurring mystery into a build failure. Drift caught by a machine before release is free; drift caught by a customer is an incident.

- **Make migrations the *only* way the schema changes, and enforce it.** Revoke the ability to run ad-hoc DDL in production consoles so every change flows through versioned, reviewed, reversible migrations. This is what keeps the migration history honest enough to trust when you're reconstructing how the current shape came to be.

- **Capture baseline query plans for your critical paths.** Store the `EXPLAIN` output for your handful of load-bearing queries alongside the code. When a model change quietly regresses a plan, a diff against the baseline catches it in review — the cheapest place a regression can possibly be caught.

- **Wire constraint violations and failed migrations into your alerting.** A foreign-key violation or a `CHECK` failure in production is not just an error to swallow — it's the model telling you an assumption broke. Route those signals somewhere a human sees them, because they're the earliest warning that reality has diverged from the contract.

---

See also: [the concepts ladder](./concepts.md) for the reasoning these tools serve, and [the debugging playbook](./debug.md) for using them under fire.
