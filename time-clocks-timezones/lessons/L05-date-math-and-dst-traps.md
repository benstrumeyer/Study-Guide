# Date Math and DST Traps
> Adding time to a timestamp is two completely different operations wearing the same `+` sign — one moves along a number line, the other walks a political terrain map — and every DST bug comes from using the wrong one.

**Tier:** 5/10 - Calendar Math and Recurrence | **Lesson handle:** `L05-date-math-and-dst-traps`

## Intuition

You know from Rung 4 that a *past* instant is physics (store UTC) and a *future* civil event is a promise to humans (store wall time + zone ID). This rung is about what happens when you do arithmetic on either one.

Here's the trap in one sentence: **"add 24 hours" and "add 1 day" are different operations that usually return the same answer** — usually. They agree 363 days a year in a DST-observing zone, which is exactly often enough for the wrong one to pass code review, pass your tests, ship, and then fire an alarm at the wrong hour twice a year, forever.

Think of it this way:

- **Duration arithmetic** moves along the number line of physical time. "Add 24 hours" means "add 86,400 seconds to the instant." The number line has no cliffs. It doesn't know what a Tuesday is.
- **Calendar arithmetic** walks the terrain map of civil time. "Add 1 day" means "same wall-clock time, next calendar date, *in this zone, under this zone's rulebook*." The terrain has cliffs (the DST spring-forward gap), switchbacks (the fall-back overlap), and edges of the map (January 31 + 1 month).

The rung's handle says it: *never do calendar math on a number line.* When someone writes `tomorrow = now + 86400`, they've taken a calendar question ("same time tomorrow") and answered it with number-line arithmetic. In `America/New_York`, on the night the clocks spring forward, that "9:00 AM tomorrow" lands at 10:00 AM. On the night they fall back, it lands at 8:00 AM. The user's morning meeting just moved, and no line of code changed.

Everything in this lesson — month-end weirdness, nonexistent and ambiguous local times, recurring events, users who fly across the ocean — is a variation on that one confusion.

## What's actually happening

### Two arithmetics, formally

**Duration arithmetic** operates on *instants* (or on elapsed physical time). Its inputs and outputs are points on the UTC number line from Rung 2. It is:

