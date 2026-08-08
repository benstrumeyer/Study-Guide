# L05 — The Modular Monolith — Boundaries Without the Network

> **One deployable, many kingdoms**: A modular monolith gives you the clean internal separation of microservices without paying the distributed-systems tax until you actually need it.

**Tier:** Intermediate  ·  **Lesson handle:** Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.

---

## Intuition

Picture a large hospital. It has a cardiology wing, an oncology wing, a pharmacy, a radiology department, and an emergency room. Each wing has its own staff, its own procedures, its own filing cabinets. The cardiology team does not wander into radiology and rummage through patient films uninvited. They submit a request — "please send us films for patient 4471" — and radiology hands back exactly what was asked for through an agreed channel.

But here is the thing: it is still one building. The electricity, the plumbing, the fire suppression system — all shared. There is no network call between cardiology and oncology. They walk down the hall and knock on the door. When the head of cardiology needs to talk to the pharmacy director, they pick up the internal phone, not a satellite link.

That is a modular monolith. One process, one deployment, one database connection pool (usually), but internally carved into wings — modules — that only talk to each other through deliberate, well-defined doorways. Each wing owns its own filing cabinets and guards them jealously. No other department roots through them directly.

The contrast with a chaotic monolith is sharp. In a chaotic monolith the cardiology nurse can walk into radiology's back room, pull any film, scribble on it, and stuff it back without anyone knowing. The contrast with microservices is equally sharp. In a microservices system, cardiology and radiology are in entirely different buildings across town. Every request is a courier delivery: slow, potentially lost, and requiring both buildings to be open at the same time.

The modular monolith sits in the productive middle: strong internal discipline, low operational cost.

---

## What's Actually Happening

### The Problem That Justifies It

In L04 you learned how to separate your application from external concerns using ports and adapters — Hexagonal, Clean, and Onion architecture. Those patterns protect you from infrastructure churn: swap Postgres for MySQL without touching business logic; swap REST for gRPC without touching domain models.

But those patterns deal with the *vertical* cut — the cut between your application and the world outside it. They say very little about the *horizontal* cut — the cut between the Orders part of your code and the Billing part of your code.

Leave that horizontal cut undisciplined and you get what the industry calls a Big Ball of Mud: a codebase where any file can import any other file, where the function that processes an order also queries billing tables directly, where changing a discount rule breaks the notification emails in a way nobody predicted. The codebase becomes load-bearing mud. Every change risks the whole structure.

The modular monolith applies strict discipline to the horizontal cut while keeping the vertical simplicity of a single deployable.

### What a Module Actually Is

A module is a cohesive cluster of code organized around a single bounded context — a slice of the business domain that has its own language, its own rules, and its own data. Bounded contexts are a concept from Domain-Driven Design (there is a dedicated guide for that topic); here you just need the intuition: a "billing" bounded context owns everything that billing people care about — invoices, payment methods, charge attempts, refund policies. It does not own order line items or notification templates. Those belong to other contexts.

A module in code maps closely to a bounded context. It contains:

- **Domain models**: The entities, value objects, and aggregates the module cares about.
- **Business logic**: The services, use cases, and rules that operate on those models.
- **Infrastructure adapters**: The repository implementations, message publishers, and so on that connect the module to the outside world — following the patterns from L04.
- **A public interface**: The narrow, deliberate surface through which other modules may interact with this one.
- **Hidden internals**: Everything else, unreachable from outside.

The public interface is the doorway. The hidden internals are the filing cabinets.

### Public Interface vs Hidden Internals

This distinction is the heart of the lesson, so let it breathe.

The **public interface** of a module is a small set of things deliberately exposed to the rest of the system. In most languages this is expressed through access modifiers, package/namespace visibility, or explicit re-export lists. What goes in the public interface?

- **Commands**: Operations that cause a state change. "Place this order." "Issue a refund." "Subscribe this user."
- **Queries**: Operations that return data without side effects. "What is the current balance for customer X?" "Has invoice 99 been paid?"
- **Events raised**: Domain events the module publishes when something meaningful happens. "OrderPlaced", "PaymentFailed", "SubscriptionRenewed."
- **DTOs or value types**: The data shapes that cross the boundary — plain data containers with no business logic attached.

