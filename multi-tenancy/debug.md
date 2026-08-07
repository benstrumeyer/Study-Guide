# Multi-Tenancy: Debugging at Staff Level

> When a tenant sees data that isn't theirs, you are not debugging a bug — you are containing a breach on a clock.

Debugging multi-tenancy is unlike debugging anything else, because the worst failure here has already done its damage by the time you see the ticket. A cross-tenant leak isn't a crash you can reproduce at leisure; it's confidentiality that has already been violated, a contract already breached, and possibly data already sitting in the wrong customer's export. That reframes the whole discipline: your first job is not root cause, it's *stopping the bleeding and preserving what happened*, and only then finding out why. This playbook is about doing both under pressure without making the second leak while chasing the first.

Ground yourself in [the concepts route](./concepts.md) first — the failure taxonomy below maps directly onto its rungs.

---

## How this layer fails

The characteristic failures of multi-tenancy are specific, and naming them precisely is half the battle because each has a different fingerprint and a different fix.

**The forgotten filter.** A query — a report, a join, an admin tool, an `OR` that widened a predicate — omits or breaks its `WHERE tenant_id`. It returns rows across tenants and it is *invisible in testing* because a developer's own test tenant looks correct ([L02](./lessons/L02-tenant-id-shared-tables.md)). This is the archetype: one line, catastrophic, silent.

**The unscoped subsystem.** The database is airtight but a cache key is `user:42` instead of `tenant:7:user:42`, so tenant 7's cached value is served to tenant 9. Or a background job fetches "all pending invoices" with no tenant filter, or a global search index returns everyone's documents, or an object-storage URL without a tenant prefix is guessable. Isolation is only as strong as the least-scoped subsystem ([L06](./lessons/L06-tenant-scoped-everything.md)), and the leak is always in the subsystem nobody audited.

**Lost tenant context.** The tenant was resolved correctly at the edge but *dropped* somewhere downstream — an async continuation, a job that no longer knows whose request spawned it, a connection that forgot ([L04](./lessons/L04-tenant-context-from-trust.md)). The code then either operates on no tenant (empty results, confusing but safe) or, worse, on a stale or defaulted tenant (wrong data, a leak).

**The pooled-connection carryover.** RLS or a session-scoped tenant variable is set on a connection, the connection returns to the pool without being reset, and the next request borrowing it inherits the *previous* request's tenant scope ([L05](./lessons/L05-row-level-security.md)). This is the cruelest failure in the domain: the very mechanism meant to prevent leaks becomes the leak, and it's load-dependent, so it only fires under concurrency.

**Trusted client input.** A `tenantId` from a request body, query string, or header was used as the authority for which tenant's data to serve, so changing one field reads another tenant ([L04](./lessons/L04-tenant-context-from-trust.md)). This isn't a leak by accident — it's an access-control hole, and it overlaps with [authorization](../authorization/_index.md) failures.

**Noisy-neighbor degradation.** Not a data leak at all — one tenant's load starves the shared pool and everyone else slows or errors ([L07](./lessons/L07-noisy-neighbor-control.md)). It presents as "the app is slow" and gets misdiagnosed as a global performance regression when it's one tenant eating the connections.

**Migration cross-contamination.** During a move between isolation levels, a tenant's data lands partly in the wrong home, or two tenants' data blends in a dual-write window ([L09](./lessons/L09-migrating-isolation-levels.md)) — a leak introduced by the very operation meant to strengthen isolation.

---

## The triage sequence — the first fifteen minutes

Order matters here more than usual, because the wrong first move either destroys evidence or widens the breach.

**First: classify — leak or degradation?** These branch into completely different responses. "Customer saw someone else's data" is a confidentiality incident; "customer says it's slow" is a noisy-neighbor problem. Read the report literally. If it's a leak, you are on the breach path and speed-to-containment dominates. If it's degradation, pull per-tenant metrics. Everything downstream forks on this call, so make it deliberately and don't let a vaguely-worded ticket blur the two.

**Second (leak path): identify the blast radius before touching anything.** *Which* tenants, *whose* data reached *whom*, and *how much*. Pull the tenant-tagged logs ([tools](./tools.md)) for the reported request and read what tenant context it actually ran under versus the data it returned. You need this before you fix, because the fix might erase the evidence you'll need for breach disclosure, and because "one report from one query" and "a batch export leaked to fifty tenants" are different incidents with different obligations.

