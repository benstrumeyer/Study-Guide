# Lesson 4 — The N+1 Query Problem and Other Accidental Work

> **The most common backend performance bug in the world has a name**: it sails through testing on tiny data, then falls over in production when the row count grows.

**Tier:** Novice  ·  **Lesson handle:** A reproduction of an N+1 (a loop issuing one query per item, with the query count shown) and a fix that collapses it into one batched/eager query, with before/after query counts and timings.

---

## Intuition

Imagine you are throwing a dinner party for twenty people. Your recipe calls for onions, garlic, pasta, olive oil, tinned tomatoes, fresh basil, parmesan, and a dozen other ingredients. Now imagine that instead of writing a shopping list and going to the grocery store once — filling one cart, standing in one checkout line, driving home once — you go to the store and come back with a single item at a time. Trip one: onions. Trip two: garlic. Trip three: pasta. All the way through your list.

Each individual trip is not catastrophically slow. The store is only five minutes away. A round trip is maybe twelve minutes. The problem is not the cost per trip; the problem is the count of trips. Twelve minutes times twenty items is four hours. Your dinner guests arrived at seven. You are still on trip fourteen.

This is the N+1 query problem. The "grocery store" is your database. Each "trip" is a round-trip query. The "items on your list" are the rows you retrieved in your first query. For every row you got back, your application drives back to the store to fetch one more piece of related data.

Two trips would have done the job. One to get the ingredient list, one to fetch everything on it at once. Instead, the code does N+1 trips, where N is the size of the list. And since N grows with your data, the code works fine when N is five (five trips, barely noticeable) and falls apart when N is five thousand (five thousand and one trips, everything on fire).

The analogy extends one step further: the reason this bug survives code review is that the code does not look like a loop driving to a grocery store. It looks like a clean, readable property access on a nice object. The ORM hands you a list of order objects, you iterate over them, you read `.customer.name` on each one. Perfectly legible Python or Ruby or TypeScript. What you cannot see is that `.customer.name` is secretly driving to the database every single time.

---

## What's Actually Happening

### The shape of the bug

You have a list of N items. You fetched that list with one query. Now, inside the loop that processes each item, your code accesses a related piece of data — the item's author, its category, its most recent status, its associated customer. That access triggers a second query, once per item.

The query log looks like this:

```
SELECT * FROM posts LIMIT 100;
SELECT * FROM users WHERE id = 12;
SELECT * FROM users WHERE id = 47;
SELECT * FROM users WHERE id = 12;
SELECT * FROM users WHERE id = 88;
SELECT * FROM users WHERE id = 12;
... (96 more identical-looking queries)
```

One query to get the posts. One hundred queries to get the author for each post. One hundred and one queries total, where two would have been sufficient.

Notice that user id 12 appears three times. The application is not even deduplicating. It fetches the same row over and over. This is not unusual — it is what unsophisticated lazy loading does by default.

```mermaid
sequenceDiagram
    participant App
    participant DB
    App->>DB: SELECT * FROM posts LIMIT 100
    DB-->>App: 100 post rows
    loop for each post (N times)
        App->>DB: SELECT * FROM users WHERE id = ?
        DB-->>App: 1 user row
    end
```

**One query to fetch the list becomes N more, one per row, because the loop pays a fresh round trip on every iteration.**

### Why each round trip is cheap but the total is brutal

A single query against a well-indexed table with a primary-key lookup is fast. On a database running on the same network segment as your application, a round trip might be one millisecond, maybe two. That feels negligible.

Now multiply it. One hundred rows means one hundred round trips. At one millisecond each, that is one hundred milliseconds of pure network-and-connection overhead, before the database does any real work. At two milliseconds — a slightly busier database, a slightly worse moment — you are at two hundred milliseconds. For two hundred rows, four hundred milliseconds. For five hundred rows, a full second. And none of that time is doing anything useful. It is all overhead from the count of round trips.

The cost does not come from any individual query being slow. The cost comes from the shape of the computation: serial, one-at-a-time, with a round trip paid on each iteration. The time is `round_trip_latency × N`, and since N grows with your data, the problem silently scales with production usage.

### Why ORMs are the usual culprit

