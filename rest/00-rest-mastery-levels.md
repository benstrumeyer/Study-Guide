# REST Mastery Levels — Junior to Architect

A leveled guide to REST API design. Each level has a clear mental model, analogy, core concepts, and a **"you're here" checklist** so you know exactly when you've earned the next level.

Work through these in order. Don't skip levels — each one is the foundation for the next.

---

## Level 1 — What Even Is an API?

**The analogy: a restaurant.**

You're a customer (the client). The kitchen is the database — it has all the food (data). You don't walk into the kitchen yourself. Instead there's a waiter (the API) who takes your order, goes to the kitchen, and brings back what you asked for.

An **API** (Application Programming Interface) is the waiter. It's the agreed-upon set of rules for how one piece of software asks another for something.

A **REST API** specifically is a waiter who follows a particular style of service — a set of conventions about how orders are placed and how food is delivered. We'll define those conventions as we level up.

**Why does this exist?**

Without an API, your frontend (the browser) would need direct access to the database. That's like letting every customer walk into the kitchen themselves — chaotic, dangerous, and impossible to secure. The waiter is the gatekeeper.

**Core concepts:**
- Client: the thing making the request (browser, mobile app, another server)
- Server: the thing responding (your backend)
- API: the contract between them — what can be asked, and what will come back

**✅ You're at Level 1 when you can answer:**
- What is a client? What is a server?
- Why can't the browser just query the database directly?
- In the restaurant analogy, what is the API? What is the database?

---

## Level 2 — HTTP: The Language of the Web

**The analogy: sending a letter.**

HTTP is the postal system of the internet. Every interaction between client and server is a **request** (a letter you send) and a **response** (the letter you get back).

Every letter has the same structure:

```
┌─────────────────────────────────────────┐
│ REQUEST                                 │
│                                         │
│ Verb + URL      GET /users/42           │
│ Headers         Content-Type: ...       │
│                 Authorization: Bearer…  │
│ Body            { "name": "Ben" }       │
│                 (only on POST/PUT/PATCH)│
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ RESPONSE                                │
│                                         │
│ Status code     200 OK                  │
│ Headers         Content-Type: ...       │
│ Body            { "id": 42, "name":…}  │
└─────────────────────────────────────────┘
```

**The verb** tells the server what you want to do. The **URL** tells it what you're talking about. The **body** carries any data you're sending. The **status code** tells you whether it worked.

**The five verbs you need to know:**

| Verb   | Meaning              | Analogy                        |
|--------|----------------------|--------------------------------|
| GET    | Read something       | "Can I see the menu?"          |
| POST   | Create something     | "I'd like to place an order"   |
| PUT    | Replace something    | "Swap my whole order for this" |
| PATCH  | Update part of it    | "Actually, no pickles"         |
| DELETE | Remove something     | "Cancel my order"              |

**Status codes at a glance:**

| Range | Meaning       | Example                        |
|-------|---------------|--------------------------------|
| 2xx   | Success       | 200 OK, 201 Created            |
| 3xx   | Redirect      | 301 Moved Permanently          |
| 4xx   | Your fault    | 404 Not Found, 401 Unauthorized|
| 5xx   | Server's fault| 500 Internal Server Error      |

The most important rule: **4xx = the client did something wrong. 5xx = the server blew up.**

**✅ You're at Level 2 when you can answer:**
- What are the five main HTTP verbs and when do you use each?
- What does a 404 mean? A 401? A 500?
- What's the difference between a request header and a request body?
- Why would a GET request have no body?

---

## Level 3 — REST: A Style, Not a Protocol

**The analogy: IKEA instructions.**

REST isn't a technology or a library. It's a **set of conventions** — like IKEA's instruction style. IKEA doesn't mandate what tools you use, but if you follow their conventions (numbered steps, diagrams, standard fasteners), the result is predictable and anyone can pick up where you left off.

REST (Representational State Transfer) is a set of six constraints defined by Roy Fielding in 2000. You don't need to memorize all six, but here are the ones that shape real-world APIs:

**1. Client-Server separation.**
The client and server are independent. The browser doesn't know how the database works. The server doesn't know what the browser looks like. They only communicate through the API contract.

