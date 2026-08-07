# Zero-Downtime Operations: Tools

> The staff engineer's instrument panel for shipping change into a live system without ever letting old and new stop shaking hands.

Zero-downtime work is not a CLI you run. It's a discipline you instrument. The "tools" here are the concrete instruments that let you *see* the coexistence window while you're inside it — the diff counters, the lock views, the deploy dashboards, the feature-flag console — plus the migration primitives your database and orchestrator actually give you. This page is about which instrument answers which question, how a staff engineer reaches for each one under pressure, and — the move that separates seniors from staff — what you wire up *before* the change ships, because the incident is not the time to add logging.

If you haven't yet, read [the concepts route](./concepts.md) first: every tool below exists to serve one idea — old shape and new shape coexist until the last reader has moved.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Deploy/rollout dashboard** (orchestrator UI, canary controller) | "Where is the new version right now, and is the mixed-version fleet healthy?" | During any rolling/canary deploy — this is your view into the coexistence window in real time. |
| **Feature-flag console** | "Which readers/writers are on the new path this instant, and can I flip them back?" | At cutover, and any time you need an instant, deploy-free revert (the kill switch). |
| **Database lock / activity view** (e.g. `pg_locks` + `pg_stat_activity`, `SHOW PROCESSLIST`) | "Is this DDL or backfill about to block live traffic — or is it already?" | Before running any migration on a large table; live, while a backfill runs. |
| **Diff/mismatch metrics** (counters + sampled logs) | "Does the new shape actually agree with the old shape under real traffic?" | Throughout the dual-write/dual-read window — this is your proof, or your alarm. |
| **Migration runner / versioned migration tool** | "What schema version is applied where, and in what order did steps land?" | Every schema change — it enforces ordering and gives you an audit trail. |
| **Backfill job with checkpoint state** | "How far has the historical data migration gotten, and can it resume?" | The whole backfill phase; especially after any crash or pause. |
| **APM / traces / p99 latency** | "Is the change hurting the hot path, even without erroring?" | Continuously during canary and cutover — latency regressions hide where error rates don't. |
| **Schema registry / contract tests** | "Will this API or event change break a producer or consumer on another version?" | Before shipping any API/event evolution, especially with clients you can't force-upgrade. |
| **Replication lag monitor** | "Are reads from a replica seeing stale data relative to what was just written?" | Any migration where reads and writes can land on different nodes. |

---

## Core tools, deeply

### The deploy / rollout dashboard

**What it is.** The control surface of your orchestrator or canary controller — the view that shows how many instances run the old version, how many run the new, and the health signals for each cohort as the [rolling or canary deploy](./lessons/L04-deploy-mechanics-rolling-blue-green-canary.md) progresses.

**How a staff engineer actually uses it.** Not as a progress bar to watch fill up. You watch the *split*: the moment where roughly half the fleet is new and half is old is the moment your backward/forward compatibility assumptions are under maximum stress. A tutorial tells you "deploy went green." A staff engineer holds the canary at 5% and reads the new cohort's error and latency signals *against the old cohort as a control*, because an absolute number tells you nothing — a 0.3% error rate might be your baseline. The comparison is the signal.

**Power move.** Deliberately pause the rollout at the mixed point and generate or replay a write from an old instance, then a read from a new instance (and vice versa). You are actively exercising the [mixed-version fleet](./concepts.md) instead of hoping it's fine. If the handshake breaks, it breaks now, at 5%, with a control cohort still serving everyone else.

**Blind spot.** It sees process health, not data correctness. Every instance can report healthy while the new code path is silently writing the wrong thing to the new column. The dashboard will never tell you that — only diff metrics will.

### The feature-flag console

**What it is.** The runtime toggle surface that decouples *deploy* from *release*. Code ships dark; the flag decides whether the new read/write path is live.

**How a staff engineer actually uses it.** As the thing that makes the [cutover](./lessons/L08-flagged-cutover-and-rollback.md) a switch instead of a deploy. The whole reason to gate the read-side flip behind a flag is that reverting a flag takes seconds and reverting a deploy takes minutes you may not have. A staff engineer flips reads to the new shape for 1% of traffic, watches, ramps, and keeps a hand on the flag the entire time — because until the [contract phase](./concepts.md) drops the old shape, this flag is a real, reversible undo.

