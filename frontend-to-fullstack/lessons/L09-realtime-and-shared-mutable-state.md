# Many Writers, One Truth: Realtime and Shared Mutable State

> The moment two people write the same row, ordering becomes part of your data model and last-write-wins becomes a bug you shipped.

**Tier:** Expert
**Lesson handle:** the socket is easy; the row that two people touch at once is the whole problem

## The system you're designing

The PM says: "the board should update live for everyone, like a shared whiteboard." A kanban board — columns, cards, drag a card between columns or reorder it within a column — and now three, five, twelve people have it open at once, dragging cards at the same moment. The ask sounds like a transport problem: "make it push instead of poll." It is not. WebSockets (or Socket.IO on top of them) will move the bytes instantly and correctly. What breaks is the *data model* underneath — because for the first time in this guide, you cannot assume one writer at a time.

Every lesson before this one modeled a system where requests arrive, get handled, and mostly don't collide in the same instant on the same row. This lesson is the first where collision is the normal case, not the edge case.

## Intuition

Think about two people editing the same physical whiteboard with dry-erase markers. If they're each writing on different cards, no problem — their hands never cross. The trouble starts the moment they both reach for the *same* card, or both try to write in the same open slot in a column. On a real whiteboard, your eyes and a half-second of "oh, sorry, go ahead" resolve it. On a server, there are no eyes and no half-second — there's a network, and two requests that both believe they're the only one touching that card.

The naive frontend-engineer instinct is: send the whole board state whenever something changes, and whoever's request lands last wins. That is exactly what a shared document *feels* like from inside a browser tab — you have "the board" as one object in memory, so you ship "the board." The bug this produces isn't a crash or an error toast. It's a silent one: someone's edit simply isn't there anymore, and nothing on screen ever says so.

> **Common misconception:** "Realtime" means picking a fast transport. In practice the transport (WebSocket vs SSE vs polling) is the least important decision in this lesson — the load-bearing decisions are how you detect that two writes collided, and how you order operations that don't have a natural total order (position in a list).

## Modeling it

### Wrong model #1: the whole board as one JSONB blob, last-write-wins

The instinct: a `boards` table with one `state jsonb` column holding the entire board — columns, cards, everything — because that's the shape you already have in React state.

```sql
-- WRONG: the whole board as one document
create table boards (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  state jsonb not null,   -- { columns: [...], cards: [...] } - the ENTIRE board
  updated_at timestamptz not null default now()
);
```

Every drag sends the full `state` back: `PUT /boards/:id { state: <entire board> }`, and the handler does `UPDATE boards SET state = $2, updated_at = now() WHERE id = $1`. Whoever's PUT lands last overwrites the column entirely — that's what "last write wins" means at the row level: it isn't a merge, it's a replacement.