An ORM is not the villain, but it is the mechanism. ORMs exist to make database access feel like working with regular objects, and they largely succeed. The tradeoff is that they can hide the cost of data access behind clean syntax.

When an ORM maps a `Post` to its `User` via a foreign key, it has to decide when to fetch the user. Most ORMs default to lazy loading: do not fetch the related data until someone actually touches it. This is a reasonable default for cases where you load a single object and only sometimes need the related data. It becomes a disaster when you load a list of objects and always need the related data.

The code looks like this (pseudocode, language-agnostic):

```
posts = Post.find_all(limit: 100)

for post in posts:
    render(post.title, post.author.name)   # <-- lazy load fires here
```

`post.author.name` looks like accessing a field on an object. Underneath, the ORM sees that `author` has not been loaded, issues `SELECT * FROM users WHERE id = ?` with the post's user_id, returns the user, then gives you the name. This happens on every iteration. The ORM is not broken — it is doing exactly what lazy loading specifies. But the behavior is invisible to someone reading the code casually.

Frameworks that use ActiveRecord-style ORMs (Ruby on Rails, Laravel, Django with select_related not called, Hibernate without fetch eagerness configured) all produce this pattern with identical ease. The language changes; the shape of the bug does not.

### Why it hides until production

The most pernicious thing about N+1 is that it passes testing. Not because your tests are badly written — because the bug is invisible at small N.

Development databases are seeded with five users, three orders, ten products. The application loads a list of five orders, issues six queries, responds in eight milliseconds. The developer sees nothing wrong because eight milliseconds is fine. The test suite sees nothing wrong because it passes. The staging environment probably also has a small dataset, so it sees nothing wrong.

Then the code ships to production, where real users have accumulated ten thousand orders. The application loads a page of one hundred orders, issues one hundred and one queries, and responds in four hundred milliseconds. Add a second page, a dashboard, a report. Now you have several hundred queries per page load, and the database is being hammered by an avalanche of tiny round trips that look, in aggregate, like a DDoS from your own application.

This is a count problem, not a per-query problem. No individual query is slow. There is no slow query log entry to alert on. The problem only appears when you look at how many queries a single request issues, and whether that count scales with the data rather than staying constant.

### The N+1 is a member of a family

N+1 is the most famous instance of a recurring pattern: doing in a loop what should be done once. The family is broader than database queries.

**Chatty round trips to any remote resource.** The same shape appears with HTTP calls (fetching an external API once per item), cache reads (one cache.get per item instead of a batched mget), message queue sends (one publish per event instead of a batch), or remote procedure calls.

**Repeated identical work.** Inside a loop, calling an expensive function with arguments that repeat — the same config loaded from disk on every iteration, the same regex compiled on every call, the same permission check run redundantly for the same user.

**Per-row work that should be set-based.** Running an UPDATE in a loop (one UPDATE per row) instead of a single UPDATE WHERE id IN (...). Running an INSERT in a loop instead of a bulk INSERT. These are not network round trips in the database-client sense, but they are still row-by-row operations where a set-based alternative exists.

The common thread is: the code has found a way to do O(N) work where O(1) or O(log N) was possible. The data grows; the work grows proportionally; the performance collapses proportionally. N+1 is just the most frequently encountered instance.

### Detection: count queries, do not read the ORM code

The natural instinct when trying to find a performance bug is to read the code. This does not work for N+1. The code looks fine. The loop is idiomatic. The property accesses are clean. You will read it three times and not see anything wrong.

The correct instinct is to count. Specifically, count the number of database queries that a single request issues, and watch whether that number changes when the dataset is larger.

There are three practical ways to do this:

**Query logging in development.** Most databases and ORM frameworks can be configured to print every query to a log. Enable this, hit your endpoint once, and count the lines. If you see a pattern of `SELECT ... WHERE id = <different value each time>` repeating in a tight cluster, you have found an N+1.

**An APM or query counter in staging.** Application performance monitoring tools (like Datadog, New Relic, Honeycomb, or open-source equivalents) commonly report "database query count per request" as a metric. A request that issues 150 queries to load a page of 50 items is immediately visible in this view. This is often how senior engineers first spot an N+1 in a production system: the query count histogram shows a request type with a suspiciously high and variable count.