**2. Statelessness.**
Every request must contain all the information the server needs to fulfill it. The server doesn't remember you between requests. It's like a waiter with amnesia — every time you call them over, you have to re-introduce yourself. This is why auth tokens exist: you attach your identity to every request.

**3. Uniform interface.**
All resources are accessed the same way. No special snowflakes. This is the big one — it's what makes REST predictable.

**4. Layered system.**
The client doesn't know (or care) if there's a load balancer, a cache, or three servers behind the API. It just talks to one URL.

**✅ You're at Level 3 when you can answer:**
- What does "stateless" mean and why does it matter?
- Why is REST called a "style" rather than a protocol?
- What's the difference between REST and HTTP?
- If REST is stateless, how does the server know who you are?

---

## Level 4 — Resources and URLs: Nouns, Not Verbs

**The analogy: a filing cabinet.**

A REST API is organized around **resources** — things, not actions. A resource is like a drawer in a filing cabinet. You have a Users drawer, a Posts drawer, a Comments drawer.

**The golden rule: URLs are nouns. Verbs are HTTP methods.**

```
❌ Bad (RPC-style, action in the URL)
GET  /getUser/42
POST /createPost
POST /deleteComment/7

✅ Good (REST-style, noun in the URL)
GET    /users/42
POST   /posts
DELETE /comments/7
```

**URL patterns:**

| Pattern              | What it means                    |
|----------------------|----------------------------------|
| GET /users           | Get all users                    |
| POST /users          | Create a new user                |
| GET /users/42        | Get user with id 42              |
| PUT /users/42        | Replace user 42 entirely         |
| PATCH /users/42      | Update part of user 42           |
| DELETE /users/42     | Delete user 42                   |
| GET /users/42/posts  | Get all posts belonging to user 42|

**Nesting** (like `/users/42/posts`) expresses relationships — "give me the posts that belong to this user." But don't nest more than two levels deep. `/users/42/posts/7/comments/3/likes` is a bad filing system — you'd never find anything.

**✅ You're at Level 4 when you can answer:**
- What's wrong with `POST /deleteUser/42`?
- How would you design the URL for "get all comments on post 7"?
- What's the difference between `PUT /users/42` and `PATCH /users/42`?
- Why shouldn't URLs contain verbs?

---

## Level 5 — Request and Response Bodies

**The analogy: the order slip and the receipt.**

When you POST or PATCH, you're sending data to the server. That data goes in the **request body** — the order slip. When the server responds, it sends data back in the **response body** — the receipt.

In modern REST APIs, both are almost always **JSON** (JavaScript Object Notation).

**Creating a user (POST):**

```
POST /users
Content-Type: application/json

{
  "name": "Ben",
  "email": "ben@example.com",
  "role": "provider"
}
```

The server responds:

```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "clx123abc",
  "name": "Ben",
  "email": "ben@example.com",
  "role": "provider",
  "createdAt": "2026-01-01T00:00:00Z"
}
```

Notice: the client sent `name`, `email`, `role`. The server gave back those fields *plus* `id` and `createdAt` — things only the server can generate.

**Headers you'll see constantly:**

| Header          | What it does                                      |
|-----------------|---------------------------------------------------|
| Content-Type    | "Here's what format I'm sending" (usually application/json) |
| Accept          | "Here's what format I want back"                  |
| Authorization   | "Here's who I am" (Bearer token, API key, etc.)   |

**The `Content-Type` rule:** if you're sending a body, always set `Content-Type: application/json`. If you don't, the server might not know how to read it — like handing the waiter an order written in a language they don't speak.

**✅ You're at Level 5 when you can answer:**
- What's the difference between a request body and a response body?
- Why does GET have no request body?
- What does `Content-Type: application/json` tell the server?
- Why does the response to a POST usually contain more fields than the request?

---

## Level 6 — Status Codes In Depth

**The analogy: the waiter's facial expression.**

