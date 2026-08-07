# One Table, One Trip: The Shape of a Single Entity

> Design the smallest possible system end to end, so you see the entire chain in one piece before anything gets complicated.

**Tier:** Beginner
**Lesson handle:** one-table-and-the-whole-chain

## The system you're designing

A product manager drops this in a Slack message:

> "People should be able to keep a list of things to do, mark them done, and not lose them."

That's it. No schema, no wireframe, no API contract. That sentence is deliberately vague, because every real requirement you'll ever get starts this vague. Your job is to turn it into something a database can enforce and something a React component can render — a personal task tracker: add a task, see your list, mark a task done, filter by status.

It sounds trivial. It is trivial, structurally — one entity, one table. That's exactly why it's the right place to start: with only one moving part, you can see every decision you're making instead of having it buried under joins and permissions. Every later lesson in this guide adds one more moving part on top of what you learn here.

## Intuition

On the frontend, a task is an object. You've built this a hundred times:

```ts
const task = { id: 1, title: "Buy milk", status: "open" };
```

You push it into an array, React re-renders, done. The object doesn't "resist" being shaped wrong — JavaScript will happily hold `{ title: "" }` or `{ sttaus: "open" }` (typo and all) and never complain. Nothing enforces anything; the shape is just whatever you typed last.

A database table is a different kind of object holder. A table doesn't store *a* task, it stores a *promise about every task*: every row has a title, every row has a status, and that status is one of a fixed small set of values. The database enforces that promise on every single write, forever, from every client that ever talks to it — not just the one you're looking at right now. That's the whole mental shift this lesson is trying to install: on the frontend you *describe* shape; on the backend you *enforce* it.

Five decisions fall out of turning "things to do" into a table, and they fall out of literally *any* entity you will ever model, no matter how big the system gets later:

1. **Identity** — how do you name one row so it's never confused with another?
2. **Types** — what *kind* of value is each fact (text, a fixed vocabulary, a timestamp)?
3. **Nullability** — which facts must always be present, and which are allowed to be missing?
4. **Defaults** — what value does a fact take when nobody said anything about it?
5. **Time** — when did this row come into being, and when (if ever) did it change state?

Every table you will ever design, from here through the last lesson in this guide, is an answer to those five questions. The rest of this lesson is just working through them once, carefully, on the simplest possible entity.

## Modeling it

### The wrong model first

Here's the schema a frontend engineer reaches for on day one, because it's the shape that requires the least new thinking — it's just the client-side object, shipped to Postgres unchanged:

```sql
CREATE TABLE tasks (
  id   SERIAL PRIMARY KEY,
  data TEXT
);
```

Where `data` holds `'{"title":"Buy milk","status":"open"}'` — the whole task, serialized. This isn't a strawman; it's the natural instinct when a task *is*, in your head, just an object. Why wouldn't you store the object?

Walk through what breaks:

- **You cannot filter by status without parsing every row.** "Show me open tasks" becomes `SELECT * FROM tasks` followed by a JS loop that does `JSON.parse(row.data).status === 'open'` on every row in the table. That's not a database query, that's a full table scan disguised as one, done in the wrong process.
- **You cannot index anything.** An index lets Postgres jump straight to matching rows instead of reading every one. But an index is built on a *column* — a value the engine can compare directly. There is no column here to build one on; `status` is buried inside a string that means nothing to the query planner.
- **The database cannot reject a task with no title.** `INSERT INTO tasks (data) VALUES ('{"status":"open"}')` succeeds. Nothing stops it — `data` is just text, and empty-ish text is still text. The bug shows up three screens later, when something renders `task.title.toUpperCase()` against `undefined`.
- **Two clients can silently disagree on the shape.** Say a second developer, working from a slightly older branch, writes `{"title":"...","state":"open"}` — `state`, not `status`. Both rows sit in the table looking equally valid, because the database has no idea a key is supposed to be named `status`. The bug isn't a crash on write; it's a crash on *read*, in whichever component eventually assumes every row has `.status`, weeks later, for reasons nobody can immediately trace back to this table.