- **Total and unambiguous.** Every instant + every duration = exactly one instant. No exceptions, no edge cases (leap seconds aside — Rung 7's problem).
- **Zone-free.** The zone is irrelevant; you're adding seconds to a count of seconds.
- **The right tool for physical questions:** "when does this cache entry expire?", "has 30 minutes elapsed since the token was issued?", "how long did the request take?"

**Calendar arithmetic** operates on *civil datetimes in a zone*. Its unit isn't seconds — it's calendar fields: days, months, years, "the third Friday." It is:

- **Partial and sometimes ambiguous.** Some results don't exist (2:30 AM on spring-forward night; February 30). Some exist twice (1:30 AM on fall-back night). The operation needs a *resolution policy* for those cases.
- **Zone- and rulebook-dependent.** "March 8, 2:30 AM" is a fine time in `Asia/Tokyo` and a nonexistent one in `America/Denver` in a spring-forward year. The tzdb rulebook (Rung 3) decides.
- **The right tool for civil questions:** "same time tomorrow," "one month from the billing date," "every weekday at 9 AM."

The physical length of a "calendar day" in a DST zone is 23, 24, or 25 hours depending on the date. The physical length of a "calendar month" is 28–31 days. That variability is not a bug in calendar arithmetic — it *is* calendar arithmetic. The bug is pretending the units are fixed.

```mermaid
flowchart TD
    Q[I need to add time to a timestamp] --> K{What kind of question<br/>am I answering?}
    K -->|Physical: elapsed time, TTL,<br/>timeout, rate limit, expiry| D[Duration arithmetic]
    K -->|Civil: same time tomorrow,<br/>next month, every Monday 9am| C[Calendar arithmetic]
    D --> D1[Add seconds to the UTC instant.<br/>Zone irrelevant. Always exact.]
    C --> C1[Add calendar fields to the<br/>wall time IN ITS ZONE,<br/>then re-resolve to an instant]
    C1 --> C2{Does the resulting<br/>wall time exist,<br/>and only once?}
    C2 -->|Yes| OK[Done - one instant]
    C2 -->|Nonexistent - DST gap| GAP[Apply gap policy:<br/>usually shift forward<br/>by the gap length]
    C2 -->|Ambiguous - DST overlap| OVL[Apply overlap policy:<br/>usually take the<br/>earlier offset]
```

**The whole lesson in one decision: classify the question as physical or civil first, and only calendar arithmetic ever needs a gap/overlap policy.**

### Cliff one: the spring-forward gap (nonexistent times)

When a zone springs forward, the wall clock jumps — commonly from 2:00 to 3:00 (details per zone, per the tzdb rulebook). Every wall-clock reading inside that hour *never occurs* in that zone on that date. There is no instant whose local rendering is 2:30 AM.

So what should "March 8, 2:30 AM `America/Denver`" resolve to when a program constructs it? There is no correct answer — only *policies*. The common ones, which you'll find as explicit options in well-designed datetime libraries:

- **Shift forward by the gap** (most common default): 2:30 becomes 3:30. Rationale: "half an hour after the clock read 2:00" is the closest physical match to the user's intent.
- **Snap to the gap boundary**: 2:30 becomes 3:00 (the first valid instant after the gap).
- **Reject**: raise an error and force the caller to decide. Right choice for user-facing input validation ("that time doesn't exist on that date in your timezone").

What you must not accept is a library or hand-rolled routine that *silently* picks something incoherent — like producing a datetime that renders as 2:30 with the pre-gap offset, which denotes a real instant that will display as something else entirely the moment anyone formats it.

### Cliff two (really a switchback): the fall-back overlap (ambiguous times)

When the zone falls back, the wall clock repeats an hour — 1:00–2:00 happens twice, first at the daylight offset, then at the standard offset. "November 1, 1:30 AM" now names *two* distinct instants an hour apart, distinguishable only by their UTC offset.

Policies:

- **Earlier occurrence** (the first 1:30, still on daylight time) — a common library default, and usually what a human setting an alarm means.
- **Later occurrence** — sometimes right for "end of period" semantics.
- **Reject / require an explicit offset** — again, right for validation and for any high-stakes write path. This is why RFC 3339 renderings that carry the offset (`01:30:00-06:00` vs `01:30:00-07:00`) matter: the offset disambiguates.

This is the concrete reason Rung 4 told you a zoned datetime and a local datetime are different types. A local datetime in a DST zone is not always convertible to one instant. Conversion is a *function with a policy parameter*, not a cast.

### Cliff three: month-end pathologies

The calendar's fields don't compose cleanly even without DST. What is January 31 + 1 month?

- February 31 doesn't exist, so every mainstream library **clamps to the last valid day**: February 28 (or 29 in a leap year).
- Now add another month: February 28 + 1 month = March 28. But January 31 + 2 months (in one step) = March 31.

So **calendar addition is not associative**: `(date + 1 month) + 1 month ≠ date + 2 months`. It's not reversible either: March 28 − 1 month = February 28, which is not where you started. Any billing system that computes "next month's charge date" by repeatedly adding one month to the *previous computed date* will walk a January 31 anniversary down to the 28th and leave it there forever. The fix is a rule, not arithmetic: **store the anchor ("bill on the 31st, clamped to month length") and compute each occurrence from the anchor**, never from the previous occurrence. This is your first taste of the recurrence principle below: the durable thing is the *rule*, and each concrete date is derived fresh from it.

### Recurrence: "daily at 9 AM" is a rule, not a list

Now combine everything. A user in `America/New_York` schedules a standup "every weekday at 9:00 AM." What do you store?

The tempting-but-wrong design: expand it now into UTC instants — 14:00 UTC Monday, 14:00 UTC Tuesday, ... — and store the list. It's wrong twice over:

1. **DST breaks it deterministically.** 9 AM New York is 14:00 UTC in winter and 13:00 UTC in summer. A frozen UTC list is guaranteed wrong for half the year. This isn't a rare edge case; it's the *scheduled, twice-yearly* version of one.
2. **The rulebook can change under you.** Rung 3: the tzdb updates several times a year because governments change their rules, sometimes on short notice. A stored UTC instant encodes *today's* rulebook. The user's promise ("9 AM my time") doesn't change when the law does — but its UTC realization does.

The correct design, which is exactly how the iCalendar world models it (RRULE — the recurrence-rule grammar from the iCalendar standard, RFC 5545):

- **Store the rule**: start wall time, zone ID, frequency, constraints (`FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR`, 09:00, `America/New_York`), plus exceptions (skipped/moved occurrences).
- **Expand at read time**: when you need "occurrences between now and next Friday," evaluate the rule *through the current tzdb* to produce concrete instants for just that window.
- **Materialize at most a short horizon** for the job scheduler (e.g., the next occurrence, or a day ahead), and **recompute whenever the tzdb updates or the rule changes.** Materialized instants are a cache of the rule's output — disposable, never authoritative.

```mermaid
sequenceDiagram
    participant U as User (NY)
    participant S as Event store
    participant T as tzdb rules
    participant R as Reader / scheduler
    U->>S: "Standup: weekdays 09:00, America/New_York"
    S->>S: Store RULE (wall time + zone + RRULE), not UTC instants
    Note over T: Winter: NY = UTC-5
    R->>S: Occurrences for this week?
    S->>T: Resolve 09:00 New_York per date
    T-->>R: Mon-Fri 14:00 UTC
    Note over T: Spring forward: NY = UTC-4
    R->>S: Occurrences for this week?
    S->>T: Resolve 09:00 New_York per date
    T-->>R: Mon-Fri 13:00 UTC (same rule, new answer)
    Note over T: Government changes DST law, tzdb ships update
    R->>S: Occurrences after tzdb update?
    T-->>R: Still correct - rule re-evaluated under new rulebook
```

**Because the store holds the rule and the reader expands it through the current tzdb, DST transitions and even law changes never require touching stored data.**

Also inside the rule engine: recurrence expansion *itself* hits the cliffs. A "daily at 2:30 AM Denver" rule has a nonexistent occurrence on spring-forward day. Your expansion needs the same explicit gap/overlap policy as any other calendar arithmetic (shift it to 3:30? skip it? fire at the boundary?) — and it should be a documented product decision, because users will notice whichever you pick.

### Scheduling across zones and the moving user

Two remaining variations, both answered by asking *whose wall clock owns the event*:

**Cross-zone meetings.** A meeting between New York and Berlin at "9 AM New York" is owned by New York's rulebook. Berlin attendees see it *rendered* into their zone at read time. Crucially, the US and EU change their clocks on *different dates* — there are windows every year, a few weeks long, where the offset between New York and Berlin differs from its usual value. A hardcoded "Berlin = NY + 6" mapping is wrong during those windows. Store one owning zone; render for everyone else through the tzdb. (Some events have no owning zone — "the maintenance window starts at this instant" — and those are just UTC instants; that's the Rung 4 classification again.)

