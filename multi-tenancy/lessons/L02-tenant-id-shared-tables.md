# tenant_id and Shared Tables
> The cheapest isolation model: one set of tables, every row tagged with `tenant_id`, every query filtered by it — and one missed filter is a full breach.

**Tier:** 2/10 - tenant_id and Shared Tables | **Lesson handle:** `tenant-id-shared-tables`

## Intuition

Picture a single filing cabinet shared by every customer of your product. There's one drawer for "invoices," one for "users," one for "projects." Nothing physically separates Acme Corp's invoices from Globex Inc's invoices — they sit in the same drawer, same folder type, interleaved. The only thing that tells them apart is a sticky note clipped to each folder that says which company it belongs to.

That sticky note is `tenant_id`. It's a column you add to (almost) every table, and it's the entire isolation mechanism. There is no wall, no lock, no separate cabinet. If someone opens the drawer and doesn't check the sticky note before handing you a folder, they might hand you someone else's invoice. The system doesn't stop them — the *convention* of checking the note is what stops them, and conventions are exactly the kind of thing humans forget under deadline pressure.

This is the shared-table model, sometimes called the "pool" model. It's the cheapest rung on the isolation ladder (previous lesson) — one database, one schema, one set of tables, N tenants living inside it. You provision a new tenant by inserting a row, not by creating infrastructure. It's also, not coincidentally, the rung with the worst blast radius when something goes wrong. This lesson is about *why* it's cheap, *how* the discipline works when it works, and exactly the shape of the mistake that turns "cheap" into "front-page breach."

## What's actually happening

Every table that holds tenant-owned data gets a `tenant_id` column, and every single access to that table — read or write — must include a `WHERE tenant_id = :current_tenant` clause (or the ORM equivalent). That's the whole model. No new database, no new schema, no new connection. One `users` table holds every customer's users; one `invoices` table holds every customer's invoices. A row is distinguished from every other tenant's equivalent row purely by the value in one column.

Why teams reach for this first:

- **Cost.** One database instance serves every tenant. You're not paying per-tenant infrastructure overhead — no per-tenant connection pool, no per-tenant backup job, no per-tenant migration run.
- **Density.** You can put thousands of small tenants on a single database without hitting per-tenant resource ceilings, because they're not consuming separate schemas or separate connections — just rows.
- **Simplicity of tooling.** Your migrations run once, against one schema. Your ORM models are the same for every tenant. Your query patterns, your indexes, your query planner's statistics — all shared and simple to reason about, at least until you get to scale-driven noisy-neighbor problems (a later lesson).
- **Simplicity of provisioning.** Onboarding a new tenant is an `INSERT INTO tenants (...)`, not a schema-creation script or a new database spin-up. This matters enormously for self-serve signup flows where a human isn't in the loop to run infrastructure commands.

Why it's cheap in engineering terms too: there is no cross-database query complexity, no schema-per-tenant migration fan-out, no connection routing layer. A single connection pool talks to a single schema. This is the rung most B2B SaaS products start on, and plenty of successful ones stay on it for years, because the tradeoffs are genuinely fine — *if* the tenant filter is airtight everywhere.

That "if" is the entire lesson. The isolation here is **logical, not physical.** Nothing in the storage layer prevents a query from returning rows across tenant boundaries. Nothing in the database schema *enforces* that a query touching `invoices` must be scoped to one tenant. The database will happily execute `SELECT * FROM invoices` with zero filtering and hand back every customer's financial data in one result set, because as far as the database is concerned, `tenant_id` is just another column, no different from `amount` or `created_at`.

This means the isolation boundary lives entirely in application code discipline: every handler, every service method, every background job, every ad hoc admin script, every ORM query, every raw SQL escape hatch, every report generator — all of them must remember to filter by tenant. Miss it once, in one code path, and that code path leaks data across every tenant in the system simultaneously. Not "leaks a little" — leaks *all of it*, because the unfiltered query doesn't know to stop at a boundary that doesn't structurally exist.

