# Lesson 5 — IDOR: Checking the Object, Not Just the Action

> **The role check is a category pass, not a key**: passing `order:read` permission tells you a user may read orders in general — it says nothing about whether this particular order belongs to them.

**Tier:** Intermediate  ·  **Lesson handle:** An audit of "by-ID" endpoints for one resource, each annotated with the ownership/relationship check that authorizes the specific object, and at least one IDOR found and fixed.

---

## Intuition

Picture a parking garage with a valet service. When you pull in, the attendant hands you a small paper ticket — a stub with a number on it. Later that evening you walk back to the desk and hand your ticket over. The attendant glances at it and heads into the garage.

Now here is the critical question: what exactly is the attendant checking?

A naive attendant checks only that you *have* a ticket. You presented a valid stub, so you must be entitled to a car. They head down the row, find the car whose number matches the stub, and drive it out to you. Problem: another customer earlier in the evening lost their ticket. A third person found it on the floor. That third person now walks to the desk, presents the found ticket, and drives away in someone else's car. The attendant never asked: "Is this your car?"

A correct attendant checks two things: (1) you hold a valid ticket — you are a paying customer — and (2) the ticket number corresponds to the car *you* handed over when you arrived. They have a ledger. They look up your ticket in the ledger. If the car on the ledger matches what they're about to fetch, they proceed. If someone presents a ticket they did not generate at drop-off, the ledger catches it.

The ticket is your role or permission. "Valid ticket holder" is `order:read`. The ledger entry is the per-object ownership record. Both checks are mandatory. Most authorization bugs at this rung are exactly the missing ledger check: the code confirmed you hold a ticket, found the car by number, and handed it over without consulting the ledger at all.

This is Insecure Direct Object Reference — IDOR. The object reference (the ID in the URL) is accepted and acted upon without verifying that the caller is entitled to *that specific object*.

---

## What's Actually Happening

### The three-layer journey of a request

When a request like `GET /orders/8821` arrives at your server, it passes through roughly three conceptual checkpoints before data is returned:

**Layer 1 — Authentication.** The server inspects the token, session cookie, or API key. It answers: who is this person? It resolves to a principal — say, user ID `u-991`. If this check fails, the server returns `401 Unauthorized`. At this layer the server knows *who* is asking.

**Layer 2 — Action-type authorization.** The server checks whether this principal holds a permission that allows the action being requested on this resource type. "Does user `u-991` have `order:read`?" If the user is in the `customer` role and `customer` grants `order:read`, this check passes. If it fails, the server returns `403 Forbidden`. At this layer the server knows *whether this class of action is permitted for this class of user*.

**Layer 3 — Object-level authorization.** The server fetches order `8821` and asks: does `u-991` have a relationship to *this row* that justifies this action? Ownership is the most common relationship — is the `owner_id` on this order `u-991`? If yes, proceed. If no, return `403`. At this layer the server knows *whether this specific object is accessible to this specific caller*.

IDOR is the complete omission of Layer 3. Authentication passed. Action-type authorization passed. The code fetched order `8821` and returned it. Customer `u-991` just read an order that belongs to `u-442`.

```mermaid
sequenceDiagram
    participant C as Caller (u-991)
    participant S as Server
    participant DB as Database

    C->>S: GET /orders/8821 (token)
    S->>S: Layer 1 — authenticate token, resolve principal u-991
    S->>S: Layer 2 — does u-991 hold order:read?
    S->>DB: Fetch order 8821
    DB-->>S: order (customer_id = u-442)
    S->>S: Layer 3 — does order.customer_id == u-991?
    alt Layer 3 skipped (IDOR)
        S-->>C: 200 OK — returns u-442's order
    else Layer 3 enforced
        S-->>C: 403 Forbidden
    end
```

**IDOR is Layer 3 silently skipped — auth and permission checks both pass while the object itself is never matched against the caller.**

