# Data Engineering & Warehousing: Debugging at Staff Level

> The staff-level playbook for a layer that fails in the dark — how pipelines break, the first-fifteen-minutes triage order and why that order, how to bisect a long source-to-report chain, the classic nightmare bugs, the false trails that waste hours, and when to stop root-causing and stabilize instead.

Debugging data engineering is unlike debugging application code in one decisive way: **there is usually no crash and no stack trace.** The pipeline runs green, exits zero, and produces a number that is plausibly wrong. The failure is discovered downstream — a client sees a completion count drop 12%, an analyst notices revenue doesn't tie out — hours or days after the cause. Your whole craft is compensating for that latency: making failures loud, and when they aren't, cutting the long silent chain into halves until the break reveals itself. This playbook is how a staff engineer does that without flailing.

---

## How this layer fails

The characteristic failure modes of data pipelines are specific, and recognizing which family you're in is half the battle:

- **Silent staleness.** The job didn't run, or ran on stale source data, and produced yesterday's numbers again. Everything is green. This is the single most common "data is wrong" incident and the easiest to rule out first.
- **Silent duplication.** An incremental append re-ingested rows the source updated, or a job ran twice, and a segment's counts are quietly doubled. Row counts go *up*, which most naive alarms don't watch for.
- **Silent dropping.** A watermark advanced past rows that hadn't committed yet, an extraction paged wrong, or late streaming events fell past a closed window — and rows simply vanish. Counts go *down* with no error.
- **Schema drift at the source.** An upstream API or Postgres table adds, renames, retypes, or nulls a column. Ingestion keeps working; the meaning of the data changes underneath you.
- **Semantic drift.** No row is wrong, but the *definition* changed — "active respondent" now counts differently, cents became dollars, a timezone flipped. Every test passes; every downstream number shifts.
- **Late-arriving and out-of-order data.** Event time and processing time diverge; a fact arrives after its dimension, or after its aggregation window closed. Real-time and batch numbers disagree.
- **Backfill and reprocessing corruption.** A replay overlaps existing partitions, or an incremental model's merge key is wrong, and reprocessing double-writes or leaves orphaned rows.
- **Cost/performance regression.** Not a correctness bug at all — a query starts scanning a whole table because a partition was dropped or a filter stopped pruning. The number is right; the bill or the latency is not.

The trap is treating all of these as "the SQL is wrong." Most are not. They are ingestion, timing, or definition problems wearing a SQL costume.

---

## The triage sequence — the first fifteen minutes

Do these **in this order**, because each step rules out the largest remaining chunk of the pipeline before you spend effort on the next. The order is the whole point: debugging a data chain top-down or symptom-first is how you burn an hour querying data that was never at fault.

1. **Did the job run — once, in order, on fresh input?** Open the orchestrator run history, not a SQL editor. Confirm the run happened, succeeded, ran *after* its upstream dependencies finished, and consumed data that actually advanced since last time. This one check disposes of silent staleness and silent double-runs — a huge fraction of all incidents — in under a minute. *Why first:* it is the cheapest check and eliminates the most common cause.

2. **Is the raw/source data itself already wrong?** Before you suspect any transform, reconcile the raw table against the source system for the affected window — row counts or a summed measure. If the warehouse and source already disagree at the raw layer, the bug is in ingestion and nothing in the transformation layer will explain it. *Why second:* transforms are downstream of raw; there's no point debugging a transform over corrupt input.

3. **Which assertion did or should have fired?** Look at the quality-test results for the run. A failed test points you almost exactly at the break. Just as telling: a family of failures with *no* test firing tells you which class of bug you're in (it's a new failure mode you never asserted against) and where to add the missing guard. *Why third:* the tests are a pre-built map of known failure boundaries.

4. **Walk the column upstream with lineage.** Only now, with run/ingestion/tests triaged, do you trace the specific wrong column from mart back through staging to raw, checking where the value stops being correct. *Why last:* it's the most labor-intensive step, and the first three usually make it unnecessary or tightly scoped.

