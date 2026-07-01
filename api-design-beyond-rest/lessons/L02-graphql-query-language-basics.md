# The Shape of a Query Language: GraphQL Basics

> **The response is a mirror of the request**: point at exactly the fields you need and the server hands back that exact shape — nothing more, nothing less.

**Tier:** Beginner  ·  **Lesson handle:** Three annotated operations against a blog graph (query, mutation, subscription) plus the predicted response JSON for the query.

---

## Intuition

Picture a fast-food combo menu. You walk up and say "Number 7." The kitchen fires a burger, fries, and a drink whether you want all three or not. If you only wanted the burger, the fries still land on your tray. If you wanted a side salad instead, you're out of luck — it wasn't in the combo. This is REST in miniature: a fixed shape baked into the server's route, handed back whole regardless of what the client actually needed.

Now picture a build-your-own grain bowl. You walk down a line, pointing at each ingredient: "brown rice, yes — chicken, yes — roasted corn, yes — pickled onions, no — cilantro, yes." The server scoops exactly what you point at. When the bowl lands on your tray, you can predict its contents perfectly before you even pick it up: it contains brown rice, chicken, roasted corn, and cilantro, in roughly the order you pointed. Nothing you skipped is there. Nothing extra appeared.

GraphQL is the grain bowl. The query you write is the pointing gesture. The response JSON is the bowl with exactly those ingredients. Before the response even comes back from the server, you can write down what it will look like, because the response is structurally identical to the query. If your query says `user { name posts { title } }`, the response will be `{ "user": { "name": "...", "posts": [ { "title": "..." } ] } }`. The nesting you wrote is the nesting you get. The fields you asked for are the fields you receive. No more, no less.

This one idea — **the response mirrors the request** — is the entire mental model. Everything else in GraphQL is either a consequence of this rule or a detail about how it is enforced.

---

## What's actually happening

### One endpoint, one HTTP method

A REST API scatters its functionality across many URLs: `GET /users/42`, `GET /users/42/posts`, `POST /posts`, `GET /posts/17/comments`. The URL is part of the API's vocabulary. GraphQL collapses all of that into a single endpoint, almost always `POST /graphql`. Every operation — whether you are reading data, writing data, or subscribing to a live stream — goes to the same address. The operation type and the fields you want live entirely inside the request body, not in the URL.

The HTTP body is a JSON object with at minimum an `"query"` key whose value is a string containing the GraphQL operation document. A minimal request looks like this:

```
POST /graphql
Content-Type: application/json

{
  "query": "{ user(id: \"42\") { name } }"
}
```

Because everything is a POST to one URL, HTTP-level tricks that REST relies on — `GET` for caching, `PUT` for idempotent updates, the URL as a resource identity — do not apply. This is a deliberate trade-off: you gain expressive querying power, and you give up some HTTP-native affordances. Rung 5 covers the caching consequences in detail. For now, the key fact is: one endpoint, POST, body carries everything.

### The response mirrors the query shape — predict it field-for-field

The rule is strict and mechanical: every field in the response corresponds to a field in the selection set you sent. The nesting depth, the key names, even the order of keys tend to match. If you ask for three fields on a user object, you get an object with those three keys. If you nest posts inside the user, you get posts nested inside the user in the response. If you ask for `title` and `publishedAt` on each post, every post object in the response will have exactly `title` and `publishedAt`.

This predictability is not an accident — it is load-bearing. Because clients can predict the response shape statically, tooling like code generators, type-safe clients, and normalized caches all become possible. When you look at a GraphQL query, you are simultaneously reading the response schema for that specific request. They are isomorphic documents.

### The three operation types: query, mutation, and subscription

GraphQL defines exactly three top-level operation types. Understanding what each one means — and what it does not mean — is the first thing to get right.

**Query** is the read operation. It signals to the server that this operation has no side effects: it is asking for data, not changing anything. The server is free to execute the fields in a query in any order, potentially in parallel, because no field is supposed to depend on a side effect from another field. You would use a query to fetch a user's profile, retrieve a list of posts, or load the details of a single comment thread.

**Mutation** is the write operation. It signals that this operation changes state on the server — creating, updating, or deleting data. Mutations are executed sequentially, top to bottom, because order can matter: you might create a user and then immediately add them to a group in the same mutation document. A mutation still returns a selection set, just like a query does. When you create a post, you get to ask for fields on the newly created post right in the same operation — no second round-trip needed to fetch back the result. This is a significant ergonomic improvement over a REST POST that returns only a 201 and forces you to re-fetch.

