# Timezone-Correct Time Display
> Store instants in UTC, render them in the viewer's IANA zone, and treat "what day is it" as a question with no answer until you name a place.

**Tier:** 7/10 - Timezone-Correct Time Display | **Lesson handle:** `timezone-correct-display`

## Intuition

Two people finish the same video call. One writes "great meeting, see you at 3pm tomorrow" from Auckland. The other reads it in Denver and shows up at 3pm Denver time — twenty-one hours late. Nobody's clock was broken. The message just didn't survive the trip, because "3pm tomorrow" isn't a fact about the world. It's a fact about a place.

This is the whole lesson in one sentence: a moment in time is a single, universal fact — the call ended when it ended, everywhere, at once — but the *label* we hang on that moment (3:00 PM, Tuesday) is local. It depends on which patch of the globe you're standing in, and which political jurisdiction decided that patch should be UTC+13 today but UTC+12 in three months because of daylight saving.

Software gets this wrong constantly because the two concepts share a data type. A `Date` object, a timestamp column, a `datetime` in your favorite language — they all *look* like they hold "a time." Some of them hold an instant (an unambiguous point on the universal timeline). Some of them hold a local, zone-less reading (a wall-clock face with no country attached). Mixing the two is like mixing "the temperature is 20" with "20 degrees Celsius vs Fahrenheit" — the number means nothing until you know which system it's in, and if you silently assume the wrong one, you get a plausible-looking, completely wrong answer. This lesson is about keeping those two categories apart from database column to pixel on screen.

## What's actually happening

There are exactly two kinds of time value, and every bug in this lesson comes from confusing them.

**An instant** is a point on the universal timeline — the actual moment something happened, independent of any observer. "The payment was captured at instant X" is true in Tokyo, true in Toronto, true on the International Space Station. The standard, boring, always-correct way to store an instant is **UTC** (Coordinated Universal Time — the zone-less reference line all other zones are offsets from) — either as an ISO 8601 string with a `Z` or explicit offset (`2026-07-14T18:30:00Z`), or as an epoch number (seconds/milliseconds since 1970-01-01T00:00:00Z). Both are unambiguous. Neither cares what zone you're in when you write them.

**A local/civil/"wall-clock" time** is a reading with no zone attached — "3:00 PM" or "July 14th" with nothing else. It's not wrong, it's just incomplete: it's a label that needs a zone to become a real point in time. "The store closes at 9pm" is inherently local — it means 9pm *wherever the store is*, forever, even after that location's offset from UTC changes twice a year for daylight saving. If you "helpfully" convert that 9pm to UTC and store it as a fixed instant, you've silently baked in today's offset, and the store will start closing at the wrong wall-clock hour the next time DST flips.

So the first design decision on *any* time-shaped field is: is this an instant, or is this a civil time? Get that wrong and no amount of clever formatting saves you.

```mermaid
flowchart TD
    A["A time value enters the system"] --> B{"Does it refer to<br/>ONE fixed moment<br/>(event, log, payment)?"}
    B -->|Yes: an instant| C["Store as UTC instant<br/>(epoch / ISO-8601 with Z)"]
    B -->|"No: a recurring wall-clock<br/>rule tied to a place<br/>(store hours, alarm, birthday)"| D["Store as local civil time<br/>+ an IANA zone or place"]
    C --> E["Render: convert instant → viewer's<br/>IANA zone at DISPLAY time, not write time"]
    D --> F["Render: apply the CURRENT offset<br/>for that zone at render time<br/>(handles DST changes automatically)"]
    E --> G["Never store a raw offset<br/>('-05:00') as if it were the zone"]
    F --> G
```
**Takeaway: the store-vs-render split is the whole architecture — decide instant-or-civil once at write time, then always resolve the zone at render time, never bake it in early.**

### Why an offset is not a timezone

`UTC-05:00` tells you the current gap between a place and UTC. It does *not* tell you the *rule* for how that gap changes. New York is `UTC-05:00` in January and `UTC-04:00` in July — same city, same identity, two different offsets, because of daylight saving. If you store "the user is in UTC-05:00," you've frozen a snapshot of a rule that changes twice a year, and every date you compute for that user drifts wrong the moment DST flips.

