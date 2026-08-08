# Lesson 5 — Broken Access Control and IDOR

> **The highest-impact vulnerability class is invisible to the feature's happy path**: a working system silently hands a stranger your data when the authorization check is missing or checked against the wrong thing.

**Tier:** Intermediate  ·  **Lesson handle:** A route-audit table marking every endpoint with its intended principal and whether a server-side object-level check exists, plus a corrected authorization check for one IDOR endpoint and an explicit bindable-field allow-list fixing one mass-assignment hole.

---

## Intuition

Picture a hotel with eight hundred rooms. The hotel issues key cards. Each card is encoded with a room number, and the door reader compares that number against the room it is guarding. Reasonable enough — except the front desk never actually checks that you reserved the room whose number is on the card. The card just has to be a valid card. So: you check into room 412, you find the physical card encoding format (the magnetic stripe has your room number in plain text), you write "517" on a new card with the hotel's own encoder sitting in the lobby, and now every room in the building is yours. All you needed was a pattern and curiosity.

That is Insecure Direct Object Reference in one hotel. The object is the room. The reference is the number on the key. The hotel checked authentication — you have a real key card — but it never checked authorization — does this card belong to this room, for this guest, on these nights?

Web applications make the same mistake constantly. A user logs in (authentication passes), then requests `/orders/5831`. The server looks up order 5831, confirms it exists, and returns it — without ever asking whether the authenticated user is the one who placed order 5831. The attacker logs in, makes a legitimate request for their own order `/orders/5832`, then changes one digit. If the server responds with someone else's order, it has an IDOR.

```mermaid
sequenceDiagram
    participant U as Attacker (logged in)
    participant S as Server
    U->>S: GET /orders/5832 (own order)
    S-->>U: 200, order 5832 data
    U->>S: GET /orders/5831 (one digit changed)
    S->>S: Looks up order 5831, no ownership check
    S-->>U: 200, order 5831 data (belongs to someone else)
```

*Both requests return 200 and succeed cleanly, so nothing in the server's logs marks the second one as an attack.*

Now extend the hotel analogy. Imagine the front desk also has a back office that handles payroll, surveillance, and master key issuance. There is a door to that back office. The door is unlocked. There is no sign. No key reader. Nothing. Guests are not supposed to go in there — but nobody enforced that. A guest who happens to try the door finds full payroll records and a machine that mints master keys. That is missing function-level access control: an endpoint that exists, works perfectly, and simply never checks whether the caller has the privilege to be there.

One more corner of the hotel: when you check in, the desk agent fills out a form with your name, room type, and requested amenities. The form is sent to an internal system. A clever guest discovers the form's format and submits their own version — adding a field the original form never showed: `loyalty_tier: platinum`. The system, which trusts all fields in the incoming body, happily upgrades them. That is mass assignment. The system's mistake was binding the whole incoming object onto the model instead of explicitly listing the fields it was willing to accept.

These three problems — IDOR, missing function-level control, mass assignment — all live under the same roof: broken access control. The shared fix is the same hotel policy change: the front desk checks every single request, not just the first one. It checks whether you booked that specific room. It checks whether your badge lets you into the back office. And the form processing system only reads the fields it put on the form in the first place.

---

## What's actually happening

### Why broken access control leads the breach statistics

Authorization failures are almost never caught in routine testing. The happy path always works: you request your own order, your own profile, your own invoice, and the server responds correctly. The vulnerability is only visible when you supply someone else's identifier — and automated functional tests almost never do that, because the test suite does not know to act as a different user trying to access the first user's data.

A SQL injection scanner can probe inputs for error messages. An XSS scanner can inject a payload and wait for it to reflect. An IDOR scanner needs two accounts, a mapping of which objects belong to which account, and the creativity to mix them. Most teams do not run that class of test routinely. So the vulnerability sits in production, working perfectly for every legitimate user, quietly exposing data for every attacker who tries it.