```mermaid
flowchart TD
    A[Request arrives with tenant context] --> B{Does this query<br/>include tenant_id filter?}
    B -->|Yes| C[Query touches only<br/>this tenant's rows]
    B -->|No — forgotten,<br/>new code path, admin script,<br/>raw SQL, JOIN missed it| D[Query touches EVERY<br/>tenant's rows in that table]
    C --> E[Isolation holds]
    D --> F[Full cross-tenant breach:<br/>every customer's data<br/>in one response]
```
**One missing WHERE clause doesn't leak one row — it leaks the whole table, across every tenant at once.**

This is why the shared-table model is simultaneously the cheapest rung and the one with the least forgiving failure mode. The blast radius of a single mistake is not "one tenant's data" — it's *all* tenants' data in that table, because the unfiltered query has no way to know where one tenant's rows end and another's begin. Compare this to schema-per-tenant or database-per-tenant (later lessons), where a bug in your query code physically *cannot* reach another tenant's storage because it's not connected to it. In the shared-table model, that physical backstop doesn't exist. The backstop is human diligence, code review, and — as you'll see in a later lesson on row-level security — pushing the filter down to a layer that can't be bypassed. But at the rung this lesson covers, the filter lives in application code, and application code is exactly where humans make mistakes under deadline pressure, during refactors, and when writing "just this one" admin script.

> **Common misconception:** "We JOIN through a table that already has tenant_id, so we're covered." A `tenant_id` on the *parent* table does not protect the *child* table if the child table also has its own `tenant_id` and the join doesn't filter on it explicitly. If `orders.tenant_id = 'acme'` but your query does `SELECT * FROM order_items JOIN orders ON order_items.order_id = orders.id WHERE orders.tenant_id = 'acme'`, that's fine *as long as `order_items` doesn't also have direct access paths* — but the moment someone writes `SELECT * FROM order_items WHERE order_id = 42` without joining back to `orders` at all (common in a "quick lookup by ID" helper), tenant scoping is silently gone. Every table with tenant-owned data needs its own explicit filter at the point of query, not an inherited assumption from a join two hops away.

## The workflow (copy this)

This is the discipline that makes shared-table multi-tenancy safe enough to run in production. Treat it as a checklist you apply to every table and every query path, not a one-time setup step.

1. **Add `tenant_id` to every table that holds tenant-owned data.** Not just the "obvious" ones like `users` and `invoices` — also join tables, audit logs, soft-deleted rows, denormalized caches, and anything derived from tenant data. If a row can be traced back to belonging to one customer, it needs the column.

2. **Make `tenant_id` NOT NULL with no default.** A nullable `tenant_id` is a landmine — a row with `tenant_id = NULL` is a row nobody's filter will catch, and it's also a row that might satisfy a buggy `WHERE tenant_id = tenant_id` self-join or an `IS NULL` bypass somewhere. Force every insert to explicitly declare which tenant it belongs to.

3. **Index `tenant_id`, usually as the leading column of a composite index.** Since every query filters on it, `(tenant_id, <other lookup columns>)` composite indexes keep the filtered queries fast and keep the shared table from becoming a scan-everything bottleneck as row counts grow across all tenants combined.

4. **Centralize tenant scoping in one place, not at every call site.** Rather than trusting every engineer to remember `WHERE tenant_id = ?` in every hand-written query, wrap data access behind a repository, scoped ORM session, or query builder that injects the tenant filter automatically and makes it structurally hard to bypass. (This is the seed of the "unforgettable scoping" idea explored fully in a later lesson — at this rung, the goal is simply *consistency of habit*, not yet a hard guarantee.)

5. **Write a test that tries to leak.** For every table, have at least one test that creates rows for two different tenants, queries as tenant A, and asserts that not a single row belonging to tenant B appears in the result — including in counts, aggregates, and error messages that might echo back data.

6. **Audit every raw SQL / admin script / one-off report path.** These are where the discipline breaks down first, because they're written under time pressure, outside the normal request path, often by someone who doesn't have the tenant-scoping habit baked in from routine feature work. Any script that touches a shared table needs the same filter discipline as production request handlers.

7. **Log and monitor for anomalies**, such as a query returning row counts far larger than one tenant should plausibly have, as a cheap tripwire for a missed filter making it to production.

