# Epochs, UTC and ISO 8601

> The Unix epoch gives every instant one number, UTC gives that number one reference scale, and ISO 8601 / RFC 3339 give it one well-behaved costume — learn to convert between all three without losing the instant.

**Tier:** 2/10 - Epochs and UTC | **Lesson handle:** `epochs-utc-iso8601`

## Intuition

In Rung 1 you learned that a timestamp is a number wearing a costume: the machine stores a count, and the calendar date you see is a rendering. This rung answers the two questions that idea immediately raises:

1. **A count of what, starting from when?** — That's the *epoch*.
2. **Rendered against which reference?** — That's *UTC*.

Think of UTC as the meter stick of time. Before the meter existed, every region had its own foot, cubit, and league, and trade between them was a constant unit-conversion argument. Time had the same problem: every town set its clock by local noon. UTC is the internationally agreed reference scale that everything else is defined against. New York time is not its own kind of time — it is "UTC minus five hours" (or minus four, but the rulebook that decides which is Rung 3's business). Tokyo is "UTC plus nine." The offset is a costume accessory; the underlying instant is the same everywhere.

And the epoch is where you plant the zero of the meter stick. Unix systems planted it at midnight UTC, January 1, 1970, and count seconds from there. Every `1752403200`-style number you'll ever see is a distance from that zero.

The last piece is the string format. Humans can't read `1752403200`, so we need a text rendering — but a rendering that is unambiguous, sortable, and machine-parseable. That's ISO 8601, and its stricter internet-profile sibling RFC 3339: `2025-07-13T10:40:00Z`. The `Z` and the `+09:00`-style suffixes are the part everyone half-understands and this lesson makes exact.

By the end of this rung you should be able to look at any timestamp — a bare number, a string with a `Z`, a string with `+05:30`, a string with nothing at the end — and say precisely what it does and does not tell you.

## What's actually happening

### The Unix epoch: an arbitrary zero, deliberately chosen

An **epoch** is just an agreed origin point for counting. There's nothing physically special about the Unix epoch — 1970-01-01T00:00:00Z was chosen by Unix's designers as a convenient recent round date. Other systems chose other zeros (Windows FILETIME counts from 1601, NTP from 1900, some spreadsheet lineages from 1899/1900 — which is why exporting dates between systems sometimes shifts them by decades). When someone says "epoch time" or "Unix time" without qualification, they mean seconds since the 1970 zero.

Two properties make epoch time the workhorse of computing:

- **It's zone-free.** An epoch value identifies a physical instant. Two machines on opposite sides of the planet that both record `1752403200` recorded the same moment. No offsets, no DST, no rulebooks.
- **It's arithmetic-friendly.** Subtracting two epoch values gives you elapsed seconds (with a leap-second asterisk that Rung 7 will cash in — for now, treat Unix time as pretending every day has exactly 86,400 seconds).

One subtlety worth naming precisely: Unix time is defined as a count of seconds since the epoch *excluding leap seconds*. That's what makes the every-day-is-86,400-seconds arithmetic work, and it's also why Unix time is technically not a perfect count of physical seconds elapsed. File that away; it becomes load-bearing five rungs from now.

### Seconds vs milliseconds: spotting which by magnitude

The single most common epoch bug in working code is a unit mismatch: one side speaks seconds, the other milliseconds. Different ecosystems made different default choices — C-lineage system calls and many backends traffic in seconds, while JavaScript's `Date.now()` and much of the JVM world traffic in milliseconds — so the mismatch arises constantly at API boundaries.

You can catch it by eye. For dates in the modern era (roughly the 2000s through the 2030s):

| Digits | Unit | Example | Renders as roughly |
|---|---|---|---|
| 10 | seconds | `1752403200` | mid-2025 |
| 13 | milliseconds | `1752403200000` | mid-2025 |
| 16 | microseconds | `1752403200000000` | mid-2025 |
| 19 | nanoseconds | `1752403200000000000` | mid-2025 |

**The tell when units get crossed:**

- Treat **milliseconds as seconds** → the value is ~1000× too large → the rendered date lands tens of thousands of years in the future (a year like 57,000). Anything absurdly far future: suspect ms-read-as-s.
- Treat **seconds as milliseconds** → the value is ~1000× too small → the rendered date lands a few *weeks after January 1, 1970*. Any timestamp from early 1970 in a system that didn't exist then: suspect s-read-as-ms.

That second failure is a cousin of the classic zero-value bug: an uninitialized or null epoch field renders as exactly 1970-01-01 (or December 31, 1969 in a negative-offset zone — the rendering costume applied to zero). When you see 1969/1970 in production data, you're almost always looking at a missing value, not a real event.

```mermaid
flowchart TD
    A[Suspicious rendered date] --> B{What does it look like?}
    B -->|"Year ~57,000 or other absurd future"| C[Milliseconds parsed as seconds - value 1000x too big]
    B -->|"Jan-Feb 1970"| D[Seconds parsed as milliseconds - value 1000x too small]
    B -->|"Exactly 1970-01-01 or 1969-12-31"| E[Zero or null epoch value - missing data, not a real event]
    B -->|"Off by a whole number of hours"| F[Offset or zone handling bug - not an epoch-unit bug, see Rung 3]
```

**Every classic bad-date symptom maps to one specific unit or null failure — you can diagnose from the rendered date alone.**

### UTC, GMT and TAI in one paragraph

**UTC** (Coordinated Universal Time) is the modern civil reference scale: it ticks in atomic seconds but is kept aligned with the Earth's rotation. **GMT** (Greenwich Mean Time) is the historical name from the era when the reference was astronomical observation at Greenwich; in casual and legal usage "GMT" survives as a label that in practice means UTC (and, confusingly, as the name of the UK's winter timezone). In technical writing, say UTC. **TAI** (International Atomic Time) is the pure atomic scale — a straight count of atomic seconds with no adjustments — and UTC is defined as TAI minus an integer number of leap seconds inserted to keep UTC near the Earth's actual rotation. So: TAI is physics, UTC is physics with occasional civil patches, GMT is the retired brand name. The mechanics and hazards of those patches are Rung 7's whole topic; here you only need the relationship.