**Subscription** is the server-pushed stream operation. Instead of the client polling the server repeatedly to check for new data, a subscription tells the server "whenever this event happens, push me the result." Subscriptions typically run over a persistent transport — most commonly WebSockets, though server-sent events and other streaming protocols are also used. The subscription document looks nearly identical to a query: you write a selection set, and every time the server fires the event, the client receives a message shaped like the selection set. Subscriptions are appropriate for live comment feeds, real-time dashboards, collaborative editing indicators, or any scenario where the data changes frequently and the UI should reflect that without polling.

The critical thing to internalize is that the operation type is a declaration of intent, not a magic enforcement mechanism at the field level. The server's schema defines which fields are roots of which operation type. The client uses the keyword `query`, `mutation`, or `subscription` at the top of its operation document to declare which category it is invoking.

### Fields, arguments, and selection sets

A **field** is a named piece of data you can request. Fields are always inside a **selection set** — the curly-brace block. Selection sets can be nested: each object field opens its own inner selection set.

An **argument** is a parameter passed to a specific field. Arguments appear in parentheses directly after the field name. `user(id: "42")` is calling the `user` field with an `id` argument. Arguments can appear on any field, not just root-level fields — you might pass a `limit` argument to a `posts` field nested several levels deep.

Here is the anatomy of a simple query annotated:

```graphql
query GetUserWithPosts {      # operation type + optional name
  user(id: "42") {            # field "user" with argument id
    name                      # scalar field — no selection set needed
    email
    posts(limit: 5) {         # field "posts" with argument limit
      title                   # scalar fields inside posts
      publishedAt
      commentCount
    }
  }
}
```

The name `GetUserWithPosts` is optional but strongly recommended in production code. Named operations make server-side logging, error messages, and query allow-lists far more useful than anonymous operations.

Selection sets must always terminate in scalar fields — fields that resolve to a concrete value like a string, number, boolean, or ID. You cannot leave an object field "bare" without a selection set, because the server would not know which subfields to return. This rule is what prevents accidental over-fetching at the field level.

### Variables versus inline literals

The query above used an inline literal: `user(id: "42")`. That works for quick exploration, but it creates a problem in production: if you want to fetch a different user, you have to build a new query string with the new ID interpolated in. This means string manipulation, potential injection vulnerabilities, and the inability to cache the parsed query document on the server.

**Variables** are the solution. You declare a variable with a `$` prefix and a type annotation at the operation signature, then reference it by name in the body. The actual value is passed separately in the request body under a `"variables"` key.

```graphql
query GetUserWithPosts($userId: ID!, $postLimit: Int = 5) {
  user(id: $userId) {
    name
    posts(limit: $postLimit) {
      title
    }
  }
}
```

Request body:

```json
{
  "query": "query GetUserWithPosts($userId: ID!, $postLimit: Int = 5) { ... }",
  "variables": { "userId": "42" }
}
```

`$postLimit` has a default value of `5`, so omitting it from the variables object is fine. `$userId` has a `!` making it non-null, so the server will reject the operation if it is missing. Variables make operations static strings — the document never changes, only the variables payload does — which unlocks server-side query parsing caches and makes the client code cleaner.

### The schema is the contract that validates every operation

You have been writing queries against "an imagined blog graph." What makes certain fields valid and others not? The **schema**. The schema is a typed definition of every field available in the API, what arguments each field accepts, and what type each field returns. It is written in SDL — Schema Definition Language — and lives on the server.

Before any operation executes, the GraphQL runtime validates the operation document against the schema. If you ask for a field that does not exist, reference a type incorrectly, or pass an argument of the wrong type, the server rejects the operation with a validation error before touching any data. This happens at parse time, not after half the resolvers have run. The schema is therefore the single source of truth for what the API can do, and it is machine-readable: clients can query the schema itself via a feature called introspection, which is how tools like GraphQL Playground generate their autocomplete suggestions.

Authoring schemas is the topic of Rung 3. For now, the key point is: there is a schema behind every operation you write, it validates your operation before execution, and it defines the contract between client and server.

### How this cures over-fetching and under-fetching concretely