**Third: preserve evidence, then contain.** Snapshot the relevant logs, the offending request/response, and the query if you can capture it — *then* mitigate. The order is deliberate: a staff engineer does not restart the service or roll back and destroy the only record of what leaked. Containment can mean disabling the offending endpoint, feature-flagging off the report, or draining the poisoned connection pool — chosen to stop further leakage without wiping the trail.

**Fourth: reproduce in isolation, not in prod.** Once contained, recreate the leak with a two-tenant leak test ([tools](./tools.md)) on the exact path. Reproducing it as a failing test both confirms your hypothesis and becomes the regression gate. If you can't reproduce it deterministically, suspect a concurrency-dependent cause — the pooled-connection carryover — and read the next section.

The discipline: classify, scope, preserve, *then* fix. The instinct under pressure is to jump to the code and patch the filter — but if you do that before scoping and preserving, you've lost the ability to tell the customer (and possibly a regulator) what actually happened.

---

## Localizing the fault

The search space in a leak is "every path that touches tenant data" — which is the whole app. You need to halve it fast.

**Cut by subsystem first.** The single most useful bisection: is the leaked data coming from the database, or from a cache/search/blob/job? Bypass the cache and re-run — if the leak vanishes, it's a cache-key namespacing bug ([L06](./lessons/L06-tenant-scoped-everything.md)), and you've eliminated the entire database from suspicion in one move. Query the primary store directly as the affected tenant — if *it* leaks, the fault is below the app; if it doesn't, the fault is in a subsystem or in context propagation above it.

**Cut by connection role.** If the DB leaks, ask what role and connection ran the query. RLS is bypassed by owner/superuser roles and by the migration connection ([L05](./lessons/L05-row-level-security.md)). A report or admin tool running on the wrong connection is a common half of the search space — check whether the leaking path uses the non-bypassing serving role or something privileged.

**Cut by determinism.** Does it leak every time, or only sometimes? Deterministic points at a static bug — a forgotten filter, an unprefixed key, a hardcoded tenant. Intermittent and load-dependent points hard at the pooled-connection carryover or a lost-context race, which live in a completely different part of the code (pool lifecycle, async boundaries) than a missing `WHERE` clause. This one question routes you to the right half of the codebase.

**Cut by "who set the tenant."** Trace backward from the leaking query to where its tenant value came from. If it came from ambient context resolved at the edge, suspect propagation/carryover. If it came from anything client-supplied, you've found it — that's the trusted-input failure and the fix is to stop honoring client tenant IDs entirely ([L04](./lessons/L04-tenant-context-from-trust.md)).

---

## The hard bugs

**The pooled-connection carryover (the load-dependent heisenbug).** A session tenant variable set on a pooled connection isn't reset; the next borrower inherits it. It reproduces only under concurrency, so it passes every single-threaded test and every manual repro, then leaks in production under load. A staff engineer corners it by stopping the hunt in the query code and going to the *connection lifecycle*: is the tenant variable set per-request, and is it cleared or reset when the connection returns to the pool? The reproduction is a concurrent test — two tenants hammering the same small pool — not a sequential one. The tell is that the leaked tenant is always some *other recently-active* tenant, not a random one; the data follows the pool's checkout pattern.

**The forgotten filter in the path nobody runs.** The report generated once a month, the CSV export, the admin dashboard, the new endpoint. It's a static bug but it hides because normal traffic never exercises it and single-tenant testing can't see it. You corner it not by staring at code but by auditing the production query log for queries lacking a tenant predicate ([tools](./tools.md)) — let the data find the unfiltered query instead of hoping to spot it by eye. Then you make RLS the backstop so the *next* forgotten filter can't leak at all.

**The lost-context background job.** A job runs with the wrong tenant or none because context didn't propagate across the queue boundary, or because the worker trusted a stale tenant on its payload ([L04](./lessons/L04-tenant-context-from-trust.md)). It's a heisenbug because it depends on job timing and payload contents. Corner it by asserting the invariant: a worker must re-establish tenant context from a trusted lookup before doing anything, and running with no tenant must throw, not default. If the job can silently run unscoped, you'll never catch it by watching — you have to make the absence loud.

**The cache-key collision.** `user:42:profile` instead of `tenant:7:user:42:profile` serves across tenants ([L06](./lessons/L06-tenant-scoped-everything.md)). It's intermittent because it only fires when two tenants happen to share the un-namespaced key *and* the cache is warm for the wrong one — so it looks random and clears on cache flush (which is a false fix, see below). Corner it by bypassing the cache to confirm the DB is clean, then auditing every cache key for a tenant prefix. A flush makes it disappear temporarily, which is exactly why people misdiagnose it.