**The user moved.** Ben sets a "9:00 AM" workout reminder in New York, then relocates to Los Angeles. Should it fire at 9 AM LA time (6 AM by the old rule) or stay pinned to New York? There is no universally right answer — it's *intent capture*:

- A wake-up alarm follows the user: its zone is "wherever the user is," resolved at fire time.
- A "join the NY team standup" reminder is pinned: its zone is `America/New_York` no matter where Ben sits.

The design consequence: an event's zone reference is data with semantics — either a pinned zone ID or a *floating* marker meaning "the user's current zone" — and good products either ask ("You've changed timezones — keep your alarms at local time?") or pick a sensible per-feature default. What you cannot do is answer the question with arithmetic, because arithmetic doesn't know what the user meant.

> **Common misconception:** "DST bugs are a rare edge case — they only matter for two weird hours a year." Wrong on both counts. The transitions are two hours a year, but the *offset difference* they cause lasts for months: any code that assumes "NY is always UTC-5" or "add 86,400 seconds = tomorrow, same time" is wrong for roughly half of every year, plus wrong differently during the US/EU misalignment windows. And the transitions are *scheduled* — a bug that fires deterministically twice a year on a date printed in the tzdb isn't an edge case, it's an appointment you made with your pager.

## The workflow (copy this)

