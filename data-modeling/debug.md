# Data Modeling & Consistency: Debugging at Staff Level

> Data-model bugs rarely announce themselves as crashes — they show up as data that quietly disagrees with itself, days after the write that caused it. This is how you find the write, not just the wrong row.

Most debugging you were trained on has a stack trace pointing at the guilty line. Data-model debugging almost never does. The corruption you're staring at was committed by a write path that finished successfully, returned 200, and moved on — the damage only became *visible* when some later read joined two facts that should have agreed and found they didn't. The bug is separated from its symptom by time, by process, and often by which of several write paths forgot the rule. Staff-level debugging in this domain is the discipline of reasoning backward from a bad *state* to the *write* and the *model gap* that allowed it — and knowing when the honest move is to stop root-causing and stabilize the data instead.

---

## How this layer fails

The characteristic failure modes here are specific, and naming them is half the battle:

- **Silent drift between duplicated facts.** A denormalized copy (Rung 4) — a cached count, a duplicated display name, a stored total — falls out of sync with its source because one write path updated the source and forgot the copy. Nothing errors. The two values simply disagree, and every read after that serves a number that's quietly wrong.

- **Orphans and dangling references.** A child row points at a parent that no longer exists, or a `parent_type`/`parent_id` polymorphic pair (Rung 7) references a row the database was never allowed to enforce. This is the signature failure of *missing* foreign keys — the integrity that was supposed to live in the schema was left to application code that didn't hold.

- **Constraint violations that surface at write time.** A `UNIQUE` or `CHECK` or foreign-key violation that blows up an insert — usually not because the *new* write is wrong, but because the *model* is wrong: the uniqueness assumption never held, or a soft-deleted row (Rung 6) still occupies the value someone is trying to reuse.

- **Concurrency anomalies corrupting invariants.** Two transactions each read a shared state, each decide their write is safe, and the combination violates an invariant neither could see — write skew (Rung 8) and its cousins. The result is a state that *no single code path could ever produce on its own*, which is exactly why it's so baffling to read.

- **Migration-induced corruption.** A backfill (Rung 9) that raced against live writes and lost, a dual-write window where old and new shapes diverged, a type change that silently truncated. The bad rows all share a timestamp: the migration window.

- **Aggregate-boundary violations across services.** A saga (Rung 10) left a partial-failure state — payment charged, shipment never created — because a compensating action didn't run or a consumer wasn't idempotent and double-processed. The data is internally consistent in each service and globally wrong.

- **Temporal and soft-delete leakage.** A query forgot to exclude soft-deleted rows, so dead data resurfaces; or a "current value" query against a temporal model (Rung 6) picked the wrong version because it didn't pin the time axis correctly.

The through-line: almost none of these throw at the moment of the bug. They throw, if ever, at the moment of the *read* — which is why the timestamp on the exception is a liar.

---

## The triage sequence — the first fifteen minutes

Do these in order, and the order is not arbitrary:

1. **Characterize the bad data before touching code.** Pull the actual wrong rows. Is it *one* row or a *class* of rows? Is it drift (two values disagree), an orphan (a reference to nothing), a duplicate (a uniqueness assumption broke), or an impossible state (a combination no single path produces)? The *shape* of the corruption points directly at the failure mode above — you're pattern-matching a symptom to a taxonomy, and it takes two minutes.

2. **Establish the blast radius and the time window.** Query for every row exhibiting the corruption and read their timestamps. A tight cluster in one window screams *migration or deploy*; a steady trickle screams *a write path that's always been broken*; a burst under load screams *concurrency*. This single query reframes the entire investigation, so do it second — before you've formed a theory the data would have contradicted.

3. **Ask what the schema was *supposed* to prevent.** Read the constraints on the affected table (via the tools in [tools.md](./tools.md)). If the invariant that broke *should* have been a foreign key or a `CHECK` and isn't, you've likely found the root cause already: the integrity was delegated to app code that failed. If the constraint *does* exist, the bug predates it or came in through a path that bypassed it (a migration, a manual fix).

4. **Only now enumerate the write paths.** Having narrowed by shape and time, list every code path that writes the affected fact — application services, the migration scripts, admin tools, triggers, the manual `UPDATE` someone ran. The corruption entered through one of them, and steps 1-3 have usually already told you which category. Reading *all* the write code first, before narrowing, is the beginner move that burns an afternoon.

The logic of the order: shape tells you *what kind* of bug, time tells you *when it entered*, the schema tells you *whether it was preventable*, and only with those three constraints is the code search small enough to be worth doing.

---