The fix is to store an **IANA time zone identifier** — a name like `America/New_York`, `Asia/Kolkata`, `Pacific/Auckland` — pulled from the [IANA Time Zone Database (tzdb)](https://www.iana.org/time-zones), the canonical, versioned registry of every zone's full historical and future DST rule set (governments change these rules — new entries ship in tzdb updates). The name is the durable fact; the offset is a derived value you recompute for any given instant. `America/New_York` knows it's `-05:00` in January and `-04:00` in July, and it knows the exact date the switch happens, including edge cases like a country abolishing DST mid-year. Naive offsets know none of that.

> **Common misconception:** "I'll just store the UTC offset the user is currently in, like `-05:00`, and use that from now on." This is the single most common timezone bug in software. An offset is a fact about right now; a zone identifier is a rule about forever. Six months later the offset is stale and every scheduled or recurring time computed from it is wrong by an hour, silently, with no error thrown.

### DST is not an edge case, it's the normal case

Roughly 40% of the world's countries observe some form of daylight saving or seasonal offset change, and even the ones that don't still shift historically (countries have abolished, reinstated, and re-abolished DST inside the same decade). Practically, this means:

- **The "spring forward" gap.** When clocks jump from 1:59:59 AM to 3:00:00 AM, the wall-clock time 2:30 AM *does not exist* that day in that zone. If a user schedules a reminder for "2:30 AM" on that date, your library needs a defined policy — most (Java's `java.time`, Python's `zoneinfo` via libraries like `dateutil`) shift it forward to the first valid instant, but you should know what your stack does rather than assume.
- **The "fall back" ambiguity.** When clocks repeat 1:00–1:59 AM twice, "1:30 AM" is genuinely ambiguous — it happened twice, an hour apart. A duration calculation ("how long between 12:30 AM and 1:30 AM") is either 1 hour or 2 hours depending on which 1:30 you mean, and there's no way to know without extra information (most zone-aware datetime types carry a disambiguation flag or an explicit UTC offset for exactly this reason).
- **Elapsed-time math must run in UTC, never in local time.** "Add 24 hours" and "add one calendar day" are different operations across a DST boundary. Twenty-four hours after 6:00 PM the day before a fall-back is 5:00 PM the next day in local wall-clock terms, not 6:00 PM, because one of those hours got repeated. If you need "the same time tomorrow," do the calendar-day arithmetic in the local calendar (zone-aware) and let the library resolve the resulting wall-clock time back to an instant. If you need "24 real hours from now," do the arithmetic on the UTC instant. These are different questions with different correct answers — pick deliberately.

### "What day is it" is a zone-relative question

At any given instant, it's genuinely a different calendar date in different parts of the world — up to two different dates simultaneously, separated by the International Date Line. This breaks intuitions that feel like they should be timezone-independent:

- A "daily" report, digest email, or usage cutoff ("billed as of end of day") has to declare *whose* day it means: the server's? The user's? UTC's? These give three different answers, and a global product with the wrong choice will show users an activity log that seems to lose or duplicate a day's worth of events near midnight.
- "Today" in a UI has no meaning until resolved against a viewer's zone. A form pre-filled with "today's date" server-side, then rendered client-side, is a classic off-by-one-day bug for anyone whose local date has already rolled over relative to the server (or hasn't yet) — most visible for users near the date line or simply on the opposite side of the planet from wherever the server happens to sit.
- Recurring events anchored to "the 1st of the month" or "every Monday" are civil-calendar concepts, not instant concepts — they belong in the local/civil-time bucket from the store-vs-render decision above, resolved to an instant fresh at render/trigger time using the current zone rule, not computed once and frozen.

## The workflow (copy this)

1. **Classify every time-shaped field as instant or civil** before you write a single line of storage code. Ask: "does this refer to one fixed moment, or a recurring wall-clock rule tied to a place?" Payment timestamps, log entries, message-sent times → instant. Store hours, alarms, "remind me every day at 8am," birthdays → civil + place.
2. **Store instants as UTC**, as epoch millis/seconds or ISO 8601 with an explicit `Z`/offset. Never store an instant as unqualified local time with no zone attached — that value can never be correctly converted later, because the information needed to convert it was thrown away at write time.
3. **Store civil times as (wall-clock value, IANA zone identifier)** pairs, or resolve them to an instant at the moment they're needed using the zone's *current* rule — not a cached offset.
4. **Never invent your own DST math.** Use your platform's zone-aware datetime library (`Intl.DateTimeFormat` / `Temporal` in JS, `java.time.ZonedDateTime` in Java, `zoneinfo`/`pytz`-successor in Python, etc.) backed by the IANA tzdb. Handwritten "add the offset" logic is where every bug in this lesson gets reintroduced.
5. **Detect the viewer's IANA zone at render time**, don't ask them to type it. `Intl.DateTimeFormat().resolvedOptions().timeZone` in a browser reads it straight from the OS. Let users override it (frequent flyers, people scheduling across zones on purpose) but default to autodetected.
6. **Render by converting the stored UTC instant into the viewer's zone at display time**, using the CLDR-backed formatting stack from [Locale-Aware Dates, Numbers & Currency](./L06-dates-numbers-and-currency.md) so the date/number conventions also match the viewer's locale, not just the offset.
7. **For anything cross-zone-sensitive in the UI** (a meeting time, a deadline, a "this offer expires at"), show the zone abbreviation or a relative phrase ("in 3 hours") alongside the absolute time, and consider showing both parties' local times explicitly when scheduling between people ("3:00 PM your time / 6:00 PM their time") rather than trusting either side to do the math.
8. **Audit for the anti-patterns below** before shipping: any place doing manual offset arithmetic, any place storing an offset instead of a zone name, any "add 24 hours" that should be "add 1 day," any server-side "today" leaking into a global UI.

```mermaid
sequenceDiagram
    participant U as User (Auckland, UTC+13 in Jan)
    participant C as Client
    participant S as Server / DB
    U->>C: Schedules "meeting" for 3:00 PM local
    C->>C: Read viewer IANA zone (Pacific/Auckland)
    C->>S: Send instant = 3:00 PM Pacific/Auckland → UTC (02:00Z)
    S->>S: Store UTC instant 02:00Z (never store the raw offset)
    Note over S: Months later, DST rules for Pacific/Auckland<br/>may have shifted — irrelevant, instant is fixed
    S-->>C: Viewer B (Denver, UTC-6) requests same event
    C->>C: Read viewer B's IANA zone (America/Denver)
    C->>C: Convert 02:00Z → America/Denver at RENDER time
    C-->>U: Shown as "7:00 PM MST, the previous day"
```
**Takeaway: the instant crosses the wire once as UTC; every viewer converts it locally at render time, so the underlying fact never has to be re-derived or guessed.**

## Produce the artifact

Take one time-shaped feature from a real or hypothetical product (a "scheduled post," a "subscription renews on," a "support hours," anything with a clock in it) and write a one-page **Timezone Decision Record** with these sections:

1. **Field name and description.**
2. **Instant or civil?** State which, and why, in one sentence.
3. **Storage format.** Exact type/format (e.g., "epoch millis, UTC" or "local time string + IANA zone column").
4. **DST behavior required.** What should happen at spring-forward and fall-back for this specific field? (E.g.: "support hours: if the gap swallows the opening time, open at the first valid instant that day.")
5. **Render rule.** What zone is used to display it, and is that zone auto-detected, fixed to the record's own place, or user-overridable?
6. **One failure mode this design prevents**, phrased as a concrete before/after scenario like the Auckland/Denver one above.

This is deliberately small — the discipline is in being forced to answer all six questions for a real field, not in writing a lot of prose.

## Pitfalls

- **Storing local time with no zone, "because the server's in one zone anyway."** Works until the product has a second user, a second data center, or the server's zone setting changes. The stored value becomes permanently ambiguous — there is no way to recover which instant it meant.
- **Storing a UTC offset instead of an IANA zone name.** Covered above — an offset is a stale snapshot, a zone name is a rule. If you only have room to store one string, store the zone name.
- **Doing date arithmetic on local time when you mean elapsed real time, or vice versa.** "24 hours from now" and "this time tomorrow" cross a DST boundary differently. Pick the one the feature actually needs.
- **Trusting client clocks for anything security- or billing-sensitive.** A device's local clock can be wrong, spoofed, or simply in the wrong zone from a stale setting. Timestamp security-critical events (token issuance, payment captures) server-side in UTC.
- **Formatting instants without converting zones first.** Calling a date-formatting function directly on a raw UTC instant and displaying the result as if it were local time — the classic bug of showing `18:30 UTC` to a Denver user as if it read `18:30` their time, six hours off.
- **Comparing/sorting timestamps that mix formats** — some rows stored as UTC epoch, others as unzoned local strings from an older code path, both in the same column after a schema migration that didn't backfill correctly. Sorts and range queries silently produce wrong order for the mismatched rows.
- **Testing only in the developer's own zone.** A bug that only appears for zones with positive UTC offsets, or only near a DST transition date, will never surface in CI or manual testing unless you deliberately test with multiple zones and multiple dates (this connects to pseudo-localization and systematic i18n testing in [Testing & i18n Governance](./L10-testing-and-i18n-governance.md)).
- **Treating a fixed offset like `GMT+8` as equivalent to a real zone for scheduling recurring events.** Fine for a one-off instant; wrong for anything recurring, because it never picks up future DST rule changes for that region.

## Terms used

- **Instant** — an unambiguous, universal point on the timeline, independent of any observer's location; the same instant is "the same moment" everywhere.
- **Civil time / wall-clock time / local time** — a date-and-time reading with no zone attached (e.g., "3:00 PM"); incomplete until paired with a zone or place.
- **UTC (Coordinated Universal Time)** — the zone-less reference timeline that all time zones are defined as an offset from; the correct storage format for instants.
- **UTC offset** — the current gap between a zone and UTC (e.g., `-05:00`); derived and time-varying, not a stable identity.
- **IANA time zone identifier / tzdb** — a name like `America/New_York` from the IANA Time Zone Database, encoding a region's full historical and future DST rule set; the correct value to store for civil times tied to a place.
- **DST (Daylight Saving Time)** — a seasonal shift in a zone's offset from UTC, observed by many but not all regions, on dates that themselves can change by law.
- **Spring-forward gap** — the nonexistent wall-clock interval skipped when clocks jump ahead for DST.
- **Fall-back ambiguity** — the wall-clock interval that occurs twice when clocks are set back for DST.
- **Epoch time** — an instant expressed as a count of seconds or milliseconds since 1970-01-01T00:00:00 UTC.

## Going deeper

- The IANA Time Zone Database itself (search "IANA tzdb" / `iana.org/time-zones`) is worth skimming once — seeing the raw historical rule changes (countries that added, dropped, and re-added DST) makes the "offset is not identity" point viscerally clear.
- Your platform's zone-aware datetime API docs are the actual reference you'll use day to day: `Temporal` (the modern JS date/time proposal built to fix `Date`'s zone problems) or `Intl.DateTimeFormat` for now, `java.time` in Java, `zoneinfo` in modern Python. Read the section on ambiguous/skipped local times specifically — that's where the design decisions in this lesson get made concrete in API form.
- Cross-link forward to [Locale-Aware Dates, Numbers & Currency](./L06-dates-numbers-and-currency.md) for the formatting-convention half of this problem (date order, separators) — this lesson is about *which instant*, that one is about *how to write it once you have it*.

## Check yourself

1. Why is storing a UTC offset (like `-05:00`) instead of an IANA zone name (like `America/New_York`) a bug waiting to happen?
2. A recurring "store closes at 9pm" rule — should it be stored as a UTC instant or as civil time + zone? Why?
3. What's the difference between "add 24 hours" and "add 1 day" across a DST boundary, and when would you want each?
4. A user in Auckland and a user in Denver open the same event page. What should be the same between what they see, and what should differ?
5. Why can't a server-side "today's date," computed once and sent to all clients, be correct for every viewer?

<details><summary>Answers</summary>

1. An offset is a snapshot of the current gap between a zone and UTC; it doesn't encode the *rule* for when that gap changes (DST transitions). Six months later the real offset for that zone may differ, but the stored value never updates, so any computation using it silently drifts wrong.
2. Civil time + zone. The intent is "9pm in that place's local sense," which must stay 9pm local even as the zone's UTC offset shifts twice a year for DST. Storing it as a fixed UTC instant bakes in today's offset and makes the store close at the wrong wall-clock hour after the next DST change.
3. "Add 24 hours" is real-elapsed-time math and should run on the UTC instant. "Add 1 day" is calendar math and should run on the local civil date, letting the zone rule resolve the resulting wall-clock time back to an instant — because a calendar day can be 23, 24, or 25 real hours long across a DST transition.
4. The underlying instant (the actual UTC moment the event occurs) is identical for both — that's the whole point of storing instants in UTC. What differs is the rendered wall-clock label, because each client converts the same instant into its own detected IANA zone at display time.
5. Because "today" is a civil-calendar concept that depends on which zone you're standing in — at any given instant, it can already be tomorrow in one zone and still yesterday in another. A single server-computed "today" applies one zone's answer to everyone, producing an off-by-one-day result for viewers whose local date hasn't rolled over yet, or already has.

</details>

## TL;DR

- Every time value is either an **instant** (a fixed universal moment) or **civil time** (a zone-less wall-clock reading) — classify each field before storing it.
- Store instants as **UTC** (epoch or ISO 8601 with explicit offset/`Z`). Never store an unqualified local time for something meant to be a fixed moment.
- Store civil, place-tied rules (store hours, recurring reminders) as **wall-clock value + IANA zone identifier** — resolve to an instant fresh at render/trigger time.
- An **offset is not a zone**: `-05:00` is a stale snapshot; `America/New_York` is a durable rule that already knows every past and future DST transition.
- **DST is the normal case, not an edge case** — expect spring-forward gaps (a wall-clock time that never happens) and fall-back ambiguity (a wall-clock time that happens twice).
- Do elapsed-time math ("24 hours from now") in UTC; do calendar math ("same time tomorrow") in local civil time — they diverge across DST boundaries.
- **"What day is it" has no answer until you name a zone** — a single server-side "today" is wrong for viewers on the other side of the date rollover.
- Always convert to the viewer's zone **at render time**, using platform zone-aware libraries backed by the IANA tzdb — never hand-roll offset arithmetic.
- Detect the viewer's IANA zone automatically (e.g. `Intl.DateTimeFormat().resolvedOptions().timeZone`), and allow override for cross-zone scheduling use cases.
- Test with multiple zones and dates near DST transitions — a developer testing only in their own zone will never see these bugs locally.
