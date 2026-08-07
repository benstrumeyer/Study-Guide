# Rung 8 — Multi-Tenant Isolation: The Unbypassable Invariant

> **One missing filter is a data breach**: A single forgotten `WHERE tenant_id = ?` lets one customer read another customer's records — the worst headline in SaaS.

**Tier:** Advanced  ·  **Lesson handle:** A chosen tenancy strategy justified by blast radius and cost, the layer where the tenant filter cannot be forgotten, and a request trace proving tenant context came from trusted state.

---

## Intuition

Picture an apartment building. Every tenant has a key. The building manager issues each key from behind the front desk — tenants don't bring their own keys from home, and they don't get to carve a copy for themselves. The key physically cannot open any door except the tenant's own unit: that is a property of the lock-and-key design, not a property of the tenant's good intentions.

Now imagine a different building with a different security model: there is only one master key, and every locksmith who installs a door is supposed to remember to add a "tenant check" plate to the lock. If even one locksmith forgets — on one door, on one Tuesday — any key opens that door. The safety property is only as strong as the least-careful worker.

Multi-tenant isolation in software is that second building, and the engineer who forgets is not careless — they just didn't know the convention, or they were moving fast, or they were writing a one-off admin script that "didn't need it." Your job at rung 8 is to design a system where the tenant filter is structural, not conventional: baked into the design so that the forgetful engineer still gets the right answer.

This is the difference between a security policy that relies on discipline and a security invariant that relies on physics. You want physics.

---

## What's Actually Happening

### The anatomy of cross-tenant leakage

In a SaaS application, most data belongs to a tenant. Orders belong to a company. Documents belong to an organization. Messages belong to a workspace. When multiple tenants share infrastructure — which is the economic reality of most SaaS products — a database table holds rows for all of them, distinguished by a discriminator column: `tenant_id`, `org_id`, `workspace_id`, whatever the domain calls it.

Every query that retrieves or modifies rows from that table must scope to the correct tenant. When it doesn't, you get cross-tenant leakage. The leaked query returns rows from other tenants, the application surfaces them to the wrong user, and a customer reads data they have no business seeing.

Cross-tenant leakage is not a subtle vulnerability. It is not a chain of five exploits. It is a single missing clause in a single query. The customer who discovers it sends a screenshot to your CTO, your security team, and your enterprise prospect's CISO, in that order. The headline writes itself.

The terrifying part is that the application looks completely correct from the perspective of the engineer who wrote that query. The query returns rows. The rows are valid. The application renders them. There is no error, no stack trace, no 500 — just the wrong data silently on the screen.

### Why per-query discipline fails

The naive approach: tell every engineer who writes a database query to remember to add `WHERE tenant_id = ?`. This works exactly as well as telling every engineer to remember to sanitize SQL inputs — which is to say, it works until it doesn't, and when it doesn't, the consequences are severe.

The per-query approach fails for several reasons:

**New engineers don't know.** Someone joins the team on month two. The tenancy convention is in a confluence page that hasn't been updated since the initial architecture. They write a perfectly reasonable-looking query. It has no tenant filter.

**Copy-paste propagation.** A developer finds an example query, copies it, removes the tenant filter because it "doesn't apply here," and is wrong.

**The admin path.** An internal tool, a data-migration script, a background job — something that is "not customer-facing" and therefore "doesn't need the filter." Except it does, because it touches the same table.

**Code review misses it.** A 200-line PR has one query buried in a service layer. The reviewer checks the logic, the error handling, the tests. The missing clause is invisible to someone who isn't specifically auditing for it.

The conclusion is uncomfortable but inescapable: if your tenancy model requires every query author to remember to add a filter, you do not have a tenancy model. You have a prayer.

### The spectrum: from fragile to structural

Think of a spectrum from most fragile to most structural:

**Manual filtering — the raw query layer.** Engineers add `WHERE tenant_id = ?` in every query by hand. Zero enforcement. One bad PR = breach. The blast radius of a mistake is bounded only by how many rows the query touches.

**ORM-level default scopes.** Many ORMs allow you to define a default scope on a model that automatically appends a condition to every query. The filter is centralized in one place, but it can be bypassed. Developers who know the "unscoped" or "without_scope" escape hatch will use it — sometimes legitimately, sometimes carelessly. The filter is conventional, not structural.

