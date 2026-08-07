# Shaping for the Read: Counters, Feeds, and the Cost of Fast

> The first rep where the correct normalized model is the wrong answer, and you learn to buy read speed with explicit, owned duplication.

**Tier:** Advanced
**Lesson handle:** `read-models`

## The system you're designing

The PM says it like this: "People follow each other. When they post, it shows up in their followers' feed. Show like counts. It should feel instant — nobody's staring at a spinner waiting for their timeline."

That's the whole brief. No numbers, no scale, no mention of what "instant" costs. Which is exactly how these requirements always arrive — and the gap between "feels instant" and "is correct" is where this lesson lives.

## Intuition

Every model you've built so far in this guide has had one honest job: store the fact once, in the right place, and let the database enforce that it stays true. That instinct — normalize, don't duplicate, one source of truth — has been correct every single time. This is the first lesson where following that instinct all the way produces a system that is *architecturally correct and operationally unusable*.

Think of it like a restaurant kitchen. A perfectly normalized schema is the walk-in freezer: everything is exactly where it belongs, nothing is duplicated, and if you need to know how much chicken is left you can go look. That's fine for the walk-in. But the person plating orders during the dinner rush does not walk to the freezer for every ticket — there's a small prep station at the line, stocked with exactly what tonight's menu needs, restocked continuously. The prep station duplicates the freezer's inventory on purpose. It's wrong the instant something changes upstream — and it's *right enough*, *fast enough*, *owned enough* that the kitchen runs.

A feed's `like_count` and a user's `timeline` are prep stations. You are about to build them on purpose, in the open, with a name on who restocks them and how stale they're allowed to get.

## Modeling it

Start where every honest data modeler starts: the normalized truth.

```mermaid
erDiagram
    users ||--o{ posts : authors
    users ||--o{ follows : "follows (follower)"
    users ||--o{ follows : "followed by (followee)"
    users ||--o{ likes : likes
    posts ||--o{ likes : "liked by"

    users {
        uuid id PK
        text handle
        timestamptz created_at
    }
    follows {
        uuid follower_id FK
        uuid followee_id FK
        timestamptz created_at
    }
    posts {
        uuid id PK
        uuid author_id FK
        text body
        timestamptz created_at
    }
    likes {
        uuid user_id FK
        uuid post_id FK
        timestamptz created_at
    }
```
*The normalized truth: four tables, no duplication, every fact stored exactly once.*

```sql
create table users (
  id uuid primary key default gen_random_uuid(),
  handle text not null unique,
  created_at timestamptz not null default now()
);

create table follows (
  follower_id uuid not null references users(id),
  followee_id uuid not null references users(id),
  created_at timestamptz not null default now(),
  primary key (follower_id, followee_id)
);

create table posts (
  id uuid primary key default gen_random_uuid(),
  author_id uuid not null references users(id),
  body text not null,
  created_at timestamptz not null default now()
);
create index posts_author_created_idx on posts (author_id, created_at desc);

create table likes (
  user_id uuid not null references users(id),
  post_id uuid not null references posts(id),
  created_at timestamptz not null default now(),
  primary key (user_id, post_id)
);
```

This is a *correct* model by every rule the earlier lessons in this guide taught you — composite primary keys on the join tables (L03's lesson), a foreign key on every ownership edge (L02's lesson), no repeated data anywhere. If you handed this schema to a reviewer with no scale context, it would pass.

### WRONG MODEL #1 — the honest query that dies at scale

The obvious way to serve the feed is to ask the normalized tables directly, live, every time:

```sql
select
  p.id, p.author_id, p.body, p.created_at,
  (select count(*) from likes l where l.post_id = p.id) as like_count
from posts p
join follows f on f.followee_id = p.author_id
where f.follower_id = $1
order by p.created_at desc
limit 20;
```

At 100 users this is instant — a handful of follows, a handful of posts, a `count(*)` that touches a few rows. Ship it, everyone's happy.

At 100,000 users, two independent things kill it, and you should be able to name both from an `EXPLAIN`:

1. **The count is a per-row scan.** `(select count(*) from likes where post_id = p.id)` runs once *per post in the result*. Twenty posts on the page means twenty separate aggregations over the `likes` table. Even with an index on `likes(post_id)`, that's twenty extra round trips through the planner for a page that should cost one query. `EXPLAIN ANALYZE` shows it as a correlated subquery re-executed per outer row — the exact shape the query-optimization ladder calls out as a cost multiplier hiding inside what looks like one statement.
2. **The join fans out at the celebrity tail.** `follows` join `posts` on `followee_id` is fine when everyone follows a few hundred people. But the moment one account has ten million followers, the *reverse* direction of this exact join — building *that account's* fan-out, or scanning `follows` for anyone who follows them — touches ten million rows for a single post. And on the read side, a normal user who happens to follow three celebrities now has a join that has to consider those celebrities' entire posting history before applying `order by created_at desc limit 20`. `EXPLAIN` shows the sort node spilling to disk (`Sort Method: external merge`) because the planner has to materialize and order a working set far larger than the twenty rows you actually wanted.

> **Common misconception:** "It's just a JOIN, joins are what databases are for." Joins are what databases are for — at the cardinality the schema promises, not the cardinality a viral account actually produces. A join that's cheap for every ordinary row can be catastrophic for the one row with ten million matches, and a schema review that only tests with realistic *average* data will never catch it.

This model isn't broken because you modeled the domain wrong — `follows`, `posts`, and `likes` are the right entities and the right relationships. It's broken because you're asking the *storage* shape to also be the *serving* shape, and at read volume those are different jobs.

### WRONG MODEL #2 — caching the wrong layer

The instinctive fix, coming from the frontend, is: cache it. Wrap the feed endpoint response in a TTL cache — render the feed HTML or JSON once, hold it for five minutes, serve the cached copy to everyone who asks in that window.

This is wrong in a specific, avoidable way, not a vague "caching is scary" way:

- **The cache key is per-user** (each person's feed is different), so you get almost no reuse — you've built a cache that mostly misses, paying storage and complexity for little of the read-reduction benefit a shared cache would give you.
- **Nobody owns invalidation.** A TTL is a promise that stale data is acceptable for up to N minutes — but *who decided N, and who's accountable when a user likes a post and it doesn't move for five minutes on their own screen?* An unbounded, ownerless TTL cache is how you end up with a like count that's wrong for five minutes and a bug report nobody can trace to a specific line of code, because "the cache" isn't a person and isn't a commit.
- **It doesn't fix the underlying cost, it just amortizes it.** The expensive join-and-count query above still runs — once per cache miss instead of once per request — so under real traffic with real cache churn (users posting, following, liking constantly) you've added a caching layer on top of a query that shouldn't exist in that shape at all.

Caching a symptom (the slow response) instead of fixing the cause (the read model is shaped wrong) is the single most common mistake engineers coming from the frontend make here, because caching *is* the tool you already reach for reflexively — React Query, SWR, the browser's HTTP cache. The lesson isn't "don't cache." It's "cache after you've shaped the read model correctly, not instead of shaping it."

### The real design: name the owner, the sync path, the staleness window

Two separate problems got tangled together above — the count, and the timeline — and they get two separate, deliberately duplicated solutions. Every duplicated value below follows one rule, stated as a discipline, not a slogan: **name its owner, its sync path, and its staleness window, or don't duplicate it.**

**1. `like_count` — a counter column, kept in the same transaction as the write.**

```sql
alter table posts add column like_count integer not null default 0;
```

```sql
-- one transaction, both writes or neither
begin;
insert into likes (user_id, post_id) values ($1, $2);
update posts set like_count = like_count + 1 where id = $2;
commit;
```

- **Owner:** the like-write path. Nothing else is allowed to touch `like_count`.
- **Sync path:** same transaction as the `likes` insert — atomic, not eventual.
- **Staleness window:** zero, by construction, *for the writer*. Other readers see it as soon as the transaction commits.
- **Drift repair:** a scheduled reconciliation job that periodically runs `select post_id, count(*) from likes group by post_id` for a sample (or all) posts and corrects any `like_count` that's drifted from a bug, a partial rollback, or a manual data fix. This job is the safety net, not the mechanism — if you're relying on it to keep counts *usually* correct, the write path is broken.

This is a **derived value that becomes a source of truth the instant you write it** — the data-modeling ladder's sharpest distinction on denormalization. `like_count` is not "recomputed on read and cached opportunistically"; it's written deliberately, and the reconciliation job exists only to catch drift, not to be the primary mechanism.

**2. `timeline_entries` — a read model, populated by fan-out-on-write.**

```sql
create table timeline_entries (
  owner_id uuid not null references users(id),
  post_id uuid not null references posts(id),
  author_id uuid not null references users(id),
  created_at timestamptz not null,
  primary key (owner_id, post_id)
);
create index timeline_entries_owner_idx on timeline_entries (owner_id, created_at desc, post_id);
```

When a normal account posts, a background step (not the request that created the post — that would put ten thousand writes on the user's own request latency) inserts one row into `timeline_entries` for every follower:

```sql
insert into timeline_entries (owner_id, post_id, author_id, created_at)
select f.follower_id, $1, $2, $3
from follows f
where f.followee_id = $2;
```

Now reading someone's feed is one indexed lookup on `timeline_entries` — no join, no count, no sort spill. You paid the join cost once, at write time, for everyone who'll ever read it, instead of paying it again on every read.

- **Owner:** the post-publish pipeline (specifically, the fan-out step described in the flow below).
- **Sync path:** asynchronous — the post commits first, the fan-out follows within moments.
- **Staleness window:** typically sub-second, but explicitly *not zero* — a follower can, for a brief window, not yet see a post that exists. That's a real, named trade, not an accident.

**The celebrity carve-out.** Fan-out-on-write breaks down exactly where wrong model #1's join did: an account with ten million followers would need ten million `timeline_entries` inserts for a single post. So you name the exception instead of pretending it doesn't exist — accounts past a follower threshold are excluded from fan-out-on-write, and their posts are merged into a follower's feed at *read* time instead (fan-out-on-read: a small, targeted query for "posts from accounts I follow that have more than N followers," merged with the read model at serve time). Most real systems land on exactly this hybrid, and it's the same trade named at rung 9 of the system-design ladder — fan-out-on-write buys cheap, fast reads by making writes expensive, and it gets explicitly avoided at the one tail where that expense becomes unbounded.

```mermaid
erDiagram
    posts ||--o{ timeline_entries : "fanned out to"
    users ||--o{ timeline_entries : owns
    posts {
        uuid id PK
        uuid author_id FK
        text body
        timestamptz created_at
        integer like_count
    }
    timeline_entries {
        uuid owner_id FK
        uuid post_id FK
        uuid author_id FK
        timestamptz created_at
    }
```
*The read model sits alongside the normalized truth — it doesn't replace `posts`, it duplicates a shaped slice of it.*

## The flow, end to end

Trace the two actions that matter: **loading the feed**, and **liking a post**.

```mermaid
sequenceDiagram
    participant Feed as Feed component
    participant API as GET /feed
    participant Svc as feed service
    participant RM as timeline_entries
    participant Likes as POST /likes
    participant LSvc as like service
    participant DB as posts + likes

    Feed->>API: GET /feed?cursor=<score,postId>
    API->>Svc: userId, cursor
    Svc->>RM: select ... where owner_id = $1 and (created_at, post_id) < cursor order by created_at desc, post_id desc limit 21
    RM-->>Svc: 21 rows (20 + 1 to detect next page)
    Svc-->>API: posts + like_count + nextCursor
    API-->>Feed: 200 JSON

    Feed->>Likes: POST /likes {postId} (optimistic ++)
    Likes->>LSvc: userId, postId
    LSvc->>DB: begin, insert likes, update posts set like_count += 1, commit
    DB-->>LSvc: new like_count
    LSvc-->>Likes: 200 {likeCount}
    Likes-->>Feed: reconcile optimistic count with server value
```
*Reads hit only the read model; the write updates the counter transactionally and the client reconciles its optimistic guess against the real number.*

**Loading the feed.** A `Feed` component mounts and asks for the first page with no cursor. `GET /feed?cursor=<base64 of last seen (createdAt, postId)>` reaches a handler that pulls `userId` from the authenticated session — never from a query param, for the same ownership-predicate reason L02 of this guide drilled into `folder_id` filtering. The handler hands off to a feed service, which runs exactly one query:

```sql
select te.post_id, te.author_id, te.created_at, p.body, p.like_count
from timeline_entries te
join posts p on p.id = te.post_id
where te.owner_id = $1
  and (te.created_at, te.post_id) < ($2, $3)
order by te.created_at desc, te.post_id desc
limit 21;
```

This is **keyset (cursor) pagination**, not `OFFSET` — the composite index on `timeline_entries(owner_id, created_at desc, post_id)` turns "give me the next twenty after this point" into a constant-cost seek no matter how deep the user scrolls, and it doesn't skip or duplicate rows when new posts are inserted mid-scroll the way `OFFSET` silently does. The service fetches 21 rows to know, cheaply, whether a next page exists, trims to 20, and returns a `nextCursor` built from the 20th row's `(created_at, post_id)`. The handler maps each row into a response DTO — `{ postId, authorId, body, likeCount, createdAt }` — and the component reconciles the page into its local list, appending rather than replacing, and stores the returned cursor for the next scroll trigger.

Notice what the query does *not* touch: `follows`, `likes`, or any join across them. All of that cost was paid earlier, at fan-out time. The read is boring on purpose — boring reads are the entire point of a read model.

**Liking a post.** The `Feed` component increments its local count immediately (optimistic update) and fires `POST /likes { postId }`. The handler validates the body, resolves `userId` from the session, and calls a like service that opens one transaction: insert the `(user_id, post_id)` row into `likes` — the primary key on that pair makes a duplicate like a constraint violation, not a silent double-count — then `update posts set like_count = like_count + 1 where id = $1`, and commits both together. The handler returns the authoritative `likeCount` from that transaction. The component reconciles: if the server's number matches its optimistic guess, nothing visibly changes; if a race with another liker already moved the count, the component corrects to the real number rather than trusting its own optimistic math forever.

**Publishing a post** (the step that keeps the read model alive, narrated briefly because it's the seam that makes everything above possible): `POST /posts` inserts the row into `posts`, commits, and — outside that transaction, so a slow fan-out never holds up the poster's own request — triggers the fan-out step that inserts one `timeline_entries` row per follower, or is skipped in favor of the celebrity carve-out when the author's follower count crosses the threshold.

## What's actually important here

**Expensive to reverse:**
- **The read model's key.** `timeline_entries` is keyed on `(owner_id, created_at, post_id)` because that's the exact shape the feed query needs. Get this key wrong — key it by `post_id` first, say, or omit the tiebreaker column — and every consumer of the table has to work around it, and re-keying a table with fan-out already written into it means a live migration, not an edit.
- **The fan-out choice itself (write-time vs read-time, and where the line is drawn between them).** This decision shapes your write path, your background job architecture, and your celebrity carve-out threshold. Changing it later means re-architecting how every post gets from "created" to "visible in a feed," under live traffic.
- **Which value is a counter-of-record vs a value that's always safe to recompute.** `like_count` is a source of truth the instant you write it — if you later decide it should instead be computed live from `likes`, every reader that assumed it was authoritative needs to be found and reasoned about.

**Cheap to change:**
- **Redis vs an in-process cache**, if you add one in front of the read model later — swapping the cache implementation touches one layer and nothing about the schema.
- **The exact reconciliation job's schedule or implementation** (cron vs a queue-triggered check) — it's a safety net, and safety nets can be swapped without anyone downstream noticing.
- **Whether fan-out runs in a queue worker, a serverless function, or an in-process background task** — the *fact* that fan-out is async is expensive to reverse; the *mechanism* that runs it is not.

## The workflow (copy this)

1. **Find the queries the feature actually runs**, with rough frequency and expected result size — not the entities, the *access patterns*. For this feed: "load 20 posts for a user's timeline, N times a second" and "increment a like count, M times a second," where N and M are wildly different orders of magnitude from "insert a follow."
2. **Model the normalized truth first, always.** It's your source of correctness and the thing every derived value ultimately answers to. Never skip straight to the denormalized shape.
3. **Run the honest query against the normalized model and find where it breaks** — read the `EXPLAIN`, not your intuition. Name the specific operation that's expensive (a per-row subquery, a fan-out join, a sort spill) rather than a vague "it's slow."
4. **For each expensive read, decide: precompute, or serve differently?** A counter that changes on every write and is read constantly wants a maintained column. A feed whose shape is "this user's slice of everyone else's posts" wants a read model populated by fan-out.
5. **For every duplicated value, write down its owner, its sync path, and its staleness window** before you ship it. If you can't name all three, you haven't finished designing it — you've just moved the bug somewhere harder to find.
6. **Name the tail case explicitly.** Every fan-out-on-write scheme has a celebrity; every counter has a hot post. Decide the threshold and the fallback path before it happens in production, not during an incident.
7. **Cache only after the read model is shaped correctly**, and only to buy latency on top of an already-cheap query — never as a substitute for fixing an expensive one.

## Produce the artifact

Design the read model for **notification badges** on the same product: each user needs an unread-count badge (`"12"` on a bell icon) that updates when someone follows them, likes their post, or comments — and the badge has to be fast enough to render on every page load without a slow query.

Work through the same steps: write the honest, normalized query first (a `notifications` table with a `read_at` column, counted live) and identify exactly where it gets expensive. Then design the denormalized fix — a maintained counter, a read model, or both — and for each duplicated value, write down its owner, its sync path, and its staleness window. Name one tail case (a user who gets thousands of notifications in a burst — a post that unexpectedly goes viral) and state your carve-out for it, the same way this lesson carved out celebrities from fan-out-on-write.

## Pitfalls

- **Denormalizing before you've proven the normalized version is actually too slow.** Measure first — an early materialized read model is complexity you're carrying for a problem you don't have yet.
- **A counter column with no transactional write path.** If `like_count` is ever incremented outside the same transaction as the `likes` insert, you will drift, and drift with no reconciliation job is a silently-wrong number forever.
- **A read model with no way to detect or repair drift.** Every derived value needs a "how do we know it's wrong, and how do we fix it" story, not just a "how do we write it" story.
- **Fan-out with no tail carve-out**, which turns your best day (a post going viral) into your worst incident (a write storm that takes down the follower-fan-out job and backs up every other post behind it).
- **Confusing "cached" with "correct."** A TTL cache in front of a wrong query is still a wrong query, just intermittently.
- **Skipping keyset pagination on the read model** and reaching for `OFFSET` out of habit — it silently reintroduces the exact per-page cost growth the read model was built to eliminate.

## Terms used

- **Read model** — a table shaped specifically to serve a read pattern fast, populated as a deliberate duplicate of normalized data.
- **Fan-out-on-write** — pushing a new post into every follower's read model at write time, trading write cost for cheap reads.
- **Fan-out-on-read** — assembling a feed at read time by querying live, trading read cost for cheap writes; used here as the celebrity carve-out.
- **Counter column** — a maintained aggregate (like `like_count`) kept in sync with its source in the same transaction as the write that changes it.
- **Reconciliation job** — a background process that recomputes a derived value from its source of truth and corrects drift; a safety net, not the primary sync mechanism.
- **Staleness window** — the maximum time a duplicated value is allowed to disagree with its source before it's considered wrong.
- **Keyset (cursor) pagination** — paging by "rows after this key" instead of `OFFSET`, giving constant-cost pages regardless of depth.
- **N+1 query problem** — one query per row of a result set where a single batched query would do; the shape wrong model #1's per-post `count(*)` takes.
- **Correlated subquery** — a subquery that re-executes once per outer row, visible in an `EXPLAIN` plan as repeated work per row rather than one pass.

## Going deeper

- [query-optimization](../../query-optimization/_index.md), rung 8 — this lesson's `like_count` and `timeline_entries` are exactly the "pagination, denormalization, and reads at scale" rung's materialized-view/rollup pattern and keyset pagination, worked as one concrete feed instead of an abstract technique.
- [data-modeling](../../data-modeling/_index.md), rungs 3–4 — "modeling for the access pattern" and "denormalization as a deliberate trade" are the general form of everything in this lesson's "Modeling it" section; go there for the vocabulary (aggregate, staleness, sync ownership) applied across domains beyond a feed.
- [system-design](../../system-design/_index.md), rung 9 — the fan-out-on-write-vs-read decision for a feed is worked there as one deep-dive inside a full system design; go there to see it composed alongside estimation, sharding, and the edge tier this lesson deliberately left out.
- [caching](../../caching/_index.md), rungs 3 and 5 — read this next for what wrong model #2 got wrong on purpose: the cache-aside write rule (why invalidate beats update-in-place) and the thundering-herd risk a hot, expiring feed cache would create.

Previous: [L06 — Time, History, and Append-Only](./L06-time-history-and-append-only.md)
Next: [L08 — Async Work Changes the Model](./L08-async-work-changes-the-model.md)

## Check yourself

<details>
<summary>1. Why does the original join-and-count feed query get worse as the system grows, specifically — name the two independent failure modes.</summary>

The per-post `count(*)` subquery re-executes once per row in the result (a correlated subquery / N+1 shape), and the `follows`-to-`posts` join fans out unboundedly at the tail where one account has an extremely large number of followers or the reader follows such an account — both visible in `EXPLAIN` as repeated per-row work and a sort spilling to disk.
</details>

<details>
<summary>2. What's specifically wrong with fixing the feed by wrapping the endpoint response in a TTL cache?</summary>

It caches per-user data with almost no reuse across users, it has no named owner for invalidation (so nobody's accountable when a like doesn't update promptly), and it amortizes the cost of the expensive query instead of fixing why the query is expensive in the first place.
</details>

<details>
<summary>3. State the three things you must name for any duplicated value before you ship it.</summary>

Its owner (who is allowed to write it), its sync path (how and when it's kept in sync with its source), and its staleness window (how stale it's allowed to get before that's a bug).
</details>

<details>
<summary>4. Why is `like_count` updated in the same transaction as the `likes` insert, rather than recomputed periodically?</summary>

Because it's meant to be a source of truth the instant it's written — not a value that's merely safe to recompute — so it needs to be correct immediately for the writer and for anyone reading right after, with the reconciliation job serving only as drift repair, not the primary mechanism.
</details>

<details>
<summary>5. Why does fan-out-on-write need an explicit celebrity carve-out, and what replaces it for that tail?</summary>

Because fan-out-on-write requires one write per follower, which is unbounded for an account with millions of followers; the carve-out falls back to fan-out-on-read for those accounts specifically, merging their posts into a follower's feed at read time instead of writing a row to every follower's `timeline_entries` at post time.
</details>

## TL;DR

The normalized model — `users`, `follows`, `posts`, `likes` — is correct and, at real scale, too slow to serve a feed directly: a live count fans out per row, and a live join fans out at the celebrity tail. Caching that slow query papers over the symptom without an owner for staleness. The real fix is deliberate, named duplication: a `like_count` column kept in sync inside the same transaction as the like it counts, backed by a reconciliation job for drift; and a `timeline_entries` read model populated by fan-out-on-write, with an explicit fan-out-on-read carve-out for accounts too large to fan out to. Every duplicated value names its owner, its sync path, and its staleness window — that discipline, not the specific tables, is the transferable lesson. Reads hit only the read model, using keyset pagination; writes update the counter transactionally and the client reconciles its optimistic guess against the server's real number.