### ISO 8601 and RFC 3339: the well-behaved costume

ISO 8601 is the international standard for writing dates and times as text. Its core shape:

```
2025-07-13T10:40:00Z
└──date──┘ └─time─┘└─ offset designator
```

- Fields run **big to small**: year, month, day, hour, minute, second. This single decision is why ISO strings sort correctly as plain text — lexicographic order equals chronological order (as long as every string in the set uses the same offset, which is one more reason to normalize to `Z`).
- `T` separates the date from the time.
- Fractional seconds are allowed: `10:40:00.250`.
- The suffix declares the offset from UTC — the crucial part, next section.

**RFC 3339** is the internet profile of ISO 8601: a stricter subset designed for machine interchange. ISO 8601 the full standard permits many exotic forms — ordinal dates like `2025-194`, week dates like `2025-W29-7`, reduced-precision forms like `2025-07` — that RFC 3339 forbids. RFC 3339 requires the full `date T time offset` shape with an explicit offset, every time. Practical rule: when you write timestamps for APIs, logs, or storage, write RFC 3339; when you parse, expect that "ISO 8601" in someone's docs usually means "roughly RFC 3339" but verify the edges.

### What the offset suffix actually means

This is the heart of the lesson. The suffix on an ISO/RFC string answers exactly one question: **"how far from UTC was the wall clock that produced this rendering?"**

- `Z` means zero offset — the rendering *is* the UTC rendering. (`Z` is spoken "Zulu" from the phonetic alphabet; `+00:00` is equivalent in meaning.)
- `+09:00` means "the local wall clock shown here reads nine hours ahead of UTC."
- `-05:00` means five hours behind.

The critical mental move: **all these strings can name the same instant.**

```
2025-07-13T10:40:00Z
2025-07-13T05:40:00-05:00
2025-07-13T19:40:00+09:00
```