What does **not** go in the public interface?

- Database table schemas. Nobody outside the module should write a SQL join against a billing table just because it is convenient.
- Internal domain model classes. Other modules do not get to call `invoice.markAsPaid()` directly.
- Repository interfaces. Other modules do not get to query the billing module's repository. They ask the billing module a question; the billing module runs the query internally and returns an answer.
- Internal helpers, validators, factories, mappers — all private.

The rule of thumb: if you can imagine extracting this module into its own service someday, would this thing need to cross the network? If yes, it belongs in the public interface. If it would stay entirely internal, hide it.

### Enforcing the Boundaries Mechanically

The discipline of a modular monolith is meaningless if it lives only in documentation and good intentions. Enforcement must be mechanical — the build system, the test suite, or the language itself must make it impossible (or at least immediately visible) to violate a boundary.

Different languages and ecosystems offer different tools:

**Java** uses package-level visibility (`package-private`) plus tools like ArchUnit, which lets you write test assertions such as "no class in `com.example.orders` may depend on any class in `com.example.billing` that is not in the `com.example.billing.api` package." These tests run in CI and fail the build if anyone violates the rule. Alternatively, Java 9+ Platform Module System (JPMS) enforces visibility at the JVM level — modules explicitly `exports` packages, and anything not exported is simply invisible to other modules.

**Go** uses packages as the boundary unit. Unexported identifiers (lowercase names) are invisible outside their package. You structure your module directories so that only the public-facing package is importable from outside.

**TypeScript / Node.js** lacks enforced access control at the language level, but tools like `eslint-plugin-import` with custom boundary rules, NX with its `@nx/enforce-module-boundaries` lint rule, or simply a consistent barrel-file pattern (`index.ts` re-exports only the public surface) can enforce the convention in CI. The key insight is: without tooling, TypeScript boundaries are aspirational, not real.

**Python** uses leading underscore convention (`_internal.py`) and, more strictly, explicit `__all__` lists in `__init__.py`. The Python ecosystem is more reliant on convention than enforcement, which means CI checks or custom linters are important.

Regardless of language, the pattern is the same: draw a bright line at the module boundary, express it in the build system or test suite, and fail loudly when someone crosses it.

### In-Process Module Communication

Because everything runs in one process, modules can communicate by calling each other's public interfaces directly — a regular function call or method invocation. No serialization, no network timeout, no retry policy, no circuit breaker. This is both the great advantage and the great discipline test of the modular monolith.

The three common communication patterns are:

**Direct synchronous call through the public API.** The Orders module calls `billingService.calculateTax(orderTotal, region)` and gets back a value. Simple, fast, type-safe at compile time if your language supports it. The risk: if you are not disciplined, this drifts into direct coupling — Orders starts passing around `Invoice` objects that belong to Billing's internals. Prevent this by ensuring the public API returns only DTOs defined in or near the API layer, not internal domain entities.

**Domain events published in-process.** The Orders module raises an `OrderPlaced` event. Billing and Notifications both listen for it independently and do their own work. The publisher knows nothing about the subscribers. This is the same pattern you will later see in event-driven architecture (L07), but without the message broker — the event bus is just an in-memory publish/subscribe mechanism. Many frameworks have first-class support for this: Spring's `ApplicationEventPublisher` in Java, MediatR's notifications in .NET, a simple event emitter in Node. In-process events give you loose coupling between modules without operational complexity. The tradeoff: you lose the durability that a real message broker provides — if the process crashes after `OrderPlaced` is published but before Billing processes it, the event is gone. For most early-stage systems, this is an acceptable tradeoff; you will introduce a broker later if the need arises.

**Shared kernel (use sparingly).** Sometimes two modules share a small set of concepts — perhaps `CustomerId` or `Money` — that cannot reasonably be duplicated. A shared kernel is a tiny, carefully bounded library that both modules depend on. It contains only pure value types, no behavior, and it is owned jointly. The rule: the shared kernel must be kept tiny and stable. If it starts growing, something is wrong.

### The Spectrum: Monolith → Modular Monolith → Services

