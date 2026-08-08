# L09 — The Cutover: Dual Writes, Shadow Reads, and the Flip

## Intuition

You've expanded the schema (L05), backfilled the new column or table (L06), and picked
a tool to do it online without locking anything (L07). Everything *looks* done. The new
`addresses` table is fully populated. The new `orders.address_id` foreign key is set on
every row. You could just... start reading from the new table tomorrow.

Don't. This is the point in the migration where the most expensive outages happen,
because it's the point where you stop trusting a system you've operated for years and
start trusting one you finished backfilling nine minutes ago.

The fix is the same one banks use when they migrate you to a new account number: they
don't close the old account and open the new one in the same transaction. They run both
in parallel for a while, deposit and withdraw from both, watch the balances agree, and
only then tell you "use the new account now" — with the old one still open and reachable
in case something's wrong. That's the cutover: **dual writes** to keep both copies alive
and current, **shadow reads** to prove they agree without betting anything on it, and a
**flag-gated flip** so the actual moment of truth is a config change, not a deploy — and
a config change you can undo in seconds, not a deploy you have to redo.

## What's actually happening

A cutover has four phases, and the whole point of this lesson is that they are
*sequential and each one gates the next*. Skipping a phase is how "the backfill looked
clean" turns into "we served wrong shipping addresses for six hours."

```
Phase 1: DUAL WRITE       — every write goes to old AND new. Reads still come from old.
Phase 2: SHADOW READ      — reads are served from old, but also fetched from new and
                             diffed (result thrown away). You're scoring accuracy, not
                             using the answer yet.
Phase 3: FLAG-GATED FLIP  — reads switch to new, gated behind a feature flag you can
                             flip back instantly. Dual writes STAY ON as the safety net.
Phase 4: CONTRACT         — once the flip has held under real traffic for the agreed
                             soak window, stop writing the old path and let L05's
                             contract step remove it.
```

```mermaid
stateDiagram-v2
    [*] --> DualWrite
    DualWrite --> ShadowRead : writes converged, backfill gap closed
    ShadowRead --> FlagFlip : mismatch rate below threshold
    FlagFlip --> Contract : soak window held, zero reverts
    Contract --> [*] : old path removed
    FlagFlip --> DualWrite : instant revert, flag flipped back

    DualWrite : every write goes to old and new, reads still old
    ShadowRead : reads still old, new path fetched and diffed, result discarded
    FlagFlip : reads switch to new behind a flag, dual writes stay on
    Contract : stop writing old path, drop it per L05
```
*Each phase gates the next, and the flag flip can drop straight back to dual-write in seconds if something's wrong.*

The reason dual writes start *before* shadow reads is that you can't shadow-compare
something that isn't being kept current. The reason the flip stays gated behind a flag
*after* code deploys is that a deploy takes minutes to roll out and roll back; a flag
flip takes milliseconds. You want the actual risky moment — "now real users get answers
from the new path" — to be the cheapest, fastest thing to undo in the entire migration.

Two independent risks are being managed here, and conflating them is the most common
design mistake:

- **Correctness risk**: does the new path produce the same answer as the old path, for
  every row, including edge cases the backfill script didn't anticipate (nulls,
  duplicate keys, concurrent updates, soft-deleted rows)? Shadow reads exist to catch
  this *before* any user sees a wrong answer.
- **Operational risk**: does the new path hold up under production load, latency
  budgets, and failure modes (connection pool exhaustion, replica lag, cold caches)?
  The flag flip, soaked gradually, exists to catch this *before* it's irreversible.

Dual writes address neither of these directly — they're the mechanism that keeps the
two datasets converged long enough for the other two techniques to do their job.

## The workflow

### Step 1 — Wrap writes, don't scatter them

Every code path that writes the old shape must also write the new shape, in the same
logical transaction where possible. The single biggest way this phase fails is a write
path nobody remembered: an admin console, a batch job, a support tooling script that
hits the old table directly. Before writing a line of dual-write code, grep for every
writer of the table you're migrating off of.

```python
# orders/repository.py
def update_shipping_address(order_id, address_fields, db):
    with db.transaction() as txn:
        # OLD PATH — unchanged, still the source of truth
        txn.execute(
            """UPDATE orders
               SET shipping_line1=%s, shipping_city=%s, shipping_state=%s, shipping_zip=%s
               WHERE id=%s""",
            (*address_fields, order_id),
        )

        # NEW PATH — dual write, same transaction, same commit/abort
        address_id = upsert_address(txn, order_id, address_fields)
        txn.execute(
            "UPDATE orders SET address_id=%s WHERE id=%s",
            (address_id, order_id),
        )

        metrics.increment("dual_write.orders_address", tags={"result": "ok"})
```

