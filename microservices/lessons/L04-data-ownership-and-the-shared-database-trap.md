# Lesson 4: Data Ownership and the Shared-Database Trap

> **The silent reversion**: Keeping a shared database after splitting your services doesn't give you microservices — it gives you a distributed monolith with all the pain of the network and none of the independence you came for.

**Tier:** Novice  ·  **Lesson handle:** A data-ownership map — each core entity assigned one owning service, every cross-boundary data need labeled with its access mechanism (sync API call or local event-fed replica), and all naive cross-service JOINs and foreign keys flagged and rewritten.

---

## Intuition

Picture four roommates sharing one bank account.

The idea made sense at move-in: pool the money, pay rent from one place, no messy transfers. But the moment one roommate wants to buy a couch, she has to check with the other three. One of them is traveling and unreachable. Another disagrees on the budget. The third just made a large purchase nobody knew about. Every financial decision — including small ones — requires a group meeting, because the account is the single point of coordination. Nobody can act independently. Change one person's deposit schedule and you've changed the financial behavior of everyone else in the house.

Now imagine each roommate has their own bank account. They agree, upfront, on how shared costs are handled: rent is transferred to the person on the lease on the first of the month; groceries are split via a weekly Venmo. The interface between them is small and explicit. Each person can otherwise spend, save, and change their own habits without needing anyone else's permission. The agreements are the API. The private account is the private data store.

That is the entire lesson.

A shared database is the shared bank account. Every service that reads and writes to it is a roommate with a debit card. When one team needs to rename a column, add a NOT NULL constraint, or restructure a table to fit their new domain model, every other service is affected — whether they wanted to be or not. The "microservices" label on your architecture diagram is irrelevant. The database is where the coupling actually lives, and the database is still shared.

The fix is not to pretend you can share a database carefully. The fix is the same one the roommates used: each service owns its own data, and any cross-boundary access happens through an explicit, agreed-upon interface — either an API call to the owning service, or a locally-maintained replica kept fresh by listening to the owning service's events.

---

## What's actually happening

### The core rule, stated plainly

Every piece of data in your system has exactly one owning service. That service is the only thing that writes to that data. It is the only thing that defines the schema for that data. External services do not read from that service's database directly. They ask the service for what they need — through an API — or they maintain their own local copy of whatever subset of the data they care about, kept up to date by listening to events.

This rule sounds simple. It is also one of the most consistently violated principles in real-world microservices migrations, and the violations are almost always invisible until something breaks.

### Why the shared database is such a trap

When teams start splitting a monolith into services, the database is usually the last thing to move. The application layer gets decomposed first — new services get deployed, API calls replace in-process function calls — but the services all continue pointing at the same relational database. This is understandable. Moving data is hard. Schema ownership is contested. The safest short-term choice is to leave the database alone.

The problem is that "we'll migrate the data later" becomes "we never migrated the data." And so the system runs for months or years in this half-migrated state, accumulating patterns that depend on the shared database and making the migration progressively harder.

Here is what the shared database does to you in practice:

**Schema changes become coordinated deploys.** If the Orders service wants to rename `customer_id` to `buyer_id` in the orders table — because their domain model evolved — they have to check every other service that reads from that table and coordinate a simultaneous update. The database has become an implicit contract between every service that touches it, with no versioning, no deprecation, and no clear ownership. A change that should be an internal Orders concern becomes an org-wide event.

**Deploy independence disappears.** The Orders service and the Inventory service are both reading from the same `products` table. Orders uses columns A, B, and C. Inventory owns columns A through H and wants to do a migration. Now Inventory cannot deploy its migration without also deploying a version of Orders that handles the new schema. The services are independently deployable in name only. In practice, they move together. This is the distributed monolith: you have the network overhead and operational complexity of distributed systems, but the deployment coupling of a monolith.

**Independent scaling dies.** If the Orders service generates ten times the read load of the Inventory service, but they share a database, you cannot scale their data tiers independently. Every scaling decision is a compromise, because the resource being scaled is shared.

**Failures cross service lines unexpectedly.** A long-running analytical query from a reporting process that happens to have direct database access can hold locks that block the Orders service's writes. An index that one service added to optimize its own queries can slow down writes that another service depends on. The blast radius of a problem is the entire database, not a single service.

