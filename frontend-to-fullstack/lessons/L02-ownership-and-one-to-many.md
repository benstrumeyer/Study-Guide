# Who Owns This Row? One-to-Many and the Ownership Spine

> The foreign key is not bookkeeping; it is the spine that makes every later query, permission check, and delete safe.

**Tier:** Beginner
**Lesson handle:** Draw the ownership arrow before you draw anything else.

## The system you're designing

The PM's ticket reads:

> "Let people organize their notes into folders. And obviously, you only see your own stuff."

That second sentence is doing more work than it looks like it's doing. It sounds like a throwaway — "obviously" — the kind of line a PM tacks on because it seems too self-evident to write a ticket about. But "you only see your own stuff" is not a UI instruction. It is not "hide the sidebar for logged-out users." It is a **modeling requirement**: every note and every folder must be traceable back to exactly one owner, at the schema level, in a way the database itself can check. If you don't build that trace into the tables, no amount of frontend cleverness will stop it from leaking eventually — someone will hit an endpoint directly, or a bug in one screen will forget the filter that another screen remembered.

So the actual system to design has two visible entities — Folder and Note — and one entity the ticket never says the word for: the Owner. Handling that hidden third entity correctly is the whole lesson.

## Intuition

Think about a physical filing cabinet in a shared office. Each drawer (folder) has a name card. Each folder inside a drawer (note) sits inside exactly one drawer at a time. Now imagine someone tries to organize the office by writing the drawer's name on a sticky note stuck to each folder, instead of actually putting folders inside a labeled drawer. Rename the drawer, and now you have to walk around updating every sticky note by hand — and if you miss one, that folder is now inside a drawer that, according to its own sticky note, doesn't exist. That's the failure mode of the first wrong model below: pointing at a *name* instead of pointing at a *row*.

Now imagine the opposite mistake: instead of putting folders inside drawers, you keep a single master list taped to each drawer, listing the ID numbers of every folder that "belongs" to it. To move a folder from Drawer A to Drawer B, someone has to walk to Drawer A, cross an ID off the list, walk to Drawer B, and add it to that list — and if two people do this at the same moment, one of their edits gets silently overwritten. That's the second wrong model: an array of IDs pretending to be a relationship.

The right model is neither a sticky note nor a master list. It's the folder physically living inside one drawer. In a database, "physically living inside" is a foreign key: a column on the *child* row that points at the *parent* row's primary key. That single design choice is what lets the database — not your application code, not your memory, not a comment saying "don't forget to also update X" — enforce that every note has a real folder and every folder has a real owner.

## Modeling it

### Wrong model #1: the folder name as a text column

The instinct a frontend engineer reaches for first, because it's the shape you'd hold in a React component, is to skip the folder table entirely:

```sql
-- WRONG: denormalized by accident
CREATE TABLE notes (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id    uuid NOT NULL,
  folder_name text NOT NULL,   -- "Recipes", "Work", "Trip Planning"...
  title       text NOT NULL,
  body        text NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

It looks fine for a demo. It falls apart the moment the product does anything a real folder needs to do:

- **Update anomaly.** The user renames "Work" to "Work — 2026." That's not one write, it's an `UPDATE notes SET folder_name = 'Work — 2026' WHERE owner_id = $1 AND folder_name = 'Work'` touching every matching row. If that statement fails halfway — connection drops, a retry double-fires, a bug in a batch job — some notes now say "Work" and some say "Work — 2026," and there is no way to tell from the data alone whether that's two folders or a half-finished rename. The folder never had its own identity, so it never had a moment where renaming it was *one* write.
- **Insertion anomaly.** The product wants to let someone create an empty folder ahead of putting notes in it — "I'm about to start a new project, let me make the folder first." You can't. There is no folder row to insert; a folder only exists as a side effect of a note mentioning its name. The requirement "create an empty folder" is simply inexpressible in this schema.
- **The killer: no ownership enforcement between note and folder.** Even if you added a real `folders` table on the side and kept `folder_name` as a soft reference, nothing stops `folder_name = 'Alice's Taxes'` on a note owned by Bob. There's no foreign key here at all — it's a string comparison, and a string comparison can't be a promise. You'd have to enforce "the note's folder belongs to the same user as the note" in application code, in every single write path, forever, and the first path that forgets is a data leak.