This is why broken access control consistently appears at or near the top of serious breach analyses. The bug is not dramatic. It produces no error, no crash, no anomalous log entry (from the server's perspective the request succeeded). It scales silently: once an attacker finds the pattern, they can iterate over all identifiers and extract the entire dataset.

### The three instances and their structure

**IDOR — Insecure Direct Object Reference**

The core structure: the server exposes an object identifier in a URL, a request body, or a response, and then acts on that identifier without verifying that the requesting principal owns or may access the referenced object.

The identifier does not have to be sequential integers. UUIDs, hashes, and opaque tokens are not access controls — they are just harder to enumerate. An attacker with two accounts can compare their own identifiers to understand the namespace. Identifiers also leak: they appear in server logs, browser history, referrer headers, analytics payloads, and shared URLs. "Unguessable" is not a substitute for authorization.

IDOR is not limited to read operations. An attacker can also update (`PUT /orders/5831`), delete (`DELETE /orders/5831`), or trigger actions (`POST /orders/5831/cancel`) on objects that belong to another user. The impact scales with what the endpoint does.

**Missing function-level access control**

Some endpoints are only intended for administrators, internal services, or specific roles. Missing function-level access control means those endpoints exist and respond but do not verify the caller's role or permission.

Common patterns: an admin panel route that is only hidden behind an unlisted URL; an API endpoint for bulk operations that only the frontend dashboard was supposed to call; a debug or diagnostic endpoint left enabled in production; a `/v2/` or `/internal/` path prefix that developers assumed would never be discovered.

Because these endpoints are not linked from the normal UI, developers assume users will not find them. Attackers systematically discover them through: crawling JS bundles for route strings, reading API documentation, examining Swagger/OpenAPI specs, fuzzing common paths, and reviewing mobile app binaries.

**Mass assignment**

Most web frameworks offer a convenient way to bind a request body directly onto a model or data class. The convenience is real: instead of writing twenty lines that copy each field individually, you write one line that maps the whole body.

The danger: the model has fields the user should never control. An `isAdmin` flag. A `createdAt` timestamp. A `balance` field. A `role` field. If the framework binds every incoming key by default, and the attacker sends those keys in the request body, they get written to the database. The form the user was supposed to fill out never exposed those fields, but the server accepted them anyway.

The fix is an explicit allow-list of bindable fields — the opposite of a blocklist. You name exactly the fields this endpoint is permitted to set. Everything else in the body is silently ignored, no matter what the attacker adds.

### The throughline: server-side, every request, object level

All three instances share a common cause and a common fix shape.

The cause is a failure to ask the right question at the right moment. The right question is: **may this specific principal perform this specific action on this specific resource, right now, on the server?**

Every word in that question is doing work.

"This specific principal" — not "any authenticated user," not "whoever sent a valid session token." The check is tied to an identity, and that identity has been verified on the server in this request, not assumed from the client.

"This specific action" — reading is different from writing. Writing is different from deleting. Triggering a payment is different from viewing a payment. The check should be action-aware.

"This specific resource" — not the collection, not the type, but the particular row, file, or object. A user may have permission to access their own orders without having permission to access all orders.

"Right now" — authorization is not cached from the login event. Permissions change: a user is demoted, an account is suspended, a resource is transferred. The check runs on every request.

"On the server" — this is where the rubber meets the road. The check that matters is not the one that hides a button in the UI. A missing button is not an access control. Hiding a URL is not an access control. An unguessable identifier is not an access control. The only control that counts is the one that runs inside the server process when it receives the request.

### Horizontal versus vertical privilege

It helps to name the two directions an access control failure can go.

**Horizontal privilege violation**: accessing another user's data at the same privilege level. Alice reads Bob's private messages. Alice cancels Bob's order. Alice downloads Bob's tax document. Both Alice and Bob are ordinary users — there is no privilege escalation — but Alice is reaching across to resources she does not own. Classic IDOR is horizontal.

**Vertical privilege violation**: escalating to a higher privilege level. An ordinary user reaches an admin endpoint. A read-only API key triggers a write operation. A user sets their own `isAdmin` flag via mass assignment. The attacker ends up with capabilities they were never supposed to have.

Both are serious. Horizontal violations are often more numerous in a given codebase because every shared resource type (orders, messages, files, appointments) is a potential site. Vertical violations often have higher per-incident blast radius because admin access or privilege escalation can expose the entire system.

### Centralized versus scattered authorization

There are two architectural shapes for authorization checks.

In the scattered shape, each endpoint contains its own authorization logic. Some endpoints have it, some do not, some have it for reads but not writes, some check the collection but not the individual item. A new developer writes a new endpoint and forgets to add the check because there is no obvious template to follow. The codebase accumulates gaps over time.

In the centralized shape, every request flows through one authorization layer — typically middleware or a policy enforcement point — that defaults to deny. An endpoint that does not explicitly declare what is permitted gets blocked automatically. A new developer writing a new endpoint must actively attach a policy; they cannot accidentally ship an open endpoint. Missing a check fails safe instead of silently open.

Centralized authorization is a structural control in the same sense that parameterized queries are a structural control against SQL injection. It makes the vulnerability harder to introduce by accident and easier to audit because the policy lives in one place.

The specific mechanism — middleware, decorators, policy objects, authorization attributes — varies by framework and language. The principle does not. Verify what your framework currently offers; authorization APIs evolve and the safest patterns in one version may be deprecated in another.

### Why hiding things is not a control

This point deserves emphasis because it is intuitive to developers and completely wrong from a security standpoint.

"Users will not find the admin panel because it is not linked anywhere." — They will find it. It is in the compiled JS bundle. It is in the server logs of someone who browsed to it accidentally. It is in a GitHub commit message.

"The order ID is a UUID so nobody can guess it." — UUIDs leak. They appear in emails, in server logs, in browser history, in analytics. They also do not need to be guessed: an attacker with two accounts can use their own UUIDs to explore the system and confirm whether the endpoint checks ownership.

"We do not show that button to non-admin users." — The attacker bypasses the UI entirely and sends the HTTP request directly. The UI is not in the security path.

None of these things are useless — obscurity can slightly raise the effort required — but none of them are controls in the security sense. A control must enforce the restriction even when the attacker knows the full URL and has a valid session.

### The object-level gap

A subtle and common variant: authorization is checked at the collection level but not at the item level, or vice versa.

A developer writes middleware that checks "is the user authenticated and does their role include 'view orders'?" before they reach the orders controller. That check is correct and necessary. Then the controller retrieves a specific order by ID from the URL — and never checks whether that order belongs to the authenticated user. The collection-level check passed; the object-level check was never written.

Conversely, some developers check ownership inside individual resource endpoints but never audit the higher-level collection endpoints that return lists. An endpoint that returns "all orders" without filtering to the authenticated user's orders is also an IDOR — just one that hands the attacker everything at once rather than one record at a time.

Both levels require a check. The collection must be filtered to what the principal may see. Each item must be verified as accessible to the principal who requested it.

```mermaid
flowchart TD
    A[Request arrives for a resource] --> B{"Collection-level check?<br/>(role allows 'view orders')"}
    B -- No --> D[Deny]
    B -- Yes --> C{"Object-level check?<br/>(does this order belong to this user)"}
    C -- Missing --> E[IDOR: any order by ID is returned]
    C -- Present --> F[Returns only the requesting user's order]
```

*Passing the role-level gate is necessary but not sufficient — the object-level question is a separate check that has to run too.*

---

## The workflow (copy this)

This workflow takes you through auditing a single resource's route table and produces the lesson artifact.

**Step 1 — Enumerate every endpoint for the resource**

Pick one resource (for example: orders, invoices, messages, files). List every HTTP route that touches that resource: its method, its path pattern, and what it does.

```
GET    /orders          list all orders
GET    /orders/:id      get one order
POST   /orders          create an order
PUT    /orders/:id      update an order
DELETE /orders/:id      delete an order
POST   /orders/:id/cancel  cancel an order
GET    /admin/orders    admin: list all orders across all users
```

Include routes you might not initially think of: bulk operations, status-change endpoints, sub-resource endpoints (`/orders/:id/items`), admin variants. If the routes live in the source code rather than documentation, read the router file directly.

**Step 2 — State who should be allowed for each endpoint**

For each endpoint, write down the intended principal in plain language. Be specific: "the authenticated user who owns this order" is different from "any authenticated user" which is different from "admin users only."

This step forces you to have an opinion. If you find yourself writing "any authenticated user" for an endpoint that returns another user's data, that is a flag.

**Step 3 — Confirm whether a server-side object-level check exists**

For each endpoint that involves a specific object (any route with `:id` or similar), look at the handler code and answer: does it fetch the object from the database and verify the authenticated principal is the owner or has explicit permission before returning or modifying it?

The check must be:
- Server-side (not just a UI control)
- On the specific object (not just the collection or the type)
- Executed on every request (not cached at login)
- Against the authenticated principal from the server session (not a user-supplied ID)

If the handler fetches the object and immediately returns it without any ownership verification, mark it as missing a check.

**Step 4 — Flag reliance on non-controls**

Look for these patterns and flag them explicitly in your audit:
- Comments or documentation saying "this endpoint is not linked in the UI"
- Route naming that assumes obscurity (`/internal/`, `/debug/`, `/v2-private/`)
- Ownership implied by using a UUID identifier without a database ownership check
- Authorization based on a field sent by the client (e.g., checking `req.body.userId` instead of the session-derived principal)

These are not controls. Name them.

**Step 5 — Write the corrected object-level check for the most significant IDOR**

Pick the highest-impact missing check from your audit (typically a read or write on a user-owned resource). Write the corrected handler logic. The pattern is:

1. Get the authenticated principal's ID from the server-side session (not from the request body or URL)
2. Fetch the object from the database using the object ID from the URL
3. Compare the object's owner field to the authenticated principal's ID
4. If they do not match, return an authorization error (typically 403 Forbidden) before doing anything else with the object

Note: do not return 404 in all cases reflexively — whether to leak existence is a context-dependent decision. In many cases 403 is correct and honest; in high-sensitivity cases (does this medical record exist for this patient?) a 404 to non-owners may be appropriate. The important thing is that the check exists and denies access.

```mermaid
flowchart TD
    A[Get principalId from server-side session] --> B[Fetch object by ID from the URL]
    B --> C{Object found?}
    C -- No --> D[Return 404]
    C -- Yes --> E{"object.ownerId == principalId?"}
    E -- No --> F["Return 403 (or 404 if existence must not leak)"]
    E -- Yes --> G[Proceed — return or modify the object]
```

*The comparison against the session-derived principal has to happen after the fetch and before anything else touches the object.*

**Step 6 — Write the bindable-field allow-list for the mass-assignment hole**

Find any endpoint that accepts a request body and binds it to a model. Identify which fields in the model should never be set by the user (role, isAdmin, balance, createdAt, ownerId, etc.). Write an explicit allow-list of the fields this endpoint is permitted to set. Verify in the framework's current documentation how to configure this.

---

## Produce the artifact

```markdown
## Route Audit — [Resource Name] — [Date]

### 1. Route Table

| Endpoint                        | Who allowed                              | Object-level check? | Relies on (flag if non-control)       |
|---------------------------------|------------------------------------------|---------------------|---------------------------------------|
| GET /orders                     | Authenticated user — own orders only     | N/A (collection)    | — filter to session user in query     |
| GET /orders/:id                 | Authenticated user who owns this order   | MISSING             | None — returns any order by ID        |
| POST /orders                    | Any authenticated user                   | N/A (create)        | —                                     |
| PUT /orders/:id                 | Authenticated user who owns this order   | MISSING             | None — updates any order by ID        |
| DELETE /orders/:id              | Authenticated user who owns this order   | MISSING             | None — deletes any order by ID        |
| POST /orders/:id/cancel         | Authenticated user who owns this order   | MISSING             | None                                  |
| GET /admin/orders               | Admin role only                          | MISSING             | Unlinked URL assumed obscure — FLAG   |

Rows marked MISSING are IDOR or function-level access control gaps.

---

### 2. Corrected Object-Level Check — GET /orders/:id (pseudocode)

```
// Get authenticated principal from server-side session — NOT from request body
principalId = session.userId          // set by the auth middleware, not client-supplied

// Fetch the object from the database
order = db.orders.findById(params.id)

// Handle not-found
if order is null:
    return 404

// Object-level authorization check
if order.ownerId != principalId:
    return 403 Forbidden              // or 404 if existence must not leak

// Only now proceed
return order
```

Apply the same pattern to PUT, DELETE, and POST /orders/:id/cancel.

---

### 3. Bindable-Field Allow-List Fix — POST /orders (pseudocode)

```
// Explicit allow-list of fields this endpoint may set
ALLOWED_FIELDS = ["items", "shippingAddress", "promoCode"]

// Bind only those fields from the request body
safeData = pick(req.body, ALLOWED_FIELDS)

// Fields like ownerId, status, createdAt, totalOverride are NOT in the list
// and will be set by server-side logic, not from the request
newOrder = Order.create({
    ...safeData,
    ownerId: session.userId,          // server sets this, never trusts client
    status: "pending",                // server sets this
    createdAt: now()                  // server sets this
})
```

Note: verify how your specific framework handles field filtering / strong parameters / bindable attributes — APIs vary and evolve.
```

---

## Pitfalls

**Pitfall 1: Checking authentication but not authorization**

The tell: the handler verifies the user is logged in (session exists, token is valid) and then immediately proceeds to fetch and return the object without checking ownership or permissions.

Fix: authentication and authorization are distinct steps. Authentication answers "who are you?" Authorization answers "may you do this?" Both must be checked. An endpoint that is only authentication-gated is open to every authenticated user in the system, which is almost never the intent for user-owned resources.

**Pitfall 2: Ownership check missing on one endpoint in a set**

The tell: the `GET /orders/:id` endpoint has an ownership check, but `PUT /orders/:id` or `DELETE /orders/:id` does not. The developer added the check when they thought about read access and forgot to replicate it to the mutating endpoints. Or a new endpoint was added months later without carrying the pattern forward.

Fix: treat the route table as the unit of audit, not the individual endpoint. When you add any object-level check, review the entire set of endpoints for that resource and confirm the check exists on every one. Centralized authorization middleware applied to the resource prefix helps prevent this by forcing every route through the same enforcement point.

**Pitfall 3: Treating unguessable identifiers as access control**

The tell: code review comments or design docs say "we use UUIDs so this endpoint does not need an ownership check." Database records use UUID primary keys but the handler does a plain lookup without verifying ownership.

Fix: an identifier controls findability, not access. UUIDs reduce the risk of sequential enumeration but they are not authorization. Identifiers leak through logs, emails, analytics, and shared URLs. The ownership check must exist regardless of identifier format. Think of it this way: even if an attacker could only find one valid UUID out of a billion, they would still get unauthorized access to that one record. The check is what prevents it, not the keyspace size.

**Pitfall 4: Mass assignment via blanket model binding**

The tell: a route handler passes the entire `req.body` directly into a model constructor or update call — `Order.create(req.body)` or `order.update(req.body)`. The model has fields like `status`, `ownerId`, `isFulfilled`, or `totalOverride` that should never be set by the client.

Fix: never pass a raw request body directly into a model operation. Define an explicit allow-list of fields each endpoint may set. The list should be as small as possible. Fields set by server logic (ownership, timestamps, computed values, status controlled by business rules) must not appear on the list. Verify how your framework currently handles this — many frameworks provide a built-in mechanism (strong parameters, attribute protection, permitted fields) whose syntax you should confirm against current documentation.

**Pitfall 5: Checking access at collection level but not item level**

The tell: middleware verifies the user's role permits access to the "orders" resource type, and the individual endpoint handler never performs an additional ownership check. The role check is correct and necessary but insufficient — it establishes that this user may interact with orders in general, not that this user may interact with order 5831 specifically.

Fix: distinguish two separate questions: "may this user interact with this resource type?" (role-level, usually enforced by middleware) and "does this user own or have explicit permission for this specific object?" (object-level, enforced in the handler or a shared authorization function called from the handler). Both questions must have an answer. The first is not a substitute for the second.

**Pitfall 6: Relying on client-supplied identity**

The tell: the authorization check compares ownership against a value from the request body or query string — `if (req.body.userId === order.ownerId)` — rather than against the server-side session. The attacker simply supplies the correct `userId` in the request body and the check passes.

Fix: the principal for authorization purposes must come from the server-side session — a value the server set during authentication and the client cannot alter. In most frameworks this means reading from `req.session.userId`, `req.user.id`, a decoded JWT verified server-side, or an equivalent server-controlled identity store. Never use client-supplied values as the authoritative identity for authorization decisions.

---

## Terms used

- **Broken access control** — Performing an action or reading data the user should not be permitted to; consistently among the highest-impact vulnerability categories.

- **Authorization** — Determining what an authenticated principal is permitted to do or access; the question "may this principal perform this action on this resource?"

- **Authentication** — Verifying who a principal is (proving identity); distinct from authorization.

- **IDOR** — Insecure Direct Object Reference; exposing an object identifier and acting on it without verifying the requester owns or may access that object.

- **Function-level access control** — Authorization enforced on whether a principal may invoke a particular operation or endpoint; missing it lets normal users call privileged functions.

- **Mass assignment** — Binding a request body directly onto a model so an attacker can set fields (like an admin flag) that were never exposed by the form; fixed with an explicit bindable-field allow-list.

- **Default-deny** — An authorization posture where access is refused unless explicitly granted, so a forgotten check fails safe rather than silently open.

- **Horizontal vs vertical privilege** — Horizontal: accessing another user's data at the same privilege level. Vertical: escalating to a higher privilege (e.g., ordinary user reaches admin functionality).

- **Object-level authorization** — Verifying that the authenticated principal may access or modify the specific object in question, not just the resource type in general.

- **Centralized authorization** — Routing every request through one authorization layer that defaults to deny, rather than scattering checks an engineer may forget.

- **Principal** — The authenticated identity (user, service) on whose behalf a request is made and against which authorization is evaluated.

---

## Going deeper

**Read:**
- Your framework's documentation on authorization middleware, policy objects, or route guards — confirm the current API, as authorization mechanisms evolve across framework versions.
- Your framework's documentation on model binding, strong parameters, or permitted attributes — look specifically for how it enforces field-level allow-lists.
- OWASP's Broken Access Control page for a qualitative overview of the category and common bypass patterns.

**Practice:**
- Audit one complete route table in a real codebase you have access to. Pick one resource, enumerate every endpoint, fill out the audit table from the artifact, and identify the first IDOR gap you find. Write the corrected check and submit it as a PR with the audit table attached.
- Write a test that acts as User A, creates a resource, then acts as User B and attempts to read, update, and delete that resource. Verify the test fails (unauthorized) after your fix and would have passed (returned data) before it.
- Find one endpoint in your codebase that does model binding and write out the explicit allow-list for it. Compare what you listed against what the current handler accepts.

**Bridge to Rung 6:** Access control at Rung 5 is about protecting your objects from your own users. Rung 6 moves to a different axis: Server-Side Request Forgery abuses the server's own network identity and its trusted position inside the infrastructure. Where IDOR asks "can this user see that user's data?", SSRF asks "can this user make the server call that internal endpoint — the one that is only reachable from inside the network?" The server's trusted network position is an access control problem too, just at the infrastructure layer rather than the application layer. The fix pattern is similar in spirit — allow-listing permitted destinations, failing closed by default — but the enforcement point moves from the application's authorization layer to the network egress layer.
