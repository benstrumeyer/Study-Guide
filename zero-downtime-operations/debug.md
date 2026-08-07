# Zero-Downtime Operations: Debugging at Staff Level

> The bugs here don't live in your code — they live in the seam between old and new, and they only exist while both are running. Debug the coexistence window, not the diff.

Ordinary debugging asks "what does this code do wrong?" Zero-downtime debugging asks a harder question: "which *pair* of versions, running at the same time, produces this?" The failures in this domain are relational — they emerge from the handshake between an old instance and a new one, an old schema and new code, a producer and a consumer on different releases. That's what makes them slippery: the bug often can't be reproduced on any single version in isolation, because on any single version there is no coexistence window and therefore no bug.

This is the staff-level playbook for that. If you haven't, skim [the concepts route](./concepts.md) and the [instrument panel](./tools.md) first — this page assumes you know what a mixed-version fleet and a shadow-read are.

---

## How this layer fails

The characteristic failure modes of live change, specific to this domain:

- **Mixed-version handshake failures.** New code writes a shape old code can't read, or old code writes a shape new code chokes on, *while both are live*. Symptom: intermittent errors whose rate tracks the [rolling deploy's](./lessons/L04-deploy-mechanics-rolling-blue-green-canary.md) progress and vanishes once the fleet is uniform — which is exactly why they get dismissed as "deploy noise."

- **Ordering violations.** Code that reads or writes the new shape ships *before* the [additive migration](./lessons/L05-schema-expand-safe-ddl.md) that creates it — or a [consumer](./lessons/L09-evolving-apis-and-events.md) requires a field the producer hasn't shipped yet. Symptom: "column does not exist" / "unknown field" errors clustered at the leading edge of a deploy.

- **Lock-induced stalls.** A [DDL](./dictionary.md) or [backfill](./lessons/L06-batched-backfills.md) grabs (or queues behind) a lock live traffic needs. Symptom: not errors but *latency* — a pile-up of queries waiting behind one blocked statement. The whole app slows while nothing is technically broken.

- **Silent dual-write drift.** The [dual-write](./lessons/L07-dual-write-dual-read.md) new-shape write fails under `log-and-continue`, or a race skips it, and the new shape quietly falls out of sync with the old. Symptom: *nothing* — until you cut over and the divergence becomes customer-visible weeks later.

- **Contract-phase amputation.** The old shape gets dropped while something still reads it — a forgotten admin tool, a batch job, a mobile client that never upgraded. Symptom: a sudden hard failure in a surface nobody was watching, right after a "cleanup" migration.

- **Replica staleness at the seam.** A read served from a [lagging replica](./dictionary.md) sees data older than a write that just landed on the primary, making the new path look wrong when it's actually just behind. Symptom: mismatches that correlate with replication lag and disappear when lag is low.

- **Backfill/live-traffic collision.** The backfill and the dual-write path both touch the same rows and race, or the backfill's own read misses rows created mid-run. Symptom: a residual set of rows that never quite converge.

---

## The triage sequence

The first fifteen minutes, in order, and *why* this order:

**First: is the fleet mixed or uniform right now?** Open the [rollout dashboard](./tools.md). This single question halves your search space before you look at anything else. If the symptom appears only while old and new instances coexist, you have a handshake or ordering bug and *pausing or completing the rollout is itself a diagnostic and a mitigation*. If the symptom is uniform (everything on new, still broken), coexistence isn't your problem — it's a plain regression and this whole playbook mostly doesn't apply. You ask this first because the answer changes which of the remaining tools even matters.

**Second: is it errors or is it latency?** These have almost disjoint cause sets in this domain. Errors point at shape/contract mismatches — the handshake. Latency with a healthy error rate points at *locks*: a DDL or backfill blocking live queries. You separate them second because they send you to different instruments (traces and logs for errors; the [lock/activity view](./tools.md) for latency) and you don't want to waste minutes reading query plans when the answer is a queued `ALTER`.

**Third: where in the change timeline are we?** Expand, backfill, dual-write, cutover, or contract? Each phase has its own signature failure (the taxonomy above maps to it), and knowing the phase tells you which reversal is available. Pre-cutover, a flag flip or migration-kill is a clean, reversible mitigation. Post-contract, you're in roll-forward-only territory and the debugging goal changes from "revert" to "patch forward fast." You check this third because it decides your *exit strategy* — whether you can stabilize by going back or must stabilize by going through.