Status codes are how the server communicates what happened — without you having to read the whole response body first. A good API uses them precisely. A bad API returns 200 OK for everything and hides errors inside the body (don't do this).

**The codes you'll actually use:**

| Code | Name                  | When to use it                                      |
|------|-----------------------|-----------------------------------------------------|
| 200  | OK                    | Successful GET, PATCH, DELETE                       |
| 201  | Created               | Successful POST that made a new resource            |
| 204  | No Content            | Success but nothing to return (e.g. DELETE)         |
| 400  | Bad Request           | Client sent malformed or invalid data               |
| 401  | Unauthorized          | Not authenticated — who are you?                    |
| 403  | Forbidden             | Authenticated but not allowed — I know who you are, no |
| 404  | Not Found             | Resource doesn't exist                              |
| 409  | Conflict              | Duplicate — e.g. email already registered           |
| 422  | Unprocessable Entity  | Input is valid JSON but fails business rules        |
| 429  | Too Many Requests     | Rate limited                                        |
| 500  | Internal Server Error | Unhandled exception — server blew up               |

**The 401 vs 403 distinction is a common interview question:**
- 401: "I don't know who you are. Please log in."
- 403: "I know exactly who you are. You're just not allowed to do this."

**The 400 vs 422 distinction:**
- 400: malformed request — missing required field, wrong data type, unparseable JSON
- 422: valid request structure but semantically wrong — e.g. "endDate cannot be before startDate"

**✅ You're at Level 6 when you can answer:**
- What's the difference between 401 and 403?
- When do you use 204 vs 200?
- Why is returning 200 for an error bad practice?
- What status code do you return when someone tries to register with an email that's already taken?

---

## Level 7 — Authentication and Authorization

**The analogy: a hotel key card.**

Authentication = proving who you are (checking in at the front desk, getting your key card).
Authorization = what you're allowed to do (your key card only opens your room, not every room).

**Three common REST auth patterns:**

**1. API Keys** — a static secret string, sent in a header.
```
Authorization: ApiKey sk-abc123...
```
Simple. Good for server-to-server. Bad for browsers (hard to keep secret).

**2. JWT (JSON Web Token)** — a signed token the server issues after login.
```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```
The token encodes the user's identity and is cryptographically signed. The server can verify it without a database lookup. Used in Doxy's auth layer.

**3. Session cookies** — the server stores a session, sends back a cookie. The browser automatically attaches the cookie to every subsequent request.

**The statelessness connection:**
Because REST is stateless, the server can't remember "Ben logged in earlier." So the client must prove its identity on every request by attaching the token or cookie. The server verifies it fresh each time.

**✅ You're at Level 7 when you can answer:**
- What's the difference between authentication and authorization?
- Why can't the server just "remember" you're logged in?
- What does a Bearer token actually contain?
- What's the tradeoff between API keys and JWTs?

---

## Level 8 — REST Pain Points

**The analogy: a menu with no substitutions.**

You've been using REST, you understand it well. Now it's time to see its cracks — because this is exactly what motivated GraphQL, gRPC, and other modern API styles.

**1. Over-fetching.**
You need the user's name to show in a navbar. The API gives you name, email, role, createdAt, address, preferences, and 12 other fields. You asked for a sandwich, you got a banquet. The extra data wastes bandwidth and parsing time.

**2. Under-fetching (the N+1 problem).**
You want to show a list of posts with each author's name. One request gives you the posts. But posts only contain `authorId`, not the author's name. So you make another request per post to get the author. For 20 posts, that's 21 requests. The waiter keeps running back to the kitchen.

**3. Versioning.**
You need to change the shape of a response — rename a field, remove one, add a required one. But existing clients are using the old shape. So you create `/api/v2/...` and now you're maintaining two versions of everything, forever.

**4. No single contract.**
With REST, you have to read documentation or look at the code to know what fields a response has. There's no built-in schema enforcement — the shape is informal unless you add something like OpenAPI on top.

**5. Multiple round-trips for complex screens.**
A dashboard that shows user info, their recent posts, and their notifications might need three separate REST requests. GraphQL collapses that into one.

**✅ You're at Level 8 when you can answer:**
- What is over-fetching? Give an example.
- What is the N+1 problem?
- Why is API versioning painful?
- What problem does GraphQL solve that REST doesn't handle well?

---

## Level 9 — REST Best Practices and API Design

**The analogy: writing a menu that everyone can read.**

At this level you're not just consuming APIs — you're designing them. These are the principles that separate a thoughtful API from one that people complain about in Slack.

**Naming:**
- Plural nouns for collections: `/users`, `/posts`, not `/user`, `/post`
- Lowercase and hyphenated: `/blog-posts`, not `/blogPosts` or `/BlogPosts`
- Never verbs in URLs: `/send-email` is wrong; `POST /emails` is right

**Idempotency:**
An operation is **idempotent** if calling it multiple times has the same effect as calling it once.
- GET: always idempotent (reading doesn't change anything)
- DELETE: idempotent (deleting something twice still results in it being deleted)
- PUT: idempotent (replacing a resource with the same data twice = same result)
- POST: NOT idempotent (creating twice creates two things)
- PATCH: usually not idempotent (depends on the operation)

This matters for retry logic — if a network hiccup causes a request to be sent twice, idempotent operations are safe to retry. POST is not.

**Pagination:**
Never return all records. For collections, always paginate:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "perPage": 20,
    "total": 843,
    "nextCursor": "clx123abc"
  }
}
```

**Error response shape:**
Be consistent. Pick a shape and stick to it across every error:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "patientName is required",
    "field": "patientName"
  }
}
```

