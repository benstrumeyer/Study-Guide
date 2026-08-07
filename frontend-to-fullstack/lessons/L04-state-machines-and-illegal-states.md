# Booleans Lie: Modeling State, Transitions, and Overlap

> Status is not a flag, it is a state machine, and the database is where you make illegal states impossible.

**Tier:** Novice
**Lesson handle:** `state-machine`

## The system you're designing

A PM drops this in your lap: "Let people book a room. Somebody picks a room, a start time, an end time, and it's theirs. Oh, and obviously — don't let two bookings collide."

That second sentence sounds like an afterthought. It is the whole lesson. Everyone can model "a booking has a room, a time, and a person." Almost nobody, on the first try, builds a schema where the database itself refuses to let two people book the same room at overlapping times. You're going to build one today, and along the way you're going to retire the reflex — the one every frontend engineer carries in — of representing "what state is this thing in" as a handful of booleans.

## Intuition

Think about a single booking as a light with more than two settings. You did not model a traffic light as `is_red`, `is_yellow`, `is_green` — you'd never write code that turns yellow on without turning red off, because the illegal combination (all three lit, or none lit) is obviously a bug waiting to happen. Yet the instant we model server-side records instead of UI state, the same mistake creeps back in as `is_pending`, `is_confirmed`, `is_cancelled` — three independent switches standing in for one lifecycle. A lifecycle is a single position on a track, not three levers that happen to usually agree with each other.

The second half of the lesson is about a different kind of illegal state: two bookings that overlap in time for the same room. That's not a lifecycle bug, it's a set-membership bug — "is this new time range disjoint from every existing one" — and it turns out you cannot safely answer that question in application code once more than one request can ask it at the same moment. You need the database to answer it, atomically, as part of the write.

## Modeling it

### Wrong model #1: three booleans pretending to be one status

Your first instinct, coming from the frontend, is often literally translating three UI states into three columns:

```sql
-- WRONG: booleans standing in for a single lifecycle
create table bookings (
  id            uuid primary key default gen_random_uuid(),
  room_id       uuid not null references rooms(id),
  user_id       uuid not null references users(id),
  starts_at     timestamptz not null,
  ends_at       timestamptz not null,
  is_pending    boolean not null default true,
  is_confirmed  boolean not null default false,
  is_cancelled  boolean not null default false
);
```

Do the arithmetic before you do anything else. Three independent booleans give you 2³ = 8 possible combinations. How many of those are legal states of a real booking?

- `pending, not confirmed, not cancelled` — legal (just created)
- `not pending, confirmed, not cancelled` — legal (approved)
- `not pending, not confirmed, cancelled` — legal (cancelled)

That's three. The other five — `pending AND confirmed`, `confirmed AND cancelled`, all three true at once, all three false at once, `pending AND cancelled` — are nonsense a real booking should never be in. Nothing in the schema stops any of them. The table doesn't know "confirmed" and "cancelled" are mutually exclusive; it just holds three unrelated bits.

Nonsense states aren't a theoretical risk — they arrive the first time two code paths write independently, which is nearly every real system by week two. Say a `confirmBooking` handler does `UPDATE bookings SET is_confirmed = true WHERE id = $1`, and separately a `cancelBooking` handler does `UPDATE bookings SET is_cancelled = true WHERE id = $1`. Neither one clears the others — why would it, it only knows about its own flag. A booking that got confirmed on Monday and cancelled on Tuesday now sits there with `is_confirmed = true AND is_cancelled = true`. Now picture the dashboard that counts "confirmed rooms today": `SELECT count(*) FROM bookings WHERE is_confirmed = true`. It counts that row. It's cancelled. Nobody is coming. The room shows as booked in the calendar and free in the cancellation log, and the two screens now disagree with each other about a fact that should have exactly one right answer.

> **Common misconception:** "I'll just remember to clear the other flags whenever I set one." That's not a database design, that's a promise every future engineer has to keep by memory, forever, across every write path that ever touches the table — including the one-off admin script somebody runs in six months.