## Produce the artifact

Design the `tenant_id` scoping contract for a small piece of your own system (real or a plausible example — an `invoices` and `line_items` pair works well). Produce a short document with:

1. **Table list.** Every table that needs `tenant_id`, including any join/child tables you almost forgot.
2. **Schema constraint.** The literal DDL for the column: type, `NOT NULL`, and the composite index you'd add (e.g. `tenant_id UUID NOT NULL, INDEX idx_tenant_lookup (tenant_id, created_at)`).
3. **Access pattern.** Pseudocode or real code for one query path (e.g. "list invoices"), written both the *wrong* way (unscoped) and the *right* way (scoped through your centralized access layer), so the difference is visible side by side.
4. **The leak test.** A short description (or actual test code) of the two-tenant test from step 5 above, applied to your example tables.
5. **One named danger zone.** Identify the one code path in your real system most likely to be the "admin script" or "quick report" that skips scoping — name it specifically, don't hand-wave.

This artifact is small on purpose. The goal isn't a comprehensive audit of a whole codebase — it's proving you can reason precisely about where the tenant boundary lives and where it's most likely to break.

## Pitfalls

- **Trusting a client-supplied `tenant_id`.** If the tenant ID comes from a request body, query param, or hidden form field instead of being derived from an authenticated session/token, an attacker can simply supply someone else's tenant ID and read their data. (Full treatment is a later lesson — flagging it here because it's the single most common shared-table vulnerability class.)
- **Forgetting `tenant_id` on join/child/audit tables.** As covered above — the parent table being scoped doesn't protect children with independent access paths.
- **Nullable `tenant_id` or a default value.** Either one creates rows that silently escape filtering, or worse, rows that match every tenant's filter under certain buggy query conditions.
- **Caches and derived data forgetting the tag.** A Redis key, a search index document, or a computed report that drops `tenant_id` along the way re-introduces the leak even if the primary database queries are perfectly scoped. (Covered fully in the "Tenant-Scoped Everything" lesson — but the root cause traces back to this rung's discipline not being carried through.)
- **Admin/support tooling with elevated access.** A support engineer's internal dashboard that queries "by user ID" or "by email" across all tenants, without regard to tenant boundary, because "it's just internal" — until it's screen-shared, logged, or misused.
- **Aggregate queries that don't filter.** `COUNT(*)`, `SUM(amount)`, and similar aggregates run unscoped still leak information — maybe not full rows, but cross-tenant totals, which can itself be a confidentiality problem (e.g. revealing a competitor's revenue).
- **Assuming ORM "safety" without checking.** Some ORMs offer scoped sessions or global query filters, but only if you remember to configure and use them consistently; an ORM doesn't make scoping automatic just by having `tenant_id` as a column.
- **Migrations and seed scripts run against the wrong tenant, or no tenant at all.** One-off scripts run directly against production for a "quick fix" are exactly the unscoped-query risk from a different angle.

## Terms used

- **Tenant** — one customer (company, organization, or account) whose data must stay separate from every other customer's, in a system that serves many customers from shared infrastructure.
- **`tenant_id`** — a column added to tenant-owned tables holding the identifier of the tenant that row belongs to; the sole isolation mechanism in the shared-table model.
- **Shared-table / pool model** — the isolation rung where all tenants share one database and one set of tables, distinguished only by `tenant_id` values in rows.
- **Blast radius** — the scope of data or systems exposed when an isolation mechanism fails; in the shared-table model, a single unscoped query's blast radius is every tenant's rows in that table.
- **Logical isolation** — separation enforced by application logic/convention (like a `WHERE` clause) rather than by physical separation of storage (separate schema or database).
- **Composite index** — a database index over multiple columns together (e.g. `tenant_id` plus a lookup column), used here to keep tenant-filtered queries fast.
- **Scoped data access layer** — a repository, query builder, or ORM wrapper that centralizes and enforces the tenant filter, rather than relying on every call site to add it manually.

## Going deeper