It helps to see these as points on a dial rather than three distinct categories.

At one extreme, the **unstructured monolith** (the Big Ball of Mud). Everything can touch everything. Fast to start, catastrophic at scale — both the scale of the codebase and the scale of the team. Changes ripple unpredictably. Deployments become terrifying.

One step in: the **layered monolith**. You have layers — controllers, services, repositories — but the layers cut horizontally across all features. The Orders service, the Billing service, and the Notifications service all live in the same layer directory, all sharing the same database session, often importing each other freely. Better than chaos, but still no feature-level boundaries.

Further in: the **modular monolith**. Now you have feature-level (vertical) slices enforced as hard boundaries. Each module is its own kingdom. Communication is through deliberate APIs. This is where you gain the benefits of separation without the distributed-systems tax.

At the far extreme: **services** — either SOA or microservices, the subject of L06. Each module becomes a separate deployable process. Communication crosses a network. You gain independent deployability and fault isolation; you pay with latency, serialization cost, distributed transaction complexity, and operational burden.

The modular monolith is not a stepping stone you should feel embarrassed about. It is the **modern default** for teams that have not yet established a reason to split. Industry experience — from thoughtful practitioners like Sam Newman, the author of *Building Microservices*, and teams at companies like Shopify, Stack Overflow, and Basecamp — consistently shows that teams jump to microservices too early, before they understand their domain boundaries well enough. A modular monolith lets you learn your domain, refine your module boundaries, and then extract modules into services when there is a concrete, operational reason to do so (different scaling profiles, team autonomy, technology heterogeneity). Extracting a well-bounded module into a service is straightforward. Extracting a tangled ball of mud is an archaeological dig.

### The Database Question

One of the most common — and most important — questions about the modular monolith is: what about the database?

In a microservices architecture, the standard prescription is database-per-service: each service owns its schema and no other service touches it directly. This prevents the worst form of coupling, the shared database anti-pattern where any team can write a join against any other team's tables.

In a modular monolith, you have options on a spectrum:

**One database, schema-per-module (recommended starting point).** Each module owns a schema or a set of tables prefixed with the module name. The application-level code enforces that the Billing module only queries billing-prefixed tables, the Orders module only queries order-prefixed tables, and so on. This is enforced by the repository pattern from L04 — repositories are internal to each module, invisible to others. At the database level, foreign keys across schemas are discouraged; if you need a relationship, you store an identifier (like `customerId`) and make a module-level call to resolve it. This approach keeps the database operationally simple — one connection pool, one migration tool, easy joins for analytics — while preserving logical separation. When the time comes to extract a module into its own service, you promote that schema to its own database. The work is mostly operational, not a code rewrite.

**One database, no enforced schema separation (acceptable for small teams).** You rely entirely on application-level discipline. Riskier, but workable for small teams where everyone knows the rules. You should still use naming conventions and run ArchUnit-style checks against your ORM query files.

**Separate databases per module from day one.** Purists argue for this. The operational cost is higher (multiple connection pools, no easy cross-module joins, need to handle eventual consistency even in-process), but you get the full isolation that makes future service extraction trivial. This is worth doing if you are confident the system will grow to microservices; it is over-engineering if you are not.

The pragmatic default for most teams: one database, schema-per-module, enforced at the application layer, with a migration path to separate databases when extraction happens.

### The Modular Monolith as the Default Before Microservices

Let this sink in: the modular monolith is not a compromise. It is the correct architecture for the vast majority of backend systems at the stage where developers usually reach for microservices.

Microservices impose costs that are only worth paying when you have specific reasons: teams that need to deploy independently without coordinating, components with wildly different scaling profiles (your image processing is CPU-bound while your API is I/O-bound), components that need different technology stacks. Without those drivers, microservices add complexity — distributed tracing, service discovery, network timeouts, distributed transactions, container orchestration — that a modular monolith does not require.

The modular monolith's superpower is: it gives you the *boundary discipline* of microservices (clean APIs, hidden internals, enforced separation) while deferring the *operational cost* until you actually need it. And if you never need it — if your system stays at a size where one team can own it all — you never pay that cost.

---