**Scoped data-access layer — the DAL pattern.** Your application never calls the database directly from business logic. All database access goes through a data-access layer (repository, DAO, query builder, whatever your stack calls it). The DAL is initialized with a tenant context and physically cannot issue a query without the filter — there is no method on the DAL that accepts a raw query. New engineers can't bypass it because there is no bypass surface. This is the sweet spot for most applications.

**Database row-level security.** The database itself enforces that every query from a given session can only see rows belonging to the current tenant. The application sets the tenant context at connection time (or in a session variable), and the database engine silently appends the predicate to every query, regardless of what SQL the application sends. No application-level code can forget this. The protection is enforced outside the application's trust boundary. This is the strongest model, at the cost of some operational complexity.

The right place on this spectrum depends on your team, your stack, and how much you trust "convention." Larger teams with more engineers moving faster should lean harder toward the structural end.

```mermaid
flowchart LR
    A["Manual filtering<br/>WHERE tenant_id = ? by hand"] --> B["ORM default scope<br/>bypassable via 'unscoped'"]
    B --> C["Scoped DAL<br/>no raw-query bypass surface"]
    C --> D["Database RLS<br/>enforced below the app layer"]

    style A fill:#f4a6a6,stroke:#900,color:#000
    style B fill:#f6d199,stroke:#a60,color:#000
    style C fill:#c9e8a8,stroke:#360,color:#000
    style D fill:#9fd89f,stroke:#090,color:#000
```
**The further right, the less a forgetful engineer can break — enforcement moves from convention to physics.**

### Separate-DB vs separate-schema vs shared-table

Before you can enforce tenancy, you have to choose how tenants are physically isolated. Three broad strategies exist, and each has a different blast radius when something goes wrong.

**Separate database per tenant.** Each tenant gets their own database instance. A bug in a query cannot reach another tenant's data because there is no other tenant's data in the same database. Blast radius: zero cross-tenant exposure from application bugs. Cost: high. Operational overhead multiplies with tenant count. Schema migrations must run against every database. Connection pool management becomes complex. This model is justified for highly regulated industries (healthcare, finance, government) where the cost of a breach far exceeds the cost of the infrastructure.

**Separate schema per tenant.** A single database engine runs multiple schemas (namespaces), one per tenant. Tables exist in `tenant_acme.orders` and `tenant_globex.orders` rather than `shared.orders`. A query that forgets to qualify the schema name will fail or hit the wrong schema, which is at least a loud failure rather than a silent data leak. Blast radius: contained but not zero — a badly crafted cross-schema join can still leak. Cost: medium. Schema migrations must still run per tenant, but the database infrastructure is shared. This is a reasonable middle ground for mid-market SaaS products.

**Shared table with discriminator column.** All tenants share the same table. Every row has a `tenant_id` column. Blast radius: a single bad query exposes all tenants. Cost: lowest. Schema migrations run once. Connection pooling is simple. This is the default choice for most SaaS startups, and it is fine — provided you enforce the discriminator at a layer that cannot be bypassed.

| Strategy | Blast radius if app-layer filter fails | Operational cost | Typical fit |
|---|---|---|---|
| Separate DB per tenant | Zero — no other tenant's data exists in the same database | High | Highly regulated (healthcare, finance, gov) |
| Separate schema per tenant | Contained, not zero — a bad cross-schema join can still leak | Medium | Mid-market SaaS |
| Shared table + discriminator | All tenants — one bad query exposes everyone | Lowest | Most SaaS startups, given a strong enforcement layer |

**The cheaper the isolation strategy, the more weight falls on the enforcement layer to prevent a total breach.**

Choosing a strategy is not purely a security decision. It is a security-versus-cost tradeoff, and you must justify it explicitly. The justification artifact at the end of this lesson asks you to do exactly that.

### Tenant context from trusted state — never from the client

Here is where rung 8 connects directly to rung 7. If your application derives the current tenant from something the client supplies — a `tenantId` query parameter, an `X-Tenant-ID` header, a field in a JSON body — you have handed the attacker the bypass. They set `tenantId=competitor_org_id` and your tenant filter becomes a tenant selector. The filter is correctly applied; it is just filtering to the wrong tenant.

