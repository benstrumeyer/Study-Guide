# Tenancy, Migration, and the Blank Page Method

> Retrofit tenancy into a running system, evolve the schema without downtime, and leave with a repeatable method for any blank page.

**Tier:** Master
**Lesson handle:** `tenancy-evolution-and-the-blank-page`

## The system you're designing

Your PM walks over with the sentence every growing product eventually hears:

> "We're selling to companies now — each customer's data has to be separate, and we can't take the product down."

Nine lessons ago you built a single-team product: a task tracker, then notes, then a project tool, then bookings, a document workspace, an activity feed, a social timeline, a checkout, a kanban board. All of it assumed one implicit "team" — your own. Now you're selling the same product to many companies at once, it already has customers and data, and the business does not get to pause while you rebuild the foundation. This is the synthesis rep: every entity, foreign key, constraint, transaction boundary, and state machine from L01–L09 is about to get a new column threaded through it, live, without anyone noticing except in the good way.

## Intuition

Think of the product today as a single apartment where everyone who signs up gets handed a key to the same front door. That worked when "everyone" was your own team. Selling to companies means turning that one apartment into a building with individually locked units — without evicting the current tenant, without a demolition permit, and without the building ever closing for renovations.

The naive move is to slap a `tenant_id` on the mailbox in the lobby (the top-level tables) and assume every message that reaches an apartment (the child rows) is safely routed, because "well, it came through the lobby." It didn't. Anyone with a master key to the hallway (a service method that forgets to join back to the tenant) can walk into any apartment on any floor. Isolation that lives only at the front door isn't isolation — it's a welcome mat.

The second naive move is the contractor who says "I'll just add a wall to every room this weekend while everyone's still living here." A single `ALTER TABLE ... ADD COLUMN tenant_id uuid NOT NULL` on a large, live table doesn't add a wall over the weekend — it locks every door in the building at once until the job finishes, which for a large table is your outage.

The rest of this lesson is: put a lock on every room including the closets (`tenant_id` on every table, enforced beneath the application), and do the construction as a sequence of small, reversible steps while people keep living there (expand → backfill → dual-write → verify → cutover → contract).

## Modeling it

### The requirement, restated precisely

- Every row that exists today belongs, implicitly, to exactly one company going forward.
- No query, cache entry, background job, or search result may ever cross a company boundary — a leak here is not a bug ticket, it's a breach and a canceled contract.
- The system is live, with real customer data in it, and cannot go down for the migration.

You already own the schema from the earlier reps: `workspaces`, `documents`, `document_shares`, `comments` (added along the way), `document_events`, `orders`, `cards`, and so on. The question is where the tenant boundary goes.

### WRONG MODEL FIRST: tenant_id on the top-level tables only

The instinct, coming from the frontend, is to tag the "big" nouns and let the rest follow by relationship — exactly the same instinct that produced `notes.folder_name` as a denormalized text column back in L02, and it fails the same way, for a worse reason.

```sql
-- WRONG: tenant_id only on the entities the UI treats as "roots"
alter table workspaces add column tenant_id uuid not null;
alter table documents  add column tenant_id uuid not null;

-- comments, document_events, attachments, search_index_rows —
-- everything reachable by joining through documents — gets NOTHING.
create table comments (
  id          uuid primary key default gen_random_uuid(),
  document_id uuid not null references documents(id),
  author_id   uuid not null references users(id),
  body        text not null,
  created_at  timestamptz not null default now()
  -- no tenant_id
);
```

The reasoning sounds fine out loud: "a comment belongs to a document, a document belongs to a tenant, so the comment is scoped transitively — just join through `documents`." It's true in theory and false in practice, because *transitively scoped* only holds if every single query author remembers to write the join. Here's the exact leak:

```ts
// service/comments.ts — written by someone who needed "recent comments across the org"
// for a notifications digest, and reached straight for the comments table.
async function getRecentComments(limit: number) {
  return db
    .select()
    .from(comments)
    .orderBy(desc(comments.createdAt))
    .limit(limit);
  // no join to documents, no tenant filter — this is EVERY tenant's comments,
  // mixed together, served to whoever's digest job called it.
}
```