> **Common misconception:** "It's fine, I'll just be careful to always set `folder_name` correctly in the service layer." Constraints exist precisely because "be careful" does not scale past the first engineer, the first late-Friday hotfix, or the first script someone runs directly against the database. A rule enforced only by discipline is a rule that will eventually be broken by someone who never knew the rule existed.

### Wrong model #2: the folder holding an array of note IDs

The second wrong model looks more sophisticated — it does at least give the folder its own row — but inverts the relationship into an array:

```sql
-- WRONG: array pretending to be a relationship
CREATE TABLE folders (
  id        uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id  uuid NOT NULL,
  name      text NOT NULL,
  note_ids  uuid[] NOT NULL DEFAULT '{}'
);

CREATE TABLE notes (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id   uuid NOT NULL,
  title      text NOT NULL,
  body       text NOT NULL
);
```

This one fails for three separate reasons, and each is worth naming because each shows up again later in this guide:

1. **The array can't be a foreign key.** Postgres has no way to say "every element of `note_ids` must exist as a row in `notes`." Nothing stops a stale ID sitting in the array after its note was deleted — you'd fetch the folder's notes, get back a UUID, look it up, and get nothing back. Silent dangling references, discovered only when the UI renders a blank card.
2. **The array can't be indexed usefully for the query you actually run.** The query you need constantly is "which folder is this note in" (going from note to folder), but the array lives on the folder and points the other direction. To answer "which folder owns note X" you'd need to scan every folder's array looking for X — there's no way to jump straight there. You built the relationship backwards from how you're going to query it.
3. **"Move a note to a different folder" becomes a read-modify-write race.** Moving note X from Folder A to Folder B means reading Folder A's array, removing X, writing it back, then reading Folder B's array, appending X, writing it back — two separate read-modify-writes, not one atomic operation. If two requests move different notes into Folder B at nearly the same moment, one read stale data, overwrites the other's append, and a note silently vanishes from every folder. This is the same lost-update shape you'll see formalized later in the guide's data-modeling ladder — an array standing in for a relationship is one of its most common real-world triggers.

### The right model: the foreign key as the ownership spine

```sql
CREATE TABLE users (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email         text NOT NULL UNIQUE,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE folders (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id   uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name       text NOT NULL CHECK (length(trim(name)) > 0),
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE notes (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id   uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  folder_id  uuid NOT NULL REFERENCES folders(id) ON DELETE CASCADE,
  title      text NOT NULL CHECK (length(trim(title)) > 0),
  body       text NOT NULL DEFAULT '',
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

-- Index every foreign key you actually filter on.
CREATE INDEX idx_folders_owner_id ON folders(owner_id);
CREATE INDEX idx_notes_owner_id   ON notes(owner_id);
CREATE INDEX idx_notes_folder_id  ON notes(folder_id);
```

Two things to notice, because both are decisions you have to defend, not defaults you inherit for free:

**Why `notes` carries `owner_id` directly, even though it's reachable through `folder_id -> folders.owner_id`.** This looks redundant — isn't the owner already implied by which folder the note is in? Two reasons to duplicate it anyway. First, every ownership-filtered query on notes (which is nearly every query on notes) can filter `WHERE owner_id = $1` directly, with an index on that exact column, instead of joining out to `folders` just to check who owns it. Second — and this is the sharper reason — a note's owner should never silently change just because someone reparents it into a folder they don't own; having `owner_id` live independently on `notes` means the database can check "does this note's owner match this folder's owner" as an explicit invariant (you'd enforce it in the service layer at write time, the same place you'll re-derive it in L05's discussion of trusted server state), instead of that fact only ever being implicit through a join. This is a small, deliberate piece of denormalization — an early, gentle preview of the trade the guide names explicitly and defends by workload later on.

**`ON DELETE CASCADE` is not a neutral default — it's a product decision you're being asked to make out loud.** Postgres gives you three real choices when a folder gets deleted:

- `ON DELETE CASCADE` — deleting a folder deletes every note inside it. Product consequence: "delete folder" silently destroys content. Fine for a trash-can-style folder the user explicitly emptied; alarming if folders are just organizational and notes are precious.
- `ON DELETE RESTRICT` (or its default-equivalent, `NO ACTION`) — the database *refuses* to delete a folder that still has notes in it. Product consequence: the user has to move or delete the notes first, which is safer but means "delete folder" needs its own confirmation flow that accounts for its contents.
- `ON DELETE SET NULL` — deleting a folder leaves its notes behind with `folder_id = NULL` (which requires making the column nullable and handling "no folder" as a real, renderable state — an inbox or "Uncategorized" view). Product consequence: notes survive folder deletion but need somewhere to land.

The DDL above picked `CASCADE` for notes-under-folders because losing an empty organizational drawer along with its contents is a defensible product story for a simple notes app — but this is exactly the kind of line item that should show up in the PR description, not something an engineer picks silently while wiring up the migration. (An EF Core reader: this is the same conversation as choosing `DeleteBehavior.Cascade` vs `.Restrict` on a navigation property — same decision, same stakes, different syntax.)

```mermaid
erDiagram
    USERS ||--o{ FOLDERS : owns
    USERS ||--o{ NOTES : owns
    FOLDERS ||--o{ NOTES : contains

    USERS {
        uuid id PK
        text email UK
    }
    FOLDERS {
        uuid id PK
        uuid owner_id FK
        text name
    }
    NOTES {
        uuid id PK
        uuid owner_id FK
        uuid folder_id FK
        text title
        text body
    }
```
*Two one-to-many relationships radiating from `users`, plus the ownership predicate (`owner_id`) duplicated onto `notes` for query and integrity reasons, not laziness.*

## The flow, end to end

Here's the full chain for the screen a user actually opens most: viewing the contents of one folder.

1. **Component.** `FolderView` mounts with a `folderId` route param. It fires a typed request: `GET /folders/:folderId/notes`. It does not send the user's ID anywhere in this request — no `?userId=...` query param, no ID in the body. That's deliberate, and it's the single most important line in this section.
2. **Handler.** The Fastify route handler runs behind session middleware that has already authenticated the request and attached `request.userId` from a verified session/token — never from anything the client asserted about itself. The handler reads `folderId` from the path and `userId` from the trusted session, and passes both to the service. It never trusts the URL alone to say who's asking.
3. **Validation.** `folderId` is checked against a UUID shape with zod before anything touches the database — a malformed ID 400s here, not three layers deeper as a confusing database error.
4. **Service.** The service function's signature makes the ownership check impossible to forget: `getNotesInFolder(ownerId: string, folderId: string)`. There is no version of this function that takes just a `folderId` — the ownership argument is structurally required, not something a caller has to remember to add.
5. **Query.** This is the ownership predicate that will reappear in every lesson for the rest of this guide:

```sql
SELECT id, title, body, created_at, updated_at
FROM notes
WHERE owner_id = $1
  AND folder_id = $2
ORDER BY updated_at DESC;
```

If a stranger guesses another user's `folderId` and hits this endpoint, the query returns **zero rows** — not someone else's notes, not an error that confirms the folder exists, just an empty, unremarkable result. The ownership check isn't a gate in front of the query; it's baked into the query itself, so there is never a moment where an unauthorized row was fetched and then had to be caught before it leaked.

6. **The N+1 you'd hit if you weren't careful, and the fix.** A naive first pass at rendering the folder's *breadcrumb* (folder name above the note list) might fetch notes first, then loop over them fetching each note's folder to display its name — pointless since they're all the same folder, but this exact pattern bites hard once you're rendering, say, a flat "all notes across all folders" view and naively fetch each note's folder name in a per-row query. One query for the list, then N more, one per row:

```ts
// WRONG shape — one query per note
const notes = await db.select().from(notesTable).where(eq(notesTable.ownerId, userId));
for (const note of notes) {
  note.folderName = await db.select({ name: foldersTable.name })
    .from(foldersTable).where(eq(foldersTable.id, note.folderId)); // N extra round trips
}
```

The fix is one join, not N queries:

```ts
// Drizzle — one query, one round trip
const rows = await db
  .select({
    id: notesTable.id,
    title: notesTable.title,
    body: notesTable.body,
    updatedAt: notesTable.updatedAt,
    folderName: foldersTable.name,
  })
  .from(notesTable)
  .innerJoin(foldersTable, eq(notesTable.folderId, foldersTable.id))
  .where(and(eq(notesTable.ownerId, userId), eq(notesTable.folderId, folderId)))
  .orderBy(desc(notesTable.updatedAt));
```

7. **Response shape.** The handler maps rows to a flat DTO — `{ id, title, body, updatedAt, folderName }` per note — rather than nesting a full `folder: { id, name, owner: {...} } ` object inside every note. Flat wins here for two concrete reasons: the client already knows which folder it asked for (it's in the URL), so re-sending that folder object on every single note is pure duplication over the wire; and a flat shape maps directly onto normalized client state (a `notesById` map plus a separate `foldersById` map), so when the user renames the folder, exactly one client-side object needs updating, not N copies embedded in N notes.
8. **Render and mutate.** `FolderView` renders the note list from the response. When the user drags a note into a different folder, the component optimistically moves it in local state, then fires `PATCH /notes/:id { folderId: newFolderId }`. That handler re-runs the same ownership predicate — `WHERE id = $1 AND owner_id = $2` — before allowing the update, and additionally checks that the *target* folder's `owner_id` matches too, so a user can't sneak a note into someone else's folder by supplying an arbitrary `folderId` in the request body. If either check fails, the component rolls back the optimistic move and shows an error.

```mermaid
sequenceDiagram
    participant U as User
    participant C as FolderView (React)
    participant H as Fastify handler
    participant S as Service
    participant D as Postgres

    U->>C: opens folder
    C->>H: GET /folders/:folderId/notes (session cookie)
    H->>H: derive userId from session (not from URL)
    H->>S: getNotesInFolder(userId, folderId)
    S->>D: SELECT ... WHERE owner_id=$1 AND folder_id=$2 (JOIN folders)
    D-->>S: matching rows only (0 rows if not owner)
    S-->>H: notes + folder name
    H-->>C: flat DTO array
    C-->>U: renders note list
```
*The ownership predicate travels from session to query untouched — the URL never gets a vote on whose data comes back.*

## What's actually important here

**Expensive to reverse:**
- **Where `owner_id` lives.** Once notes exist without a direct `owner_id` column — relying only on the join through `folders` — every query, index, and mental model in the codebase assumes that shape. Adding it back later means a backfill across every existing row plus rewriting every query that skipped it, while production traffic keeps writing new rows the old way in the meantime.
- **Cascade semantics.** `ON DELETE CASCADE` vs `RESTRICT` vs `SET NULL` is a promise about what happens to real user content. Changing it after users have folders full of notes means deciding, retroactively, whether past deletions should have behaved differently — there's no clean migration for "we used to silently delete your notes and now we don't," because the notes that already got deleted stay deleted.
- **The ownership predicate itself existing as a first-class, structural check** — a service function whose signature requires an owner argument, a query that filters on it — versus ownership being something individual engineers remember to check. Retrofitting that discipline into a codebase where thirty endpoints already query notes directly by ID is a much bigger project than building it in from row one.

**Cheap to change later:**
- Whether you use Drizzle, Prisma, or hand-written SQL to express the same join — the join and the constraint are what matter, not the syntax that produced them.
- Whether the API response nests or flattens the folder name — a real decision worth making deliberately (see above), but one you can change with a version bump and a client update, not a schema migration.
- REST route shape (`/folders/:id/notes` vs `/notes?folderId=:id`) — see the REST ladder linked below for how to think about this properly, but it doesn't touch the data model at all.

## The workflow (copy this)

1. Read the requirement out loud and underline every word that implies a relationship or a boundary — "your," "belongs to," "shared," "organize into" are all relationship words hiding in plain English.
2. Name every entity, including the ones the ticket doesn't say the word for (here: the owner, implied by "your own stuff").
3. For every relationship, decide direction and cardinality: which side is "one," which side is "many," and which table gets the foreign key (always the "many" side).
4. Write the wrong model first — the shape you'd reach for on the frontend — and name the specific bug each shortcut causes, not just "it's not normalized."
5. Write the real DDL: primary keys, foreign keys with an explicit `ON DELETE` choice, `NOT NULL` and `CHECK` constraints, and an index on every foreign key you'll filter on.
6. Trace the primary read query end to end — component, request, handler, validation, service, query, response, render — and make sure the ownership predicate appears in the query, not just in a comment or an `if` statement somewhere upstream.
7. Trace the primary write/mutate path the same way, and check that it re-verifies ownership on write, not just on read.
8. Write one sentence naming what's expensive to reverse here and one naming what's genuinely cheap.

## Produce the artifact

Design a **shared reading list app**: people organize saved articles into lists (a list has a name and belongs to one person), and a list can optionally be shared read-only with specific other people by email.

- Write the wrong model first: what's the sticky-note version and what's the array-of-IDs version for *this* system specifically? (Hint: sharing adds a new place the array-of-IDs mistake tends to reappear — resist making `shared_with` a text array on the list.)
- Write real DDL for `users`, `lists`, `articles`, and whatever table sharing actually requires.
- Decide and justify `ON DELETE` semantics for articles-in-a-list and for a share when the sharing user's account is deleted.
- Narrate the end-to-end flow for "a shared-with user views a list they don't own" — pay close attention to what your ownership predicate has to become once "owner" and "someone allowed to view it" are no longer the same check. (You're not expected to fully solve this yet — L05 is where this gets its real treatment. Just notice where your one-owner predicate from this lesson stops being sufficient.)

## Pitfalls

- **Trusting a `folderId` from the request body or URL without checking it belongs to the acting user.** This is the single most common way this kind of feature gets exploited — not through some clever attack, just a raw `PATCH` request with someone else's folder ID.
- **Filtering ownership only in the frontend** ("we just don't show other folders in the sidebar"). The API endpoint is reachable directly regardless of what the UI renders; if the query doesn't filter by owner, the data isn't protected, it's just hidden from people who don't know how to open devtools.
- **Forgetting to index the foreign key.** A `folder_id` column without an index turns "get all notes in this folder" into a sequential scan the moment the table has any real size — the constraint gives you correctness, the index gives you speed, and you need both.
- **Choosing `CASCADE` by default because it's the path of least resistance in a migration tool**, without treating it as the product decision it is.
- **Nesting deeply "for convenience"** — returning a note with its full folder object with its full owner object embedded — and then discovering every note in a list response now carries a duplicate copy of data that hasn't changed since the first note.

## Terms used

- **Foreign key** — a column on the child row holding the primary key of the parent row, enforced by the database.
- **Cardinality** — the shape of a relationship: one-to-one, one-to-many, many-to-many. This lesson covers one-to-many.
- **Update anomaly / insertion anomaly** — bugs caused by a fact being duplicated (or missing an anchor row) instead of living in one place.
- **Ownership predicate** — the `WHERE owner_id = $1` clause that scopes a query to what the caller may see; it recurs through every lesson in this guide.
- **`ON DELETE CASCADE` / `RESTRICT` / `SET NULL`** — the three foreign-key behaviors Postgres offers when a parent row is deleted.
- **N+1 query problem** — fetching a list, then firing one additional query per row instead of a single joined query.
- **DTO (data transfer object)** — the shape returned over the wire, distinct from the table shape it was built from.

## Going deeper

- [data-modeling L01 — Entities, Attributes, Relationships](../../data-modeling/lessons/L01-er-sketch.md): the general vocabulary this lesson used concretely — go here for the abstract treatment of cardinality, surrogate keys, and why foreign keys are enforced promises.
- [data-modeling L02 — Normalization and the Shape of Truth](../../data-modeling/lessons/L02-normal-forms.md): the wrong model #1 in this lesson (`folder_name` as text) is a textbook update/insertion anomaly — this lesson formalizes exactly that failure and names the normal forms that fix it.
- [permissions-in-practice L04 — Check at the Query Layer](../../permissions-in-practice/lessons/L04-check-at-the-query-layer.md): the ownership predicate you just wrote by hand (`WHERE owner_id = $1`) is this lesson's whole subject — go here to see it generalized into scoped repositories and defended against the IDOR failure by name.
- [query-optimization L6 — Joins and the N+1 Trap](../../query-optimization/lessons/L06-joins-and-n-plus-one.md): this lesson showed you one N+1 and its join-based fix; that ladder goes deep on join strategies and how to spot N+1 from query logs at scale.
- [rest L02 — URI Design and Resource Modeling](../../rest/lessons/L02-uri-design-and-resource-modeling.md): once your data model has a real ownership spine, deciding whether `notes` should nest under `/folders/:id/notes` or live flat at `/notes?folderId=` is a REST design question — this is where that gets its own treatment.

## Check yourself

<details>
<summary>1. Why can't a text array of note IDs on the `folders` table serve as a foreign-key relationship?</summary>

Because the database has no mechanism to enforce that every ID in the array corresponds to a real, currently-existing row in `notes` — nothing stops a stale or invalid ID from sitting in the array. It also can't be indexed the direction you actually query ("what folder is this note in"), and moving a note between folders becomes two separate read-modify-write operations instead of one atomic update, which races under concurrent writes.
</details>

<details>
<summary>2. Why does `notes` carry its own `owner_id` column instead of relying on `folder_id -> folders.owner_id` to imply the owner?</summary>

Two reasons: every ownership-filtered query on notes can filter directly on an indexed `owner_id` column instead of joining out to `folders` first, and having it as an independent column lets the service layer check "does this note's owner match its folder's owner" as an explicit invariant at write time, rather than that fact only ever existing implicitly through a join.
</details>

<details>
<summary>3. What's the concrete product difference between `ON DELETE CASCADE` and `ON DELETE RESTRICT` on `notes.folder_id`?</summary>

`CASCADE` means deleting a folder silently deletes every note inside it — fast, but destructive without an extra confirmation step. `RESTRICT` means the database refuses to delete a folder that still contains notes, forcing the product to require the user to empty or reassign the folder's notes first — safer, but it pushes a UX decision (what happens to the notes?) onto whoever builds the delete flow.
</details>

<details>
<summary>4. Why does the flow in this lesson derive `userId` from the session instead of accepting it as a request parameter?</summary>

Because a request parameter is something the client asserts about itself, and a client can assert anything — including someone else's user ID. A session (or verified token) is resolved server-side from a value the server trusts, so it can't be spoofed by changing a query string or JSON body. Any endpoint that reads "whose data is this" from a client-supplied field instead of the session has no real ownership check at all.
</details>

<details>
<summary>5. What specifically goes wrong in the N+1 example, and what's the one-sentence fix?</summary>

Fetching the list of notes with one query, then looping over each note to fetch its folder name individually, turns a single screen load into N+1 round trips to the database — one for the list, one per row. The fix is a single query with a join that returns the folder name alongside each note in one round trip.
</details>

## TL;DR

"You only see your own stuff" is a modeling requirement, not a UI nicety — build an `owner_id` foreign key that the database enforces, not a convention your application code has to remember. Avoid the two frontend-shaped traps: a name stored as text instead of a real parent row (breaks renames, breaks insertion of empty folders, enforces nothing), and an array of child IDs on the parent (can't be a foreign key, can't be indexed the direction you query, races on concurrent writes). Put the foreign key on the child, index it, and choose your `ON DELETE` behavior as a product decision you can defend out loud. Then carry the ownership predicate — `WHERE owner_id = $1` — into every query on the chain, derived from the session, never from the URL, so an unauthorized row is never fetched in the first place instead of being caught after the fact.

---

**Previous:** [L01 — One Table, One Trip: The Shape of a Single Entity](./L01-one-table-and-the-whole-chain.md)
**Next:** [L03 — The Join Table Is a Noun: Many-to-Many and Its Hidden Attributes](./L03-many-to-many-is-an-entity.md)