All of this happens not because the services themselves are poorly designed, but because they are sharing the resource that should be their most private concern.

### The uncomfortable consequence: duplication and denormalization

Accepting the data ownership rule means accepting something that feels deeply wrong to anyone trained in relational database design: you are going to duplicate data. Deliberately. On purpose. As a feature, not a bug.

In a monolith backed by a single normalized database, foreign keys and JOINs are the natural way to assemble data from multiple entities. An order has a `customer_id` that points to a row in the customers table. When you need to display an order with the customer's current address, you JOIN the two tables. The data lives in one place; you reach it via relational machinery.

Once you split Orders and Customers into separate services with separate databases, that JOIN is no longer available. The Orders database does not have a customers table. You have two options for every piece of customer data that the Orders service needs:

1. **Make a synchronous API call** to the Customers service at query time to fetch whatever customer data you need right now. This gives you fresh data — the customer's current address, their current account status — but it means the Orders service is temporarily coupled to the Customers service at runtime. If the Customers service is slow or unavailable, the Orders service experiences that pain.

2. **Maintain a local replica** of the customer fields you care about, kept up to date by subscribing to events published by the Customers service — events like `CustomerAddressUpdated`, `CustomerAccountDeactivated`. The Orders service keeps its own private projection of this data. It can query it without any network call to the Customers service. But the data might be slightly stale: if a customer changed their address ten seconds ago and the event hasn't propagated yet, the Orders service is still working with the old address.

Neither option is free. Both represent a real cost that you did not pay in the monolith. But both are far better than sharing the database, because they make the dependency explicit, versioned, and negotiable. The Customers service can change its internal schema however it likes, as long as it keeps publishing the same events and honoring its API contract.

The key mindset shift: **denormalization is not a mistake in a microservices system. It is the price of independence.** You are trading storage space and some data freshness for the ability to deploy, scale, and change services independently.

### How a service keeps a local replica fresh

When a service decides to maintain a local replica of data owned by another service, it needs a mechanism to keep that replica current. The standard approach is event-driven:

The owning service publishes events whenever its data changes. `CustomerAddressUpdated`, `ProductPriceChanged`, `InventoryLevelAdjusted`. The consuming service subscribes to these events. When it receives an event, it updates its local replica accordingly.

This is an eventually consistent system. There is always a window — often very small, sometimes longer under load — between when data changes in the owning service and when that change is reflected in every consuming service's replica. The consumer is always working with a snapshot of the data as it existed at some point in the recent past.

This is fine for a large class of use cases. If the Orders service is displaying the customer's shipping address for a new order, a replica that is a few seconds stale is completely acceptable. The customer entered that address hours ago, and they expect to see it on their order.

It is not fine for all use cases. If the Orders service needs to check whether a customer's payment method is currently valid before accepting a new order, working from a stale replica is risky. That is a case where a synchronous call to the owning service — fetching the current, authoritative value — is the right choice, even at the cost of runtime coupling.

The decision between replica and synchronous call should always be driven by the question: **how bad is it if the data I use is a few seconds, a few minutes, or a few hours old for this specific use case?**

```mermaid
flowchart TD
    A["Need data owned by another service"] --> B{"Must be the current, authoritative value?"}
    B -- Yes --> C["Synchronous API call"]
    B -- No --> D{"Consequential write decision?"}
    D -- Yes --> C
    D -- No --> E["Local replica, fed by events"]
```
*The freshness question, not habit or convenience, decides which mechanism you reach for.*

An event published by the owning service to keep that replica fresh has a concrete shape — enough for the consumer to update its local copy without calling back:

```json
{
  "eventType": "CustomerAddressUpdated",
  "customerId": "cus_8841",
  "shippingAddress": {
    "line1": "221 Baker St",
    "city": "Springfield",
    "postalCode": "62704"
  },
  "occurredAt": "2026-08-07T14:32:01Z"
}
```

### Cross-service JOINs and foreign keys as design smells

When you see a cross-service JOIN in a code review — a query that starts in one service's database and pulls in a table owned by a different service — you are looking at a boundary violation. The same is true of a hard foreign key constraint in one service's database that references a table in another service's database.

