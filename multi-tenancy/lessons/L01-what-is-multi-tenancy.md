# What Multi-Tenancy Is
> One system, many customers, zero cross-talk — the entire discipline exists to make that last part true.

**Tier:** 1/10 - What Multi-Tenancy Is | **Lesson handle:** `what-is-multi-tenancy`

## Intuition

Picture an apartment building versus a row of single-family houses. A single-family house is one tenant, one system: your plumbing, your walls, your lock. An apartment building is many tenants sharing one structure — one water main, one electrical grid, one roof — but each unit has its own locked door, and the building's entire value proposition rests on the fact that your neighbor cannot walk into your unit, read your mail, or turn off your power because their circuit tripped.

B2B SaaS is the apartment building. You do not build a separate copy of your application for every customer who signs up — that would mean a separate deploy, a separate database, a separate on-call rotation, multiplied by every customer you have. Instead you build one system and rent out isolated-feeling units inside it. Each customer — each **tenant** — believes they have their own private instance of your product. Underneath, they're all sharing the same application servers, often the same database, sometimes the same literal rows in the same literal tables.

That shared substrate is *why* multi-tenancy is a discipline and not a footnote. In a single-tenant house, if your code has a bug, you have a bug. In a multi-tenant apartment building, if your code has a bug that lets unit 4B's query wander into unit 4A's data, you don't have a bug — you have a hole through every locked door in the building simultaneously, and you don't know which units it's already been walked through.

## What's actually happening

"Tenant" needs a precise definition before anything else in this guide makes sense, because the word gets used loosely and that looseness causes real bugs.

A **tenant** is the unit of isolation your business sells: the boundary across which data must never leak and behavior must never bleed. In B2B SaaS this is almost always **the customer organization**, not the individual user. When Acme Corp and Widgets Inc both buy your product, Acme's twelve employees are twelve *users* inside *one* tenant. A user at Acme should never see a row that belongs to Widgets Inc, no matter what URL they type, what API parameter they tamper with, or what admin panel they stumble into. The tenant is the wall; the user is a person with a key to one specific unit of the building.

This sounds obvious stated abstractly, but three things make it easy to get wrong in practice:

**1. The tenant boundary is a business decision, not a technical one.** Nothing in a database schema tells you where the tenant line goes — you decide it based on who is paying you and who needs to be walled off from whom. A single company might actually need *multiple* tenants (a holding company with subsidiaries that must not see each other's data), or multiple email domains might legitimately belong to *one* tenant (an agency managing several client brands under one contract). Get the boundary wrong at the data-model level and every downstream isolation mechanism — RLS policies, cache keys, background job scoping — inherits the mistake, because they're all built to protect a boundary that was drawn incorrectly in the first place.

**2. Multi-tenancy is not "having a `customer_id` column."** That's an *implementation* of multi-tenancy (and the one this guide's next lesson, `tenant_id and Shared Tables`, will teach in depth) — but the concept itself is broader. Multi-tenancy is the entire commitment: every subsystem your request touches — auth, primary database, cache, search index, background job queue, object storage, logs, rate limiter — must independently uphold the same boundary. A `customer_id` column on your Postgres table does nothing to stop tenant A's cache entries from being read by tenant B if your Redis keys aren't namespaced. This guide's later lessons (`Tenant-Scoped Everything`) exist precisely because "we filter by tenant_id in the database" is a rung on the ladder, not the whole ladder.

**3. Why share at all — why not just give everyone their own copy?** Because the economics of B2B SaaS depend on it. If you provisioned a dedicated database, dedicated servers, and a dedicated deploy for every customer, your infrastructure cost would scale linearly with customer count, your ops burden would scale linearly with customer count, and a security patch would require N rollouts instead of one. The entire pitch of SaaS — cheaper, faster-to-onboard, centrally-operated software — is a bet that you *can* share infrastructure across customers safely. Multi-tenancy is that bet's engineering half. (You'll meet the deliberate exceptions — customers who *do* get dedicated infrastructure — in `The Isolation Ladder`.)

```mermaid
graph TD
    subgraph "Single-tenant model (N customers = N systems)"
        A1[Acme] --> S1[App + DB #1]
        A2[Widgets Inc] --> S2[App + DB #2]
        A3[Globex] --> S3[App + DB #3]
    end
    subgraph "Multi-tenant model (N customers = 1 system)"
        B1[Acme] --> SS[Shared App + DB]
        B2[Widgets Inc] --> SS
        B3[Globex] --> SS
    end
```
**One shared system serves every customer — which is cheaper to run, and unforgiving of any isolation mistake.**

Now the part that makes this the *first* lesson in the guide rather than a throwaway definition: why a cross-tenant leak is categorically different from an ordinary bug.