If you catch yourself opening a query editor and eyeballing the mart before step 1, stop. That is symptom-chasing, and the symptom is the furthest point downstream from the cause.

---

## Localizing the fault — bisection in a pipeline

A pipeline is a linear chain — source → raw → staging → intermediate → mart → report — which makes it ideal for bisection. The discipline is to cut the chain in half rather than read it end to end.

- **Reconcile at the midpoint, not the ends.** Pick a layer in the middle (usually staging) and check whether the data is correct *there*. If staging is already wrong, the bug is upstream of it (ingestion or early transforms) and you've eliminated the entire back half of the pipeline. If staging is right, the bug is downstream and you've eliminated the front half. One check, half the search space gone. Repeat on the half that's still suspect.

- **Bisect in time as readily as in space.** "Was this ever right?" is as powerful as "where is it wrong?" Use the warehouse's point-in-time / time-travel query to find the last run where the number was correct, then look at what changed between that run and the first bad one — a deploy, a source schema change, a backfill. Narrowing *when* it broke often names the cause faster than tracing *where*.

- **Bisect the population.** When only some rows are wrong, find the discriminator: is it one panel, one country, one date partition, one source shard, records above a certain id? A wrong subset almost always maps to a specific upstream partition, a specific source system, or a specific code path (the incremental branch vs the full-refresh branch). The shape of the wrongness names its origin.

- **Isolate a single model.** In the transformation layer, build one suspect model plus only its upstream dependencies against current source, and read the *compiled* SQL, not the templated source. Jinja macros hide logic; the compiled query is what actually ran.

---

## The hard bugs

These are the nightmares — the ones that cost days. Each has a signature and a way a staff engineer corners it.

**1. The double-counting incremental append.** An incremental job appends "new" rows, but the source *updates* existing records (a respondent revises an answer, an order changes status), so the updated row arrives again and is appended rather than merged. Counts creep upward; no error, no failed schema test. *How you corner it:* look for a measure that should be stable but is drifting up over time, then group by the merge key and look for duplicates. The fix is an upsert/merge keyed on the source primary key, not an append — and the deeper fix is a reconciliation test against the source count so it can never drift silently again.

**2. The watermark that ate uncommitted rows.** An incremental extract takes `max(updated_at)` as its high-watermark, but rows with an *earlier* `updated_at` committed to the source *after* the extract ran (long transactions, clock skew between app servers). Next run starts above the watermark and those rows are skipped forever. This is a heisenbug: re-running the job later doesn't reproduce it because by then everything is committed. *How you corner it:* it shows as a slow, permanent under-count that only reconciliation catches, and only for records near run boundaries. The fix is a lookback window — re-scan a safety margin below the watermark each run and rely on idempotent merge to absorb the overlap — never a bare `>` on the max timestamp.

**3. The late event and the closed window.** In a streaming aggregate, an event arrives after the watermark declared its window complete, so it is dropped and the 5-minute count is quietly short. It is prod-only (load and network jitter cause the lateness that never appears in test) and non-deterministic. *How you corner it:* the tell is real-time aggregates that consistently run slightly *below* the batch reconciliation of the same window. Check the late-arrival/dropped-event metric on the stream processor before touching the aggregation logic — the arithmetic is fine; the lateness allowance is too tight.

**4. Silent schema drift at the source.** An upstream team renames a column, changes a type, or starts emitting nulls, and your ingestion — often schema-on-read — keeps flowing while the field's meaning rots. Downstream numbers shift with no failure anywhere. *How you corner it:* the null-rate or distribution test on the affected column is what catches it *if* you wrote one; without it, lineage-walk to the raw layer and eyeball the source's recent values. The durable fix is a schema/distribution test at the ingestion boundary and, ideally, a data contract with the upstream owner.

**5. The backfill that overlapped a partition.** A replay to fix two weeks of missing data re-runs date partitions that already had good data, and because the reprocessing wasn't idempotent it double-writes, or it half-writes and dies leaving a partition with old and new rows mixed. *How you corner it:* the damage is bounded to the backfilled date range — bisect the population by partition date and you'll see exactly the replayed window is wrong. The fix is partition-atomic replacement (delete-and-replace or insert-overwrite the whole partition), never a bare append into an existing partition, and this is why idempotency is a precondition for ever running a backfill.

