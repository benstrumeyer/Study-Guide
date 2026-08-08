# Lesson 4 — Resolvers and the N+1 Problem

> **The hidden database multiplier**: Every field in a GraphQL query is powered by a small function — and wiring those functions naively turns one query into hundreds of round-trips you never saw coming.

**Tier:** Novice  ·  **Lesson handle:** Write a naive resolver set for `users { name posts { title } }` that exhibits an N+1, count backend calls for N=50, then rewrite the posts resolver with a batching loader and recount; state the before/after call count.

---

## Intuition

Picture a company that stores every employee's personnel file in a physical warehouse across town. A new HR manager needs to compile a report: for each of the fifty employees on a team, she wants their name and a list of their recent projects.

The naive approach: she drives to the warehouse, pulls employee #1's file, reads their project list, drives back. Then she drives to the warehouse again for employee #2. Then again for #3. Fifty employees, fifty round-trips. By the end of the day she has spent most of her time in transit, not reading files.

A smarter HR manager works differently. She first collects all fifty employee IDs from the company directory in a single visit — one trip to grab the roster. Then she calls the warehouse once, hands over the complete list of fifty names, and says "pull all of these at the same time." The warehouse staff batch the retrieval; she gets back fifty files in one go. One trip for the roster, one trip for all the files: two round-trips total instead of fifty-one.

This is exactly the problem and solution at the heart of GraphQL resolver execution. The "trips to the warehouse" are database (or service) queries. The "naive manager" is what happens when you write a straightforward resolver for `posts` that fires one database call per user. The "smart manager" is the DataLoader pattern: collect all the IDs within a single JavaScript tick, issue one batched query, hand the results back to each waiting resolver.

The trap is invisible in development, where your test data has three users and three trips feel instantaneous. It detonates in production, where a single page load triggers four hundred sequential queries and your database connection pool quietly weeps.

---

## What's actually happening

### A resolver is a function `(parent, args, context)` returning a field's value

Every field in a GraphQL schema — not just the root fields, but every field at every depth — has a resolver function behind it. When the GraphQL execution engine walks a query, it calls the resolver for each field and uses the return value as that field's data.

A resolver receives three arguments (four if you count the `info` fourth argument, which carries schema metadata you rarely need at this level):

- **`parent`** (sometimes called `root` or `source`): the resolved value of the parent field one level up. For a root field like `users`, the parent is whatever your server passes as the root value — often `null` or `undefined`. For a field like `posts` nested under a `User`, the parent is the already-resolved `User` object.
- **`args`**: the arguments the client passed to this field, as a plain object. `user(id: "42")` arrives with `args = { id: "42" }`.
- **`context`**: a single object shared across every resolver in a single request. This is where you attach your database connection, authentication information, and — critically — your DataLoader instances. Context is created fresh per request, which is a detail we will return to.

A minimal resolver for the root `users` field looks like this:

```js
const resolvers = {
  Query: {
    users: async (_parent, _args, context) => {
      return context.db.query('SELECT id, name FROM users');
    },
  },
};
```

It ignores `parent` (there is none at the root), ignores `args` (no filter is applied), and reaches into `context` for the database connection.

### Execution walks the query tree depth-first, calling resolvers

Given a query like:

```graphql
query {
  users {
    name
    posts {
      title
    }
  }
}
```

The GraphQL engine does the following:

1. Call the resolver for `Query.users`. It returns an array of user objects, say fifty of them.
2. For each user object in the array, call the resolver for `User.name`. Because name is a plain property of the object already in memory, this is trivial — no database trip needed.
3. For each user object in the array, call the resolver for `User.posts`. **This is the dangerous field.**
4. For each posts array returned per user, call the resolver for `Post.title`. Again trivial — it is already a property on the post object.

The tree walk is breadth-first within a level (all `User.name` resolvers and all `User.posts` resolvers fire at the same level before drilling deeper), but the key insight is that `User.posts` is called once **per user**. If `users` returned 50 users, `User.posts` is invoked 50 separate times, each with a different `parent` (one per user).

### Default/trivial resolvers vs. explicit ones