> **Common misconception:** "It's fine, I'll just validate the JSON in my application code before every write." You can — but every *other* piece of code that ever writes to this table (a script, a migration, a teammate's PR, a different service six months from now) has to remember the same rule, correctly, forever, with no help from the database. A rule enforced by convention is a rule that will eventually be broken by someone who never read the convention.

The one-line version of the lesson, worth remembering for every lesson after this one:

> **A column is a promise the database enforces. A blob is a promise nobody keeps.**

### The real model

```sql
CREATE TABLE tasks (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title        TEXT NOT NULL CHECK (length(trim(title)) > 0),
  status       TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'done')),
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  completed_at TIMESTAMPTZ
);
```

Walk it constraint by constraint, naming the exact bug each one makes impossible:

- **`id UUID PRIMARY KEY DEFAULT gen_random_uuid()`** — identity. A primary key is a value that is stable (it never changes once assigned), unique (no two rows ever share it), and never reused (even after a row is deleted, its id is retired for good). `DEFAULT gen_random_uuid()` means the database itself generates the id at insert time, so the client never has to invent one — which matters the moment two clients might otherwise generate colliding ids. This makes it impossible for two different tasks to be silently treated as "the same row" by a foreign key or an update statement later.

- **`title TEXT NOT NULL CHECK (length(trim(title)) > 0)`** — the fact that matters most, made mandatory. `NOT NULL` makes it impossible to insert a task with no title at all. The `CHECK` goes one step further: it makes it impossible to insert a task whose title is `''` or `'   '` — a value that is *technically* not null but is exactly as useless as null would have been. Without this line, "cannot reject a task with no title" from the wrong model above is still true even after you add `NOT NULL` alone.

- **`status TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'done'))`** — a fixed vocabulary, not free text. This makes it impossible to end up with a task whose status is `'Open'`, `'closed'`, `'pending'`, or a typo — every one of those would otherwise be a row that every future `WHERE status = 'open'` query silently fails to match, and nobody would get an error; the row would just vanish from every filtered view. `DEFAULT 'open'` answers the "what happens when nobody said anything" question directly: a brand-new task is open unless the client explicitly says otherwise.

- **`created_at TIMESTAMPTZ NOT NULL DEFAULT now()`** — every row remembers when it was born, without the client having to supply it (and without trusting the client's clock, which may be wrong, in the wrong timezone, or manipulated). `TIMESTAMPTZ`, not `TIMESTAMP`, stores an absolute point in time rather than a naive wall-clock reading — this makes it impossible for the same instant to render as two different times depending on which server's local timezone happens to be reading the column.

- **`completed_at TIMESTAMPTZ`** — deliberately nullable, with no default. A task that has never been completed has *no* completion time; `NULL` here doesn't mean "missing data," it means "this event hasn't happened yet," which is a true fact, not an error. Forcing a non-null default here (say, `'1970-01-01'`) would make it impossible to tell "never completed" apart from "completed at the Unix epoch" — a bug you'd only discover the first time someone actually queries recently-completed tasks and gets garbage in the result.

**Surrogate vs. natural key.** The id is a *surrogate* key — a value invented purely to identify the row, with no meaning outside the database. The alternative would be a *natural* key: using some fact about the task itself, like `title`, as the primary key. Don't do that here. Titles collide constantly ("Buy milk" is a task two different users will both create), titles change (a user retitles a task, and if title were the primary key, that "update" would actually have to be a delete-and-reinsert, breaking every foreign key that pointed at the old title), and titles are exactly the kind of value a UI lets a user edit freely — which a primary key should never be. The rule generalizes: if a value is something a user is allowed to change their mind about, it is a bad candidate for a primary key.

*(If you know EF Core: this DDL is the SQL equivalent of `[Key]` on `Id` plus `HasCheckConstraint(...)` in `OnModelCreating` — the constraint lives in the same place, just expressed as raw DDL instead of Fluent API.)*

```mermaid
erDiagram
    TASKS {
        uuid id PK
        text title "NOT NULL, non-empty"
        text status "NOT NULL, one of open/done"
        timestamptz created_at "NOT NULL, defaults to now()"
        timestamptz completed_at "nullable"
    }
```
*One entity, five decisions: identity, a mandatory fact, a fixed vocabulary, a default, and an honestly-nullable timestamp.*

## The flow, end to end

This is the first time in this guide you'll trace a user action all the way from a click to a database row and back. Go slowly — every later lesson assumes you can do this trace without help.

**The scenario:** a user types a task title into a form and hits "Add."

1. **Component.** A `TaskForm` component holds the input's value in local state. On submit, it doesn't touch the database — it can't; the browser has no database connection. It calls a typed function, something like `createTask(title: string): Promise<Task>`, which wraps a `fetch`:

```ts
async function createTask(title: string): Promise<Task> {
  const res = await fetch("/tasks", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title }),
  });
  if (!res.ok) throw new Error(`Failed to create task: ${res.status}`);
  return res.json();
}
```

2. **Route.** The request lands on a Fastify server listening on some port, and Fastify's router matches `POST /tasks` to exactly one handler function. This is the same routing step every backend does, regardless of framework — a method and a path pick one function out of however many the server knows about.

3. **Validation, at the boundary.** Before any application logic runs, a zod schema checks the request body's *shape*:

```ts
import { z } from "zod";

const createTaskBody = z.object({
  title: z.string().trim().min(1, "title is required"),
});
```

If the body is `{}`, or `{ "title": "" }`, or `{ "title": 123 }`, zod rejects it right here, before a single line of your own logic runs, and the handler responds `400 Bad Request` with a message naming what was wrong. This is deliberate: the boundary is the one place in the whole system guaranteed to see *every* request, so it's the cheapest place to reject garbage — cheaper than discovering it three layers deeper as a confusing database error.

4. **Service.** Once the shape is valid, a small service function decides what a *new* task actually looks like — applying defaults that are about business meaning, not just column mechanics:

```ts
async function createTask(title: string) {
  return db.insert(tasks).values({ title }).returning();
}
```

Notice `status` and `created_at` aren't set here at all — they don't need to be, because the table itself already defaults them. The service's job is to decide *what* to insert, not to re-derive facts the schema already guarantees.

5. **Query.** Drizzle (the query builder used in this guide) turns that call into exactly one parameterized SQL statement:

```sql
INSERT INTO tasks (title) VALUES ($1) RETURNING *;
```

Parameterized means `$1` is bound to the actual title value separately from the SQL text — the title never gets glued into a string and re-parsed as SQL, which is what closes off SQL injection. `RETURNING *` matters too: it means the insert and the read-back happen in a single round trip, so the handler gets the full row — including the `id` and `created_at` the database just generated — without a second query.

6. **Table.** The row lands in `tasks`. This is the one moment in the whole chain where the five modeling decisions from the previous section actually get enforced — if `title` had come through as `''`, the `CHECK` constraint would reject the insert right here, and the driver would surface a specific Postgres error code back up through Drizzle.

7. **Response shape.** The handler doesn't just forward the raw database row to the client. It maps it to a response DTO — a shape chosen for what the client needs, not for what the table happens to contain:

```ts
type TaskDTO = {
  id: string;
  title: string;
  status: "open" | "done";
  createdAt: string;
};

function toTaskDTO(row: typeof tasks.$inferSelect): TaskDTO {
  return {
    id: row.id,
    title: row.title,
    status: row.status as "open" | "done",
    createdAt: row.createdAt.toISOString(),
  };
}
```

Small detail worth noticing already, even at this scale: `created_at` (database, snake_case, a `Date`) becomes `createdAt` (wire, camelCase, an ISO string). The response shape and the storage shape are not obligated to match, and here they already don't, slightly.

8. **Render and mutate.** The handler sends `201 Created` with the DTO as JSON. Back in `TaskForm`, the `await createTask(title)` call resolves with that DTO, and the component reconciles it into local state — pushing the new task into the list the `TaskList` component renders, and clearing the form's input.

```mermaid
sequenceDiagram
    participant U as User
    participant C as TaskForm (React)
    participant H as Fastify handler
    participant V as zod schema
    participant S as Service
    participant D as Postgres

    U->>C: types title, clicks Add
    C->>H: POST /tasks { title }
    H->>V: parse(body)
    alt invalid shape
        V-->>H: validation error
        H-->>C: 400 Bad Request
    else valid
        V-->>H: { title }
        H->>S: createTask(title)
        S->>D: INSERT INTO tasks (title) VALUES ($1) RETURNING *
        alt CHECK constraint fails
            D-->>S: 23514 constraint violation
            S-->>H: throws
            H-->>C: 500 Internal Server Error
        else success
            D-->>S: new row
            S-->>H: row
            H-->>C: 201 Created, TaskDTO
            C->>C: append task to list, clear input
        end
    end
```
*The whole chain for one click: component, route, validation, service, query, table, response, render.*

**What would 400 vs. 500, concretely:** an empty or missing title fails at step 3 (zod) and never reaches the database at all — that's a `400`, because the *caller* sent something wrong, and the message can say exactly what. A title that *passes* zod's check but somehow still trips the database's `CHECK` constraint (say, a title that's all whitespace zod's `.trim()` should have already caught, or a constraint added later that the API layer doesn't yet know about) is a `500`, because at that point the server's own validation logic disagreed with the database's — a bug in *your* code, not the caller's request. A well-modeled system tries hard to make that second case never happen, by keeping the validation layer and the schema's constraints saying the same thing.

## What's actually important here

Not every decision in this lesson deserves the same amount of your attention. Some are expensive to reverse — they touch every row already written, every query already deployed, every client already integrated. Others are free to change on a Tuesday afternoon.

**Expensive to reverse:**
- **The primary key type and generation strategy.** Once other tables start referencing `tasks.id` with foreign keys (starting next lesson), changing from `UUID` to `SERIAL` — or vice versa — means rewriting every referencing column, every index, and probably every client that parses the id as a particular type.
- **The status vocabulary.** `'open' | 'done'` baked into a `CHECK` constraint (and mirrored in every client's type) is cheap to extend (adding `'archived'` is one migration) but expensive to *rename* — every stored row, every query, and every frontend switch statement that compares against the literal string `'done'` has to change in lockstep, atomically, or you get a window where two meanings of the same word coexist in production.
- **Whether timestamps are `timestamptz`.** Storing naive `TIMESTAMP` instead of `TIMESTAMPTZ` is a decision that's silently wrong from day one and gets *more* expensive to fix the longer you wait, because every row already written is ambiguous about which timezone it meant.

**Cheap to change:**
- **Fastify vs. Express.** The request still arrives, still gets routed, still gets validated the same way conceptually — swapping the framework touches the wiring, not the model.
- **Folder layout.** Whether `createTask` lives in `services/tasks.ts` or `lib/tasks/create.ts` has zero effect on what gets stored or how a client sees it.
- **Whether `status` is a Postgres `ENUM` type instead of `TEXT` + `CHECK`.** Both enforce the same vocabulary; the tradeoff (an `ENUM` needs an `ALTER TYPE` to add a value, a `CHECK` needs an `ALTER TABLE ... DROP CONSTRAINT / ADD CONSTRAINT`) is a minor operational detail, not a data-integrity one.

The pattern to notice, because it recurs in every lesson from here on: decisions about the *shape of stored facts* are expensive, because every existing row is a witness against you changing your mind. Decisions about *how code is organized to produce those facts* are cheap, because no data depends on them.

## The workflow (copy this)

1. State the requirement as vaguely as the PM actually gave it to you — don't pre-solve it in your head.
2. Name the one entity (or the very few entities) in that sentence. Resist adding entities the sentence doesn't ask for.
3. For each entity, answer the five questions: identity, types, nullability, defaults, time.
4. Write a wrong model first — the one your frontend instinct reaches for — and name the specific bug each flaw causes, not just "this is bad practice."
5. Write the real DDL, and for every constraint, name the exact bug it makes impossible.
6. Trace one primary user action all the way from the UI event to the table and back, naming every hop.
7. Sort your decisions into expensive-to-reverse and cheap-to-change, and say so out loud.

## Produce the artifact

Design a **notes** app with a single entity: `Note { id, body, pinned, created_at }`. Before writing DDL:

1. Write a wrong model first, in the same style as this lesson's — pick a plausible frontend-shaped mistake (hint: think about what happens if `pinned` is stored as the string `"true"` instead of a boolean, or if `body` has no length limit at all).
2. Write the real DDL, naming the bug each constraint prevents.
3. Decide: should `pinned` have a default? Should `body` be allowed to be empty (a note is not a task — does "no title" even apply)?
4. Trace the "pin a note" action end to end, the way this lesson traced "add a task" — component, request, validation, service, query, table, response, render — and note what's different about updating a row versus inserting one (what does the client already have that it didn't have on create?).
5. Sort your decisions into expensive-to-reverse and cheap-to-change.

## Pitfalls

- **Treating "no constraints yet" as neutral.** Skipping `NOT NULL` and `CHECK` "for now, we'll add validation later" doesn't delay the cost — it just moves the bug from "insert rejected with a clear error" to "a null crashes some component three weeks from now, far from the code that let the null in."
- **Reaching for `JSONB` because it's flexible.** `JSONB` is a real, useful Postgres type (you'll meet it properly once you need genuinely schema-loose data) — but reaching for it here, on a task's `title` and `status`, is the same mistake as the wrong model above, just with better tooling around the parsing.
- **Using `SERIAL` out of habit and never reconsidering it.** Auto-incrementing integers are fine for a single-writer toy project, but they leak information (row count, insert order) and don't behave well the moment two independent clients might generate ids before talking to the server — a problem `UUID` sidesteps for free.
- **Forgetting the response DTO is a choice.** It's tempting to `res.json(row)` straight from the database result and call it done. That works today and quietly welds your API's public shape to your table's internal shape — the first time you need to rename a column for storage reasons, you'll discover every client is depending on the old name.
- **Confusing "validated on the client" with "validated."** Client-side validation is a UX courtesy for the honest user. The zod schema at the server boundary is what actually protects the table — anyone can skip your form and call the endpoint directly.

