# The Isolation Ladder
> Every isolation model - shared tables, schema-per-tenant, database-per-tenant - is the same tradeoff wearing a different costume: blast radius versus cost versus density versus ops burden, and you get to pick where on that line you stand.

**Tier:** 3/10 - The Isolation Ladder | **Lesson handle:** `the-isolation-ladder`

## Intuition

Imagine you run an apartment building. You could rent out one giant open loft and ask everyone to respect a chalk line on the floor marking their space (shared tables, `tenant_id` filtering). You could give each tenant a locked room within the same building, sharing hallways and utilities but never each other's air (schema-per-tenant). Or you could give each tenant their own standalone house, on their own plot, with their own utility meter (database-per-tenant, aka "silo").

None of these is *the* right answer. The chalk-line loft is cheap to build and lets you house a thousand people in one structure, but if the chalk line gets erased - one bad query, one missing `WHERE` clause - everyone's stuff is now visible to everyone. The standalone houses are bulletproof against that specific failure but you're now buying a thousand plots of land, a thousand water heaters, a thousand roofs to maintain.

The isolation ladder is the name for this spectrum. Lesson 2 taught you the cheapest rung in detail. This lesson is about seeing the *whole ladder* at once, understanding what climbing it buys you and costs you, and learning the vocabulary (pool, bridge, silo) that lets you talk about it precisely with other engineers - because "just use separate databases" and "just use `tenant_id`" are both answers that are right for some tenant, on some day, for some reason, and wrong for the tenant next door.

## What's actually happening

There are three canonical rungs, though real systems often live in the gaps between them.

**Rung 1: Shared tables, shared schema, shared database ("pool").** Every tenant's rows live in the same tables as every other tenant's rows, distinguished only by a `tenant_id` column. This is what Lesson 2 covered. One database, one schema, one connection pool, N tenants swimming together.

**Rung 2: Shared database, separate schema per tenant ("bridge").** The database server is shared, but each tenant gets its own schema (in Postgres terms, a `CREATE SCHEMA tenant_acme` namespace) or its own set of tables with a tenant prefix. Queries no longer need a `WHERE tenant_id = ?` clause to stay safe - the schema boundary does that job. You connect (or set `search_path`) to `tenant_acme`, and every table reference in that session resolves inside that tenant's walled-off namespace.

**Rung 3: Separate database per tenant ("silo").** Each tenant gets an entirely separate database - potentially on the same physical server, potentially on its own dedicated instance entirely. No shared schema, no shared connection pool (typically), often no shared physical hardware once you're at the far end of this rung. This is the "standalone house" - one step further is even provisioning each tenant a full physical or virtual server, but for most teams "database per tenant" is the practical ceiling.

Notice that "database-per-tenant" is itself not one rung but a small ladder of its own: same DB server with logically separate databases, versus separate DB instances (e.g., separate RDS instances) sharing a region, versus fully separate infrastructure per tenant (separate cluster, separate cloud account, separate region). Silo isolation is a spectrum from "cheap-ish, still shared infra underneath" to "this tenant might as well be its own company's deployment."

### The four axes you're actually trading

Every rung sits somewhere on four axes, and the ladder is monotonic on all of them - moving up the ladder always trades one for the others in the same direction:

| Axis | Pool (shared tables) | Bridge (shared DB, separate schema) | Silo (database per tenant) |
|---|---|---|---|
| **Blast radius of a bug** | One bad query can leak or corrupt every tenant's data | One bad query leaks/corrupts one tenant's schema at most, unless it operates cross-schema | One bad deploy or query is contained to that tenant's own database |
| **Cost per tenant** | Lowest - marginal cost of one more tenant is closer to zero rows | Medium - one more schema is cheap, but connection and migration overhead grows | Highest - each tenant carries its own storage, backups, connections, often its own compute headroom |
| **Density (tenants per unit infra)** | Highest - thousands of tenants on one small database | Medium - hundreds of schemas is workable, thousands starts to strain catalog/connection limits | Lowest - practical ceilings are much lower per server; you scale out horizontally instead |
| **Operational overhead** | Lowest - one migration, one backup job, one thing to monitor | Medium - migrations must run N times (once per schema), backups can often still be shared | Highest - N migrations, N backup jobs, N things that can individually be down, unless you invest heavily in automation |