## The Workflow (copy this)

Use this procedure whenever you are starting a new backend system or refactoring an existing one toward modular structure.

1. **Identify your bounded contexts.** List the major business capabilities. For each, ask: "Does this have its own language, its own set of rules, its own data that it exclusively owns?" Common examples: Orders, Catalog, Billing, Inventory, Notifications, Identity, Shipping. At this step you are doing lightweight Domain-Driven Design — you do not need to go deep, just enough to identify the major seams.

2. **Draw the boundary map.** Sketch (even on paper) which contexts you have and what information flows between them. Which events does Orders publish that Billing cares about? When Billing needs to know a customer's email, does it ask Identity, or does it store it itself? These questions reveal the communication contracts before you write any code.

3. **Create a directory structure that reflects the modules.** For example:
   ```
   src/
     modules/
       orders/
         api/           ← public interface lives here
         domain/        ← internal domain models, business logic
         infrastructure/ ← internal repos, adapters
         index.ts       ← explicit re-export of public surface
       billing/
         api/
         domain/
         infrastructure/
         index.ts
       notifications/
         api/
         domain/
         infrastructure/
         index.ts
     shared-kernel/     ← only tiny shared value types
   ```
   The `api/` folder contains only what other modules may use. Everything else is module-internal.

4. **Define each module's public interface explicitly.** Write out — in code or in a design document — the commands, queries, and events each module exposes. Do this before you implement the internals. This is the "design the door before building the room" discipline.

5. **Add boundary enforcement to your build / CI.** Write lint rules, ArchUnit tests, or use your language's module system to mechanically prevent cross-module imports of internal packages. Run these in CI so violations are caught immediately.

6. **Implement the internals, hiding everything by default.** The rule: internal by default, public only when explicitly promoted. If you are not sure whether something should be public, make it internal first and promote it when there is a real need.

7. **Use in-process events for loose coupling between modules.** When a module does something that other modules might care about, publish a domain event. Let other modules subscribe. The publishing module stays ignorant of its subscribers.

8. **Audit cross-module dependencies regularly.** Every few sprints, run your dependency analysis tool and look at the inter-module import graph. If the graph is getting dense — if Billing has 12 imports from Orders internals — that is a smell worth investigating. Good modular design produces a sparse, intentional dependency graph.

9. **Plan the extraction seam before you need it.** For each module, maintain a note: "To extract this into its own service, I would need to: introduce an HTTP or gRPC client in place of the direct call; add a message broker for the in-process events; promote this schema to its own database." Keeping this list current means extraction is a known project, not an improvised crisis.

---

## Produce the Artifact

Your lesson handle: **Carve a small system (orders, billing, notifications) into modules; for each, write its public interface and name one internal thing the other modules must never reach into directly.**

Walk through it now. Take the following toy system: a user places an order, billing is charged, and a confirmation email is sent. In a naive codebase, all three might be tangled in one service class. Here is how to carve it.

---

### Step 1 — Identify the modules

Three obvious candidates map to three bounded contexts:

- **Orders**: Owns the concept of an order — what was purchased, by whom, at what price, in what state (pending, confirmed, cancelled).
- **Billing**: Owns the concept of payment — charges, invoices, refunds, payment methods, tax calculations.
- **Notifications**: Owns the concept of outgoing communication — email templates, SMS configs, delivery tracking.

---

### Step 2 — Write each module's public interface

**Orders module — public interface**

Commands (things you can ask Orders to do):
```
PlaceOrder(customerId, lineItems, shippingAddress) → OrderId
CancelOrder(orderId, reason) → void
```

Queries (things you can ask Orders to know):
```
GetOrder(orderId) → OrderSummaryDTO
ListOrdersForCustomer(customerId) → OrderSummaryDTO[]
```

Events raised (things Orders announces to whoever is listening):
```
OrderPlaced      { orderId, customerId, lineItems, totalAmount, placedAt }
OrderCancelled   { orderId, customerId, reason, cancelledAt }
OrderConfirmed   { orderId, customerId, confirmedAt }
```

What `OrderPlaced` actually looks like on the in-process event bus:

```json
{
  "eventType": "OrderPlaced",
  "orderId": "ord_8f2a1c",
  "customerId": "cus_4471",
  "lineItems": [{ "sku": "sku-123", "qty": 2, "unitPrice": 29.99 }],
  "totalAmount": 59.98,
  "placedAt": "2026-08-07T14:02:11Z"
}
```

DTOs crossing the boundary:
```
OrderSummaryDTO  { orderId, status, totalAmount, lineItemCount, placedAt }
```

Notice what is **not** on this list: the `Order` entity class itself, the `OrderRepository` interface, the internal `OrderLineItem` value object, the `PricingCalculator` service. Those are all internal. Billing and Notifications will never see them.

---

**Billing module — public interface**

Commands:
```
ChargeForOrder(orderId, customerId, amount, currency) → ChargeId
IssueRefund(chargeId, amount, reason) → RefundId
```

Queries:
```
GetChargeStatus(chargeId) → ChargeStatusDTO
GetInvoice(orderId) → InvoiceDTO
```

Events raised:
```
PaymentSucceeded  { chargeId, orderId, customerId, amount, processedAt }
PaymentFailed     { chargeId, orderId, customerId, failureReason, attemptedAt }
RefundIssued      { refundId, chargeId, amount, issuedAt }
```

DTOs:
```
ChargeStatusDTO  { chargeId, status, amount, processedAt }
InvoiceDTO       { invoiceId, orderId, lineItems, subtotal, tax, total, issuedAt }
```

**Internal thing other modules must never reach into**: The `PaymentGatewayClient` class and anything it touches — the raw gateway API credentials, retry logic, idempotency key generation, gateway-specific error codes. Billing translates all of this into its own vocabulary (ChargeStatusDTO, failure reasons) before anything leaves the module. Orders must never query the payment gateway response directly, even indirectly through a Billing-internal class.

---

**Notifications module — public interface**

Commands:
```
SendOrderConfirmation(orderId, customerId, email) → NotificationId
SendPaymentFailedAlert(orderId, customerId, email, failureReason) → NotificationId
```

Queries:
```
GetNotificationStatus(notificationId) → NotificationStatusDTO
```

Events raised:
```
NotificationSent    { notificationId, channel, recipientEmail, sentAt }
NotificationFailed  { notificationId, channel, failureReason, failedAt }
```

DTOs:
```
NotificationStatusDTO  { notificationId, status, channel, sentAt }
```

**Internal thing other modules must never reach into**: The email template engine — the raw Handlebars (or Jinja, or whatever) template files and the rendering logic. The fact that a confirmation email uses a specific HTML layout with certain variables is entirely an internal concern of Notifications. Other modules pass in data (orderId, customerEmail); Notifications decides how to present it. Orders must never construct an email template or touch the template renderer.

---

### Step 3 — Wire the interactions

Now describe how these three modules talk to each other:

1. A user request arrives at the Orders module. `PlaceOrder` is called.
2. Orders creates the order internally, confirms it is valid, persists it, and publishes `OrderPlaced`.
3. The in-process event bus delivers `OrderPlaced` to two subscribers independently:
   - Billing hears `OrderPlaced`, calls its internal logic to initiate a charge, then publishes either `PaymentSucceeded` or `PaymentFailed`.
   - Notifications does nothing yet — it is waiting for a payment event.
4. When `PaymentSucceeded` is published, Notifications hears it, looks up the customer email (maybe by calling `Orders.GetOrder(orderId)` to get context, or by having received enough data in the event), and calls its own internal template renderer to send the confirmation email.
5. When `PaymentFailed` is published, Notifications sends the failure alert.

At no point does Orders call `billingRepository.findByOrder()`. At no point does Notifications call `emailTemplateEngine.render()` externally. Every cross-module interaction goes through a public API or event.

```mermaid
sequenceDiagram
    participant Client
    participant Orders
    participant Bus as Event Bus
    participant Billing
    participant Notifications

    Client->>Orders: PlaceOrder(customerId, lineItems)
    Orders->>Bus: publish OrderPlaced
    Bus->>Billing: OrderPlaced
    Billing->>Billing: charge card
    Billing->>Bus: publish PaymentSucceeded
    Bus->>Notifications: PaymentSucceeded
    Notifications->>Notifications: render and send email
```