## Terms used

entity · attribute · primary key · surrogate key · natural key · constraint · CHECK constraint · UNIQUE constraint · index · validation at the boundary · service layer · DTO · response shape

## Going deeper

- **[data-modeling — Rung 1, Entities, Attributes, Relationships](../../data-modeling/_index.md)** — this lesson worked one entity by hand; that rung generalizes identity, cardinality, and foreign-key enforcement to a whole domain sketch. Go there once you're ready to model more than one noun at a time (which is next lesson).
- **[backend — Level 1, The Request/Response Lifecycle](../../backend/_index.md)** — if any hop in "the flow" section felt hand-waved (what a status code actually communicates, what "stateless" means), that level builds the request/response model from true zero.
- **[backend — Level 4, Relational Data, SQL, and Transactions](../../backend/_index.md)** — for the fuller treatment of constraints, indexes, and the N+1 problem this lesson only introduced; it's the natural next depth stop once you're modeling more than one table.
- **[postgresql — Rung 1, Relational Foundations and the Query Mental Model](../../postgresql/_index.md)** — for NULL's three-valued logic and how a `SELECT` actually resolves clause by clause, which underlies why `CHECK (length(trim(title)) > 0)` behaves the way it does.
- **[rest — Rung 3, HTTP Methods and Status Codes](../../rest/_index.md)** — this lesson used `POST`, `201`, and `400` without dwelling on *why* those are the right choices; that rung is the fuller contract.