GraphQL has a built-in default resolver that most runtime libraries apply automatically: if a field name matches a property name on the parent object, the default resolver simply returns `parent[fieldName]`. This is why you do not have to write a resolver for every scalar field — `User.name` resolves itself as long as the user object coming out of `Query.users` has a `name` property.

The dangerous fields are the ones that need a database trip — specifically, the relational fields like `User.posts` that cannot be satisfied from the already-loaded parent object. Those require explicit resolvers, and those are where the N+1 trap lives.

### The N+1 problem derived step by step

Let's count queries for a naive implementation.

```js
const resolvers = {
  Query: {
    users: async (_parent, _args, context) => {
      // QUERY 1: fetch all users
      return context.db.query('SELECT id, name FROM users');
    },
  },
  User: {
    posts: async (parent, _args, context) => {
      // QUERY per user: fetch posts for this specific user
      return context.db.query(
        'SELECT id, title FROM posts WHERE user_id = $1',
        [parent.id]
      );
    },
  },
};
```

For N=50 users:

- 1 query to fetch all users (`SELECT id, name FROM users`)
- 50 queries to fetch each user's posts (`SELECT ... WHERE user_id = ?`, once per user)

Total: **1 + 50 = 51 queries** for what feels like "one GraphQL query."

The formula generalizes: 1 + N. When posts themselves have comments and you add a naive `Post.comments` resolver, you get 1 + N + (N × M) where M is the average number of posts per user. With 50 users each having 10 posts, that is 1 + 50 + 500 = 551 queries. The multiplication is the thing that kills you.

The pattern is called "N+1" because the dominant cost is the N sequential queries after the initial one. The "one" is the root fetch; the "N" is the per-parent fetch that fires once for every result of the root.

### Why it hides in development and bites in production

In a local development environment:

- Your database is running on the same machine, so round-trip latency is microseconds, not milliseconds.
- Your seed data has 3 users and 9 posts. 1 + 3 = 4 queries feels instantaneous.
- You are probably not looking at query logs during normal feature development.

In production:

- Your database is on a separate host. Each round-trip costs 1–5 ms just in network latency.
- Real data has 5,000 users per page. 1 + 5,000 = 5,001 queries × 2 ms = 10 seconds for a single request.
- Database connection pools are limited. 5,001 queries from a single request starve other requests of connections.
- The problem does not scale linearly — as traffic increases, each request makes more queries AND there are more concurrent requests competing for connections.

The practical warning sign is: "worked fine in staging, inexplicably slow in production, and staging had less data." That's N+1 hiding behind small N.

### The DataLoader pattern: collect keys within a tick, issue one batched fetch

DataLoader is a pattern (originally popularized as a library by Facebook/Meta) that solves N+1 by exploiting how JavaScript's event loop works.

The core idea: instead of executing a database query immediately when a resolver asks for data, you **schedule** the key for a batch, and you defer the actual fetch until the current synchronous work is done — until the end of the current "tick" of the event loop.

Here is the sequence:

1. `User.posts` resolver for user #1 fires. Instead of querying the database, it registers `userId = 1` with the loader and returns a Promise.
2. `User.posts` resolver for user #2 fires. Registers `userId = 2`, returns another Promise.
3. ... this happens for all 50 users within the same synchronous execution pass.
4. The current tick ends. The loader's batch function fires. It now has all 50 user IDs collected. It executes **one query**: `SELECT * FROM posts WHERE user_id IN (1, 2, 3, ..., 50)`.
5. The results come back as an array. The loader distributes them: user #1's resolver's Promise resolves with user #1's posts, user #2's Promise resolves with user #2's posts, and so on.
6. Execution continues down the tree.

Total queries: **1** (all users) + **1** (all posts in one batched query) = **2 queries** for N=50.

The loader's batch function signature is simple: it receives an array of keys and must return a Promise that resolves to an array of values in the **same order** as the keys. That ordering guarantee is how the loader knows which result to hand back to which resolver.

