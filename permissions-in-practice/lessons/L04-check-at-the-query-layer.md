# Check at the Query Layer
> Push authorization down from the route into the data access so the query itself returns only rows the caller may see.

**Tier:** 4/10 - Check at the Query Layer | **Lesson handle:** `check-at-the-query-layer`

## Intuition

Picture two ways to guard a filing cabinet. In the first, a clerk stands at the door: before you walk in, they check your badge, and if it's good, you're free to rummage through every drawer. In the second, the drawers themselves are locked, and your badge only opens the drawers assigned to you — the room has no guard at all, because it doesn't need one.

The clerk-at-the-door model is what most route-level authorization looks like: a middleware checks "is this user logged in, and do they generally have permission to hit this endpoint?" and then waves the request through to a handler that fetches whatever it fetches. The locked-drawers model is query-layer authorization: the permission check isn't a gate in front of the data access, it's baked into the data access. The query for "get invoice #4471" isn't `SELECT * FROM invoices WHERE id = 4471`, it's `SELECT * FROM invoices WHERE id = 4471 AND org_id = :callers_org`. If the invoice belongs to someone else's org, the query returns nothing — not a 403, not a redacted object, nothing. As far as the database is concerned, that row doesn't exist for this caller.

This is a small syntactic shift with a large structural consequence: it turns authorization from a decision the route *makes about* the data into a *constraint the data access carries with it*. Every path to that table — the main handler, the CSV export written six months later, the admin script someone writes at 2am to "just check one thing" — goes through the same constrained access and inherits the same guarantee, without anyone having to remember to add a check.

## What's actually happening

Route-level authorization checks a *general* fact and then trusts the handler with *specific* data. The check at the top of the route answers "can this user hit `GET /invoices/:id` at all?" — which is almost always yes, because most authenticated users can hit that route for *some* invoice. The question that actually matters — "can this user see *this particular* invoice?" — never gets asked, because by the time the handler has the specific ID, the authorization middleware has already finished its job and moved on.