The reason IDOR is so prevalent is that the missing check is an *absence*, not a visible error. The code does not crash. The query succeeds. The response looks correct. Nothing in logs is obviously wrong. A code reviewer scanning quickly sees the permission check, sees the database fetch, sees the response — and the pattern feels complete. The gap is invisible unless you are specifically looking for it.

### Why action-type checks are necessary but not sufficient

Action-type checks answer a categorical question: "May users of this kind perform actions of this kind?" That is a useful and important check. Without it, any authenticated user could perform any action on any resource type, which is obviously wrong. But the categorical check treats all objects of a type as interchangeable. It says "you may read *an* order" — it cannot say "you may read *this* order" because it has not consulted the object yet.

Think of it as a library card check versus a book checkout record. The card confirms you are a registered patron and may borrow books. The checkout record confirms this copy of this book is checked out to you, not to someone else. A library that checks the card but has no checkout records would let any patron walk out with any book.

### Unguessable IDs are obfuscation, not authorization

A common — and dangerously wrong — instinct when confronted with IDOR is to switch from sequential integer IDs to UUIDs or other long random identifiers. The reasoning goes: "If the attacker cannot guess the ID, they cannot access the resource."

This is obfuscation, not authorization. Here is why it fails in practice.

IDs leak constantly. They appear in:

- **URLs** in browser history, proxy logs, CDN access logs, referrer headers when a link is followed outward to a third-party service.
- **API responses** — a user who legitimately receives one order often receives IDs of related objects: seller IDs, shipment IDs, support ticket IDs.
- **Shared links** — users email links to each other, paste them into Slack, post them in support threads.
- **Webhooks and notifications** — event payloads frequently embed object IDs in plaintext.
- **Error messages** — stack traces, validation errors, and 404 messages sometimes reflect the queried ID back to the caller.

An attacker does not need to *guess* an ID. They need only one legitimate context in which the system revealed it — their own account, a shared link, a log they obtained through another path. Once the ID is known, the authorization failure is exploitable regardless of how random the ID looks.

The correct mental model: ID secrecy is a speed bump that raises the effort to *find* an exploitable ID. Authorization is the gate that prevents exploitation even when the ID is known. Speed bumps and gates serve different purposes. A speed bump alone is not a gate.

Using UUIDs is still a sensible practice for other reasons — they do not leak record counts, they are safe to generate client-side in distributed systems, and they are harder to enumerate sequentially. But they must accompany an authorization check, not replace one.

### The ownership check in detail

After loading the object from the database, the server performs a relationship assertion before doing anything else with it. The simplest form is ownership:

```
order = db.orders.find(id: params[:id])
raise NotFound unless order
raise Forbidden unless order.customer_id == current_user.id
# safe to proceed
```

Notice the order of operations: find, then check. You must load the record to know who owns it. The check happens on the loaded object, not in the query. Some engineers write this as a scoped fetch — `db.orders.where(id: params[:id], customer_id: current_user.id).first` — and treat a nil result as an implicit ownership failure. Both patterns work. The important thing is that the check exists and that it precedes any data exposure.

Scoped fetches (building the ownership condition into the query itself) have an advantage: a nil result gives you no information about whether the record exists, which helps with the 403-vs-404 pitfall discussed later. But they can hide intent. Explicit post-fetch checks are more readable and easier to audit. Choose the pattern your team can review at a glance.

```mermaid
flowchart TD
    A[Request arrives with object ID] --> B{Action-type permission granted?}
    B -- No --> C[403 Forbidden]
    B -- Yes --> D[Fetch object by ID]
    D --> E{Object exists?}
    E -- No --> F[404 Not Found]
    E -- Yes --> G{Caller's relationship to object valid? owner / member / shared}
    G -- No --> H[403 or 404, depending on whether existence is secret]
    G -- Yes --> I[Proceed — return or mutate object]
```

**Every by-ID endpoint needs this full path — permission check alone stops at step B and never reaches the object-level gate at G.**

### Horizontal vs vertical escalation