Recall from Rung 1 that over-fetching means getting more data than you need, and under-fetching means needing more round-trips to assemble a complete view. GraphQL addresses both in the same stroke.

**Over-fetching:** A mobile client rendering a user list needs only `name` and `avatarUrl`. With REST, the `/users` endpoint returns every field on the user — bio, email, preferences, follower count — and the client discards the rest. With GraphQL, the mobile client writes a selection set with only `name` and `avatarUrl`, and the response contains only those two fields. The server never serializes the fields the client did not ask for.

**Under-fetching:** That same mobile client needs to render a profile page showing the user, their last three posts, and the number of comments on each post. With REST, that might require three requests: one for the user, one for the posts, one for comment counts. With GraphQL, the client writes a single nested query that traverses user → posts → commentCount, and all of it comes back in one response. The nesting in the query directly models the data relationships, and the server traverses those relationships in a single round-trip from the client's perspective.

This is why GraphQL was originally designed for mobile clients on constrained networks: it eliminates both wasted bandwidth (over-fetching) and wasted round-trips (under-fetching) in a single mechanism.

---

## The workflow (copy this)

Use this five-step process every time you need to write a GraphQL operation.

**Step 1 — Identify what the screen needs.**
Start from the UI, not from the database. What data does this view render? List every piece of information that will appear on screen. Ignore fields you do not actually need; the discipline of writing selection sets starts here.

**Step 2 — Write the selection set top-down.**
Start at the root. What is the top-level field? `user`? `post`? `feed`? Write that field. Open a selection set. Ask: what fields on this object do I need? Write those. For each object-type field, recurse: open another selection set, ask the same question. Do not reach for fields out of habit or because they might be useful later — write only what Step 1 identified.

**Step 3 — Parameterize with arguments.**
For each field that needs to be scoped or filtered — a specific user by ID, a limited list of posts, a date-range filter — add the appropriate arguments. If the values will vary at runtime, convert them to variables at the operation signature. If they are truly static, inline literals are fine.

**Step 4 — Predict the response JSON.**
Before sending the operation, write down what you expect the response to look like. This is not guesswork — it follows mechanically from the selection set. Every field you listed becomes a key in the response object at the same nesting level. Scalar fields become string/number/boolean values. Object fields become nested objects. List fields become arrays. Writing this prediction out loud (or in a comment) verifies your understanding and catches obvious mistakes before a server round-trip.

**Step 5 — Classify the operation type.**
Ask: does this operation read or write? Does it push data from the server on an ongoing basis? If read, prefix with `query`. If write, prefix with `mutation`. If ongoing server-push, prefix with `subscription`. Add a descriptive name immediately after the operation type keyword.

---

## Produce the artifact

Three operations against an imagined blog graph, annotated, with the predicted response JSON for the query operation.