The fix: one column, one value, a small fixed vocabulary, enforced by the database.

```sql
create table bookings (
  id            uuid primary key default gen_random_uuid(),
  room_id       uuid not null references rooms(id),
  user_id       uuid not null references users(id),
  starts_at     timestamptz not null,
  ends_at       timestamptz not null,
  status        text not null default 'pending'
                  check (status in ('pending', 'confirmed', 'cancelled')),
  created_at    timestamptz not null default now(),
  check (ends_at > starts_at)
);
```

Now there is exactly one column that can hold exactly three values, and the database rejects a fourth. You cannot accidentally be "confirmed and cancelled" because there is nowhere in the row to write both — there is one word, and it can only be one of the three. (This is the same instinct as EF Core's `HasCheckConstraint`, but notice the shape changed too, not just the annotation — you collapsed three columns into one.)

A state machine also needs to say which moves are *legal*, which a `CHECK` constraint alone can't express (it can validate a single row's value, not "was the previous value a valid predecessor"). That responsibility lives in your service layer as an explicit transition table:

```ts
type BookingStatus = "pending" | "confirmed" | "cancelled";

const LEGAL_TRANSITIONS: Record<BookingStatus, BookingStatus[]> = {
  pending:   ["confirmed", "cancelled"],
  confirmed: ["cancelled"],
  cancelled: [], // terminal — nothing transitions out of cancelled
};

function assertLegalTransition(from: BookingStatus, to: BookingStatus) {
  if (!LEGAL_TRANSITIONS[from].includes(to)) {
    throw new IllegalTransitionError(`Cannot move booking from ${from} to ${to}`);
  }
}
```

This table is the one place in the codebase that knows the shape of the lifecycle. Every write path calls through it instead of setting `status` directly, so "confirm a cancelled booking" fails loudly in one place instead of silently everywhere.

### Wrong model #2: preventing overlap with SELECT-then-INSERT

Booking a room also has to satisfy "no two people can hold the same room for overlapping time." The instinctive way to enforce that from the service layer is to check before you write:

```ts
// WRONG: check-then-insert has a race condition
async function createBooking(roomId: string, start: Date, end: Date, userId: string) {
  const conflicts = await db.query(
    `select id from bookings
     where room_id = $1 and status != 'cancelled'
       and starts_at < $3 and ends_at > $2`,
    [roomId, start, end]
  );
  if (conflicts.rows.length > 0) {
    throw new ConflictError("Room already booked for that time");
  }
  return db.query(
    `insert into bookings (room_id, user_id, starts_at, ends_at)
     values ($1, $2, $3, $4) returning *`,
    [roomId, userId, start, end]
  );
}
```

This reads correctly and passes every test you run one request at a time. It fails the instant two people click "book" within milliseconds of each other for the same slot. Walk the interleaving:

```mermaid
sequenceDiagram
    participant A as Request A (Alice)
    participant B as Request B (Bob)
    participant DB as Database

    A->>DB: SELECT conflicts for Room 5, 2-3pm
    DB-->>A: 0 rows (empty)
    B->>DB: SELECT conflicts for Room 5, 2-3pm
    DB-->>B: 0 rows (empty, A hasn't inserted yet)
    A->>DB: INSERT booking (Room 5, 2-3pm)
    DB-->>A: success
    B->>DB: INSERT booking (Room 5, 2-3pm)
    DB-->>B: success — double-booked, nobody errored
```

Both requests ask "is the room free?" before either has written its answer, so both get "yes." This is a classic check-then-act race, and no amount of application-level carefulness fixes it, because the check and the act are two separate round trips with a gap between them that concurrent requests can land in. Wrapping the check and insert in a transaction doesn't save you either, unless you also take a lock — and the lock you actually want isn't "lock this row," it's "lock this range of time for this room," which SQL doesn't hand you for free.

### The real fix: let Postgres enforce the range itself