```mermaid
sequenceDiagram
    participant R1 as User#1 resolver
    participant R2 as User#2 resolver
    participant R50 as User#50 resolver
    participant Loader as DataLoader
    participant DB as Database
    R1->>Loader: load(userId=1)
    R2->>Loader: load(userId=2)
    R50->>Loader: load(userId=50)
    Note over Loader: current tick ends, 50 keys collected
    Loader->>DB: SELECT posts WHERE user_id IN (1..50)
    DB-->>Loader: all matching rows, one query
    Loader-->>R1: posts for user 1
    Loader-->>R2: posts for user 2
    Loader-->>R50: posts for user 50
```
*Every resolver registers its key immediately and waits; the loader fires exactly one batched query once the tick ends.*

```js
// A DataLoader-style batch function for posts
async function batchLoadPostsByUserId(userIds) {
  const posts = await db.query(
    'SELECT id, title, user_id FROM posts WHERE user_id = ANY($1)',
    [userIds]
  );

  // Group posts by user_id so we can return them in key order
  const postsByUserId = {};
  for (const post of posts) {
    if (!postsByUserId[post.user_id]) {
      postsByUserId[post.user_id] = [];
    }
    postsByUserId[post.user_id].push(post);
  }

  // Return results in the same order as the input keys
  return userIds.map(id => postsByUserId[id] || []);
}
```

The resolver then becomes:

```js
const resolvers = {
  User: {
    posts: (parent, _args, context) => {
      // No await here — just register the key and return the Promise
      return context.loaders.postsByUserId.load(parent.id);
    },
  },
};
```

### Per-request scope matters — no cross-request cache poisoning

DataLoader instances have an internal cache that maps keys to Promises. This prevents the same key from being fetched twice within a single request: if two different parts of a query both need the posts for user #42, the loader recognizes the key and returns the already-pending Promise rather than registering a second fetch.

This in-request cache must be scoped to a single request. The loader must be **created fresh for each incoming HTTP request** and attached to the request's `context` object.

If you accidentally share a loader instance across requests (for example, by creating it once at module initialization time), you get two serious problems:

1. **Data staleness**: A user updates their posts between request A and request B. Request B gets the cached value from request A's load, missing the update.
2. **Data leakage**: User Alice's loader cache contains data that was fetched during User Bob's request. Depending on your authorization model, Alice might see Bob's data.

The fix is always the same: create loader instances inside the context-building function that runs per request.

```js
// Express/Apollo example — context is rebuilt per request
const server = new ApolloServer({
  typeDefs,
  resolvers,
  context: ({ req }) => ({
    db: getDbConnection(),
    user: authenticateRequest(req),
    loaders: {
      postsByUserId: new DataLoader(batchLoadPostsByUserId),
      // add more loaders here as needed
    },
  }),
});
```

### Batching is the pattern; the library is incidental

DataLoader (the library) popularized this pattern, but you do not need the library specifically. The pattern is:

1. Within a resolver, instead of querying immediately, push the key onto a list and return a deferred Promise.
2. After the current tick, read the collected list, fire one batched backend query, and resolve all the Promises.

Any mechanism that defers the batch function to after the current synchronous pass works: `process.nextTick`, `Promise.resolve().then(...)`, `setTimeout(fn, 0)`, or the microtask queue. The DataLoader library handles this scheduling, the key-to-result mapping, deduplication, and in-request caching in a battle-tested package — which is why most teams reach for it — but the underlying pattern is the conceptual thing to internalize.

### Where resolvers touch databases vs. other services

Resolvers do not only query databases. A single GraphQL query might fan out to:

- A SQL database for user records
- A separate microservice for billing information
- A Redis cache for session data
- An external REST API for shipping status

The N+1 problem applies equally to all of these. If `User.shippingStatus` fires one HTTP request to a shipping API per user, fifty users means fifty HTTP requests. The DataLoader pattern works the same way: batch the user IDs, make one call to the shipping API with the full list (if the API supports batch lookups), distribute results.

The practical implication: every resolver that makes a network call — database, microservice, external API, cache — is a candidate for batching. The rule of thumb is: if a resolver receives a `parent.id` and uses it to fetch from an external system, it probably belongs in a loader.

---

## The workflow (copy this)

