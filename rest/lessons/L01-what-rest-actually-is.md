# What REST Actually Is: Resources Over HTTP

> **The core reframe**: REST is not a set of rules about URL formatting — it is an architectural style where your domain is modeled as *things* (resources), each with a stable address, and you act on them using the verbs HTTP already provides.

**Tier:** Beginner  ·  **Lesson handle:** Take three RPC-style routes you've written (e.g. `/createUser`, `/getUserOrders`, `/deleteOrder`) and rewrite them as resources + verbs (`POST /users`, `GET /users/{id}/orders`, `DELETE /orders/{id}`). Write one sentence explaining what the "resource" is in each.

---

## Intuition

Imagine a public library. The library does not have a separate door for every possible thing you might want to do: no "Get Book Door," no "Return Book Door," no "Renew Book Door." Instead, the library exposes *things* — books, each identified by a shelf location — and a small shared vocabulary of actions: borrow, return, renew. You walk up to a book at its known location and perform an action on it. The location is stable; the actions are universal.

REST works the same way. Your API exposes *resources* — users, orders, invoices, products — each living at a stable address called a URI. The actions are not invented per resource; they come from the HTTP specification: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and a handful of others. A client who knows the address of a resource and the universal vocabulary of HTTP verbs can immediately reason about what operations are possible, without reading bespoke documentation for each endpoint.

The alternative — the style REST is often contrasted with — is RPC-style endpoint design. In RPC thinking, you invent a named operation for every action your server can take:

```
POST /getUser
POST /createOrder
POST /deleteOrder
POST /getUserOrders
POST /cancelOrder
POST /updateUserEmail
```

Each of these is a custom verb, encoded in the URL, almost always sent as a `POST` regardless of whether the operation reads or writes data. The server is a bag of procedures; the URL is how you name the procedure to call. This works, but it throws away everything HTTP already knows how to do — caching, idempotent retries, safe prefetching — because the client and intermediate infrastructure have no way to know whether `/getUser` is a safe read or a destructive write.

REST says: stop inventing verbs. Start naming things. Put the noun in the path, put the action in the method. Everything downstream — caching, error handling, client libraries, documentation tooling — gets easier when you honor that separation.

---

## What's Actually Happening

### HTTP is already a protocol for acting on named resources

HTTP was designed from the start around the concept of a resource. RFC 9110 (the current HTTP semantics specification) defines a *resource* as "any information that can be identified by a URI." A URI (Uniform Resource Identifier) is the address — `https://api.example.com/orders/42`. The method (`GET`, `POST`, etc.) is the operation you want to perform on whatever lives at that address.

When you write `/deleteOrder?id=42` and route it to a `POST` handler, you are working *against* this model. The method field says "create something" but the path says "delete something." Proxies, caches, load balancers, and monitoring tools all read the method. They cannot read your private routing convention. A `GET /deleteOrder` is, to every piece of HTTP infrastructure between client and server, a safe, cacheable read. If a cache returns a stale response to that "read," you silently skip the deletion.

REST, as described by Roy Fielding in his 2000 dissertation, is a set of architectural *constraints* applied to the web's existing infrastructure. The constraints that matter most at this rung are:

- **Client-server**: the client and server are separate concerns; the client handles the user interface, the server handles data storage and logic.
- **Statelessness**: every request carries all the information the server needs to fulfill it; the server holds no session state between requests.
- **Uniform interface**: all interactions go through a consistent, well-defined interface — specifically, the HTTP method + URI combination, plus standardized headers and status codes.

The "uniform interface" constraint is what REST buys you over RPC. Because every API uses the same set of HTTP verbs, any client that understands HTTP has a reasonable starting model for any REST API. The cognitive overhead of learning an API is concentrated in learning its *resources* (what things does this service expose?) rather than also learning a bespoke operation vocabulary.

### The request line is the core unit

Every HTTP request begins with a request line:

```
METHOD /path/to/resource HTTP/1.1
```

This two-part structure — method plus path — is the atomic unit of REST API design. When you design a REST endpoint, you are designing a (method, path) pair and deciding what it means. The method carries the semantics of the operation. The path carries the identity of the resource.

```
GET    /orders/42        → fetch the order whose ID is 42
DELETE /orders/42        → delete the order whose ID is 42
PUT    /orders/42        → replace the order whose ID is 42
PATCH  /orders/42        → partially update the order whose ID is 42
POST   /orders           → create a new order (server assigns its ID)
GET    /orders           → list all orders (or a filtered subset)
```

Same path, different methods — six distinct, unambiguous operations. No custom verbs. No ambiguity about whether the operation is safe or destructive.

### Resources are not database rows

A common beginner mistake is to think "resource = table row." A resource is a conceptual thing your API exposes. It might correspond to a single database row, or to a join across five tables, or to a computed value, or to an external service's data. What matters is that it has a stable, addressable identity and a coherent representation.

Consider a resource like `GET /users/99/orders`. The "resource" here is not a table called `user_orders`. It is the *collection of orders belonging to user 99* — a meaningful domain concept that happens to require a join to construct. The path expresses a relationship: orders are nested under a specific user.

Similarly, `GET /reports/revenue-summary` might represent a computed aggregate with no direct database analog. It is still a resource: a named piece of information with a stable address.

### RPC vs. REST: a direct comparison

| Style | URL | HTTP Method | What the method conveys |
|---|---|---|---|
| RPC | `/getUser?id=99` | POST | Nothing useful — POST means "create" |
| RPC | `/createOrder` | POST | Accidentally correct |
| RPC | `/deleteOrder?id=42` | POST | Actively wrong — POST is not safe |
| RPC | `/getUserOrders?userId=99` | GET | Accidentally correct |
| REST | `/users/99` | GET | Safe, cacheable read |
| REST | `/orders` | POST | Non-idempotent create |
| REST | `/orders/42` | DELETE | Destructive, idempotent |
| REST | `/users/99/orders` | GET | Safe, cacheable read of a sub-collection |

The RPC column is not *wrong* in the sense that it will fail to deliver bytes. It is wrong in the sense that it discards information. HTTP infrastructure cannot help you because it cannot trust the semantics of the method.

---

## The Workflow (copy this)

Use this procedure every time you need to convert an RPC-style route to REST, or design a new endpoint from scratch.

**Step 1: Name the thing, not the action.**

Ask: "What *is* the thing this operation touches?" Not "What do I want to do?" but "What noun am I operating on?"

- `/createUser` → the thing is a **user**
- `/getUserOrders` → the thing is a **collection of orders belonging to a user**
- `/deleteOrder` → the thing is an **order**
- `/cancelOrder` → the thing is an **order** (cancellation is a state change on it)

Write the noun down. That noun becomes your resource name.

**Step 2: Choose the collection path.**

Resources live in collections. Collections are plural nouns:

- users → `/users`
- orders → `/orders`
- invoices → `/invoices`
- products → `/products`

If the resource is nested under another resource, express that relationship:

- orders belonging to a user → `/users/{userId}/orders`
- line items belonging to an order → `/orders/{orderId}/items`

**Step 3: Decide whether you need the collection or a specific member.**

- Operating on the whole collection? Use the collection path: `/orders`
- Operating on one specific item? Add the identifier: `/orders/42`

**Step 4: Pick the HTTP method.**

Match the action to the semantics of the method:

| Intent | Method | Notes |
|---|---|---|
| Read/fetch | `GET` | Safe and cacheable; never modifies state |
| Create (server assigns ID) | `POST` | Not idempotent; do not retry blindly |
| Replace entirely | `PUT` | Idempotent; safe to retry |
| Partial update | `PATCH` | Discussed in depth at rung 7 |
| Delete | `DELETE` | Idempotent; safe to retry |