Nothing here is a typo. The method is well-named, it compiles, it passes a test written against a database with one tenant's data in it (which is exactly the trap named back in `multi-tenancy` rung 2 — a single-tenant test cannot catch a missing filter, because there's nothing to leak *to*). Company A's customer-support rep now sees Company B's internal comment thread in a digest email. That's not a bug ticket. That's the call your CEO takes.

> **Common misconception:** "The foreign key chain protects me — a comment can only reach its own document's tenant." A foreign key enforces that `document_id` points at a *real* row. It enforces nothing about which tenant is allowed to *read* that row without the query author writing the join themselves, every time, forever. Referential integrity is not access control.

### WRONG MODEL FIRST (again): the big-bang migration

Say you catch the design flaw before shipping and decide every table needs `tenant_id`. The next instinct — also frontend-shaped, because a client-side schema change is just "edit the type and redeploy" — is to fix it in one motion:

```sql
-- WRONG: one statement, on a live table with millions of rows
alter table documents
  add column tenant_id uuid not null;
```

`NOT NULL` with no default means Postgres must write a value into every existing row as part of the DDL, and it takes an `ACCESS EXCLUSIVE` lock for the duration — no reads, no writes, on that table, for anyone, until it finishes. On a small table that's milliseconds. On the `documents` table of a product with real customers, that's minutes, and every request touching documents queues up behind the lock and then times out. You paged yourself. This is the second half of the PM's sentence — "we can't take the product down" — and it's not a suggestion, it's a hard constraint on *how* you're allowed to run the migration, not just what the end state looks like.

### The real design

Two decisions, made together:

**1. `tenant_id` on every table, including leaves — no exceptions, no "it's scoped transitively."**

```sql
create table comments (
  id          uuid primary key default gen_random_uuid(),
  tenant_id   uuid not null references tenants(id),
  document_id uuid not null references documents(id),
  author_id   uuid not null references users(id),
  body        text not null,
  created_at  timestamptz not null default now()
);

-- every index that filters by document also leads with tenant_id,
-- because tenant_id is in every single query this table will ever serve
create index comments_tenant_document_idx
  on comments (tenant_id, document_id, created_at desc);
```

The rule from `multi-tenancy` rung 2 applies literally here: `tenant_id` isn't metadata, it's the discriminator every read and write is filtered on, and it belongs on the row, not inferred through a join. A comment that can be read without knowing its tenant is a comment that will eventually be read by the wrong tenant.

**2. Row-level security as the backstop for the query someone forgets.**

Putting the column everywhere fixes the schema. It does not fix the human who writes `select * from comments where document_id = $1` next year and forgets the tenant filter — the exact bug from the wrong model above. So the tenant filter moves beneath the application, where it can't be skipped:

```sql
alter table comments enable row level security;

create policy tenant_isolation on comments
  using (tenant_id = current_setting('app.tenant_id')::uuid);

-- the application connects as a role that does NOT bypass RLS
-- (superuser/owner roles bypass it by default — never run the app as one)
```

*(Verify exact RLS syntax, session-variable behavior, and role-bypass semantics against current PostgreSQL docs before implementing — this is exactly the kind of detail that shifts across major versions.)*

With this policy live, the earlier leak becomes structurally impossible: `select * from comments` with no `WHERE` clause at all still returns only the rows matching the session's `app.tenant_id`, because the database enforces it, not the query author's memory. This converts "someone forgot the filter" from a live risk into a non-event — the exact move `multi-tenancy` rung 5 names as moving enforcement beneath the application.

RLS has two failure modes worth naming honestly rather than discovering in an incident: it does not apply to superuser/table-owner connections, so your migration runner and any admin tooling must connect as a different, restricted role or they'll silently see everything; and if `app.tenant_id` is set on a *pooled* connection and never reset, the next request that borrows that connection inherits the previous tenant's scope. Both are solvable (a non-bypassing app role; resetting the session variable at the start of every request, not just setting it) — but both must be tested, not assumed.

