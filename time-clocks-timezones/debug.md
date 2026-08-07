# Time, Clocks & Timezones: Debugging at Staff Level

> Time bugs don't crash — they quietly return the wrong answer, on some machines, some of the year. This is the playbook for cornering them: what to look at first, how to cut the search space, and when to stop root-causing and stabilize.

The defining trait of this domain, drilled through the whole ladder, is that **a wrong clock doesn't error — it lies politely.** There's no stack trace for "this timestamp is off by 200ms" or "this offset used last year's DST rules." The bug surfaces as a business-logic wrongness — a reminder at 8am instead of 9, a lost write, a session that never expires — three layers away from the clock that caused it. Debugging here is mostly the discipline of walking that gap backwards, from the human-visible symptom to the impersonation underneath: a physical instant wearing a civil label, a civil label pretending to be an instant, or a wall-clock order masquerading as causal order.

## How this layer fails

The characteristic failure modes of *this* domain — not generic bugs:

- **The three-kinds-of-time impersonation.** Almost every bug here is one kind of time posing as another (the through-line of [Concepts](./concepts.md)). A physical instant gets stored with a civil label and later read in a different zone. A civil promise ("9am local") gets frozen as a UTC instant and drifts when the rulebook changes. A wall-clock order gets trusted as causal order and silently drops a concurrent write. Name which impersonation you're looking at and the bug usually collapses.
- **Off-by-one-hour (and off-by-whole-hours).** The signature of a DST or offset bug. Not a random error — a *quantized* one. An hour off screams DST gap/overlap or a session-zone mismatch; a clean multiple of an hour screams offset arithmetic; 30/45-minute oddities point at the handful of non-hour-offset zones. The magnitude of the error names the suspect.
- **The DST gap and overlap.** A local time that doesn't exist (spring-forward) or exists twice (fall-back). Code that assumes every wall-clock time occurs exactly once, and does so silently, guesses — and guesses differently across libraries. Surfaces as events firing twice, not at all, or an hour early, only on two nights a year.
- **The frozen-future-event bug.** A future civil event stored as a precomputed UTC instant (violating Rung 4's exception). Correct the day you wrote it, wrong the day a government edits the tzdb between then and the event. The nastiest property: it's *dormant* — the data was right when it landed and rots in place.
- **The wall-clock-as-stopwatch bug.** Subtracting two wall-clock reads for a duration (Rung 6). Passes every test; detonates on the next NTP step or VM resume with negative elapsed time — a timeout that fires instantly or never.
- **Silent cross-node skew.** Two machines' clocks drift apart with zero errors logged (Rung 6). Corrupts anything that compares timestamps across nodes: last-write-wins data loss, negative measured latencies, tokens that expire early or late.
- **Causal-order violations.** Wall-clock last-write-wins discarding concurrent writes (Rung 8). The write isn't corrupted — it's *gone*, and there's no error, because "keep the later timestamp" did exactly what it was told with untrustworthy timestamps.
- **The tzdb-mismatch bug.** Four copies of the tz database in one stack (OS, DB, JVM, runtime), each a different version, disagreeing about a zone's rules. Reproduces on one service and not another, for no reason visible in the code.
- **Leap-second discontinuities.** The 23:59:60 that many systems can't represent, or smeared time disagreeing with true UTC during the smear (Rung 7). Rare, correlated across the whole fleet at once, and historically capable of livelocking kernels.

## The triage sequence

The ordered first-fifteen-minutes moves. The order is not arbitrary — it goes from *cheapest and most-likely* to *deepest and rarest*, and each step either localizes the bug or rules out a whole family.

1. **Quantify the error first — is it a clean hour (or whole hours)?** Before any hypothesis, measure the wrongness. A one-hour error is a completely different investigation from a 200-millisecond one. Whole-hour → DST/offset/session-zone (a *civil* bug); sub-second-to-seconds and drifting → clock skew or an NTP step (a *physical* bug); "wrong write survived" with no time offset at all → causal-order (a *logical* bug). This single measurement routes you into the right third of the domain and saves you from debugging skew when you have a DST bug.

2. **Establish which clock and whose rulebook.** For a civil bug: what zone identifier and what tzdb version did the machine that computed this use? For a physical bug: was it a wall or monotonic read, and did the wall clock step in the window (`chronyc tracking`)? You're pinning down the *inputs* before questioning the logic, because in this domain the inputs lie more often than the code.

3. **Check the boundary, not the middle.** Time bugs concentrate at *conversions* — where an instant becomes a rendering, where a string is parsed, where a value crosses into the DB or onto the wire. Look at the column type (`timestamptz` vs naked `timestamp`), the serialization format at the API edge, and the `TZ` of the process. The interior arithmetic is usually fine; the impersonation happens at the door.

4. **Reproduce with the offending zone and instant pinned.** "It's wrong for a Cairo user in the fall" is not reproducible; `TZ=Africa/Cairo` plus the exact instant is. Freeze both. If it only reproduces on one host, you've found a tzdb-version or `TZ`-config difference, which *is* the bug.

5. **Only now, suspect the exotic.** Leap seconds, smearing, and genuine causal-concurrency are real but rare. Reaching for them before ruling out DST and skew is how you burn an afternoon. They come last because they're last in likelihood.

The order in one line: **measure the error, pin the inputs, inspect the boundary, reproduce with the zone frozen, and only then reach for the exotic.**

## Localizing the fault

How you cut the search space in half in *this* domain:

- **Bisect on the error's magnitude, not the call stack.** The size of the wrongness partitions the entire domain: whole hours ⇒ civil layer (Rungs 3–5), drifting sub-seconds ⇒ physical layer (Rungs 6–7), no-offset-but-wrong-winner ⇒ logical layer (Rung 8). One measurement eliminates two-thirds of the ladder.
- **Bisect across the tzdb copies.** When a time bug appears on service A but not service B running the same code, the code is exonerated — the difference is environmental. Diff the tzdb versions and `TZ` settings of the two hosts. `zdump -v <zone>` on each shows whether they even agree on the zone's transitions. The disagreement localizes the fault to a host, not a line.
- **Bisect on time direction — past vs future.** Is the wrong timestamp in the past or the future? Past-instant bugs are storage/rendering bugs (should've been UTC). Future-event bugs are the frozen-instant trap (should've been wall-time-plus-zone). The tense of the broken data tells you which Rung 4 rule was violated.
- **Bisect the clock read itself — instant or duration?** For any suspect timestamp, ask the clock-audit question: is it a point in time or a duration ingredient? A duration built from wall reads and an instant built from monotonic reads are the two mechanical bugs, and this binary classification isolates which you have.
- **Binary-search the boundary crossings.** Trace the value from birth to symptom and check its meaning at each crossing (read → parse → store → retrieve → render). The instant that's correct on one side of a conversion and wrong on the other localizes the bug to that conversion — usually a missing or wrong zone.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

**The dormant frozen-future-event.** You stored "2027-03-14 09:00 America/New_York" as a UTC instant computed under today's DST rules. A government moves the DST boundary; your instant is now an hour wrong, but nothing changed in your code and nothing errored — the bug was planted a year ago and detonates on the event date. *Cornering it:* you can't reproduce it forward, so you audit backward. Query for future events stored as bare instants (the schema shape *is* the vulnerability), and cross-reference against tzdb changes since they were written. `zdump -v` before/after a tzdb release gives you the exact set of affected instants. The fix is architectural (store wall-time + zone, expand at read time), but the *hunt* is a schema audit, not a log dive.

**The intermittent cross-node ordering bug.** Writes occasionally land in the wrong order, or a write vanishes, but only sometimes, and never in staging. This is skew-plus-last-write-wins, and it's a heisenbug because it depends on the *instantaneous* skew between two clocks at the moment of two closely-spaced writes — conditions you can't recreate on demand. *Cornering it:* stop trying to reproduce the race and instead measure the *precondition*. Pull live skew from both nodes (`chronyc tracking`, subtract offsets); if skew can exceed your write spacing, the bug is *proven possible* without reproducing it. Then the question isn't "why did this happen" but "why did we ever trust wall-clock order" — which escalates to Rung 8's logical clocks. You corner it by proving the class is possible, not by catching the instance.

**The -3-second timeout.** A timeout fires instantly, or waits far too long, rarely, on production only. It's a wall-clock deadline (Rung 6) meeting an NTP step or VM resume mid-flight. *Cornering it:* correlate the misfire timestamps against clock-adjustment events — NTP step logs, VM pause/migrate events, post-boot correction windows. The misfires cluster around the steps. The tell is that it's un-reproducible locally (your laptop's clock is stable) and clusters on freshly-booted or recently-migrated hosts. Fix is mechanical (monotonic deadline); the *diagnosis* is the correlation.

**The DST twice-a-year ghost.** A job double-fires or skips, only on the two DST-transition nights. *Cornering it:* the calendar itself is the clue — plot the failures against dates and they land exactly on spring-forward/fall-back. Then it's a nonexistent-time (gap) or ambiguous-time (overlap) that your scheduler resolved by silent guess. Reproduce by pinning the transition instant and the zone; watch the recurrence expansion produce zero or two occurrences where you expected one. The fix is an explicit disambiguation policy, but you find it by noticing the *dates*, not the code.

**The tzdb-version schism.** Behavior differs between two services, or between prod and a developer laptop, with byte-identical code. *Cornering it:* this is the fastest hard bug to corner once you *suspect* it — dump the tzdb version each runtime reports and compare. They'll differ. `zdump -v <zone>` on each confirms they disagree about a real transition. The trap is not suspecting it — you can lose hours re-reading correct code before checking the environment. The habit that corners it: when identical code gives different time answers, the tzdb is different until proven otherwise.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"NTP is running, so the clocks agree."** The single most expensive false belief here. NTP bounds *typical* error and *fails silently* — the daemon lives while the clock drifts seconds off because a source died or a VM resumed. A green "NTP: active" status is not evidence of a synced clock; only the *offset value* is. People exonerate the clock on liveness and go debug innocent application code for hours.
- **"The code is correct, so the bug is data."** In this domain the *inputs lie* — the zone, the tzdb, the wall clock. Correct code fed a stale rulebook produces wrong answers with a clean conscience. Suspect the inputs before the logic; it's the inverse of most debugging instincts and it's right here.
- **"It reproduces on my machine, so it's the code."** Or worse, *doesn't* reproduce, so "it's flaky." Time bugs are often environmental — your laptop's `TZ`, your laptop's tzdb version, your laptop's rock-steady clock differ from prod. Non-reproduction on your machine is often *evidence of* an environmental cause, not absence of a bug.
- **"The monotonic clock is more reliable, I'll use it for the timestamp."** The seductive wrong lesson from Rung 6. Monotonic isn't *better* — it's *different*, and a monotonic value in a log or a database is noise ("nanoseconds since some machine booted"). Chasing "reliability" leads people to persist monotonic reads, trading a rare bug for a guaranteed one.
- **"It's a leap-second bug."** The glamorous suspect. Leap seconds are real and famous, so they draw attention out of proportion to their frequency. Nine times in ten the "leap-second bug" is a mundane DST or skew bug; the exotic explanation is a trap precisely because it feels sophisticated. Rule out the boring causes first.
- **"The offset is right, so the time is right."** An offset (`-05:00`) is a snapshot; a zone is the rulebook. Code that stored an offset instead of a zone identifier looks correct until the DST boundary, then the frozen offset is an hour wrong. A present-tense-correct offset says nothing about future correctness.

## When to stop debugging

The staff judgment: **in this domain you often mitigate before you root-cause, because the clock bug is actively producing wrong answers while you investigate, and wrong answers here are silent — they don't stop, they accumulate.**

Stop root-causing and stabilize when:

- **Data is being silently corrupted or lost right now.** Skew-driven last-write-wins is *deleting writes* every minute you debug. Mitigate first: if you can, fail closed — reject the cross-node comparison, halt the affected writes, or pin ordering to a single sequencer — *then* find the root cause. A lost write you didn't prevent is gone; a paused feature is recoverable.
- **A clock is known-wrong on a live node.** Don't debug *why* the clock is off while the node keeps serving wrong timestamps. Pull it from rotation or resync it, stabilizing the symptom, then investigate the drift on a quarantined host. The clock being wrong is the emergency; why it's wrong is the follow-up.
- **You're in a two-nights-a-year DST window or a leap-second event.** These are time-boxed. Mitigate through the window (disable the affected scheduled jobs, pin the disambiguation, ride out the smear) and root-cause afterward with the pressure off. The window closes on its own; a rushed fix under pressure often adds a bug.
- **Rollback is available and the change is recent.** A time bug shipped in the last deploy is faster to roll back than to root-cause, and rollback stops the silent corruption immediately. Root-cause on the reverted branch.

**Preserving evidence while you stabilize** — critical here because time evidence is *perishable*: clock state, skew, and NTP status are *live* values that heal or drift the moment you resync. Before you mitigate, capture: `chronyc tracking` and `chronyc sources` output from every involved node *simultaneously* (the skew snapshot vanishes once you fix the clock), the tzdb version string of each runtime, the exact offending instants and zone identifiers, and the timeline of NTP steps / VM events around the symptom. A resynced clock is a destroyed crime scene — snapshot the offsets *first*, stabilize *second*, root-cause *third*.

## See also

- [Tools](./tools.md) — the instruments referenced throughout this playbook (tzdb/`zdump`, `chronyc`, the clock audit)
- [Concepts](./concepts.md) — the ten-rung ladder and the three-kinds-of-time frame behind every failure mode here
- [L06 — Wall Clocks, Monotonic Clocks and NTP](./lessons/L06-wall-monotonic-and-ntp.md) — the clock audit and the -3-second timeout in full
- [L08 — Happens-Before, Lamport and Vector Clocks](./lessons/L08-happens-before-lamport-vector-clocks.md) — the causal-order violations skew can't be debugged away
- Sibling guides: [Distributed Systems](../distributed-systems/_index.md) · [i18n & l10n](../i18n-l10n/_index.md) · [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md)