Most bugs cost you time. A null-pointer exception costs you a page, a fix, a deploy. A cross-tenant leak costs you the *relationship*. If Widgets Inc's support tickets, customer lists, or financial data show up in Acme Corp's dashboard — even for one request, even if nobody malicious did anything, even if it's immediately fixed — you have violated the single promise that makes B2B SaaS sellable at all: *your data is yours, and only yours, inside our shared system.* Enterprise contracts routinely have this promise written down explicitly, backed by security questionnaires, SOC 2 audits, and indemnification clauses. A leak isn't a bug ticket; it's a breach-notification process, a security review from every customer who hears about it, and — very plausibly — a terminated contract, because you've just demonstrated that the wall between apartments doesn't reliably hold.

This is also why the discipline is asymmetric. A single-tenant bug where you show *your own* stale data is embarrassing. A multi-tenant bug where you show *someone else's* data is disqualifying. That asymmetry is the reason this entire guide exists: it's not enough for tenant isolation to work most of the time under normal conditions. It has to hold under every code path, every new engineer's first PR, every database connection pool reuse, every cache key collision, forever — because the cost of one failure dwarfs the cost of ten years of it working perfectly.

> **Common misconception:** "We're B2B, so our customers trust each other, so a small leak isn't a big deal." Wrong on the trust model: your customers don't trust *each other* — they trust *you*, specifically to keep them apart. Two customers can be direct competitors bidding on the same contract, and both are paying you, in part, to make sure the other never sees their data. The leak doesn't need to be "big" in data volume to be contract-ending; it needs to be *any* volume of data the wrong party wasn't supposed to see.

```mermaid
flowchart TD
    Bug{Where does the bug leak?} -->|Within one tenant's own data| Ordinary["Ordinary bug:\nembarrassing, fixable,\nsame trust relationship"]
    Bug -->|Across the tenant boundary| Breach["Cross-tenant leak:\nbreach notification,\nsecurity review, possible\ncontract termination"]
```
**The blast radius, not the code complexity, is what separates a normal bug from a contract-ending incident.**

## The workflow (copy this)

There's no code to write in this lesson — it's the conceptual foundation the rest of the ladder builds on. But there is a concrete exercise every engineer should do before touching a multi-tenant codebase, and it's the workflow worth internalizing now:

1. **Find the tenant definition.** Locate where "tenant" is defined in the system you're working on — usually a `tenants` or `organizations` table, or the top of the auth token claims. Confirm it maps to what the business actually sells (per-organization access), not an assumption you're carrying in from a different system.
2. **Trace one request end-to-end and list every subsystem it touches.** Primary database, cache, search index, background jobs it enqueues, files it reads/writes, logs it emits, rate limiter it's checked against. This is your personal checklist — it's the same list `Tenant-Scoped Everything` will formalize later.
3. **For each subsystem on that list, ask: "what stops tenant B's request from touching tenant A's data here?"** If the honest answer is "nothing specific, we just haven't had a bug yet," write that down. That gap is exactly what the rest of this guide will teach you to close, rung by rung.
4. **Ask who currently gets dedicated infrastructure and why.** Most multi-tenant products have at least one large or regulated customer who isn't on the shared path. Understanding why tells you what your ladder (lesson 3) actually looks like in practice, before you've read the theory.

Do this exercise on any codebase before you make your first change to it. It costs twenty minutes and it is the single highest-leverage thing you can do to avoid becoming the person whose PR introduces the leak.

## Produce the artifact

Write a one-page **Tenant Definition Note** for a system you work on (real or the one from your workflow exercise above). It should answer, in plain prose, no more than half a page each:

- **Who is a tenant here?** One sentence. If your answer is "a company," name the column or claim that encodes it.
- **What is explicitly *not* a new tenant?** (e.g., a new user at an existing customer, a new department, a sandbox environment for an existing customer.)
- **List every subsystem a typical request touches**, in the order it touches them (auth → app → DB → cache → ... ). This becomes your personal map for every later lesson in this guide — you'll come back and annotate it as you learn each isolation mechanism.
- **One sentence on what a cross-tenant leak would cost this specific business** — not abstractly, but in terms of the actual contracts, customers, or compliance obligations this system has. If you don't know, that's a finding: write "unknown, worth asking" rather than guessing.

Keep this artifact around. Every subsequent lesson in this guide gives you a new tool to apply to the subsystem list you just wrote.

## Pitfalls