Only after these three do you dig into specific records, query plans, or diff logs. The order is deliberately coarse-to-fine: each step eliminates whole categories so you're not reading individual log lines while blind to whether this is even a coexistence problem.

---

## Localizing the fault

Bisection strategies that actually cut the search space in this domain:

- **Bisect by version cohort.** Because the bug lives in the handshake, the fastest cut is: does it happen when the *reader* is old and writer new, or reader new and writer old? Hold a canary at a fixed split and direct a known request at each cohort. One direction usually reproduces and the other doesn't — that instantly tells you whether your [backward or forward compatibility](./dictionary.md) assumption is the broken one, which is half the bug.

- **Bisect by phase, using the flag.** If a [feature flag](./lessons/L08-flagged-cutover-and-rollback.md) gates the cutover, you have a clean bisection lever: flag off (old path) reproduces or not? Flag on (new path)? This isolates whether the fault is in the *switch* or in one of the *paths*, without a deploy.

- **Bisect the write paths.** [Dual-write drift](./lessons/L07-dual-write-dual-read.md) almost always traces to a write path someone forgot — an admin panel, a batch job, an event consumer. Enumerate every path that mutates the entity, then diff which paths' writes reconcile cleanly and which don't. The unreconciled set names your culprit.

- **Bisect old-shape vs new-shape correctness.** When a mismatch fires, the reflex is "the new path is wrong." Test the other hypothesis explicitly: reconstruct the old value and the new value from source and ask which one is actually correct. Surprisingly often the *old* system was subtly wrong all along and dual-write just made it visible — a different bug than the one you were chasing.

- **Bisect by lag.** If mismatches or stale reads correlate with a metric, overlay them on [replication lag](./dictionary.md). If they track lag, the data isn't wrong — your read is just landing on a behind replica, and the fix is read routing, not migration logic.

---

## The hard bugs

The classic nightmares of live change, and how a staff engineer corners each:

**The rollout-shaped heisenbug.** Errors appear during the deploy, then vanish when it completes — so by the time you're paged and looking, the fleet is uniform and the bug is "gone." People close the ticket as transient. It isn't; it's a [mixed-version](./dictionary.md) handshake failure that will fire again on *every* deploy and eventually on a rollback. Corner it by *reproducing the mix on purpose*: hold a canary at a stable split and keep it there while you drive traffic. A bug that only exists during coexistence must be debugged *inside* a coexistence window you hold open deliberately, not one that closes on its own in ninety seconds.

**The three-weeks-later data corruption.** [Dual-write](./lessons/L07-dual-write-dual-read.md) under `log-and-continue` silently dropped a fraction of new-shape writes; the [reconciliation](./dictionary.md) job wasn't running or wasn't catching this category; cutover happened; and three weeks later customers report wrong data with no obvious recent change to blame. This is the domain's signature horror because the cause is long gone from everyone's memory. Corner it *before* it happens by refusing to cut over on calendar time — the exit bar is a *measured* clean diff rate over a real window, not "we dual-wrote for two weeks." If it already happened, the reconciliation job's own logic is your repair tool: reconstruct new from old (old is source of truth) and let it converge.

**The queued-lock cascade.** A migration takes a lock it can't immediately get, so it *waits* — and every query needing that same lock now queues *behind* the waiting migration. The migration looks innocent (it's blocked, not running), but the app is melting. People stare at the migration wondering why it's slow and miss that the damage is the queue behind it. Corner it with a short `lock_timeout` on the migration session *set in advance*, so a lock it can't grab fails fast and releases instead of head-of-lining the queue. Mid-incident, the mitigation is brutal and correct: kill the migration session to drain the queue, then figure out why it needed that lock.

**The forgotten reader at contract time.** You drop the old column after "confirming" nothing reads it — but the confirmation missed a nightly batch job, a rarely-hit admin route, or a mobile app version still in the wild. The [point of no return](./dictionary.md) has passed; the old shape is gone. Corner it *pre-emptively* by proving zero old-path traffic from *observability*, not from code-reading: instrument reads of the old shape and require the counter to sit at zero for a real window before the destructive migration is even eligible to run. Grep can't see the mobile client you shipped last year; a request counter can.

**The clock/timing-window mismatch.** Shadow-read reports mismatches on fast-changing rows — and they're *real* at the instant of comparison but harmless, because the old read and shadow read happened microseconds apart across a row that was mid-update. Chasing these as data bugs burns days. Corner it by distinguishing *timing-window* mismatches (they resolve on recompare, cluster on hot rows, and self-heal) from *content* mismatches (they persist on recompare and indicate a real divergence). Recompare-on-mismatch is the cheap discriminator: if it agrees the second time, it was timing; if it still disagrees, it's real.

