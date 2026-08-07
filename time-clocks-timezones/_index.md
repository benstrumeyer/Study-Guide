# Time, Clocks & Timezones

> From "what is a timestamp" to designing distributed systems that survive lying clocks — a 10-rung ladder through epochs, tzdb, DST traps, NTP, Lamport clocks, and TrueTime.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What a Timestamp Is](./lessons/L01-what-a-timestamp-is.md) | A timestamp is a stored count of elapsed time — a plain number — and every date you've ever seen on a screen is a rendering of that number, not the number itself. |
| 2 | [Epochs, UTC and ISO 8601](./lessons/L02-epochs-utc-and-iso-8601.md) | The Unix epoch gives every instant one number, UTC gives that number one reference scale, and ISO 8601 / RFC 3339 give it one well-behaved costume — learn to convert between all three without losing the instant. |
| 3 | [Timezones and the tzdb](./lessons/L03-timezones-and-the-tzdb.md) | An offset tells you what the clock said at one moment; a timezone identifier tells you the whole rulebook — and the rulebook is written, and rewritten, by politicians. |
| 4 | [Storing Timestamps Correctly](./lessons/L04-storing-timestamps-correctly.md) | Past events are physical instants — store them as UTC. Future civil events are promises made in local time — store the wall time plus the zone ID, because the rulebook can change before the event arrives. |
| 5 | [Date Math and DST Traps](./lessons/L05-date-math-and-dst-traps.md) | Adding time to a timestamp is two completely different operations wearing the same `+` sign — one moves along a number line, the other walks a political terrain map — and every DST bug comes from using the wrong one. |
| 6 | [Wall Clocks, Monotonic Clocks and NTP](./lessons/L06-wall-monotonic-and-ntp.md) | Every machine carries two clocks — one that tells humans the time and can jump, and one that only measures elapsed time and never lies backwards — and most timing bugs come from asking the wrong one. |
| 7 | [Leap Seconds and Smearing](./lessons/L07-leap-seconds-and-smearing.md) | Earth's rotation and atomic clocks disagree; leap seconds are the patch that reconciles them, and that patch has crashed real kernels — smearing is the industry's workaround. |
| 8 | [Happens-Before, Lamport and Vector Clocks](./lessons/L08-happens-before-lamport-vector-clocks.md) | When physical clocks can't be trusted, order events by what could have caused what — count messages, not seconds. |
| 9 | [TrueTime and Commit-Wait](./lessons/L09-truetime-and-commit-wait.md) | Spanner's clock tells you an interval, not an instant — and buys global ordering by waiting out its own uncertainty. |
| 10 | [Designing with Unreliable Clocks](./lessons/L10-designing-with-unreliable-clocks.md) | Every clock lies politely; the architect's job is to decide, per feature, which lie the system survives, which it detects, and which it waits out. |