```mermaid
erDiagram
    TENANTS ||--o{ WORKSPACES : owns
    TENANTS ||--o{ DOCUMENTS : owns
    TENANTS ||--o{ COMMENTS : owns
    WORKSPACES ||--o{ DOCUMENTS : contains
    DOCUMENTS ||--o{ COMMENTS : has

    TENANTS {
        uuid id PK
        text name
        text plan
    }
    WORKSPACES {
        uuid id PK
        uuid tenant_id FK
        text name
    }
    DOCUMENTS {
        uuid id PK
        uuid tenant_id FK
        uuid workspace_id FK
        text title
    }
    COMMENTS {
        uuid id PK
        uuid tenant_id FK
        uuid document_id FK
        text body
    }
```
*Every table carries `tenant_id` directly — including the leaf table (`comments`) that the wrong model left unscoped.*

### The migration, as a runbook

You cannot ship the schema above with one `ALTER`. You get there in small, reversible steps — this is `expand → contract`, borrowed straight from `database-migrations-schema-evolution`, applied specifically to a tenant-isolation retrofit:

| Step | What you do | Rollback if it goes wrong |
|---|---|---|
| 1. Expand | `ALTER TABLE comments ADD COLUMN tenant_id uuid NULL;` — nullable, no default, near-instant metadata-only change | Drop the column; nothing has read or written it yet |
| 2. Backfill | Batched, throttled job: `UPDATE comments SET tenant_id = (SELECT tenant_id FROM documents WHERE documents.id = comments.document_id) WHERE tenant_id IS NULL LIMIT 1000;` looped with a short sleep between batches | Stop the job; partially-backfilled rows are still correct, just incomplete — no data is wrong |
| 3. Dual-write | New code path writes `tenant_id` on every new/updated row going forward, alongside the old code paths | Revert the app deploy; old rows already have step 2's value, new rows just stop getting it |
| 4. Shadow-read & verify | Run a script comparing every row's `tenant_id` against the value derived by joining through `documents`; alert on any mismatch | Fix the mismatched rows manually; nothing user-facing has changed yet |
| 5. Cut over | Flip a flag so reads start trusting `comments.tenant_id` directly instead of the derived join | Flip the flag back; the derived join still works because nothing was removed |
| 6. Constrain | `ALTER TABLE comments ALTER COLUMN tenant_id SET NOT NULL;` — safe now because a `NOT VALID` check was already added and validated in a separate, non-locking step before this | Extremely rare to need; if you do, drop the constraint, which is instant |
| 7. Contract | Enable RLS, remove any code path that still derives tenant scope by joining instead of reading the column | Disable the RLS policy; re-add the derived-join fallback |

The step that most people get wrong is 6: adding `NOT NULL` directly on a populated table re-scans and locks it, exactly like the wrong model's big-bang `ALTER`. The fix, which Postgres has supported for years, is to add the constraint as `NOT VALID` first (instant — no scan), validate it in a separate statement that takes only a lighter lock and doesn't block writes, and only then treat the column as truly non-nullable in application code:

```sql
alter table comments
  add constraint comments_tenant_id_not_null
  check (tenant_id is not null) not valid;

alter table comments
  validate constraint comments_tenant_id_not_null; -- scans, but doesn't block writes
```