These patterns mean one of two things: either the data is still shared (the databases are the same database, or have direct access to each other), or the service that is doing the JOIN has stolen read access to another service's database. Both are violations of data ownership.

The fix is almost always one of:
- Identify which of the two services actually owns the combined data need, and move the query logic there.
- Have the consuming service maintain a local replica of the foreign data it needs, and do the "JOIN" in application code against local data.
- Expose an API endpoint on the owning service that handles the combined query and returns what the consumer needs.

A cross-service JOIN is also sometimes a signal that the service boundary itself is wrong. If Service A and Service B are constantly joining their data together, they may belong in the same service — or you may have cut the boundary through a single business capability rather than between capabilities. (This is the Rung 3 lesson asserting itself again.)

### Eventual consistency and honesty with users

If your service is working from an eventually consistent replica, your users are — whether they know it or not — sometimes seeing slightly stale data. This is not a problem you can hide. It is a constraint you have to design around.

Honest system design means knowing, for each piece of data you display, whether you are showing the authoritative current value or a recent replica. It means designing UIs and user flows that set correct expectations. If a user just changed their address in their profile and immediately goes to checkout, and the checkout page shows the old address, that is a bad experience. You need either a synchronous fetch for that specific field, or a mechanism to prefer the freshly-entered value over the replica until the event has had time to propagate.

It also means not treating a replica as a source of truth for consequential writes. If you are about to deduct from a customer's credit balance, do not base that decision on a replica of their balance that might be stale. That is a case for either a synchronous call to the authoritative service, or a design that defers the write until consistency can be confirmed (the distributed transaction problem, which is Rung 8's territory).

### The spectrum: how strict does the isolation need to be?

The principle of database-per-service — every service has its own completely separate database instance, possibly even a different database technology — is the strict end of the spectrum. It gives you the hardest guarantee of isolation: it is physically impossible for Service A to do a JOIN against Service B's tables, because they are on different database servers.

This is the right target for a mature microservices architecture, but it is not always where you start. Two transitional positions are worth knowing:

**Schema-per-service in one database instance.** Each service gets its own schema (in the sense of a named namespace — a PostgreSQL schema, a SQL Server schema, separate tables with strict ownership conventions). They share the database server and potentially the connection pool. This reduces operational overhead while enforcing ownership conventions in code review and CI checks. A shared server means you still have some risk of cross-schema queries and some shared failure surface, but it is a reasonable transitional step.

**Separate database instances on shared infrastructure.** Services each get their own database, but those databases run on shared infrastructure (shared cloud database service, shared host). This gives you the isolation benefits of separate schemas but adds some operational complexity. It is a common stopping point for teams that have committed to the principle but are managing costs.

The target is full database-per-service. The transitional positions are acceptable stages on the way there, not permanent stopping points — because the enforcement of ownership conventions is only as strong as your team's discipline, and discipline erodes under deadline pressure.

---

## The workflow (copy this)

Use this workflow when you are designing a new system, auditing an existing one, or planning a migration.

**Step 1: List every significant entity in your system.**

Write down the nouns: Order, OrderLineItem, Customer, Product, InventoryLevel, PaymentMethod, Shipment, Review, Coupon, Warehouse. Do not worry yet about which service owns what. Just enumerate the things.

**Step 2: For each entity, name the single service that owns it.**

Ask: which service is responsible for the lifecycle of this entity — creating it, updating it, deleting it, defining what fields it has? There must be exactly one answer. If you want to say "both Orders and Inventory own Product," you are wrong — one of them owns the Product's core identity and price, and the other might own the inventory level for that product. Split the entity if needed. But every entity (or sub-entity after splitting) must have exactly one owner.

If two teams fight over who owns an entity, that is a signal you may have a wrong service boundary. Ownership disputes usually mean the two services are actually one service that got split along the wrong line.

**Step 3: For each service, identify what data from other services it needs.**

Go service by service. Ask: what data does this service need that it does not own? Write it down: "Orders service needs customer shipping address (owned by Customers service)." "Orders service needs product name and price at time of purchase (owned by Products service)."

**Step 4: For each cross-boundary data need, decide the mechanism.**