That's the whole lesson in one table, and everything else is elaboration. If you remember nothing else: **isolation and efficiency are opposite ends of the same rope.** Pulling on one loosens the other. There is no rung that gives you silo-level blast-radius containment at pool-level cost - if someone tells you there is, they've hidden the cost somewhere you haven't looked yet (usually: engineering time spent hand-rolling isolation guarantees that a real schema or database boundary would have given you for free).

```mermaid
flowchart TD
    A["New multi-tenant product,\nwhich rung do we start on?"] --> B{Is a single-row\ncross-tenant leak\nfor this domain\ncontract-ending or\nregulator-notifying?}
    B -- "Yes (health data,\nfinancial records,\nlegal discovery)" --> C{Can the tenant pay for\nor does compliance require\ndedicated infrastructure?}
    B -- "No (internal tools,\nlow-sensitivity SaaS)" --> D[Start on Rung 1: pool.\nShared tables + tenant_id.]
    C -- Yes --> E[Rung 3: silo.\nDatabase per tenant.]
    C -- No / not yet --> F[Rung 2: bridge.\nShared DB, separate schema.]
    D --> G{Tenant grows into\nan outlier: huge data,\nheavy load, or a new\ncompliance requirement?}
    F --> G
    G -- Yes --> H[Migrate that one tenant\nup the ladder - see Lesson 9]
    G -- No --> I[Stay put. Most tenants\nnever need to move.]
```

**Takeaway: the starting rung is a risk decision made once, per product, before day one - the later rung-by-rung migration is a per-tenant decision made continuously.**

### Why "bridge" is the rung people misunderstand

Rung 1 and Rung 3 are intuitive - "one table" versus "one database" - but the middle rung, schema-per-tenant, is where most of the subtlety and most of the mistakes live, so it's worth being precise about what it does and doesn't buy you.

What it buys you: a schema is a genuine, database-enforced namespace. In Postgres, `tenant_acme.orders` and `tenant_globex.orders` are different tables as far as the database is concerned, even though they have identical structure. If your application code sets the connection's `search_path` to `tenant_acme` at the start of a request and never touches it again, then a query like `SELECT * FROM orders` is *physically incapable* of returning Globex's rows - there's no `orders` table without a schema qualifier that spans both. This is a much stronger guarantee than "the application remembered to add `WHERE tenant_id = ?`," because it doesn't depend on every engineer, every ORM call site, every raw SQL migration script getting it right forever.

What it doesn't buy you: schemas share the underlying database server. They share its connection pool limits, its disk I/O, its CPU, its memory, its uptime. A tenant running a catastrophic query still slows down every other tenant on that server (this is "noisy neighbor," covered fully in Lesson 7 - for now just know that schema separation is a *data* isolation mechanism, not a *resource* isolation mechanism). They also share the database's catalog - Postgres has practical limits on how many schemas and tables a single instance handles gracefully before catalog bloat and `pg_dump`/backup times become a real operational problem, typically becoming noticeable in the low thousands of schemas, though the exact threshold depends heavily on schema size and hardware. And critically: **migrations become an N-times problem.** Adding a column to `orders` in a pool model is one `ALTER TABLE`. In a bridge model with 500 tenant schemas, it's 500 `ALTER TABLE` statements (usually scripted, but still 500 things that can each individually fail, half-apply, or drift).

> **Common misconception:** "Schema-per-tenant is basically the same as database-per-tenant, just cheaper." It is not. A schema boundary stops one class of bug (cross-tenant data queries) but does nothing for noisy-neighbor resource contention, and it does nothing for the failure-domain independence that silo isolation gives you - if the shared database server goes down, every tenant in every schema goes down together. Silo isolation means Tenant A's database being corrupted, overloaded, or migrated has zero effect on Tenant B. Bridge isolation means Tenant A's database schema being *queried incorrectly* has zero effect on Tenant B's data - but a shared outage, a shared disk-full event, or a shared runaway query still takes everyone down together.

### Density and cost in concrete terms

Without inventing specific numbers, the qualitative shape is this: as you move from pool to bridge to silo, the amount of "output" (paying tenants) you can get from a fixed amount of "input" (one database server, one ops team, one on-call rotation) drops substantially at each rung, while the amount of engineering and operational investment required to *operate* each additional tenant rises. A pool-model SaaS can onboard a new tenant by inserting a row into a `tenants` table - no infrastructure change at all. A bridge-model SaaS onboarding a new tenant runs a schema-creation script. A silo-model SaaS onboarding a new tenant provisions a database (and potentially a whole environment), which is real infrastructure work even when heavily automated, and it's recurring infrastructure work forever - every migration, every backup verification, every capacity check now multiplies by tenant count.