**Power move.** Wire the flag to your pre-agreed [abort criteria](./lessons/L08-flagged-cutover-and-rollback.md) so the kill switch is a decision made *before* the change, in calm, not a judgment call made at 2am in a panic. "Error rate on the new read path above X% for Y seconds → flip back" is a sentence you write down in the runbook and, ideally, automate.

**Blind spot.** A flag flips *behavior*, not *data*. Flipping reads back to the old shape is instant and clean. But if the new *write* path already corrupted rows, the flag doesn't un-corrupt them — that's what reconciliation is for. And past the point of no return (old shape dropped), the flag has nothing left to flip back to.

### The database lock / activity view

**What it is.** The live view of what's holding locks and what's waiting — `pg_locks` joined against `pg_stat_activity` on Postgres, `SHOW PROCESSLIST` / `SHOW ENGINE INNODB STATUS` on MySQL, or the equivalent your engine exposes.

**How a staff engineer actually uses it.** Preventively, not forensically. Before running any `ALTER` on a large table, you already know from [safe-DDL discipline](./lessons/L05-schema-expand-safe-ddl.md) which changes take a heavy lock (a [table rewrite](./dictionary.md), a `NOT NULL` add that scans every row) and which are metadata-only (a nullable column add). The lock view is how you *confirm* your mental model against this specific engine and version rather than trusting a blog post. During a [backfill](./lessons/L06-batched-backfills.md), you keep it open to watch for [lock contention](./dictionary.md) climbing as your batches compete with live writes.

**Power move.** Set a short statement timeout / lock timeout on the migration session so a DDL that unexpectedly tries to grab a lock it can't get *fails fast and releases* instead of sitting at the head of the queue blocking every query behind it. A blocked `ALTER` that holds a queued exclusive lock is how a "quick migration" becomes a full outage — the migration itself may be waiting, but everything behind it in the lock queue is now stalled too.

**Blind spot.** It shows you *this instant*. A migration that's fine at 3am under light load can be catastrophic at peak. The lock view doesn't model load you're not currently generating — that's why you rehearse against production-scale data and traffic, not an empty staging table.

### Diff / mismatch metrics

**What it is.** The counters and sampled logs emitted by [shadow-reads and reconciliation](./lessons/L07-dual-write-dual-read.md): mismatches by field, repairs performed, comparison errors.

**How a staff engineer actually uses it.** As the *only* honest answer to "is the new path correct?" Process health lies by omission; this doesn't. You set an explicit, numeric bar for "clean" (zero content mismatches over N days of full traffic, timing-window mismatches on fast-changing rows explicitly allowed) *before* you start the clock, and you treat every non-trivial mismatch category as one of exactly three things: a bug in your new write path, a bug in your comparison logic, or — the one that surprises people — a real bug in the *old* system you're about to make official by copying it forward.

**Power move.** Diff at the *field granularity that maps to the migration*, and tag mismatches by category so the counter is boring to read daily and a spike is unmissable. Whole-object diffs either drown you in noise from irrelevant fields or hide a real bug behind a passing aggregate.

**Blind spot.** Silence only means something if the path is actually exercised. Shadow-read sampled at 1%, or gated behind a flag nobody enabled in the environment that matters, produces quiet that is *absence of measurement*, not proof of correctness. Always verify your instrumentation's own coverage before trusting its calm.

### The migration runner

**What it is.** Your versioned schema-migration tool — the thing that records which migrations have applied, in what order, to which environment.

**How a staff engineer actually uses it.** To enforce the ordering rule that is the whole game in schema work: the additive migration ships *before* the code that uses it, and the destructive contract-phase migration ships *long after* the last reader has moved. A staff engineer never lets "expand" and "contract" ride in the same migration or the same deploy — they are separate, independently deployable, independently reversible steps, and the runner's history is the audit trail proving they were.

**Power move.** Keep the destructive contract migration (`DROP COLUMN`, `DROP TABLE`) as a separate, deliberately-delayed changeset with a written precondition — "safe to run only after dual-read has shown zero old-path traffic for N days" — so nobody runs the [point-of-no-return](./dictionary.md) step reflexively because it was "next in the queue."

**Blind spot.** The runner knows what schema changed. It has no idea whether any code still *reads* the old shape. That linkage lives in your logs and traces, not in the migration history — a migration tool will happily let you drop a column three services are still querying.

### Schema registry & contract tests

