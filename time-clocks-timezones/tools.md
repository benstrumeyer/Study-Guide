# Time, Clocks & Timezones: Tools

> The staff engineer's instrument panel for time — the handful of things you inspect, query, and instrument to answer "what time did this machine think it was, by whose rulebook, and can I trust the order?"

This domain has almost no dedicated CLI. Its instruments are a strange mix: a database of political history (the tzdb), the diagnostic surface of a sync daemon (chrony/ntp), the correctness guarantees baked into your date-time library, the type system of your database's timestamp columns, and one analysis habit — the clock audit — that ties them together. This page is about reaching for the right one under pressure, and about the setup that means the instrument already exists when the incident starts. Nothing here invents flags; where exact syntax matters and I'm not certain of it, the capability is described in prose so you go check your own machine.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **IANA tzdb + `zdump` / `zic`** | "What are the actual DST/offset rules for this zone, on this machine, right now?" | Ambiguous/nonexistent local times, "the offset is wrong for future dates," tzdb-version disputes |
| **`chronyc` / `ntpq` / `timedatectl`** | "Is this machine's wall clock actually synced, and how far off is it?" | Any cross-machine ordering weirdness, expired-token mysteries, skew hunts |
| **Your date-time library (java.time, Temporal, chrono-tz, etc.)** | "Is this arithmetic instant-safe or civil-safe, and does it carry a zone?" | Writing or reviewing any conversion, storage, or calendar-math code |
| **DB timestamp column types (`timestamptz` vs `timestamp`) + `TZ` env** | "Is this column storing an instant or a naked wall-time, and whose session zone rendered it?" | Storage decisions, silent-corruption hunts, migrations |
| **`man clock_gettime` / language clock APIs** | "Which physical clock is this read — wall or monotonic — and can it jump?" | Timeout, latency, TTL bugs; the -3-second timeout |
| **The clock audit (grep + classify)** | "Where does this codebase touch time, and is each touch correct?" | Code review, pre-launch sweep, post-incident hardening |

## Core tools, deeply

### The IANA tzdb, and `zdump` / `zic`

**What it is.** The tz database is the canonical rulebook — every zone's offset and DST history, past and future-as-currently-legislated, keyed by `Region/City` identifiers like `America/New_York`. It ships as compiled binary files (the machine reads `/usr/share/zoneinfo` on Unix; other runtimes bundle their own copy). `zic` is the *compiler* that turns the human-readable rule source into those binaries; `zdump` is the *decompiler's-eye-view* — point it at a zone and it prints the actual transition instants that zone will experience.

**How a staff engineer actually uses it.** Not to "look up a timezone." You reach for `zdump` when a user in Cairo swears their 9am reminder fired at 8am, and you need to *prove* which rulebook the machine believes. `zdump -v America/New_York` (verbose) dumps the transition table — the exact UTC instants the offset flips and what it flips to — so you can see with your own eyes whether the spring-forward gap your code tripped over is where the tzdb says it is. The deeper move: **every runtime carries its own tzdb copy, and they drift out of sync.** Your Postgres, your JVM, your OS, and your Node process can each believe a different version of Egypt's DST rules. When a "timezone bug" appears only in one service, the first question is "which of these four tzdb copies is stale?" — and `zdump` on each host, plus the tzdb version string your language exposes, answers it.

**One power move.** After any tzdb release that touches a zone you serve (governments announce DST changes with weeks, sometimes days, of notice), diff the transition tables: `zdump -v <zone>` before and after the update. The diff *is* the blast radius — it tells you precisely which future timestamps your precomputed schedules got wrong, before a user does.

**Blind spot.** The tzdb tells you the *rules*; it cannot tell you your *data* is wrong. If you stored a future event as a frozen UTC instant (violating Rung 4), no amount of tzdb correctness saves you — the rulebook updated, but your baked-in instant didn't. `zdump` shows you the terrain; it can't see the stale map you drew last year.

### The clock-health panel: `chronyc`, `ntpq`, `timedatectl`

**What it is.** The diagnostic surface of whatever disciplines the wall clock. Modern Linux usually runs **chrony** (`chronyc tracking` shows the current estimated offset, drift, and how the last correction was applied; `chronyc sources` lists the upstream servers and which are trusted vs. rejected as falsetickers). Classic ntpd exposes similar data via `ntpq -p`. `timedatectl` gives the high-level view — the machine's timezone, whether NTP synchronization is *enabled*, and whether it's currently *synced*.

**How a staff engineer actually uses it.** The naive question is "is NTP running?" The real question is "**how wrong is this clock, right now, and is it about to be stepped?**" `chronyc tracking` answers the first directly — the reported offset is your live skew estimate against reference time. But the load-bearing insight from Rung 6 is that NTP *fails silently*: the daemon can be alive and the clock can still be seconds off because the config points at a dead server, or a VM resume outran the sync loop. So you don't check that the process is up — you check the *offset value* and the *source health*. A machine reporting a large offset that hasn't converged is a machine about to get **stepped**, and a step mid-timeout is the -3-second bug waiting to happen.

