# Time, Clocks & Timezones — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where *every* descriptor is true without looking anything up. Be honest — time bugs punish optimism.

## Level 1 — Reading the Clock
- You know a computer timestamp is a number counted from some fixed starting point, even if you couldn't say which one.
- You can tell local time apart from "the time in another city" and know they differ by whole-ish hours.
- You have never had to think about *why* a stored time displayed wrong.

## Level 2 — Epochs and UTC
- You can say what the Unix epoch is (1970-01-01 00:00:00 UTC) and whether a given epoch value is seconds or milliseconds by eyeballing its size.
- You can explain what UTC is and why it's the reference everyone converts to and from.
- You can read an ISO 8601 / RFC 3339 string like `2026-07-13T18:30:00-04:00` and say what instant it names and what the `-04:00` part means.

## Level 3 — Civil Time and the tzdb
- You can explain the difference between a UTC offset (`-05:00`) and a timezone (`America/New_York`) and why the second is not just a fancier spelling of the first.
- You know what the IANA tz database is, roughly what's in it, and why it gets updated multiple times a year.
- You can explain what DST does to a zone's offset and name the two weird wall-clock moments it creates (a skipped hour and a repeated hour).

## Level 4 — Storing Time Correctly
- You can state the default rule (store instants in UTC) *and* the exception (future civil events need the zone ID and local time, not a precomputed UTC instant) and explain why the exception exists.
- You can pick the right representation for: a log line, a "meeting next March at 9am in Berlin", a birthday, and a duration — four different answers.
- You know why `TIMESTAMP WITHOUT TIME ZONE` columns holding local times have burned people, in your database of choice.

## Level 5 — Calendar Math and Recurrence
- You can name at least three date-math traps off the top of your head (e.g. adding "1 day" across a DST gap, "1 month" from Jan 31, ambiguous local times during fall-back).
- You can explain why a "daily at 9am" recurring event must be expanded from a zone-aware rule at query time, not stored as a list of UTC instants at creation time.
- You reach for your platform's timezone-aware datetime library by default and can say what raw arithmetic on epoch seconds does and doesn't safely compute.

## Level 6 — Machine Clocks: Wall vs Monotonic, NTP
- You can explain the wall clock / monotonic clock split and correctly choose which one to use for a timeout, an elapsed-time measurement, and a log timestamp.
- You can describe what NTP does, the difference between slewing and stepping, and why a wall clock can jump backwards.
- You can define clock drift vs clock skew and give a realistic order of magnitude for drift on ordinary quartz hardware.

## Level 7 — Leap Seconds and Real-World Skew Failures
- You can explain what a leap second is, why it exists (UTC vs Earth's rotation), and what leap smearing does instead.
- You can tell at least one true story of a leap-second or clock-skew production incident and say what defensive choice would have prevented it.
- You treat "the timestamps say B happened after A, so B happened after A" as a claim requiring justification across machines, not a fact.

## Level 8 — Logical Time: Happens-Before, Lamport, Vector Clocks
- You can define the happens-before relation and explain why it's a partial order, with concurrent events as first-class citizens.
- You can run the Lamport clock update rules by hand on a small message diagram, and state precisely what Lamport timestamps guarantee and what they don't (the converse).
- You can do the same for vector clocks, explain how they *detect* concurrency where Lamport clocks can't, and connect this to why last-write-wins by wall clock silently drops data.

## Level 9 — Bounded Uncertainty: TrueTime and Commit-Wait
- You can explain, qualitatively, how Spanner's TrueTime exposes an uncertainty interval instead of a single instant, and how commit-wait uses it to get external consistency.
- You can articulate the tradeoff: tighter clock uncertainty (GPS + atomic clocks) buys shorter waits, and why this approach is mostly out of reach without that hardware.
- You can compare "logical clocks" vs "bounded physical clocks" as ordering strategies and say which one a given system (Cassandra, Spanner, a CRDT-based app) actually leans on.

## Level 10 — Architect Judgment
- Given a system design, you can audit it for time bugs: leases and fencing tokens around clock jumps and process pauses, timeout choices, cross-node timestamp comparisons, retention/TTL logic, and scheduled-event storage.
- You can choose, and defend under pushback, the ordering mechanism for a new distributed feature — wall-clock LWW, Lamport, vector clocks, a single sequencer, or bounded-uncertainty time — including the failure mode you're accepting.
- You have an operational story for time: NTP monitoring, tzdb update cadence, leap-second policy, and what your system does when a clock is wrong — because you assume one eventually will be.
