# Tenant Lifecycle and Multi-Tenancy Architecture
> A tenant isn't just a `tenant_id` column — it's an entity with a birth, a life, and a death, and your system needs to prove it handled all three.

**Tier:** 10/10 - Tenant Lifecycle and Multi-Tenancy Architecture | **Lesson handle:** `tenant-lifecycle-and-architecture`

## Intuition

Every lesson so far has answered a version of "how do I keep tenant A's data away from tenant B's request, right now, mid-flight." That's the moment-to-moment discipline. This lesson is about the two things that discipline alone doesn't cover:

1. **Time.** Tenants aren't static. They get created (often by a self-service signup flow, sometimes by a sales rep clicking a button), they change tier, they request an export, they churn, and eventually someone has to prove their data is gone. Each of those transitions is a place where isolation can quietly fail even though every individual query was scoped correctly.
2. **Proof.** By the time you're running a real B2B SaaS product, "we're pretty sure it's isolated" isn't good enough. Enterprise customers ask for it in security questionnaires. Auditors ask for it in SOC 2 reviews. Regulators ask for it after a breach. You need an architecture where isolation is a property you can *demonstrate*, not just a habit you follow.

Think of the difference between a restaurant that "usually" separates raw and cooked food, versus one with a documented HACCP process, a physical prep-station layout that makes cross-contamination structurally hard, and a log of who cleaned what when. Both might currently be safe. Only one can prove it to a health inspector, and only one has a system that keeps being safe when the head chef quits.

## What's actually happening

### Tenancy as a lifecycle, not a flag

Most teams model a tenant as a row in an `organizations` table with a `status` column that's `active` or `deleted`. That's not a lifecycle — it's a boolean pretending to be one. A real lifecycle has distinct states, each with different guarantees about what data exists, who can touch it, and what's still running in the background.

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Active: resources created, health check passed
    Active --> Suspended: billing failure / abuse / policy violation
    Suspended --> Active: resolved
    Active --> OffboardingRequested: churn / contract end
    Suspended --> OffboardingRequested: churn / contract end
    OffboardingRequested --> ExportInProgress: customer requested export
    ExportInProgress --> PendingDeletion: export delivered or waived
    OffboardingRequested --> PendingDeletion: no export requested
    PendingDeletion --> Deleting: retention window elapsed
    Deleting --> Deleted: verified hard-delete complete
    Deleted --> [*]