**One power move.** When two nodes disagree about event order, don't debug the application first. Pull `chronyc tracking` from *both* machines at the same moment and subtract the offsets — that number is your real inter-node skew, and if it exceeds the spacing between the two writes, you've found your last-write-wins data-loss bug at the infrastructure layer, not the code layer.

**Blind spot.** These tools report the clock's *estimated* error against its upstreams — they cannot report the error you'd care about most: the *asymmetric-network* component NTP structurally can't detect (Rung 6). A machine can confidently report a tiny offset while being systematically off because its path to the time server is congested in one direction. The panel shows you the clock's self-assessment, not ground truth.

### Your date-time library (java.time, Temporal, chrono-tz, and kin)

**What it is.** The correctness layer that encodes the whole ladder — instant vs. offset-datetime vs. zoned-datetime vs. local-datetime vs. local-date vs. duration — as distinct *types*, so the compiler enforces the distinctions this guide spends ten rungs teaching. Java's `java.time` (Instant, ZonedDateTime, LocalDateTime, Duration, Period) is the reference-quality example; JavaScript's Temporal proposal mirrors its shape; well-built libraries in every language converge on the same type menu.

**How a staff engineer actually uses it.** As a *bug-prevention* device, not a convenience. The tutorial usage is "parse this string." The staff usage is treating the type you hold as a claim about which questions are answerable: a `LocalDateTime` **cannot** be converted to an instant without supplying a zone — and that compile-time friction is the feature, because it forces the "which zone?" decision into the open exactly where Rung 5 says the DST cliffs live. The distinction between `Duration` (fixed physical span — Rung 5's number line) and `Period`/calendar arithmetic (civil terrain map) is the single most important tool this library gives you: "add 24 hours" and "add 1 day" are *different method calls*, and picking the wrong one is every DST arithmetic bug.

**One power move.** In code review, grep for anywhere the code holds a bare local-datetime and then does arithmetic or comparison on it. A local-datetime that survives more than a few lines without being anchored to a zone is a bug incubator — it's an instant-shaped hole someone will fill by guessing. Make the type carry the zone at the boundary, or make it a `LocalDate` that honestly admits it names no instant.

**Blind spot.** The library is only as current as its bundled tzdb, and it will happily do *perfectly typed* arithmetic on *stale rules*. It also cannot tell you your *storage* choice was wrong — it enforces correctness in memory, but if you serialize a future zoned event down to a UTC instant at the DB boundary, the types were right and the design was still wrong.

### Database timestamp types + the `TZ` environment variable

**What it is.** The two SQL column flavors — `TIMESTAMP WITH TIME ZONE` (Postgres `timestamptz`, which normalizes the written value to a UTC instant) and `TIMESTAMP WITHOUT TIME ZONE` (a bare wall-clock label that identifies *no* instant) — plus the ambient `TZ` environment variable and the DB session timezone that together decide how naked values get interpreted and rendered.

**How a staff engineer actually uses it.** The column type is a *contract about meaning*, and the staff move is knowing that `timestamptz` does **not** store a timezone — it stores an instant and discards the input zone after converting to UTC. The classic silent-corruption bug (Rung 4) is a `timestamp` (no zone) column that different services write from different session timezones: the same wall-clock label lands meaning two different instants, and nothing errors. The `TZ` variable is the hidden input — a cron job, a container, and a developer's laptop can each render or parse the *same* value differently because their process-level `TZ` differs. Staff engineers pin `TZ=UTC` on servers precisely to remove this variable from the equation, so that a naked timestamp anywhere in the fleet means the same thing.

**One power move.** When auditing a schema for time bugs, don't read the column *names* — read the column *types*. A `created_at` that's `timestamp without time zone` is a landmine regardless of how sensible its name is; a future-event column that's `timestamptz` may have already frozen a wall-time into a UTC instant that a tzdb change will invalidate (Rung 4's exception). The type tells you which failure mode the column is exposed to.

**Blind spot.** The database faithfully stores whatever instant you computed — it cannot tell you that instant was the wrong *kind* of thing. Storing a future civil appointment as `timestamptz` is type-correct and design-wrong, and the DB will never complain.

### `man clock_gettime` and the language clock APIs

**What it is.** The actual menu of physical clocks the kernel exposes — `CLOCK_REALTIME` (wall, settable, jumps), `CLOCK_MONOTONIC` (forward-only, machine-private), `CLOCK_BOOTTIME` (monotonic including suspend), and friends — surfaced through your language as `time.time()` vs `time.monotonic()`, `Date.now()` vs `performance.now()`, `System.currentTimeMillis()` vs `System.nanoTime()`.

**How a staff engineer actually uses it.** As the ground truth behind Rung 6's decision rule. When a timeout misbehaves, you go straight to *which clock read produced the deadline* — because a deadline built on the wall clock is a bug that passes every test and fails on the next NTP step. The `CLOCK_MONOTONIC` vs `CLOCK_BOOTTIME` distinction is the one that bites on devices that sleep: a "30-second timeout" measured on a suspend-pausing clock can take a weekend to fire on a laptop that closed its lid. Reading `man clock_gettime` on the actual target platform (not from memory) is how you confirm which behavior you got.