This is the payoff of the lesson. Postgres has a range type for timestamps (`tstzrange`) and a kind of constraint — an **exclusion constraint** — that says "no two rows in this table may both satisfy this operator against each other." You use it to say, directly, in the schema: *no two non-cancelled bookings for the same room may have overlapping time ranges.* Not "the application should check this." The database enforces it as a write-time invariant, the same category of guarantee as a `UNIQUE` constraint, just generalized from equality to overlap.

```sql
create extension if not exists btree_gist;

create table bookings (
  id          uuid primary key default gen_random_uuid(),
  room_id     uuid not null references rooms(id),
  user_id     uuid not null references users(id),
  starts_at   timestamptz not null,
  ends_at     timestamptz not null,
  during      tstzrange generated always as (tstzrange(starts_at, ends_at, '[)')) stored,
  status      text not null default 'pending'
                check (status in ('pending', 'confirmed', 'cancelled')),
  created_at  timestamptz not null default now(),
  check (ends_at > starts_at),

  exclude using gist (
    room_id with =,
    during with &&
  ) where (status != 'cancelled')
);
```

Read that `exclude` clause like a sentence: for any two rows, if their `room_id` is equal (`=`) *and* their `during` ranges overlap (`&&`), reject the write — but only consider rows whose `status` isn't `cancelled`. A cancelled booking frees the room; the constraint knows that because you told it to filter cancelled rows out of the check entirely. `btree_gist` is required because the exclusion constraint needs a GiST index to check the range overlap, and GiST needs the `btree_gist` extension to also index the plain equality column (`room_id`) inside the same index.

Now re-run Alice and Bob's race. Both requests still issue their `INSERT` concurrently. Postgres serializes the two inserts against each other at the index level, and whichever commits second gets a real database error — SQLSTATE `23P01`, exclusion violation — not a silently-wrong success. There is no window where both can believe the room is free, because neither one is *asking* "is it free" in a separate step; each one is *trying to become the fact* and the database is the referee.

> **Common misconception:** "I'll just add a unique index on `(room_id, starts_at)`." A unique index catches identical start times, not overlap — a booking from 2:00–3:00 and one from 2:30–3:30 have different `starts_at` values and would sail right through a plain unique index while still colliding for the 2:30–3:00 half hour.

This is also the moment where the EF Core bridge runs out of road: there is no LINQ or EF Core equivalent of a range exclusion constraint. That's not an oversight in this lesson — most mainstream relational tooling has no first-class concept of "reject on overlap," which is exactly why it's worth learning by hand here instead of assuming your ORM will hand it to you.

```mermaid
erDiagram
    ROOMS ||--o{ BOOKINGS : "is booked in"
    USERS ||--o{ BOOKINGS : "makes"

    ROOMS {
        uuid id PK
        text name
    }
    USERS {
        uuid id PK
        text email
    }
    BOOKINGS {
        uuid id PK
        uuid room_id FK
        uuid user_id FK
        timestamptz starts_at
        timestamptz ends_at
        tstzrange during "generated, GiST-indexed"
        text status "pending | confirmed | cancelled"
        timestamptz created_at
    }
```
*One entity, one lifecycle column, and a generated range column carrying the overlap constraint — the ER diagram doesn't show the exclusion constraint itself, but `during` is the column it's built on.*

## The flow, end to end

Trace what happens when a user drags out a 2:00–3:00 slot on Room 5 and clicks "Book."