**Filtering, sorting, searching:**
Use query parameters, not separate endpoints:
```
GET /visits?status=WAITING&sort=createdAt&order=desc
```

**✅ You're at Level 9 when you can answer:**
- What does idempotent mean and which HTTP verbs are idempotent?
- How would you design pagination for a `/visits` endpoint?
- How do you handle filtering and sorting without creating a new endpoint for each case?
- What makes a good error response body?

---

## Level 10 — REST at Scale: Caching, Rate Limiting, and Architecture

**The analogy: running a restaurant chain.**

One location is easy. A hundred locations with millions of customers — now you need systems. Level 10 is about the infrastructure concerns that only matter at scale, but that architects design for from day one.

**Caching:**
HTTP has caching built in. The server can tell the client (or a CDN) how long to keep a response:
```
Cache-Control: max-age=60
```
GET requests are cacheable by default. POST, PUT, PATCH, DELETE are not — they change state.

The **ETag** pattern: the server sends a hash of the resource. Next time the client asks, it sends `If-None-Match: <etag>`. If nothing changed, the server returns `304 Not Modified` with no body. Saves bandwidth.

**Rate limiting:**
Protect your server from being overwhelmed. Return `429 Too Many Requests` when a client exceeds their quota. Best practice is to tell them when to retry:
```
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000000
```

**Versioning strategies:**
- URL versioning: `/api/v1/users` — explicit, ugly, easy to route
- Header versioning: `Accept: application/vnd.api+json;version=1` — clean URLs, harder to test in a browser
- Most teams use URL versioning for its simplicity

**Idempotency keys:**
For non-idempotent operations (POST) at scale, clients can send an `Idempotency-Key` header. The server stores the result of the first call and returns the same result for duplicates. Stripe uses this pattern — if a payment request times out, you retry safely without double-charging.

**REST vs alternatives:**
- **GraphQL**: single endpoint, client-defined queries, solves over/under-fetching, built-in schema
- **gRPC**: binary protocol, very fast, excellent for service-to-service, poor browser support
- **tRPC**: type-safe RPC for TypeScript full-stack apps, no codegen
- REST is still the right default for public APIs and teams that need broad tooling support

**✅ You're at Level 10 when you can answer:**
- How does HTTP caching work and which requests are cacheable?
- What is an ETag and when would you use it?
- What is an idempotency key and why does Stripe use them?
- When would you choose gRPC over REST?
- What problems does GraphQL solve that REST doesn't, and what does REST do better?

---

## The Map

```
Level 1  — What is an API?               (concept)
Level 2  — HTTP basics                   (protocol)
Level 3  — REST constraints              (style)
Level 4  — Resources and URLs            (design)
Level 5  — Request/response bodies       (mechanics)
Level 6  — Status codes                  (communication)
Level 7  — Auth                          (security)
Level 8  — REST pain points              (critique)
Level 9  — Best practices                (craft)
Level 10 — Scale and architecture        (systems)
```

Start at Level 1. When you can answer every ✅ checklist question for a level without hesitation, move to the next. Levels 1–6 are junior territory. Levels 7–8 are mid-level. Levels 9–10 are senior to architect.

---

*After Level 8, return to [05-graphql-and-api-design](../doxy-me/learn/05-graphql-and-api-design.md) — the pain points you just learned are exactly what GraphQL was designed to solve.*