Follow this six-step process whenever you inherit or write a GraphQL resolver set.

**Step 1 — Draw the resolver tree for the query.**

Write the query on paper or a whiteboard. For each field, draw a node. Connect child fields to parent fields. Label each node with its type and field name.

```
Query.users          → returns [User]
  User.name          → returns String (trivial)
  User.posts         → returns [Post]  ← RESOLVER CALL
    Post.title       → returns String (trivial)
```

**Step 2 — Mark every field that hits a backend.**

Go through the tree. For each explicit resolver (non-trivial field), mark it with an icon — a database cylinder, a cloud for an external API, a box for a microservice. Trivial resolvers (plain property access) get no mark.

In our example, `Query.users` hits the database (1 call) and `User.posts` hits the database (? calls).

**Step 3 — Count calls for a realistic N.**

Choose a realistic N — the number of items your root resolver might return at real usage. Don't use 3; use the p50 or p95 from your production logs, or at minimum a number large enough to hurt. Say N=50.

- `Query.users`: 1 call
- `User.posts`: called once per user = 50 calls
- Total: 51 calls

**Step 4 — Identify the fan-out field.**

The fan-out field is the one that fires once per item in a parent list. In this example it is `User.posts`. The signal: its resolver receives a `parent` with a single ID and uses that ID to fetch from a backend. If you see `WHERE user_id = parent.id` (or the equivalent), that is the fan-out field.

In deeply nested queries, there may be multiple fan-out fields at different levels. Address each one.

**Step 5 — Wrap the fan-out field in a per-request loader.**

Create a batch function that accepts an array of IDs and returns results in matching order. Instantiate the loader once per request in your context factory. Replace the direct database call in the resolver with a call to `loader.load(parent.id)`.

**Step 6 — Recount.**

With the loader in place:

- `Query.users`: 1 call
- `User.posts` loader (all 50 user IDs batched): 1 call
- Total: 2 calls

State the before/after explicitly — this is the artifact for this lesson.

---

## Produce the artifact

Below is the complete before/after demonstrating the N+1 problem and its fix for the query `users { name posts { title } }` with N=50 users.

```js
// ============================================================
// BEFORE: Naive resolvers — N+1 problem
// For N=50 users:
//   - 1 query: SELECT id, name FROM users
//   - 50 queries: SELECT id, title FROM posts WHERE user_id = ?
//   TOTAL: 51 queries
// ============================================================

const resolversBefore = {
  Query: {
    users: async (_parent, _args, context) => {
      // CALL #1
      return context.db.query('SELECT id, name FROM users');
    },
  },

  User: {
    posts: async (parent, _args, context) => {
      // CALL #2 through #51 — one per user
      return context.db.query(
        'SELECT id, title FROM posts WHERE user_id = $1',
        [parent.id]
      );
    },
  },

  Post: {
    // Default resolver handles `title` — no explicit entry needed
  },
};

// For N=50: 1 + 50 = 51 total backend calls


// ============================================================
// AFTER: Batched resolvers with DataLoader — 2 queries total
// For N=50 users:
//   - 1 query: SELECT id, name FROM users
//   - 1 query: SELECT id, title, user_id FROM posts WHERE user_id IN (all 50 ids)
//   TOTAL: 2 queries
// ============================================================

// -- Batch function (defined once, reused per request) --

async function batchPostsByUserId(userIds) {
  // One query for all requested user IDs
  const posts = await db.query(
    'SELECT id, title, user_id FROM posts WHERE user_id = ANY($1::int[])',
    [userIds]
  );

  // Group by user_id
  const map = {};
  for (const post of posts) {
    if (!map[post.user_id]) map[post.user_id] = [];
    map[post.user_id].push(post);
  }

  // Return in the SAME ORDER as the input keys — required by DataLoader contract
  return userIds.map(id => map[id] ?? []);
}


// -- Context factory — called once per HTTP request --

function buildContext({ req }) {
  return {
    db: getDbConnection(),
    user: authenticateRequest(req),
    loaders: {
      // Fresh DataLoader instance per request — prevents cross-request cache leakage
      postsByUserId: new DataLoader(batchPostsByUserId),
    },
  };
}


// -- Resolvers --

const resolversAfter = {
  Query: {
    users: async (_parent, _args, context) => {
      // CALL #1 — unchanged
      return context.db.query('SELECT id, name FROM users');
    },
  },

  User: {
    posts: (parent, _args, context) => {
      // No await, no direct DB call.
      // Registers parent.id with the loader; actual fetch is deferred.
      // All 50 registrations happen before the batch fires.
      return context.loaders.postsByUserId.load(parent.id);
      // CALL #2 fires ONCE after the tick, with all 50 IDs collected.
    },
  },
};

// For N=50: 1 + 1 = 2 total backend calls
// Before: 51   After: 2   Reduction: 49 saved round-trips


// ============================================================
// CALL COUNT MATH
//
//   N  |  Before (naive)  |  After (batched)  |  Saved
//   3  |        4         |        2           |    2
//  10  |       11         |        2           |    9
//  50  |       51         |        2           |   49
// 100  |      101         |        2           |   99
// 500  |      501         |        2           |  499
//
// The "after" count stays at 2 regardless of N because the
// IN clause scales with N inside a single query, not as
// separate queries.
// ============================================================
```