When any time arithmetic or scheduling feature crosses your desk:

1. **Classify the question: physical or civil?** "Has X seconds elapsed / when does this expire" → physical → duration arithmetic on instants (and per Rung 6, elapsed-time *measurement* wants the monotonic clock). "Same time tomorrow / on the 31st / every Monday" → civil → calendar arithmetic on wall time + zone ID. Write the classification in the ticket; it's the design decision.
2. **For civil math, name the owning zone.** Every calendar operation happens *in a zone*. If you can't say whose zone owns the event, you've found a requirements gap, not a coding task. Cross-zone views are renderings of the one owning zone.
3. **Use a real datetime library and pass calendar units, not seconds.** Add "1 day" / "1 month" as calendar fields via the library's zone-aware API. Grep your codebase for the smells: `86400`, `3600 * 24`, `* 24 * 60 * 60` used to mean "a day" in civil logic; any hand-rolled DST offset table; any "add 24h to get tomorrow."
4. **Choose gap and overlap policies explicitly.** For each civil-math path decide: nonexistent local time → shift forward / snap / reject; ambiguous local time → earlier / later / require offset. Prefer *reject* at user-input boundaries and an explicit documented policy in batch paths. Never rely on an unexamined library default in code that fires alarms or moves money.
5. **Store recurrences as rules; expand at read time.** Rule = start wall time + zone ID + RRULE-style pattern + exceptions. Materialize at most a short horizon of concrete instants as a cache; invalidate that cache on rule edits and tzdb updates. Anchor "monthly on the Nth" recurrences to the original anchor day with a clamp rule — never iterate from the previous occurrence.
6. **Decide the moving-user semantics per feature.** Pinned zone vs floating "user's current zone," chosen deliberately, ideally surfaced to the user when their zone changes.
7. **Test on the cliffs.** Every test suite touching civil time gets cases pinned to a DST-observing zone at: spring-forward night (the gap), fall-back night (the overlap), Jan 31 + 1 month, leap-day handling, and one date inside a US/EU offset-misalignment window. Run CI with the system zone set to something *other* than UTC at least once — code that only ever ran under UTC has never met a cliff.

## Produce the artifact

Build a small **cliff-walker test file** in your language of choice — the point is to *watch* the two arithmetics disagree, using your real datetime library (e.g., `java.time`, Python `zoneinfo` + `dateutil`, JS `Temporal`, Rust `chrono-tz`). Write and run assertions for:

1. **The 23-hour day.** Take the wall time 09:00 in `America/New_York` on the day *before* a spring-forward transition. Compute (a) instant + 24 hours as a duration, (b) wall time + 1 calendar day in the zone. Assert the two results differ by exactly one hour, and print both as RFC 3339 with offsets so you can see `-05:00` become `-04:00`.
2. **The 25-hour day.** Same experiment across a fall-back transition; assert the disagreement flips direction.
3. **The gap.** Construct the nonexistent local time (e.g., 02:30 on the spring-forward date in a US zone) and record what your library does — shifted? snapped? threw? Write the observed policy as a comment; that comment is now team documentation.
4. **The overlap.** Construct the ambiguous 01:30 on the fall-back date; resolve it both ways (earlier/later) and assert the two instants are 3600 seconds apart.
5. **Month-end.** Assert `Jan 31 + 1 month + 1 month ≠ Jan 31 + 2 months` in your library, and write the anchor-plus-clamp helper that makes a "bill on the 31st" schedule produce Mar 31 correctly.
6. **The recurrence check.** Encode "weekdays 09:00 America/New_York" as a rule and expand one winter week and one summer week; assert the UTC hours differ (14 vs 13) while the local hour stays 9.

