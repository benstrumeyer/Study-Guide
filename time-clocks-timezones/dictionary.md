# Time, Clocks & Timezones — Dictionary

Every technical term the ladder leans on, defined plainly. Alphabetized.

---

**ambiguous local time** — A wall-clock time that occurs twice because the clock fell back (DST ending), e.g. 1:30am happens once in daylight time and again in standard time. Code must pick a disambiguation rule (earlier, later, or error) or it will silently guess.

**atomic clock** — A clock that counts oscillations of atoms (typically cesium) to keep time far more stably than any quartz crystal. Atomic clocks define TAI and, alongside GPS receivers, keep Spanner's TrueTime uncertainty interval tight.

**calendar arithmetic** — Date math done in human calendar units ("add 1 day", "add 1 month"), where the answer depends on the calendar and timezone rules, not a fixed number of seconds. Distinct from duration arithmetic; the two disagree across DST transitions and month boundaries.

**causality** — The relationship where one event could have influenced another, because information could have flowed from the first to the second. Distributed systems care about causal order because it is what wall clocks fail to capture reliably.

**civil time** — Time as humans and law define it: the local calendar date and wall-clock time in some jurisdiction, including its DST rules. A political artifact, not a physical quantity — governments change it.

**clock drift** — The gradual rate error of a physical clock: a quartz oscillator runs slightly fast or slow (typically on the order of tens of parts per million, i.e. seconds per day), so an unsynchronized clock wanders away from true time.

**clock skew** — The difference between two clocks' readings at the same real moment. Skew between machines means timestamps from different nodes cannot be naively compared to decide which event happened first.

**commit-wait** — Spanner's technique: after choosing a commit timestamp, the node waits until TrueTime guarantees that timestamp is in the past everywhere before making the commit visible. Waiting out its own clock uncertainty buys external consistency.

**concurrent events** — Two events where neither happens-before the other: no chain of messages connects them, so neither could have caused the other. Concurrency is a real third category alongside "before" and "after", and vector clocks exist to detect it.

**CRDT (conflict-free replicated data type)** — A data structure designed so replicas can accept concurrent updates independently and merge deterministically without a coordinator. Mentioned here because CRDT ancestry tracking descends from vector-clock ideas.

**DST (daylight saving time)** — The seasonal shift of civil time, usually by one hour, creating one skipped hour in spring (the gap) and one repeated hour in fall (the overlap). The single largest source of date-math bugs.

**DST gap** — The hour that does not exist on spring-forward night (e.g. 2:30am on the night clocks jump from 2:00 to 3:00). A scheduled local time in the gap is a nonexistent time and must be resolved by policy.

**DST overlap** — The hour that occurs twice on fall-back night, making local times in that window ambiguous without an offset or a disambiguation rule.

**duration** — A fixed span of physical time (e.g. 90 minutes, 3.5 seconds), independent of any calendar. The right type for timeouts, elapsed measurements, and TTLs.

**duration arithmetic** — Date math in fixed physical units: "add 24 hours" always moves exactly 86,400 seconds. It disagrees with "add 1 day" across a DST transition, where the civil day is 23 or 25 hours long.

**epoch** — The zero point a time counting scheme measures from. The Unix epoch is 1970-01-01T00:00:00 UTC.

**epoch time (Unix time)** — A timestamp represented as the count of seconds (or milliseconds) since the Unix epoch, not counting leap seconds. A 10-digit number today is seconds; 13 digits is milliseconds — magnitude tells you which.

**external consistency** — The guarantee that if transaction A commits before transaction B starts (in real time), B sees A's effects and gets a later timestamp. Spanner achieves it via TrueTime plus commit-wait; it is the strongest practical ordering guarantee for a distributed database.

**fencing token** — A monotonically increasing number issued with a lease or lock; downstream services reject requests carrying an older token than one already seen. Protects against a paused process acting on a lease that expired while it was frozen.

**GMT (Greenwich Mean Time)** — The historical solar-time standard at Greenwich, in casual use a synonym for UTC. Technically UTC replaced it; in engineering contexts say UTC.

**GPS clock** — A time source derived from GPS satellite signals, which carry atomic-clock time. Cheap way to give a datacenter a high-quality time reference; one of TrueTime's two hardware sources.

**happens-before** — Lamport's partial order on events: a happens-before b if they are in program order on one process, or a is the send of a message b receives, or by transitivity. It captures potential causality without using physical clocks.

**HLC (hybrid logical clock)** — A clock combining a physical timestamp with a logical counter, so timestamps stay close to wall time but still respect happens-before. A practical middle ground between Lamport clocks and TrueTime-class hardware.

**IANA tz database (tzdb)** — The canonical open database of every timezone's rules, past and present, maintained under IANA and updated several times a year as governments change laws. Zone identifiers look like `America/New_York`.

**instant** — A single point on the physical timeline, independent of any timezone or calendar rendering. The thing epoch time and UTC timestamps denote.

**ISO 8601** — The international standard for writing dates and times as strings, e.g. `2026-07-13T14:30:00-05:00`. Defines the format family; RFC 3339 is the strict internet profile of it.

**Lamport clock** — A logical clock: a per-process counter incremented on each event, and set to max(local, received)+1 when a message arrives. Guarantees a happens-before b ⇒ L(a) < L(b), but not the converse — equal-or-lower timestamps say nothing about causality.

**last-write-wins (LWW)** — Conflict resolution that keeps the write with the highest timestamp and discards the rest. Simple, but with wall-clock timestamps and skew it silently destroys concurrent writes — data loss disguised as tidiness.