**Migration blend during dual-write.** Mid-migration, a tenant's rows land partly in two homes or two tenants' data mixes in the cutover window ([L09](./lessons/L09-migrating-isolation-levels.md)). It's the rarest and scariest because it corrupts data at rest, not just a response. A staff engineer corners it with the verify step *before* cutover — row-for-row consistency checks that assert no foreign tenant's data came along — and refuses to cut over reads until verification is clean and rollback is still available.

---

## False trails

**"A cache flush fixed it."** It didn't. Flushing an un-namespaced cache clears the collided key, so the leak vanishes — until the cache warms with the wrong tenant again. The flush is a symptom-suppressor that looks like a cure and sends people away from the real bug (the missing tenant prefix). Treat "flushing fixed it" as *evidence it's a cache-namespacing bug*, not as a resolution.

**"It only happens for one customer, so it's their data that's malformed."** In a leak, the *victim* customer is often just whoever was unlucky in the pool checkout or the cache warm order. Chasing the specific customer's data as if it's special wastes time; the bug is structural and the customer is incidental. The leaked-*from* tenant is the clue, not the leaked-*to* one.

**"The slowness is a global performance regression."** Noisy-neighbor degradation ([L07](./lessons/L07-noisy-neighbor-control.md)) presents identically to a code regression — slow responses, timeouts, errors — but the cause is one tenant eating the shared pool, and profiling the code finds nothing because the code is fine. The per-tenant metrics breakdown is what distinguishes them; without it, teams optimize queries for hours while one tenant's export saturates the connections.

**"The tests pass, so isolation holds."** The defining trap of the whole domain. Single-tenant tests, and even multi-tenant tests that don't cover the leaking path, prove only the paths they exercise. A green suite is not evidence of isolation on the report you never wrote a test for. Never let "tests pass" close a leak investigation.

**"It reproduced once, so I'll fix and move on."** If a leak is intermittent, a single reproduction doesn't tell you whether you've found *the* cause or *a* cause. Load-dependent leaks especially can have more than one trigger. Confirm with a deterministic failing test before you believe the fix.

---

## When to stop debugging

The staff judgment here is sharper than in most domains because the cost of continuing to root-cause while a leak is live is *more leaked data*. You stop root-causing and stabilize when any of these is true:

- **The leak is still active.** If data is presently crossing the boundary, you mitigate first — disable the endpoint, flag off the feature, drain the pool, or if it's a subsystem, take that subsystem out of the path. Root cause can wait; ongoing confidentiality loss cannot. This is the clearest mitigate-first call in the whole study-guide corpus.
- **A migration is contaminating data at rest.** Halt the migration and roll back to the last verified-clean state ([L09](./lessons/L09-migrating-isolation-levels.md)) rather than debugging live — every minute of a blending dual-write is more corrupted rows.
- **You can't scope the blast radius.** If you don't yet know whose data reached whom, contain broadly (disable the suspect path) and scope from preserved evidence, rather than leaving it running while you investigate.

**How you preserve evidence while stabilizing.** This is the part that separates staff from senior. Before you roll back or restart — which may wipe logs, reset the pool, or clear the state that shows what happened — you *snapshot*: capture the offending request and response, the tenant-tagged logs for the affected window, the query if you have it, and the state of the pool or cache if relevant. You note the timeline. Then you mitigate. The reason is not tidiness: a cross-tenant leak carries breach-disclosure obligations, and you will have to tell the customer — and possibly a regulator — *exactly* what data crossed and to whom. A rollback that destroys that record turns a contained incident into an unanswerable one. Stabilize the system, but never at the cost of the story of what happened.

The whole ethic: this is the one domain where "stop the bleeding" outranks "understand the wound," and where the record of the wound is itself something you're obligated to protect.

---

## See also

- [Tools](./tools.md) — the instruments this playbook wields under fire.
- [Concepts](./concepts.md) — the ten-rung route these failures map onto.
- [Authorization](../authorization/_index.md) — the sibling discipline; trusted-input tenant leaks are access-control holes.
- [Rate Limiting and Quotas](../rate-limiting-and-quotas/_index.md) — the mechanics behind noisy-neighbor containment.
- [Data Privacy and PII Lifecycle](../data-privacy-pii-lifecycle/_index.md) — breach-disclosure and deletion obligations a leak triggers.
- [Database Migrations and Schema Evolution](../database-migrations-schema-evolution/_index.md) — the migration safety this domain inherits when moving between isolation levels.