---

## Pitfalls

**Pitfall 1: An N+1 nested two levels deep**
The tell: you fixed `User.posts` with a loader, but you also have `Post.comments` with a naive resolver. Now for N=50 users each with M=10 posts, the comments resolver fires N×M = 500 times. The formula becomes 1 (users) + 1 (posts, batched) + 500 (comments, naive) = 502 queries. Every level of nesting can multiply the fan-out.
Fix: audit every non-trivial resolver that receives a `parent.id` and fetches from a backend. Each one is a candidate for its own loader. In deeply nested schemas, this means multiple loaders — one per fan-out relationship.

**Pitfall 2: A loader instance shared across requests leaking data**
The tell: users occasionally see data that belongs to other users, or cached data that has gone stale. The loader's in-flight cache contains results from a previous request's database query.
Fix: always instantiate DataLoader inside the context-building function, which runs per request. Never attach a loader to a module-level singleton or an application-level cache.

**Pitfall 3: Forgetting to cache within a request, causing duplicate fetches**
The tell: the same user ID appears twice in a single query (for example, two paths in the selection set both need user #42's data). With caching disabled or accidentally bypassed, the loader fetches user #42 twice.
Fix: DataLoader's default behavior is to cache keys within a request — a second `load(42)` within the same request returns the already-pending Promise rather than registering a second fetch. Do not disable this caching unless you have a very specific reason, and confirm you understand the trade-off.

**Pitfall 4: Batching without deduplicating keys**
The tell: your batch function receives `[1, 2, 1, 3, 2]` and fires `WHERE user_id IN (1, 2, 1, 3, 2)`. Some databases handle this gracefully; others return duplicate rows, which then confuse the key-to-result mapping.
Fix: DataLoader deduplicates keys by default before calling the batch function — `[1, 2, 1, 3, 2]` becomes `[1, 2, 3]`. If you implement the batching pattern manually without DataLoader, add a deduplication step: `const uniqueIds = [...new Set(collectedIds)]`.

**Pitfall 5: Using `await` inside a loop in a resolver (serial execution)**
The tell: a resolver that needs to fetch multiple related items iterates over them with `for...of` and `await`s each one individually. Execution is serial: fetch item 1, wait, fetch item 2, wait, and so on. This is not the N+1 problem strictly (it might not be a parent-child pattern), but it produces the same serial-query explosion.
Fix: collect all the fetches into an array of Promises and use `Promise.all([...])` to fire them concurrently. Or — better — restructure to use a batching loader. The rule: `await` inside a `for` loop over IDs is almost always wrong in a resolver context.

**Pitfall 6: Assuming your ORM or query builder magically batches**
The tell: you think you are safe because you are using a high-level ORM, but your query logs show N+1 queries anyway. Most ORMs do not batch across resolver invocations automatically — each call to `User.findAll({ where: { id: parentId } })` inside a resolver fires its own query.
Fix: some ORMs have opt-in batching (certain Prisma patterns, for example, can batch under specific conditions), but do not rely on this without verifying via query logs. Explicit loaders with explicit batch functions are the reliable solution. Instrument your database query count — a number like "requests fired: 51" vs "requests fired: 2" in the logs is the ground truth.

---

## Terms used

- **Resolver**: A function attached to a specific field in a GraphQL schema, called by the execution engine to produce that field's value. Signature: `(parent, args, context, info) => value`.
- **Resolver tree**: The tree of resolver function invocations that corresponds to the fields in a GraphQL query. Each field node in the query has a matching resolver node in the tree.
- **Execution (GraphQL)**: The process by which a GraphQL server walks a parsed query, calls the appropriate resolvers in order, and assembles their return values into the response JSON.
- **N+1 problem**: A data-fetching anti-pattern in which one query returns N parent items and then N additional queries are fired — one per parent — to fetch each parent's related data. Total: 1+N queries. Named for the formula describing the call count.
- **Batching**: The practice of collecting multiple individual data requests (keys) and fulfilling them with a single bulk backend call. In GraphQL, batching resolvers group all requested IDs within a tick and issue one query with an `IN` clause or equivalent.
- **DataLoader**: A pattern (and an associated open-source library) that implements per-request batching and caching for GraphQL resolvers. It defers all `load(key)` calls to end-of-tick, collects the keys, calls a user-supplied batch function once, and resolves each individual Promise with its corresponding result.
- **Per-request cache**: A cache scoped to a single incoming request. In the DataLoader pattern, this prevents the same key from being fetched twice within one request, while ensuring no data leaks between requests from different users.
- **Fan-out**: The point in a resolver tree where one parent result spawns multiple child resolver calls. The `User.posts` resolver is the fan-out point when each user triggers a fetch for that user's posts.
- **Context (resolver)**: The third argument to every resolver function: a plain object created once per request and shared across all resolvers in that request. Used to pass database connections, authentication state, and DataLoader instances.
- **Tick**: One turn of the JavaScript event loop's synchronous execution phase. Between ticks, scheduled microtasks and callbacks (including DataLoader's batch function) run. DataLoader collects all `load()` calls that happen within a single tick before firing the batch.