Same transaction means a failure on the new-path write rolls back the old-path write
too — you never commit a state where old and new disagree because one write succeeded
and the other didn't. If the two tables genuinely can't share a transaction (different
databases, different services), you don't get this for free — see the pitfall on
cross-system dual writes below.

### Step 2 — Reconcile the backfill against the dual-write start point

The backfill (L06) ran against a snapshot; dual writes started at some later timestamp.
Rows written between "backfill query started" and "dual writes went live" may be
missing from the new table or stale. Re-run a narrow backfill pass bounded by
`updated_at >= dual_write_start_ts` to close that gap before moving on. This is a
five-minute step people skip and then can't explain why 40 rows disagree in step 3.

### Step 3 — Shadow read and diff, without using the result

Reads still come from the old path. But on some sampled or full percentage of requests,
also read from the new path, diff the two, and emit a metric — then discard the new
result and return the old one to the caller.

```python
def get_order_shipping_address(order_id, db):
    old_result = fetch_from_orders_columns(order_id, db)

    if shadow_read_enabled(order_id):  # sampled, e.g. 100% for low-volume tables
        try:
            new_result = fetch_from_addresses_table(order_id, db)
            if not addresses_match(old_result, new_result):
                metrics.increment("shadow_read.mismatch", tags={"table": "orders_address"})
                log.warn("shadow mismatch", order_id=order_id, old=old_result, new=new_result)
            else:
                metrics.increment("shadow_read.match")
        except Exception:
            metrics.increment("shadow_read.error")  # new-path failure ≠ user-facing failure

    return old_result  # ALWAYS the old result during this phase
```

Two details matter more than the happy path:

- **Shadow-read errors must never become user-facing errors.** Wrap the new-path fetch
  so an exception there is a metric, not a 500. This is the entire reason to run a
  shadow phase — you're allowed to find out the new path throws on some input class
  without anyone noticing but you.
- **The diff has to be semantic, not textual.** `NULL` vs `""`, trailing whitespace,
  `"NY"` vs `"New York"` if a normalization step is part of the migration — decide up
  front what "matches" means, or you'll drown in false-positive noise and stop trusting
  the metric (see Pitfalls).

Run this phase long enough to cover your real traffic shape: weekday and weekend, peak
and trough, month-end batch jobs, whatever periodic pattern actually exercises the rare
code paths. A shadow phase that only runs during a quiet Tuesday afternoon hasn't tested
anything.

### Step 4 — Define go/no-go criteria before you look at the dashboard

Decide the mismatch-rate threshold and soak duration *before* the diff metric exists,
not after you've seen it and are tempted to rationalize a number. A common shape:

| Signal | Go | No-go |
|---|---|---|
| Shadow mismatch rate (7-day rolling) | < 0.01% of reads | any sustained rate above threshold |
| Mismatch cause | 100% triaged and understood | any unexplained mismatch class |
| New-path error rate | ≤ old-path baseline error rate | new errors not present on old path |
| New-path p99 latency | within old path's p99 + agreed margin | regressions beyond margin |
| Backfill/dual-write gap | zero rows written before dual-write went live and never backfilled | any known gap |

### Step 5 — Flip behind a flag, gradually, with dual writes still on

The flip changes which result gets returned to the caller — nothing about the write
path changes yet.

```python
def get_order_shipping_address(order_id, db):
    if feature_flag("read_address_from_new_table", order_id=order_id):
        return fetch_from_addresses_table(order_id, db)
    return fetch_from_orders_columns(order_id, db)
```