This is the mechanical root of IDOR (you'll meet it by name in the next lesson): the route is guarded, the row is not. Query-layer authorization closes that gap by moving the check to the place where the specific row actually gets selected — the data access layer, not the HTTP layer.

Concretely, this means every query that reads or writes a caller-scoped resource takes the caller's identity (and the trusted scopes derived from it — org ID, role, ownership) as a *mandatory input to the query itself*, not as a side-channel check performed before the query runs. The policy function from Lesson 3 doesn't just return `true`/`false` for the route to act on — it also produces the *filter* that the query planner uses to constrain which rows are even eligible to be returned.

```mermaid
sequenceDiagram
    participant Client
    participant Route as Route handler
    participant Data as Data access (repository)
    participant DB as Database

    Note over Route,Data: Route-level check (wrong layer)
    Client->>Route: GET /invoices/4471
    Route->>Route: check: is user authenticated?
    Route->>Data: getInvoice(4471)
    Data->>DB: SELECT * FROM invoices WHERE id = 4471
    DB-->>Data: row (any org's invoice)
    Data-->>Route: invoice
    Route-->>Client: 200 OK (leaked)

    Note over Route,Data: Query-layer check (correct layer)
    Client->>Route: GET /invoices/4471
    Route->>Data: getInvoice(4471, callerScope)
    Data->>DB: SELECT * FROM invoices WHERE id = 4471 AND org_id = callerScope.orgId
    DB-->>Data: row or nothing
    Data-->>Route: invoice or NotFound
    Route-->>Client: 200 OK or 404
```
**The route-level check asks "can you use this endpoint?"; the query-layer check asks "can you see this row?" — only the second question matches what an attacker actually controls (the ID in the URL).**

The reason this matters more than it looks like it should: an HTTP route is a *class* of request, but an attacker doesn't attack the class, they attack an *instance* — one specific ID they typed into the URL bar. A check that only evaluates the class ("are you allowed to call this endpoint") is structurally blind to anything that varies at the instance level, which is exactly where object-level authorization bugs live. The fix isn't "add more checks to the route" — it's recognizing that the route is the wrong altitude for this decision, and relocating it to where the instance is actually resolved: the query.

## The workflow (copy this)

1. **Identify the trusted scope.** Before writing the query, know what values are safe to filter on — `callerScope.userId`, `callerScope.orgId`, `callerScope.role` — all derived server-side from the session/token, never from request params (see Lesson 3's policy function as the source).
2. **Write the query with the scope baked in, not bolted on.** The `WHERE` clause (or its ORM/query-builder equivalent) includes the scope predicate as a non-optional argument. If your data access function can be called *without* a scope, that's the bug already — design the function signature so scope is mandatory.
3. **Never fetch-then-filter in application code.** Don't pull the row unscoped and then check `if (row.orgId !== caller.orgId) throw 403`. That pattern still works today, but it's one refactor away from someone removing the `if` and shipping an IDOR — because the unscoped fetch is still sitting right there, one edit away from being trusted. Make the *query* incapable of returning the wrong row, so there's nothing dangerous left for a distracted teammate to accidentally trust.
4. **Treat "not visible" and "does not exist" identically at the boundary.** A scoped query that finds nothing returns the same empty/not-found result whether the row doesn't exist or exists but belongs to someone else. Don't leak existence via a different error code for "found but forbidden" vs. "not found" — that's an information leak in its own right (you've just told an attacker the ID is valid).
5. **Push the pattern through every access path, not just the primary handler.** Repository/DAO functions, admin tooling, background jobs, export scripts, GraphQL resolvers — anywhere a row can be read or written, the scope predicate travels with it. This is the actual payoff: you're not securing one route, you're securing a *function* that every route calls.
6. **Verify with a probe test per resource type.** For each caller-scoped table, write a test: create two orgs/users, seed a row under org A, authenticate as org B, call the data-access function with org A's row ID, assert nothing comes back. This is cheap, mechanical, and catches the exact bug class this lesson exists to prevent.

```mermaid
flowchart TD
    A["Request arrives: GET /resource/:id"] --> B["Resolve caller scope from session\n(userId, orgId, role)"]
    B --> C["Call data-access function\nwith id AND scope as required args"]
    C --> D{"Query: id matches AND scope predicate matches?"}
    D -->|"yes: row found + in scope"| E["Return row"]
    D -->|"no: wrong scope OR no such id"| F["Return NotFound\n(identical response either way)"]
```
**One scoped query collapses "forbidden" and "doesn't exist" into the same safe outcome — there's no branch where an attacker learns which one it was.**

## Produce the artifact

Take one caller-scoped resource in your own codebase (or a representative example if you're studying, not shipping) and do this:

1. Find the current read path — the function that fetches a single row by ID for that resource.
2. Write down, in one sentence, what scope *should* constrain it (owner-only? org-only? role-gated within org?).
3. Rewrite the function signature so the scope value is a required parameter — not optional, not defaulted, not derivable from a global.
4. Rewrite the query so the scope is part of the `WHERE`/filter, not a post-fetch `if` check.
5. Write the two-org probe test described in step 6 above and run it against both the old and new version of the function, so you have concrete evidence of what changed.

You now have a small, reviewable diff that demonstrates the pattern: a scope-mandatory signature, a scope-bearing query, and a test that fails on the old code and passes on the new. That diff is the artifact — it's the thing you'd point to in a PR description that says "moved this authorization check from the route to the query layer."

## Pitfalls

> **Common misconception:** "I already check permissions in the route before calling the repository, so the repository doesn't also need to check." This is the fetch-then-filter trap from a different angle — it only holds as long as *every single caller* of that repository function remembers to check first. New route, new script, new background job, someone refactoring six months from now: all of them either have to remember and re-implement the same check, or they inherit a hole. Query-layer scoping means the safety travels with the function, not with its callers' discipline.

- **Optional scope parameters.** If `getInvoice(id, orgId = null)` lets you call it without an org, someone eventually will — usually from an internal script that "obviously" doesn't need scoping, until it's copy-pasted into something that does.
- **ORMs that make "just fetch by ID" the path of least resistance.** `Invoice.findById(id)` is one line; `Invoice.findOne({ id, orgId: caller.orgId })` is two. That extra friction is exactly where regressions creep in during a refactor under deadline pressure. Consider wrapping the unscoped finder so it's simply not callable for caller-scoped tables — make the safe path the *only* path, not just the recommended one.
- **Different error codes for "not found" vs. "not yours."** Returning 404 for missing rows but 403 for rows that exist-but-aren't-yours tells an attacker the ID space is valid, which is a genuine (if smaller) information leak. Prefer identical 404s for both.
- **Scoping the list endpoint but not the detail endpoint.** Teams often remember to scope `GET /invoices` (the list) because it's obviously multi-tenant, but forget `GET /invoices/:id` because "well, they'd need to guess a valid ID first" — which is precisely the IDOR assumption that doesn't hold up.
- **Trusting a client-supplied scope value.** If `orgId` ever comes from a request body, query param, or hidden form field instead of from the session/token, the entire pattern collapses — the attacker just supplies their own scope. Scope must be derived server-side, every time (this is the deny-by-default discipline from Lesson 2, applied at the query boundary).
- **Joins that widen scope silently.** A scoped query on the primary table can still leak if a join pulls in a related table that isn't independently scoped — e.g., invoice is org-scoped but the join to `line_items` isn't, and line items happen to be globally unique IDs without an org check of their own.

## Terms used

- **Query layer / data access layer** — the code that actually talks to the database (a repository function, DAO, ORM call, or raw query) as distinct from the route/controller that receives the HTTP request.
- **IDOR (Insecure/Broken Direct Object Reference)** — reading or modifying a resource by supplying its identifier directly, when the system doesn't verify the caller is entitled to that specific instance. Covered in depth in Lesson 5.
- **Scope predicate** — the filter condition (e.g., `org_id = :callerOrgId`) that constrains a query to only the rows a given caller is entitled to see.
- **Fetch-then-filter** — the anti-pattern of retrieving a row unscoped and checking entitlement in application code afterward, instead of constraining the query itself.
- **Trusted server state** — values like session-derived `userId` or `orgId` that the server itself computed and can trust, as opposed to values submitted by the client, which cannot be trusted as authorization inputs.

## Going deeper

- If your ORM supports it, look into **row-level security (RLS)** at the database level (e.g., PostgreSQL RLS policies) as a defense-in-depth backstop — it enforces scoping even if application code forgets, at the cost of another place the policy has to live. Whether that's worth the duplication is a real tradeoff, not a slam dunk; see the table below.
- Look at how your framework's ORM handles **default scopes** or **global query scopes** (many ORMs — e.g., Laravel's Eloquent, some Rails patterns — support attaching a scope to *every* query against a model automatically). These can turn "developer must remember to scope" into "scoping is structurally the default," which is a strictly stronger guarantee — but verify the escape hatches (raw queries, `.unscoped()` calls) are also audited.
- Read up on **multi-tenancy data isolation strategies** (shared table + tenant column vs. schema-per-tenant vs. database-per-tenant) — query-layer scoping is the shared-table approach, and it's the cheapest to operate but leans hardest on this lesson's discipline being applied consistently.

| Approach | Where the check lives | Strength | Cost |
|---|---|---|---|
| Route-level check only | HTTP handler, before data access | Weak — blind to per-instance access (classic IDOR surface) | Cheapest to write |
| Fetch-then-filter | Application code, after unscoped fetch | Weak — one accidental edit from a hole; unscoped fetch still exists | Cheap, but fragile |
| Query-layer scoping (this lesson) | Data access function, in the query itself | Strong — every caller of the function inherits the guarantee | Requires disciplined function signatures |
| Query-layer scoping + DB row-level security | Query layer AND the database | Strongest — survives even a query-layer mistake | Two places to keep in sync; more operational complexity |

## Check yourself

1. Why does checking authorization at the route level fail to prevent IDOR, even when the check is real and correctly implemented?
2. What's wrong with this pattern: `const row = await db.invoices.findById(id); if (row.orgId !== caller.orgId) throw new ForbiddenError();`?
3. Why should a scoped query return the same "not found" response whether the row doesn't exist or exists under a different scope?
4. Name two places in a codebase besides the "main" API route that also need query-layer scoping, and explain why they're easy to forget.

<details><summary>Answers</summary>

1. Route-level checks evaluate a *class* of request ("can this user call this endpoint at all") but the attacker controls an *instance* (the specific ID in the URL/body). The route check passes for legitimate users regardless of which row they're asking for, so it never evaluates the one thing that actually varies per-attack: which row.
2. The fetch is unscoped — the dangerous, all-rows-reachable query still exists in the code. The `if` check works today, but it's one accidental deletion, refactor, or copy-paste-without-the-check away from becoming an IDOR. It also does unnecessary work (fetches a row it may then discard) and, if not careful, can leak timing or error-detail differences between "not found" and "forbidden."
3. Returning a different response (e.g., a distinct 403 vs. 404) for "exists but not yours" tells an attacker the ID they guessed is valid, narrowing their search space — an information leak that helps enumerate real resource IDs even without ever seeing their contents.
4. Background jobs/cron scripts, CSV/data export endpoints, admin tooling, GraphQL resolvers, and internal scripts written for one-off debugging. They're easy to forget because they're written under the assumption "this only runs for me/an admin/internally," which quietly erodes as the codebase grows and more people touch these paths without the same scrutiny as the primary user-facing route.

</details>

## TL;DR

- Route-level authorization answers "can you use this endpoint?" — it's structurally blind to IDOR, which lives at the level of "can you see *this* row?"
- Query-layer authorization bakes the scope predicate (org, owner, role) directly into the `WHERE` clause of the data-access query, not into an `if` check after an unscoped fetch.
- Fetch-then-filter is a trap: the unscoped, dangerous query still exists in the code, one edit away from being trusted by a future caller.
- Make scope a *required* parameter on data-access functions — never optional, never client-supplied, always derived from trusted server state (session/token).
- Return identical "not found" responses whether a row doesn't exist or exists outside the caller's scope — don't leak which one it was.
- Scoping the query, not the route, means every caller of that function — new routes, scripts, jobs, exports — inherits the guarantee automatically.
- Watch for scope-widening joins: a scoped primary table can still leak through an unscoped related table.
- Verify with a two-tenant probe test: seed a row under org A, query as org B, assert nothing returns.