Tenant context must come from trusted state. The usual source is the authenticated session: the server decoded and validated the access token, extracted the tenant claim from inside it (which the issuer signed and the client cannot modify), and that claim is the tenant identity for the duration of the request. The tenant ID lives in server-side session state, not in the incoming HTTP parameters.

The rule is simple: the tenant context is derived from the token the server validated, never from a field in the request that the client controls. You trust the issuer. You do not trust the client.

There is an important edge case worth naming: multi-tenant users. In some platforms, a single user account belongs to multiple tenants (a consultant, an agency admin). In these cases, the token might carry multiple tenant memberships, and the user selects which tenant they are "acting as" for a given session. That selection might be made at login time (embedded in the token) or at request time (the server reads an explicit "active tenant" from a verified session store). Even then, the server verifies that the user actually belongs to the requested tenant — the client cannot manufacture that membership. The server's session store is trusted. The client's request is not.

### Composition: tenant scope plus ownership scope

Rung 5 taught you resource-level authorization: owning an object is the gate to acting on it. Rung 8 adds a layer on top — but it is not a replacement. It is a composition.

Owning an object is meaningless if the object belongs to a different tenant. The check is not "does this user own this object?" in isolation. It is "does this object belong to this tenant, and does this user own it within this tenant?" Both conditions must hold. The tenant scope narrows the universe to this tenant's objects. The ownership check narrows further to objects this user controls.

In practice, this usually means: your tenant filter runs at the data-access layer (structural, automatic), and your ownership check runs on top of the already-scoped result (explicit, per-resource). You never own a cross-tenant object, because the cross-tenant object is invisible to your queries before the ownership check even runs.

This composition is important. If you have a scoped DAL that injects the tenant filter, but your ownership check accepts a raw `object_id` parameter and looks it up with an unscoped query, you have a gap. The ownership check path must also respect the tenant scope.

### The default-safe principle

Good security design satisfies this property: a new engineer who has never heard of your tenancy model writes a query using your standard patterns and still gets the right answer. The safe path is the easy path.

If you've built a scoped DAL, the new engineer calls `repository.findOrder(id)` and automatically gets only orders from the current tenant. They don't have to know about tenant IDs. They can't forget something they were never asked to do. The invariant holds regardless of their knowledge.

If you've enabled row-level security at the database level, the new engineer writes a raw SQL query that would have been a breach, and the database silently scopes it to the current tenant anyway. The invariant holds regardless of the quality of the query.

"Default-safe" is the goal. Every design choice you make should push toward: what happens when someone does the naive, obvious thing? If the naive thing is safe, you've designed well. If the naive thing is a breach, you've built a trap.

---

## The Workflow (Copy This)

This is the three-step workflow for establishing multi-tenant isolation in a service. Work through it in order when building a new service, auditing an existing one, or adding tenancy to something that wasn't multi-tenant before.

**Step 1: Choose and justify your tenancy strategy.**

Write down which of the three strategies (separate DB, separate schema, shared table) you are using. Then write the justification in terms of blast radius and cost:
- What is the worst-case cross-tenant exposure if a bug slips through the application layer?
- What is the operational cost of this model at your current and projected tenant count?
- Does your compliance posture (HIPAA, SOC 2 Type II, GDPR, contractual obligations) mandate any minimum isolation level?

If you're choosing shared table (the most common choice), be explicit that your defense is the enforcement layer, and commit to what that layer is.

**Step 2: Establish the enforcement layer.**

Decide where the tenant filter lives, and make sure it is the layer that cannot be bypassed:

- If using database row-level security: define the policy, identify how the tenant context is set in each session, and verify that there is no connection path that bypasses the policy.
- If using a scoped DAL: make sure the DAL is the only way business logic reaches the database. If there are escape hatches (raw query methods, admin utilities), document them explicitly and audit their callers.
- If using ORM default scopes: document the bypass mechanism and explicitly review every caller that uses it.

Draw a simple diagram: Request → [Auth middleware] → [Tenant context set] → [DAL / RLS] → [Database]. Label where the tenant filter is enforced and why it can't be skipped.