Ramp the flag the same way you'd ramp any risky rollout: internal traffic first, then
1%, 10%, 50%, 100% of production reads, holding at each step long enough to see it under
real load (hours, not seconds — a bad p99 doesn't show up in the first thirty requests).
Dual writes keep running through all of this, so the old path stays correct and
instantly available the whole time the flag is ramping.

### Step 6 — Soak, then contract

Once the flag has been at 100% for the agreed soak window (a week is a common default —
long enough to see a weekly batch job or billing run touch every row) with no rollback,
you're done with the risky part. Cut over the write path to new-table-only, stop the
dual write, and hand off to L05's contract phase to drop the old columns.

## Produce the artifact

A cutover plan is a short, decision-focused doc — not a design doc. It exists so that at
2 a.m. during the flip, nobody has to improvise the revert procedure. Fill in every
bracket before dual writes go live; an artifact filled in retroactively didn't do its
job.

```markdown
# Cutover Plan: orders.shipping_address_* → addresses table

## Scope
Migrating `orders` shipping address columns (shipping_line1/2, shipping_city,
shipping_state, shipping_zip) to a normalized `addresses` table, referenced via
`orders.address_id`. Expand phase and backfill are complete as of 2026-06-24.

## Dual-write window
- Start: 2026-06-25 09:00 UTC (deploy of dual-write wrapper, orders-service v2.14.0)
- Minimum duration before flip eligibility: 5 business days
- Writers audited and confirmed dual-writing: orders-service API, orders-service
  batch reconciliation job, support-tools admin console.
  [NOTE: legacy `bulk-import` CLI still writes orders_columns directly — blocked
  from running until it's updated; see ORDERS-4821]

## Shadow-read diff metric
- Metric: `shadow_read.mismatch` / (`shadow_read.mismatch` + `shadow_read.match`),
  7-day rolling window, emitted per read in prod (100% sampled — read volume is
  low enough not to need sampling).
- Match definition: all four address fields equal after trim+uppercase-state
  normalization. NULL-vs-empty-string treated as match (pre-existing data quirk,
  documented in ORDERS-4790).
- Dashboard: grafana.internal/d/orders-address-shadow
- Alert: PagerDuty warning if mismatch rate > 0.05% sustained 1hr; page if > 1%.

## Flag-flip criteria (all must hold for 5 consecutive business days before ramping past 10%)
- [ ] Shadow mismatch rate < 0.01%, zero unexplained mismatches
- [ ] New-path p99 read latency ≤ old-path p99 + 10ms
- [ ] New-path error rate ≤ old-path error rate
- [ ] Backfill/dual-write gap closed and re-verified (Step 2 of L09 workflow)

## Ramp schedule
1% (internal + canary) → 10% → 50% → 100%, minimum 4 hours per step, minimum
24 hours combined at 50%+ before reaching 100%. Owner approves each step manually
via flag console; no auto-ramp.

## Instant-revert switch
Flag: `read_address_from_new_table` (LaunchDarkly, orders-service).
Revert = set flag to 0% — takes effect within 30s (LD SDK poll interval), no deploy,
no data loss (old columns still being dual-written).
Revert owner: on-call orders-service engineer. Revert authority: any SEV2+ page
tied to the mismatch or latency alerts above — revert first, investigate after.

## Contract trigger
100% flip held 7 days, zero reverts, zero unexplained mismatches →
schedule L05 contract migration to drop shipping_line1/2/city/state/zip columns
and stop the dual write. Tracked in ORDERS-4830.
```

That last section — the contract trigger — is what turns this from a one-off
verification exercise into the closing move of the expand-contract arc from L05: the
cutover is the gate that decides *whether* contract is safe to schedule, not a
substitute for it.

## Pitfalls

**Silent write drift.** The dual write isn't atomic across systems (e.g., old table in
Postgres, new store is a separate service or database) and one side fails while the
other succeeds — with no alert. Over weeks, the two datasets quietly diverge on exactly
the rows that hit the failure path (often the interesting edge cases: unicode, extreme
values, concurrent updates). Fix: every dual-write failure on either side must alert,
not just log. If you can't get true transactional atomicity, use an idempotent
outbox/retry so a failed second write gets replayed rather than silently dropped.

**The forgotten writer.** Someone finds a fourth code path — an ETL job, a
one-off script a data analyst runs quarterly, a webhook handler — that writes the old
table and was never updated to dual-write. It doesn't show up until the shadow-read
metric mysteriously has a small persistent mismatch rate nobody can explain, months
after the "clean" backfill. Fix: before dual writes go live, grep for every `UPDATE`/
`INSERT`/`DELETE` against the table across every repo and service, not just the
primary application code path.

**Comparing apples read at different times.** If the old-path and new-path reads in a
shadow comparison aren't at the same logical point in time (e.g., new-path read hits a
replica with lag, or the two reads aren't in the same transaction/snapshot), you'll see
"mismatches" that are just races, not bugs. This destroys trust in the diff metric fast
— people start ignoring it as "noisy." Fix: read both sides from the same isolation
level/snapshot where possible, or bucket and ignore mismatches on rows updated within
the last N seconds.

**A diff metric too coarse or too noisy to act on.** "Rows match: 94%" tells you
nothing about *why* 6% don't. Without breaking mismatches down by cause (null handling,
encoding, a specific enum value, a specific writer), the team can't tell "known
acceptable data-quality quirk" from "the migration is actively broken," and the go/no-go
decision becomes a vibe check. Fix: log enough detail on every mismatch (which field,
old value, new value, order id) to bucket and root-cause them, and require the plan's
go/no-go criteria to reference explained-vs-unexplained mismatches specifically.