For each item in Step 3, make a deliberate choice:

- **Synchronous API call**: Use when you need the authoritative, current value right now, and you can tolerate a runtime dependency on the owning service being available. The call blocks until it returns.
- **Local event-fed replica**: Use when the data does not need to be perfectly fresh for your use case, or when you need to query it at high volume or without network round-trip overhead. You subscribe to events from the owning service and maintain a local projection.

Label each cross-boundary need with the mechanism you chose and why.

**Step 5: Flag every cross-service JOIN and hard foreign key.**

Scan your current data model or query code for queries that cross service boundaries — either explicit JOINs or application-layer "JOIN in code" patterns that depend on direct database access to another service's tables. Mark each one. These are debts.

**Step 6: Rewrite each flagged pattern.**

For each flagged JOIN or foreign key, apply the appropriate fix from Step 4: expose an API endpoint on the owning service, replace the JOIN with a replica lookup, or reconsider the service boundary.

**Step 7: Document the result as your data-ownership map.**

The output of steps 1–6 is your data-ownership map (the artifact at the end of this lesson). Keep it current as the system evolves.

---

## Produce the artifact

Your data-ownership map. Copy and fill this template for your system. A small e-commerce example is shown.

```
# Data-Ownership Map
## System: [Your System Name]
## Date: [Date]

---

## Entities and Owners

| Entity               | Owning Service    | Notes                                          |
|----------------------|-------------------|------------------------------------------------|
| Customer             | CustomerService   | Identity, contact info, account status         |
| Order                | OrderService      | Order lifecycle, status, totals                |
| OrderLineItem        | OrderService      | Part of Order aggregate                        |
| Product              | CatalogService    | Name, description, images, base price          |
| ProductPrice         | PricingService    | Current and scheduled prices per product       |
| InventoryLevel       | InventoryService  | Units available per product per warehouse      |
| PaymentMethod        | PaymentService    | Stored cards/bank accounts for a customer      |
| Shipment             | FulfillmentService| Carrier, tracking, delivery status             |

---

## Cross-Boundary Data Needs

| Consumer Service  | Data Needed                       | Owned By          | Mechanism               | Freshness Tolerance | Rationale                                      |
|-------------------|-----------------------------------|-------------------|-------------------------|---------------------|------------------------------------------------|
| OrderService      | Customer shipping address         | CustomerService   | Local replica (events)  | Minutes             | Read at high volume; slight staleness ok       |
| OrderService      | Product name + price at purchase  | CatalogService /  | Snapshot at order time  | N/A (point-in-time) | Store at time of order, never re-fetch         |
|                   |                                   | PricingService    | (copy into OrderLineItem)|                    |                                                |
| OrderService      | Customer account status (active?) | CustomerService   | Sync API call           | Must be current     | Risk of accepting order for deactivated acct   |
| FulfillmentService| Customer shipping address         | CustomerService   | Local replica (events)  | Minutes             | High read volume; address rarely changes       |
| FulfillmentService| Order line items                  | OrderService      | Sync API call at pickup | Must be current     | Needs authoritative list before packing        |
| NotificationService| Customer email address           | CustomerService   | Local replica (events)  | Hours               | Used for transactional email; rarely changes   |

---

## Flagged Cross-Service JOINs / Foreign Key Violations

| Location                        | Description                                             | Status    | Resolution                                          |
|---------------------------------|---------------------------------------------------------|-----------|-----------------------------------------------------|
| OrderService DB: orders table   | FK to customers table (shared DB legacy)               | TO FIX    | Remove FK; store customer_id as soft reference only |
| FulfillmentService query        | JOIN orders + products to build pick list              | TO FIX    | Fetch order details via OrderService API            |
| ReportingDB                     | Cross-service JOIN for GMV report                      | EXCEPTION | Dedicated analytics replica, not used operationally |

---

## Notes
- All event-based replicas subscribe to owning service's event stream.
- Soft foreign keys (storing an ID from another service's domain) are fine — hard DB-level FK constraints are not.
- The reporting DB exception is explicitly scoped to analytics reads; no operational service writes through it.
```

The completed map becomes a living document. Any pull request that introduces a new cross-service data access pattern should update this map and get explicit review.