## Localizing the fault — cutting the search space in half

- **Bisect by time.** The blast-radius query gives you a corruption timestamp distribution. Line it up against the deploy log and the migration history. If every bad row postdates a specific deploy or migration, you've halved the problem to "what changed then." This is the single highest-value cut in data-model debugging, because so many of these bugs are change-induced.

- **Bisect by write path.** When the corruption spans time (an always-broken path), isolate *which* writer. Add a distinguishing marker to each path's writes (or read one already present — a `source`, an `updated_by`, a request id) and see which writer's rows carry the corruption. If only rows touched by the batch job are wrong, you've eliminated every interactive path in one query.

- **Bisect source-of-truth versus derived.** For a drift bug, recompute the derived value from its sources and compare. If the recomputed value is *correct*, the source is fine and only the copy drifted — a sync bug, and now you only inspect the sync path. If the recomputed value is *also wrong*, the corruption is upstream in the source itself, and the copy is an innocent mirror. This one comparison cleaves the entire denormalization apart.

- **Bisect by reproducing the interleaving.** For a suspected concurrency bug, stop reading code and open two sessions (see [tools.md](./tools.md)). If you can construct the anomaly by hand, you've localized it to a specific read-then-write race and can name the exact isolation gap. If you *cannot* reproduce it no matter how you interleave, it probably isn't a race — redirect to a write path or migration instead of chasing a phantom.

- **Bisect the query, not the data.** Sometimes the data is fine and the *read* is wrong — a forgotten soft-delete filter, a join that fans out and double-counts, a temporal query pinned to the wrong axis. Before you accept "the data is corrupt," run the read's underlying query by hand against a row you *know* is correct and confirm it returns what you expect. Half of "corruption" reports are honest data read through a lying query.

---

## The hard bugs

**The phantom drift (source-of-truth confusion).** A denormalized count is wrong, so you "fix" it by overwriting it with a recomputed value — and it drifts again next week. The trap: you treated a *duplicated source of truth* as if it were a *recomputable cache*. If the copy became authoritative the instant it was written (Rung 4's sharpest distinction), some writes went *only* to the copy and were never in the source, so recomputing from the source *destroys* real data. A staff engineer corners this by first proving, with a reconciliation query, whether the source can fully reconstruct the copy. If it can't, the copy is a source of truth and the real fix is finding the writes that bypass the source — not a nightly recompute that quietly deletes them.

**The write-skew corruption.** Two rows that should satisfy a joint invariant (last-doctor-on-call can't both go off shift; account balance can't go negative across two concurrent withdrawals) end up violating it, in a combination no single request could create. It's rare, load-dependent, and vanishes when you add logging (a classic heisenbug — the logging serializes the timing that caused it). Corner it by reproducing the interleaving in two sessions at the suspected isolation level, then proving a fix: raise isolation to serializable *for that operation*, or — usually cheaper and sharper — express the invariant as a constraint or an explicit lock so the database enforces what the isolation level won't.

**The migration backfill race.** A backfill copied old rows into a new shape, but live writes were landing *during* the backfill, and rows written in that window either got the old value copied over their new one or were skipped entirely. The corrupted rows cluster precisely in the migration window and *only* touch rows that were also being written by users at the time — which is why low-traffic testing never caught it. A staff engineer corners this by never trusting a backfill that ran concurrently with writes without a *shadow-read verification* pass (Rung 9): re-read new against old, log mismatches, and reconcile the window explicitly rather than assuming the backfill was clean.

**The resurrected soft-deleted row.** A user "deleted" something, then tries to recreate it, and either the insert fails on a uniqueness constraint the dead row still occupies, or the old row silently reappears because a query forgot its `deleted_at` filter (Rung 6). It's maddening because it only reproduces for users who deleted-then-recreated — a narrow path QA rarely walks. Corner it by auditing every unique constraint and every read against the soft-delete flag: the bug is always either a uniqueness assumption that ignores tombstones or a query that forgot the dead exist. Both are findable by grepping the reads, not by staring at the data.

**The lost saga compensation.** A multi-service operation left money charged and no order created, because a downstream step failed and its compensating action either never fired or fired but wasn't idempotent and double-refunded (Rung 10). It's a nightmare because the evidence is scattered across services, each of which looks internally consistent. Corner it by reconstructing the saga timeline from each service's events or outbox — find the step that failed, then determine whether its compensation ran *and* whether at-least-once delivery caused a duplicate. The fix is almost always a missing idempotency key on a consumer, or a compensation that was never written for a failure mode nobody enumerated.

---

## False trails

- **The exception timestamp.** The error surfaced at read time; the corruption was committed hours or days earlier by a write that succeeded. Anchoring the investigation to when the exception fired sends you reading the wrong deploy. Trust the *corruption's* timestamp distribution, not the exception's.

- **"The database is corrupt."** Engines don't lose committed rows or violate constraints they're enforcing. When data looks impossible, the near-certain cause is a *missing* constraint, a bypassed write path, or a *reading* query that's wrong — not storage corruption. Reaching for `fsck`-level suspicion wastes hours; the model let the bad data in, the disk didn't.

- **Blaming the isolation level for a bug that's just a missing constraint.** Not every "two things happened at once" bug is write skew. Often the real problem is that there was never a uniqueness or check constraint, and *any* concurrency — or even no concurrency — would have produced it. Try to reproduce single-threaded first; if it reproduces without concurrency, isolation is a false trail.

- **The slow query that's actually the victim.** A query shows up slow and gets blamed, but it's slow because it's *blocked* behind a long transaction holding a lock (Rung 8's MVCC bloat, or a stuck migration). Optimizing that query does nothing; the culprit is the transaction in front of it. Check the lock view before you rewrite the SQL.