Same physical moment, same epoch value, three costumes. To recover the UTC time from an offset form, *subtract the offset from the local rendering*: `19:40 +09:00` → `19:40 − 9h` → `10:40Z`. People reliably get this backwards on first contact — the `+` means the local clock is *ahead*, so you go *back* toward UTC.

> **Common misconception:** "`2025-07-13T19:40:00+09:00` means 19:40 UTC, plus nine hours." No — it means the *local* clock read 19:40, and that local clock runs nine hours ahead of UTC, so the instant is 10:40Z. The offset describes where the rendering came from; it is not an instruction to add anything. If you remember one thing from this lesson, remember this.

And the equally important negative fact: a string **without** any suffix — `2025-07-13T10:40:00` — does not identify an instant at all. It's a *local datetime*: a wall-clock reading with no anchor, the same way "10:40" scribbled on a sticky note doesn't tell you which city's clock it came from. Systems that pass suffix-less strings across machine boundaries are forcing the receiver to guess the anchor, and the receiver will guess wrong for some user somewhere. (When a local datetime is actually the *right* representation is a genuine question — Rung 4 handles it.)

One more distinction to pre-load: an offset like `-05:00` is a *snapshot* — it tells you where one clock stood at one moment. It is not a timezone. `America/New_York` is a rulebook that yields different offsets at different times of year. This lesson deals only in snapshots; the rulebooks are Rung 3.

### The conversion pipeline

Everything above assembles into one pipeline you'll run mentally hundreds of times in your career:

```mermaid
flowchart LR
    E["Epoch value<br/>1752403200<br/>(zone-free instant)"] -->|render at offset 0| U["UTC rendering<br/>2025-07-13T10:40:00Z"]
    E -->|render at +09:00| J["Local rendering<br/>2025-07-13T19:40:00+09:00"]
    U -->|parse| E
    J -->|"parse (subtract offset)"| E
    L["Suffix-less string<br/>2025-07-13T10:40:00"] -.->|"cannot parse to an instant<br/>without assuming an anchor"| E
```

**One instant, many renderings — conversion is always safe through the epoch value, and only the suffix-less string breaks the round trip.**

Renderings with offsets and epoch values are freely interconvertible without loss. The moment a string drops its suffix, the instant is lost and can only be recovered by assumption.

## The workflow (copy this)

When any timestamp crosses your desk — in a log, an API payload, a database dump, a bug report — run this interrogation:

1. **Classify the form.** Bare number, string with suffix, or string without suffix?
2. **If a bare number: sanity-check the unit by digit count.** ~10 digits → seconds; ~13 → milliseconds; ~16 → micro; ~19 → nano (for present-era dates). Confirm by converting and checking the rendered date is plausible. A far-future or 1970-adjacent result means you guessed the wrong unit or you're looking at a null.
3. **If a string with a suffix: normalize to UTC in your head.** Subtract the offset (`+` suffix → go back; `-` suffix → go forward) to get the `Z` form. Now you can compare it against anything else.
4. **If a string with no suffix: stop and find the anchor.** It is not an instant. Ask: what produced this, and what offset was that producer's clock on? Never silently assume UTC or silently assume local — *decide*, and record the decision.
5. **When writing timestamps yourself: emit RFC 3339 with an explicit offset, preferring `Z`.** Full `YYYY-MM-DDTHH:MM:SS(.fff)Z` shape. This makes your strings unambiguous, parseable everywhere, and lexicographically sortable.
6. **When comparing two timestamps: convert both to the same form first** — both to epoch values or both to `Z` renderings. Never compare a `+09:00` string to a `-05:00` string by eyeballing the date-time part; the costume differences will fool you.

Steps 2 and 3 you should drill until they're reflexive; they're the "read a hex dump" of time handling.

## Produce the artifact

Build yourself a one-page **timestamp field guide** and verify every line of it by hand with a scratch script (any language with an epoch-in/epoch-out function, or the `date` command). It must contain:

1. **Four anchor values you've personally verified.** Pick one instant (e.g., today at noon UTC) and write down: its epoch seconds, its epoch milliseconds, its `Z` rendering, and its rendering at two non-zero offsets (one `+`, one `-`). Verify with code that all five describe the same instant.
2. **The magnitude table** (digits → unit → sanity check), reproduced from memory.
3. **Three deliberately broken examples** you constructed and diagnosed: an ms-as-s value and the absurd year it renders to; an s-as-ms value and the 1970 date it renders to; and a suffix-less string with a note on the two different instants it becomes under two different assumed anchors.
4. **The offset arithmetic rule in your own words**, with one worked example in each direction (given local + offset → find UTC; given UTC → render at an offset).

The verification step is the point — don't copy numbers from this lesson; generate and check your own. The goal is that unit-sniffing and offset arithmetic move from "things I can figure out" to "things I see instantly."

## Pitfalls

- **Mixing seconds and milliseconds across an API boundary.** The classic. Symptom: dates in the year 57,000 or in January 1970. Defense: name your fields with units (`created_at_ms`), and sanity-check magnitudes at every boundary.
- **Reading the offset backwards.** `+09:00` means the local clock is ahead, so UTC is *earlier* than the shown wall time. Subtract to normalize. Getting this backwards produces errors of exactly twice the offset, a distinctive signature (18 hours off for a ±9 confusion).
- **Trusting a suffix-less string as an instant.** `2025-07-13T10:40:00` names a wall-clock reading, not a moment. Two systems assuming different anchors for the same string will disagree by exactly their offset difference — silently.
- **Treating 1970-01-01 renderings as real events.** They're almost always a zero/null epoch value that got dressed up. (In negative-offset zones the costume shows December 31, 1969, which confuses people even more.)
- **Assuming "ISO 8601 support" means what you need.** The full ISO standard includes week dates, ordinal dates, and reduced precision; a library advertising ISO 8601 parsing may accept things you never want or reject strict RFC 3339 edge cases. Test the specific shapes you exchange.
- **Sorting mixed-offset strings lexicographically.** ISO strings only text-sort chronologically when they share an offset. `2025-07-13T05:00:00-05:00` sorts before `2025-07-13T04:00:00Z` as text but is *later* as an instant. Normalize to `Z` before relying on string sort.
- **Believing "GMT" is a distinct technical timescale.** In modern technical contexts it's a legacy label; write and think UTC. (Its life as a UK civil timezone name is a Rung 3 matter.)
- **Doing elapsed-time math on epoch values and calling it exact.** Fine to first order, but Unix time's leap-second pretense means the count isn't a perfect physical-seconds tally. Park the asterisk until Rung 7.

## Terms used