```

**A tenant that's merely flagged "deleted" is not the same as a tenant that has passed through a verified delete pipeline — the state machine is what makes that distinction enforceable.**

Every state transition should be an explicit, auditable event — not something inferred from "well, `status` changed to `deleted` at some point." Provisioning that fails halfway shouldn't leave an `active` tenant with half its resources. Offboarding that skips the export step because someone clicked too fast shouldn't be possible. This is the same reason well-designed order systems don't let you jump from `placed` straight to `refunded` without passing through `shipped` — the states encode the rules.

### Provisioning: the mirror image of deletion

Provisioning is where a new tenant gets everything it needs to operate: a row in the tenant registry, a `tenant_id` (or schema, or database — see Lesson 3), default configuration, initial admin user, maybe a dedicated encryption key (Lesson 8), maybe pinned to a specific region (Lesson 8 again). The core discipline: **provisioning must be idempotent and atomic from the caller's point of view.** If step 4 of 7 fails, you need to either roll everything back or resume cleanly — not leave a half-built tenant that looks active to the rest of the system but is missing, say, its rate-limit bucket or its search index namespace. A tenant that exists in the primary database but not yet in the cache-scoping or search-scoping subsystems (Lesson 6) is a tenant with an isolation gap, just one that opens at creation time instead of at query time.

The practical pattern is a provisioning saga: an ordered list of steps, each with a compensating action, run by a worker that can pick up where it left off after a crash. Nothing exotic — the same pattern you'd use for any multi-system write that must not partially apply.

### Offboarding: where good intentions go to die

Offboarding is provisioning in reverse, and it's the step teams skimp on because it doesn't ship revenue. But offboarding is where two of the highest-stakes obligations in multi-tenancy live: **giving the customer their data back, and proving you don't have it anymore.**

A minimal, honest offboarding flow:

1. **Freeze** — stop new writes for the tenant (or make it read-only), so export and delete operate against a stable snapshot.
2. **Export** — produce a complete, tenant-scoped extract of their data in a usable format, across every subsystem that holds their data (not just the primary database — object storage, search indices, analytics warehouses, backups).
3. **Confirm** — the customer (or your own retention policy) acknowledges the export is complete or is waived.
4. **Retention hold** — many contracts and regulations require holding data for some period after offboarding before deletion is allowed. This isn't optional laziness, it's often a legal requirement (litigation holds, financial record retention).
5. **Hard delete** — actually remove the data, including from backups on their normal expiry cycle, and including derived data (search indices, cache entries, analytics rollups, log lines that embed customer content).
6. **Verify and certify** — produce evidence the deletion happened, that can be handed to the customer or an auditor.

> **Common misconception:** "We set `deleted_at` on the tenant row, so their data is deleted." Soft-delete is a UI convenience, not a compliance control. If the rows are still physically present — in the primary table, in a backup, in a search index, in a log aggregator — the data still exists and a bug, a bad join, or a subpoena can still surface it. "Deleted" has to mean *gone*, and "gone" has to be checkable.

### Verifiable hard-delete

The word "verifiable" is doing real work here. It's not enough to run a delete job and trust it worked — you need a way to confirm, after the fact, that a given tenant's data is actually gone from every place it could be. Three ingredients make delete verifiable:

- **An inventory of every place tenant data can live.** This sounds obvious but is usually incomplete on the first attempt: primary DB, read replicas, backups/snapshots, search indices, object storage, caches, message queue dead-letter topics, analytics/data-warehouse copies, third-party integrations you've synced data to, application logs and error-tracking tools that captured payloads. Lesson 6 built the muscle of tenant-scoping all of these; deletion needs the mirror-image checklist.
- **A deletion job per system, not one big "delete everything" script.** Each subsystem has its own deletion mechanics (SQL `DELETE`, object-storage bucket-prefix purge, search-index delete-by-query, crypto-shredding the tenant's encryption key so ciphertext elsewhere becomes unrecoverable — Lesson 8's escape hatch for backups you can't selectively edit).
- **A post-delete audit query** that scans (or samples) each system for any remaining reference to the tenant ID, and produces a report. This is the artifact you hand to a customer or auditor: "here is proof we looked, and found nothing."

```mermaid
flowchart TD
    A[Offboarding triggered] --> B[Freeze tenant writes]
    B --> C[Export tenant data]
    C --> D{Retention hold expired?}
    D -- No --> D
    D -- Yes --> E[Run per-subsystem delete jobs]
    E --> F[Primary DB rows deleted]
    E --> G[Object storage purged]
    E --> H[Search index entries removed]
    E --> I[Encryption key crypto-shredded]
    F --> J[Run post-delete audit scan]
    G --> J
    H --> J
    I --> J
    J --> K{Any references found?}
    K -- Yes --> E
    K -- No --> L[Emit deletion certificate]
```

**Deletion isn't one action, it's a fan-out across every subsystem plus a scan that proves the fan-out actually worked.**

Crypto-shredding deserves a callout because it solves a problem hard-delete otherwise can't: backups. You typically can't selectively edit a nightly snapshot without restoring, editing, and re-snapshotting everything (expensive, risky, and it breaks your recovery guarantees for other tenants). If a tenant has a unique encryption key (Lesson 8), destroying that key makes their ciphertext in every old backup permanently unreadable, without touching the backup itself. This is why per-tenant encryption keys are as much a deletion tool as a compliance-residency tool.

### The control-plane / data-plane split

Everything above — the state machine, the provisioning saga, the offboarding pipeline, the delete verifier — is *management* logic. It's a different kind of code, with a different failure mode, than the request-serving logic that answers "give me tenant X's dashboard." Mature multi-tenant architectures deliberately separate these into a **control plane** and a **data plane**.

- **Data plane**: the actual application serving tenant traffic. Optimized for low latency, high throughput, horizontal scale. This is where Lessons 4-7 live — tenant context resolution, RLS, tenant-scoped subsystems, noisy-neighbor limits.
- **Control plane**: the system that manages tenants as entities — the registry of who exists, what tier they're on, what isolation level they're at (Lesson 3), what region they're pinned to (Lesson 8), and it orchestrates provisioning, migration (Lesson 9), and offboarding. Optimized for correctness and auditability, not raw throughput — it runs comparatively rarely, but every run has to be right.

```mermaid
graph TD
    subgraph "Control Plane"
        REG[Tenant Registry]
        PROV[Provisioning Orchestrator]
        OFF[Offboarding Orchestrator]
        MIG[Migration Orchestrator]
    end
    subgraph "Data Plane"
        APP[App Servers]
        DB[(Tenant Data Stores)]
        CACHE[(Caches)]
        SEARCH[(Search Indices)]
    end
    REG -- "tenant metadata: tier, region, isolation level" --> APP
    PROV -- "creates" --> DB
    PROV -- "creates" --> CACHE
    PROV -- "creates" --> SEARCH
    OFF -- "deletes / verifies" --> DB
    OFF -- "deletes / verifies" --> CACHE
    OFF -- "deletes / verifies" --> SEARCH
    MIG -- "moves data between isolation levels" --> DB
    APP -- "reads current tenant state" --> REG