- **The "obviously wrong" value that's a correct temporal read.** A price or status looks wrong, but the model is bitemporal (Rung 6) and the value is correct *as of the time axis the query pinned*. Before declaring corruption, confirm which time the read is asking about; the data may be faithfully answering a different question than you assumed.

- **The duplicate that's really at-least-once delivery working as designed.** A consumer processed an event twice and you hunt for a bug in the producer — but at-least-once delivery *guarantees* duplicates (Rung 10). The producer is fine; the missing thing is idempotency on the consumer. Chasing the "double publish" is chasing a feature.

---

## When to stop debugging

There is a moment — and staff engineers recognize it faster than most — where continuing to root-cause is the wrong call because the data is *actively getting worse* while you investigate. Ongoing corruption compounds: every minute a broken write path runs, the set of bad rows you'll eventually have to repair grows, and some of it may become unrecoverable. When the bleeding is active, you stop root-causing and stabilize.

Stabilize-first is the right call when: the corruption is still spreading with each new write; the blast radius is customer-facing (wrong balances, wrong access, charged-but-not-delivered); or the bad data risks becoming *unrecoverable* if it propagates further into downstream copies or events. In those cases you **mitigate before you understand**: disable the suspect write path or feature flag, pause the offending job or migration, or — if a recent deploy or migration lines up with the corruption window — roll it back. Stopping the writes freezes the blast radius so the repair is bounded.

But the staff move is stabilizing *without destroying the evidence you'll need to root-cause afterward*:

- **Snapshot before you repair.** Before running any corrective `UPDATE`, copy the affected rows — with their current wrong values and every timestamp and marker — into a side table or export. Once you overwrite the bad data, the only record of *how* it was wrong is gone, and with it your ability to prove the root cause and confirm the fix.

- **Prefer additive containment over destructive correction.** Quarantining bad rows (flag them, exclude them from reads) preserves them for analysis; a bulk `UPDATE` that "fixes" them erases the crime scene. Reach for the reversible mitigation first.

- **Freeze the window, then investigate at leisure.** Once writes are stopped and rows are snapshotted, the corruption is no longer a live incident — it's a bounded dataset you can reason about calmly. That is the entire point of mitigating first: it converts a spreading emergency into a static puzzle, and static puzzles get solved correctly.

- **Repair from the source of truth, verified.** When you do correct the data, do it the way Rung 9 taught you to migrate: recompute from an authoritative source, shadow-compare against the corrupt values, and reconcile mismatches deliberately — never a blind mass overwrite that might destroy the writes that only ever landed in the "wrong" copy.

The judgment that separates staff from senior here is emotional as much as technical: the urge to understand *why* before you touch anything is a good instinct on a static bug and a dangerous one on a spreading one. Learn to feel the difference between "this is a bounded, finished corruption I can study" and "this is bleeding right now," and let that — not your curiosity — decide whether you investigate or stabilize first.

---

## See also

- [tools.md](./tools.md) — the instruments that make every move above executable
- [concepts.md](./concepts.md) — the ten-rung ladder these failures map back to
- [../query-optimization/_index.md](../query-optimization/_index.md) — for the plan-reading and slow-query side of "the model isn't serving its queries"
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — deeper on the migration-window bugs and expand-contract safety
- [../distributed-systems/_index.md](../distributed-systems/_index.md) — for the saga, idempotency, and cross-service consistency failures of Rung 10