This is why almost no SaaS company starts on the silo rung for their whole customer base and almost every SaaS company that has "enterprise" or "regulated industry" customers eventually needs *some* tenants on the silo rung. The ladder isn't something you pick once for the product - increasingly, mature multi-tenant systems run **more than one rung simultaneously**, with most tenants pooled and a handful of large or regulated tenants siloed. That's not a contradiction; it's the ladder used correctly.

```mermaid
graph TD
    subgraph "One product, mixed isolation"
        DB1[(Shared pool database\nhundreds of small tenants,\ntenant_id filtered)]
        SCHEMA1[Schema: tenant_midco]
        SCHEMA2[Schema: tenant_bigco]
        DB2[(Dedicated database:\ntenant_healthcorp\nHIPAA requirement)]
        DB3[(Dedicated database:\ntenant_eubank\nEU data residency)]
    end
    APP[Application / control plane] --> DB1
    APP --> SCHEMA1
    APP --> SCHEMA2
    APP --> DB2
    APP --> DB3
```

**Takeaway: mature multi-tenant systems don't pick one rung - they run most tenants on the cheap rung and lift specific tenants to a costlier rung only when a specific reason demands it.**

### How the rungs interact with the rest of the ladder's lessons

This lesson sits deliberately between "how do we filter rows" (Lesson 2) and "how do we make that filter unforgettable" (Lesson 5), and that ordering matters: row-level security and mandatory scoped data layers are techniques you apply *within* a rung, most commonly to shore up Rung 1's weakest point (the forgotten `WHERE` clause) or to add defense-in-depth to Rung 2. They don't replace the ladder - they make a given rung safer without moving you to a more expensive one. Similarly, per-tenant encryption and data residency (Lesson 8) are often the *reason* a specific tenant needs to be lifted to the silo rung in the first place - a regulator or a contract clause requiring "your data must never leave the EU" or "your data must be encrypted with a key we control" is very hard to satisfy inside a shared database, and comparatively natural to satisfy once that tenant has its own database (or its own database instance in the required region).

## The workflow (copy this)

Use this checklist when deciding where a *new* tenant, or an *existing* tenant whose needs have changed, should sit on the ladder.