Keep this file in your repo permanently — it doubles as a canary when you upgrade the datetime library or the tzdb data it embeds.

## Pitfalls

- **`+86400` as "tomorrow."** The signature bug of the whole rung. Correct 363 days a year in a DST zone, wrong by an hour twice a year — silently.
- **Doing civil math in UTC "to be safe."** UTC has no DST, so adding a day in UTC is well-behaved — and *wrong for civil questions*, because the user's day isn't UTC's day. Rung 4's rule was "store UTC for instants," never "compute the user's calendar in UTC."
- **Iterating recurrences from the previous occurrence.** The Jan 31 → Feb 28 → Mar 28 death-slide. Anchor and clamp instead.
- **Letting the library's gap/overlap default decide silently.** Different libraries default differently. In alarm/billing/compliance paths, an unexamined default is an unwritten product decision.
- **Hardcoding zone-pair offsets** ("Berlin = NY + 6"). Wrong during the annual windows when the two regions have switched DST but not in sync — and wrong forever after either government changes its rules.
- **Pre-expanding future events to UTC and treating that as the source of truth.** The double failure: DST breaks it seasonally, tzdb updates break it permanently. Materialized instants are cache, not truth.
- **Validating user input against "times that exist" without a zone.** "02:30" is only invalid *on a specific date in a specific zone*. Validation before zone resolution is theater.
- **Tests that only run under UTC.** They can't hit a gap or an overlap; your CI has literally never executed the branch that will page you in March.

## Terms used

- **Duration arithmetic** — adding/subtracting fixed physical time (seconds) to an instant on the UTC number line; total, exact, zone-free.
- **Calendar arithmetic** — adding/subtracting calendar fields (days, months...) to a civil datetime in a zone; result depends on the zone's rulebook and needs gap/overlap policies.
- **DST gap (spring forward)** — the skipped wall-clock interval at a forward transition; local times inside it are **nonexistent**.
- **DST overlap (fall back)** — the repeated wall-clock interval at a backward transition; local times inside it are **ambiguous** (two instants, distinguished by offset).
- **Resolution policy** — the explicit rule for mapping nonexistent/ambiguous local times to instants (shift forward, snap, earlier, later, reject).
- **Clamping** — snapping an invalid calendar field to the nearest valid value, e.g., Feb 31 → Feb 28/29.
- **RRULE** — the recurrence-rule grammar from the iCalendar standard (RFC 5545): frequency, by-day/by-month constraints, exceptions; the canonical "store the rule" format.
- **Expand at read time** — evaluating a recurrence rule through the *current* tzdb to produce concrete instants only when needed.
- **Anchor date** — the original reference date of a recurring series, from which every occurrence is computed directly (with clamping), instead of chaining from the previous occurrence.
- **Floating vs pinned zone** — whether an event's zone follows the user's current location or is fixed to a named zone ID.

## Going deeper

- **RFC 5545 (iCalendar), section on recurrence rules** — the industry's hard-won grammar for "events that repeat"; the sheer size of RRULE is a fossil record of every scheduling edge case.
- **Kleppmann, DDIA ch. 8** — situates unreliable civil time inside the broader family of things distributed systems can't trust (previewing Rungs 6–10).
- **The tz mailing list archives** (announcements of tzdb releases) — reading a few release notes makes "the rulebook changes under you" visceral: real countries, real short-notice changes.
- **Your datetime library's docs on gap/overlap resolution** — e.g., the "resolver"/"disambiguation" options in java.time's `ZonedDateTime`, Python's `fold` attribute (PEP 495), JS `Temporal`'s `disambiguation` option. Compare their defaults; they don't all agree.
- **Jon Skeet's writing on date/time API design** (Noda Time's design rationale) — the clearest articulation of why local datetime, offset datetime, and zoned datetime must be distinct types.

