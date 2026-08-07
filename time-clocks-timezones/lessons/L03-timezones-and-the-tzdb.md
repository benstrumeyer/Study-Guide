# Timezones and the tzdb

> An offset tells you what the clock said at one moment; a timezone identifier tells you the whole rulebook — and the rulebook is written, and rewritten, by politicians.

**Tier:** 3/10 - Civil Time and the tzdb | **Lesson handle:** `L03-timezones-and-the-tzdb`

## Intuition

In L02 you learned that an instant is a number on the UTC line, and that a string like `2026-07-13T09:00:00-04:00` is that number wearing a costume with an offset pinned to it. This lesson is about where that `-04:00` comes from — and why the offset alone is nowhere near enough information.

Here is the core intuition. Physical time is physics: the Earth spins, atoms oscillate, UTC ticks. **Civil time — the time on the courthouse wall, the time your meeting starts, the time school lets out — is law.** It is whatever the local government says it is. New York is not "at UTC-5" because of astronomy; it is at UTC-5 because the United States Congress and the Department of Transportation say so, most of the year, except when they say UTC-4, and they have changed their minds about the switchover dates within living memory (the US moved its DST dates as recently as 2007).

That means "what time is it in New York?" is not a math question. It is a *legal lookup*: "what do the rules currently in force in that jurisdiction say the clock reads at this UTC instant?" And "what time will it be in New York on this date in 2031?" is a *prediction about future legislation* — usually a safe one, but genuinely a prediction.

Because civil time is law, and law has history and changes, you need three separate ideas that beginners constantly collapse into one:

1. **An offset** (`-05:00`): a single snapshot fact. "At this one instant, this clock was five hours behind UTC." It has no memory and no future. It cannot tell you what the offset will be next month.
2. **A timezone** (`America/New_York`): a named *region whose clocks have always agreed with each other*, plus the complete rulebook — past, present, and predicted — of what offset that region uses when. This is what lets you answer questions about other instants.
3. **An abbreviation** (`EST`, `CST`): a human nickname, and the worst of the three. Abbreviations are ambiguous (`CST` means Central Standard Time in the US, China Standard Time, and Cuba Standard Time) and carry no rules. Never use them as data.

The rulebook for every region on Earth lives in one place: the **IANA Time Zone Database** — the tzdb, also called the "Olson database" after Arthur David Olson, who started it in the 1980s; Paul Eggert has long been its editor. It is a volunteer-maintained, plain-text catalog of the world's civil-time rules, and essentially every operating system, language runtime, and database on the planet ships a compiled copy of it. When you write `America/New_York` in code, you are indexing into this database.

And because governments keep legislating — abolishing DST, adopting DST, moving DST for Ramadan, jumping across the date line — the tzdb gets updated several times a year, and your systems have to *pick up those updates* or they will render wrong wall-clock times with total confidence.

## What's actually happening

### Civil time is a political artifact, all the way down

Before railroads, every town set its clock by local solar noon — "local mean time" (LMT), which is why tzdb history entries for the pre-standardization era show odd offsets like a few minutes and seconds off a whole hour. Railroads and telegraphs forced standardization into zones in the late 1800s. Ever since, the story of civil time has been governments adjusting clocks for commerce, energy policy, religion, war, and politics:

- **Samoa** skipped 30 December 2011 entirely — the country jumped from the east side of the International Date Line to the west side to align its week with Australia and New Zealand. People went to bed on the 29th and woke up on the 31st.
- **Morocco** observes year-round DST (UTC+1) but suspends it during Ramadan each year — so its transition dates shift with the Islamic lunar calendar and must be announced and encoded annually.
- **Turkey** stopped observing DST in 2016 and stayed permanently on UTC+3, with fairly short notice.
- **Egypt** abolished DST, then reinstated it in 2023.
- **Chile, Russia, Kazakhstan, Mexico, Jordan** — all have made significant zone or DST changes in the last ~15 years, sometimes with only weeks of lead time.
- Not every offset is a whole hour: **Asia/Kathmandu** is UTC+5:45, **India** is UTC+5:30, **Pacific/Chatham** is UTC+12:45, and **Australia/Lord_Howe** does a half-hour DST shift. **Pacific/Kiritimati** sits at UTC+14 — yes, offsets beyond +12 exist.