- **Conflating "tenant" with "user."** The recurring root cause of real leaks is code that scopes by `user_id` when it should scope by `tenant_id` — it works fine for the single-user-per-org case in testing and breaks the moment a second employee joins that org, or worse, never breaks in testing and only shows up in production with a real second tenant.
- **Assuming the tenant boundary is stable once drawn.** Business reality changes it: an acquisition merges two customers, a customer splits into two, a customer needs a walled-off sandbox. Treat the tenant definition as something you'll revisit, not a one-time decision.
- **Treating multi-tenancy as "a database thing."** It is tempting to solve it once at the database layer and consider the problem closed. It isn't — every subsystem that holds tenant data independently needs its own enforcement, which is the entire subject of a later lesson (`Tenant-Scoped Everything`). Thinking of it as solved after step one of ten is the most common source of "how did we miss this" leaks.
- **Underestimating severity because "it's B2B, not consumer."** B2B leaks are frequently *worse* than consumer leaks in practical consequence, because B2B customers have security teams, contracts, and lawyers whose entire job is to notice and escalate exactly this kind of failure.
- **Waiting for a leak to happen before taking isolation seriously.** The economics of this problem are inverted from most engineering risk: the cost of prevention is roughly constant across the life of the system, but the cost of a single failure is catastrophic and non-recoverable (you cannot "un-leak" data or "un-lose" the trust). That asymmetry is why this guide front-loads the concept before any implementation detail.

## Terms used

- **Tenant** — the unit of isolation the business sells; in B2B SaaS, almost always the customer organization, not the individual user.
- **Tenant boundary** — the line data and behavior must never cross; drawn by business decision, enforced by every subsystem a request touches.
- **Cross-tenant leak** — any exposure of one tenant's data or behavior to another tenant, regardless of volume or intent.
- **Blast radius** — how much data/how many tenants a single failure can expose; the central metric this whole guide's ladder (lesson 3) is organized around.
- **Isolation** — the general property that one tenant's presence, load, or data cannot affect another's; the umbrella term this entire guide operationalizes lesson by lesson.

## Going deeper

- Read your own product's customer-facing security or trust documentation (if it has one) — it usually states the isolation promise in exactly the terms a customer's security reviewer will hold you to.
- If your company has been through a SOC 2 or ISO 27001 audit, ask to see the sections on tenant/customer data segregation — auditors phrase the requirement precisely, and it's a useful gut-check against your own Tenant Definition Note.
- Next lesson in the ladder, `tenant_id and Shared Tables`, takes the boundary you just defined here and shows the cheapest — and most failure-prone — way to enforce it in a shared database.

## Check yourself

<details>
<summary>Questions — try to answer before revealing</summary>

1. Why is "a company" usually the right definition of a tenant in B2B SaaS, and what's a concrete case where it isn't quite that simple?
2. Why is having a `customer_id` column on your main table not the same thing as "having solved multi-tenancy"?
3. Explain, without using the word "leak," why a cross-tenant data exposure is more damaging to a B2B SaaS company than an equivalent single-tenant bug.
4. What's wrong with the reasoning "our customers trust each other, so this small leak doesn't matter"?
5. Name three subsystems, besides the primary database, that must independently enforce tenant isolation.

<details>
<summary>Answers</summary>

1. Because the customer organization is the unit that pays you and the unit whose data must never be seen by another paying customer. It gets complicated with holding companies/subsidiaries (may need multiple tenants under one contract) or agencies managing multiple client brands (may need one tenant spanning several external identities).
2. Because tenant data lives in more places than the primary database — caches, search indexes, background job payloads, object storage, logs, rate limiters — and each of those needs its own independent enforcement. A `customer_id` column protects one subsystem, not the system.
3. A single-tenant bug damages your own data's integrity for one customer, which is embarrassing but repairable. A cross-tenant exposure damages the customer's trust that you can keep them separate from every other customer sharing your system — the foundational promise of B2B SaaS — and that trust, once broken, often ends the contract regardless of how quickly the underlying defect is fixed.
4. Customers don't trust each other — they trust *you* to keep them apart, often as direct competitors. The severity of an exposure is about which data crossed the boundary, not how much.
5. Any three of: cache, background job queue, search index, object storage, rate limiter, logs, auth/session layer.

</details>
</details>

## TL;DR

- A **tenant** is the unit of isolation the business sells — in B2B SaaS, almost always the customer organization, not the individual user.
- Multi-tenancy exists because sharing one system across customers is what makes SaaS economically viable — dedicated infrastructure per customer doesn't scale.
- The tenant boundary is a business decision drawn by who must never see whom's data, not something a schema tells you automatically.
- Multi-tenancy is bigger than "a `tenant_id` column" — every subsystem a request touches (DB, cache, search, jobs, storage, logs, rate limits) must independently enforce the same boundary.
- A cross-tenant leak is not "a bug" in the ordinary sense — it's a breach of the core promise B2B SaaS sells, and it can be contract-ending even at small data volumes.
- "Our customers trust each other" is false: customers trust *you* to keep them apart, often from direct competitors.
- Before touching any multi-tenant codebase: find the tenant definition, trace one request through every subsystem it touches, and ask what specifically stops another tenant from reaching that data at each hop.
- This lesson is the foundation the rest of the ladder builds on — later lessons give you the specific mechanisms (RLS, scoped data layers, per-subsystem isolation, encryption, migration, lifecycle) to close the gaps you find.