- **Epoch** — an agreed zero point from which time is counted. *The* epoch, unqualified, is the Unix epoch: 1970-01-01T00:00:00Z.
- **Unix time / epoch time** — count of seconds since the Unix epoch, defined to exclude leap seconds (every day counts as 86,400 s).
- **UTC (Coordinated Universal Time)** — the modern civil reference timescale; atomic ticking kept aligned with Earth's rotation via leap seconds.
- **GMT (Greenwich Mean Time)** — historical astronomical predecessor of UTC; today a casual synonym for UTC and a UK timezone label. Prefer "UTC" in technical use.
- **TAI (International Atomic Time)** — pure atomic timescale with no civil adjustments; UTC = TAI minus the accumulated leap seconds.
- **ISO 8601** — the international standard for textual date/time representations; big-endian field order, `T` separator, offset designators.
- **RFC 3339** — the strict internet profile of ISO 8601 used for interchange: full date-time shape with a mandatory explicit offset.
- **Offset** — a fixed displacement from UTC (`+09:00`, `-05:00`, `Z`) describing where a wall-clock rendering stands relative to UTC at one moment. A snapshot, not a rulebook.
- **`Z` / Zulu** — the offset designator meaning +00:00; marks a rendering as being in UTC itself.
- **Local datetime** — a date-time with no offset or zone attached; a wall-clock reading that does not identify an instant.
- **Instant** — a single point on the physical timeline, independent of any rendering (Rung 1's "the number under the costume").

## Going deeper

- **Kleppmann, *DDIA*, ch. 8** — the "Unreliable Clocks" section situates everything in this lesson inside the larger distributed-systems picture; skim it now, reread it at Rung 10.
- **RFC 3339 itself** — genuinely short and readable; the appendix contrasting it with full ISO 8601 is the fastest way to internalize the difference.
- **The tz database's `theory` file** (shipped with the IANA tzdb) — previews Rung 3 but also contains a lucid discussion of UTC's role as the reference scale.
- **Explore other epochs**: look up how Windows FILETIME (1601), NTP timestamps (1900), and GPS time (1980, and famously *not* leap-second adjusted) define their zeros — converting between epochs is a recurring real-world chore and a great exercise in this rung's material.
- **Play with a converter**: any epoch-converter tool plus your language's standard library. Round-trip a dozen instants through seconds, millis, `Z` strings, and offset strings until nothing surprises you.

## Check yourself

1. What single physical instant does the Unix epoch value `0` refer to, and why do some users see it rendered as a date in 1969?
2. A bug report shows an event dated "March 3, 1970" in a system launched in 2019. What almost certainly happened, and what's the other classic symptom of the mirror-image version of this bug?
3. Convert `2025-07-13T19:40:00+09:00` to its `Z` form. Explain the arithmetic rule you used and why beginners often apply it backwards.
4. What does the string `2025-07-13T10:40:00` (no suffix) identify — an instant, or something else? What must you do before treating it as an instant?
5. What is the relationship between UTC, GMT, and TAI, in two sentences or less?

<details><summary>Answers</summary>

1. Midnight UTC on January 1, 1970 (1970-01-01T00:00:00Z). Users in zones with negative offsets see that same instant rendered as the evening of December 31, 1969 — the costume shifts the calendar date across midnight.
2. A null or zero epoch-seconds value was interpreted as data (or a small seconds value was parsed as milliseconds), rendering near the 1970 epoch. The mirror image — milliseconds parsed as seconds — renders as an absurdly far-future date, around year 57,000 for present-era values.
3. `2025-07-13T10:40:00Z`. The suffix says the local wall clock runs nine hours ahead of UTC, so you subtract nine hours from the shown wall time to reach UTC. Beginners misread `+09:00` as "add nine hours to get the real time," when it actually documents that nine hours were already, in effect, added relative to UTC in producing the rendering.
4. A local datetime — a wall-clock reading with no anchor. It does not identify an instant. Before treating it as one, you must determine (not assume) the offset or zone of whatever produced it, and record that decision.
5. TAI is the pure atomic timescale; UTC is TAI minus an integer number of leap seconds, inserted to keep UTC aligned with Earth's rotation. GMT is the historical astronomical predecessor whose name survives as an informal synonym for UTC (and as a UK timezone label) but is not a distinct technical timescale today.

</details>

## TL;DR

- An epoch is an agreed zero; Unix time counts seconds from 1970-01-01T00:00:00Z, zone-free, and pretends every day has 86,400 seconds (leap-second asterisk redeemed at Rung 7).
- One instant = one epoch value = many string renderings. Conversion through the epoch value is lossless.
- Spot units by magnitude: ~10 digits seconds, ~13 milliseconds. Year-57,000 dates mean ms-as-s; 1970 dates mean s-as-ms or a null.
- UTC is the reference scale; GMT is its retired brand name; TAI is the raw atomic scale UTC is patched from.
- ISO 8601 orders fields big-to-small (so same-offset strings text-sort chronologically); RFC 3339 is its strict interchange profile — use it when writing timestamps, prefer `Z`.
- The suffix answers "how far ahead/behind UTC was the clock that produced this rendering": `+09:00` means the wall time shown is nine hours ahead, so subtract to reach UTC.
- A string with no suffix is a wall-clock reading, not an instant — never let one cross a system boundary without an agreed anchor.
- When comparing timestamps, normalize both to epoch values or both to `Z` first; never eyeball across different offsets.
