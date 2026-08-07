# IDOR & Broken Object-Level Authorization
> The most common real-world authz bug is one changed number in a URL — and query-layer scoping kills it by construction, not by remembering to check.

**Tier:** 5/10 - IDOR & Broken Object-Level Authorization | **Lesson handle:** `idor-broken-object-authorization`

## Intuition

You're logged into an app, looking at your invoice. The URL says `/invoices/4821`. Out of idle curiosity you change it to `/invoices/4822`. The page loads. It's someone else's invoice — their name, their amount, their bank details.

Nobody hacked anything. No password was cracked, no token was forged, no clever exploit was written. You just changed a number and the server handed over data that belonged to a different person. That's an IDOR: Insecure Direct Object Reference. It's on the OWASP Top 10 essentially every year it's published, under the broader name "Broken Object-Level Authorization" (BOLA), and it keeps showing up because the code that causes it looks completely innocent:

```js
app.get('/invoices/:id', requireLogin, async (req, res) => {
  const invoice = await db.invoices.findById(req.params.id);
  res.json(invoice);
});
```

Read that again. `requireLogin` passed — the user is authenticated. The query succeeded — the invoice exists. Every individual line did exactly what it was written to do. The bug is what's *missing*: nothing anywhere asked "does this invoice belong to this user?" The code proves you're *someone*. It never proves you're allowed to see *this particular something*.

This lesson is the payoff of Lesson 4 (Check at the Query Layer). There you learned to move the permission check from the route into the data-fetching call. Here you'll see exactly which vulnerability that move eliminates, why route-level and object-level checks are different categories of check that people conflate, and how to close the gap so it can't reopen when someone adds a new endpoint at 5pm on a Friday.

## What's actually happening

Authorization actually happens at two different granularities, and IDOR lives in the gap between them.

**Authentication** answers "who are you?" **Function-level (or route-level) authorization** answers "are you allowed to hit this endpoint at all?" — e.g., is your role permitted to call `GET /invoices/:id`. **Object-level authorization** answers a third, narrower question: "are you allowed to touch *this specific row*?" IDOR is what happens when a system implements the first two and silently skips the third.

The reason this bug is so common isn't carelessness — it's that the first two checks *feel* like they cover everything. `requireLogin` runs. Maybe there's even a `requireRole('customer')` guard. The developer's mental model says "authorization: done" and moves on. But neither of those checks looked at the `:id` in the URL. The `:id` is attacker-controlled input, exactly like a form field, and it goes straight into a database lookup with nothing standing between the request and the row.

Contrast the vulnerable handler with the fixed one:

```js
// Vulnerable: object-level check missing
const invoice = await db.invoices.findById(req.params.id);

// Fixed: ownership is part of the query, not a follow-up check
const invoice = await db.invoices.findOne({
  id: req.params.id,
  userId: req.user.id,
});
```

The fix is one extra clause. That's the whole vulnerability class, and it's also why it's so persistently underestimated: the patch is tiny, but *remembering to write it on every single object-fetching endpoint, forever, across every developer who ever touches the codebase* is the part that doesn't scale. That's a process failure wearing a technical costume, and it's why Lesson 4's architectural move — scoping at the query layer instead of trusting each route handler to remember — is the actual fix, not a patch.

Two structural points sharpen this:

**IDOR isn't only about "read."** It applies to any operation keyed by an ID the client supplies: `GET /invoices/4822` (read someone else's), `PUT /invoices/4822` (edit someone else's), `DELETE /invoices/4822` (delete someone else's), `POST /invoices/4822/comments` (attach a comment to a record you don't own). Same missing clause, four different blast radii. Write and delete variants are worse than read variants because they're not just disclosure — they're tampering or destruction of someone else's data.

**IDOR isn't only about sequential integer IDs.** "Insecure direct object reference" is a broader name than the classic "increment the number" demo suggests. If the identifier is a UUID, sequential IDs won't help an attacker guess valid values by counting — but if they get *any* valid ID belonging to another tenant (leaked in a support ticket, visible in a shared Slack channel, harvested from another API response, found in a JS bundle) and the endpoint doesn't check ownership, it's exploitable exactly the same way. UUIDs raise the cost of *finding* a target ID; they do nothing to fix the *authorization* gap. Don't let "we use UUIDs" become a substitute for actually scoping the query — that's security through obscurity wearing a randomness costume.

```mermaid
flowchart TD
    A["Request: GET /invoices/4822<br/>Authenticated as user 17"] --> B{"Route-level check:<br/>can user 17 call this endpoint?"}
    B -->|"yes - role allows it"| C{"Object-level check:<br/>does invoice 4822 belong to user 17?"}
    B -->|no| D["403 - blocked before touching data"]
    C -->|"MISSING in vulnerable code"| E["Row returned regardless of owner - IDOR"]
    C -->|"present: query scoped to userId"| F["Row returned only if owned - safe"]
```
**Route-level checks answer "can you call this endpoint"; only a separate object-level check answers "can you touch this row" — skip it and the row leaks regardless of role.**

> **Common misconception:** "We already have `requireLogin` / `requireRole` middleware on this route, so it's protected." Route-level and object-level authorization are different checks. Middleware that gates *which endpoints* a role may call says nothing about *which rows* within that endpoint a specific request may touch. You need both, and having one does not imply the other — this is precisely the gap IDOR lives in.

## The workflow (copy this)

A repeatable way to find and close IDOR gaps, whether you're auditing existing code or writing new endpoints.

1. **Inventory every endpoint that takes an ID from the client** — path params (`:id`), query strings (`?invoiceId=`), and body fields (`{ "invoiceId": ... }`). Anywhere a client-supplied identifier selects a specific row is a candidate.
2. **For each one, ask: what scopes this row to this caller?** Not "is the user logged in" — that's Lesson 2. Not "is the user's role allowed to call this route" — that's function-level. Specifically: what code, right now, ties *this row* to *this caller's identity*?
3. **If the answer is "nothing" or "a check happens after the fetch, sometimes"** — that's the gap. Note it.
4. **Close the gap at the query, not with a follow-up `if`.** Don't fetch-then-check (`if (invoice.userId !== req.user.id) return 403`) as your only line of defense — it works, but it's exactly the pattern that gets forgotten on the next endpoint, and it fetches (and briefly holds in memory) data the caller was never entitled to see. Prefer folding ownership straight into the query's `WHERE` clause per Lesson 4, so a mismatched row simply isn't in the result set. Treat "found nothing" and "found something you don't own" identically — both return 404, never a distinguishing 403 (see Pitfalls, and see Lesson 4 for the query-layer mechanics in depth).
5. **Write the negative test before you trust the fix.** Two authenticated users, two rows, cross the streams: user A requests user B's resource ID and must get a 404. This is the single highest-value authz test you can write, and Lesson 9 builds a whole adversarial suite around this shape.
6. **Repeat for every relation the object touches**, not just its direct owner column — see the multi-hop pitfall below.

```mermaid
sequenceDiagram
    participant C as Client (attacker)
    participant S as Server route
    participant Q as Query layer
    participant DB as Database

    C->>S: GET /invoices/4822 (as user 17, not the owner)
    S->>Q: getInvoice(id=4822, callerId=17)
    Q->>DB: SELECT * FROM invoices WHERE id=4822 AND user_id=17
    DB-->>Q: 0 rows
    Q-->>S: null
    S-->>C: 404 Not Found
```
**Ownership travels with the query itself, so a mismatched ID returns nothing to check — there's no code path where the wrong row makes it into a response.**

## Produce the artifact

Take one real object-fetching endpoint from your own codebase (or the invoice example if you don't have one handy) and produce two things:

**1. An IDOR audit table** for every ID-taking endpoint you inventoried in step 1:

| Endpoint | ID source | Scoping clause present? | Fix needed |
|---|---|---|---|
| `GET /invoices/:id` | path param | none — fetch by id only | add `userId` to query |
| `PUT /invoices/:id` | path param | none | add `userId` to query |
| `GET /invoices?userId=` | query string, client-supplied | trusts client-supplied `userId` directly | derive `userId` from session, ignore/reject client value |
| `POST /teams/:teamId/invite` | path param | checks `req.user.teamId === teamId` after fetch | fine, but move into query per Lesson 4 |

**2. A before/after diff** for the worst row in that table — the vulnerable handler, the scoped-query fix, and the cross-user negative test that proves it:

```js
// before (vulnerable)
app.get('/invoices/:id', requireLogin, async (req, res) => {
  const invoice = await db.invoices.findById(req.params.id);
  if (!invoice) return res.status(404).end();
  res.json(invoice);
});

// after (query-layer scoped)
app.get('/invoices/:id', requireLogin, async (req, res) => {
  const invoice = await db.invoices.findOne({
    id: req.params.id,
    userId: req.user.id,
  });
  if (!invoice) return res.status(404).end(); // same 404 whether missing or not yours
  res.json(invoice);
});

// negative test
test('user cannot fetch another user\'s invoice by id', async () => {
  const owner = await createUser();
  const attacker = await createUser();
  const invoice = await createInvoice({ userId: owner.id });

  const res = await request(app)
    .get(`/invoices/${invoice.id}`)
    .set('Authorization', bearerFor(attacker));

  expect(res.status).toBe(404);
});
```

That table plus that diff is the artifact: proof you found the gap systematically rather than by having someone stumble on it in production.

## Pitfalls

- **Fetch-then-check instead of scope-in-query.** `const x = await db.find(id); if (x.userId !== req.user.id) throw 403` works today, but it's an easy line to omit on the *next* endpoint, and it briefly loads a row into memory that the caller had no right to see (worse for large or sensitive payloads). Prefer putting ownership in the query per Lesson 4 — then there's no separate step to forget.
- **404 vs 403 leaks existence.** If you return 403 for "exists but not yours" and 404 for "doesn't exist," an attacker can binary-search your ID space to learn which IDs are real even though every request is blocked. Return 404 for both cases — the query-scoped approach does this for free, because a mismatched owner and a nonexistent row both come back as zero results.
- **Multi-hop / indirect ownership.** Direct ownership (`invoice.userId`) is the easy case. IDOR also hides in nested resources: `GET /projects/:projectId/tasks/:taskId` might correctly scope the project to the caller's org but forget that `taskId` also needs to belong to `projectId` — swap in a valid task ID from a *different* project and it may still resolve. Every ID in the path needs to be checked against every other ID in the path, not just against the caller.
- **Bulk/list endpoints filtered client-side.** `GET /invoices?userId=17` where the server trusts the `userId` query param instead of deriving it from the session is IDOR wearing a filter's clothing — the client is telling the server whose data to return. Always derive scope from authenticated session state, never from a client-supplied parameter that happens to have the right name.
- **IDs leaking through side channels.** Even a perfectly scoped endpoint doesn't help if valid IDs are exposed elsewhere the check doesn't apply — verbose error messages, sequential IDs visible in another user's shared links, autoincrement values guessable from response timing. This doesn't cause IDOR by itself, but it's what turns a theoretical gap into a practically exploitable one, so don't dismiss "our IDs are hard to guess" as sufficient — Lesson 4 territory is the fix regardless of guessability.
- **Trusting a prior check in the same request too far.** Middleware verified the user belongs to `org_42`. The handler then does `db.documents.findById(req.params.docId)` assuming "well, they're in the org, so whatever they're allowed to reach is fine" — but that only holds if `docId` is *also* scoped to `org_42` in the query. An org check is not a document check; compose them (this is Lesson 6's subject, previewed here).

## Terms used

- **IDOR (Insecure Direct Object Reference):** a vulnerability where an application exposes a direct reference to an internal object (a row ID, a file path) and lets a client access it by changing that reference, without verifying the caller is entitled to that specific object.
- **BOLA (Broken Object-Level Authorization):** the OWASP API Security naming for the same class of bug — used interchangeably with IDOR, with BOLA the more common term in API-specific writeups.
- **Object-level authorization:** the check that a specific caller may act on a specific record, distinct from function-level authorization (may this caller call this endpoint at all).
- **Scoped query:** a database query whose `WHERE` clause includes the caller's identity (or org, or role-derived condition) as a required condition, so unauthorized rows are excluded from the result set rather than filtered afterward.
- **Fetch-then-check:** an anti-pattern where a record is retrieved unconditionally and ownership is verified in application code afterward, rather than being encoded into the query itself.

## Going deeper

- OWASP's API Security Top 10 lists Broken Object-Level Authorization as its #1 category most years — worth reading their own writeup for the range of real-world variants beyond simple sequential IDs (nested resources, GraphQL field-level object references, batch endpoints).
- Lesson 4 (Check at the Query Layer) is the direct prerequisite: it's the general architectural move; this lesson is the specific vulnerability that move is designed to close.
- Lesson 6 (Composing Scopes) generalizes the "org check isn't a document check" pitfall above into a full framework for combining role-scoped, org-scoped, and resource-scoped conditions correctly.
- Lesson 9 (Testing Authorization) turns the single negative test in this lesson's artifact into a full subject × resource × action adversarial matrix.
- The companion authorization-models guide (cross-linked from this guide's brief) covers *how* permission models like RBAC/ABAC decide who owns what; this lesson assumes an ownership model already exists and focuses purely on the mechanics of enforcing it per-request.

## Check yourself

<details>
<summary>Q1: A route has `requireRole('customer')` middleware and nothing else before the database call. Is this endpoint protected against IDOR? Why or why not?</summary>

No. Role middleware is function-level authorization — it confirms the caller's role may hit this endpoint at all. It says nothing about which specific row a given request may touch. IDOR requires a separate object-level check (or a query scoped to the caller's identity) in addition to the role check.
</details>

<details>
<summary>Q2: Why does returning 403 for "exists but not yours" and 404 for "doesn't exist" create a problem, even if both responses correctly block the request?</summary>

It leaks which IDs are real. An attacker who gets a distinguishable response for "real object, not yours" versus "nonexistent object" can enumerate your ID space by observing which IDs return 403 versus 404, even though every single request was correctly denied access to the data itself.
</details>

<details>
<summary>Q3: Why doesn't switching from sequential integer IDs to UUIDs fix IDOR?</summary>

UUIDs make IDs hard to *guess by counting*, but they don't add any authorization check. If a valid UUID for another user's or tenant's object leaks through any channel (a shared link, a support ticket, another API response, a JS bundle), an endpoint that doesn't scope its query to the caller is exactly as exploitable as it would be with sequential IDs. UUIDs raise the cost of finding a target; they don't close the authorization gap.
</details>

<details>
<summary>Q4: A `GET /projects/:projectId/tasks/:taskId` endpoint correctly checks that `projectId` belongs to the caller's org. Is that sufficient?</summary>

No — this is the multi-hop pitfall. The endpoint also needs to verify that `taskId` actually belongs to `projectId`. Without that second condition, a caller could supply a valid `projectId` they own alongside a `taskId` that belongs to a *different* project, and the task might still resolve if the query only filters on the project relationship, not the task-to-project relationship.
</details>

<details>
<summary>Q5: What's the difference between "fetch-then-check" and "scope-in-query," and why does this lesson prefer the latter?</summary>

Fetch-then-check retrieves the record unconditionally, then verifies ownership in a follow-up `if` statement in application code. Scope-in-query folds the ownership condition directly into the database query's `WHERE` clause, so an unauthorized row is never returned in the first place. Scope-in-query is preferred because it can't be silently omitted on a future endpoint the way a follow-up check can, and it avoids briefly loading data into memory that the caller isn't entitled to see.
</details>

## TL;DR

- IDOR / BOLA: the most common real-world authz bug — a request succeeds because it's authenticated and hits an allowed endpoint, but nobody checked whether *this specific row* belongs to *this specific caller*.
- Route-level authorization ("can you call this endpoint") and object-level authorization ("can you touch this row") are different checks — having one does not imply the other.
- Applies to any client-supplied ID: path params, query strings, body fields — and to write/delete, not just read.
- UUIDs raise the cost of guessing an ID; they do not add an authorization check. Don't confuse obscurity for enforcement.
- Fix: scope the query itself to the caller's identity (Lesson 4), don't fetch-then-check as your only defense.
- Return 404 uniformly for "doesn't exist" and "exists but not yours" — a distinguishable 403 leaks which IDs are real.
- Check every ID in a nested path against every other ID in that path, not just the outermost one against the caller.
- The audit workflow: inventory ID-taking endpoints -> ask what scopes each row to the caller -> close gaps at the query -> write the cross-user negative test.
- The one test that matters most: user A requests user B's resource by ID and gets 404.