**A query count assertion in your test suite.** This is the most robust option because it catches regressions before they ship. The pattern: wrap an endpoint call in a query-counting block, assert the count is below some reasonable upper bound (or exactly a specific number), and fail the test if it grows. Most ORM testing frameworks provide a helper for this. The assertion `expect(query_count).to be <= 5` is a better performance gate for this class of bug than any timing assertion, because it is stable and directly captures the problem.

Once you know the count scales with N, you do not need to read the ORM code to understand what is happening. The count tells you the shape. The fix follows directly.

---

## The Workflow (Copy This)

This is the procedure for finding and fixing an N+1. Follow it in order.

**Step 1 — Turn on query logging.**
Enable query logging for your database connection in your development or staging environment. If you are using an ORM, check its documentation for a `verbose` or `log_queries` option. If you are using a query builder directly, most have a debug/logging mode. The goal is to see every SQL statement that executes, with timing if available.

**Step 2 — Hit the endpoint once and count.**
Make exactly one request to the endpoint you suspect is slow. Do not look at the response time yet. Instead, count the lines in the query log that correspond to this request. Use the structure of the queries to understand what is happening: look for repeated queries with the same shape but different parameter values. Note the total count.

**Step 3 — Double the dataset size and hit the endpoint again.**
Add more rows to your development database — roughly double the page size or list size your endpoint returns. Hit the endpoint again. Count the queries again.

If the query count doubled when the dataset doubled, you have an N+1. The count is scaling with the data. If the query count stayed the same (or increased by a small constant), this is not an N+1 and you should move on to profiling (Rung 5).

```mermaid
flowchart TD
    A[Hit endpoint once, note query count] --> B[Double the dataset size, hit endpoint again]
    B --> C{Did query count double too?}
    C -->|Yes| D[N+1 confirmed: locate the loop, Step 4]
    C -->|No, stayed roughly constant| E[Not an N+1: move on to profiling, Rung 5]
```

**The count-doubling test is the decision rule: only a query count that scales with the data confirms an N+1.**

**Step 4 — Locate the loop.**
Now look at the code. Search for the loop that processes the list of items, and inside it find the data access that is generating the repeated queries. In an ORM codebase, this is usually a relationship access (`.author`, `.category`, `.tags`) inside a loop or a map/each block. In raw SQL code, it is usually a query inside a for-loop.

**Step 5 — Choose the appropriate fix (see next section).**
Apply eager loading, batching, or a join, depending on your ORM and query structure.

**Step 6 — Re-count and re-time.**
After the fix, hit the endpoint again and count queries. The count should now be constant and small (typically 1–3), independent of how many rows are in the list. Then check the response time. The improvement is usually dramatic — often ten to fifty times faster for a realistic dataset — because you eliminated the linear scaling of round trips.

**Step 7 — Write the assertion.**
If your test framework supports it, add a query count assertion to your test for this endpoint. This prevents the N+1 from returning as the code evolves.

---

## Produce the Artifact

Here is a concrete before/after illustration. The scenario: a `/posts` endpoint that returns a list of posts with each post's author name. Language is pseudocode; adapt to your stack.