- Search for "row-level multi-tenancy" and "tenant_id best practices" from major cloud database vendors (AWS, Google Cloud, Microsoft) — most publish reference architecture guides on the shared-table pattern with concrete schema examples.
- Look up your own database engine's documentation on composite index ordering (leading column selectivity) to understand why `tenant_id` first in a composite index is usually, but not always, the right call depending on your query patterns.
- If your ORM of choice (e.g. Rails/ActiveRecord, Django, Prisma, Sequelize, Hibernate) offers a "default scope," "global query filter," or "tenant scoping" plugin, read its documentation closely — these tools reduce but do not eliminate the discipline described in this lesson, since raw queries and admin paths can still bypass them.
- The next lesson in this ladder, "The Isolation Ladder," lays out where shared tables sit relative to schema-per-tenant and database-per-tenant, and what triggers a move up the ladder — worth reading once this rung's discipline feels solid.

## Check yourself

1. Why does a single forgotten `WHERE tenant_id = ?` clause in the shared-table model leak *all* tenants' data, rather than just the wrong tenant's data?
2. A table `order_items` doesn't have its own `tenant_id` column, but joins to `orders`, which does. Under what circumstance does this arrangement fail to protect `order_items` from a cross-tenant leak?
3. Why is a nullable `tenant_id` column more dangerous than simply "a column that's sometimes empty"?
4. Name two places outside your main application request handlers where tenant-scoping discipline commonly breaks down.
5. Why does an unscoped `COUNT(*)` or `SUM()` still count as a leak, even though it doesn't return individual rows?

<details>
<summary>Answers</summary>

1. Because the database has no structural concept of a tenant boundary in the shared-table model — `tenant_id` is just an ordinary column. An unfiltered query doesn't "fail to find the boundary and stop," it simply returns every row in the table, which spans every tenant that has ever written to it.
2. It fails whenever a code path queries or updates `order_items` directly (e.g., by `order_id` or `item_id`) without joining back through `orders` to check `tenant_id`. Any such "quick lookup by ID" helper bypasses the parent table's scoping entirely, because `order_items` has its own independent access path that was never protected.
3. A nullable column allows rows to exist that don't belong to any tenant's filter at all — they're invisible to every `WHERE tenant_id = 'X'` query, meaning they can silently accumulate as orphaned, unfiltered data, and depending on query logic (e.g., certain outer joins or `IS NULL` conditions elsewhere in a query), they can also become unexpectedly *visible* in ways ordinary "sometimes empty" columns wouldn't cause.
4. Any two of: admin/support dashboards with elevated or all-tenant access; one-off migration or seed scripts run directly against production; raw SQL report generators; caches, search indexes, or other derived data stores that don't carry `tenant_id` through; background jobs that operate on IDs pulled from a queue without re-verifying tenant context.
5. Because aggregate results still expose cross-tenant information — a total row count, a summed revenue figure, or an average can reveal facts about other tenants (e.g., a competitor's transaction volume or revenue) even without exposing individual rows, which is itself a confidentiality violation in a B2B context.

</details>

## TL;DR

- Shared-table multi-tenancy adds one `tenant_id` column to every tenant-owned table; isolation is enforced entirely by filtering every read/write on it.
- It's the cheapest rung on the isolation ladder: one database, one schema, cheap provisioning, high density — but purely *logical*, not physical, isolation.
- One forgotten `WHERE tenant_id = ?` doesn't leak one row — it leaks every tenant's rows in that table, because the database has no built-in concept of the boundary.
- `tenant_id` must be `NOT NULL`, indexed (usually as the leading column of a composite index), and present on every table with tenant-owned data — including joins, audit logs, and derived data.
- Centralize scoping in one data-access layer rather than trusting every call site to remember the filter by hand.
- The highest-risk code paths are the ones outside normal request handling: admin scripts, one-off reports, migrations, and internal tooling.
- Even aggregates (`COUNT`, `SUM`) leak cross-tenant information if left unscoped.
- Never trust a client-supplied tenant ID — this is covered fully in a later lesson, but the shared-table model is where it does the most damage.
- Write a leak test for every table: two tenants, query as one, assert zero rows from the other.
- This rung's fragility — no physical backstop against a missed filter — is exactly what motivates row-level security and higher isolation rungs covered later in this guide.