```

**The control plane decides what a tenant is and what state it's in; the data plane just asks the control plane and obeys — request-serving code never improvises tenant management.**

Why split them at all, instead of letting the app servers handle provisioning and deletion inline? A few concrete reasons:

- **Different blast radius for bugs.** A bug in request-serving code affects requests as they come in. A bug in the control plane can affect *every tenant's data at rest* — get the delete orchestrator wrong and you might delete the wrong tenant's rows, or the right tenant's rows in the wrong system. That code deserves more review, more tests, and ideally a human-approval gate for irreversible operations (see below), which is a heavier process than you want on every API request.
- **Different scaling and availability needs.** The data plane needs to survive traffic spikes and stay fast. The control plane needs to be correct and durable, but it can be slower — provisioning taking 30 seconds is fine; a stale cache serving tenant B's data to tenant A is not.
- **A single source of truth for tenant state.** If every service independently tracks "is this tenant active, what tier, what region," they will drift. The control plane's registry is the one place that's authoritative, and every other system treats it as a read-only dependency (with appropriate caching/propagation — see Lesson 4 for how that context flows into requests).
- **Auditability.** Security questionnaires and SOC 2 audits ask "walk me through what happens when a customer offboards." That's a much easier conversation when the answer is "here's the control-plane state machine and its audit log" than "well, various services have some deletion logic scattered through them."

This split doesn't mean two separate codebases or two teams necessarily — for a small company it might be one repo with a clearly separated `control-plane/` module and a documented boundary. What matters is the *conceptual* separation: management operations on tenants-as-entities are a distinct concern from serving tenants' requests, and they should not be interleaved in the same code paths, deployed on the same release cadence, or granted the same blast radius by default.

### Provable architecture: making isolation an artifact, not a claim

"Provable" means a third party — an auditor, a new engineer, a paranoid customer's security team — can verify the isolation property without trusting your word for it. A few concrete mechanisms that make an architecture provable rather than merely asserted:

- **A tenant registry that's the single source of truth**, so "which isolation level is tenant X at, which region, which encryption key" is one query away, not scattered across config files and tribal knowledge.
- **An audit log of every control-plane action** — every provision, every tier change, every offboarding step, every delete — who triggered it, when, and its result. This is what turns "we deleted their data" into "here is the timestamped record of deletion, plus the post-delete scan that confirms it."
- **Automated tests that assert isolation, not just functionality** — the kind described in Lesson 5's RLS testing, extended to lifecycle: a test that provisions a tenant, offboards it, and then asserts *zero* rows/objects/index entries reference that tenant ID anywhere in the stack.
- **A human-approval gate on irreversible control-plane operations.** Hard-delete and crypto-shredding cannot be undone. The orchestrator should require an explicit confirmation step (a second person, a delay window, a documented approval) before executing them — the same principle as requiring two keys to launch a missile, scaled down to "requiring two keys to make a tenant's data unrecoverable forever."

## The workflow (copy this)

1. **Model tenant status as an explicit state machine**, not a status enum you set ad hoc. Define the states (provisioning, active, suspended, offboarding, pending-deletion, deleted) and the only valid transitions between them. Reject invalid transitions in code, not just in documentation.
2. **Write the provisioning saga as an ordered list of idempotent, compensable steps** across every subsystem a tenant touches (DB/schema, cache namespace, search namespace, object storage prefix, encryption key, rate-limit bucket, region assignment). Make the tenant only flip to `active` after every step confirms success.
3. **Build the inventory of every place tenant data can live** — this is the single most valuable artifact for this lesson. Walk every subsystem from Lesson 6 plus backups, logs, analytics, and third-party syncs. Keep it current as you add systems.
4. **Write the offboarding pipeline against that inventory**: freeze, export, retention hold, per-subsystem delete, post-delete audit scan, deletion certificate. Each delete job should be independently runnable and re-runnable (idempotent) in case of partial failure.
5. **Separate control-plane code from data-plane code**, even if it's one repo. Control-plane operations (provision, migrate, offboard, delete) get their own module, their own tests, their own audit log, and a human-approval gate on irreversible steps.
6. **Instrument the control plane with an audit log** — append-only, who/what/when/result — and expose it (internally, and to customers on request) as the evidence that lifecycle operations happened correctly.
7. **Test the whole lifecycle end-to-end**: provision a synthetic tenant, exercise it, offboard it, and assert the post-delete scan comes back clean. Run this as a recurring automated check, not a one-time manual QA pass.

## Produce the artifact

Write a **tenant lifecycle runbook** for your system (real or a representative example). It should contain:

1. **The state diagram** — every tenant state and every valid transition (you can adapt the one above).
2. **The data inventory table** — every subsystem that can hold tenant data, and for each: how it's tenant-scoped today, and what its deletion mechanism is.

| Subsystem | Tenant-scoping mechanism | Deletion mechanism |
|---|---|---|
| Primary database | `tenant_id` column + RLS | `DELETE WHERE tenant_id = ?` |
| Object storage | Bucket prefix per tenant | Prefix purge |
| Search index | Tenant-scoped index/filter | Delete-by-query |
| Backups | Whole-snapshot, not selectively editable | Crypto-shred tenant's encryption key |
| Cache | Key-prefixed by tenant | TTL expiry + explicit prefix flush |
| Logs / error tracker | Tenant ID field on log lines | Redaction job or retention expiry |

3. **The control-plane / data-plane diagram** for your system, showing which components are which and how tenant state flows between them.
4. **The offboarding sequence**, as a numbered list or sequence diagram, naming who/what triggers each step and what confirms it succeeded.

If you're building this for real, this document doubles as your answer to the security-questionnaire question every enterprise buyer eventually asks: "what happens to our data when we leave?"

## Pitfalls

- **Treating `deleted_at IS NOT NULL` as the finish line.** Soft-delete hides data from the UI; it does not remove it from backups, indices, caches, or logs. Call it what it is — a suspension state, not a deletion state.
- **Forgetting backups exist.** Teams design careful per-request tenant isolation and then never ask "where does this data land six hours from now when the nightly snapshot runs, and how do we ever get it back out of there for one tenant?" Answer that question before you need to, with crypto-shredding or a documented backup-retention policy.
- **No compensating actions in provisioning.** A provisioning step that fails halfway through and leaves an inconsistent tenant is a future incident. Every step needs a rollback or a resumable retry.
- **Delete logic scattered across services instead of centralized in the control plane.** If ten different services each decide independently how to react to "tenant offboarded," you will eventually find one that didn't get the memo — usually the one holding the most sensitive data.
- **No audit trail for irreversible operations.** If you can't answer "who deleted this tenant and when, and can you show me the proof it actually completed," you don't have a provable architecture, you have a hopeful one.
- **Skipping the retention hold.** Deleting immediately on offboarding request feels responsive, but many contracts and regulations require a hold period, and immediate deletion can also destroy data needed for legitimate disputes (billing, legal).
- **Treating the control-plane/data-plane split as purely organizational.** The value comes from the *code and process* separation — different review bar, different deploy cadence, approval gates on the control plane — not just from naming a folder `control-plane/`.
- **Never actually testing full-lifecycle deletion.** Isolation testing usually stops at "does tenant A's request ever see tenant B's data." Add the mirror test: "after tenant B is deleted, does *any* system still have tenant B's data."

## Terms used

- **Tenant lifecycle** — the ordered set of states a tenant passes through from creation to verified deletion, and the rules governing transitions between them.
- **Provisioning saga** — a multi-step, cross-system setup process for a new tenant, designed to be resumable or rollback-able if it fails partway.
- **Offboarding** — the process of winding down a tenant's presence in the system after churn or contract end, including export and eventual deletion.
- **Crypto-shredding** — destroying the encryption key used for a tenant's data so that any remaining ciphertext (e.g., in backups that can't be selectively edited) becomes permanently unreadable, without needing to physically delete the ciphertext.
- **Verifiable hard-delete** — a deletion process paired with an audit/scan step that produces evidence the data is actually gone from every subsystem, not just marked deleted in one table.
- **Control plane** — the part of the system responsible for managing tenants as entities: registry, provisioning, migration, offboarding, deletion, and their audit trail.
- **Data plane** — the part of the system that serves live tenant traffic against tenant data, optimized for latency and throughput rather than management correctness.
- **Retention hold** — a mandatory waiting period after an offboarding request, before hard deletion is permitted, often driven by contractual or legal requirements.
- **Deletion certificate** — a produced artifact (report/log) confirming that a tenant's data was deleted and that a post-delete scan found no remaining references.

## Going deeper

- Look at how your compliance framework of choice (SOC 2, ISO 27001, GDPR's "right to erasure") actually phrases its deletion requirements — the language often distinguishes "deletion" from "anonymization" from "destruction," and the distinctions matter for what your pipeline needs to guarantee.
- Study how cloud providers document their own tenant (account) offboarding and data-deletion processes in their trust/compliance centers — these are public examples of a provable-architecture document aimed at exactly the audience (auditors, enterprise security teams) you'll eventually need to satisfy.
- If your system runs on Kubernetes or a similar orchestrator, look at how "GitOps" separates the desired-state repository (control plane, in spirit) from the running cluster (data plane) — the same why-split-these reasoning applies.
- Revisit Lesson 9 (migrating between isolation levels) once you have this lesson's control plane in place — migration orchestration and lifecycle orchestration are naturally the same subsystem, since both involve moving or managing a tenant's data across system boundaries under a resumable, auditable process.

## Check yourself

<details>
<summary>1. Why is "set `deleted_at` on the tenant row" not the same as deletion?</summary>

Because the underlying rows (and copies of the data in caches, search indices, object storage, backups, and logs) are still physically present. Soft-delete only hides the data from normal application queries; it doesn't remove it, so a bug, bad join, or legal request can still surface it. Deletion needs to be verified across every subsystem that holds tenant data, not inferred from one flag.
</details>

<details>
<summary>2. Why can't you usually delete one tenant's data out of a database backup directly, and what's the workaround?</summary>

Backups/snapshots are typically whole-database artifacts that aren't designed for selective editing — restoring, editing, and re-snapshotting just to remove one tenant is expensive and risks other tenants' recovery guarantees. The workaround is crypto-shredding: give each tenant a unique encryption key, and destroy that key on deletion so their ciphertext in old backups becomes permanently unreadable without ever touching the backup itself.
</details>

<details>
<summary>3. What's the practical difference between the control plane and the data plane, and why does the split matter for irreversible operations like tenant deletion?</summary>

The data plane serves live tenant traffic and is optimized for latency/throughput; the control plane manages tenants as entities (registry, provisioning, migration, offboarding, deletion) and is optimized for correctness and auditability. Splitting them means irreversible, high-blast-radius operations get a different review bar, testing rigor, and approval gate than everyday request-serving code — instead of delete logic being inlined into the same fast-moving, frequently-deployed code that handles requests.
</details>

<details>
<summary>4. What makes a hard-delete "verifiable" rather than just "attempted"?</summary>

An inventory of every subsystem that can hold tenant data, a per-subsystem delete job for each one, and — critically — a post-delete audit scan that checks each system for any remaining reference to the tenant ID and produces a report. "Verifiable" means you can produce evidence after the fact that the data is gone, not just that a delete job ran.
</details>

<details>
<summary>5. Why does a provisioning saga need compensating actions or resumability, rather than just running the setup steps in a script?</summary>

If a multi-step, multi-system setup fails partway (e.g., DB row and cache namespace created, but search-index namespace creation fails), you can end up with a tenant that appears active but is missing pieces of its scoping in some subsystems — which is itself an isolation gap. Compensating actions (rollback) or resumable retries ensure a tenant is either fully provisioned or not marked active at all, never left in an inconsistent in-between state.
</details>

## TL;DR

- A tenant has a lifecycle (provisioning -> active -> offboarding -> deletion), not just a status flag — model it as an explicit state machine with enforced transitions.
- Provisioning is a multi-system saga: it needs to be idempotent/resumable so a partial failure never leaves a tenant "active" with missing scoping in some subsystem.
- Offboarding is provisioning in reverse: freeze, export, retention hold, per-subsystem delete, audit scan, deletion certificate.
- Soft-delete (`deleted_at`) is not deletion — data still physically exists until it's removed from every subsystem: DB, caches, search, object storage, backups, logs.
- Backups usually can't be selectively edited — crypto-shredding (destroying a tenant's unique encryption key) is the practical way to make their data unrecoverable in old snapshots.
- Verifiable hard-delete = per-subsystem delete jobs + a post-delete scan that proves no references remain, producing evidence you can hand an auditor or customer.
- Split the system into a control plane (manages tenants as entities: registry, provisioning, migration, offboarding, audit log) and a data plane (serves tenant requests, optimized for speed) — different blast radius, different review bar.
- Irreversible control-plane operations (hard-delete, crypto-shredding) deserve an explicit human-approval gate, not a one-click automated trigger.
- A provable architecture means isolation and deletion are demonstrable via audit logs and automated tests, not just claimed.
- Test the full lifecycle end-to-end (provision -> offboard -> verify-clean), not just request-time isolation.