Every one of these is a tzdb edit. None of them is derivable from longitude or arithmetic. This is why "I'll just store the offset and add it" is not a timezone strategy; it is a snapshot of a rulebook you have chosen not to read.

### Offset vs identifier: the snapshot and the rulebook

Take the instant `2026-01-15T14:00:00Z` (winter) and the instant `2026-07-15T14:00:00Z` (summer), both rendered for New York:

- Winter: `2026-01-15T09:00:00-05:00` (EST)
- Summer: `2026-07-15T10:00:00-04:00` (EDT)

Same city, two different offsets, because the rulebook `America/New_York` says: standard time UTC-5, daylight time UTC-4, spring forward the second Sunday of March at 2:00 a.m. local, fall back the first Sunday of November at 2:00 a.m. local (under current US law).

Now the critical asymmetry:

| You have | You can compute | You cannot compute |
|---|---|---|
| Instant + offset (`...T09:00-05:00`) | The exact instant on the UTC line; the wall time at that one moment | The wall time of any *other* instant in that place; whether DST applies next week; what "9 a.m. there next month" means |
| Instant + zone ID (`...T09:00 [America/New_York]`) | Everything above, **plus** the offset at any past or future instant, transition dates, and correct rendering across DST | Nothing less — the zone ID strictly dominates for regional questions |

**A stored offset answers "what did the clock say?" A stored zone ID answers "what will the clock say?"** L04 builds its storage rules directly on this distinction, so nail it now.

```mermaid
flowchart TD
    Q[I have a time for a place.<br/>What do I actually hold?] --> A{Is it just a UTC offset<br/>like -05:00?}
    A -- yes --> S[Snapshot only.<br/>Valid for THIS instant.<br/>No DST knowledge, no future,<br/>no other dates.]
    A -- no --> B{Is it an abbreviation<br/>like CST or IST?}
    B -- yes --> X[Ambiguous nickname.<br/>CST = US Central? China? Cuba?<br/>Not data. Resolve to a zone ID<br/>or discard.]
    B -- no --> C{Is it an IANA ID<br/>like America/New_York?}
    C -- yes --> R[Full rulebook.<br/>Can compute the offset for<br/>ANY instant, past or future,<br/>via the tzdb.]
    C -- no --> W[Windows name or free text<br/>e.g. Eastern Standard Time.<br/>Map to an IANA ID<br/>via CLDR mappings first.]
```

**The only representation that can answer questions about more than one instant is the IANA zone identifier — everything else is a snapshot or a nickname.**

### Inside the tzdb

The tzdb is a set of human-readable source files (one per world region: `northamerica`, `europe`, `asia`, ...) compiled by a tool called `zic` into binary **TZif** files, which land in `/usr/share/zoneinfo` on Unix-like systems. Three concepts do the work in the source format:

- **Zone lines** define a named zone (`America/New_York`) as a sequence of eras: "from this date to that date, the standard offset was X and the DST rules were Y." History matters — the database aims to correctly represent all civil-time transitions **since 1970** for every zone (pre-1970 data exists but is best-effort).
- **Rule lines** define reusable DST schedules (e.g., the "US" rules: spring forward second Sunday in March at 02:00, fall back first Sunday in November) so many zones can share them.
- **Link lines** define aliases: `US/Eastern` and `America/New_York` are the same zone; old or renamed identifiers keep working.

Naming is deliberately **`Region/City`** — `Europe/Paris`, `Asia/Tokyo`, `America/Argentina/Buenos_Aires` — using the *largest city* in the region rather than the country or the zone's nickname. Why cities and not countries or abbreviations? Countries change borders and names; a single country can span many rulebooks (the US has dozens of zone histories; even one state — Arizona — splits, since the Navajo Nation observes DST while the rest of Arizona does not); and cities are stable, unambiguous anchors. The defining property of a zone like `America/Indiana/Indianapolis` is: *every location in this zone has shared the same clock history since 1970.* Indiana alone needs several zones because its counties have wildly different histories.

