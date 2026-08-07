# Multi-Tenancy: Tools

> The staff engineer's instrument panel for proving — not hoping — that the tenant wall holds.

The hardest thing about multi-tenancy is that the failure is invisible from inside. Every demo passes, every login shows the right data, and the leak lives on the one code path nobody exercised. So the tools that matter here are not the ones that make the app work — they're the ones that make the *absence* of a leak observable. You are instrumenting a property that is defined by nothing bad happening, which means you have to manufacture the signal yourself. This page is about the instruments that turn "we think isolation holds" into something you can point a query at.

Read this alongside [the concepts route](./concepts.md); the tools below map onto the rungs, especially [Row-Level Security](./lessons/L05-row-level-security.md), [Tenant-Scoped Everything](./lessons/L06-tenant-scoped-everything.md), and [the tenant lifecycle](./lessons/L10-tenant-lifecycle-and-architecture.md).

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Database RLS / policy engine** | "If a developer forgets the `WHERE tenant_id`, does the row still leak?" | Whenever the primary store holds pooled tenant data — the last-line enforcement |
| **Scoped data-access layer / ORM global filter** | "Is the tenant predicate injected by construction, or by discipline?" | Every app that touches the DB directly instead of (or above) RLS |
| **Automated cross-tenant leak tests in CI** | "Can tenant A's session ever read tenant B's row, today, on this branch?" | Gate on every deploy; the single highest-leverage instrument here |
| **Structured logs with a tenant field on every line** | "During an incident, whose data was this request touching?" | Configure before you need it — the incident is not the time to add it |
| **Per-tenant metrics / cardinality-aware dashboards** | "Which tenant is the noisy neighbor, and is anyone being starved?" | Any pooled tier where one tenant can contend for shared resources |
| **Tenant context propagation (middleware + async context)** | "Does every layer — DB, cache, jobs, logs — know whose request this is?" | The spine everything else hangs off; build it at rung 4, reuse forever |
| **Connection-pool inspection / reset hooks** | "Did a pooled connection carry the last request's tenant scope into this one?" | Any RLS-over-pooler setup — the classic silent leak |
| **Query log / slow-query audit** | "Which real queries in production have no tenant predicate?" | Periodic audits and post-incident forensics |
| **Cache-key linter / namespace convention** | "Is every cache key prefixed with the tenant?" | Any shared cache — one unprefixed key is a cross-tenant serve |

---

## Core tools, deeply

### Database Row-Level Security (RLS)

**What it is.** A policy the database applies to *every* query against a table automatically, comparing each row's tenant column to a tenant value the application sets on the session at the start of the request. Written correctly, `SELECT * FROM orders` with no filter returns only the current tenant's rows because the engine refuses to hand back the others. It moves enforcement beneath the application, exactly as [L05](./lessons/L05-row-level-security.md) describes.

**How a staff engineer actually uses it.** Not as "turn it on and relax." The tutorial framing is that RLS makes leaks impossible; the staff framing is that RLS *relocates* the failure modes to a smaller, testable set — and your job is to enumerate and test that set. You wire the tenant session variable into the same request-scoped context that already carries tenant identity (rung 4), so there is exactly one place tenant gets established per request and RLS reads from it. You connect the application as a role that does **not** bypass policies, and you keep the migration/owner connection — which does bypass — walled off from request-serving traffic. You treat RLS as a backstop under a scoped data layer, not a substitute for one: defense in depth, because the two fail differently.

**One power move.** Add a deliberately unscoped query to your test suite — a raw `SELECT` with no tenant filter — and assert it returns only the current tenant's rows. That test passes *only* because RLS is doing its job. If someone disables the policy, drops the app to a bypassing role, or the session variable stops being set, that test goes red before a customer finds out. You've converted an invisible property into a failing build.

**Its blind spot.** RLS guards the tables it has policies on, on the connection that has the session variable set — and nothing else. It cannot tell you about the cache, the search index, the background job, the object-storage URL, or the report that runs on the migration connection. It also cannot catch a leak in a table you forgot to attach a policy to. RLS makes the database safe; it says nothing about the other six subsystems in [L06](./lessons/L06-tenant-scoped-everything.md).