**Step 3: Trace a request to verify trusted-state derivation.**

Pick a real request from your application — one that reads or writes tenant-owned data. Walk it from the client to the database:

1. Where does the request enter? (HTTP handler, GraphQL resolver, gRPC handler)
2. Where is the token validated? What middleware or interceptor does this?
3. Where is the tenant context extracted from the validated token?
4. How is the tenant context passed to the data-access layer? (Thread-local, request context object, dependency injection, function parameter)
5. Where does the tenant filter get applied? (DAL constructor, ORM scope, RLS session variable)
6. What does the SQL that actually runs against the database look like? Does it have the tenant predicate?

If you can answer all six questions with specific code references, you have a verifiable trace. If you hit a "I think it works" somewhere in that chain, that is your gap.

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Entry point (handler)
    participant M as Auth middleware
    participant Ctx as Request context
    participant DAL as DAL / RLS
    participant DB as Database

    C->>H: Request + access token
    H->>M: Validate token
    M->>M: Verify signature, iss/aud
    M->>Ctx: Extract tenant claim from validated token
    Ctx->>DAL: Propagate tenant context (thread-local / DI / param)
    DAL->>DB: Issue query with tenant predicate injected
    DB-->>DAL: Rows scoped to tenant
    DAL-->>H: Scoped result
```
**Every hop after the token check carries tenant identity as trusted state — the client never gets to name its own tenant.**

---

## Produce the Artifact

Your lesson handle is: a tenancy strategy justification, an enforcement-layer description, and a request trace. Use this template:

```
## Tenancy Strategy Justification

Service: <name>
Strategy: <Separate DB | Separate Schema | Shared Table + discriminator>

Blast radius if application layer fails:
  <What an attacker or buggy query could reach if the app-level filter is absent>

Operational cost rationale:
  <Why this strategy is or isn't sustainable at your tenant scale>

Compliance requirements:
  <Any contractual or regulatory floors on isolation>

Decision: <strategy chosen and one-sentence why>

---

## Enforcement Layer

Filter lives at: <Database RLS | Scoped DAL | ORM default scope | Manual (explain why)>

Bypass surface:
  <Is there a way to query outside the filter? If yes, what and who can use it?>

Default-safe check:
  <Would a new engineer using standard patterns get scoped queries automatically? Y/N — explain>

---

## Request Trace: <endpoint or operation name>

1. Entry point: <e.g., POST /api/orders — OrdersController.create()>
2. Token validation: <e.g., AuthMiddleware.handle() — verifies JWT signature, checks iss/aud>
3. Tenant extraction: <e.g., req.tenantId = token.claims.org_id — from verified token body>
4. Context propagation: <e.g., RequestContext object injected into OrderRepository constructor>
5. Filter application: <e.g., OrderRepository.create() calls db.query('INSERT ... WHERE tenant_id = ?', [ctx.tenantId])>
6. Final SQL: <e.g., INSERT INTO orders (tenant_id, ...) VALUES (?, ...)  -- tenant_id from server context, never from request body>