---

## False trails

These symptoms reliably point people at the wrong cause. Recognizing them saves the most time:

- **A green DAG "proves" the data is fine.** It proves the tasks *executed*. A transform can run flawlessly and produce garbage. All-green means "no exceptions were thrown," never "the numbers are right."

- **All quality tests pass, so the data is trusted.** Tests only catch failures you asserted against. A brand-new failure mode — semantic drift, a unit change, a redefinition — passes every existing test cleanly. Green tests narrow the unknowns; they don't certify correctness.

- **The count changed, so the pipeline is broken.** Real-world data has legitimate variance — seasonality, a big client's survey launching, a holiday. Comparing to *yesterday* rather than the same weekday last week manufactures false alarms and, worse, trains people to mute the alert. Confirm the variance is anomalous against a seasonal baseline before you treat it as a bug.

- **The SQL must be wrong.** The transform is the most *visible* code, so it draws the eye — but most "wrong number" incidents originate in ingestion (staleness, drops, dupes) or timing (late events), upstream of any SQL. Suspecting the transform first inverts the actual base rates.

- **The real-time and batch numbers should match exactly.** They won't, and shouldn't, in the recent window — event-time vs processing-time skew and in-flight late events guarantee a gap that closes over time. A small, *shrinking* discrepancy near now is expected behavior, not a bug.

- **The slow/expensive query means the data grew.** Often the data is the same size and a query stopped pruning — a partition column changed, a filter got templated wrong, a clustering key was dropped. Read bytes-scanned before you blame volume.

---

## When to stop debugging

A staff engineer knows that root cause is a luxury when a client is currently looking at wrong numbers. The judgment call is **mitigate first, root-cause second** — and doing it without destroying the evidence you'll need.

**Stabilize before you diagnose when:** a client-facing report or dashboard is actively serving wrong data; a bad run is about to feed downstream consumers (the mart is about to be read by a scheduled BI refresh or an API); or a cost regression is burning money by the minute. In these cases the correct first move is to *stop the bleeding* — pause the pipeline so it stops promoting bad data, roll the affected table back to its last-known-good version via the warehouse's time-travel/restore, or revert the offending deploy — and only then investigate.

**How you preserve evidence while stabilizing:**
- **Snapshot the bad state before you overwrite it.** Copy the corrupted table (or note the exact time-travel timestamp) before restoring, so you can still diagnose the failure after the client sees good numbers again. Restoring without snapshotting destroys the crime scene.
- **Freeze, don't delete.** Pause the orchestrator rather than deleting jobs or data; capture the failing run's logs, the query history, and the input watermark. You want the exact inputs that produced the failure preserved.
- **Communicate the mitigation as a mitigation.** Tell stakeholders the number is restored to last-known-good and the root cause is still open — never let a rollback masquerade as a fix, or the same bug ships again next run.

**Keep root-causing (don't just mitigate) when:** the failure isn't client-visible yet and you have runway; the bug is a class you haven't seen (mitigating without understanding means it recurs); or a rollback would itself lose data. The line is client impact and blast radius: when those are high, stabilize and preserve; when they're low, spend the time to actually understand it, because the durable fix is always a new assertion or contract that makes this failure impossible to ship silently again.

---

## See also

- [Tools](./tools.md) — the instrument panel these debugging moves operate.
- [Concepts ladder](./concepts.md) — the ten rungs, from OLTP/OLAP to analytics-as-a-product, whose failures this playbook covers.
- [Query Optimization](../query-optimization/_index.md) — cornering the cost/performance regressions.
- [Message Queues](../message-queues/_index.md) — the streaming backbone behind late-event and consumer-lag bugs.
- [PostgreSQL](../postgresql/_index.md) — the operational source system where watermark and schema-drift bugs originate.