```graphql
# ── OPERATION 1: QUERY (read) ───────────────────────────────────────────────
# Reads data; no side effects. Safe to run multiple times.
# Fetches: one user by ID, their 5 most recent posts, and each post's comment count.

query GetUserWithRecentPosts($userId: ID!, $postLimit: Int = 5) {
  user(id: $userId) {          # root field: user, scoped by ID argument
    id
    name
    email
    posts(limit: $postLimit, orderBy: PUBLISHED_AT_DESC) {  # nested field with args
      id
      title
      publishedAt
      commentCount             # scalar: server computes this from the comments relation
    }
  }
}

# Variables:
# { "userId": "user_abc123" }

# ── PREDICTED RESPONSE JSON ──────────────────────────────────────────────────
# The response mirrors the selection set exactly.
#
# {
#   "data": {
#     "user": {
#       "id": "user_abc123",
#       "name": "Priya Nair",
#       "email": "priya@example.com",
#       "posts": [
#         {
#           "id": "post_001",
#           "title": "Understanding GraphQL Variables",
#           "publishedAt": "2025-11-14T09:00:00Z",
#           "commentCount": 12
#         },
#         {
#           "id": "post_002",
#           "title": "Why I Switched from REST",
#           "publishedAt": "2025-10-30T14:22:00Z",
#           "commentCount": 4
#         }
#         // ... up to 5 posts total
#       ]
#     }
#   }
# }
#
# Note: "data" is the top-level envelope GraphQL always wraps responses in.
# Under "data" sits exactly the tree we requested — user → posts → scalars.
# ─────────────────────────────────────────────────────────────────────────────


# ── OPERATION 2: MUTATION (write) ────────────────────────────────────────────
# Changes server state: creates a new post.
# Returns a selection set on the newly created post — no second round-trip needed.

mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {   # root mutation field; argument carries the new data
    id                          # ask for the server-assigned ID immediately
    title
    publishedAt
    author {                    # can traverse relations here too
      id
      name
    }
  }
}

# Variables:
# {
#   "input": {
#     "authorId": "user_abc123",
#     "title": "A Deep Dive Into Mutations",
#     "body": "Mutations in GraphQL are sequential and return results inline..."
#   }
# }

# Annotation:
# The `mutation` keyword tells the runtime to execute top-level fields sequentially.
# The selection set on `createPost` describes what we want back about the new entity —
# exactly like a query, but the entity is the one we just created.
# ─────────────────────────────────────────────────────────────────────────────


# ── OPERATION 3: SUBSCRIPTION (server-pushed stream) ─────────────────────────
# Opens a persistent connection (typically WebSocket).
# The server pushes a message matching this shape every time a new comment is posted
# on the specified post.

subscription WatchNewComments($postId: ID!) {
  commentAdded(postId: $postId) {   # event field; fires whenever a comment is added
    id
    body
    createdAt
    author {
      id
      name
      avatarUrl
    }
  }
}

# Variables:
# { "postId": "post_001" }

# Annotation:
# Unlike a query or mutation, this does not return once and close.
# The connection stays open. Each time someone posts a comment on post_001,
# the server pushes one message shaped like:
# {
#   "data": {
#     "commentAdded": {
#       "id": "comment_xyz",
#       "body": "Great post!",
#       "createdAt": "2025-11-15T10:05:00Z",
#       "author": {
#         "id": "user_def456",
#         "name": "Jordan Lee",
#         "avatarUrl": "https://cdn.example.com/avatars/jordan.jpg"
#       }
#     }
#   }
# }
# The client receives this event shape each time — the mirror rule still applies,
# one message per event.
# ─────────────────────────────────────────────────────────────────────────────
```

---

## Pitfalls

**Pitfall 1: Thinking GraphQL means multiple endpoints.**
The tell: a developer builds separate `/graphql/users` and `/graphql/posts` routes, or tries to organize GraphQL by resource the way REST organizes URLs.
Fix: There is exactly one endpoint — conventionally `POST /graphql`. All operations, regardless of type or domain, go there. The differentiation lives entirely inside the operation document, not in the URL. If you find yourself routing at the HTTP layer, you are applying REST patterns to a non-REST system.

**Pitfall 2: Expecting HTTP verbs to mean something.**
The tell: a developer uses `GET /graphql` for queries and `POST /graphql` for mutations, reasoning that GET = read and POST = write from REST conventions.
Fix: In GraphQL, the HTTP verb is largely irrelevant to operation semantics. Almost all GraphQL traffic uses POST regardless of whether the operation is a query, mutation, or subscription. The operation type keyword in the document body — not the HTTP method — is what distinguishes read from write. (Persisted queries sometimes use GET for cacheability, but that is an optimization layered on top, not a semantic signal.)

**Pitfall 3: Assuming a query operation can write data.**
The tell: a developer puts a field that creates a record inside a `query` operation because "queries are faster" or "it's simpler."
Fix: The `query` operation type is a semantic contract that the operation has no side effects. Some servers will enforce this; others will not, which makes it worse — silent misbehavior. If an operation changes state, declare it as `mutation`. The sequential execution semantics of mutations exist precisely because side effects can depend on each other. Use the right type even when nothing actively prevents misuse.

**Pitfall 4: Forgetting subscriptions need a different transport.**
The tell: a developer adds a subscription operation to their client and expects it to work over plain HTTP the same way queries and mutations do, then wonders why it never receives events.
Fix: Subscriptions require a persistent, bidirectional or server-push transport. WebSocket is by far the most common. Some implementations support server-sent events. Plain HTTP request-response is not appropriate — the connection closes after one response. You need to configure a subscription client that manages the WebSocket lifecycle separately from the HTTP client you use for queries and mutations. This is almost always a separate setup step in client libraries.

