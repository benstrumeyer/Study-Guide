# Row-Level Security and Unforgettable Scoping
> Move the tenant filter out of application code and into a layer that cannot be skipped, then prove it under the exact conditions where it usually fails: pooled connections and privileged roles.

**Tier:** 5/10 - Row-Level Security and Unforgettable Scoping | **Lesson handle:** `row-level-security`

## Intuition

Lesson 2 taught you the `tenant_id` model: every table has the column, every query filters on it. That works right up until the moment a developer — you, six months from now, tired, under deadline pressure — writes a query and forgets the `WHERE tenant_id = ?`. The query still runs. It still returns rows. It just returns *everyone's* rows, and nothing in the stack objects.

That's the core problem this lesson solves. `tenant_id` filtering is a **convention**, and conventions are things humans forget. What you want instead is a **constraint** — something enforced by a layer that doesn't get tired, doesn't have deadlines, and can't be talked out of doing its job by a code reviewer skimming a big PR.

There are two ways to build that constraint:

1. **Database-enforced**: push the filter into the database itself, using a feature like PostgreSQL's Row-Level Security (RLS), so that even a raw, hand-written, un-reviewed SQL query physically cannot see another tenant's rows.
2. **Application-enforced but unforgettable**: build a mandatory scoped data-access layer — a repository, an ORM middleware, a query-builder wrapper — that makes it *structurally impossible* to issue a query without a tenant filter, because the only way to get a database handle is one that's already scoped.

Both approaches share the same goal: take the tenant filter out of "things a human has to remember" and put it in "things the system guarantees." The rest of this lesson is about building one of these, and then — critically — *testing that it actually holds* under the two conditions that break naive implementations: connection pooling and privileged/admin roles.

## What's actually happening

### Why "just remember the WHERE clause" doesn't scale

At small team size, with a small codebase, tenant-id discipline can hold for a while through code review. It stops holding when any of these become true — and in a growing B2B SaaS company, they all eventually become true:

- The team grows past the size where one person reviews every query.
- Someone adds a new table and forgets the tenant_id filter isn't there by default — it's added by discipline, not by a schema constraint.
- An analyst, a support engineer, or a background job runs an ad-hoc query directly against the database, bypassing the ORM entirely.
- A junior engineer writes a raw SQL query for a performance-sensitive path and doesn't know the convention.
- An LLM-assisted coding tool generates a query from a prompt and doesn't include the filter because nothing forced it to.

Every one of these is a normal, unremarkable event in a maturing engineering org. None of them require malice. That's what makes tenant_id-by-convention dangerous: the failure mode isn't a rare edge case, it's the default outcome of normal software entropy over a long enough timeline.

### Option A: Row-Level Security (database-enforced)

Row-Level Security is a feature in databases like PostgreSQL where you attach a **policy** to a table that the database evaluates on every single row, for every single query, regardless of what SQL was written. The policy typically compares a row's `tenant_id` column against a **session-level setting** that says "which tenant is this connection currently acting as."

The mental model: instead of the application asking "give me rows where tenant_id = X" and trusting itself to always ask that way, the application says "this connection is now tenant X" once, and the database itself silently rewrites *every* query against protected tables to add the tenant filter — even `SELECT *`, even a query someone pastes into a psql shell by hand.

The core mechanics:

1. You enable RLS on a table (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`).
2. You define a policy that says rows are visible only where `tenant_id = current_setting('app.tenant_id')` (or equivalent — the specific mechanism varies).
3. On every connection or transaction, before running tenant queries, the application sets that session variable to the current, trust-derived tenant (see Lesson 4 — never a client-supplied value).
4. From that point on, *any* query against that table — ORM-generated, hand-written, run by a support tool — is silently filtered by the database, not the application.

This is powerful because it moves the enforcement point beneath the application entirely. A bug in application code, a missing WHERE clause, a new engineer who doesn't know the convention — none of it matters, because the database itself won't return rows outside the policy.

### Option B: The mandatory scoped data layer (application-enforced, unforgettable)

Not every database supports RLS, and not every team wants to take on its operational complexity (more on that below). The alternative is to build a **mandatory scoped repository** — a layer where the *only* way to get something that can run a query is an object that already carries the tenant filter baked in.

The trick is making it structurally impossible to bypass, not just conventionally discouraged. Concretely:

- The raw, unscoped database client is never exposed to feature code — it's a private implementation detail of the framework or a small trusted core.
- Every query-executing method lives on a `TenantScopedRepository` (or equivalent) whose constructor *requires* a tenant id and injects it into every query it builds.
- There is no method, anywhere in the public surface feature developers touch, that runs a query without going through that scoped object.
- Code review and linting reinforce this by banning direct imports of the raw client outside of a small allowlisted set of files (migrations, the scoping layer itself, tenant-lifecycle admin tools).

This is weaker than RLS in one specific way: it only protects code that goes through the application. A raw SQL console, a BI tool connected directly to the database, or a careless one-off migration script can still bypass it. But it's often *more* practical because it works on any database, is easier to reason about in code review, and doesn't require operating a newer, less-familiar database feature in production.

### The two are not mutually exclusive

The strongest posture layers both: a mandatory scoped data layer as the primary, ergonomic guardrail that developers interact with daily, *plus* RLS as a defense-in-depth backstop that holds even when someone bypasses the application layer entirely (an ad-hoc query, a compromised service account with narrower-than-expected intentions, a migration script). Think of the scoped layer as the everyday seatbelt and RLS as the airbag — you want both, and you don't want either being the only thing standing between a bug and a cross-tenant leak.

```mermaid
flowchart TD
    A["Query needs to run"] --> B{"Does a mandatory\nscoped data layer exist?"}
    B -- No --> C["Every query is one missed\nWHERE clause from a leak"]
    B -- Yes --> D{"Is RLS also enabled\non the database?"}
    D -- No --> E["Safe IF all queries go\nthrough the app layer.\nRaw SQL / BI tools / bad\nmigrations bypass it."]
    D -- Yes --> F["Safe even when the app\nlayer is bypassed.\nDefense in depth."]
```
**Takeaway: a scoped data layer alone protects the application's front door; RLS protects every door, including the ones you didn't know existed.**

### Setting tenant context safely

Whichever mechanism you choose, it depends on one prerequisite from Lesson 4: the tenant id used to scope the query must come from a trusted source — the authenticated session, a validated JWT claim, a signed API key lookup — never from a request parameter, header, or body field a client can set directly. RLS in particular is only as strong as the value you put into that session setting. If an attacker can influence `app.tenant_id` directly, RLS enforces nothing useful; it just faithfully filters by whatever the attacker claimed.

This is why the sequence matters: resolve tenant identity from trust *first*, then set database session context, then run queries. Never the reverse.

```mermaid
sequenceDiagram
    participant Client
    participant App as Application
    participant Pool as Connection Pool
    participant DB as Database (RLS enabled)

    Client->>App: Request + auth token
    App->>App: Resolve tenant_id from trusted session/claim
    App->>Pool: Borrow connection
    App->>DB: SET app.tenant_id = '<resolved tenant>'
    App->>DB: Run query (no manual WHERE tenant_id needed)
    DB-->>App: Rows filtered by RLS policy
    App->>Pool: Return connection
    Note over Pool,DB: Pool MUST clear/reset app.tenant_id<br/>before the connection is reused —<br/>otherwise the next request inherits it.
```
**Takeaway: RLS is only as safe as the tenant context you set before the query and reset after — get either step wrong and the guarantee evaporates.**

### The failure mode that catches almost everyone: connection pooling

This is the single most important operational detail in this lesson. RLS session settings are tied to a **database session** (a connection). Most production systems don't open a fresh connection per request — they borrow one from a **connection pool** and return it when done, and the pool hands that same physical connection to the *next* request, possibly for a *different tenant*.

If you `SET app.tenant_id` on a pooled connection and don't reset it before the connection goes back into the pool, the next request to borrow that connection inherits the previous tenant's context. Depending on which way the mistake goes, you get one of two bad outcomes: a tenant sees no data (context wasn't set at all, or was reset to nothing) or, far worse, a tenant sees the *previous* tenant's data because the session variable was never cleared.

Concretely, the failure sequence looks like:

1. Request A (Tenant 1) borrows connection C, sets `app.tenant_id = 'tenant-1'`, runs queries, finishes.
2. The application returns connection C to the pool *without* resetting the session variable.
3. Request B (Tenant 2) borrows connection C from the pool.
4. If Request B's code path has any bug where it fails to re-set `app.tenant_id` before a query runs — a code path that skips the setup, a transaction that starts before the setter runs, an exception swallowed silently — Tenant 2's request runs with `app.tenant_id` still set to `tenant-1`.
5. Tenant 2 now sees Tenant 1's data, or writes into Tenant 1's rows.

The fix is a reset-on-return discipline: session variables must be cleared (or explicitly re-set as the very first statement of every borrowed session, with no code path that skips it) as part of the pool's checkout/checkin lifecycle, not left to individual request handlers to remember. Many teams handle this by wrapping every tenant query in a transaction that sets the variable as `LOCAL` (transaction-scoped, auto-reset at commit/rollback) rather than session-scoped, which removes the "did the app remember to reset it" question entirely — the database resets it for you.

> **Common misconception:** "RLS is a database feature, so once I turn it on, I'm covered — I don't need to think about my connection pool." In reality, RLS session context and connection pooling are two adjacent tools that were **not** designed with each other in mind by default, and the most common real-world RLS leak isn't a broken policy — it's a stale tenant context surviving from the previous request on a reused connection. If you use RLS, testing pooled-connection reuse is not optional.

### The failure mode that catches the rest: privileged roles

The second classic gap: RLS policies typically apply to normal database roles, but many databases exempt **superuser** or other elevated roles from RLS by default — because RLS is designed to restrict application-level access, not to be an absolute wall against the database owner. If your application's database connection uses a superuser or an owner-level role (which is common when teams haven't separated migration/admin credentials from application-runtime credentials), RLS may silently do nothing at all, and every query returns every tenant's rows — with no error, no warning, just quiet total exposure that looks identical to a correctly working system until someone notices row counts are too high.

The fix: the application's day-to-day runtime credential must be a **non-privileged role** that has RLS policies applied to it, with a *separate*, more tightly controlled credential reserved for migrations, schema changes, and genuine cross-tenant admin operations (billing rollups, platform-wide analytics) — and that separate credential should itself go through explicit, logged, reviewed cross-tenant access, not be the thing every API request runs as by default.

## The workflow (copy this)

1. **Confirm the prerequisite.** Tenant identity must already be resolved from a trusted source per-request (Lesson 4) before you build any scoping layer on top of it — scoping a trustworthy value is the whole point; scoping an attacker-controlled one is theater.
2. **Pick your primary enforcement mechanism** based on what your database and team can operationally support: RLS if your database supports it well and you're prepared to test pooling/privilege edge cases; a mandatory scoped data-access layer if not, or in addition.
3. **If using RLS:**
   a. Enable RLS on every tenant-scoped table, with no exceptions — a single unprotected table is a full bypass for that table.
   b. Write policies against a session-local (`LOCAL`, transaction-scoped where possible) setting, not a global session-scoped one, to avoid pool-reuse leakage.
   c. Create (or confirm) a non-privileged application runtime role that RLS actually applies to; move migrations and admin tooling to a separate, more privileged, separately-audited credential.
   d. Set the tenant context as the first statement of every transaction that touches tenant data, immediately after resolving trusted identity.
4. **If using a scoped data layer:**
   a. Make the raw/unscoped database client private to a small trusted core (framework internals, migrations, admin tooling only).
   b. Require a tenant id to construct any object capable of running a query; bake the filter into every method on that object.
   c. Lint or code-review-gate any direct import of the raw client outside the allowlisted files.
5. **Write failure-mode tests, not just happy-path tests** (see next section) — specifically simulate connection reuse across tenants and privileged-role bypass, because these are exactly the conditions where naive implementations pass every normal test and still leak in production.
6. **Add a canary check**: a scheduled job or test suite that, using the *application's actual runtime credential* (not a superuser), attempts to read across tenants and asserts zero rows returned. Run it continuously, not just at implementation time — regressions creep in as schemas evolve.

## Produce the artifact

Write a short **Isolation Enforcement Test Plan** for your system (or a hypothetical one, if you don't have one to reference). It should be a table with these columns: `Scenario | Setup | Expected Result | Actual Enforcement Mechanism`. Include, at minimum, these rows:

- Query with the tenant filter intentionally omitted, run through the scoped layer.
- Raw SQL run directly against the database, bypassing the application, using the app's runtime credential.
- Two sequential requests for different tenants sharing the same pooled connection.
- A query run using the migration/admin credential.
- A background job (see Lesson 6) reading tenant data without a request context to derive tenant id from.

For each row, state plainly whether your current (or planned) design passes or fails, and if it fails, what layer would need to change to fix it. This artifact is the thing you'd actually bring into a security review or a due-diligence questionnaire from an enterprise prospect — "show me how you prevent cross-tenant access" is a question real B2B buyers ask, and "we filter by tenant_id in the application" is a weaker answer than "we enforce it at the database layer and here's our test suite proving it holds under connection pooling."

## Pitfalls

- **Treating RLS as a checkbox.** Enabling RLS on a table with a permissive default policy (or forgetting to enable it on a newly added table) provides zero protection while looking, at a glance, like it provides full protection. Audit which tables have RLS enabled as part of your schema-change process, not as a one-time setup step.
- **Session-scoped instead of transaction-scoped context.** Using a session-level `SET` instead of a transaction-local `SET LOCAL` (or equivalent) makes you dependent on disciplined reset-on-checkin logic in your connection pool — one missed reset path is a cross-tenant leak.
- **Running application traffic through a privileged database role.** This silently defeats RLS with no error signal. It's the single most dangerous configuration mistake in this lesson because it looks correct in every test that doesn't specifically check role privilege.
- **Assuming the scoped data layer covers everything.** It only covers code paths that go through it. Migrations, one-off scripts, BI/analytics tools connected directly to the database, and support tooling are common blind spots — inventory every place something touches the database outside the application and decide explicitly how each one is scoped.
- **Not testing pooled-connection reuse.** This is the failure mode that passes code review, passes unit tests, passes staging with a single test tenant, and only shows up in production once traffic is high enough that connection reuse across tenants actually happens within a short window. Test it deliberately and early.
- **Building the scoping layer, then leaving an escape hatch "for one urgent thing."** The unscoped/raw client getting exposed for a single urgent bug fix is exactly how "mandatory" scoping layers stop being mandatory. If you need cross-tenant access, build an explicit, logged, reviewed admin path for it — don't punch a hole in the default path.
- **Forgetting background jobs and async contexts.** A request has a natural place to resolve tenant identity (the authenticated session). A background job or queue consumer often doesn't — if tenant id isn't explicitly carried in the job payload and re-validated, the scoping layer has nothing correct to scope by. This is expanded in Lesson 6.

## Terms used

- **Row-Level Security (RLS):** A database feature that filters rows returned by any query against a table based on a policy, evaluated by the database itself rather than the application.
- **Policy:** The rule attached to an RLS-enabled table defining which rows a given session may see or modify.
- **Session variable / session setting:** A value scoped to a single database connection/session (e.g., `SET app.tenant_id = ...`) that RLS policies read to determine the current tenant.
- **Transaction-local setting (`SET LOCAL`):** A session variable that automatically resets at the end of the transaction, removing dependence on manual reset logic.
- **Connection pool:** A cache of open database connections reused across requests to avoid the cost of opening a new connection per request; the source of most RLS pooling failures when session state leaks between reuses.
- **Privileged/superuser role:** A database role with elevated permissions that many databases exempt from RLS enforcement by default.
- **Scoped data-access layer / repository:** An application-layer abstraction that requires a tenant id to construct and bakes the tenant filter into every query it issues, making unscoped queries structurally unavailable to feature code.
- **Defense in depth:** Layering multiple independent enforcement mechanisms (e.g., scoped repository + RLS) so that a failure in one layer doesn't produce a full breach.
- **Blast radius:** The scope of damage a single bug or compromised credential could cause; a core motivation for pushing enforcement beneath the application layer.

## Going deeper

- Read your database's official documentation on row-level security policies and session-local vs session-scoped settings before implementing — the exact syntax and semantics (which this lesson deliberately avoids hard-coding) vary by version and vendor, and getting the transaction-scoping behavior right is the part worth reading carefully rather than assuming.
- Look up how your specific connection pooler (whether built into your ORM, a standalone pooler, or your cloud provider's managed pooling layer) handles session-level state on checkin — some poolers reset session state automatically between borrows and some don't, and this single fact determines whether session-scoped RLS settings are safe to use at all in your stack.
- If you're evaluating whether your team should adopt RLS at all versus relying solely on a scoped data layer, weigh it against Lesson 3's isolation ladder — RLS is most valuable in the "shared tables, many tenants per database" region of the ladder; teams further up the ladder (schema- or database-per-tenant) get a coarser form of the same guarantee from physical separation instead.

## Check yourself

<details>
<summary>Questions</summary>

1. Why is "the application always filters by tenant_id" considered a convention rather than a guarantee, and what does moving enforcement "beneath the application" actually mean?
2. Describe the specific connection-pooling failure mode that can cause Tenant 2 to see Tenant 1's data even when RLS is correctly configured. What's the fix?
3. Why can enabling RLS on a table sometimes provide zero real protection even though it appears fully configured?
4. What's the difference in blast radius between a mandatory scoped data-access layer and RLS? Which gaps does each one NOT cover?
5. Why must the tenant id used to set RLS session context always come from a trusted source rather than a client-supplied value?

</summary>

<details>
<summary>Answers</summary>

1. Because it depends on every developer, every query, every time, remembering to add a WHERE clause — a single omission (new table, raw SQL, ad-hoc script, rushed PR) causes a full leak with no system-level signal. "Beneath the application" means the filter is enforced by a layer the application can't bypass even by mistake — the database itself (RLS) or a repository object that structurally can't issue an unscoped query.
2. RLS session context is tied to a physical connection. If a pooled connection isn't reset between requests, a later request can inherit the previous tenant's session-level `app.tenant_id`. Fix: use transaction-local settings (`SET LOCAL` or equivalent) that auto-reset at transaction end, and/or enforce reset-on-checkin in the pool lifecycle rather than relying on request handlers to remember.
3. If the application's runtime database credential is a privileged/superuser role, many databases exempt that role from RLS policy enforcement entirely by default — the policy exists and looks correct, but it's silently never applied, returning all tenants' rows with no error.
4. A scoped data layer only protects code paths that go through the application's own repository objects — it doesn't protect raw SQL, BI tools, or scripts connecting directly to the database. RLS protects any connection to the database regardless of how it got there, but only if it's actually enabled on every table and the connecting role isn't privileged. Neither one alone covers every gap — hence defense in depth.
5. Because RLS (or any scoping mechanism) filters by whatever tenant value it's given — it enforces correctness of application logic, not correctness of input. If an attacker can set the tenant id used for scoping, the enforcement mechanism will faithfully and precisely leak exactly the tenant the attacker asked for.

</details>
</details>

## TL;DR

- Tenant_id filtering by convention breaks as teams and codebases grow; the fix is pushing enforcement beneath the application so it can't be forgotten.
- Two mechanisms: database-enforced Row-Level Security (RLS), and a mandatory scoped data-access layer that makes unscoped queries structurally unavailable. Use both for defense in depth where possible.
- RLS depends on trusted tenant identity (Lesson 4) being set as session/transaction context before every query — never let a client-supplied value drive it.
- The #1 real-world RLS failure: connection pooling reusing a connection across tenants without resetting session context. Prefer transaction-local (`SET LOCAL`) settings and test pooled reuse explicitly.
- The #2 real-world failure: application traffic running as a privileged/superuser database role, which many databases silently exempt from RLS.
- A scoped data layer only protects code that goes through it — raw SQL, BI tools, and scripts are blind spots unless explicitly addressed.
- Separate runtime credentials (non-privileged, RLS-subject) from migration/admin credentials (privileged, separately audited).
- Test failure modes deliberately: omitted filters, direct SQL, pooled cross-tenant reuse, privileged-role access, and tenant-less background jobs — these pass naive testing and only fail in production.
- Produce a written isolation enforcement test plan as evidence for security reviews and enterprise due diligence.
