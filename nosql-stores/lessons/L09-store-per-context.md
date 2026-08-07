# Store-per-bounded-context

> Each domain in your system owns exactly one store chosen for its access pattern — not the store your team happens to know best, and not one giant database that must serve every read.

## Intuition

Think of the tools in a kitchen. A chef doesn't cook pasta, chop vegetables, and whip cream with the same knife. Each task has an instrument chosen for it — the cleaver, the chef's knife, the whisk. A polyglot data layer is the same idea: the *tool fits the job*, and owning the choice at the domain boundary means each bounded context can evolve independently.

The failure mode to avoid is the opposite: one Postgres instance (or one MongoDB cluster) serving every entity. That works until your activity-log table has 800 M rows and your session reads take 4 ms too long, and now you're adding indexes, partitions, and read replicas to a store that was never shaped for these access patterns.

## What's actually happening

A **bounded context** (the term comes from Domain-Driven Design) is a subsystem with its own model and its own language. The routing layer here implements that principle for data: each entity's CRUD is handled by the store whose data model, consistency guarantee, and performance profile matches the access pattern.

**Three concrete mappings in this PoC:**

| Entity | Store | Why it fits |
|---|---|---|
| `User` | **PostgreSQL** | Relational (email uniqueness, FK references from sessions and activities), strong ACID, schema changes are infrequent and intentional. |
| `Session` | **Redis** | Pure key/value, TTL-eviction replaces GC, sub-millisecond reads serve every authenticated HTTP request, no durability needed — a lost session costs a re-login, not data loss. |
| `Activity` | **MongoDB** | Append-only event log with a different payload shape per event type (`page_view` has `url`, `purchase` has `itemId + amount`). Storing these in Postgres requires nullable columns or a JSONB blob; in Mongo the document IS the schema, so new event types ship without migrations. |

The routing layer exposes a **`/routing-table` endpoint** that returns each entity's store assignment with its rationale — the documentation lives next to the code, not in a wiki.

**Graceful degradation** is a hard requirement because these three stores run in separate Docker profiles. If Postgres is down, `/users` replies with `503 + { hint: "run: docker compose --profile sql up -d" }` instead of crashing. Redis and MongoDB follow the same pattern. This is what makes the architecture safe to operate incrementally.

## Walkthrough

**Server (`server.ts`)** — a Fastify instance with five route groups:

1. `GET /health` — pings all three stores in parallel (`Promise.all`) and returns `{ postgres, redis, mongodb }` each `ok | down`. Used by the UI's health bar.
2. `GET /routing-table` — returns the static routing decision table with rationale, access pattern, and cost model for each entity. No DB hit needed; this is policy, not data.
3. **Postgres routes** (`POST /users`, `GET /users`) — connects via `pg.Pool` to `postgresql://poc:poc@localhost:5432/poc`. The table is created with `CREATE TABLE IF NOT EXISTS` on first use (idempotent, no migration tool needed for a PoC). The `ON CONFLICT (email) DO UPDATE` upsert means repeated inserts are safe.
4. **Redis routes** (`POST /sessions`, `GET /sessions/:id`) — connects via `ioredis`-compatible `createClient` from `redis`. `SET session:<id> <json> EX <ttl>` stores the session; `GET` + `TTL` on lookup shows remaining lifetime. A 404 reply means the key has expired.
5. **MongoDB routes** (`POST /activities`, `GET /activities`) — connects via the native `mongodb` driver. `insertOne` appends a document with a typed `payload` that varies per `type`. `GET /activities?userId=N` uses a filter; without `userId` it returns the 20 most recent globally.

Each store connection is lazy (connects on first use) and cached in module-level variables. A try/catch around the connect call emits the 503 + hint instead of propagating an unhandled error.

**Client (`Demo.tsx`)** — three color-coded panels (sky = Postgres, red = Redis, emerald = MongoDB), each independently operable:

- **Postgres panel**: type a name + email, click "Upsert user → Postgres". The response comes back tagged `store: "postgres"` with the row. Errors (offline, duplicate handled by upsert) surface in the operation log.
- **Redis panel**: set a userId + TTL in seconds, click "Create session → Redis". The returned `sessionId` populates an input; clicking "Lookup TTL" shows how many seconds remain. Wait until the TTL expires and re-lookup to see the 404.
- **MongoDB panel**: pick a userId + event type (page_view / button_click / purchase), click "Append event → MongoDB". The payload is pre-canned per type to show schema variation. Recent events list below.
- **Operation log** at the bottom tags every write/read with its store chip and success/failure.
- **Health bar** shows live store status with the exact Docker command to start a missing profile.

**Edge cases covered:**
- All three stores offline at boot → health bar shows all red; panels show italic "offline" messages; no crashes.
- Repeated `POST /users` with the same email → upsert, not a 409; safe to spam.
- Session lookup after TTL expiry → 404 with "Session not found or expired".
- MongoDB activities with different `type` values → each carries a different `payload` shape, demonstrating schema flexibility.

## Tools

- **Fastify** — the HTTP server; `registerRoutes` mounts all five route groups under the PoC prefix. Fast JSON serialization, built-in schema validation hooks, plugin model.
- **`pg` (node-postgres)** — the PostgreSQL driver. `Pool` manages connection pooling; raw SQL keeps the PoC transparent. Use `pool.query(sql, params)` with `$1`/`$2` placeholders for parameterized queries (SQL injection protection).
- **`redis` (node-redis v4)** — the Redis client. `createClient({ url })` + `await client.connect()`. Commands are `client.set(key, val, { EX: ttl })` and `client.get(key)` — fully typed. Use `client.ttl(key)` to inspect remaining lifetime.
- **`mongodb` (MongoDB Node.js driver)** — `MongoClient.connect()` → `client.db('name').collection('name')`. `insertOne`, `find().sort().limit().toArray()`. No ORM; the driver is the right level of abstraction for a PoC.
- **Zod** — validates every request body at the boundary. `z.object({ userId: z.number().int().positive() })` catches bad inputs before the store layer ever runs.
- **Docker Compose profiles** — `--profile sql` starts Postgres, `--profile cache` starts Redis, `--profile doc` starts MongoDB. Each profile is independent so you can test one store at a time.
- **`psql` / `pgAdmin`** — connect to `localhost:5432` to inspect the `users` table directly: `SELECT * FROM users;`. Use `EXPLAIN` on any query to see the query plan.
- **`redis-cli`** — `redis-cli -n 0 KEYS "session:*"` lists live sessions; `TTL session:<id>` shows remaining seconds; `DEBUG SLEEP 0` warms the connection. Essential for verifying TTL behavior.
- **MongoDB Compass** — GUI for the `poc.activities` collection; use the filter `{ userId: 1 }` to see per-user events and the `type` field variation.
- **Chrome DevTools → Network** — watch each panel button fire a request to its own route prefix (`/users`, `/sessions`, `/activities`); the response body always carries `store` and `reason` fields explaining the routing decision.
- **curl / HTTPie** — fire `curl -s localhost:3000/api/pocs/nosql-stores.L09/routing-table | jq` to inspect the decision table without the UI; useful during backend-only development.