IDOR is the primary vehicle for *horizontal privilege escalation* — one user reading or modifying a peer's data, with neither of them having elevated privileges. This is distinct from *vertical escalation*, where a user gains a higher privilege level than they were granted (for example, a customer performing an admin action).

Both are authorization failures, but they feel different. Vertical escalation is usually caught by role and permission checks if those checks exist. Horizontal escalation bypasses role checks entirely because both the attacker and the victim hold the same role — the only distinguishing factor is which objects belong to whom.

### The spectrum from no check to full relationship check

It helps to think of object-level authorization on a spectrum:

**No check** — the code fetches by ID and returns the result to any authenticated user who holds the action-type permission. This is full IDOR.

**Obscured IDs only** — UUIDs or other opaque identifiers replace sequential integers. The underlying check is still absent. Obfuscation only.

**Ownership check** — after loading the object, the server asserts that a single owner field matches the caller. Correct for simple ownership models.

**Membership check** — the caller is not the owner but belongs to a group (team, organization, household) that is authorized on the object. A team member reading a shared document, for example.

**Relationship / sharing check** — the server consults a permission or sharing table that expresses arbitrary relationships: "user X has been explicitly granted read access to this document by user Y." This handles delegation, shared access, and complex collaboration models.

**Attribute + condition check** — the server evaluates a richer policy: ownership, plus time window, plus resource state, plus caller attributes. This is the territory of Rung 6 (ABAC). You are not there yet at Rung 5 — just recognize that ownership is the simplest point on a spectrum of relationship checks.

Most applications at the intermediate level need at least the ownership or membership check. The sharing/relationship check becomes necessary when you introduce collaboration features.

### Sub-resources and nested objects

IDOR extends beyond the primary object. When you load an order and then return its line items, shipment records, payment method, or delivery address, each of those is also a resource. If those sub-resources can be fetched independently via their own endpoints — `GET /line-items/5519` or `GET /shipments/882` — each endpoint needs its own object-level check.

A common pattern: the developer adds the ownership check to the parent resource (`GET /orders/:id`) but forgets it on the sub-resource endpoints (`GET /shipments/:id`). The attacker cannot read the order directly — but they can read any shipment by ID, and shipments contain enough context (address, tracking number, order reference) to be sensitive.

Sub-resource endpoints are easy to overlook in audits because they do not feel like "the important endpoint." Every endpoint that accepts an object ID is a candidate for IDOR.

### Trusting IDs in the body

A subtler variant: the object ID arrives not in the URL path but in the request body. A `POST /orders/update` endpoint that reads `{ "order_id": 8821, "status": "cancelled" }` is equally susceptible. The attacker simply changes `order_id` in the payload. The same check is required — load the order, verify ownership — regardless of where the ID originated.

Some frameworks perform automatic model binding: a form field or JSON property named `order_id` is silently mapped to a column in an update query. If that column is sensitive (like `owner_id` itself), and the framework does not strip it, the attacker may overwrite ownership records directly. This is mass assignment — a related but distinct vulnerability covered in depth at Rung 7.

---

## The Workflow (copy this)

Use this process when auditing an existing codebase for object-level authorization gaps, or when building new endpoints.

**Step 1 — Enumerate every "by-ID" route.**

List all routes that accept an object identifier. This includes path parameters (`/orders/:id`), query parameters (`/orders?id=8821`), and body parameters (`{ "order_id": 8821 }`). Include sub-resource endpoints. Look especially for generic or catch-all routes that dispatch based on a type parameter — those are easy to miss.

Grep for patterns like `:id`, `params[:id]`, `req.params.id`, `findById`, `getById`, or your ORM's equivalent. Build a flat list.

**Step 2 — For each route, identify the resource type.**

Name the entity being accessed. "Order", "Shipment", "Message", "PaymentMethod". Note whether the route reads the object, modifies it, or deletes it.

**Step 3 — Identify what relationship authorizes access.**

