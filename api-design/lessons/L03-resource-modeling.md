# Resource modeling & pagination

> A well-modeled API reads like sentences: "get the comments on post 7" maps directly to `GET /posts/7/comments`, errors always look the same, and paginating through a million rows never skips one.

## Intuition

Think of a library catalog.

- **Flat routes** (`/books`, `/authors`) are like separate index cards — simple, consistent, always accessible on their own.
- **Nested routes** (`/authors/3/books`) are like walking up to an author's shelf — the URL itself says "give me Alice's books." You reach for nested when the child resource only makes sense in context.
- **Pagination** is how a librarian hands you a thick catalog: "here are pages 1–10; tell me where you left off and I'll bring the next batch." Two strategies for "where you left off": *offset* ("skip the first 50") and *cursor* ("start after this exact row").
- **Error envelopes** are the library's standard slip: whatever went wrong, it always says title, code, and a human detail — not a blank stare.

## What's actually happening

**Resource hierarchy.** REST resources are nouns. Relationships between them map either as a flat pair (`/posts?userId=3`) or a nested path (`/users/3/posts`). The rule of thumb: nest when the child route only makes sense under the parent, and the parent ID is enough to scope the query. Go flat (query param) when clients need the child list independent of a specific parent.

**Error envelope.** HTTP status codes tell a client the *class* of problem. An envelope tells it the *details* in a machine-readable, consistent shape. RFC 7807 ("Problem Details for HTTP APIs") defines the pattern — `type`, `title`, `status`, `detail`. Every 4xx/5xx this API returns looks identical; clients never parse ad-hoc strings.

**Offset pagination.** The database executes `LIMIT n OFFSET k`. Simple to implement; requires a `COUNT(*)` for total pages. Fatal flaw: if a row is inserted on page 1 while you are reading page 2, every row shifts by one — you skip a row or see a duplicate. Fine for small or static data sets, wrong for live feeds.

**Cursor pagination.** The client holds an opaque pointer ("the last item I saw"). The query uses `WHERE (created_at, id) < $cursor ORDER BY created_at DESC` — a keyset filter. No row can be skipped or doubled regardless of concurrent inserts, because position is defined by a value in the data, not an arithmetic offset. Slightly harder to implement (no random-access "jump to page 5"), but the correct choice for any feed that changes.

**Field selection.** Clients often need three of your eight columns. Sending all eight wastes bandwidth and couples the client to your schema. A `fields=id,title,body` query param maps to a dynamic `SELECT` column list. The server validates the requested fields against an allowlist before building SQL.

**Content negotiation.** The `Accept` request header lets one endpoint serve JSON, CSV, or XML without URL pollution. This PoC serves JSON only, but the pattern is: inspect `Accept`, match the best available type, set `Content-Type` in the response.

## Walkthrough

The PoC has two sides: a Fastify backend (`server.ts`) and a React client (`Demo.tsx`).

**Server — schema & seed.** On startup, the server connects to PostgreSQL and creates three tables: `rm_users`, `rm_posts`, `rm_comments`. `rm_posts.user_id` is a foreign key into `rm_users`; `rm_comments.post_id` into `rm_posts`. If the DB is unreachable, `pool` is set to `null` and every route returns a `503` with a docker hint — the UI surfaces a banner.

**`GET /users`** — a flat list of all users, sorted by id. No pagination here because the user set is small and used as a filter dimension.

**`GET /users/:userId` (flat single-resource)** — returns one user or a `404` error envelope. Demonstrates that the same envelope shape handles all error classes.

**`GET /users/:userId/posts` (nested route)** — returns that user's posts directly. The URL communicates the ownership relationship; the query is simply `WHERE user_id = $1`. Clicking a user in the demo populates this panel.

**`GET /posts/:postId/comments` (deeper nesting)** — returns the comments for a specific post. First verifies the post exists (returns `404` if not), then queries comments. Clicking a post in the nested panel drills into comments.

**`GET /posts` (the pagination lab).** This is the heart of the PoC:
- `strategy=offset|cursor` — switches the SQL strategy entirely.
- `limit` — page size, clamped 1–50.
- `offset` (offset mode) — row skip count; the server also runs a `COUNT(*)` and returns `meta.total`.
- `cursor` (cursor mode) — base64-encoded ISO timestamp from the previous page's last row; the server decodes it and builds a keyset condition. Returns `meta.nextCursor` (encoded next page pointer) and a `links.next` URL.
- `userId` — a `WHERE p.user_id = $n` filter applied before pagination.
- `sort=asc|desc` — flips both `ORDER BY` direction and the keyset comparison operator.
- `fields` — comma-separated column names validated against an allowlist; maps to a dynamic `SELECT` list so omitted fields are never transmitted.
- Validation is done with Zod's `safeParse`; failures return a `400` envelope with the Zod issue array.

**Client interactivity.** The left panel lists users; clicking one fires `GET /users/:id/posts` and shows their posts. Clicking a post fires `GET /posts/:id/comments` in a drill-down panel. The right panel is the pagination lab: switch strategy, change limit/filter/sort/fields, and paginate. In cursor mode the client keeps a cursor stack (array of previous cursors) to enable "prev page."

**Cursor stability callout.** The amber box in the UI explains the ghost-row bug concretely: switch to offset, go to page 2; in the same moment a post is inserted — you'll see a row that was on page 1 reappear at the top of page 2. Cursor mode never does this.

**Error envelope display.** The lower-right box shows the exact JSON shape every error returns. Clients parse one branch, not a switch on status code strings.

## Tools

- **Fastify** — the HTTP server; used here for route registration and built-in schema-first validation hooks. Mounts at `/api/pocs/api-design.L03`.
- **pg (node-postgres)** — the PostgreSQL driver; `Pool` manages connection recycling. Use `pool.query(sql, params)` for parameterized queries — never interpolate user input into SQL strings.
- **Zod** — validates and types query params at the route boundary (`PaginationQuery.safeParse(req.query)`); the `.issues` array feeds directly into the error envelope's `issues` field for debuggable 400s.
- **PostgreSQL** — stores `rm_users`, `rm_posts`, `rm_comments`; handles both the `LIMIT/OFFSET` count query and the keyset `(created_at, id) < $cursor` condition natively. Use `EXPLAIN ANALYZE` in `psql` to confirm the keyset filter uses an index.
- **psql** — `\d rm_posts` to inspect the schema; `SELECT * FROM rm_posts ORDER BY created_at DESC LIMIT 5;` to verify seed data; test the cursor condition directly.
- **curl / HTTPie** — `curl "localhost:4000/api/pocs/api-design.L03/posts?strategy=cursor&limit=3"` then feed `meta.nextCursor` into the next call to manually walk pages. Fastest way to confirm cursor stability without the UI.
- **Chrome DevTools → Network** — inspect each request's query params and response JSON; confirm the `data` array shrinks when you remove fields, and that `meta.nextCursor` is present only when more pages exist.
- **Chrome DevTools → Application → Cookies / Storage** — not used here, but relevant when you add cursor persistence across sessions.
- **docker compose** — `docker compose --profile sql up -d` spins up the PostgreSQL container the PoC connects to. `docker compose logs db` if the connection fails.