## Check yourself

<details>
<summary>1. Why does storing a whole task as one JSON blob column fail, specifically — not "it's bad practice," but the concrete bugs?</summary>

You can't filter or index on any field inside the blob without parsing every row in application code (no query pushdown to the database). The database can't reject a task with a missing or empty title, because it has no idea `title` is supposed to exist — `data` is just text to it. And two different clients can write different key names (`status` vs. `state`) into the same column, and the database has no way to notice the disagreement; it only surfaces as a crash later, wherever code assumes every row has the same shape.
</details>

<details>
<summary>2. What specific bug does `CHECK (length(trim(title)) > 0)` prevent that `NOT NULL` alone would not?</summary>

`NOT NULL` alone still allows `title = ''` or `title = '   '` — values that are present but functionally useless. The `CHECK` closes that gap by rejecting whitespace-only or empty strings at insert time, not just missing values.
</details>

<details>
<summary>3. Why is `title` a bad choice for a primary key, and what general rule does that illustrate?</summary>

Titles collide (two users can both create a task called "Buy milk") and titles change (a user retitles a task, which would force a delete-and-reinsert if title were the key, breaking anything that referenced the old value). The general rule: any value a user is allowed to freely edit is a bad primary key candidate — primary keys should be stable values nobody has a reason to change.
</details>