Releases are named by year plus a letter — `2025a`, `2025b`, ... — and there are typically several per year, driven entirely by how much legislating governments do. Each release announcement lists which zones changed and why, often citing the government decree itself.

One more mapping headache: **Windows historically used its own zone names** ("Eastern Standard Time" as a zone *identifier*, not an abbreviation), and the Unicode CLDR project maintains the mapping table between Windows names and IANA IDs. Modern .NET can use IANA IDs directly, but if you ever see "Romance Standard Time" in a config file, you are looking at a Windows zone name that needs translating.

### DST mechanics: the gap and the overlap

Daylight saving time is implemented as a brutal hack: on a designated night, the wall clock **jumps**. This creates the two most bug-productive 60-minute intervals in software.

**The gap (spring forward).** In `America/New_York` on the second Sunday of March, the wall clock runs ...01:58, 01:59, and then **03:00**. The local times 02:00:00 through 02:59:59 *do not exist* on that day. There is no instant on the UTC line that renders as 2:30 a.m. New York time that morning. Any code that constructs "2:30 a.m. on March 8" from parts — a cron schedule, a form input, a parsed CSV — has asked for a nonexistent time and the library must do *something*: throw, shift forward to 3:30, or shift back; the behavior varies by library, which is exactly why you must know your library's answer.

**The overlap (fall back).** On the first Sunday of November, the wall clock runs ...01:58, 01:59, and then **01:00 again**. Every local time from 01:00:00 to 01:59:59 happens *twice* — once at offset -04:00 (EDT), once an hour later at offset -05:00 (EST). "1:30 a.m. on November 1 in New York" names **two distinct instants**, and a local time with a zone ID but no offset cannot distinguish them. Libraries expose a disambiguation choice (earlier/later occurrence, or keep-offset strategies); defaults differ.

```mermaid
stateDiagram-v2
    direction LR
    state "Standard time (EST, UTC-5)" as STD
    state "Daylight time (EDT, UTC-4)" as DST
    STD --> DST : Spring forward — 2nd Sun of March\nwall clock 01:59:59 → 03:00:00\nTHE GAP — 02:xx never exists
    DST --> STD : Fall back — 1st Sun of November\nwall clock 01:59:59 → 01:00:00\nTHE OVERLAP — 01:xx happens twice
```

**Every DST zone cycles between two offsets, and each transition manufactures one pathological hour: a gap of impossible times or an overlap of ambiguous ones.**

Note what does *not* jump: the UTC line. Instants keep ticking uniformly through both transitions. The gap and overlap exist only in the *rendering* — in the mapping between the UTC line and the wall. Mapping from an instant to local wall time is always total and unambiguous. It is the reverse direction — local wall time to instant — that has a hole and a fold in it. That asymmetry is the single most important technical fact in this lesson.

Also note the coordination trap between jurisdictions: the EU switches all member states *simultaneously* at 01:00 UTC (last Sunday of March / last Sunday of October), while the US switches at 2:00 a.m. *local time per zone*, and on *different weeks* than the EU. So for a couple of weeks each spring and fall, the London–New York offset is not its usual value. Recurring cross-zone meetings break in exactly those windows; that trap gets full treatment in L05.

### Why the database updates — and why you must too

Put the pieces together and you get the operational consequence. Your language runtime resolves `America/Santiago` against a *compiled copy* of the tzdb frozen at some release. If Chile's government moves its DST date (it has, more than once) and your copy predates the decree, your code will convert future Santiago times with the *old* rules — confidently, silently, wrongly, by exactly one hour.

Where your copy lives depends on your stack, and a single machine usually has **several independent copies**:

- The OS: `/usr/share/zoneinfo`, updated by the distro's `tzdata` package.
- The JVM: bundles its own copy; updated via JDK updates or the `tzupdater` tool.
- Many language ecosystems: bundled or pip/npm-installed data (Python's `tzdata` wheel on Windows, JS libraries with packed rules), each on its own update cadence.
- Databases: PostgreSQL ships its own tzdata (or uses the system's, depending on build); MySQL loads zone tables you must refresh explicitly.
- Browsers/ICU: applications using ICU get tzdata via ICU updates.

An outdated copy in *any* layer that does conversions is a live bug with a fuse set by a foreign legislature.

```mermaid
sequenceDiagram
    participant Gov as Government
    participant TZ as IANA tzdb editors
    participant OS as OS / distro tzdata package
    participant RT as Language runtime / JVM / DB
    participant App as Your app
    Gov->>TZ: Decree: DST dates change (sometimes weeks of notice)
    TZ->>TZ: Edit source, cut release (e.g. 2026a)
    TZ->>OS: Distros repackage tzdata
    TZ->>RT: Runtimes/DBs bundle new data on their own cadence
    OS->>App: Update lands only when you patch
    RT->>App: Update lands only when you upgrade
    Note over Gov,App: Until every layer updates, conversions for that zone are silently one hour off
```

**A timezone bug can be legislated into your system from outside; correctness requires an update pipeline from IANA release to every tzdata copy you run.**

## The workflow (copy this)

When you handle a "time in a place" requirement, run this checklist:

1. **Identify the zone, not the offset.** Get an IANA identifier (`America/New_York`), from user selection, device settings, or a location-to-zone lookup. If the input is a Windows zone name or an abbreviation, translate it (CLDR mapping for Windows names; for abbreviations, push back upstream — they are lossy).
2. **Classify every wall-time-to-instant conversion as safe or hazardous.** Converting instant → wall time: always safe. Converting wall time → instant: hazardous — the input may fall in a gap (no instant) or an overlap (two instants).
3. **Look up — do not guess — your library's gap/overlap behavior.** Every serious datetime library (java.time, Python `zoneinfo`, JS `Temporal`, .NET, Joda/NodaTime) documents a resolution policy: throw, shift-forward, prefer-earlier, prefer-later, or an explicit disambiguation parameter. Read that doc for your stack and write the answer into your code review notes. If the library lets you pass an explicit policy, always pass one.
4. **Test with the four canonical instants for your zone.** One minute before and after the spring-forward jump, one minute before and after the fall-back jump. Plus the two evil inputs: a wall time inside the gap, and a wall time inside the overlap. Six cases; they fit in one test file; they catch the majority of DST bugs before production does.
5. **Know your tzdata versions.** Find out, for each layer of your stack, (a) which tzdb release it currently has and (b) how it gets updates. Most runtimes expose the version (e.g., Java's `ZoneRulesProvider` metadata, PostgreSQL's `pg_timezone_names`-adjacent version info, the `tzdata` package version on Linux). If any layer's answer is "it never updates unless someone remembers," you have found a latent incident.
6. **Subscribe to reality.** The tz mailing list announces every release with a summary of what changed. Someone on your team — or a bot — should see those announcements and know whether any zone you serve is affected.

## Produce the artifact

Build a **DST hazard card** for one real zone you care about — a single markdown file or code snippet you could paste into your team's docs. It must contain:

1. The zone's IANA ID and its current standard and DST offsets.
2. This year's two transition instants, expressed **both** ways: as UTC instants and as the local wall-clock jump (e.g., "01:59:59 → 03:00:00 local").
3. A runnable snippet in your primary language that:
   - converts one UTC instant on each side of each transition to local time (4 conversions),
   - attempts to construct a local time **inside the gap** and prints what your library actually does,
   - attempts to construct a local time **inside the overlap** and prints which of the two instants your library picks by default, then resolves it explicitly both ways.
4. One line stating which tzdb release your runtime is currently using and how you checked.

Acceptance test: a teammate reading only your card can predict, without running anything, what your codebase does when a user schedules something for 2:30 a.m. on spring-forward night. If your language is JavaScript, do this with `Temporal` (or note precisely where legacy `Date` cannot express the answer — legacy `Date` has no zone ID concept at all, only the host's zone and UTC).

## Pitfalls

- **Storing or transmitting an offset when you meant a zone.** `+02:00` looks like timezone information. It is not; it is one sample of one. The moment you need any *other* instant in that place, the offset lies for half the year.
- **Trusting abbreviations.** `CST`, `IST` (India? Ireland? Israel?), `BST` — multiply ambiguous, unparseable in general, and some zones' abbreviations have changed over time. Treat them as display-only decoration at best.
- **Believing DST is symmetric or universal.** The southern hemisphere flips the opposite months (Sydney's DST runs roughly October–April); most of the world observes no DST at all (most of Asia and Africa); some zones' "standard" time is itself the historical anomaly. Never hardcode "summer means +1."
- **Assuming the US and EU switch together.** They do not — different weeks, different mechanics (per-zone local 2 a.m. vs simultaneous 01:00 UTC). Cross-Atlantic offsets wobble twice a year.
- **Doing zone math by hand.** "Paris is always New York + 6" is false several weeks a year, for the reason above. The only correct method is: convert to the instant, then render in the target zone via the tzdb.
- **Freezing tzdata.** Baking a tzdb copy into a container image in January and running it for two years means every zone whose rules changed since then converts wrong. Treat tzdata like a security dependency: patch on a cadence.
- **Deriving zones from country codes or longitude.** One country ↔ many zones (US, Russia, Australia); politics beats geometry (China spans what "should be" five zones and uses one, UTC+8; Spain runs on Central European Time despite sitting mostly west of Greenwich).

> **Common misconception:** "A timezone is just a UTC offset, so `America/New_York` and `-05:00` are two spellings of the same thing." They are different *types*. The offset is a single sampled value; the zone ID is a function from instants to offsets, backed by a legislated, history-laden, still-changing table. Collapsing the function into one of its output values is the root cause of most "the meeting moved by an hour" bugs — the code kept the sample and threw away the rulebook.

## Terms used

- **Civil time** — the legally defined local wall-clock time of a jurisdiction.
- **UTC offset** — the signed difference between a local clock and UTC at one instant (e.g., `-05:00`).
- **Timezone (IANA zone)** — a region whose clocks have agreed since 1970, plus its full offset rulebook; named `Region/City`.
- **tzdb / IANA Time Zone Database / Olson database** — the canonical volunteer-maintained catalog of those rulebooks; compiled by `zic` into TZif binaries.
- **Zone / Rule / Link** — tzdb source constructs: a zone's era history, reusable DST schedules, and aliases.
- **DST (daylight saving time)** — a legislated seasonal offset shift, implemented as a wall-clock jump.
- **Gap (spring forward)** — the hour of local times that never exists on the transition day; constructing one is an error to be resolved by policy.
- **Overlap (fall back)** — the hour of local times that occurs twice; naming one without an offset is ambiguous between two instants.
- **LMT (local mean time)** — pre-standardization solar time; appears in tzdb history as odd sub-hour offsets.
- **CLDR mapping** — the Unicode table translating Windows zone names to IANA IDs.

## Going deeper

- **Theory and Pragmatics of the tz Code and Data** (`theory.html`, ships with every tzdb release) — the design rationale in the maintainers' own words: naming rules, the 1970 cutoff, what the database promises and refuses to promise.
- The **tz-announce mailing list archives** — read two or three release announcements; seeing "Paraguay adopts permanent DST" or "Palestine changes Ramadan transitions" as a *diff* makes the "politicians edit" point visceral.
- **Kleppmann, DDIA ch. 8** — frames civil-time confusion inside the broader family of timekeeping troubles you will meet in L06–L10.
- Jon Skeet's writing on date/time API design (the NodaTime documentation's "core concepts" pages) — the cleanest published account of *why* instants, local times, offset datetimes, and zoned datetimes must be distinct types, which is exactly the type system L04 builds storage rules on.
- The `zdump` utility (`zdump -v America/New_York`) — prints every transition the tzdb knows for a zone; ten minutes with it teaches more zone history than any article.

## Check yourself

1. Your API receives `2026-11-01T01:30:00-04:00` and a colleague says "great, so we know the timezone." What do you know, and what do you *not* know?
2. Why does the tzdb name zones after cities (`Asia/Tokyo`) rather than countries or abbreviations (`JST`)? Give two reasons.
3. On spring-forward night in a US Eastern zone, a user schedules an alarm for 2:30 a.m. local time. Describe the two distinct problems this could represent depending on the direction of the transition, and name what a datetime library needs from you to resolve each.
4. A container image built 18 months ago converts Santiago times one hour off, but only for dates after a certain week. Walk the causal chain from a government office to this bug.
5. Why is instant → local wall time always safe, while local wall time → instant is not? Answer in terms of the mapping between the UTC line and the wall clock.

<details><summary>Answers</summary>

1. You know the exact instant (the offset pins it to the UTC line) and what one wall clock read at that moment. You do **not** know the timezone: `-04:00` at that instant is consistent with New York (in its fall-back overlap hour), Santiago, Halifax, and others — and even if you guessed the place, the offset alone gives you no rules for any other instant. (Bonus: that particular local time is inside the fall-back overlap, so the same wall time also exists an hour later at `-05:00` — the offset is doing real disambiguation work here.)
2. (a) Stability and uniqueness: cities rarely change name or move; abbreviations collide (`CST` × 3) and countries contain many distinct clock histories (Indiana alone needs several zones). (b) The zone concept is "region with a shared clock history since 1970," and a largest-city anchor identifies that region better than political units whose borders and names shift.
3. If the transition is spring-forward, 2:30 a.m. is in the **gap** — it never occurs; the library needs a policy for nonexistent times (throw, shift forward, etc.). If it is fall-back, 2:30 in the 1 a.m.–2 a.m. window would be in the **overlap** — it occurs twice; the library needs a disambiguation choice (earlier vs later occurrence). In both cases the resolution is a decision you must supply or consciously accept as a default. (At 2:30 specifically only the gap applies in US zones — the overlap hour is 1:00–2:00 — which is exactly the level of precision the exercise is testing.)
4. Government decrees a DST rule change → IANA editors encode it and cut a tzdb release → distros and runtimes repackage it → but the container image froze its tzdata copy 18 months ago and was never rebuilt → conversions for instants after the new rule's effective date use the old rulebook → one-hour error, only for dates governed by the changed rule.
5. Instant → wall time is a total function: every point on the UTC line maps to exactly one legal wall reading under the zone's rules. Wall time → instant inverts a mapping that has a hole (the gap: wall times with no preimage) and a fold (the overlap: wall times with two preimages), so the inverse is partial and multivalued — it requires an error policy and a disambiguation policy.

</details>

## TL;DR

- Civil time is **law, not physics** — governments define it and change it, sometimes on short notice.
- An **offset** (`-05:00`) is a one-instant snapshot; a **zone ID** (`America/New_York`) is the full rulebook; an **abbreviation** (`EST`) is an ambiguous nickname. Only the zone ID answers questions about other instants.
- The **IANA tzdb** is the world's single catalog of those rulebooks: `Region/City` names, per-zone history since 1970, several releases a year, compiled into every OS, runtime, and database.
- DST transitions manufacture two pathological hours: the **gap** (spring forward — local times that never exist) and the **overlap** (fall back — local times that happen twice).
- Instant → wall time is always safe; **wall time → instant needs a gap policy and an overlap disambiguation** — learn your library's, and pass it explicitly.
- The US and EU transition on different weeks with different mechanics; cross-zone offsets are not constants.
- Your stack holds **multiple independent tzdata copies** (OS, JVM, language, DB); each must be updated, or a foreign legislature's decree becomes your one-hour bug.
- Test the six canonical cases per zone: ± one minute around both transitions, plus one gap input and one overlap input.