```mermaid
sequenceDiagram
    participant U as BookingCalendar (React)
    participant API as POST /bookings (Fastify)
    participant Z as zod schema
    participant S as booking service
    participant DB as Postgres

    U->>U: optimistically render a "pending" booking block
    U->>API: POST /bookings { roomId, startsAt, endsAt }
    API->>Z: parse body
    alt endsAt <= startsAt
        Z-->>API: validation error
        API-->>U: 400 { error: "INVALID_RANGE" }
        U->>U: remove optimistic block, show inline error
    else valid shape
        Z-->>API: parsed { roomId, startsAt, endsAt }
        API->>S: createBooking(userId, roomId, startsAt, endsAt)
        S->>DB: INSERT INTO bookings (...) VALUES (...) RETURNING *
        alt exclusion violation (23P01)
            DB-->>S: error 23P01
            S-->>API: ConflictError
            API-->>U: 409 { error: "ROOM_UNAVAILABLE", roomId, range }
            U->>U: roll back optimistic block, show "someone booked this first"
        else success
            DB-->>S: booking row
            S-->>API: booking DTO
            API-->>U: 201 booking DTO
            U->>U: reconcile optimistic block with real id/status
        end
    end
```
*The exclusion constraint turns a race condition into a typed 409 the frontend already knows how to render.*

Narrate each hop, because every one of them is a decision, not a formality:

1. **Component.** `BookingCalendar` renders the drag as a booking immediately — optimistic UI, because waiting a full round trip to show the block the user just dragged would feel broken. It tags the block as `status: "pending", optimistic: true` in local state.
2. **Request.** The component calls a typed client function that POSTs `{ roomId, startsAt, endsAt }` to `/bookings`, carrying the session cookie/token that identifies the user — the server derives `userId` from that, never from the request body.
3. **Validation at the boundary.** A zod schema is the first thing that touches the body server-side: `roomId` is a UUID, `startsAt`/`endsAt` parse as valid dates, and critically, a `refine` checks `endsAt > startsAt`. This is a **400**, not a 500 — it's the client's fault, and it's cheap to check before anything touches the database.
4. **Service.** The handler doesn't build SQL itself. It calls a service function that owns the actual business rule: new bookings start `pending`, and it's the service — not the handler, not the component — that would enforce something like "you can't book more than 90 days out" if that rule existed. The service is also where you'd call `assertLegalTransition` if this were a status change rather than a creation.
5. **Query.** The service issues one parameterized `INSERT ... RETURNING *`. It does not pre-check for conflicts — the whole point of the previous section is that pre-checking is unsafe. It just tries to write, and lets the database be the single source of truth about whether the write is legal.
6. **Table.** Postgres either accepts the row (the exclusion constraint is silent when there's no overlap) or raises SQLSTATE `23P01`.
7. **Response shape.** The handler catches the Postgres error, checks the SQLSTATE code, and maps `23P01` specifically to `409 Conflict` with a typed body — `{ error: "ROOM_UNAVAILABLE", roomId, range }` — distinct from a generic `500`. This mapping is the seam between "a database detail" and "an API contract," and it's the part most tutorials skip.
8. **Render/mutate.** The component reconciles: on `201`, it swaps the optimistic block for the real one (real `id`, `status: "pending"`); on `409`, it removes the optimistic block and shows "someone booked this room for that time first" — a message a product person actually wrote, not a raw error dump.

## What's actually important here

**Expensive to reverse — spend your rigor here:**
- **The state vocabulary.** Once `status` values are baked into every query, dashboard, and downstream integration, adding a fourth state (say, `no_show`) or renaming one is a migration touching every consumer, not a local edit.
- **The overlap constraint's shape.** Whether overlap is enforced by the database or "trusted to the application" determines whether double-booking is *structurally impossible* or merely *unlikely*. Retrofitting an exclusion constraint onto a table that already has silent overlapping rows in production means cleaning up bad data before you can even add the constraint.
- **The error contract.** Once the frontend is written against `409 ROOM_UNAVAILABLE`, changing what error code or shape a conflict produces breaks every client that handles it — including any mobile app or third-party integration you don't control.

**Cheap to change — don't burn rigor here:**
- **Where the transition table lives in code.** Whether `LEGAL_TRANSITIONS` is a plain object, a small state-machine library, or a switch statement is a refactor, not a redesign — the *concept* of naming legal edges explicitly is what matters, not its syntax.
- **Fastify vs Express**, the ORM/query-builder choice, folder layout — none of these change what the database enforces or what the API promises.

A senior engineer reviewing this system spends their attention on "can two non-cancelled bookings for the same room ever overlap in the data" and "is `status` ever settable to a value outside the three we named" — and would wave off a debate about which HTTP framework renders the route.

## The workflow (copy this)

1. **Name the lifecycle before you touch SQL.** List every state a row can legally be in, and for each pair, whether a transition between them is legal. Draw it if it helps — three states is small enough to hold in your head, ten states is not.
2. **Collapse it to one column.** One `text`/enum column with a `CHECK` (or a native enum type) holding exactly the legal values. If you're reaching for a second boolean to modify the meaning of the first, you're modeling two lifecycles glued together — split them or collapse them, don't let them coexist as independent flags.
3. **Ask what invariant must hold across rows, not just within one row.** "No overlap for the same room" is a cross-row invariant. A `CHECK` constraint can't see other rows; an exclusion constraint (or a unique constraint, for the equality case) can.
4. **Push the cross-row invariant into the database**, not the service layer, whenever two writers could plausibly race. If you can't picture two requests landing within the same millisecond, you're wrong less often than you think — traffic, retries, and double-clicks all produce exactly this.
5. **Map database rejection to a typed API error**, deliberately, at the handler boundary — don't let a raw Postgres error code leak to the client, and don't swallow it into a generic 500 either.
6. **Let the frontend render the specific failure**, not a fallback "something went wrong" — the whole reason you modeled the conflict precisely server-side is so the client can be precise too.

## Produce the artifact

Design a **library hold system**: users place a hold on a specific physical copy of a book, holds expire after 3 days if not picked up, and a copy can only be held (or checked out) by one person at a time.

- Write the DDL for `holds`, including the status vocabulary you choose and the constraint that prevents two active holds on the same copy.
- Decide: is "expired" a status a background job writes, or a fact you compute from `created_at + interval '3 days' < now()` at read time? Justify your choice — what does each cost you?
- Write the transition table in TypeScript, the way `LEGAL_TRANSITIONS` was written above, for whatever states you chose.
- Walk one concurrency scenario by hand — two people tapping "place hold" on the same copy at the same instant — and show, at the SQL level, why your constraint makes exactly one of them succeed.

## Pitfalls

- **Adding a new boolean instead of a new state.** The moment you catch yourself writing `is_expired` next to an existing `status` column, stop — that's a fourth state trying to happen outside the vocabulary that's supposed to hold all of them.
- **A `CHECK` constraint on `status` without a transition table.** The `CHECK` only stops garbage values from being stored; it says nothing about whether `cancelled -> confirmed` should be allowed. You need both: the column constraint for valid *values*, the service-layer table for valid *moves*.
- **Trusting `SELECT`-then-`INSERT` because it "worked in testing."** Race conditions don't show up until concurrent load does, which is exactly the environment your local dev loop never produces.
- **Forgetting to exclude terminal/inactive states from the exclusion constraint.** If you don't filter out `cancelled` rows in the `WHERE` clause of the `EXCLUDE`, a cancelled booking still blocks the room forever — the room never frees up.
- **Not indexing what the exclusion constraint needs.** The GiST index the constraint builds *is* the performance path for "find bookings overlapping this range" queries too — don't also hand-roll a separate range query without checking whether the constraint's index already serves it.
- **Letting the raw Postgres error code reach the client.** `error: "duplicate key value violates exclusion constraint..."` is an implementation detail, not an API contract — always translate it.

## Terms used

state machine, illegal state, CHECK constraint, exclusion constraint, GiST index, range type, transition table, transaction boundary, ownership predicate (implicit via `room_id`), validation at the boundary, DTO, response shape, optimistic update, reconciliation, race condition (check-then-act)

## Going deeper

- [data-modeling — Rung 8: Transactions, Isolation, and the Anomalies](../../data-modeling/_index.md) — this lesson's race condition *is* a concrete instance of the check-then-act problem that rung formalizes with isolation levels and write skew; read it once you want the vocabulary for "why a transaction alone doesn't save you here."
- [postgresql — 8. Transactions, Isolation, and Concurrency Control](../../postgresql/_index.md) — for the mechanics under the hood: how Postgres actually detects the exclusion violation, what MVCC has to do with two concurrent inserts, and how `SERIALIZABLE` compares to the exclusion-constraint approach used here.
- [postgresql — 6. Indexing Strategy](../../postgresql/_index.md) — GiST is one of several index types that guide covers; go there to understand when GiST beats a plain B-tree beyond just exclusion constraints (full-text, geometric, and array data all lean on it too).
- [rest](../../rest/_index.md) — for the deeper treatment of mapping domain errors (like a 23P01) to HTTP status codes and typed error envelopes, beyond the one example worked here.
- [backend](../../backend/_index.md) — if "validation at the boundary" or "service layer" as terms felt unfamiliar, this ground-up ladder builds those concepts from the request/response cycle up.

## Check yourself

<details>
<summary>1. Why do three independent booleans (`is_pending`, `is_confirmed`, `is_cancelled`) fail to model a three-state lifecycle, even though there really are only three states?</summary>

Three independent booleans have 2³ = 8 possible combinations, but only 3 correspond to real states. Nothing in the schema prevents the other 5 (like both `is_confirmed` and `is_cancelled` being true) — that requires every write path to remember to clear the other flags, a discipline the database itself never enforces.
</details>

<details>
<summary>2. Why does a SELECT-then-INSERT conflict check fail under concurrency even inside a transaction?</summary>

Two concurrent transactions can each run their SELECT before either has committed its INSERT, so both see "no conflict" and both proceed to insert. Wrapping it in a transaction doesn't create a lock on the *absence* of a row — you'd need an explicit lock (or a database-enforced constraint) covering the range being checked, which plain read-then-write doesn't provide.
</details>

<details>
<summary>3. What does the WHERE clause on the exclusion constraint (`where (status != 'cancelled')`) actually buy you, and what breaks if you omit it?</summary>

It tells Postgres to only consider active (non-cancelled) bookings when checking for overlap, so a cancelled booking correctly frees up the room. Omit it and a cancelled booking still counts as occupying its time range forever — nobody could ever book that room for that slot again, even though it's free.
</details>

<details>
<summary>4. Why is `23P01` mapped to a 409 rather than a 500 in the handler?</summary>

A 500 implies the server is broken; a 409 tells the client the request itself conflicts with existing state — which is exactly what happened: two valid requests raced and one lost legitimately. Treating it as a 500 would hide a normal, expected outcome (someone else booked first) behind a generic server-error message the frontend can't act on specifically.
</details>

<details>
<summary>5. Between "the state vocabulary" and "which HTTP framework renders the route," which is expensive to reverse and why?</summary>

The state vocabulary is expensive: once `status` values are relied on by queries, dashboards, and any external integration, changing or adding to them requires a coordinated migration across every consumer. The HTTP framework is cheap: swapping Fastify for Express changes how a route is wired, not what the database enforces or what the API promises, so it's a local, low-stakes refactor.
</details>

## TL;DR

A `status` column is a single position on a track, not a pile of independent flags — collapse booleans into one constrained value plus an explicit transition table naming legal moves, and let a database-level exclusion constraint (not a service-layer check) make overlapping bookings physically impossible, because check-then-act races are a promise application code can't keep under concurrency. Trace the whole path from an optimistic UI block through a typed 400/409 and back, because the database's rejection is the API's contract, not an implementation detail to hide.

---

Previous: [L03 — The Join Table Is a Noun: Many-to-Many and Its Hidden Attributes](./L03-many-to-many-is-an-entity.md)
Next: [L05 — Identity Is a Model: Users, Membership, and Where Permission Lives](./L05-identity-and-permission-shape.md)
