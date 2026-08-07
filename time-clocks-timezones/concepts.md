# Time, Clocks & Timezones — The Route Up

> Ten rungs from "what is a timestamp" to auditing a distributed system for time bugs. Each rung assumes only the rungs below it. The through-line: there are three different things people call "time" — a physical clock reading, a civil (human/legal) label, and a causal order — and almost every time bug is one of them impersonating another.

Canon behind this guide: Lamport 1978, "Time, Clocks, and the Ordering of Events in a Distributed System"; Kleppmann, *Designing Data-Intensive Applications*, ch. 8 ("The Trouble with Distributed Systems"); the IANA tz database and its documentation; Google's Spanner paper (TrueTime) and public leap-smear writeups.

---

## Rung 1 — Reading the Clock
**Concepts:** what a timestamp is; an instant vs a human-readable rendering of it; local time vs "time elsewhere"; the idea that computers store a count and *display* a calendar date; first sight of the three kinds of time (physical instant, civil label, order of events).

**Handle:** *A timestamp is a number wearing a costume — the date you see is a rendering, not the thing stored.*

Lesson: [L01 — What a Timestamp Is](./lessons/L01-what-a-timestamp-is.md)

## Rung 2 — Epochs and UTC
**Concepts:** the Unix epoch; epoch seconds vs milliseconds (and spotting which by magnitude); UTC as the reference scale; GMT vs UTC vs TAI in one paragraph; ISO 8601 / RFC 3339 strings and what an offset suffix means; converting instant ↔ rendering.

**Handle:** *UTC is the meter stick of time — everything else is that number plus a costume and an offset.*

Lesson: [L02 — Epochs, UTC and ISO 8601](./lessons/L02-epochs-utc-and-iso-8601.md)

## Rung 3 — Civil Time and the tzdb
**Concepts:** civil time as a political artifact; UTC offset vs timezone identifier (`-05:00` vs `America/New_York`); the IANA tz database — zone rules, history, `Region/City` naming, why it updates several times a year; DST mechanics; the DST gap (spring-forward skips an hour) and overlap (fall-back repeats one — ambiguous local times).

**Handle:** *An offset is a snapshot; a timezone is a rulebook written by politicians — and politicians edit.*

Lesson: [L03 — Timezones and the tzdb](./lessons/L03-timezones-and-the-tzdb.md)

## Rung 4 — Storing Time Correctly
**Concepts:** the default rule — store instants as UTC; the crucial exception — *future* civil events store local time + zone ID because the rulebook can change under a precomputed UTC instant; the representation menu (instant, offset datetime, zoned datetime, local datetime, local date, duration) and which question each answers; database column-type pitfalls (`TIMESTAMP` with vs without time zone); serialization habits (RFC 3339, epoch millis) at API boundaries.

**Handle:** *Past events are physics — store UTC. Future events are promises to humans — store the zone and the wall time.*

Lesson: [L04 — Storing Timestamps Correctly](./lessons/L04-storing-timestamps-correctly.md)

## Rung 5 — Calendar Math and Recurrence
**Concepts:** duration arithmetic vs calendar arithmetic ("add 24 hours" ≠ "add 1 day" across DST); month-end pathologies (Jan 31 + 1 month); resolving ambiguous and nonexistent local times; recurring events and why "daily at 9am" must live as a zone-aware rule (RRULE-style) expanded at read time, not a frozen list of UTC instants; scheduling across zones; the "user moved timezones" problem.

**Handle:** *Never do calendar math on a number line — the calendar is a terrain map, and DST is where the cliffs are.*

Lesson: [L05 — Date Math and DST Traps](./lessons/L05-date-math-and-dst-traps.md)

## Rung 6 — Machine Clocks: Wall vs Monotonic, NTP
**Concepts:** the two clocks inside every box — wall (time-of-day, settable, can jump) vs monotonic (only moves forward, meaningless across machines); which clock for timeouts, elapsed time, log timestamps, cache TTLs; quartz drift and its order of magnitude; NTP — strata, slewing vs stepping, why wall clocks jump backwards; clock skew between machines and why "compare timestamps across nodes" is a loaded gun.

**Handle:** *The wall clock is for telling humans the time; the monotonic clock is for measuring it — mixing them up is how timeouts fire at -3 seconds.*

Lesson: [L06 — Wall Clocks, Monotonic Clocks and NTP](./lessons/L06-wall-monotonic-and-ntp.md)

## Rung 7 — Leap Seconds and Real-World Skew Failures
**Concepts:** why UTC needs leap seconds (Earth's rotation vs atomic time, UTC vs TAI); what happens at 23:59:60; famous leap-second and clock-skew outages and the shapes they take (kernel livelocks, spinning CPUs, ordering violations); leap smearing as the industry's answer and its own tradeoff (smeared time disagrees with true UTC while smearing); defensive posture — treating cross-machine timestamp order as untrustworthy by default.

**Handle:** *Leap seconds are reality issuing a patch to UTC — smearing is choosing to be slightly wrong smoothly instead of very wrong suddenly.*

Lesson: [L07 — Leap Seconds and Smearing](./lessons/L07-leap-seconds-and-smearing.md)

## Rung 8 — Logical Time: Happens-Before, Lamport and Vector Clocks
**Concepts:** Lamport 1978 — ordering without physical clocks; the happens-before relation and causality; partial vs total order; concurrent events as a real category, not an edge case; Lamport clock rules and their one-way guarantee (a happened-before b ⇒ L(a) < L(b), not the converse); vector clocks — detecting concurrency, comparing vectors; why wall-clock last-write-wins silently destroys concurrent writes; where these live in real systems (Dynamo-style stores, CRDT ancestry).

**Handle:** *Lamport's move: stop asking "when did it happen?" and ask "what could have caused what?" — order by messages, not by clocks.*

Lesson: [L08 — Happens-Before, Lamport and Vector Clocks](./lessons/L08-happens-before-lamport-vector-clocks.md)

## Rung 9 — Bounded Uncertainty: TrueTime and Commit-Wait
**Concepts:** Spanner's reframe — a clock that returns an interval [earliest, latest] instead of a lying single value; GPS receivers + atomic clocks keeping the interval tight; commit-wait qualitatively — wait out your own uncertainty before exposing a commit, buying external consistency; the tradeoff triangle: hardware cost vs wait latency vs ordering strength; contrast with logical clocks and with hybrid approaches (HLC, in passing); why you probably can't have this without Google's hardware, and what to do instead.

**Handle:** *TrueTime is the only honest clock — it admits how wrong it might be, and Spanner simply waits out the doubt.*

Lesson: [L09 — TrueTime and Commit-Wait](./lessons/L09-truetime-and-commit-wait.md)

## Rung 10 — Architect Judgment: Designing with Unreliable Clocks
**Concepts:** the DDIA ch. 8 synthesis — clocks, process pauses (GC, VM migration) and network delay as one family of lies; leases and fencing tokens; timeout design; auditing a system for time bugs (cross-node comparisons, TTL/retention logic, scheduled events, cert expiry, idempotency windows); choosing an ordering mechanism per feature — LWW, Lamport, vector clocks, single sequencer, bounded-uncertainty — and naming the accepted failure mode; operations: NTP monitoring, tzdb update cadence, leap-second policy, "what happens when a clock is wrong" runbooks.

**Handle:** *Design as if every clock is lying politely — decide in advance which lie your system survives and which one it detects.*

Lesson: [L10 — Designing with Unreliable Clocks](./lessons/L10-designing-with-unreliable-clocks.md)

---

**Also in this guide:** [Rate yourself](./rubric.md) · [Dictionary](./dictionary.md)