**Pitfall 5: Over-nesting a query just because you can.**
The tell: a developer, excited by the grain-bowl model, builds a single query that traverses user → posts → comments → authors → their other posts → those posts' tags, all in one request.
Fix: Deep nesting is technically valid but can be expensive. A deeply nested query may trigger a large fan-out of database lookups on the server, even if the response is shaped efficiently for the client. As a rule of thumb, if a selection set nests more than three or four levels deep, pause and ask whether you actually need all of it right now, or whether two smaller queries would be clearer and cheaper. Rung 5 covers query cost analysis, but even at this rung the discipline of asking "do I actually need this?" applies.

**Pitfall 6: Confusing arguments with variables.**
The tell: a developer writes `user(id: $userId)` but forgets to declare `$userId` in the operation signature, or passes the variable in the query body as a literal string instead of using the variables JSON field.
Fix: Variables must be declared at the operation signature with a type: `query GetUser($userId: ID!) { ... }`. They are then referenced with `$` in the body. The actual runtime value goes into the `"variables"` object in the HTTP body, not interpolated into the query string. Inline literals (`id: "42"`) are valid but are not variables — they are static. The two approaches serve different purposes: inline literals for genuinely static values, variables for anything that changes per request.

---

## Terms used

- **Query (GraphQL operation):** The read operation type in GraphQL, declared with the `query` keyword. Signals no side effects; fields may be executed in parallel by the server.

- **Mutation:** The write operation type, declared with the `mutation` keyword. Signals state change; top-level fields execute sequentially. Returns a selection set describing the changed data.

- **Subscription:** The server-push operation type, declared with the `subscription` keyword. Opens a persistent connection and delivers a message matching the selection set each time a specified server-side event fires.

- **Selection set:** The curly-brace block listing the fields requested in an operation. Selection sets can nest: object-type fields open inner selection sets. The response shape mirrors the selection set exactly.

- **Field (GraphQL):** A named piece of data that can appear in a selection set. Scalar fields resolve to concrete values. Object fields resolve to objects and require an inner selection set.

- **Argument:** A named parameter passed to a field, written in parentheses after the field name. Arguments scope, filter, or configure the field's return value.

- **Variable:** A named, typed placeholder declared in the operation signature (`$name: Type`) and referenced in the operation body. The runtime value is supplied in the request's `"variables"` JSON object, keeping the query document static.

- **Operation:** A single query, mutation, or subscription document sent to the GraphQL endpoint. May be named (recommended) or anonymous.

- **Endpoint:** The single URL that receives all GraphQL requests, conventionally `POST /graphql`. Unlike REST, GraphQL uses one endpoint regardless of the operation or resource.

- **Schema:** The server-side type definition of the entire API — every field, its type, its arguments, and its nullability. The schema validates every incoming operation before execution and serves as the machine-readable contract between client and server.

- **Over-fetching:** Receiving more data from an API than the client actually needs, wasting bandwidth and parse time.

- **Under-fetching:** Receiving too little data in one response and needing additional round-trips to assemble a complete view.

- **Round-trip:** One complete HTTP request-response cycle between client and server.

---

## Going deeper

**Read:**
Nearly every GraphQL provider exposes a public playground or explorer at their `/graphql` endpoint. GitHub's GraphQL API (`api.github.com/graphql`) and Shopify's Storefront API have publicly documented playgrounds. Open one, find the schema explorer, and spend fifteen minutes writing queries from scratch: pick a root field, add nested fields, add an argument, predict the response, then run it and compare. The gap between your prediction and the actual result is your current confusion — close it before moving on.

**Practice:**
Take a feature you know well from a product you use — a profile page, a search results screen, a notification feed — and write the three artifacts from this lesson's handle against an imagined schema for that product. A query that fetches the screen's initial data. A mutation that represents the primary write action on that screen. A subscription for the most natural "live update" scenario. Annotate each with its predicted response shape. You do not need a real server; the exercise is in the thinking.

**Bridge to Rung 3 — Author the schema behind these queries:**
You have been writing operations against a schema you never defined. Rung 3 flips the perspective: you will author that schema in SDL. This means writing `type User`, `type Post`, deciding which fields are nullable and which are not, and understanding why the schema's type system is more than documentation — it is the enforcement layer that makes the mirror rule possible. Everything you wrote in this lesson has a schema behind it; in Rung 3, you will build that schema from scratch.