Walk the failure concretely. Dana and Priya both load the board at 3:00:00, each holding a full copy of `state` in memory. At 3:00:02, Dana drags Card A from "To Do" to "In Progress" and her client sends the *whole board* (including Card A's new position) back to the server. At 3:00:04, Priya — still holding her 3:00:00 snapshot, which has Card A in "To Do" — drags Card B, and her client also sends the *whole board*, which still has Card A in "To Do" because Priya's client never saw Dana's change. Priya's PUT lands after Dana's. The server has no way to know Priya's copy was stale — it just overwrites. Card A silently reverts to "To Do." No error, no conflict dialog, no log line anyone would think to check. Dana just watches her card "un-move" itself five minutes later and assumes she imagined dragging it. This is the worst class of bug: silent, unreproducible on demand, and it erodes trust in the product itself rather than triggering a bug report.

The root cause isn't the JSONB column, specifically — it's that the unit of writing (the whole board) is far bigger than the unit of intent (one card moved). You cannot detect a conflict when you can't even tell which *part* of the payload the two writers actually disagreed about.

### Wrong model #2: per-card rows, but ordering by a plain integer

Fix the granularity — split into a real `cards` table, one row per card, which is progress — but keep ordering as an integer `position` column:

```sql
-- WRONG (better, but still broken): integer position column
create table cards (
  id uuid primary key default gen_random_uuid(),
  board_id uuid not null references boards(id),
  column_id uuid not null references columns(id),
  title text not null,
  position integer not null,     -- 0, 1, 2, 3 ...
  updated_at timestamptz not null default now()
);
```

Reordering a card "insert Card X between position 2 and 3" is modeled as: increment the `position` of every card at or after 3, then insert the new card at position 3. That's a multi-row write for a single-card move — already a smell — but the real failure is concurrent reorders. Trace two clients, each holding a snapshot where a column has cards at positions 0, 1, 2:

1. Alice drags a card to become the new position 1 (between the old 0 and 1). Her client computes: shift everything at ≥1 up by one, write the moved card at 1. Two UPDATEs plus one more, none wrapped together in her client's understanding of "one move."
2. At nearly the same instant, Bob — looking at the *same* stale positions 0, 1, 2 — drags a different card into what he also computes as position 1.
3. Both requests interleave at the database. Depending on which lands last, you can end up with two cards both holding `position = 1`, or a gap where nothing holds `position = 2`, or (worse) Alice's shift-everyone-up UPDATE runs *between* Bob's read and Bob's write, so Bob's write clobbers a row he never intended to touch.

Now every client's list renders in a different order, because "sort by position" no longer has a unique answer — ties break however each client's sort happens to be stable, which is undefined behavior dressed up as a UI bug. And reordering N cards to insert one is an O(N) write under a lock, which gets worse as columns grow. Integer position conflates two things that don't belong together: "what order is this in" and "how many rows do I have to touch to change that."

### The real model: version guard + fractional rank + a monotonic sequence

Three separate mechanisms, each solving a different piece of the same problem — don't reach for one to do all three jobs.

**1. A version column for conflict *detection*.** Every card write must prove it's updating the row it thinks it's updating, not a row that changed underneath it since the client last read it.

```sql
create table cards (
  id uuid primary key default gen_random_uuid(),
  board_id uuid not null references boards(id),
  column_id uuid not null references columns(id),
  title text not null,
  rank text not null,           -- lexicographic rank, see below
  version integer not null default 1,
  updated_at timestamptz not null default now()
);

create index cards_board_column_rank_idx on cards (board_id, column_id, rank);
```

A move is:

```sql
update cards
set column_id = $2, rank = $3, version = version + 1, updated_at = now()
where id = $1 and version = $4;
```

If the row's `version` no longer matches what the client last saw, the `WHERE` clause matches zero rows. **Zero rows affected is not an error — it's the signal.** The client sent a move against a card it believes is at version 4; if the database says "found nothing matching id AND version 4," someone else changed that card since the client last read it, full stop, no ambiguity, no silent overwrite. Compare this to the JSONB blob, where there was no way to even ask the question.

**2. A rank column, not an integer position, for ordering.** `rank` is a *string*, lexicographically sortable, and chosen so a card can be inserted between two neighbors by picking a string that sorts between theirs — no other row needs to move. This is the same idea used by Figma-style layer lists and most collaborative editors: fractional indexing (sometimes literally a base-62 string like `"a0"`, `"a0V"`, `"a1"`) where "give me something between `a0` and `a1`" always has an answer without touching any other row. Moving a card is a single-row `UPDATE`, full stop — no shifting siblings, no lock escalation, no O(N) write. Two people can insert cards into the same gap at nearly the same instant and each gets a distinct rank string between the same neighbors; worst case is that the two new cards land adjacent to each other in an order that depends on timing, which is a fully acceptable, boring outcome — nobody's data disappeared.

**3. A per-board monotonic sequence for catch-up.** Every write to a board bumps a sequence number scoped to that board, so a client that missed messages (network blip, brief disconnect) can ask "what happened since sequence 4172?" instead of re-fetching and re-diffing the entire board.

```sql
create table boards (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  seq bigint not null default 0    -- bumped on every mutation to this board
);

create table board_events (
  id bigint generated always as identity primary key,
  board_id uuid not null references boards(id),
  seq bigint not null,             -- boards.seq at the moment this event was assigned
  card_id uuid not null references cards(id),
  event_type text not null check (event_type in ('moved','created','archived')),
  payload jsonb not null,
  occurred_at timestamptz not null default now()
);

create unique index board_events_board_seq_idx on board_events (board_id, seq);
```

`seq` is assigned inside the same transaction as the card write, by locking and incrementing `boards.seq` — that's what makes it monotonic and gap-free per board, which is exactly what a reconnecting client needs to trust that a replay from "since 4172" is complete and not missing an event that got a lower number out of order.

**Presence is deliberately not durable, and does not belong in this schema at all.** "Who's currently looking at this board" and "where is Priya's cursor right now" change many times a second per user and are worthless the instant someone closes the tab — there is no product value in a row that says Priya was looking at this board yesterday. Model presence as ephemeral state in Redis (a key like `presence:board:<id>` holding a set of user IDs with a short TTL refreshed by heartbeat, per the `presence`/`awareness` pattern in the realtime-collaboration ladder), never in Postgres. Putting presence in your relational schema is a mistake for two concrete reasons: it generates enormous write volume against durable storage for data nobody needs to durably remember, and it forces you to build expiry/cleanup logic that Redis's TTL already gives you for free. If Redis is down, presence degrading to "nobody's shown as here" is an acceptable, boring failure; it should never be able to threaten the correctness of the cards themselves.

```mermaid
erDiagram
    BOARDS ||--o{ COLUMNS : has
    BOARDS ||--o{ CARDS : has
    BOARDS ||--o{ BOARD_EVENTS : "logs writes to"
    COLUMNS ||--o{ CARDS : contains
    CARDS ||--o{ BOARD_EVENTS : "referenced by"

    BOARDS {
        uuid id PK
        text name
        bigint seq "monotonic, bumped per write"
    }
    COLUMNS {
        uuid id PK
        uuid board_id FK
        text name
        text rank
    }
    CARDS {
        uuid id PK
        uuid board_id FK
        uuid column_id FK
        text title
        text rank "fractional, orders within column"
        integer version "optimistic concurrency guard"
        timestamptz updated_at
    }
    BOARD_EVENTS {
        bigint id PK
        uuid board_id FK
        bigint seq "unique per board, gap-free"
        uuid card_id FK
        text event_type
        jsonb payload
        timestamptz occurred_at
    }
```
*The schema splits three concerns — the row (`cards`), its ordering (`rank`), and the write's position in time (`board_events.seq`) — that the JSONB-blob model collapsed into one.*

(This is the schema-level cousin of EF Core's `[Timestamp]`/rowversion column for optimistic concurrency — same idea, a value the `UPDATE ... WHERE` clause checks so a stale write fails loudly instead of silently overwriting.)

## The flow, end to end

Trace one drag, from Priya's finger to every other browser's screen.

1. **Component — optimistic move.** Priya drags Card A from "To Do" into "In Progress," dropping it between two existing cards. The `Board` React component doesn't wait for a server round trip: it immediately re-renders Card A in its new column and position — computing a candidate `rank` string that sorts between its new neighbors — using its local copy of `{ cardId, version }`. This is the same optimistic-update instinct from earlier lessons, but now the payload is deliberately tiny: an *intent* ("move card X to column Y, between these two neighbors, from version 4"), never the whole board.
2. **Transport — the intent goes over the socket, not the wire in a REST body.** The client emits a `card:move` message on its existing WebSocket connection to the board's room: `{ cardId, toColumnId, afterRank, beforeRank, expectedVersion: 4 }`. Sockets are the right transport here specifically because the server also needs to *push* — every other client in the room needs this same event without asking for it, which a request/response call can't do on its own.
3. **Server — authorize per board, not just per user.** The connection was authenticated at handshake time, but the server re-checks that this specific socket is still a member of *this* board (the same "connect-time auth is not enough" lesson from the permission-shape rep in this guide, sharpened for long-lived connections) before touching any row.
4. **Service — compute the rank, then write with the version guard.** The service computes a concrete `rank` string between `afterRank` and `beforeRank`, then issues the guarded update:
   ```sql
   update cards
   set column_id = $2, rank = $3, version = version + 1, updated_at = now()
   where id = $1 and version = $4
   returning version, rank;
   ```
5. **Two branches, and this is the point of the whole lesson:**
   - **Zero rows returned →** the version guard failed; someone else moved this card since Priya's client last saw it. The server does *not* silently apply Priya's move over top. It re-reads the current row and sends Priya's client a `card:conflict` message carrying the authoritative current state of that one card.
   - **One row returned →** the move is durable. In the same transaction, the server locks and increments `boards.seq`, inserts a `board_events` row at that `seq`, and commits.
6. **Broadcast — a delta, not a snapshot.** The server publishes `{ type: 'card:moved', cardId, columnId, rank, version, seq }` to every socket subscribed to the board's room — including Priya's own connection, so her optimistic guess gets reconciled against the authoritative value the same way every other client does. Nobody receives the whole board; everyone receives the one row that changed.
7. **Every client — reconcile.** On the happy path, the `Board` component matches the incoming `cardId` against its optimistic version, sees the values agree, and simply updates its local `version`/`rank` cache — visually nothing moves, because it was already right. On Priya's client specifically, if a `card:conflict` arrived instead, the component **rolls back** the optimistic move — snaps Card A back to wherever the server says it actually is right now — and surfaces a small, honest "someone else moved this — updated" indicator rather than pretending the conflict didn't happen. That's the difference from the JSONB model: the conflict is visible and recoverable instead of silent and permanent.
8. **Reconnect — replay from last-seen `seq`.** If a client's socket drops for a few seconds (tunnel, laptop sleep, flaky wifi) and reconnects, it sends the last `seq` it successfully applied. The server queries `board_events where board_id = $1 and seq > $2 order by seq`, replays those deltas in order, and the client's board converges to the same state as everyone else's — without ever re-fetching or re-diffing the whole board. If the gap is too large (client was gone for hours), the server falls back to a fresh snapshot instead of replaying an unbounded event log — a judgment call, not an automatic default.

```mermaid
sequenceDiagram
    participant PriyaUI as Priya's Board (optimistic)
    participant Server
    participant DB as Postgres (cards, board_events)
    participant DanaUI as Dana's Board (subscribed)

    PriyaUI->>PriyaUI: render card moved (optimistic, local only)
    PriyaUI->>Server: card:move {cardId, toColumnId, afterRank, beforeRank, expectedVersion:4}
    Server->>Server: verify socket is a member of this board
    Server->>DB: UPDATE cards SET ... WHERE id=$1 AND version=4
    alt version matched (1 row)
        DB-->>Server: new version, rank
        Server->>DB: increment boards.seq, INSERT board_events (same txn)
        Server-->>PriyaUI: card:moved {rank, version, seq}
        Server-->>DanaUI: card:moved {rank, version, seq}
        DanaUI->>DanaUI: apply delta to that one card
    else version mismatch (0 rows)
        DB-->>Server: no rows affected
        Server-->>PriyaUI: card:conflict {authoritative current row}
        PriyaUI->>PriyaUI: roll back optimistic move, show "updated by someone else"
    end
```
*One drag, one row, one guarded write — every other client gets the delta, never the whole board.*

## What's actually important here

**Expensive to reverse:**
- **The ordering scheme.** Switching from an integer `position` to a fractional `rank` after cards already exist means a migration that touches every row and, worse, means your API contract for "where does this card go" changes shape. Get this right before the first user drags a card in production.
- **The per-board sequence.** Once clients depend on `seq` for catch-up-on-reconnect, removing or renumbering it breaks every client's ability to trust a replay is complete. This is infrastructure other correctness features (undo, audit, the append-only history rep earlier in this guide) will eventually build on top of.
- **Conflict semantics.** Deciding that a version mismatch produces an explicit, visible `card:conflict` rather than a silent overwrite is a product contract, not an implementation detail — once users learn to trust that the board "never eats my edit," quietly reverting to last-write-wins later is a trust regression, not a refactor.

**Cheap to change:**
- **Socket.IO vs raw `ws`.** Socket.IO buys you room management, automatic reconnection with backoff, and fallback transports out of the box; raw `ws` is leaner and gives you full control. Either can carry the exact message contract above unchanged — swapping the library is a rewrite of the transport adapter, not the model.
- **Redis vs an in-process map for presence**, at small scale. Presence is explicitly not durable, so its storage is a performance/ops decision, not a correctness one — start with whatever's simplest and graduate to Redis (or the multi-node pub/sub backplane) only when you actually run more than one server process.
- **The exact fractional-rank alphabet or encoding.** Base-62 vs base-36 vs a specific string-midpoint algorithm are implementation choices behind the same contract ("give me something between two ranks"); none of them is visible outside the service layer.

## The workflow (copy this)

1. Name the concurrent-write scenario explicitly before touching schema: who can write the same row at the same time, and what should happen when they do?
2. Reject "send the whole document" as a write unit the instant more than one person can write concurrently — shrink the write to the smallest thing that can conflict (one card, not one board).
3. Add a version (or equivalent) column to every row multiple actors can write concurrently, and make every write an `UPDATE ... WHERE id = $1 AND version = $2` — treat zero-rows-affected as a first-class outcome, not an edge case.
4. If the row's meaning includes "its position in an ordered list," reach for a fractional/lexicographic rank, never an integer position, the moment more than one writer can reorder concurrently.
5. Add a monotonic, gap-free sequence scoped to the shared resource (per board, per room, per document) so reconnecting clients can request a delta instead of a full re-fetch.
6. Push the delta, not the snapshot, to every subscriber — including the originating client, so optimistic UI reconciles through the exact same path as everyone else's.
7. Keep anything ephemeral (presence, cursors, typing indicators) out of durable storage entirely — a separate, TTL'd store, never the system of record.
8. Design the conflict UI before you ship: what does the user see when their optimistic edit gets rejected? Silence is the bug you're trying to avoid.

## Produce the artifact

Design the data model and message contract for a **shared to-do list app** where multiple people can check off items and reorder them live — same shape of problem, smaller surface. Specifically:

- Write the DDL for the item row, including whatever column(s) detect a concurrent conflict and whatever column orders items within the list.
- Write the two wrong models first (a whole-list-blob version, and an integer-position version) and, in a sentence each, name the concrete failure — a specific pair of concurrent user actions and what a viewer would incorrectly see.
- Write the `UPDATE` statement a "check off this item" action issues, including its `WHERE` clause, and state in one sentence what a zero-row response means and what the server does about it.
- Decide, and justify in a sentence, whether "who's currently viewing this list" belongs in your relational schema or somewhere ephemeral — and why.

## Pitfalls

- **Treating the version mismatch as an error to log instead of a state to handle.** A `409`-shaped response with no client-side conflict UI is functionally the same silent bug as last-write-wins — the difference is invisible to the user either way if nothing renders it.
- **Reusing the row's `updated_at` timestamp as the concurrency guard instead of an explicit version integer.** Timestamps have resolution limits, clock skew across processes, and no atomic "increment and compare" semantics the way an integer counter does — use a real version column.
- **Building the fractional-rank scheme so ranks can collide exactly** (two cards both computed the same midpoint string). Always break ties deterministically (e.g., append the card's own id) so a genuine tie doesn't produce nondeterministic sort order across clients.
- **Letting the sequence live in application memory instead of the database.** A `seq` that resets on server restart or isn't shared across horizontally scaled server processes cannot make the gap-free promise reconnecting clients depend on — it must be assigned inside the same transaction as the write, in the database.
- **Forgetting that broadcast includes the sender.** If the originating client doesn't receive its own `card:moved` event and reconcile through it, its local optimistic state can silently drift from the authoritative version number over many rapid moves.
- **Storing presence in Postgres "just for now."** It never stays "for now" — it becomes a write-heavy hot table with no natural expiry, competing for the same connection pool and locks as the data that actually matters.

## Terms used

optimistic concurrency · version column · lost update · fractional ranking · lexicographic rank · monotonic sequence · presence state · ephemeral state · fan-out · subscription · delta vs snapshot · reconciliation · optimistic update · rollback · idempotent replay (see [L06](./L06-time-history-and-append-only.md) for the append-only pattern this reuses) · authorization seam · at-least-once delivery

## Going deeper

- **[realtime-collaboration/_index.md](../../realtime-collaboration/_index.md)** — this lesson compresses that ladder's Rungs 5–7 (optimistic edits, conflict resolution families, reconnect/resync) into one worked system; go there for the full LWW-vs-OT-vs-CRDT tradeoff this lesson only names, and for the presence/awareness split treated in depth.
- **[websockets/_index.md](../../websockets/_index.md)** — this lesson assumed a working socket connection and a room; go there for the transport itself — the handshake, framing, heartbeats, backpressure, and horizontal scaling with a pub/sub backplane (Rung 9), which is what `card:move` actually rides on in production.
- **[data-modeling/_index.md](../../data-modeling/_index.md)** — for the general theory of optimistic concurrency, surrogate identity, and constraint design that this lesson applies to one specific ordering problem.
- **[caching/_index.md](../../caching/_index.md)** — presence-as-ephemeral-state is a caching decision in disguise (a value you deliberately don't treat as durable); go there for TTL design and the freshness-vs-speed tradeoff this lesson only gestures at.

## Check yourself

<details>
<summary>1. Why does the JSONB-blob model produce a silent failure instead of a visible error when two people edit concurrently?</summary>

Because the write unit (the entire board) is far larger than the unit of intent (one card's move), the server has no way to detect that two writers disagreed about anything — it just replaces the whole column with whichever payload arrived last. There's no comparison against a prior known state, so nothing can fail loudly.
</details>

<details>
<summary>2. What specific problem does a fractional/lexicographic rank solve that an integer position column doesn't?</summary>

It lets you insert a row between two existing neighbors by choosing a string that sorts between them, without renumbering any other row. An integer position forces a shift of every subsequent row on insert, which is both an O(N) write and a race window where concurrent reorders can collide and produce duplicate or missing positions.
</details>

<details>
<summary>3. When an `UPDATE ... WHERE id = $1 AND version = $2` affects zero rows, what happened, and what should the server do?</summary>

Someone else wrote to that row since the client last read it — the client's assumed version is stale. The server should not retry the write as-is; it should tell the client the move was rejected and hand back the row's current authoritative state so the client can roll back its optimistic UI and show the real value.
</details>

<details>
<summary>4. Why does presence ("who's viewing this board right now") not belong in the same Postgres schema as the cards?</summary>

Presence changes at high frequency, has no value once someone disconnects, and needs automatic expiry — none of which durable relational storage is designed for. Putting it in Postgres generates heavy write volume against your system of record for data nobody needs remembered, and forces you to hand-build the expiry logic a TTL store gives you for free.
</details>

<details>
<summary>5. What does the per-board `seq` column let a reconnecting client do that it couldn't do otherwise?</summary>

Ask "what happened since sequence N?" and replay only the missed deltas in guaranteed order, instead of re-fetching and re-diffing the entire board. Because `seq` is assigned inside the same transaction as the write and is gap-free per board, the client can trust that a replay from its last-seen value is complete.
</details>

## TL;DR

The transport is the easy half of "make it realtime" — WebSockets will move bytes instantly and correctly. The hard half is that concurrent writers turn every design decision you'd normally treat as an afterthought into part of the data model: a version column so a stale write fails loudly instead of overwriting silently, a fractional rank so reordering never requires touching a sibling row, and a monotonic per-board sequence so a reconnecting client can ask "what did I miss" instead of re-fetching everything. Broadcast deltas, never snapshots, to every subscriber including the sender. Keep presence — anything true only for the current instant — out of your durable schema entirely. Get the ordering scheme, the sequence, and the conflict contract right early; the choice of socket library is close to irrelevant by comparison.

---

Previous: [L08 — The Job Is a Row: When Async Work Rewrites Your Schema](./L08-async-work-changes-the-model.md)
Next: [L10 — Tenancy, Migration, and the Blank Page Method](./L10-tenancy-evolution-and-the-blank-page.md)