**Step 5: Write the (method, path) pair and verify it reads naturally.**

`DELETE /orders/42` — delete the order identified by 42. Clear.
`GET /users/99/orders` — get the orders belonging to user 99. Clear.
`POST /users` — create a new user. Clear.

If you find yourself wanting to put a verb in the path (e.g., `/orders/42/cancel`), pause. Ask whether "cancel" is a state change that can be expressed as a `PATCH` or `PUT` to the order's `status` field. Sometimes a sub-resource action path is the right call (rung 7 covers this), but it should be a deliberate choice, not a default.

**Step 6: Write one sentence per resource defining what the resource *is*.**

This is not documentation busywork. It is a design forcing function. If you cannot write a clear one-sentence definition of the thing at a given path, the resource is probably not well-conceived yet.

```mermaid
flowchart TD
    A["Step 1: Name the thing<br/>(the noun, not the action)"] --> B["Step 2: Choose the collection path<br/>(plural noun)"]
    B --> C{"Step 3: Whole collection<br/>or one member?"}
    C -->|Collection| D["/orders"]
    C -->|Member| E["/orders/{id}"]
    D --> F["Step 4: Pick the HTTP method"]
    E --> F
    F --> G{"Step 5: Wanted to put<br/>a verb in the path?"}
    G -->|Yes| H["Pause, can it be a PATCH/PUT<br/>to a status field instead?"]
    G -->|No| I["Write the (method, path) pair"]
    H --> I
    I --> J["Step 6: Write one sentence<br/>defining the resource"]
```

*The workflow converges on a single (method, path) pair, pausing only when a verb tempts you into the path.*

---

## Produce the Artifact

Below is a template. Fill in the three rows with your own routes — either routes you have actually written or the example set from the lesson handle. Then add a fourth row for a route you invent yourself.

```
RPC route            →  REST method + path            Resource definition (1 sentence)
--------------------|-------------------------------|--------------------------------------------------
/createUser          →  POST /users                  | A user is a registered account in the system.
/getUserOrders       →  GET  /users/{id}/orders      | An order collection is all purchase orders
                    |                               | belonging to a specific user.
/deleteOrder         →  DELETE /orders/{id}          | An order is a single purchase transaction
                    |                               | identified by a system-assigned ID.
<your route here>    →  <method> <path>              | <one sentence>
```

**Worked example using a hypothetical e-commerce API:**

```
/createUser
  →  POST /users
  Resource: A user is a person with a registered account, identified by a server-assigned ID.

/getUserOrders
  →  GET /users/{userId}/orders
  Resource: The orders sub-collection is the set of all purchase orders placed by a specific user.

/deleteOrder
  →  DELETE /orders/{orderId}
  Resource: An order is a single purchase transaction, containing line items, totals, and status.
```

Notice what happened in each case:

- The verb (`create`, `get`, `delete`) was removed from the path entirely.
- The noun was placed in the path, plural, as a collection.
- The specific item's identity was moved to a path parameter (`{userId}`, `{orderId}`).
- The intent moved into the HTTP method, where HTTP infrastructure can actually read it.

**A slightly harder case — what about `/cancelOrder`?**

Cancel is a verb. The resource is still an order. Cancellation is a *state change* on that order. The REST translation:

```
/cancelOrder?id=42
  →  PATCH /orders/42   (with body: { "status": "cancelled" })
  Resource: An order is a purchase transaction; its status field tracks its lifecycle state.
```

You are not cancelling an order by invoking a "cancel" procedure. You are updating the order's status to `"cancelled"`. The order, at `/orders/42`, reflects its new state. A subsequent `GET /orders/42` will show `"status": "cancelled"`. The state is in the resource; the action is in the method.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Cancelled: PATCH /orders/42<br/>status = "cancelled"
    Cancelled --> [*]