*Each module reacts only to events it subscribes to — no module calls another module's internals directly.*

---

### Step 4 — Self-check

Ask yourself these questions for each module:

- "If I completely rewrite the internals of this module — change the database schema, switch the ORM, restructure the domain model — do the other modules need to change?" If the answer is "only if the public interface changes," you have a good boundary.
- "Could I replace this module's implementation with a stub during testing without touching the other modules?" If yes, the boundary is working.
- "If I were to extract this module into its own service, what would the API surface look like?" It should look almost exactly like the public interface you already defined.

---

## Pitfalls

**1. "I'll just make this one internal class public — it's a tiny exception."**
Every violated boundary started as a tiny exception. The word "just" is the smell. One exception trains the team that boundaries are negotiable, and the next exception is easier to justify.
*Fix:* Treat boundary violations as bugs. Block them in CI with lint rules or ArchUnit tests. If a module genuinely needs something from another module, add it to the public interface deliberately and consciously — not as a backdoor.

**2. Defining the public interface as a dump of all internal classes.**
Some teams add an `api/` folder but put every class in it. The public interface is then as large as the module itself, and the boundary is meaningless.
*Fix:* Start with an empty public interface and add to it only when there is a concrete, justified need. Defaulting to internal forces you to think before exposing.

**3. The anemic public interface — just the data, no behavior.**
The public interface exposes all the DTOs but no commands or queries. Other modules end up fetching the data and doing logic on it themselves, effectively running the billing module's business logic in the orders module.
*Fix:* The public interface must include both behavioral operations (commands, queries) and data shapes. If another module is computing something that "feels like billing," that computation belongs inside Billing, exposed as a query.

**4. Sharing domain entities across modules.**
The `Order` entity gets passed to Billing. Billing starts calling `order.getLineItems()` and `order.getCustomer()`. Now Billing depends on Orders' internal domain model. When the Order entity changes, Billing breaks.
*Fix:* Module boundaries are crossed only with DTOs — plain data containers with no behavior and no identity tied to a module's domain model. Map at the boundary; pass only what the receiver needs.

**5. Letting the shared database become the integration layer.**
One module writes directly to another module's table because it is faster than going through the API.
*Fix:* Treat cross-module database access as strictly as you treat cross-module code access. Use schema-level permissions if your database supports them, and run SQL-analysis lint tools that can detect queries against another module's tables.

**6. Using the modular monolith structure but skipping event-driven internal communication.**
Every module interaction is a synchronous direct call. This creates a dependency graph that is correct on paper but brittle in practice — the call chain is deep, errors propagate across modules, and testing requires wiring up every module together.
*Fix:* Prefer in-process domain events for anything that crosses a module boundary and does not need an immediate return value. Synchronous calls are for queries; events are for reactions.

**7. Never revisiting module boundaries as the domain evolves.**
You carved modules at project start. Two years later the domain has shifted — what was one "orders" context is now two distinct contexts (B2B bulk orders and B2C retail orders), but the code still treats them as one module.
*Fix:* Treat module boundaries as living design decisions. Schedule a periodic review of the module map — every quarter or so — and be willing to split or merge modules as the domain clarifies.

**8. Confusing the modular monolith with the end state.**
Treating the modular monolith as permanent regardless of scaling signals.
*Fix:* Track the signals that indicate a module is ready to be extracted: the module is owned by a distinct team, it has a dramatically different scaling profile from the rest of the system, it needs a different deployment cadence. The modular monolith is the right home until those signals appear. When they do, the extraction is the right move.

---

## Terms Used

- **Modular monolith**: A single deployable application internally divided into modules with enforced boundaries between them. Each module has a public interface and hidden internals; communication happens through those interfaces or via in-process events.

- **Module**: A cohesive cluster of code organized around a single bounded context. Contains its own domain models, business logic, infrastructure adapters, and a deliberate public interface.

- **Bounded context**: A slice of a business domain with its own language, rules, and data ownership. Borrowed from Domain-Driven Design. One module typically implements one bounded context.