Ask: who should be allowed to perform this action on this object? Common answers:
- "The user who owns it" — single-field ownership.
- "Any member of the organization that owns it" — membership in a parent entity.
- "Any user it has been explicitly shared with" — sharing/permission table.
- "The user who created it, or any admin" — compound condition.

Write this relationship down. This is your authorization criterion.

**Step 4 — Find where in the code the criterion is actually checked.**

Read the controller or handler for each route. Look for the ownership or relationship assertion. It should appear *after* the object is fetched and *before* any data from the object is used or returned.

If you cannot find it, that route is a candidate IDOR.

**Step 5 — Verify the check covers mutations as well as reads.**

A common gap: the ownership check exists on `GET /orders/:id` but is absent from `PUT /orders/:id` or `DELETE /orders/:id`. Each HTTP method on the same route needs its own check (or shares a before-filter that applies unconditionally).

**Step 6 — Verify sub-resource endpoints.**

For each sub-resource that has its own endpoint, repeat Steps 3–5 for the sub-resource. The sub-resource check may verify ownership of the parent (load the shipment, then verify the associated order belongs to the caller) or may have a direct ownership field.

**Step 7 — Document each endpoint's status.**

Produce the audit table (see "Produce the artifact" below). Mark each endpoint as: **Checked** (ownership/relationship check present and correct), **Missing** (no check found — IDOR), or **Partial** (check on some methods but not all, or parent checked but not sub-resources).

**Step 8 — Fix each Missing or Partial entry.**

For each IDOR or partial check, implement the appropriate ownership or relationship assertion. Write a test that demonstrates the fix: create two users, have one create an object, confirm the other cannot access it.

---

## Produce the Artifact

Complete this table for one resource type (e.g., "Order") and all its by-ID endpoints. This is your deliverable for this lesson.

```
## Object-Level Authorization Audit — [Resource: ___________]

| Route                        | Method | Action      | Who is authorized?                        | Check present? | Notes / Fix needed                         |
|------------------------------|--------|-------------|--------------------------------------------|----------------|--------------------------------------------|
| /orders/:id                  | GET    | Read order  | Owner (order.customer_id == caller.id)    | YES            | —                                          |
| /orders/:id                  | PUT    | Update order| Owner                                     | NO — IDOR      | Add ownership check after fetch            |
| /orders/:id                  | DELETE | Cancel order| Owner                                     | NO — IDOR      | Add ownership check after fetch            |
| /orders/:id/shipments        | GET    | List ships  | Owner of parent order                     | YES            | Scoped via order ownership                 |
| /shipments/:id               | GET    | Read shipmt | Owner of associated order                 | NO — IDOR      | Load shipment, verify order.customer_id    |
| /shipments/:id/tracking      | GET    | Tracking    | Owner of associated order                 | PARTIAL        | Read checked; sub-resource not checked     |
| /orders/:id/payment-method   | GET    | Read PM     | Owner                                     | NO — IDOR      | Add ownership check; payment data is PII   |

### IDORs found: [N]
### IDORs fixed in this session: [N]

### Fix example (orders PUT):
// Before (IDOR):
const order = await Order.findById(req.params.id);
res.json(order);  // returned to any authenticated user with order:read

// After (fixed):
const order = await Order.findById(req.params.id);
if (!order) return res.status(404).json({ error: 'Not found' });
if (order.customerId !== req.user.id) return res.status(403).json({ error: 'Forbidden' });
// safe to proceed
```

Fill in every row for your chosen resource. The point is to make the authorization criterion *explicit and visible* for each endpoint — even for the ones that pass — so that future reviewers can audit them at a glance rather than hunting through controller code.

---

## Pitfalls

**Pitfall 1: Relying on unguessable IDs as the only protection.**

The tell: the code review note says "we use UUIDs, so this isn't a problem." No ownership check exists anywhere on the endpoint.

Fix: UUIDs are fine to use — add the ownership check in addition to them. The check costs one field comparison after the fetch. It is not optional.

**Pitfall 2: Checking ownership on reads but not on mutations.**