```
## BEFORE — N+1

# Query log output when fetching 100 posts:
#   [1]  SELECT id, title, user_id FROM posts LIMIT 100;
#   [2]  SELECT id, name FROM users WHERE id = 12;
#   [3]  SELECT id, name FROM users WHERE id = 47;
#   [4]  SELECT id, name FROM users WHERE id = 12;   # duplicate!
#   [5]  SELECT id, name FROM users WHERE id = 88;
#   ... (96 more user queries)
#
# Total queries: 101
# Response time (100 rows, local DB): ~180ms

def get_posts_page():
    posts = Post.find_all(limit=100)            # 1 query
    result = []
    for post in posts:
        result.append({
            "title": post.title,
            "author": post.author.name          # N queries (lazy load fires)
        })
    return result


## AFTER — eager load (ORM-style, one round trip per relationship)

# Query log output when fetching 100 posts:
#   [1]  SELECT id, title, user_id FROM posts LIMIT 100;
#   [2]  SELECT id, name FROM users WHERE id IN (12, 47, 88, ...);
#
# Total queries: 2
# Response time (100 rows, local DB): ~8ms

def get_posts_page():
    posts = Post.find_all(limit=100, include=["author"])   # 2 queries
    result = []
    for post in posts:
        result.append({
            "title": post.title,
            "author": post.author.name          # already in memory, no query
        })
    return result


## AFTER — explicit batch (raw SQL / query builder style)

# Step 1: fetch the posts
posts = db.query("SELECT id, title, user_id FROM posts LIMIT 100")
# 1 query

# Step 2: collect all user IDs, deduplicate, fetch in one shot
user_ids = list(set(post["user_id"] for post in posts))
users_by_id = {
    u["id"]: u
    for u in db.query(
        "SELECT id, name FROM users WHERE id IN (?)",
        user_ids
    )
}
# 1 query

# Step 3: join in memory
result = [
    {"title": p["title"], "author": users_by_id[p["user_id"]]["name"]}
    for p in posts
]
# 0 queries

# Total queries: 2
# Response time (100 rows, local DB): ~8ms


## QUERY COUNT ASSERTION (test suite)

def test_posts_endpoint_query_count():
    seed_posts(count=50)
    with assert_query_count(max=5):
        client.get("/posts")
    # fails loudly if someone introduces an N+1 later
```

The numbers in comments are representative, not guaranteed — your actual timings depend on your hardware, database load, and row size. What matters is the ratio: 101 queries → 2 queries is a genuine structural fix, and the time drop follows directly from eliminating ninety-nine round trips.

---

## Pitfalls

**Pitfall 1: "Fixing" the N+1 with a JOIN that multiplies rows**

The tell: you add a JOIN to eager-load a has-many relationship (a post with many tags, a user with many orders) and your row count explodes. A post with ten tags now returns ten rows instead of one. The query technically runs once, but you are now transferring and processing far more data than before, and the application-side code to deduplicate the rows becomes complex.