- **Public interface (of a module)**: The narrow, deliberate surface through which other modules may interact — commands, queries, events, and DTOs. Everything not on this surface is internal.

- **Hidden internals**: All code, data structures, and database schemas inside a module that are not part of its public interface. Other modules must not access these directly.

- **Enforced boundary**: A boundary backed by the build system, language visibility rules, or automated tests — not just convention or documentation. Violations cause the build to fail.

- **ArchUnit**: A Java library that lets you write architectural rules as unit tests, e.g., "package A may not depend on package B." Similar tools exist for other languages (Deptrac for PHP, Dependency Cruiser for JavaScript/TypeScript, py-dep-audit for Python).

- **In-process event bus**: A publish-subscribe mechanism that lives inside the process. Publishers raise domain events; subscribers handle them. No external message broker involved. Provides loose coupling without network overhead; lacks durability.

- **DTO (Data Transfer Object)**: A plain data container — no business logic, no identity tied to a domain model — used to carry information across a boundary. The shape of data that crosses a module boundary should be a DTO, not a domain entity.

- **Shared kernel**: A tiny library of pure value types shared between two modules. Kept deliberately small and stable. Growing the shared kernel is a warning sign.

- **Schema-per-module**: A database organization where each module's tables are grouped under a named schema or a consistent naming prefix, with application-level enforcement that a module only reads and writes its own tables.

- **Big Ball of Mud**: An architectural anti-pattern describing a codebase with no meaningful structure — any code can depend on any other code, boundaries exist only in comments (if at all). The natural trajectory of a codebase that starts without architectural discipline.

- **Domain event**: A record of something meaningful that happened within a module's domain — "OrderPlaced", "PaymentFailed". Events are past-tense, immutable facts. They are the primary mechanism of loose coupling between modules.

- **Command**: A request to a module to perform an action that changes state. May succeed or fail. Returns either a result or nothing. Commands are part of a module's public interface.

- **Query**: A request to a module to return information without changing state. Pure read; no side effects. Queries are part of a module's public interface.

---

## Going Deeper

**Before you move to the next rung, practice these:**

- Take an existing codebase — your own or an open-source project — and audit it for module structure. Draw the actual dependency graph (many IDEs and tools like Dependency Cruiser or ArchUnit reports can generate one). Count the cross-feature imports. How many of them bypass what would be a clean boundary?

- Write at least one boundary-enforcement test. In whichever language you prefer, write a test that asserts "no class in module A depends on any non-API class in module B" and make it fail by introducing a violation, then fix it.

- Design the public interface for a module you know well before looking at how it is currently implemented. Compare your designed interface to what actually leaks out of the code. The gap between the two is your technical debt.

- Read Martin Fowler's article "MonolithFirst" (martinfowler.com) and Sam Newman's chapter on migrating monoliths in *Building Microservices*. Both argue for exactly the approach this lesson teaches: get your domain boundaries right inside a monolith before attempting the network hop.

- Study a real modular monolith in the wild. Shopify's Rails monolith, which uses Rails Engines as modules, is well-documented in their engineering blog. The Ruby/Rails concepts are transferable — the boundary discipline is language-agnostic.

**The bridge to L06:**

Everything you have built in this lesson — deliberate public interfaces, hidden internals, in-process events, schema-per-module — is preparation for a specific future operation: the lift-and-shift of one module out of the process and into its own service.

When you do that, the public interface becomes an HTTP or gRPC contract. The in-process event bus becomes a message broker — Kafka, RabbitMQ, or a cloud equivalent. The schema-per-module becomes a database-per-service. The DTO that crossed an in-process function call boundary starts crossing the wire as JSON or Protobuf.

If your boundaries are clean, this is engineering work — maybe a few weeks per module. If your boundaries are muddy, this is archaeology, and it can take months of untangling before you can even start the extraction.

L06 takes you into that world: Service-Oriented Architecture and Microservices. You will see what happens when modules become processes — the capabilities you gain, the new failure modes you must manage, and the concrete signals that tell you the modular monolith is no longer enough. The vocabulary you built here — public interface, bounded context, domain event — carries over directly. You are not starting over; you are turning up the dial.