The tell: `GET /orders/:id` has an ownership check; `PUT /orders/:id` and `DELETE /orders/:id` do not, because "the user has to read it before they can update it anyway." This is a false assumption — attackers call endpoints directly.

Fix: Apply the ownership check in a shared before-filter or middleware that runs for all methods on the route. Do not duplicate it per method, because per-method duplication means it will be omitted when a new method is added. A centralized before-filter makes omission visible.

**Pitfall 3: Scoping the parent but not nested sub-resources.**

The tell: `GET /orders/:id` correctly checks that the order belongs to the caller. `GET /shipments/:shipment_id` does not verify the shipment's parent order. The attacker hits the shipment endpoint directly.

Fix: Sub-resource endpoints either inherit the parent's scope (by always fetching through the parent first) or independently verify the caller's relationship to the owning entity. Audit every endpoint independently — parent scope does not automatically protect children.

**Pitfall 4: Trusting an ID in the request body over the authenticated context.**

The tell: the handler reads `req.body.userId` to determine whose order to fetch, rather than using `req.user.id` from the verified token. The attacker sets `req.body.userId` to any value they choose.

Fix: Object ownership is always checked against the principal established by authentication — the verified identity from the token or session, never from user-supplied input. Request body IDs are only used to locate the object, not to assert ownership.

**Pitfall 5: Leaking existence via 403 vs. 404.**

The tell: when a user requests an object they do not own, the server returns `403 Forbidden` — which confirms the object exists. The attacker now knows that order `8821` is a real order belonging to someone, even though they cannot read it. Combined with sequential IDs (or trial-and-error on UUIDs), this leaks membership information.

Fix: When the caller is not authorized to know whether an object exists, return `404 Not Found` regardless of whether the object was found. This hides the existence signal. The downside is a less informative error for legitimate debugging — teams often accept this tradeoff for sensitive resources. For resources whose existence is not secret (a public product SKU, for example), `403` is fine.

**Pitfall 6: Forgetting that object-level checks are needed for admin paths too.**

The tell: an admin panel has a "view any order" feature. A privilege-escalation attack or a confused-deputy scenario allows a non-admin to call the admin endpoint, bypassing both role and ownership checks.

Fix: Admin endpoints need their own access control — typically a vertical check that the caller holds an admin role. Object-level checks on admin endpoints are often relaxed intentionally (admins *should* read any object), but that intentional relaxation must be explicit, documented, and guarded by a robust vertical check. Never assume that an endpoint "only admins would know about" is unexploitable.

---

## Terms Used

- **Authentication** — The process of verifying who a requester is, typically by validating a credential (token, password, certificate). Authentication establishes identity; it grants nothing on its own.

- **Authorization** — The process of deciding what an authenticated identity is permitted to do. Authorization is always a separate step from authentication.

- **Subject / Principal** — The entity whose access is being evaluated — typically a user, a service account, or a machine identity. The terms are often used interchangeably; "principal" is more precise in formal models.

- **Resource** — The object being protected — a database row, a file, an API endpoint, a queue. In object-level authorization, the resource is a specific instance of a type (order 8821), not just the type (orders).

- **Action** — The operation being requested: read, write, update, delete, share, approve, and so on.

- **Permission** — A named capability that represents the right to perform an action on a resource type. For example, `order:read`, `order:update`.

- **RBAC (Role-Based Access Control)** — An authorization model where permissions are bundled into roles and roles are assigned to users. RBAC answers action-type questions ("may customers read orders?") but does not on its own answer object-level questions ("may this customer read this order?").

- **Object-level authorization** — The practice of verifying that a specific caller is permitted to access a specific instance of a resource, not just the resource type. The check occurs after the object is fetched.

- **Resource-level authorization** — Synonym for object-level authorization in most practical usage. Sometimes used to emphasize that the check applies to the resource as a whole, not just its type.

- **IDOR (Insecure Direct Object Reference)** — A vulnerability in which an application accepts a user-supplied identifier (ID) and acts on the object it refers to without verifying that the caller is authorized to access that specific object. The reference is "direct" because the application uses it without mediation.