---

## Pitfalls

**Pitfall 1: The "it's just reference data" exception**

Teams often carve out an exception for so-called reference data: country codes, currency codes, product categories, tax classifications. "Everyone needs it, it barely changes, let's just put it in a shared table."

The tell: the "reference data" table grows. First it's country codes. Then it's status enumerations. Then it's config values. Then it's something that does change and now requires coordination. The shared reference data table becomes a grab-bag that every service depends on.

Fix: reference data still has an owner. A CountryService or a ConfigurationService publishes it. Consumers who need it either call that service or, more commonly, cache it aggressively (even embedding a static copy in their own service at deploy time). Static reference data that truly never changes can be bundled as a library or configuration artifact. But it still has an owner, and the ownership is explicit.

**Pitfall 2: Hidden foreign keys**

Your service stores a `customer_id` column. Perfectly fine — that's a soft reference, just an identifier. But then, under deadline pressure, someone adds a JOIN in the application layer that fetches the customer row from the shared database using that ID. No FK constraint in the database schema — it's not "really" a foreign key — but it's functionally identical.

The tell: a JOIN in application code between a table your service owns and a table it does not own. Or a raw database connection string in Service A's config that points to Service B's database.

Fix: treat application-layer cross-service JOINs with the same severity as schema-level FK violations. Make cross-service data access go through an API or an explicit replica. Add a CI check or code review gate for raw connection strings pointing to another service's database.

**Pitfall 3: Syncing data by direct database access**

A consuming service needs to keep a replica of the Orders data. The quick solution is to poll the Orders database directly every five minutes and copy any rows that have changed since the last poll.

The tell: a scheduled job (often a cron or a background worker) that reads directly from another service's database. Also visible as a replication job that uses the source database's user credentials.

Fix: this is as bad as sharing the database at write time — it creates the same coupling on reads. The owning service should publish events when its data changes. Consuming services subscribe to those events. If event publishing is not yet implemented, a change-data-capture mechanism on the database's own transaction log (rather than polling application tables directly) is a more decoupled transitional approach — but the target is explicit event publishing.

**Pitfall 4: Treating a replica as a source of truth**

A service maintains a replica of customer account status. It receives events and updates its local copy. Over time, the team forgets the replica is a replica. They start treating it as authoritative. When a customer dispute arises, they cite the replica's value as the definitive account status at the time of a transaction.

The tell: the consuming service is making consequential write decisions (charging a card, committing inventory) based on the replica value without validating against the owning service. The consuming team cannot tell you the maximum staleness their replica might have.

Fix: know, for each replica you maintain, what the maximum acceptable staleness is for the use case. For consequential writes, make a synchronous call to the owning service. If a replica is being treated as authoritative, promote it: either make it the actual owner, or build an explicit consistency check.

**Pitfall 5: Analytics and reporting dragging you back to cross-service JOINs**

The hardest case. Your CFO needs a report that combines order totals, customer segments, product categories, and inventory movement. All of those entities live in different services with different databases. The tempting solution is to give the reporting tool read access to all of them and write a big cross-service JOIN query.

The tell: a reporting database or analytics warehouse that has direct read connections to multiple services' production databases. Or a "read replica" that is actually a copy of multiple services' databases, accessed with cross-database queries.

Fix: this is one of the few legitimate reasons to maintain a purpose-built read model. An analytics pipeline — using event streams from all the owning services to build a denormalized reporting database — lets you do cross-entity queries without coupling the operational services. The key distinction: the analytics store is downstream of the events, not a shared operational database. It has no write path back to any service. It is explicitly and exclusively a read model for analytics. This is acceptable. Giving your reporting tool direct read access to Service B's production database is not.

**Pitfall 6: No owner assigned, so everyone writes**

An entity exists in the system — say, a "tag" or a "label" — and when you try to assign ownership, the answer is "well, multiple services create tags." Nobody wanted to own it, so nobody does, and now every service writes directly to a shared tags table.

The tell: a table in the shared database that has no obvious single owner and shows write activity from multiple services.

Fix: assign an owner. If the entity genuinely needs to be created by multiple services, it still has one owner for schema and lifecycle purposes. Other services create tags by calling the owner's API. The owner applies its business rules and writes to its own database. Distributed creation does not require distributed ownership.

