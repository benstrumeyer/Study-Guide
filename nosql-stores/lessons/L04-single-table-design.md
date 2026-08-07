# Single-table design

> Design your table around your access patterns — not around your entities — and every query becomes a fast key lookup instead of a slow scan.

## Intuition

Imagine a filing cabinet with one drawer. Instead of separate folders for "customers," "orders," and "line-items," every piece of paper goes in that one drawer. What makes it work is the *label* you put on each sheet. A customer sheet is labeled `CUSTOMER#42 / PROFILE`. An order for that customer is labeled `CUSTOMER#42 / ORDER#99`. All orders for that customer sit next to each other alphabetically, so pulling them is a single grab — flip from `ORDER#` to `ORDER#~` and you have them all.

DynamoDB's single-table design is exactly that filing cabinet. The "label" is a composite key: a **partition key (PK)** tells DynamoDB which drawer the data lives in, and a **sort key (SK)** determines the order within that drawer. Because every query runs within one partition, it's always O(log n) on a B-tree — never a full-table scan.

## What's actually happening

DynamoDB is a key-value store at heart, but one where the value can be queried by a *hierarchical* key. Each item has a mandatory **PK** (the partition — determines which physical node stores the item) and an optional **SK** (the sort — determines the item's position in a sorted B-tree within that partition).

**Why single-table?** In a relational database you'd normalize into three tables (`users`, `posts`, `comments`) and JOIN them at query time. JOINs are expensive and DynamoDB doesn't have them. The trick is to push the "relationship" into the keys at *write time*, so reads are pure key lookups:

| Access pattern | PK | SK condition | Result |
|---|---|---|---|
| User profile | `USER#<id>` | `= PROFILE` | 1 item |
| Posts by user | `USER#<id>` | `begins_with(POST#)` | N items |
| Comments on post | `POST#<id>` | `begins_with(COMMENT#)` | N items |

Each pattern maps to a single `Query` call. No secondary indexes, no scans, no joins.

**The key design rules:**
1. **Start with access patterns** — enumerate every screen/query before touching the schema. In relational design you model entities first; here you model *questions*.
2. **Overload PK/SK** — the same `PK` and `SK` attributes store different entity types. A `USER#u1` partition holds both the profile (`SK=PROFILE`) and that user's posts (`SK=POST#p1`).
3. **Hierarchical sort keys** — `begins_with(SK, 'POST#')` exploits the sorted B-tree to retrieve all items of a given type within a partition.
4. **One table per application** — mixing entity types reduces round-trips and lets you fetch related data in one API call (e.g., a post + its comments = two queries, one per PK partition).

**What single-table doesn't solve:** ad-hoc queries, analytics, or access patterns you didn't anticipate at design time. If you need "all posts across all users" you'd add a **GSI** (Global Secondary Index) or a dedicated scan table. The discipline of writing down every access pattern *first* is the whole practice.

## Walkthrough

The PoC models a mini blogging app: users, posts, and comments — all in one DynamoDB table called `poc_single_table`.

**Table structure.** Every item shares two attributes: `PK` and `SK`. The pattern looks like this:

```
USER#u1 / PROFILE          → { name, email }
USER#u1 / POST#p1          → { title, createdAt }    ← user u1 owns post p1
USER#u1 / POST#p2          → { title, createdAt }
POST#p1  / META            → { authorId, title }     ← post metadata
POST#p1  / COMMENT#c1      → { body, authorId }
POST#p1  / COMMENT#c2      → { body, authorId }
```

**Server (`server.ts`).** Five routes built with Fastify and the AWS SDK v3 (`@aws-sdk/client-dynamodb`):
- `POST /seed` — creates the table (if absent) via `CreateTableCommand` then `PutItemCommand`s all 13 seed items.
- `POST /reset` — drops + recreates the empty table.
- `GET /user/:userId` — queries `PK=USER#<id> AND SK=PROFILE` for a single profile item.
- `GET /user/:userId/posts` — queries `PK=USER#<id> AND begins_with(SK, "POST#")` to return all posts owned by that user.
- `GET /post/:postId/comments` — queries `PK=POST#<id> AND begins_with(SK, "COMMENT#")` for every comment on a post.
- `GET /table` — a full `ScanCommand` used only as a teaching aid so the UI can show the raw table.

Every route wraps its DynamoDB call in try/catch; on `ECONNREFUSED` (DynamoDB Local not running) it returns `503` with `hint: 'run npm run up:dynamo first'` — exactly like the be-db reference pattern.

**Client (`Demo.tsx`).** Four tabs, one per access pattern:

1. **Raw table** — seeds data then renders every item with colour-coded PK and SK badges. This is the "see the whole filing cabinet" view — the fastest way to understand why single-table looks chaotic until you read the keys.

2. **User profile** — pick Alice / Bob / Carol, click Run. One query, one item. The key condition shown is `PK = USER#<id>, SK = PROFILE`.

3. **Posts by user** — same user picker. Returns all `POST#` items in that user's partition — no knowledge of post IDs required.

4. **Comments on post** — pick a post by title. Returns all `COMMENT#` items in that post's partition. The comment items carry `authorId` rather than denormalizing the full user name — a deliberate tradeoff (you'd add a batch-get or a GSI if you needed to show author names inline).

**Edge cases handled:**
- DynamoDB not running → 503 with a hint banner in the UI.
- Empty table before seeding → "Seed data" button shown; Run query is hidden.
- User with no posts (Carol, `u3`, has no post items) → returns empty array, displayed as "no posts."

## Tools

- **`@aws-sdk/client-dynamodb`** — the official AWS SDK v3 DynamoDB client; use `DynamoDBClient` + command objects (`QueryCommand`, `PutItemCommand`, `ScanCommand`, etc.) for all table operations.
- **`@aws-sdk/util-dynamodb`** — `marshall` converts a plain JS object to DynamoDB's `{ S: "...", N: "..." }` attribute map; `unmarshall` reverses it. Use them at every read/write boundary so your code stays clean.
- **DynamoDB Local** (`amazon/dynamodb-local` Docker image) — a full DynamoDB emulator that runs offline; pointed at by `DYNAMO_ENDPOINT=http://localhost:8000`. Use for all local development; the PoC's `npm run up:dynamo` starts it.
- **AWS CLI / NoSQL Workbench** — `aws dynamodb scan --table-name poc_single_table --endpoint-url http://localhost:8000` dumps the raw table from the terminal; NoSQL Workbench is the GUI equivalent — both are indispensable for inspecting what's actually stored.
- **Chrome DevTools → Network** — watch the Fetch requests to `/user/u1/posts` vs `/post/p1/comments`; both return in <5 ms because they're pure key queries, not scans.
- **`begins_with` in KeyConditionExpression** — the sort key operator that turns a prefix into a range scan on the B-tree. It's how one partition serves multiple entity types without a GSI.
- **Fastify** — the HTTP layer; registers one router per access pattern, gracefully degrades to 503 if DynamoDB is unreachable.
