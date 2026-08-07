# Storing Timestamps Correctly

> Past events are physical instants — store them as UTC. Future civil events are promises made in local time — store the wall time plus the zone ID, because the rulebook can change before the event arrives.

**Tier:** 4/10 - Storing Time Correctly | **Lesson handle:** `L04-storing-timestamps-correctly`

## Intuition

You already know from the previous rungs that a timestamp is a number wearing a costume (L01), that UTC is the reference scale everyone converts through (L02), and that a timezone is a rulebook written by politicians who edit it several times a year (L03). This rung is where those three ideas collide into a single practical question: **when your application needs to remember a time, what exactly do you write to disk?**

The reflexive answer most engineers carry around is "always store UTC." It's a good reflex — for about 90% of cases. It's the right answer for everything that has *already happened*: a login, a payment, a log line, a sensor reading. Those are physical instants. The universe stamped them once, the stamp will never change, and UTC is the cleanest costume-free way to record them.

But there's a category where "always store UTC" is a quiet, delayed-fuse bug: **events in the future that are defined in civil time.** A meeting at "9:00 AM in New York on March 15th next year." A pharmacy reminder at "8:00 PM local." A recurring standup "every weekday at 10:00 in Berlin." These are not physical instants. They are *promises to humans*, phrased in the language of wall clocks and legal time. If you eagerly convert "9:00 AM New York, March 15 next year" into a UTC instant today and store only that number, you have frozen today's guess about a rulebook that politicians are allowed to edit between now and March. If the US changes its DST rules — something legislatures genuinely propose and occasionally pass — your stored UTC instant now renders as 8:00 AM or 10:00 AM local, and your user misses their meeting. The instant didn't drift. **The meaning of the promise did**, and you stored the wrong half.

So the intuition for this whole lesson is one sentence:

**Past events are physics — store UTC. Future events are promises — store the wall time and the zone ID, and convert to an instant as late as possible.**

Everything else in this rung — the representation menu, database column types, API serialization — is machinery for honoring that sentence.

## What's actually happening

### Two directions of conversion, two failure modes

Recall the pipeline from L02: an **instant** (a point on the universal timeline, e.g. epoch milliseconds or a UTC datetime) can be rendered into a **civil datetime** (a wall-clock reading in some zone) by applying the tzdb rulebook, and a civil datetime plus a zone can be resolved back into an instant.

The critical asymmetry:

- **Instant → civil** for a *past* moment is stable-ish. The tzdb records history, and while historical corrections happen (the tzdb does occasionally revise pre-1970 and even more recent history for some zones), for practical purposes a past instant renders the same way tomorrow as it does today.
- **Civil → instant** for a *future* moment is a *prediction*. It bakes in the assumption that the zone's rules on that future date will be what today's tzdb says they will be. Governments break this assumption regularly — with lead times sometimes measured in weeks. (Rung 3 covered why: DST adoption/abolition, offset changes, new zones.)

Storing a future event as a UTC instant is doing the civil → instant conversion *at write time* and throwing away the inputs. If the rulebook changes, you can't redo the conversion — you kept the answer and discarded the question. Storing wall time + zone ID keeps the question, and you redo the conversion at read time with the freshest rulebook.

There's a subtle corollary: for a future civil event, the *derived* UTC instant is a cache. Like any cache, it's fine to keep one (for indexing, for "what fires in the next hour" queries) as long as you (a) treat the local-time + zone pair as the source of truth and (b) invalidate/recompute the cached instant when the tzdb updates.

### The representation menu