```

*Cancellation isn't a procedure call, it's the order transitioning to a new status value.*

---

## Pitfalls

### Pitfall 1: Verbs in the path

**Mistake:**
```
GET  /getUser/99
POST /createOrder
POST /deleteUser/99
POST /fetchReport
```

**Why it hurts:** The method is meaningless — everything is `POST` or `GET` regardless of semantics. Caches cannot reason about whether a `GET /getUser/99` response is safe to serve stale. Retry logic cannot know whether re-sending `POST /createOrder` will duplicate the order.

**Fix:** Extract the verb, keep the noun. Move the action into the HTTP method.
```
GET    /users/99
POST   /orders
DELETE /users/99
GET    /reports/{reportId}
```

---

### Pitfall 2: Singular resource names

**Mistake:**
```
GET /user/99
GET /order/42
```

**Why it hurts:** REST collections are addressed uniformly. `/user` could mean "the user resource" (singleton) or "the user collection." Plural names disambiguate instantly: `/users` is always the collection, `/users/99` is always a member.

**Fix:** Use plural nouns for all collections.
```
GET /users/99
GET /orders/42
```

---

### Pitfall 3: Deep nesting for the sake of completeness

**Mistake:**
```
GET /users/99/orders/42/items/7/discounts/3
```

**Why it hurts:** Deeply nested paths are brittle. If `discount/3` can only ever be accessed through that exact chain, clients must construct the full path every time. In practice, a discount has its own identity; it should be directly addressable.

**Fix:** Nest one or two levels where the nesting expresses a *meaningful ownership relationship*. Beyond that, consider promoting the sub-resource to a top-level collection.
```
GET /users/99/orders          ← useful: orders scoped to a user
GET /orders/42/items          ← useful: items scoped to an order
GET /discounts/3              ← better than a 5-level chain
```

```mermaid
flowchart TD
    subgraph Brittle["Deep chain: only reachable one way"]
        U1["/users/99"] --> O1["/orders/42"] --> I1["/items/7"] --> D1["/discounts/3"]
    end
    subgraph Promoted["Promoted: directly addressable"]
        D2["/discounts/3"]
    end
```

*Two hops of nesting expresses ownership; a fifth hop just makes the resource harder to reach.*

Rung 2 covers resource modeling and nesting depth in detail.

---

### Pitfall 4: Using POST for everything

**Mistake:**
```
POST /users/99           → to read a user
POST /orders/42/fetch    → to fetch an order
POST /reports/generate   → to get a report
```

**Why it hurts:** `POST` is not safe or idempotent. Caches will not cache `POST` responses. Clients cannot retry `POST` requests without risking duplication. Monitoring tools flag `POST` errors differently than `GET` errors.

**Fix:** Use `GET` for reads. It is safe (no side effects), idempotent (same result every time), and cacheable.
```
GET /users/99
GET /orders/42
GET /reports/{id}
```

---

### Pitfall 5: Conflating the resource with the database schema

**Mistake:** Designing your URIs to mirror your database tables exactly, including join tables, foreign key columns, and internal IDs that leak implementation details.

**Why it hurts:** Your API becomes coupled to your schema. Changing the database requires changing the API contract. Clients see internal artifacts (e.g., `user_order_mapping_id`) that mean nothing to them.

**Fix:** Design resources around *domain concepts*, not storage artifacts. The API is a product; the database is an implementation detail. A `GET /users/99/orders` response should look like a coherent list of orders, not a raw join result.

---

### Pitfall 6: Treating REST as a strict rule set

**Mistake:** Refusing to use a sub-resource action path (like `POST /orders/42/cancel`) because "verbs in the path are banned."

**Why it hurts:** Some operations are genuinely action-oriented and don't map cleanly to CRUD. Forcing them into a resource model can make the API *less* intuitive, not more.

**Fix:** Understand the *principle* — prefer nouns, use HTTP methods semantically — and apply judgment. When a state change can be expressed as a `PATCH` to a field, do that. When an operation is a complex, non-idempotent action with no clean resource analog (e.g., `POST /payments/42/refund`), a sub-resource action path is an accepted convention. Know the rule before you break it. Rung 7 covers this territory directly.

---

## Terms Used

**Resource**
Any named piece of information your API exposes, identified by a URI. Examples: a user, a collection of orders, a generated report. Not the same as a database table, though the two often correspond.

**URI (Uniform Resource Identifier)**
The stable address of a resource. In HTTP APIs this is typically the path component of a URL: `/users/99`, `/orders/42/items`. The full URL includes the scheme and host: `https://api.example.com/users/99`.