---

## False trails

Symptoms that reliably point people at the wrong cause:

- **"The new code is buggy" when it's a stale replica.** A new read path that "returns wrong data" is very often returning *old* data from a [lagging replica](./dictionary.md), not wrong data from bad logic. Check lag before you audit the query. Correlating the symptom with replication lag settles it in one glance.

- **"The migration is slow" when the migration is *blocked*.** A migration sitting at the head of a lock queue reads as "slow migration." The migration is fine; it's *waiting*. The real event is the queue of live queries piling up behind it. Read the [lock view](./tools.md), not the migration's own progress.

- **"Transient deploy noise" when it's a reproducible handshake bug.** Errors that vanish when the rollout finishes look like flukes. They're the most reproducible bug you have — they'll recur on the next deploy and, worse, on a rollback (where the version pair is reversed). Never close a rollout-shaped error as transient without reproducing the mix.

- **"Dual-write is keeping them in sync, so drift is impossible."** Dual-write *reduces* drift; it never eliminates it. Partial failures, retries that only retry one side, and forgotten write paths all leak. Silence from a dual-write with no reconciliation and no shadow-read isn't sync — it's the absence of measurement.

- **"The mismatch means the new shape is wrong."** Sometimes the *old* shape was wrong all along and you're about to enshrine the bug by copying it forward. Always test both directions of correctness before assuming which shape is the liar.

- **"It works in staging."** Staging has an empty table, no real traffic, and no replica lag. The lock that's metadata-only on 10k rows rewrites for minutes on 500M; the race that never fires at 1 rps fires constantly at 10k. Staging's silence about coexistence problems is structural, not reassuring.

---

## When to stop debugging

The staff judgment is knowing that in a live system, *root cause is a luxury and availability is the job*. You stop root-causing and start stabilizing when:

- **The symptom is customer-facing and you hold a reversible lever.** Pre-cutover, you have clean undo: flip the feature flag back to the old path, or kill the migration session to release its lock. Take it *immediately* — a [flag flip](./lessons/L08-flagged-cutover-and-rollback.md) is seconds and a deploy is minutes. Stabilize first, diagnose second. This is the whole reason the cutover was built as a reversible switch: so that under pressure you revert first and think later, not the other way around.

- **You're past the point of no return.** If the [contract phase](./dictionary.md) already dropped the old shape, rollback isn't available and continuing to hunt for a clean revert is wasted time. Switch modes deliberately: the goal is now the fastest *roll-forward* fix that restores service, not the elegant one. Ship the narrow patch, restore availability, do the real fix later.

- **The blast radius is growing faster than your understanding.** If the [blast radius](./dictionary.md) is widening while your hypotheses aren't converging, mitigate now — pause the rollout, cut the feature, throttle the backfill to zero — and buy yourself a stable system to debug against instead of a moving one.

**Preserve evidence while you stabilize** — this is what separates a mitigation from a cover-up:

- Before you flip the flag or kill the migration, *capture the state*: snapshot the lock view, grab a sample of the mismatched records, note the exact rollout split and timestamp, pull the relevant traces. Reverting erases the live evidence; grab it in the ten seconds before you do.
- Freeze the diff/mismatch logs so reconciliation or a later deploy doesn't overwrite the smoking gun.
- Write down the cohort split, the phase, and the flag state at the moment of mitigation — the version *pair* is the bug, and it's the first thing you'll lose once the fleet goes uniform again.

Mitigate first, but never mitigate blind. The rollback that restores service and destroys all evidence of *why* just guarantees you'll be back here on the next deploy.

## See also

- [Tools: the instrument panel](./tools.md) — the diff metrics, lock views, and flag console this playbook reaches for.
- [Concepts: the route up](./concepts.md) — the parallel-change spine every failure mode here bends around.
- [Flagged Cutover and Rollback (L08)](./lessons/L08-flagged-cutover-and-rollback.md) — the reversible-lever discipline the "when to stop" section leans on.
- [Incident Response](../incident-response/_index.md) — the general mitigate-first, preserve-evidence craft, of which this is the zero-downtime specialization.
- [Resilience & Failure Handling](../resilience-failure-handling/_index.md) — designing systems that tolerate the partial failures dual-write drift comes from.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — the SLOs, error budgets, and canary analysis that tell you when to abort.