## Check yourself

1. A user's daily 9:00 AM reminder in `America/Chicago` is implemented as "last fire time + 86,400 seconds." Describe exactly what the user experiences in March and in November, and why.
2. Why is "store the next 365 occurrences as UTC instants" a broken design for a recurring event, even if you faithfully recompute DST when generating them? Name both failure modes.
3. What are the two pathological kinds of local time created by DST transitions, which transition creates each, and what's one reasonable resolution policy for each?
4. A subscription bills "monthly on the 31st," starting January 31. Show the dates a naive previous-occurrence+1-month loop produces for Feb–Apr, and the dates an anchor-plus-clamp rule produces.
5. Your calendar shows a weekly "NY 9 AM" meeting to a Berlin attendee by adding a fixed 6 hours. Why is this wrong even though it works most of the year?

<details><summary>Answers</summary>

1. `+86400` is duration arithmetic, so the reminder tracks the UTC number line, not Chicago's wall clock. In March (spring forward), Chicago's offset shrinks by an hour, so the reminder starts firing at **10:00 AM** local. In November (fall back) it fires at **8:00 AM** — or, if it drifted in March, it returns to 9:00. Either way, the local fire time shifts by an hour at each transition and stays wrong until the next one.
2. (a) **DST**: the wall-time-to-UTC mapping changes seasonally, and while careful generation can encode *today's* rules correctly, (b) **tzdb changes**: governments change the rules themselves, and every stored instant computed under the old rulebook becomes silently wrong. The rule ("9 AM in zone X") is the invariant; UTC instants are derived values that must be recomputed under the current rulebook — so they can only ever be a short-horizon cache, not the stored truth.
3. **Nonexistent times** (the gap), created by spring-forward — the skipped hour's wall times never occur; a reasonable policy is shifting forward by the gap length (2:30 → 3:30) or rejecting at input boundaries. **Ambiguous times** (the overlap), created by fall-back — the repeated hour's wall times occur twice; reasonable policies are "earlier occurrence" by default or requiring an explicit UTC offset.
4. Naive loop: Jan 31 → Feb 28 (clamped) → **Mar 28** → **Apr 28** — the anniversary slides permanently to the 28th. Anchor-plus-clamp: each occurrence computed from "the 31st, clamped to month length": Feb 28, **Mar 31**, **Apr 30**.
5. The offset between `America/New_York` and `Europe/Berlin` is not constant: the US and EU begin and end DST on different dates, so for a few weeks each year the difference deviates from its usual value — and a future law change in either place would break the constant permanently. The meeting has one owning zone (New York); Berlin's view must be *rendered* through the tzdb at read time, not derived by fixed arithmetic.

</details>

## TL;DR

- Two arithmetics: **duration** (add seconds to an instant; exact, zone-free) vs **calendar** (add days/months to wall time *in a zone*; needs policies). Classify the question first.
- "Add 24 hours" ≠ "add 1 day": calendar days in DST zones are 23, 24, or 25 hours long. `+86400` as "tomorrow" is the signature bug.
- Spring-forward creates **nonexistent** local times; fall-back creates **ambiguous** ones. Every civil-math path needs an explicit gap policy (shift/snap/reject) and overlap policy (earlier/later/require offset).
- Month math clamps and isn't associative: Jan 31 + 1mo + 1mo ≠ Jan 31 + 2mo. Compute recurrences from an **anchor with a clamp rule**, never from the previous occurrence.
- Recurring events are **rules** (wall time + zone ID + RRULE-style pattern), expanded through the current tzdb **at read time**; materialized UTC instants are disposable cache.
- Cross-zone events have **one owning zone**; everyone else gets a rendering. Never hardcode zone-pair offsets — regions switch DST on different dates.
- When a user changes zones, "9 AM" is a product question (pinned zone vs floating), not an arithmetic one.
- Test on the cliffs: spring-forward night, fall-back night, Jan 31 + 1 month, and a non-UTC CI run.