*(Verify current Postgres locking behavior for `VALIDATE CONSTRAINT` and `SET NOT NULL` against your version's docs — this detail has genuinely improved across major releases and is worth confirming before you rely on it.)*

## The flow, end to end

The primary action worth tracing here isn't a CRUD operation — it's "a request arrives, and the system must decide whose data it's allowed to touch, correctly, every single time." Here it is for `GET /documents/:id/comments`, in the world where tenancy is fully retrofitted.

```mermaid
sequenceDiagram
    participant UI as CommentPanel (React)
    participant MW as Auth Middleware
    participant H as Handler
    participant Svc as Comments Service
    participant DB as Postgres (RLS enabled)

    UI->>MW: GET /documents/42/comments (session cookie)
    MW->>MW: verify session, resolve userId + tenantId from trusted session store
    Note over MW: tenantId NEVER comes from a header, a query param,<br/>or the URL — only from the authenticated session
    MW->>DB: SET app.tenant_id = $resolvedTenantId (per-request, not pooled)
    MW->>H: next() with req.tenantId, req.userId attached
    H->>Svc: getComments(documentId=42, tenantId, userId)
    Svc->>DB: SELECT * FROM comments WHERE document_id = $1
    Note over DB: RLS policy silently AND-s in tenant_id = current_setting('app.tenant_id')<br/>even though the query above never mentions tenant_id
    DB-->>Svc: rows (only this tenant's comments, guaranteed by the DB, not the query text)
    Svc-->>H: DTO[] (id, author, body, createdAt)
    H-->>UI: 200 { comments: [...] }
    UI->>UI: render comment list, no tenant plumbing visible to the component
```
*Tenant context is resolved once, from trusted session state, and enforced by the database — not re-derived or re-trusted at each hop.*

Two things to say out loud about this diagram, because they're the whole lesson compressed into one flow:

- **Where tenant identity comes from matters more than where it's checked.** If `tenantId` were read from a request header or a query string instead of the session, an attacker could set `X-Tenant-Id: <someone-else's-uuid>` and the middleware would happily scope the query to a tenant the caller doesn't belong to — the exact client-controlled-authority attack `authorization` rung 7 calls privilege escalation via a trusted-looking field. The session is the only place tenant identity is allowed to originate.
- **The service-layer query doesn't mention `tenant_id` at all, and that's the point.** RLS makes the *absence* of a tenant filter safe. That's a deliberate inversion of L02's ownership predicate, which required every query to explicitly filter — here the filter is invisible in the application code because it's guaranteed one layer down. Both are valid; this lesson is where you learn *when* to graduate from "the query author writes the filter" to "the database writes it for them."

## What's actually important here

**Expensive to reverse — spend your rigor here:**
- **The tenancy shape itself** (shared tables with a discriminator, vs. schema-per-tenant, vs. database-per-tenant). Changing this later means moving live data between physically different storage models under the constraint you're already under: don't leak, don't go down.
- **Where tenant identity is resolved and asserted** (session-derived, set once per request, enforced by RLS). Retrofitting trust boundaries after client-controlled tenant IDs have been in production is a security incident waiting to be found, not a refactor.
- **Migration ordering** (expand before backfill before dual-write before cutover before contract). Skip a step under time pressure and you get either a lock-induced outage or a window where two code paths disagree about which tenant a row belongs to — which is itself a leak.
- **The identity of the tenant as an entity** — whether `tenant_id` references a real `tenants` table with its own lifecycle (from `multi-tenancy` rung 10) or is just a loose UUID scattered across columns. This decision is load-bearing for every later feature: billing, per-tenant limits, provisioning, offboarding.

**Cheap to change — stop worrying about these:**
- Literally everything above the model: the framework, the ORM, the folder layout, whether you use Fastify or Express, whether the backfill job is a cron script or a queue worker. None of it determines whether Company A can read Company B's data.
- The exact batch size or sleep interval in the backfill job — tune it against production load, it's not a design decision.
- Whether RLS or a mandatory scoped repository is the enforcement mechanism at the application layer, as long as *one* of them exists and is tested to prove an unscoped query can't leak. (RLS is usually the stronger default because it survives a new engineer who's never heard of your tenancy model — see `multi-tenancy` rung 5.)

## The workflow (copy this)

1. **List every table.** For each, decide: does a row belong to exactly one tenant? (Almost always yes — even "global" lookup tables usually turn out to be tenant-scoped once you look closely.)
2. **Add `tenant_id` to every one of them**, including leaves reached only by joins today. No table gets a pass because "it's scoped transitively."
3. **Decide the isolation tier per tenant class**, not globally — most tenants share tables (pooled), a whale or a regulated customer might need a dedicated schema or database. Don't default to the strongest tier for everyone; that's the cost side of the tradeoff, and most tenants don't need it.
4. **Resolve tenant identity from trusted session state, once, per request** — never from a header, query param, or request body field. Write the exploit request and confirm it fails.
5. **Push enforcement beneath the application** — RLS policy per table, application connects as a non-bypassing role, session variable set fresh per request (never inherited from a pooled connection).
6. **Migrate as expand → backfill → dual-write → shadow-read → cutover → constrain → contract**, with a rollback written beside every step before you run it, not after something breaks.
7. **Test the leak directly, not indirectly.** Write an automated test that, as tenant A, attempts to read a row that belongs to tenant B and asserts it comes back empty or 404 — not a test that merely checks your own tenant's data looks right.

## Produce the artifact

Design the tenancy retrofit for a different system from this guide: the **collaborative kanban board** from L09. It has boards, columns, cards, a `version` column for optimistic concurrency, and a `board_seq` sequence for realtime replay — all built assuming a single shared workspace.

Produce:
1. The **wrong model** you'd be tempted to ship — where would you put `tenant_id` that *looks* sufficient but leaves a leaf table (cards? the realtime event log?) unscoped — and the exact query or service method that leaks across tenants because of it.
2. The **real DDL** for `boards`, `cards`, and the realtime event/sequence table, with `tenant_id` on every one, and the composite index each needs.
3. Where the `board_seq` monotonic sequence lives now that boards are tenant-scoped — is it one global sequence, or one per tenant? Justify it against the reconnect-and-replay flow from L09.
4. One sentence on whether presence (ephemeral, Redis-held) needs a `tenant_id` too, and why the answer differs from the durable tables.

## Pitfalls

- **Trusting a client-supplied `tenantId` "just for this one internal admin tool."** The admin tool is the first thing a red-team exercise (or a real attacker) tries, precisely because it's the one place someone reasoned "surely this is fine, it's internal."
- **Running migrations or admin scripts as a superuser/owner role**, which bypasses RLS by default — your backfill script silently touching every tenant's rows isn't a bug in the policy, it's a role you chose wrong.
- **Setting the RLS session variable once at connection-pool creation instead of per request.** A pooled connection is reused across requests from *different* tenants; a stale `app.tenant_id` on a borrowed connection is a leak born from the exact mechanism meant to prevent one.
- **Doing the big-bang `ALTER ... NOT NULL`** because the table "isn't that big yet." It will be, and the day you actually need this migration is the day the table is too big to lock casually.
- **Forgetting the leaf tables** — comments, attachments, audit events, cached read models from L07 and L08. If any subsystem from `multi-tenancy` rung 6 (cache keys, job payloads, search index, object storage) isn't tenant-scoped, the retrofit is incomplete regardless of how clean the SQL schema looks.
- **Declaring victory at "the schema has `tenant_id` everywhere"** without writing the adversarial test that proves cross-tenant reads actually fail. A column that exists but isn't enforced is decoration.

## Terms used

tenant, tenant isolation, tenant_id, discriminator column, row-level security (RLS), policy, session variable, non-bypassing role, connection pooling, expand-contract, backfill, dual-write, shadow read, cutover, `NOT VALID` constraint, `VALIDATE CONSTRAINT`, `ACCESS EXCLUSIVE` lock, ownership predicate, authorization seam, IDOR, isolation tier (pooled/bridged/siloed), aggregate boundary, expensive-to-reverse decision, cheap-to-change decision.

## Going deeper

- [multi-tenancy → L02 tenant_id and Shared Tables](../../multi-tenancy/lessons/L02-tenant-id-shared-tables.md) and [L05 Row-Level Security](../../multi-tenancy/lessons/L05-row-level-security.md) — the full depth on the discriminator model and RLS enforcement this lesson leaned on; go here for the pooled/bridged/siloed isolation ladder and the noisy-neighbor and per-tenant-encryption rungs above it.
- [database-migrations-schema-evolution → concepts](../../database-migrations-schema-evolution/concepts.md) — the general-purpose version of the seven-step runbook above, plus the online-DDL tooling and CI rehearsal discipline for migrations bigger than one column.
- [authorization → L08 Multi-Tenant Isolation](../../authorization/lessons/L08-multi-tenant-isolation.md) — same boundary, from the security-architecture side: how tenant scope composes with resource-level (IDOR) checks and where it sits in a broader authorization model.
- [system-design → _index](../../system-design/_index.md) — for when a whale tenant or a compliance requirement pushes you toward dedicated infrastructure, and the broader distributed-systems tradeoffs that decision drags in.
- [data-modeling → _index](../../data-modeling/_index.md) — the general theory of workload-driven modeling and consistency boundaries this whole guide has been a ten-rep application of; read this to generalize past the ten systems you've now designed.

## Check yourself

<details>
<summary>1. Why does "the comment is scoped transitively through its document" fail as an isolation strategy?</summary>

Because it depends on every query author remembering to join through `documents` to recover the tenant, forever, with no mechanism forcing it. One forgotten join — like a cross-tenant digest job — returns rows from every tenant, and a single-tenant test environment won't catch it because there's nothing to leak *to*.
</details>

<details>
<summary>2. Why does `ALTER TABLE ... ADD COLUMN tenant_id uuid NOT NULL` on a large live table cause an outage, and what's the safe alternative?</summary>

Postgres must write a value into every existing row as part of the DDL and holds an `ACCESS EXCLUSIVE` lock for the whole operation, blocking all reads and writes on that table. The safe path is expand (add nullable, no default — instant), backfill in batches, then add the `NOT NULL` guarantee via a `NOT VALID` check constraint followed by a separate, less-blocking `VALIDATE CONSTRAINT` step.
</details>

<details>
<summary>3. Why must tenant identity be resolved from the authenticated session rather than a request header or query parameter?</summary>

Any value the client sends is attacker-controlled. A `tenantId` header or query param lets a caller simply claim a different tenant and have every downstream query scoped to it — turning the isolation model into a lookup by customer ID that the attacker gets to specify. The session is the only signal the server itself established and can trust.
</details>

<details>
<summary>4. What are the two documented failure modes of row-level security, and how does each get handled?</summary>

(1) Superuser/table-owner roles bypass RLS by default, so migration runners and admin tooling must connect as a separate, non-bypassing role or they'll see and touch every tenant's rows. (2) On a pooled connection, the session variable RLS reads can leak from a previous request's tenant if it isn't reset per request — the fix is setting it fresh at the start of every request rather than assuming it's clean.
</details>

<details>
<summary>5. Give one example each of a decision in this lesson that's expensive to reverse and one that's cheap to change.</summary>

Expensive: the tenancy shape (shared table with `tenant_id` vs. schema-per-tenant vs. database-per-tenant) and where tenant identity is resolved and trusted — both require moving live data or re-auditing every trust boundary to change later. Cheap: the framework, ORM, or backfill job's batch size and scheduling mechanism — none of it affects whether one tenant can read another's data.
</details>

## TL;DR

Retrofitting tenancy means putting `tenant_id` on every table — including the leaves reached only by joins — and then pushing enforcement beneath the application with row-level security, so a forgotten filter fails safely instead of leaking. You get there live, without downtime, via expand → backfill → dual-write → shadow-read → cutover → constrain → contract, never a single locking `ALTER`. Tenant identity itself is derived once, from the authenticated session, and never trusted from anything the client sent. This closes the guide: across ten systems, the spine was always the same blank-page method — enumerate the reads and writes a feature actually needs, name the entities those reveal, find where one aggregate's boundary ends and another's begins, pick identity deliberately, make illegal states unrepresentable in the schema, and only then — last, because it's the cheapest decision in the whole stack — choose the framework.

---

Previous: [L09 — Many Writers, One Truth](./L09-realtime-and-shared-mutable-state.md)