1. **Ask what a worst-case leak costs this specific tenant.** Not the product in general - this tenant. A leak of two hobbyist users' to-do lists into each other's view is embarrassing. A leak of one hospital's patient records into another hospital's dashboard is a HIPAA incident, a lawsuit, and possibly a contract-ending event on its own. Different tenants of the same product can have wildly different worst-case costs.
2. **Check for a hard external requirement.** Does a contract, a regulator (HIPAA, data residency law, a customer's own security policy), or a signed DPA require physical or logical separation stronger than "same tables, filtered by ID"? If yes, you're at minimum on Rung 2, likely Rung 3, and the decision isn't really yours to optimize - it's a compliance floor.
3. **Estimate the tenant's resource footprint relative to your median tenant.** A tenant with 100x the data volume or 100x the query load of your typical tenant is a noisy-neighbor risk on Rung 1 or 2 regardless of compliance status (Lesson 7 covers mitigating this without moving rungs, but moving rungs is also a valid, often simpler, mitigation).
4. **Weigh that against your current operational capacity.** Can your team realistically operate N databases if N is about to grow by one, or by fifty? If you don't yet have automated per-tenant provisioning, backup verification, and migration tooling, moving many tenants to Rung 3 will drown your ops team before it protects any data. Silo isolation is a promise you have to keep operationally, not just architecturally.
5. **Default down, not up.** When none of the above forces your hand, start the tenant on the cheapest rung that isn't obviously wrong, and plan for the possibility of migrating them up later (Lesson 9) rather than over-provisioning isolation "just in case." Isolation you don't need is pure cost with no offsetting benefit.
6. **Document the decision per tenant**, not just per product. "Why is Tenant X on Rung 3 while everyone else is on Rung 1" should be a one-line, auditable fact your team can retrieve instantly - during an incident, a sales call, or a compliance audit is the wrong time to be reconstructing this from memory.

## Produce the artifact

Write a short **isolation decision record** for your own product (real or hypothetical). It doesn't need to be long - a few sentences per section is enough to prove you can reason about the tradeoff, not just recite it.

Include:
- **Your default rung** for a brand-new, typical tenant, and one sentence justifying why that rung and not one rung higher or lower.
- **One named or archetypal tenant** that would justify a *different* rung than the default - state which rung, and which of the four axes (blast radius, cost, density, ops overhead) or which external requirement (compliance, contract, resource footprint) drove the decision.
- **One operational gap** you'd need to close before you could responsibly support that second tenant's rung at scale (e.g., "we don't yet have automated per-database backup verification" or "our migration runner isn't idempotent across N schemas yet").

If you don't have a real product in front of you, use a plausible SaaS: a scheduling tool for small clinics, where most clinics are fine pooled but one clinic is a hospital system requiring HIPAA-grade separation.

## Pitfalls

- **Treating the ladder as a single product-wide setting instead of a per-tenant one.** Teams often ask "should we be pool or silo?" as if it's binary and permanent. The real answer for most mature products is "pool by default, silo for the tenants that specifically need it" - and that mixed state has to be designed for from the start (your control plane needs to know, per tenant, which rung it lives on and route accordingly).
- **Confusing schema separation with resource isolation.** As covered above, Rung 2 stops cross-tenant *queries*, not cross-tenant *load*. If your sales team promises a bridge-model tenant "your performance won't be affected by other customers," that promise is false unless you've also built resource-level controls (Lesson 7) - the schema boundary alone doesn't deliver it.
- **Underestimating the N-times cost of every operational task once you leave Rung 1.** One migration script becomes N migration runs. One backup job becomes N backup jobs, each of which can individually fail silently if you're not watching. Teams that move to Rung 2 or 3 without first building idempotent, per-tenant-parameterized tooling for migrations and backups end up with an ops team permanently fighting fires instead of scaling the business.
- **Assuming database-per-tenant fully isolates blast radius by default.** If all those per-tenant databases still run on one shared server, a disk-full event, a runaway backup process, or a hypervisor failure takes every tenant down together even though their data was never mixed. True failure-domain isolation requires separate infrastructure, not just separate databases - know which promise you're actually making to a customer when you say "you get your own database."
- **Moving a tenant up the ladder reactively, under incident pressure, without a rehearsed migration path.** Deciding mid-outage or mid-breach that "Tenant X needs to be siloed immediately" is exactly the situation where a rushed, unverified data migration creates the very cross-tenant contamination you were trying to prevent. Lesson 9 covers how to do this migration safely - the point here is: know *before* you need it whether your migration tooling can actually execute a rung change without downtime or data loss.
- **Picking the top rung "to be safe" and then quietly under-investing in it.** Database-per-tenant isolation is only as strong as your discipline in operating N databases identically - if backups, monitoring, and patching quietly get skipped for the smaller or older tenant databases because "nobody's looking at those," you've paid the Rung 3 cost without buying the Rung 3 protection.

## Terms used

- **Pool** — the shared-tables, shared-schema, shared-database rung (Rung 1); the cheapest, highest-density, largest-blast-radius end of the ladder.
- **Bridge** — the shared-database, separate-schema-per-tenant rung (Rung 2); a database-enforced namespace boundary that stops cross-tenant queries but not cross-tenant resource contention or shared outages.
- **Silo** — the database-per-tenant rung (Rung 3); the most isolated, most expensive, lowest-density end of the ladder, itself a spectrum from "separate logical database on shared hardware" to "fully separate infrastructure."
- **Blast radius** — how much damage one bug, one bad query, or one compromised credential can do; shrinks as you climb the ladder.
- **Density** — how many tenants a fixed unit of infrastructure can serve; shrinks as you climb the ladder.
- **Noisy neighbor** — the phenomenon where one tenant's resource usage (CPU, I/O, connections) degrades service for other tenants sharing the same infrastructure; a resource-isolation problem, not a data-isolation problem, and not solved by schema separation alone (full treatment in Lesson 7).
- **Control plane** — the part of the system that knows, per tenant, which rung of the ladder that tenant lives on and routes requests, migrations, and backups accordingly (introduced fully in Lesson 10).
- **Data residency** — a requirement that a tenant's data physically remain within a specific geographic or legal jurisdiction; often the forcing function that pushes a tenant to the silo rung (full treatment in Lesson 8).

## Going deeper

- Search "multi-tenant database architecture patterns" from a major cloud provider (AWS, Azure, and GCP each publish reference architecture guidance on this exact pool/bridge/silo spectrum, sometimes under the terms "silo, pool, bridge" verbatim) for vendor-specific implementation patterns once you know which cloud you're building on.
- Look up your specific database engine's practical limits on schema count and table count per instance (this genuinely varies by engine and version) before committing to a bridge-model rollout at scale - don't assume the limit that applied to a database you used five years ago still applies today.
- Read about "shard-per-tenant" and "shared shard" patterns in horizontally-sharded systems - once a product outgrows a single database server even in pool mode, sharding interacts with the isolation ladder in ways worth understanding (a tenant can be pooled *and* live on a specific shard chosen for compliance reasons, which is a hybrid worth knowing exists).

## Check yourself

<details>
<summary>1. A colleague says "we moved Tenant X to their own schema, so now their queries won't slow down other tenants." What's wrong with this claim?</summary>

Schema separation (the bridge rung) is a data-isolation mechanism, not a resource-isolation mechanism. Tenant X's schema still shares the same database server's CPU, I/O, connection pool, and disk with every other tenant's schema. A heavy or runaway query from Tenant X can still degrade performance for everyone else. Stopping that requires resource-level controls (quotas, throttling, tiering - Lesson 7), not just a schema boundary.

</details>

<details>
<summary>2. Name the four axes that every rung of the ladder trades off, and state the direction of the tradeoff as you move from pool toward silo.</summary>

Blast radius (shrinks - good), cost per tenant (rises - bad), density/tenants-per-infrastructure-unit (shrinks - bad), and operational overhead (rises - bad). Moving up the ladder always improves blast radius at the expense of the other three.

</details>

<details>
<summary>3. Why is it a mistake to think of "which rung are we on" as a single, product-wide decision?</summary>

Different tenants of the same product can have wildly different worst-case leak costs, compliance requirements, and resource footprints. Mature multi-tenant systems typically run a mix - most tenants pooled for cost and density, with specific tenants lifted to schema or database isolation because of a contract, a regulator, or an outlier resource profile. A single product-wide rung either over-isolates (wasting money on tenants who don't need it) or under-isolates (leaving regulated or outlier tenants exposed).

</details>

<details>
<summary>4. A team says "we're already database-per-tenant, so we have full failure-domain isolation between customers." Under what condition is that false?</summary>

It's false if those per-tenant databases still share underlying infrastructure - the same physical server, the same hypervisor, the same disk array, or the same backup process. A disk-full event, hardware failure, or runaway shared process can still take every tenant's (separate) database down together even though their data was never mixed. True failure-domain isolation requires separate infrastructure, not merely separate databases.

</details>

<details>
<summary>5. Why does moving from pool to bridge turn "one migration" into "N migrations," and why does that matter operationally?</summary>

Because each tenant has its own schema (its own copy of the table structure), a change like adding a column must be applied once per schema rather than once for the whole database. With hundreds of tenants, that's hundreds of individual migration executions, each of which can independently fail, partially apply, or drift from the others - so migration tooling has to be idempotent and per-tenant-parameterized well before you scale up the number of schemas, or your ops team will be firefighting migration drift constantly.

</details>

## TL;DR

- The isolation ladder has three canonical rungs: **pool** (shared tables + `tenant_id`), **bridge** (shared database, separate schema per tenant), and **silo** (database per tenant, itself a spectrum up to fully separate infrastructure).
- Climbing the ladder always trades in the same direction: **blast radius shrinks; cost, and operational overhead rise; density falls.** There's no rung that beats this tradeoff.
- **Bridge (schema-per-tenant) stops cross-tenant queries via a real database-enforced namespace, but does nothing for noisy-neighbor resource contention or shared-infrastructure outages** - don't oversell what a schema boundary buys you.
- **Silo (database-per-tenant) only delivers true failure-domain isolation if the underlying infrastructure is also separate** - shared hardware under separate databases still shares failure modes.
- Mature multi-tenant systems run **mixed rungs simultaneously**: most tenants pooled, specific tenants lifted to bridge or silo because of compliance, contract terms, or an outlier resource footprint - not one rung chosen for the whole product forever.
- Decide the starting rung per tenant using: worst-case leak cost, hard external requirements (compliance/contract), relative resource footprint, and your team's actual operational capacity to run N of whatever you're about to run N of.
- Default to the cheapest defensible rung; isolation you don't need is pure cost with no offsetting protection.
- Document the isolation decision **per tenant**, not just per product, so it's retrievable during an incident, sales call, or audit without reconstruction from memory.