**What it is.** For events: a [schema registry](./dictionary.md) that validates a new message schema against compatibility rules before it's published. For APIs: [consumer-driven contract tests](./dictionary.md) that run the consumer's expectations against the producer.

**How a staff engineer actually uses it.** As the enforcement mechanism for extending parallel change [past the database and into contracts you don't fully control](./lessons/L09-evolving-apis-and-events.md). The registry mechanically rejects a breaking event change before it can poison a stream of already-persisted messages. Contract tests catch the dependency-ordering mistake — a consumer that requires a field the producer hasn't shipped — in CI instead of in production.

**Power move.** Configure the registry's compatibility mode to match your actual coexistence requirement (full/backward/forward), and *treat un-upgradeable clients — mobile, third parties — as permanent consumers*. Their contract is alive until they drain, which for a mobile app can be years. Encode that reality; don't wish it away with a deprecation date nobody can enforce.

**Blind spot.** Both tools check *shape*, not *semantics*. A field that keeps its name and type but changes meaning ("`status` now includes a value it never had") sails through every compatibility check and breaks consumers anyway.

---

## Choosing under pressure

The common situations, and which instrument you reach for *first*:

**"The deploy is out and something feels wrong."** Rollout dashboard first — is this a mixed-version problem (old and new instances disagreeing) or a uniform regression (everything on new and it's bad)? The split-vs-uniform read instantly halves your hypothesis space and tells you whether pausing the rollout even helps.

**"A migration is running and the app went slow."** Lock/activity view first, immediately. You are looking for one thing: is your DDL or backfill holding or queued behind a lock that live traffic needs? If yes, kill the migration session — releasing the lock is the fastest mitigation and it's reversible. Root-cause after the lock clears.

**"We cut reads over to the new shape and errors spiked."** Feature-flag console first — flip reads back to the old shape. It's seconds, it's reversible (you're pre-contract), and it stops the bleeding. *Then* open the diff metrics to learn what the new path was getting wrong. Stabilize, then diagnose — never the reverse.

**"A downstream consumer started throwing after our API change."** Schema registry / contract history first — was this a breaking change that slipped the compatibility check, or a dependency-ordering violation where we shipped a producer change a consumer wasn't ready for? That distinction decides whether you roll the producer back or push the consumer forward.

---

## Setup that pays rent

The staff move is temporal: you wire up the instruments *before* you need them, because the coexistence window is exactly when you have no spare attention to add them. Configure these before the change ships:

- **A control cohort you can compare against.** Canary is only as good as your ability to read the new cohort's signals *against the old cohort as a baseline*. Make sure your dashboards can slice metrics by version. A single blended error rate is nearly useless during a rollout.

- **Diff metrics and their dashboard, before the first dual-write.** The mismatch counters, tagged by field and category, with a panel you can glance at daily — built and verified *before* you turn on dual-write. Verify the instrumentation exercises the path (not sampled to silence). Adding this after you've already cut over means you never got the proof the whole phase exists to produce.

- **The feature flag wired to abort criteria, written down.** The kill switch and the numeric conditions that trigger it, agreed and documented in the runbook in calm, ideally automated. A flag you have to reason about mid-incident is half a flag.

- **Lock and replication-lag monitoring with alerts.** So a backfill quietly climbing toward contention, or a replica drifting behind, pages you *before* it becomes stale reads and dropped requests — not after a customer notices.

- **Rehearsal against production-scale data.** The migration timing, the lock behavior, the backfill throughput — all of it validated against a dataset and traffic shape that resemble production, because an empty staging table will happily lie to you about how long that `ALTER` holds its lock.

- **A written rollback plan naming what's reversible at each step.** Which flag flips back, which migration is destructive, where the [point of no return](./dictionary.md) sits. A [rollback plan](./dictionary.md) is only real if it existed before the change — improvised reversal under pressure is how a recoverable step becomes an outage.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments start showing you something wrong.
- [Concepts: the route up](./concepts.md) — the parallel-change spine every tool here serves.
- [Dictionary](./dictionary.md) — precise definitions for every term used above.
- [Database Migrations & Schema Evolution](../database-migrations-schema-evolution/_index.md) — the schema-side instruments in more depth.
- [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md) — the flag console and kill-switch discipline as its own craft.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — the monitoring, SLO, and canary-analysis foundations these tools sit on.