**lease** — A lock with an expiry time, granted so a failed holder cannot block forever. Dangerous with unreliable clocks and process pauses unless paired with fencing tokens.

**leap second** — An extra (or theoretically removed) second inserted into UTC, announced by the IERS, to keep UTC within 0.9 s of Earth-rotation time. Written as 23:59:60, a time many systems cannot represent — hence a history of outages.

**leap smearing** — Spreading a leap second across many hours by running clocks slightly slow (or fast), so no 23:59:60 ever appears. Avoids the sudden discontinuity at the cost of disagreeing slightly with true UTC during the smear.

**local datetime** — A calendar date and wall-clock time with no timezone or offset attached (e.g. `2026-07-13 09:00`). Does not identify an instant; only meaningful once paired with a zone.

**monotonic clock** — A machine clock that only moves forward and is never adjusted backwards; its absolute value is meaningless and not comparable across machines. The correct clock for timeouts, elapsed time, and rate measurement.

**nonexistent local time** — A wall-clock time skipped by a forward clock change (the DST gap), so it never occurs on that day in that zone. Scheduling code must shift, reject, or otherwise resolve it explicitly.

**NTP (Network Time Protocol)** — The protocol machines use to synchronize wall clocks against reference servers, organized in strata. Corrects drift by slewing or stepping; typical sync quality is milliseconds to tens of milliseconds, worse under network asymmetry.

**offset (UTC offset)** — A fixed difference from UTC, like `-05:00`. A snapshot of one moment's rule — it is not a timezone, because the same zone uses different offsets across the year and across history.

**partial order** — An ordering where some pairs of elements are simply not comparable. Happens-before is a partial order: concurrent events have no order, and pretending otherwise is where bugs start.

**process pause** — Any stretch where a running process is frozen — GC stop-the-world, VM migration, CPU starvation, page faults. DDIA groups pauses with clock error and network delay as the three lies a node can be told; a paused process can act on stale time when it wakes.

**quartz oscillator** — The vibrating crystal that provides the tick in commodity computer clocks. Its frequency varies with temperature and manufacturing, which is why unsynchronized machines drift.

**RFC 3339** — The internet profile of ISO 8601: a strict, unambiguous timestamp string format (e.g. `2026-07-13T19:30:00Z`) recommended at API boundaries.

**RRULE (recurrence rule)** — The iCalendar syntax for describing recurring events ("every weekday at 9:00"). The key idea: store the rule plus a zone ID and expand occurrences at read time, rather than freezing a list of UTC instants that a tzdb change would invalidate.

**slewing** — NTP's gentle correction mode: temporarily speeding or slowing the clock rate so it converges on true time without discontinuities. Preferred over stepping because time never jumps.

**smeared time** — The clock readings served during a leap smear: internally consistent within the fleet, but off from true UTC by up to the fraction of the second still being absorbed.

**stepping** — NTP's abrupt correction mode: jumping the wall clock directly to the correct time when the error is too large to slew away. This is how wall clocks legally go backwards — and why elapsed-time math on wall clocks is unsafe.

**stratum** — An NTP server's distance from a reference clock: stratum 0 is the hardware reference (atomic/GPS), stratum 1 is a server attached to it, stratum 2 syncs from stratum 1, and so on, with quality degrading down the chain.

**TAI (International Atomic Time)** — The pure atomic timescale: no leap seconds, ever. UTC is TAI plus an accumulated offset of leap seconds (currently 37 s); TAI is what you would use if you never wanted time to hiccup.

**timestamp** — A recorded value denoting a point in time. Under the costume of any string rendering, it is a number counted from an epoch — the rendering is presentation, not the stored thing.

**TIMESTAMP WITH / WITHOUT TIME ZONE** — The two SQL timestamp column flavors. "With time zone" (e.g. Postgres `timestamptz`) stores an instant normalized to UTC; "without" stores a bare local datetime that identifies no instant. Choosing the wrong one is a classic silent-corruption bug.

**timezone (zone ID)** — A named rulebook, like `America/New_York`, mapping every instant in history to a local offset per the tzdb, including all DST and legal changes. Contrast with a bare offset, which is one page of the rulebook.

**total order** — An ordering in which every pair of elements is comparable. Systems that need one (e.g. a replicated log) must manufacture it — via a single sequencer, consensus, or timestamps they actually trust — because physical reality only hands you a partial order.

**TrueTime** — Spanner's clock API: instead of one (falsely precise) value, `now()` returns an interval [earliest, latest] guaranteed to contain the true time, kept to a few milliseconds wide by GPS and atomic clocks. Honesty about uncertainty is what makes commit-wait possible.

**TTL (time to live)** — A duration after which data expires (cache entries, sessions, DNS records). TTL logic that compares wall-clock timestamps across machines inherits every skew and step bug those clocks have.

**UTC (Coordinated Universal Time)** — The world's reference civil timescale: atomic seconds (from TAI) occasionally patched with leap seconds to track Earth's rotation. The default scale for storing past instants.

**vector clock** — A logical clock where each node keeps a counter per node in the system, merged element-wise on message receipt. Comparing two vectors tells you whether one event happened-before the other or they were concurrent — the concurrency detection Lamport clocks cannot do.

**wall clock (time-of-day clock)** — The machine clock that reports the current date and time. It is settable, NTP-adjusted, and can jump forwards or backwards — fine for telling humans the time, wrong for measuring intervals.

**Zulu time (Z suffix)** — The `Z` at the end of a timestamp string, meaning UTC (offset +00:00). From the aviation/military phonetic "Zulu" for zero.