- **Ownership check** — A post-fetch assertion that a field on the loaded object (typically an owner ID or creator ID) matches the authenticated caller's identity.

- **Relationship check** — A broader form of object-level authorization that evaluates a defined relationship between caller and object — ownership, group membership, or explicit sharing — rather than just a single owner field.

- **Obfuscation vs. authorization** — Obfuscation (e.g., using UUIDs) makes a value harder to guess or enumerate. Authorization makes unauthorized access impossible even when the value is known. They are not substitutes.

- **Horizontal escalation** — A privilege escalation where a user accesses or modifies another user's data at the same privilege level. IDOR is the primary vehicle for horizontal escalation.

- **Vertical escalation** — A privilege escalation where a user gains a higher privilege level than they were granted (e.g., a customer performing an admin action).

- **Trusted state** — Data whose integrity the server can vouch for because it was established through verified, server-controlled processes — the authenticated principal's ID from a verified token, the fetched database row, the server's system clock.

- **Untrusted input** — Data supplied by the caller that could have been manipulated — URL parameters, request body fields, headers that the server did not set itself.

- **Server-side enforcement** — Authorization decisions made and enforced by server code, not by the client. Object-level checks must be server-side.

- **403 Forbidden** — The HTTP status code meaning "the server understood the request but refuses to authorize it." The requester is authenticated; they simply lack permission.

- **401 Unauthorized** — The HTTP status code meaning "the server could not authenticate the requester." Despite the name, it signals an authentication failure, not an authorization failure.

- **Deny-by-default** — A design principle where access is denied unless explicitly granted. Applied to object-level authorization: if the ownership check fails or cannot be determined, the default answer is "no."

- **Audit log** — A persistent, append-only record of access and mutation events — who accessed what object, when, and with what outcome. Object-level authorization failures should be logged so patterns of probing can be detected.

- **Defense in depth** — The principle of layering multiple independent security controls so that the failure of any single control does not result in a full compromise. Object-level authorization is one layer; action-type authorization, rate limiting, and audit logging are others.

---

## Going Deeper

**Read:**

- OWASP's "Broken Object Level Authorization" (BOLA/IDOR) entry in their API Security Top 10 is the canonical short reference. It lists real-world patterns and is deliberately concise.
- Troy Hunt's writing on IDOR in public bug bounty reports shows how frequently this vulnerability appears in production systems at well-funded companies — useful context for understanding why "we reviewed the code" is insufficient without a systematic audit.

**Practice:**

- Take a small existing codebase (your own work, or an open-source project) and complete the audit table from this lesson's artifact section for one resource type. Do not stop after finding the first IDOR — audit every route, every method, every sub-resource.
- Write a test that proves the fix: create two users, have one create a resource, assert that the other receives a 403 or 404 when attempting to access it, then assert the owner can still access it. A test that only verifies the happy path (owner can read their own record) does not prove the IDOR is fixed.
- Deliberately introduce a UUID-only "defense" to the vulnerable endpoint and verify that your test still fails — this makes the obfuscation-vs-authorization lesson concrete.

**Bridge to Rung 6 — ABAC:**

Ownership is the simplest possible relationship check: one field, one comparison. But real applications quickly encounter rules that a single ownership field cannot express. "A document can be read by its owner, any member of the owner's organization, or anyone the owner has explicitly shared it with — unless the document is marked confidential, in which case only the owner and users with the `restricted-read` flag can access it." This rule combines subject attributes (org membership, flag), resource attributes (confidentiality level), action (read), and environment (sharing table). That combination is beyond RBAC and beyond simple ownership checks. It is the domain of Attribute-Based Access Control (ABAC) — the subject of Rung 6. The conceptual shift: instead of checking a relationship after the fetch, you evaluate a *policy* that can consult any attribute of the subject, resource, action, or environment. Rung 6 shows how to compose those attributes into conditions, and what you pay in auditability for the added expressiveness.