Modern date-time libraries (java.time, the JS Temporal API, NodaTime, Python's zoneinfo-aware datetime) converge on roughly the same set of types, because there are roughly this many distinct *questions* a time value can answer. Learn the menu once and you can order correctly anywhere:

| Representation | Example | Question it answers | Store it when |
|---|---|---|---|
| **Instant** | `2026-07-13T14:32:07.123Z` / epoch millis | "When did this happen, on the universal timeline?" | The event already happened, or it's machine-scheduled with no civil meaning (e.g. "retry in 30s") |
| **Offset datetime** | `2026-07-13T10:32:07-04:00` | "When did this happen, *and* what did the local clock read?" | You need the instant plus a record of local rendering (audit trails, legal documents, email headers) |
| **Zoned datetime** | `2026-07-13T10:32:07 [America/New_York]` | "This wall-clock reading, under this rulebook" | Future civil events — this is the promise-keeping type |
| **Local datetime** (no zone, no offset) | `2026-07-13T10:32:07` | "This wall-clock reading, zone deliberately unspecified" | Rare: things true in *whichever* zone the observer is in (an alarm clock that should ring at 07:00 wherever the phone travels) |
| **Local date** | `2026-07-13` | "This calendar day" | Birthdays, holidays, due dates — things that are *days*, not instants |
| **Time of day** | `09:00` | "This wall-clock time, any day" | Recurring rules ("daily at 9"), business hours |
| **Duration** | `PT90M` (90 minutes) | "How long?" | Elapsed physical time; meeting lengths; timeouts |

Two menu items deserve a spotlight because they're the ones people mangle:

**The offset datetime is not a zoned datetime.** `-04:00` is a snapshot; `America/New_York` is the rulebook (L03's handle). An offset tells you how to convert *this one* reading to UTC; it cannot tell you what the offset will be next week. For a future event, storing `2027-03-15T09:00:00-04:00` is exactly as broken as storing UTC — you've frozen the offset prediction. You need the zone *identifier*.

**A date is not a midnight instant.** A birthday is `1990-06-05`, not `1990-06-05T00:00:00Z`. The moment you coerce a date into an instant, you've picked a zone (implicitly UTC), and users west of Greenwich will see the previous day. This single coercion — date-as-midnight-UTC round-tripped through a viewer's local zone — is plausibly the most common date bug in consumer software: the birthday that displays one day early, the invoice dated "yesterday."

> **Common misconception:** "Storing UTC everywhere is the professional best practice, full stop." Storing UTC is the best practice *for instants* — things that happened, or machine deadlines with no civil meaning. For future civil-time events it is precisely the wrong call, because it silently converts a promise ("9 AM New York time") into a prediction ("whatever UTC instant that maps to under today's rulebook") and discards the information needed to re-make the prediction when the rules change. The pros don't store UTC everywhere; they store UTC for the past and (wall time + zone ID) for the civil future.

### Why the exception exists: a concrete walkthrough

Say today (July 2026) a user in Santiago, Chile books a dentist appointment for 10:00 AM local on a date six months out. Chile has a history of moving its DST transition dates on short notice — it's one of the canonical examples in tzdb discussions of a zone whose future rules are genuinely unstable.

- **Naive path:** at booking time you compute the UTC instant using today's tzdb and store `appointment_utc`. Chile's government later shifts the DST changeover so that on the appointment date the offset is different from what today's tzdb predicted. Your stored instant now renders as 9:00 AM or 11:00 AM local. The dentist's front desk operates on wall clocks. The patient shows up per the confirmation email; the calendar says otherwise; somebody's angry.
- **Correct path:** you store `wall_time = 10:00`, `date = <the date>`, `zone = America/Santiago`. Your servers pick up tzdb updates as part of routine patching. At read/notification/scheduling time you resolve the wall time against the *current* rulebook. The government's edit changes which UTC instant fires — which is exactly what everyone at the dentist's office expects, because the appointment was always "10 AM on the wall clock," not "this particular point on the universal timeline."

The deep point: for civil events, **the local time is the invariant and the UTC instant is derived**. For physical events, it's the reverse. Storage should always hold the invariant and derive the rest.

### Database column types: where good intentions go to die

The representation menu is clean in a good library; databases muddy it, and PostgreSQL's naming is the classic trap:

- **`timestamp without time zone` (aka `timestamp`)** stores a bare local datetime — a wall-clock reading with no zone and no offset. It does no conversion. It's the SQL spelling of "local datetime" in the menu above: occasionally exactly what you want (the wall-time half of a future civil event), usually a bug when people use it thinking it's an instant.
- **`timestamp with time zone` (aka `timestamptz`)** — despite the name — does **not** store a timezone. It normalizes the input to UTC using the session's timezone setting, stores the UTC instant, and converts back out on read according to the session timezone. It is the instant type. No zone ID survives the round trip.

So in PostgreSQL: `timestamptz` = instant (use for past events); `timestamp` = local datetime (use, paired with a separate `zone_id text` column, for future civil events). The name suggests the opposite of the truth, and the misreading is so common that "timestamptz does not store a timezone" is practically a rite-of-passage lesson.

Other engines have their own sharp edges — MySQL's `TIMESTAMP` does a UTC conversion and historically had range limits that its `DATETIME` doesn't; SQL Server's `datetimeoffset` stores an offset (snapshot!) not a zone; SQLite has no native datetime type at all, just conventions over text/int columns. The engine-independent rules that keep you safe:

1. **Instants:** use the engine's UTC-normalizing type (`timestamptz` in Postgres) or store epoch milliseconds in an integer column. Either is unambiguous.
2. **Future civil events:** two columns — a bare local datetime (or date + time-of-day) and a zone ID string (`America/New_York`). Optionally a third, derived/cached UTC instant column for indexing, recomputed on tzdb updates.
3. **Never** rely on the database session/server timezone for meaning. Set sessions to UTC and treat any implicit conversion the engine performs as a hazard to be neutralized, not a feature.
4. **Dates are `date` columns.** Resist every ORM's attempt to inflate them into midnight instants.

### Serialization at API boundaries

Inside one process, your library's types keep you honest. Meaning is lost at the *boundaries* — JSON bodies, message queues, CSV exports — where everything degrades to strings and numbers. Habits that prevent the loss:

- **For instants:** RFC 3339 with `Z` or explicit offset (`2026-07-13T14:32:07Z`) if humans might read it; epoch milliseconds if only machines will. Both are fine; pick one per API and be consistent. RFC 3339's virtues: lexicographic sort matches chronological sort (for a fixed offset), it's self-describing, and it's unambiguous about the offset. Epoch millis' virtues: compact, no parsing ambiguity, no format zoo. (L02 covered spotting seconds vs millis by magnitude — a 13-digit number is millis in the current era, 10 digits is seconds. Mislabeling one as the other puts you off by a factor of 1000, i.e. dates in 1970 or the year ~56000.)
- **Never emit a bare local datetime (`2026-07-13T14:32:07`, no suffix) for an instant.** Every consumer will guess a zone, and they'll guess differently. Bare local datetimes are only legitimate when the field *means* a local datetime — and then the field name should scream it (`local_start_time`) and the zone should ride alongside (`"zone": "America/Denver"`).
- **For future civil events over the wire:** send the pair — `{"start_local": "2027-03-15T09:00:00", "zone": "America/New_York"}` — not a pre-resolved instant. The consumer needs the promise, not your prediction.
- **Beware ISO 8601 vs RFC 3339 edge cases:** ISO 8601 is a sprawling standard permitting things like `2026-07-13T14:32` (no seconds), week dates, and comma decimal separators; RFC 3339 is the tight internet profile. Say "RFC 3339" in your API docs and validate accordingly.
- **JavaScript-specific hazard:** `JSON.stringify(new Date())` emits UTC (good), but `new Date("2026-07-13")` parses as UTC midnight while `new Date("2026-07-13T00:00")` parses as *local* — a legendarily inconsistent corner of the language. Don't let `Date` touch date-only strings; use Temporal or a library.

### The decision rule, as a picture

```mermaid
flowchart TD
    A[I need to store a time value] --> B{Has it already happened,\nor is it a pure machine deadline?}
    B -- Yes --> C[Store an INSTANT\nUTC: timestamptz or epoch millis]
    B -- No: it's in the future --> D{Is it defined in civil time?\n'9 AM in New York' vs\n'30 seconds from now'}
    D -- Machine time\n(retry, TTL, lease) --> C
    D -- Civil time --> E{Anchored to ONE place's rules,\nor to wherever the user is?}
    E -- One place --> F[Store LOCAL DATETIME + ZONE ID\nresolve to instant at read time\noptionally cache derived UTC]
    E -- Floating with the user --> G[Store LOCAL DATETIME only\nresolve against user's current zone]
    A --> H{Is it a day, not a moment?\nbirthday, due date, holiday}
    H -- Yes --> I[Store a DATE\nnever midnight-UTC]
    A --> J{Is it a length of time?}
    J -- Yes --> K[Store a DURATION\nseconds/millis integer or ISO 8601 duration]
```

**The whole rung in one decision tree: past/machine time → UTC instant; future civil time → wall time + zone; days → dates; lengths → durations.**

### What goes wrong when the rule is violated

```mermaid
sequenceDiagram
    participant U as User (Santiago)
    participant App as Booking service
    participant DB as Database
    participant Gov as Chilean government
    participant N as Notifier (6 months later)

    U->>App: Book "10:00 AM local, Jan 12"
    App->>App: Convert to UTC with TODAY'S tzdb
    App->>DB: store appointment_utc = 13:00Z
    Note over App,DB: The question (10:00 + America/Santiago)<br/>is discarded, only the answer is kept
    Gov->>Gov: Moves DST transition date (tzdb updates)
    N->>DB: read appointment_utc = 13:00Z
    N->>U: "Your appointment is at 9:00 AM"
    Note over U: Wall clocks at the dentist still say 10:00.\nThe stored instant is now the wrong answer\nto a question nobody kept.
```

**Eagerly converting a future civil time to UTC freezes today's rulebook prediction — when politicians edit the rulebook, your stored instant silently means the wrong wall time.**

## The workflow (copy this)

When adding any time field to a schema or API, run this checklist:

1. **Classify the value.** Ask, in order: (a) already happened / pure machine deadline? → *instant*. (b) future event phrased in civil time? → *zoned local datetime*. (c) a day rather than a moment? → *date*. (d) a length? → *duration*. (e) a recurring rule? → that's rung 5, but the storage principle previews here: store the *rule* (time-of-day + zone + recurrence), never the expanded instants as truth.
2. **Pick the column shape.**
   - Instant → `timestamptz` (Postgres) or `BIGINT` epoch millis. Name it with a suffix that states the kind: `created_at`, `paid_at_utc`, `expires_at_ms`.
   - Future civil → two columns: `starts_at_local TIMESTAMP` (no tz) + `zone_id TEXT` holding an IANA identifier. Validate `zone_id` against the tzdb at write time — reject garbage like `EST` or `GMT+5` (those are ambiguous abbreviations/snapshots, not rulebook names).
   - Date → `DATE`. Duration → integer seconds/millis with unit in the name (`duration_secs`).
3. **Add the derived-instant cache only if you need it** (indexing "what fires soon", sorting mixed-zone events). Mark it derived in the schema comment, and write the recompute job *in the same PR* that adds the column — a cache with no invalidation story is a bug on a timer. Trigger recompute on tzdb package updates.
4. **Fix the boundaries.** API docs say RFC 3339 for instants (require the offset/`Z`; reject bare local strings in instant fields). Future-civil endpoints carry `{local, zone}` pairs. Set DB sessions and server processes to UTC so no implicit conversion has anything interesting to do.
5. **Resolve late.** Convert civil → instant at the last responsible moment: when scheduling the next notification tick, when rendering a calendar view — not at write time. Handle the two resolution edge cases from L03: a wall time that *doesn't exist* on that date (spring-forward gap) or exists *twice* (fall-back overlap). Libraries offer explicit strategies (shift forward, pick earlier/later offset); choose one deliberately and test it. Rung 5 goes deeper.
6. **Write the two regression tests that catch 90% of violations:**
   - Render a stored date-only value (birthday) for a user in a UTC-13-ish or UTC+13-ish zone and assert the day doesn't shift.
   - Create a future event at a wall time near a DST transition in a volatile zone, simulate a rule change (or just assert the source of truth is `{local, zone}` and the UTC field is derived), and assert the wall time survives.

## Produce the artifact

Design the storage for a small scheduling product and defend each choice. Produce a schema + one-paragraph rationale per field, covering all rows of this table:

| Requirement | Your column(s) | Kind from the menu |
|---|---|---|
| When the booking row was created | ? | ? |
| When the payment cleared | ? | ? |
| A one-off appointment "10:00 AM, March 15 2027, America/Santiago" | ? | ? |
| The customer's birthday (for a discount email) | ? | ? |
| Appointment length (90 minutes) | ? | ? |
| "Send reminder 24 hours before" | ? | ? |
| Efficient query: "all appointments starting in the next 15 minutes, any zone" | ? | ? |

A strong answer stores `created_at` / `paid_at` as `timestamptz`; the appointment as `local datetime + zone_id` with a derived, recomputable `starts_at_utc` for the range query; the birthday as `DATE`; the length as `duration_secs INTEGER`; and represents the reminder as an offset from the *resolved* start instant (recomputed if the start resolves differently after a tzdb update). Bonus points for writing the schema comment on `starts_at_utc` that says "DERIVED — recompute on tzdb update; source of truth is (starts_at_local, zone_id)."

Then break your own design: write down what happens if (a) Chile changes its DST dates before March 2027, and (b) a user's birthday is rendered by a client in `Pacific/Auckland`. If your schema survives both on paper, you've internalized the rung.

## Pitfalls

- **Storing future civil events as UTC instants.** The headline pitfall of the rung. Symptom: calendar/reminder apps that go wrong by exactly one hour for some users after a government changes DST rules or a tzdb update lands.
- **Believing `timestamptz` stores a timezone.** It stores a UTC instant; the zone in the name refers to conversion behavior, not stored data. If you need the zone, you need another column.
- **Storing an offset when you needed a zone.** `-04:00` and `America/New_York` agree today and diverge at the next DST transition. `datetimeoffset` columns and RFC 3339 strings with offsets preserve the *snapshot*, not the *rulebook*. Fine for past instants, wrong for future civil events.
- **Dates coerced to midnight instants.** `1990-06-05` stored or transmitted as `1990-06-05T00:00:00Z` displays as June 4th for a good chunk of the planet. Dates are dates.
- **Bare local datetimes in instant fields.** A JSON field containing `2026-07-13T14:32:07` with no `Z`/offset forces every consumer to guess. Some will guess UTC, some the server's zone, some the user's. All confidently.
- **Trusting the session/server timezone.** Meaning that depends on a `SET timezone` statement or a box's `/etc/localtime` is meaning that changes when ops re-images the server. Pin everything to UTC and explicit zone IDs.
- **Storing zone *abbreviations*.** `CST` means China Standard Time, Central Standard Time (US), and Cuba Standard Time. Abbreviations are display artifacts; only `Region/City` IANA identifiers are storage-grade.
- **A derived UTC column with no recompute job.** The cache goes stale the first time the tzdb updates, and now you have *both* failure modes: a wrong instant *and* a false sense of having stored the local time correctly.
- **Mixing epoch seconds and milliseconds across a boundary.** Off-by-1000x: timestamps land in January 1970 or tens of thousands of years out. Put the unit in the field name (`_ms`, `_secs`).
- **Assuming the user's zone never changes.** People move. If an event is anchored to a place (a dentist's office), store the *place's* zone. If it floats with the person (a medication reminder), store the local time only and resolve against the user's current zone — and know which of the two you meant. (Rung 5 develops this.)

## Terms used

- **Instant** — a point on the universal timeline, independent of any calendar or zone; typically represented as UTC or epoch millis. (L01, L02)
- **Civil time** — the legally/socially defined local time of a place; wall-clock time. (L03)
- **Zone ID / IANA identifier** — a `Region/City` key like `America/New_York` naming a rulebook of offset rules and their history in the tzdb. (L03)
- **Offset** — a fixed difference from UTC like `-04:00`; a snapshot of a zone's rules at one moment. (L02, L03)
- **Local datetime** — a wall-clock reading with no zone or offset attached; meaningless as an instant until paired with a zone.
- **Zoned datetime** — a local datetime paired with a zone ID; resolvable to an instant under the current rulebook.
- **Epoch milliseconds** — count of milliseconds since 1970-01-01T00:00:00Z. (L02)
- **RFC 3339** — the strict internet profile of ISO 8601 used for timestamps in APIs. (L02)
- **tzdb (IANA time zone database)** — the maintained dataset of every zone's rules and history; updated several times a year. (L03)
- **`timestamptz` / `timestamp`** — PostgreSQL's instant-normalizing and bare-local-datetime column types, respectively; the names mislead.
- **Derived/cached instant** — a UTC instant computed from (local, zone) for query convenience; must be recomputed when the tzdb changes.
- **DST gap / overlap** — the skipped and repeated local hours at DST transitions, which make some local datetimes nonexistent or ambiguous. (L03; resolution strategies in L05)

## Going deeper

- **Kleppmann, *Designing Data-Intensive Applications*, ch. 8** — the canonical treatment of why timestamps can't be trusted for ordering across machines; this rung's storage discipline is the application-layer sibling of that argument.
- **The IANA tzdb documentation and `theory.html`** — Paul Eggert's notes on what the database does and doesn't promise, including the instability of future rules.
- **Jon Skeet's blog writing on date/time** (the NodaTime design rationale) — the clearest articulation anywhere of the representation menu and why "just use UTC" fails for future events.
- **The JS Temporal API documentation** — a modern, menu-faithful type system (Instant, ZonedDateTime, PlainDate, PlainTime, Duration); reading its cookbook is a masterclass in classification even if you don't write JavaScript.
- **PostgreSQL docs, "Date/Time Types"** — read the `timestamptz` section slowly; the behavior-vs-name gap is instructive.
- Next rungs: **L05** takes the (local, zone) values you now store correctly and does *arithmetic* on them — where DST gaps, month-end pathologies, and recurrence rules live. **L06** descends into the machine to meet the clocks that produce your instants in the first place.

## Check yourself

1. Your product stores every timestamp as UTC, including next year's calendar events. What specific real-world occurrence turns this into a user-visible bug, and what exactly should have been stored instead?
2. What does PostgreSQL's `timestamp with time zone` actually store, and what does it not store despite the name?
3. Why is storing `2027-03-15T09:00:00-04:00` for a future New York meeting just as broken as storing the UTC instant? What's the difference between `-04:00` and `America/New_York`?
4. A user born on June 5th sees "June 4" on their profile when traveling. Walk the exact chain of representation mistakes that produces this.
5. You add a derived `starts_at_utc` column for fast range queries on future events. What two obligations come with it?

<details><summary>Answers</summary>

1. A government changes the zone's rules (moves/abolishes/adopts DST, shifts its offset) between write time and the event; the stored UTC instant now maps to a different wall time than the one the user was promised. Should have stored the local wall time + IANA zone ID as source of truth, resolving to an instant at read/scheduling time with the current tzdb.
2. It stores a UTC instant (the input is normalized to UTC using the session timezone, and converted back out on read). It does not store any timezone or offset — no zone information survives the round trip; if you need the zone, add a separate column.
3. The offset is a snapshot of the rules at one moment, not the rulebook. If DST rules change before March 2027, `-04:00` is the wrong offset for that date, and resolving with it yields the wrong instant/wall-time pairing — the same frozen-prediction failure as storing UTC. `America/New_York` names the rulebook, so resolution can use whatever the rules actually are on that date.
4. The birthday (a date) was coerced into an instant — typically midnight UTC (`1990-06-05T00:00:00Z`). A client then rendered that instant in the viewer's zone; anywhere west of UTC, midnight UTC is still the previous local day, so it displays June 4. The fix is storing and transmitting it as a plain date, never as an instant.
5. (a) It must be documented and treated as derived — the (local datetime, zone ID) pair remains the source of truth; (b) it must be recomputed whenever the tzdb updates (and arguably whenever the row's local/zone fields change), otherwise it silently reverts to the frozen-prediction bug.

</details>

## TL;DR

- Two directions of conversion: instant→civil for the past is stable; civil→instant for the future is a *prediction* against a rulebook politicians can edit.
- **Past events and machine deadlines: store UTC instants** (`timestamptz` or epoch millis).
- **Future civil events: store local wall time + IANA zone ID**; resolve to an instant as late as possible.
- A derived UTC column for future events is a cache — fine, but source of truth stays (local, zone), and you must recompute on tzdb updates.
- Offsets (`-04:00`) are snapshots; zone IDs (`America/New_York`) are rulebooks. Never store an offset where the future is involved. Never store abbreviations (`CST`) at all.
- Postgres `timestamptz` stores an instant, not a timezone; `timestamp` is a bare local datetime. The names lie.
- Dates are dates (`DATE` column, `YYYY-MM-DD` on the wire) — coercing to midnight UTC shifts the day for half the planet.
- At API boundaries: RFC 3339 with explicit `Z`/offset (or epoch millis) for instants; `{local, zone}` pairs for future civil events; never bare local strings in instant fields.
- Pin servers and DB sessions to UTC so implicit conversions have nothing to do; put units in field names (`_ms`, `_secs`).
- One sentence to keep: **past events are physics — store UTC; future events are promises to humans — store the zone and the wall time.**