---

## Going deeper

**Read:**
- The DataLoader project README (on GitHub at `graphql/dataloader`) explains the batching and caching contract in detail, including edge cases like cache invalidation and the ordering guarantee for batch functions. Read the "Custom Caches" section if your use case requires cache-per-request eviction.
- The GraphQL specification section on "Executing Operations" and "Field Collection" describes formally how the execution engine walks the selection set, which is the underlying reason N+1 appears.

**Practice:**
- Instrument your resolver with a simple query counter: wrap your database client's `query` method to increment a global counter per request, log it at the end of each request, and add a test that asserts the count stays at 2 for the `users { posts }` query regardless of N. This makes the N+1 regression impossible to accidentally reintroduce.
- Try writing the batch function without the DataLoader library — using `setTimeout(fn, 0)` or `Promise.resolve().then(fn)` to defer the batch. Understand exactly when the batch fires relative to the resolver calls.
- Add a third level: `users { posts { comments { body } } }`. Count naive queries for N=10 users, M=5 posts each, K=3 comments each. Then add a `commentsByPostId` loader and recount. Feel the difference.

**Bridge to Rung 5:**
Rung 5 is about GraphQL's operational reality — the things that work differently in production than they did in the REST world. You have now fixed the query-count problem with batching. But there are structural costs that batching cannot fix. HTTP caching, which REST clients and CDNs rely on heavily, effectively disappears with a single POST endpoint. The GraphQL error model allows "partial success" — a response that is simultaneously a success and a failure, with data and errors in the same payload. And the very expressiveness that makes GraphQL powerful (clients can ask for anything) also creates a denial-of-service surface: a client can ask for a deeply nested, enormously expensive query. Rung 5 names these problems and equips you with concrete mitigations: persisted queries, complexity analysis, depth limits, and the null-propagation behavior that explains why a single field error can cascade upward through the response tree.