**One power move.** Never subtract two wall-clock reads to get a duration, and make that a lint rule, not a habit. The mechanical tell — `Date.now() - something` or `now - start` where both are wall reads — is greppable, and catching it in CI is cheaper than catching it in a 3am page when NTP steps a busy fleet member.

**Blind spot.** The clock APIs are per-machine. They are completely silent on cross-machine ordering — a perfectly correct monotonic measurement on node A says *nothing* about node B, and no local clock call can. That question escapes this tool entirely and lands on logical clocks (Rung 8) or bounded uncertainty (Rung 9).

### The clock audit (the analysis technique)

**What it is.** Not a program — a repeatable sweep, borrowed straight from Rung 6's workflow. Grep every clock read in the codebase, classify each as *instant* (leaves the machine, faces a human, gets stored) or *duration ingredient* (subtracted from another read on the same machine), and match each to its correct clock and rendering.

**How a staff engineer actually uses it.** As the one instrument that turns this whole domain from vibes into a checklist. The grep targets are known: wall reads (`Date.now(`, `time.time()`, `System.currentTimeMillis()`, `NOW()`, `time.Now()`, `datetime.now(`) and monotonic reads (`time.monotonic()`, `performance.now()`, `System.nanoTime()`, `process.hrtime`). Every hit gets one question asked of it. The output is a table with a verdict per read — and the discipline is that every "wrong" gets either a fix or a *written* acceptance ("approximate is fine, it only feeds a dashboard").

**One power move.** Run the audit *before* the incident and keep the table checked into the repo. When a time bug lands, you're not spelunking cold — you have a map of every clock touch and its rationale, and the bug is almost always a read whose classification was wrong or a cross-machine comparison someone waved through.

**Blind spot.** The audit finds clock *reads*; it's weaker on clock *assumptions* buried in libraries and SQL. A framework's hand-rolled deadline logic, or two app servers each calling `NOW()` on their own clock, won't jump out of a grep for your code's clock calls — you have to know to look at the library and the query layer too.

## Choosing under pressure

**"A user's scheduled event fired at the wrong local time."** → tzdb first. `zdump -v <zone>` on the host that computed the firing, and check the tzdb version string of the runtime that did the math against the others in the stack. You're testing whether a stale or mismatched rulebook, or a frozen-UTC future event (Rung 4), is the cause — before you touch application code.

**"Two nodes disagree about which write happened first."** → the clock-health panel first, not the application. `chronyc tracking` on both nodes; subtract the offsets. If real skew exceeds write spacing, the bug is skew-plus-last-write-wins (Rung 6/8), and no application fix helps until you either shrink skew or stop trusting wall-clock order.

**"A timeout fires instantly, or never."** → the clock APIs first. Find the read that built the deadline and ask if it's wall or monotonic. A wall-clock deadline is the answer nine times in ten; confirm an NTP step or VM resume happened in the window (`chronyc tracking` history, VM event logs) to close it.

**"Timestamps in the DB look an hour off, or off by whole-hour jumps."** → column types and `TZ` first. Is the column `timestamptz` or naked `timestamp`? What `TZ` did the writing process run under? Whole-hour offsets scream DST or session-zone mismatch; the type plus the env var localize it before you read a single row of data.

## Setup that pays rent

The staff move is that **the incident is not the time to add the instrument.** Configure these before you need them:

- **Pin `TZ=UTC` on every server and container**, and log in UTC with an explicit offset (RFC 3339, `Z` suffix). This deletes an entire class of "whose session zone?" ambiguity from your logs and your naked-timestamp reads, for free, forever.
- **Monitor NTP offset as a first-class metric, and alert on two things: the offset crossing a threshold *and* the sync daemon dying.** Rung 6's whole warning is that skew grows silently with zero errors in any log — so you must instrument the *value*, not the process liveness. Alert before skew reaches the size of your smallest meaningful write interval.
- **Track the tzdb version as a fleet-wide inventory item**, and wire the tzdb release feed into whatever tells you to patch. Governments change DST with little notice; you want to know your JVM, OS, DB, and runtime tzdb versions at a glance, and you want a diffed transition table ready the moment a zone you serve changes.
- **Make the clock audit table a checked-in artifact**, refreshed on any change to time-handling code. A cold codebase during an incident is a codebase you're reverse-engineering under pressure; a maintained audit table is the map you wish you had.
- **Add greppable lint rules for the two mechanical sins** — subtracting two wall reads, and persisting/transmitting a monotonic read. These are the cheapest bugs to catch statically and the most expensive to catch in production.
- **Decide and document your leap-second and clock-step policy in advance** (Rung 7, Rung 10): do you smear, do your cloud provider smear for you, what does your code assume about wall-clock continuity? The night of the leap second is not when to discover you never decided.

---

See the reasoning behind each instrument in [Concepts](./concepts.md); the failure modes these tools diagnose live in [Debugging at Staff Level](./debug.md).