---

## Terms used

- **Data ownership**: The principle that each piece of data in a distributed system has exactly one service responsible for writing, evolving, and defining the schema for that data.

- **Database per service**: The architectural pattern in which each microservice has its own dedicated database (or schema) that no other service accesses directly.

- **Shared database trap**: The anti-pattern in which multiple services all read from and write to the same database, recreating tight coupling at the data tier despite apparent service decomposition.

- **Distributed monolith**: A system that has been split into multiple deployed units (services) but retains tight coupling — typically through a shared database or synchronous chains — such that they cannot be deployed, scaled, or changed independently.

- **Denormalization**: The deliberate introduction of redundant data (duplicating a value in multiple places) in order to avoid cross-service JOINs. In microservices, this is a feature that buys independence, not a database design mistake.

- **Read replica**: In this context, a service's local copy of data owned by a different service, maintained by consuming the owning service's events and used for local queries without cross-service calls.

- **Eventual consistency**: A consistency model in which, after a data change propagates through an event-driven system, all consuming services will eventually reflect the current state — but there is a window during which some services may hold a stale copy.

- **Cross-service JOIN**: A query (in SQL or application code) that joins data from a table owned by one service with data from a table owned by a different service. Always a boundary violation in a proper microservices architecture.

- **Soft foreign key**: Storing the identifier of an entity owned by another service (e.g., `customer_id` as a UUID column) without a database-level FK constraint enforcing referential integrity. This is acceptable. A hard FK constraint crossing a service boundary is not.

- **Synchronous communication**: A communication pattern in which the caller sends a request and waits, blocking, for a response before continuing. Gives you fresh data; creates runtime coupling.

- **Asynchronous communication**: A communication pattern in which the caller sends a message and does not wait for a response. The consumer processes the message independently. Decouples services at runtime; introduces eventual consistency.

- **Event**: A fact that something happened in the owning service's domain — `OrderPlaced`, `CustomerAddressUpdated`. Published for anyone who cares; the publisher does not know or care who subscribes.

- **Schema-per-service**: A transitional isolation level in which each service has its own named schema (namespace) within a shared database instance. Weaker than full database-per-service but enforces ownership conventions in code.

- **Service boundary**: The explicit interface through which services communicate. Within a boundary, a service is free to change its internals. Across a boundary, changes must respect the interface contract.

- **Bounded context**: A DDD concept — a part of the system in which a particular domain model applies and the terms of that model have consistent meaning. Service boundaries should align with bounded context boundaries.

---

## Going deeper

**Read:**
- Part II of Sam Newman's *Building Microservices* (specifically the chapters on service decomposition and data management) gives a thorough treatment of data ownership patterns in production systems.
- Martin Fowler's "DatabasePerService" article on martinfowler.com covers the spectrum of isolation options with concrete tradeoffs.
- Vaughn Vernon's *Implementing Domain-Driven Design* has an extended treatment of aggregates and bounded contexts that underpins the data ownership rule — specifically why the aggregate (the consistency boundary within a service) should map to the unit of ownership.

**Practice:**
- Take an existing monolith you know (or a small side project). Draw a table of every entity and try to assign ownership. Where ownership is contested, write down why — that's your boundary ambiguity.
- Find a place in an existing codebase where a service reads from another service's database or does a cross-service JOIN. Trace the code path and write down what an event-driven replica for that data need would look like: what event would be published, what fields the replica would store, and what the maximum tolerable staleness is.

**Bridge to Rung 5:**
This lesson established the rule: data stays private; cross-boundary access goes through the interface. What it intentionally left open is the mechanics of that interface. When the Orders service needs customer data right now — freshness matters — it makes a synchronous call. When it needs to query at volume without coupling to the Customers service being available, it uses a replica fed by events. But what exactly does a synchronous call look like, and what does an event-driven replica setup look like? What are the protocols (REST, gRPC), the message patterns (queues, streams), and the deeper tradeoffs between synchronous and asynchronous communication? That is Rung 5: Synchronous vs Asynchronous Communication. You now know *why* you sometimes need each; next you learn *how* to choose and implement them.