*(Verify RLS policy syntax, session-variable mechanics, and which roles bypass policies against your database's current documentation before relying on any of it.)*

### The scoped data-access layer (repository / ORM global filter)

**What it is.** The application-layer twin of RLS: a mandatory data-access path that injects the tenant predicate into every query so it cannot be written incorrectly. No feature code assembles a raw query; it goes through a repository or an ORM configured with a global tenant filter, and the tenant comes from ambient context, never a parameter a caller can fudge.

**How a staff engineer actually uses it.** You make the safe path the *only* path. The tell of a mature setup is that there is no ergonomic way to run an unscoped query by accident — the raw escape hatch exists but is loud, named something like "unscoped," greppable, and reviewed on sight. You spend your design energy on the seams: the analytics job that legitimately needs cross-tenant reads, the admin tool, the migration. Each of those is an explicit, audited exception rather than a filter someone happened to leave off.

**One power move.** Grep your codebase for the raw/unscoped escape hatch and make every hit a code-review checkpoint or a lint rule. The population of "queries that can cross tenants" should be small, named, and knowable — not "any query anyone writes." You've turned an open-ended risk into a closed set you can actually review.

**Its blind spot.** It is only as strong as the discipline of routing through it. A developer who reaches past the repository to the raw driver bypasses the whole thing silently — which is precisely why you want RLS underneath as a second wall that doesn't depend on anyone's discipline.

### Automated cross-tenant leak tests

**What it is.** Tests that seed at least two tenants, act as tenant A, and assert that A can never observe B's data — across the DB and, ideally, across cache, search, and jobs too. This is the instrument [L10](./lessons/L10-tenant-lifecycle-and-architecture.md) calls the deliverable of mastery: isolation *demonstrated*, wired into CI, gating deploys.

**How a staff engineer actually uses it.** You treat "two tenants, cross-read denied" as a fixture that every isolation-sensitive test inherits, not a one-off. New feature that touches tenant data? It comes with a leak assertion or it doesn't merge. You seed the second tenant with *recognizable* data (a canary value) so a leak is obvious in the failure output, not a silent row-count mismatch. And you run these against a realistic path — through the same middleware, pool, and RLS role production uses — because a leak test that bypasses the pool won't catch the pool's leak.

**One power move.** Run a continuous production canary: a synthetic tenant whose automated probe periodically asserts it can see its own data and *only* its own. A scoping regression that ships past CI still trips the canary in minutes, which is the difference between you finding the leak and the customer finding it.

**Its blind spot.** A leak test only covers the paths you wrote it for. The report you didn't think to test, the new subsystem, the admin endpoint added last week — all invisible to a fixed suite. The test proves the paths it exercises are clean; it cannot prove the ones it doesn't exist for. Pair it with query-log audits to find the paths you forgot.

### Tenant-tagged structured logging

**What it is.** Every log line — request, query, job, error — carries the tenant identifier as a structured field, set once from the same context that scopes everything else. It's the difference between "an error happened" and "an error happened while serving tenant 7."

**How a staff engineer actually uses it.** As the primary forensic instrument during a suspected leak. When someone says "customer X saw data that wasn't theirs," the first question is *whose request was it and what tenant context was it running under* — and if that field isn't on the line, you're reconstructing it from timestamps and prayer. You also use tenant tags to detect the tell-tale of a lost-context bug: a job or request logging a tenant value that doesn't match the data it touched.

**One power move.** Assert in tests that the log-enrichment middleware actually stamps the tenant field, and that background workers re-establish it before doing work. A logging pipeline that silently drops the tenant on async boundaries is worse than none, because it lies to you exactly when you're depending on it during an incident.

**Its blind spot.** Logs tell you what a request *said* it was doing; they can't prove the query underneath honored the same tenant. A request logged as tenant 7 that ran a query with a broken filter still logs "tenant 7." Logs localize; they don't verify isolation. And a tenant field on the log line is itself sensitive data flow — mind residency ([L08](./lessons/L08-per-tenant-encryption-residency.md)) when logs cross regions.

### Per-tenant metrics and noisy-neighbor dashboards

**What it is.** Resource consumption — requests, query time, queue depth, connection use, rate-budget burn — broken down *by tenant*, so you can see which tenant is consuming the shared pool and whether anyone is being starved. The observability half of [L07](./lessons/L07-noisy-neighbor-control.md).

**How a staff engineer actually uses it.** To answer "is this slowdown everyone, or one tenant eating the pool?" in seconds instead of an hour. You watch the tail, not the average — the average hides the one tenant running a giant export that's saturating connections while everyone else waits. You use per-tenant metrics to set and tune quotas empirically rather than guessing, and to spot the whale forming before it becomes an outage.

**One power move.** Alert on per-tenant *share of a contended resource* crossing a threshold, not just absolute load — "one tenant is now consuming 60% of the connection pool" is a noisy-neighbor early warning that absolute CPU graphs miss entirely.

**Its blind spot.** Tenant as a metrics dimension can be a cardinality bomb — thousands of tenants times many series can overwhelm a metrics backend, and the usual fix (sampling or top-N) is exactly what hides the small tenant being starved by a big one. You have to decide deliberately what you keep per-tenant versus aggregate, and that decision is itself a place isolation-relevant signal gets lost.

### Tenant context propagation

**What it is.** The request-scoped machinery that resolves tenant identity once from a trusted signal (rung 4) and carries it through every downstream layer — data access, cache, jobs, logs — including across async boundaries and into background workers. Not a single tool so much as the spine the others read from.

**How a staff engineer actually uses it.** You obsess over the seams where context gets *lost*: an async continuation, a job pulled off a queue, a connection borrowed from a pool. The rule you enforce is that a worker never trusts the tenant on its payload as authority — it re-establishes tenant context from that value the same way an edge request would, because a job payload is no more trustworthy than a request body ([L04](./lessons/L04-tenant-context-from-trust.md)). You make "no code path runs without a tenant" a structural invariant, ideally one that throws loudly rather than defaulting to null or last-seen.

**One power move.** Make missing tenant context a hard failure, not a silent default. Code that tries to run a scoped operation with no tenant established should throw, not quietly return everything or nothing. A loud crash in staging beats a silent cross-tenant read in production.

**Its blind spot.** It guarantees the tenant is *present*; it can't guarantee it's *correct*. If the wrong tenant gets established at the edge — a session-fixation bug, a subdomain-parsing error — every downstream layer faithfully propagates the wrong answer. Propagation is only as trustworthy as the resolution step it starts from.

---

## Choosing under pressure

**"A customer reports seeing another company's data."** Logs first — pull the tenant-tagged lines for the reported request and confirm whose context it ran under. Then the leak-test suite: reproduce with a targeted cross-tenant assertion on that exact path. Do not start reading code; start reading evidence. The [debugging playbook](./debug.md) sequences this in full.

**"The app is slow and support is lighting up."** Per-tenant metrics first, not a code profiler. The overwhelmingly common cause in a pooled system is one tenant contending for a shared resource ([L07](./lessons/L07-noisy-neighbor-control.md)). Look at per-tenant share of connections/queue/CPU before you assume a global regression — the fix for one is throttling a tenant, the fix for the other is a rollback, and you can't tell which without the breakdown.

**"We're about to add a new subsystem that holds tenant data."** Scoped-access-layer design first, then a leak test for it before it ships. Every new place data rests is a new leak surface ([L06](./lessons/L06-tenant-scoped-everything.md)); the tool is the checklist question "how does the tenant get carried and enforced here?" answered before launch, not after the incident.

**"We're onboarding a regulated tenant with residency demands."** This is a control-plane and architecture decision, not a runtime tool ([L08](./lessons/L08-per-tenant-encryption-residency.md)). Reach for your provisioning/routing layer and your isolation-model decision, and expect this tenant may need a dedicated tier regardless of size.

---

## Setup that pays rent

The staff move in this domain is that the incident is not the time to add logging — and it is *especially* true here, because a multi-tenancy incident is a live data breach on a clock. Configure these before you need them:

- **Tenant on every log line, before you have an incident.** The moment you need to answer "whose data did this request touch," it's too late to add the field. Wire tenant enrichment into logging middleware and verify it survives async boundaries and background jobs.
- **The two-tenant leak fixture, before the first feature.** Standing infrastructure that seeds two tenants and denies cross-reads, inherited by every isolation-sensitive test. Retrofitting it after launch means auditing everything at once; building it early means every feature is born tested.
- **A non-bypassing DB role for request traffic, from day one.** If the app connects as an owner/superuser "for now," RLS is theater. Separate the migration connection from the serving connection before you have data to leak.
- **Per-tenant metrics dimension, chosen deliberately.** Decide up front what you keep per-tenant versus aggregate, so that when a noisy neighbor appears you can *see* it and you haven't accidentally sampled away the victim.
- **A production canary tenant.** A synthetic tenant that continuously asserts it sees its own data and only its own. It's the smoke detector for scoping regressions that slip past CI — cheap to run, and the only instrument that catches the path your tests didn't cover.
- **A greppable, loud escape hatch for unscoped queries.** Name the cross-tenant path so it's auditable. The population of code that *can* cross tenants should be a small known set, established by convention long before you need to review it under incident pressure.

The through-line: isolation is a property defined by absence, so you have to build the instruments that make its absence loud. Do it in calm times, because during a cross-tenant incident every minute is a customer contract eroding.

See also: [the debugging playbook](./debug.md) for how these instruments get used under fire, and [the concepts route](./concepts.md) for the rungs they enforce.