<details>
<summary>4. In the end-to-end flow, name one thing that would produce a 400 and one that would produce a 500, and explain why they're different.</summary>

An empty or missing `title` fails the zod schema at the validation boundary before the database is ever touched — that's a `400`, because the caller sent something invalid and the response can say exactly what. A title that passes validation but somehow still trips the database's `CHECK` constraint is a `500` — the server's own validation logic disagreed with what the database actually enforces, which is a bug in the server, not a mistake by the caller.
</details>

<details>
<summary>5. Why is the choice of `UUID` vs. `SERIAL` for the primary key expensive to reverse, while the choice of Fastify vs. Express is cheap?</summary>

The primary key type gets embedded into every foreign key that ever references this table, every index built on it, and every client that parses the id — changing it later means touching all of that in lockstep. The web framework only affects how a request gets routed to a handler function; it doesn't change what gets stored or what the API's contract looks like, so swapping it touches wiring, not data.
</details>

## TL;DR

Even a single-table system forces five real decisions — identity, types, nullability, defaults, and time — and every one of them is a promise the database enforces, not a suggestion your application code has to remember on its own. A JSON blob column looks like the natural extension of a frontend object, but it fails the moment you need to filter, index, or trust a shape; real columns with real constraints turn the database from a bucket into an enforcer. Tracing one action — add a task — from component through validation through the database and back is the whole shape of every flow in this guide, no matter how many tables get added later. And already, at this smallest possible scale, some choices (the key type, the status vocabulary, `timestamptz`) are expensive to reverse while others (the framework, the folder layout) are free to change — learning to tell them apart on sight is the actual skill this guide is teaching.

---

**Next:** [L02 — Who Owns This Row? One-to-Many and the Ownership Spine](./L02-ownership-and-one-to-many.md)