**Dual writes left on indefinitely.** Every dual write is doubled write latency and
doubled failure surface, permanently, until someone remembers to remove it. Teams flip
the read path and consider the migration "done," leaving the write path dual-writing
for a year. Fix: the contract trigger in the cutover plan is not optional — put a
tracked ticket and a calendar reminder on it the same day you flip the flag, not after.

**Flipping the flag with no tested revert.** The revert path ("set flag to 0%") looks
trivial on paper but has never actually been exercised. During a real incident, someone
discovers the flag doesn't propagate for 10 minutes because of an SDK caching bug, or
that reverting the read flag doesn't help because the *write* path already stopped
dual-writing. Fix: rehearse the revert — flip to new, then flip back — during the
low-stakes early ramp (1-10%), not for the first time during an incident at 100%.

**Cutting over before the backfill-to-dual-write gap is closed.** Rows written in the
window between "backfill snapshot taken" and "dual writes deployed" are silently missing
from the new table. The shadow phase might not even catch this if those specific rows
aren't read often — they surface later as "random" 404s or nulls on the new path after
the flip. Fix: Step 2 of the workflow above is not optional; treat it as part of the
dual-write deploy, not a follow-up task.

**Treating the flip as binary instead of ramped.** Going 0% → 100% in one config push
means a latent bug under real production concurrency (lock contention, connection pool
sizing, a slow query plan on the new table under load the shadow phase's *read-and-
discard* pattern never generated) hits every user simultaneously. Fix: ramp with real
soak time at each step — shadow reads prove correctness, but only production read
traffic at scale proves the new path's *operational* behavior, and that's what the ramp
is for.

## Terms used

- **Dual write** — writing the same logical change to both the old and new
  representations of the data, keeping them convergent while the new path is unproven.
- **Shadow read** — reading from the new path in parallel with the old path, comparing
  results, and discarding the new result rather than serving it — a way to test
  correctness with zero user-facing risk.
- **Diff metric** — the measured agreement rate between old-path and new-path results
  during shadow reads; the primary signal used to decide whether the new path is trustworthy.
- **Feature flag (flip gate)** — a runtime-toggleable switch controlling which path
  serves reads, decoupled from deployment so it can be changed in seconds.
- **Ramp / staged rollout** — increasing the percentage of traffic on the new path
  gradually (1% → 10% → 50% → 100%) rather than all at once, to bound the blast radius
  of an undiscovered problem.
- **Instant-revert switch** — the specific, pre-identified, pre-tested action (usually a
  flag flip) that undoes the cutover without a deploy or data loss.
- **Soak window** — the minimum duration a change must run at full traffic, under real
  variability (peak load, batch jobs, weekly cycles), before it's considered validated.
- **Write-fencing** — ensuring only one path is authoritative for a given write at a
  time, to prevent old and new writers from racing and clobbering each other.
- **Contract trigger** — the explicit condition (soak held, zero unexplained mismatches)
  that authorizes scheduling the destructive contract migration from L05.

## Going deeper

- Backfill mechanics that must finish (and the timestamp-boundary gap this lesson
  reconciles) — [[./L06-backfills-moving-data-safely.md]]
- The larger expand → migrate → contract arc this cutover sits inside, and what
  "contract" removes once the flip has soaked — [[./L05-the-expand-contract-pattern.md]]
- Online DDL/tooling choices that may run concurrently with a dual-write window —
  [[./L07-choosing-online-schema-change-mechanism.md]]
- Rehearsing the cutover itself in CI/staging before doing it in production —
  [[./L08-testing-migrations-like-production-code.md]]
- Turning this into a reusable, reviewed pattern other teams adopt rather than
  reinventing per-migration — [[./L10-governing-migrations-across-an-org.md]]
- Deploy/schema compatibility windows that make dual writes necessary in the first
  place — [[./L04-decoupling-deploy-from-migrate.md]]
- Feature-flag-gated rollout mechanics and staged traffic ramps generally —
  [[../release-management/_index.md]]
- Alerting design for a diff metric, paging thresholds, and on-call revert authority —
  [[../incident-response/_index.md]] and [[../sre-reliability-engineering/_index.md]]
- Applying this same dual-write/shadow-read/flip pattern to migrating between services
  or datastores, not just within one schema — [[../microservices/_index.md]] and
  [[../distributed-systems/_index.md]]
- Running the dual-write reconciliation and backfill-gap jobs as safe, retryable
  background work — [[../background-jobs/_index.md]]