**HTTP Method (verb)**
The operation you want to perform on the resource at a given URI. The primary methods are `GET` (read), `POST` (create), `PUT` (replace), `PATCH` (partial update), and `DELETE` (remove). The method is separate from the path; together they form the complete request semantics.

**Request line**
The opening line of an HTTP request, containing the method and the path: `GET /users/99 HTTP/1.1`. In REST API design, every endpoint is fundamentally a (method, path) pair.

**REST (Representational State Transfer)**
An architectural style for distributed hypermedia systems, described by Roy Fielding in 2000. In practice, "REST API" refers to an HTTP API that honors the uniform interface constraint: resources identified by URIs, manipulated through a standardized set of HTTP methods, returning representations of those resources.

**RPC (Remote Procedure Call)**
An architectural style where the client invokes named procedures on the server. In the context of HTTP APIs, "RPC-style" usually means encoding operation names in the URL (`/createUser`, `/getOrder`) rather than using HTTP methods semantically.

**Collection**
A resource that represents a group of similar items. Addressed with a plural noun path: `/users`, `/orders`. Individual members of the collection are addressed by appending an identifier: `/users/99`.

**Path parameter**
A variable segment in a URI path, conventionally written with curly braces: `/users/{id}`. At runtime, `{id}` is replaced with the actual identifier of the resource being addressed, e.g., `/users/99`.

**Safe (HTTP method property)**
A method is *safe* if it does not modify server state. `GET` and `HEAD` are safe. Safe methods can be freely retried, prefetched, or cached without risk of unintended side effects.

**Idempotent (HTTP method property)**
A method is *idempotent* if calling it multiple times with the same input produces the same server state as calling it once. `GET`, `PUT`, `DELETE`, and `HEAD` are idempotent. `POST` is not. Idempotent methods can be safely retried on network failure.

**Uniform interface**
One of Fielding's REST constraints. It means all interactions use the same small, fixed vocabulary — HTTP methods — rather than a bespoke per-service operation vocabulary. This is what makes REST APIs generically understandable to any HTTP client.

---

## Going Deeper

**Immediate practice.** Before moving to rung 2, pull up any project you have worked on and find five endpoints. Classify each one: is it RPC-style or resource-oriented? If it is RPC-style, convert it using the workflow above. The conversion exercise will surface exactly where the resource model is unclear — that tension is the signal; it means the design needs thought, not that REST is wrong.

**Roy Fielding's dissertation.** Chapter 5 of Fielding's dissertation ("Representational State Transfer") is the original source. It is academic but readable, and the constraints it describes are the actual definition of REST — not any particular framework or URL convention. Reading the original prevents cargo-culting.

**RFC 9110.** The current HTTP semantics specification. Sections on request methods (GET, POST, PUT, DELETE, etc.) define their semantics precisely, including safety and idempotency properties. When you want to know what a method *actually* means, this is the authoritative source. Check the IETF datatracker for the current version.

**What comes next.** Rung 2 — *URI Design and Resource Modeling* — takes the resource-oriented mindset installed here and turns it into a complete, defensible resource map for a real domain. You will make concrete decisions about nesting depth, when to use path parameters versus query parameters, and how to handle resources that don't fit neatly into a collection hierarchy. The single skill this rung gave you — separate the noun from the action — is the foundation everything in rung 2 stands on.
