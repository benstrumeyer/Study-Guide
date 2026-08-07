# The Past Is Data: Events, Audit, and Why Deletes Are a Lie

> Most schemas store only the present; this rep teaches you to model systems that remember, and what that costs.

**Tier:** Intermediate
**Lesson handle:** For the document workspace from the previous rep, design the mechanism that answers "who changed what, and when" and lets people undo a change — as an append-only log, not a bolt-on column.

## The system you're designing

You're back on the document workspace from [L05](./L05-identity-and-permission-shape.md) — the one with owners, workspace members, and per-document shares. The PM walks over with a new request, said the way PMs actually say these things:

> "Customers keep asking who changed a document and when. Also, someone accidentally overwrote a doc last week and we couldn't get it back. Can we show a history, and let people undo things?"

That's two sentences. It is, in fact, a request to change the shape of nearly every table in the system, because "who changed what" and "let people undo things" both require the database to stop forgetting the past the instant a new value arrives.

Your job: design the mechanism that records history and makes undo possible, for the document workspace, without turning every read query in the app into an obstacle course.

## Intuition

Think about how a normal row behaves today: `documents.title` holds one value. When someone renames the document, the old title isn't wrong, it's just *gone* — overwritten in place, like painting over a whiteboard. The database has a photographic memory of right now and total amnesia about everything before it.

"Who changed what" is a request to keep the photographs, not just the whiteboard. "Let people undo things" is a request to be able to repaint the whiteboard from an old photograph. Both of those are asking you to add a second dimension to your data: not just *what is true*, but *when it became true, and who made it true*.

This is exactly the gap between the frontend instinct and the backend one. On the client, state is a single object you mutate — `setTitle(newTitle)` — and the old value is gone the moment you call it, because the component doesn't need it anymore. A server that only ever stores "the current object" is doing the same thing: it inherited the client's amnesia. The fix isn't a clever column. It's recognizing that "history" is its own kind of data, with its own table, its own write discipline, and its own rules — not a footnote hung off the entity it describes.

## Modeling it

### Wrong model #1: `updated_by` / `updated_at` on the row

The obvious first move, and the one every team reaches for because it's cheap:

```sql
create table documents (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null references workspaces(id),
  owner_id uuid not null references users(id),
  title text not null,
  body text not null,
  updated_by uuid references users(id),
  updated_at timestamptz not null default now()
);
```

Someone edits the document, the service sets `updated_by = actorId, updated_at = now()` alongside the write, and internally this gets sold as "we have an audit trail." It is not an audit trail. It's a **memory of exactly one edit — the most recent one** — and every subsequent edit destroys it.

Walk the actual failure: Dana renames the doc at 2:00pm. `updated_by = Dana`. At 2:05pm, Priya fixes a typo in the body. `updated_by = Priya`. Now the record says Priya "touched" this document, full stop — there is no trace that Dana ever renamed it, what the old title was, or that two people were involved at all. The one question this design can answer — "who touched it last" — degrades to "who touched it most recently among the touches nobody else has since overwritten," which is not a useful answer to "who changed what." It cannot tell you what changed, only that *something* did, by *someone*, at *some* point that's now been silently replaced. It also can't support undo — the old title isn't stored anywhere, so there's nothing to roll back to.

> **Common misconception:** "We log `updated_by`/`updated_at`, so we have an audit trail." A single mutable last-writer column answers one question — who touched it most recently — and that answer is destroyed by the very next write. An audit trail has to survive being overwritten; this doesn't.

### Wrong model #2: soft deletes, bolted on

The other half of "let people undo things" usually gets solved with a `deleted_at` column, added in isolation without touching anything else:

```sql
alter table documents add column deleted_at timestamptz;
```

Deleting now means `UPDATE documents SET deleted_at = now() WHERE id = $1`, and undo means setting it back to `NULL`. It feels free. It is not free — it's a tax on every query and constraint that already existed:

- **Every existing query needs a new filter.** Every `SELECT * FROM documents WHERE workspace_id = $1` that used to be correct is now wrong, silently, until someone adds `AND deleted_at IS NULL`. Forget it once — in a report, an export, an admin tool — and deleted documents leak back into view. This isn't hypothetical; it is the single most common way soft deletes cause a real incident: one forgotten `WHERE` clause and a document someone deleted for legal reasons shows up in a monthly export.
- **Uniqueness breaks.** If documents have a unique `slug` per workspace, `UNIQUE (workspace_id, slug)` now blocks recreating a document at a slug you "deleted," because the deleted row still physically occupies that slug. You either weaken the constraint (accepting duplicate slugs among the living, which is worse) or move to a partial unique index — which works, but it's a fix you needed to know to reach for, not something `deleted_at` gives you automatically.
- **Indexes bloat with rows nobody wants.** Every index touching `documents` now carries dead-in-spirit rows forever (or until a retention job removes them), inflating index size and scan cost for zero product value.
- **It still doesn't answer "what changed."** Soft delete tells you a row is gone, not what it looked like before, who deleted it, or what happened to it on the way there. It solves half of "undo" (bring the row back) and none of "who changed what."

Soft deletes aren't always wrong — sometimes you genuinely just need "hide this row, allow it back" and nothing more. But sold as an audit trail, or reached for reflexively, it's a tax you pay on every future query in exchange for a feature (undo-a-delete) that doesn't cover the actual ask (see full history, undo *any* change).

### The right model: an append-only event log

The fix is to stop trying to make the *current-state* table remember things, and instead give history its own table whose entire job is to never forget:

```sql
create table document_events (
  id            bigint generated always as identity primary key,
  document_id   uuid not null references documents(id),
  actor_id      uuid not null references users(id),
  event_type    text not null
                check (event_type in
                  ('created', 'title_changed', 'body_changed',
                   'archived', 'restored')),
  payload       jsonb not null,
  occurred_at   timestamptz not null default now()
);

create index document_events_doc_time_idx
  on document_events (document_id, occurred_at, id);

revoke update on document_events from app_user;
```

Three design choices are doing all the work here, and each one is defending against a specific failure of the wrong models above:

1. **No `UPDATE` grant.** `document_events` is insert-only by construction — the application's database role literally cannot run `UPDATE` against it. A history table you can edit is not a history table, it's `documents` with extra steps. This single line is what turns "we log changes" into "the log is trustworthy."
2. **A bounded, checked `event_type` vocabulary**, not a free-text `action` string. This is the same lesson as [L04's state machine](./L04-state-machines-and-illegal-states.md) applied to events instead of status: a `CHECK` constraint means the database rejects an event type nobody agreed on, instead of your analytics query silently missing `"titel_changed"` typo'd by one service six months ago.
3. **`payload jsonb`**, because each event type carries a different shape (`title_changed` carries `{old_title, new_title}`; `archived` carries nothing extra) and forcing all of that into fixed columns means either a wide table of mostly-null columns or a new migration per event type. This is the one place in this lesson JSONB is the right call, not a shortcut — the payload is schema-loose *by nature*, one row per event type, always read whole, never queried by its internal fields at the SQL layer. (Compare this to a table like `documents` itself, where the columns are load-bearing and belong in the schema, not a blob — that was the whole point of [L01](./L01-one-table-and-the-whole-chain.md).)

Undo now has a real mechanism: reconstruct the prior state by folding the events for a document up to (but not including) the one you're undoing, then write it back as a *new* `title_changed` event — undo is a forward-moving write, not a rewind. You never mutate history to erase a mistake; you record a new event that corrects it. This is the same instinct as `git revert` over `git reset --hard`: the record of the mistake stays, because that record is the audit trail.

Soft-delete's uniqueness problem also has its real fix here, independent of events: a **partial unique index**.

```sql
alter table documents add column deleted_at timestamptz;

create unique index documents_workspace_slug_active_idx
  on documents (workspace_id, slug)
  where deleted_at is null;
```

This says "slugs are unique among the *living* documents only" — recreating a document at a previously-deleted slug is legal again, because the old row's slug no longer counts toward the constraint. This is the piece most teams miss when they bolt on `deleted_at` naively: the fix isn't to avoid soft deletes, it's to know this index exists and reach for it instead of a plain `UNIQUE`.

```mermaid
erDiagram
    DOCUMENTS ||--o{ DOCUMENT_EVENTS : "has history of"
    USERS ||--o{ DOCUMENT_EVENTS : "authored"
    DOCUMENTS {
        uuid id PK
        uuid workspace_id FK
        text slug
        text title
        text body
        timestamptz deleted_at
    }
    DOCUMENT_EVENTS {
        bigint id PK
        uuid document_id FK
        uuid actor_id FK
        text event_type
        jsonb payload
        timestamptz occurred_at
    }
```
*One current-state table, one append-only event table that never loses a fact even as the current-state table gets overwritten.*

### Valid-time vs transaction-time — the query only two clocks can answer

`occurred_at` on `document_events` is a **transaction-time** clock: when the database learned the fact. Most systems only need this one clock, and `document_events` as built above is transaction-time-only — perfectly fine for "show me the history" and "who changed what."

**Valid-time** is a different clock: when the fact was true *in the real world*, which can differ from when you recorded it. If your product ever needs to backdate — "this document was actually approved on the 3rd, we're just entering that today, the 10th" — you need a second timestamp, `valid_at`, alongside `occurred_at`. The query only the two-clock version can answer: *"What did we believe was true about this document, as of last Tuesday, based only on information we actually had by last Tuesday?"* That's an audit/compliance question — "don't let a *later* correction retroactively change what the report showed *at the time*" — and it requires filtering on both clocks independently: `valid_at <= 'last Tuesday' AND occurred_at <= 'last Tuesday'`. A single-clock system can only answer the transaction-time half; it cannot separate "the fact was backdated" from "we didn't know yet."

For the document workspace as scoped here, you don't need this. Don't add `valid_at` speculatively — it's a real cost (a second clock every writer has to populate correctly, and a subtlety every future engineer has to relearn) for a distinction ("when it was true" vs "when we learned it") that only matters once a product genuinely needs to answer "what did we believe, as of a past date" — financial ledgers, compliance records, insurance claims. A document workspace asking "who changed the title" needs one clock. Add the second when a real requirement demands it, not because the concept exists.

### Should this just be event sourcing?

Say the term out loud so it's not a mystery, then set it down: **event sourcing** is the discipline of making the event log the *only* source of truth — `documents` as a table with current values wouldn't exist at all, and every read would replay (or read a materialized projection of) the event stream to answer "what does this document look like right now." It's the most ambitious form of "history-first" modeling, and this lesson is deliberately *not* asking you to do it.

`document_events` here is additive, not authoritative — `documents` still holds current state directly, and the event table is a parallel record kept in sync on write (next section covers exactly how). That's the right call for this product: you get a real, trustworthy audit trail and undo capability, without paying event sourcing's actual costs — every read path becomes a replay-or-projection problem, schema evolution of the event stream is now a public contract with your own future self, and debugging "what does this document look like" means folding history instead of reading a row. Reach for full event sourcing when the event stream itself is the product (a ledger, a game's replay system) — not because "we already have an events table, might as well."

## The flow, end to end

The primary user action here is **editing a document's title** — the smallest change that has to produce both an updated row and a durable historical fact, and that's exactly where the dual-write trap lives.

**Name the trap before you build the flow around it:** if the domain write (`UPDATE documents SET title = ...`) and the event write (`INSERT INTO document_events ...`) happen as two separate statements against two separate commits — or worse, one to Postgres and one to some external audit service — you get a window where one succeeds and the other doesn't. The title changes with no event recorded (an audit gap nobody can explain later), or an event is recorded for a title change that then failed to apply (a phantom entry in the history of a change that never happened). This is the same dual-write problem the [event-driven-architecture guide](../../event-driven-architecture/_index.md) names for services publishing to a broker — here it shows up one layer down, inside a single service, between two tables.

The fix is the same fix: **both writes happen inside one database transaction.** They commit together or not at all — there is no window where one exists without the other.

```mermaid
sequenceDiagram
    participant C as ActivityPanel + edit form (React)
    participant H as PATCH /documents/:id handler (Fastify)
    participant S as document service
    participant DB as Postgres

    C->>H: PATCH /documents/doc_1 { title: "Q3 Roadmap" }
    H->>H: zod: title is non-empty string, length <= 200
    H->>S: updateTitle(docId, actorId, newTitle)
    S->>DB: BEGIN
    S->>DB: SELECT title FROM documents WHERE id=$1 FOR UPDATE
    DB-->>S: current title = "Q3 Plan"
    S->>DB: UPDATE documents SET title=$2 WHERE id=$1
    S->>DB: INSERT INTO document_events (document_id, actor_id, event_type, payload) VALUES ($1, $3, 'title_changed', '{"old":"Q3 Plan","new":"Q3 Roadmap"}')
    S->>DB: COMMIT
    DB-->>S: ok
    S-->>H: { id, title, updatedAt }
    H-->>C: 200 { document, event }
    C->>C: update document title in state, prepend event to activity list
```
*Domain write and event write commit in one transaction — never two systems, hoping.*

Narrated hop by hop:

1. **Component.** The reader types a new title in an edit form; the `ActivityPanel` sitting alongside it is a separate concern for now — it just renders whatever events come back.
2. **Request.** `PATCH /documents/:id` with `{ title: "Q3 Roadmap" }`. A PATCH, not a PUT — you're changing one field, not replacing the document.
3. **Validation at the boundary.** A zod schema rejects an empty or oversized title before any database call happens. This is a 400, not a 500 — the client sent something the contract disallows, the server did nothing wrong.
4. **Service layer.** `updateTitle(documentId, actorId, newTitle)` is where the transaction boundary lives. It reads the current title (locked `FOR UPDATE` so a concurrent rename can't interleave and produce a wrong `old` value in the event payload), writes the new title, and inserts the event — same transaction, same commit.
5. **Query / table.** Two statements against two tables, one transaction. If the `INSERT` into `document_events` fails (say, the `event_type` CHECK constraint rejects a typo'd value), the whole transaction rolls back — the title update never happened either. That's the payoff: it is now *impossible* in this codebase to have a title change with no corresponding event, because the database itself won't allow it.
6. **Response shape.** The handler returns the updated document plus the event just recorded, so the client can update both the title display and the activity feed from one response — no second round trip needed.
7. **Render / mutate.** The component updates the document's title in local state and prepends the new event to whatever list of events it's already holding, rather than refetching the whole history.

### Reading the history back: `GET /documents/:id/events`

The `ActivityPanel` needs to page through potentially thousands of events per document, and this is where **keyset pagination** earns its keep over **offset pagination**.

```typescript
// route: GET /documents/:id/events?cursor=<occurred_at>_<id>&limit=20
const events = await db
  .select()
  .from(documentEvents)
  .where(
    and(
      eq(documentEvents.documentId, docId),
      cursor
        ? or(
            lt(documentEvents.occurredAt, cursor.occurredAt),
            and(
              eq(documentEvents.occurredAt, cursor.occurredAt),
              lt(documentEvents.id, cursor.id)
            )
          )
        : undefined
    )
  )
  .orderBy(desc(documentEvents.occurredAt), desc(documentEvents.id))
  .limit(20);
```

`OFFSET 20 LIMIT 20` looks equivalent and isn't: it says "skip the first 20 rows of whatever the current result set is," re-derived fresh on every request. If a new event gets inserted between page 1 and page 2 — genuinely likely on an *active* document while someone is scrolling its history — everything shifts by one row, and the reader either sees a duplicate or silently skips an event. `(occurred_at, id)` as a compound cursor doesn't have this problem because it says "give me everything strictly older than this specific point," which is stable regardless of what gets inserted above it. The tie-break on `id` matters too: two events can share a timestamp at typical clock resolution, and without the second column as a tiebreaker the cursor is ambiguous at that boundary.

## What's actually important here

**Expensive to reverse:**
- **Append-only vs mutable, decided at the grant level.** Revoking `UPDATE` on `document_events` isn't a suggestion enforced by code review — it's a database-level guarantee. Deciding *later* that history should have been mutable means migrating every consumer of that table's meaning, and admitting the audit trail you shipped wasn't actually one.
- **The event payload contract.** Once `title_changed` events exist in production with `{old, new}` keys, that shape is now a public contract with your own history — every UI, export, or report reading old events has to keep working. Changing a payload shape later means either versioning `event_type` values (`title_changed_v2`) or writing a migration that rewrites payloads, which conflicts with "append-only" unless done very carefully. Get the payload shape right before the first row lands, the same way you'd think hard about an API contract you're publishing to external consumers — [event-driven-architecture L10](../../event-driven-architecture/_index.md) covers exactly this discipline for events crossing service boundaries, and it applies here even inside one service.
- **`timestamptz` everywhere, not `timestamp`.** A naive `timestamp` column stores a wall-clock value with no time zone attached, and once you have users and audit rows from more than one zone, you cannot correctly answer "which of these two events happened first" or "what happened this week" without guessing. This is a one-line decision at table-creation time and a multi-table data-correction project if you get it wrong and notice a year later.

**Cheap to change:**
- **How the `ActivityPanel` renders events** — grouped by day, collapsed by actor, icon per event type — is pure presentation over a stable API and can be redesigned freely.
- **Event naming style** (`title_changed` vs `TitleChanged` vs `document.title.changed`) is a convention, not a structural decision — pick one, be consistent, and a rename is a find-and-replace, not a migration, as long as you do it before the vocabulary is load-bearing in a `CHECK` constraint's committed values.
- **Whether the read path uses Drizzle's query builder or hand-written SQL** for `GET /documents/:id/events` doesn't affect correctness once the index and cursor logic are right.

## The workflow (copy this)

1. **Name the two questions separately.** "Who changed what" (history/audit) and "let people undo things" (recoverability) sound like one feature and are actually two related-but-distinct requirements. Design for both explicitly instead of reaching for one mechanism and hoping it covers the other.
2. **Reject the last-writer column** as an audit trail, out loud, before building anything — it answers one question and destroys the answer on the next write.
3. **Design the event table**: bounded `event_type` vocabulary with a `CHECK`, a `payload jsonb` for the type-specific shape, `occurred_at timestamptz not null default now()`, and no `UPDATE` grant for the application role.
4. **Decide if you need a second clock.** Default to transaction-time only. Add `valid_at` only when a real requirement demands answering "what did we believe was true as of a past date," not preemptively.
5. **Put the domain write and the event write in one transaction.** This is the line that prevents the dual-write gap — say it explicitly in the code review, don't let it be implicit.
6. **Fix soft-delete's uniqueness problem with a partial unique index** (`WHERE deleted_at IS NULL`) wherever soft delete and a uniqueness constraint coexist.
7. **Page the history with a compound keyset cursor** (`occurred_at, id`), not `OFFSET`, the moment the history can grow past one screen.
8. **State plainly whether this product needs event sourcing.** Default answer: no. Only reconsider if the event stream itself needs to become the actual source of truth for current state.

## Produce the artifact

Design the same history mechanism for a **task tracker** (from [L01](./L01-one-table-and-the-whole-chain.md)) instead of the document workspace. The PM's ask: "show an activity log per task — status changes, reassignments, due-date edits — and let someone undo a status change."

Produce:
- The `task_events` DDL — `event_type` vocabulary (at minimum `status_changed`, `assignee_changed`, `due_date_changed`), payload shape per type, and the grant that makes it append-only.
- One paragraph naming the dual-write risk in *this* product specifically: where does the status change and the event write need to be one transaction, and what handler does that boundary live in?
- The keyset pagination query for `GET /tasks/:id/events`, with the compound cursor named explicitly.
- One sentence: does this task tracker need `valid_at`? Defend the answer either way from an actual product requirement, not from "it might be useful."

## Pitfalls

- **Treating `updated_by`/`updated_at` as sufficient and calling it done.** It answers "who touched it most recently," not "who changed what" — confirm which question the PM is actually asking before you ship the cheap version.
- **Writing the event outside the domain transaction** — "insert the event after the commit, to keep the transaction short." This reopens the exact dual-write gap this lesson exists to close. If the event write needs to be fast enough to matter, that's a signal for [caching or async fan-out](../../event-driven-architecture/_index.md) downstream of the outbox, not a reason to split the two writes.
- **Adding `deleted_at` and calling it an audit trail.** It's a recoverability mechanism for whole-row deletion, not a record of what changed and by whom. The two are complementary, not substitutes.
- **A free-text `event_type` or `action` column.** Without a `CHECK` constraint (or an enum), typos and near-duplicate event names (`titleChanged`, `title_updated`, `TITLE_CHANGE`) accumulate silently and quietly break every downstream query grouping by event type.
- **Reaching for full event sourcing because the events table already exists.** Having a `document_events` table doesn't mean current state should be derived by replaying it — that's a much bigger commitment than this product asked for. Say the tradeoff out loud before making it.
- **Using `OFFSET` pagination on a table that keeps growing while someone scrolls it.** It's the natural first instinct and it silently skips or duplicates rows the moment a write lands mid-scroll.

## Terms used

append-only, audit log, soft delete, partial unique index, valid-time, transaction-time, event payload, dual-write problem, transactional outbox (named, not built here), keyset pagination, offset pagination, timestamptz, CHECK constraint, transaction boundary, event sourcing (named and explicitly declined).

## Going deeper

- **[data-modeling](../../data-modeling/_index.md)**, Rung 6 — "Modeling Change: Soft Deletes, Audit, and Time" is the direct ancestor of this lesson: it covers bitemporal modeling (both clocks at once) and event sourcing in more depth than this lesson needed for the document workspace. Go there when a real product needs both clocks or full event sourcing.
- **[event-driven-architecture](../../event-driven-architecture/_index.md)**, Rung 5 — "The Transactional Outbox and CDC" is the natural next step once your event table needs to *leave* the service — publishing to other consumers instead of only being read back by your own API. This lesson kept the event write and its consumer inside one service; the outbox pattern is what you reach for the moment another service needs to react to the same events.
- **[event-driven-architecture](../../event-driven-architecture/_index.md)**, Rung 9 — "Event Sourcing vs Event-Carried State Transfer" is where to go if you're seriously weighing making the event log authoritative for current state, rather than a parallel record. Read it before committing, since the costs (replay time, schema evolution of immutable history) are real.
- **[postgresql](../../postgresql/_index.md)**, Rung 9 — "JSONB, Extensions, and Schema Design That Scales" covers the JSONB operators, GIN indexing, and the normalized-vs-JSONB tradeoff in full; this lesson used `payload jsonb` without indexing it, since the read pattern here is "fetch a page of events," not "query inside payloads" — that guide covers what changes once you do need to query inside them.
- **[database-migrations-schema-evolution](../../database-migrations-schema-evolution/_index.md)**, Rung 6 — "Expand-Contract Pattern" is what you'll need if you're retrofitting this event table onto a document table that already exists in production with live traffic, rather than designing it in from the start as this lesson did.

## Check yourself

<details>
<summary>1. Why doesn't an `updated_by`/`updated_at` pair on the row count as an audit trail?</summary>

It only ever holds the most recent writer and timestamp — every new write overwrites the previous answer. It can tell you who touched the row most recently, assuming nobody has touched it since, but it cannot tell you what changed, who changed it before that, or reconstruct any prior state. An audit trail must survive being overwritten by later writes; this design is destroyed by the very next one.
</details>

<details>
<summary>2. Name three concrete taxes a bolted-on `deleted_at` column imposes on a system that didn't have it before.</summary>

Every existing query must add a filter to exclude soft-deleted rows (and forgetting even once leaks deleted data into a report or export); unique constraints that used to hold across all rows now need to become partial unique indexes scoped to `WHERE deleted_at IS NULL`, or recreating something at a previously-used slug/username breaks; and every index on the table now carries permanently-dead rows, bloating size and scan cost until a retention job actually removes them.
</details>

<details>
<summary>3. What is the dual-write problem as it applies to a domain write and an event write inside a single service, and what's the fix?</summary>

If the domain table update and the event table insert are two separate statements/commits, there's a window where one succeeds and the other fails — a title changes with no event recorded, or an event is recorded for a change that never actually committed. The fix is to put both writes inside one database transaction so they commit or roll back together, closing the window entirely.
</details>

<details>
<summary>4. What question can only a system with both valid-time and transaction-time answer, and why can't a transaction-time-only system answer it?</summary>

"What did we believe was true about this fact, as of a past date, based only on information we actually had by that date?" — for example, distinguishing a genuinely backdated correction from something the system simply didn't know yet. A transaction-time-only system has one clock (when it learned a fact) and no way to separately represent when that fact was actually true in the real world, so it can't tell "recorded late" apart from "true earlier, entered later."
</details>

<details>
<summary>5. Why does `OFFSET` pagination break on a fast-growing event log, and what replaces it?</summary>

`OFFSET N` re-derives "skip the first N rows of the current result set" fresh on every request; if a row is inserted while someone is paging through, every row after it shifts position, causing the next page to either skip or duplicate a row. Keyset pagination replaces it — instead of a row count to skip, the client sends a cursor (the last-seen `occurred_at` and `id`), and the query asks for everything strictly older than that specific point, which is stable no matter what gets inserted above it.
</details>

## TL;DR

A `updated_by`/`updated_at` column is not an audit trail — it's a fact that gets erased by the next write. A bolted-on `deleted_at` is not free — it taxes every query, breaks uniqueness constraints until you scope them with a partial index, and bloats every index on the table. The real fix is a separate, append-only `document_events` table (no `UPDATE` grant, a checked `event_type` vocabulary, a `payload jsonb` for the type-specific shape) written in the **same transaction** as the domain change it records — closing the dual-write gap that would otherwise let a change happen with no event, or an event exist for a change that never landed. Default to one clock (`occurred_at`, transaction-time); add a second (`valid_at`) only when a real requirement needs to separate "when it became true" from "when we learned it." Page the history with a keyset cursor, not `OFFSET`, because history tables keep growing while people are still reading them. And name event sourcing, then set it down — this system needs a trustworthy log, not a replacement for its current-state table.

---

Previous: [L05 — Identity Is a Model](./L05-identity-and-permission-shape.md) · Next: [L07 — Shaping for the Read](./L07-read-models-and-denormalization.md)