Tenant source: <Token claim | Session store>
Client-supplied tenantId used: <NO — or explain the exception and its safeguard>
```

This artifact is the conversation you want to have with your security reviewer, your infrastructure team, or the engineer onboarding to this service. It answers the three questions that matter: where is the data, where is the filter, and where did the tenant ID come from?

---

## Pitfalls

**Pitfall 1: Tenant ID from the client**

The tell: your application reads `tenantId` from a query parameter, request header, or JSON body and uses it to scope database queries without verifying that the authenticated user actually belongs to that tenant.

Fix: derive the tenant context exclusively from validated token claims or a server-side session store. If you must accept a tenant hint from the client (e.g., a user switching between organizations), verify server-side that the authenticated user is a member of the requested tenant before setting the context. The verification goes against your own authoritative membership store, not the client's assertion.

**Pitfall 2: Filtering in application code only, with no structural guarantee**

The tell: your database has no row-level security, your ORM has no default scope, your DAL has no built-in filter — and tenancy is enforced by "every query includes the WHERE clause."

Fix: move the enforcement to a layer that is harder to bypass. At minimum, build a scoped repository or data-access object that is initialized with tenant context and adds the filter in a single, centralized method. Make it the only permitted path to the database from business logic. The investment is small; the safety gain is large.

**Pitfall 3: Cross-tenant joins and subqueries**

The tell: a query joins across two tables where one is tenant-scoped and one is global, and the join condition doesn't include the tenant discriminator. Or a subquery selects from a tenant-scoped table without a tenant filter, feeding its results into a parent query that is tenant-scoped.

Fix: review every join and subquery that touches tenant-owned tables. If the join is between two tenant-owned tables, both sides need the tenant predicate. If you're joining a tenant table to a global lookup table, the global table is safe — but verify that the lookup table actually contains no tenant-specific data. Use your ORM's scoped model objects on both sides of joins, not raw table references.

**Pitfall 4: Admin and background paths skipping the scope**

The tell: your customer-facing API correctly scopes to a tenant, but your internal admin dashboard, your data-export jobs, your billing reconciliation scripts, and your support tooling all use unscoped queries because "only internal staff uses these."

Fix: internal staff can make mistakes. Admin tooling is also an attack surface (compromised admin account, SSRF, confused deputy). Require explicit, auditable justification for any query that intentionally crosses tenant boundaries. Name those places in code. Wrap them with audit logging. Review them in security audits. The default should still be tenant-scoped, with deliberate, documented exceptions — not the reverse.

**Pitfall 5: Cache keys not tenant-scoped**

The tell: you cache the result of an expensive query by a key that doesn't include the tenant ID — for example, `cache.get("orders:recent")` — and serve the cached result to any tenant who hits the same key.

Fix: include the tenant identifier in every cache key that wraps a tenant-scoped result. The pattern is `cache.get("orders:recent:{tenantId}")`. This applies to in-process caches, distributed caches (Redis, Memcached), HTTP response caches (CDN edge caching), and database query caches. Audit your cache key construction the same way you audit your query filters.

**Pitfall 6: Background jobs losing tenant context**

The tell: a background job is enqueued in the context of a specific tenant (e.g., "send the weekly report for tenant Acme"), but by the time it runs, the tenant context has been lost — the job runner has no tenant in scope, or it inherited the context of the previous job that ran on the same worker.

Fix: when a background job is enqueued, serialize the tenant context (the tenant ID, derived from trusted state at enqueue time) into the job payload. When the job runs, the worker reads the tenant ID from the payload and establishes the scoped context before doing any database work. The tenant context is data in the job, not ambient state in the worker process. Workers should also clear their tenant context between jobs to prevent bleed from a previous execution.

---

## Terms Used

- **Multi-tenancy**: An architecture where a single deployment of software serves multiple independent customers (tenants), typically sharing infrastructure.

- **Tenant**: A distinct customer or organizational unit whose data must be isolated from all other tenants. Tenants share infrastructure but must not share data.

- **Tenant isolation**: The property that one tenant's data is inaccessible to another tenant's users and queries, regardless of application bugs or user behavior.

- **Tenant discriminator**: A column (or schema, or database) that identifies which tenant owns a given row or set of rows. In shared-table designs, this is typically a `tenant_id` column present on every tenant-owned table.

- **Cross-tenant leakage**: A defect where a query, API response, or rendered page returns data belonging to a tenant other than the one the authenticated user belongs to.

- **Row-level security (RLS)**: A database feature where access policies are defined at the table level, and the database engine automatically filters query results to rows the current session is permitted to see. The filter runs inside the database, below the application layer.

- **Scoped data-access layer**: An application-layer pattern where all database access is mediated by an object or set of functions that are initialized with tenant context and automatically inject the tenant filter into every query they issue. Business logic uses only this layer, never raw database access.

- **Blast radius**: The maximum scope of harm if a given control fails. In tenancy, the blast radius of a missing filter is the set of tenants whose data could be exposed.

- **Trusted state**: Data that has been verified by the server and cannot be modified by the client. In authorization contexts, the claims inside a validated, server-verified token are trusted state. Request parameters supplied by the client are not.

- **Untrusted input**: Any data that arrives from outside the trust boundary — the client, an external API, a user-supplied field. Must be validated before use. Must never be used directly as a security principal or tenant identifier.

- **Authorization**: The decision of whether an authenticated principal is permitted to perform a specific action on a specific resource. Distinct from authentication (proving identity).

- **Principal**: The authenticated entity making a request — a user, a service account, a device.

- **Resource**: The object being acted upon — a document, an order, a message. Tenant-owned resources must be scoped to their tenant before resource-level authorization checks run.

- **Resource-level authorization**: The check that a principal is permitted to act on a specific instance of a resource (not just instances of that resource type in general). Covered in rung 5.

- **IDOR (Insecure Direct Object Reference)**: A vulnerability where a user can access a resource by supplying its identifier directly (e.g., `GET /orders/12345`) without the server verifying ownership or tenancy. The rung 5 vulnerability that tenancy isolation compounds.

- **Ownership check**: A verification that the requesting user controls or is associated with the specific resource being acted upon. Must be performed within the tenant scope, not across tenants.

- **Client-side enforcement**: Hiding or disabling UI elements to prevent unauthorized actions. Not a security control — the server must enforce independently.

- **Server-side enforcement**: Authorization decisions made and enforced by the server, where the client cannot interfere. The only valid location for security controls.

- **Defense in depth**: Layering multiple independent controls so that no single failure produces a breach. In tenancy, this means RLS plus a scoped DAL plus application-level checks, each catching what the others might miss.

- **Privilege escalation**: Gaining access or capabilities beyond what is legitimately granted. Horizontal escalation (accessing another user's data) is the classic form of a cross-tenant breach.

- **Fail-closed**: A design where the default behavior on any error, ambiguity, or missing context is to deny access rather than permit it.

- **Audit log**: An immutable record of access decisions and actions, sufficient to answer "who accessed what, when, and from which tenant context."

---

## Going Deeper

**Read:**
- Think carefully about the connection between this lesson and rung 5. If your scoped DAL enforces the tenant boundary but your ownership-check code accepts an unscoped object ID, you have a composed vulnerability: the tenant filter holds but the ownership check is still an IDOR. Re-read rung 5 with the lens of "does my ownership check respect the tenant scope?"

- Study your database's row-level security documentation. PostgreSQL's RLS implementation is the most widely documented; it uses `CREATE POLICY` statements on tables, and policies can reference session variables set by the application. Understanding how the session variable is set and cleared is critical operational knowledge.

- Review how your ORM handles default scopes and "unscoped" queries. Every major ORM has a mechanism to bypass default conditions, intended for legitimate use (admin queries, cross-tenant analytics). Knowing the bypass mechanism lets you audit its callers.

**Practice:**

1. Pick an existing service you work on. Walk the request trace template in this lesson for one read endpoint and one write endpoint. Write down the answers to all six questions. Note any "I think it works" gaps.

2. Audit your cache keys. Search your codebase for cache set/get calls that operate on tenant-owned data. Verify each one includes the tenant ID in the key.

3. Find your background jobs. For each one that touches tenant-owned data, verify that the tenant ID is serialized into the job payload at enqueue time and restored at execution time.

4. Ask: "What happens if a brand-new engineer on my team writes a query using our standard scaffolding, without looking anything up?" If the answer is "they'd probably forget the tenant filter," plan your path to making the safe path the default path.

**Bridge to Rung 9:**

You now have tenant isolation as a structural invariant inside a single service. But authorization logic — including tenant checks, ownership checks, and role checks — is scattered across every service in your fleet. Each service re-implements the same logic, sometimes differently. When a policy changes, you update it in twelve places and hope you get all twelve. When an auditor asks "show me your authorization policy," you gesture at a thousand lines of if-statements spread across the codebase.

Rung 9 addresses this directly. Policy-as-code externalizes the authorization decision from the service that enforces it. A Policy Decision Point (PDP) evaluates a declarative, versioned, testable policy and returns a verdict. The service's Policy Enforcement Point (PEP) calls the PDP and acts on the verdict, without encoding the logic itself. Policy changes deploy like code: reviewed, tested, versioned, rollback-able. Tenancy rules, ownership rules, role rules — all of them expressed in one place, tested in one place, audited in one place.

That is the next rung: splitting the decision from the enforcement, and expressing policy as code.