Fix: use a JOIN for to-one relationships (a post has one author), and use a second batched query for to-many relationships (fetch all tags for the page's post IDs in one WHERE id IN query, then assemble in memory). Most ORMs provide separate strategies for these two cases. Reach for the two-query pattern (list + batch) when in doubt.

**Pitfall 2: Eager-loading everything always**

The tell: you have been burned by N+1 enough times that you configure your ORM to always eager-load all relationships. Endpoints that only need `post.title` now also fetch authors, categories, tags, and comments for every post, all the time. Payload sizes balloon; queries fetch data that is immediately discarded.

Fix: eager-load precisely. Load only the relationships you will actually use in a given endpoint. Prefer explicit over implicit: pass the list of relationships to include as an argument to the query, not as a global default. The goal is two queries, not two hundred — but also not twenty columns of data you will never read.

**Pitfall 3: Not counting queries, so you never see the problem**

The tell: you are investigating a slow endpoint, you profile the response time, you look at slow query logs, you find nothing obviously wrong. The individual queries are all fast. But you never look at how many queries the request issues.

Fix: add a query count metric to your standard request logging. Many web frameworks support middleware that attaches the total query count to a log line or response header in development. Make the count visible so you notice when it is large, not just when individual queries are slow.

**Pitfall 4: Assuming the ORM handles this for you**

The tell: "We use an ORM, so we don't have N+1." The ORM is the most common cause of N+1, not the cure. Without explicit eager-loading configuration, nearly every ORM defaults to lazy loading, which silently generates the per-item queries inside a loop.

Fix: treat the ORM's query logging as a first-class development tool, not an optional debug feature. Look at the queries your code generates, not just the objects it returns. An ORM that hides its queries from you is hiding important information.

**Pitfall 5: Caching around the N+1 instead of fixing it**

The tell: you discover the N+1, decide a cache would fix it (the repeated `WHERE id = 12` queries would hit the cache instead of the database), add a per-object cache, and declare victory. The cache reduces database load when the same objects are repeatedly requested, but the N round trips still happen — they just go to Redis instead of Postgres. The request still pays for N cache round trips.

Fix: fix the count of round trips. A cache is appropriate when the data is expensive to compute and can be stale; it is not a substitute for collapsing N trips into one. Caching on top of an N+1 also adds invalidation complexity without removing the underlying structural problem. Fix the N+1 first, then consider caching if the two remaining queries are still expensive.

**Pitfall 6: Fixing the N+1 but not re-verifying the count**

The tell: you think you added eager loading, you redeploy, the endpoint feels faster. But you did not check the query count again, and it turns out you called the eager-loading option on the wrong association name (a typo, a case mismatch, an alias mismatch), so the ORM silently continued lazy-loading. The speedup you felt was placebo.

Fix: the re-count after fixing is not optional. Add the count assertion to the test suite so this cannot silently regress. A timing improvement is necessary evidence that something helped, but a count drop from 101 to 2 is the direct evidence that you fixed the specific problem.

---

## Terms Used

- **N+1 query problem** — running one query to fetch a list of N items, then one additional query per item inside a loop, for N+1 round trips total where a constant small number would suffice.

- **Round trip** — one full request-and-response exchange with a remote resource (a database, a cache, an API). Individually cheap; expensive when you do hundreds of them in a single request.

- **Lazy loading** — fetching related data only when it is first accessed at runtime. Convenient for single-object access; silently generates per-item queries when used inside a loop.

- **Eager loading** — fetching a list and its related data together in one query (or a small fixed number of queries), so the loop that processes each item finds the related data already in memory and issues no further queries.

- **Batching** — collapsing many small operations into one larger operation: fetching all related rows with a single `WHERE id IN (...)` instead of one query per row.

- **WHERE IN** — a SQL predicate that matches a column against a list of values in a single query, the mechanism that makes batched fetching possible.

- **ORM (object-relational mapper)** — a library that maps database rows to application objects. The invisible source of N+1 queries because property access on an ORM-managed object can silently trigger a database query.

- **Set-based vs row-by-row** — set-based operations work over a whole collection in one operation (a single UPDATE or INSERT affecting many rows); row-by-row operations iterate and touch one row at a time. The row-by-row shape is the family N+1 belongs to.

- **Query count** — the number of database queries a single request issues. The primary diagnostic metric for N+1: a healthy endpoint has a small, constant query count independent of data size; an N+1 endpoint has a query count that scales with the number of rows.

- **Latency** — how long a single request takes, measured in milliseconds. In the context of N+1, the total latency of the N round trips is `round_trip_latency × N`, which scales with data size.

- **Round-trip latency** — the time a single database round trip takes end to end: network transit to the database, query execution, network transit back. The per-trip cost that multiplies with N.

---

## Going Deeper

**Read:** The documentation for your ORM's eager-loading system. For Django, `select_related` (for to-one) and `prefetch_related` (for to-many). For ActiveRecord (Rails), `includes` and `preload`. For SQLAlchemy, `joinedload` and `selectinload`. For Hibernate/JPA, `@FetchType.EAGER` and `JOIN FETCH`. For Prisma, the `include` option. Understanding precisely which option your ORM provides for each relationship type is the practical knowledge this lesson points toward.

**Practice:** Take any endpoint in a codebase you work in, enable query logging, and count. Pick the highest-count endpoint. Apply the workflow from this lesson: confirm scaling, locate the loop, apply eager loading or batching, re-count, write the assertion. One real fix in a real codebase cements the pattern more than any exercise.

**Practice:** Write a small standalone script that deliberately creates an N+1 — a loop that fetches a list and then queries a related table for each item — and print the query count before and after you fix it. Seeing the count numbers drop from 101 to 2 in a context you fully control makes the mechanism concrete.

**Bridge to Rung 5:** Counting queries per request is a powerful and cheap technique, but it only reveals one class of problem. Some endpoints issue a perfectly reasonable number of queries — say, four or five — and are still slow, because one of those queries is doing an enormous amount of work: a missing index, a full table scan, a Cartesian join that inflates result sizes, or a computation that runs in the database for seconds. Others have no database at all, and the slowness is deep in application logic: a serialization step, a computation, a dependency on an in-memory data structure that grows with the payload.

To find those problems, counting queries is not enough. You need to see inside the running program — to watch which functions are consuming the most CPU time, where memory is being allocated, which call stacks are wide and which are thin. That is what a profiler does. Rung 5 teaches you to attach a profiler, read a flame graph, and use before/after profiles to confirm you actually moved the number you intended to move, rather than guessing at causes from query logs and timing measurements alone.
