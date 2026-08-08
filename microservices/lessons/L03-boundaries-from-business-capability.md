# Lesson 3 — Boundaries From Business Capability

> **The seam you draw is the system you get**: cut services along business capabilities and bounded contexts, and every future change lands in one service; cut along technical layers, and every future change touches all of them.

**Tier:** Novice  ·  **Lesson handle:** A context map for a sample domain — 3–6 bounded contexts named by capability, a ubiquitous-language note per context, the relationships between them, and a flagged uncertain boundary with the user action that would expose it.

---

## Intuition

Picture a professional kitchen at a busy restaurant. The kitchen is divided into stations: the grill station, the cold-prep and salad station, the pastry station, the sauce station. Each station is staffed by cooks who own their work end to end. The grill station takes in a raw protein and produces a plated, cooked protein. The pastry station takes in raw ingredients and produces desserts. When a ticket comes in for a steak dinner with a side salad and a chocolate tart, each station works on its part simultaneously and independently. The expediter assembles the final plate. No station needs to reach into another station's workspace to get its work done.

Now imagine an alternative kitchen organized by tool type instead of by output. There is a Knife Room where all cutting happens, a Pan Room where all frying and sautéing happens, a Bowl Room where all mixing happens. To prepare a single salad, a cook must walk to the Knife Room to chop vegetables, then carry the vegetables to the Bowl Room to dress them, then walk back to the Knife Room to cut the garnish, then back to the Bowl Room again. Nothing owns a dish end to end. The rooms are optimized for tool consolidation, not for producing food. Every ticket requires a choreographed march through the whole kitchen.

This is precisely the difference between services cut by business capability and services cut by technical layer. The Kitchen organized by station is high cohesion, low coupling: each station owns its domain completely. The kitchen organized by tool type has low cohesion and high coupling: every output requires coordination across every room, and changing the way salads are made requires you to negotiate with the Knife Room, the Bowl Room, and whoever manages the refrigerators.

When teams build a "database service," a "business logic service," and a "UI service," they have built the Knife Room, Pan Room, and Bowl Room. And they pay for it with every single feature.

---

## What's Actually Happening

### The layer-based anti-pattern and why it guarantees lockstep change

The most natural decomposition for a developer who thinks in terms of the tech stack is to split along technical concerns: the persistence layer, the application layer, the presentation layer. It feels principled. It matches the architecture diagrams we drew in school. But it produces a failure mode that is almost mathematically guaranteed.

Consider a feature request: "When an order is placed, deduct the item from inventory and send the customer a confirmation email." In a layer-cut system, this change touches the database service (add the order row, decrement the stock row, log the email event), the logic service (add the orchestration that calls those writes and decides when to send the email), and possibly the UI service (expose the confirmation). You cannot ship this feature without coordinating a deploy across all three services simultaneously. That coordination cost is not a one-time price. It is the permanent price of every feature, forever, because every business capability inevitably involves all three layers.

This is what is meant by "lockstep change." The services cannot be deployed independently because they are not independently capable. They are fragments of capability, not complete capabilities. The technical seam guarantees coupling because business capabilities naturally span all layers.

### Business capability as the correct cut

A business capability is a thing the business does — something that has meaning to a non-technical stakeholder. Order management is a business capability. Inventory tracking is a business capability. Billing and payments is a business capability. Notification delivery is a business capability.

Each capability naturally owns its full stack: its data, its logic, its interface. The Order Management service knows everything about orders — it persists them, enforces their rules, and exposes them. It does not ask permission from a "database service" to write a row. It writes its own rows to its own data store. This is the key insight: when you align a service with a capability, the service naturally wants to own all of the layers within its domain. The layers become internal implementation details, not service boundaries.

When you think of the system this way, the feature "when an order is placed, deduct inventory and send email" becomes: the Order Management service records the order and publishes an event; the Inventory service listens for that event and decrements its count; the Notification service listens and sends the email. Order Management did not need a simultaneous deploy of two other services. It did its job. The other services reacted. Each service is independently deployable because each owns one complete capability.

### Bounded context: where a word means exactly one thing

Business capabilities give you the gross cut. Bounded contexts from Domain-Driven Design (DDD) give you the precise intellectual tool for drawing the seam.

A bounded context is a region of your system — a region of your codebase, your team's responsibility, your data model — inside which every term in your domain language has a single, unambiguous meaning. The word "customer" inside your Billing context means a legal entity with a payment method, a billing address, and a credit status. The word "customer" inside your Support context means a person with a communication history, a timezone, a satisfaction score. These are not the same thing. They happen to refer to the same human being in the world, but inside each context they carry completely different data, different rules, and different behaviors.

If you model a single "Customer" entity that tries to satisfy both contexts, you get an object that is simultaneously too big (carries fields irrelevant to each context) and fragile (a billing rule change forces a redeploy of everything that touches Customer). The bounded context says: define "customer" once inside Billing, define "customer" once inside Support, and let them be different. The contexts are allowed to contain different models of the same real-world concept because they have different concerns.

```typescript
// Billing context — same real-world person, different shape
interface Customer {
  customerId: string;
  paymentMethodId: string;
  billingAddress: Address;
  creditStatus: "good" | "delinquent";
}

// Support context
interface Customer {
  customerId: string;
  ticketHistory: TicketRef[];
  timezone: string;
  satisfactionScore: number;
}
```
*Same `customerId`, two unrelated shapes — each context only carries what it actually needs.*

This matters for service boundaries because bounded contexts are natural service boundaries. A bounded context already has the property of high cohesion (every concept inside it is coherent with every other concept inside it) and low coupling (concepts outside the context are represented by simplified translation objects, not by direct references to the foreign model). Drawing a service boundary around a bounded context is often the right first move.

### Ubiquitous language as the seam-finder

How do you know where one bounded context ends and another begins? Listen for language shifts.

Ubiquitous language is the shared vocabulary that the development team and the domain experts use within a bounded context. It is the language of the code: class names, method names, field names, event names all use the same words the business uses. When you are talking with a product manager about the Order Management context, the words "order," "line item," "fulfillment status," and "shipping address" flow naturally and mean the same thing to everyone in the room.

Now walk over to the billing team and listen to how they talk. They say "invoice," "line item," "payment status," "billing address." The words are different. "Line item" might even look the same but mean something subtly different — a billing line item has a tax code and a payment terms modifier, while a fulfillment line item has a warehouse SKU and a pick priority.

The language shift is the seam. When you notice that the same concept starts carrying different names and different rules in different parts of the business conversation, you have found a boundary. Code that tries to unify these concepts under a single canonical model is fighting the domain. A service boundary at the language shift stops the fight.

A practical way to do this: sit in on cross-team meetings, especially handoffs. The moment someone says "oh, when you say X, you mean the billing X, not the fulfillment X" — draw a line there.

### The cohesion/coupling heuristic

Two complementary forces tell you when a boundary is right:

**High cohesion inside** means that the code, data, and concepts inside a service belong together. They change together. They are owned by the same team. They speak the same language. When you add a feature inside this service, the work stays mostly inside this service. You are not constantly reaching out to other services to make the change complete.

**Low coupling across** means that services communicate through stable, intentional interfaces. One service does not know about the internals of another. It calls an API or consumes an event and trusts the published contract. When the internals of Service A change, Service B does not notice, because B only depends on A's contract, not its implementation.

The useful mental test: if you need to change how orders are taxed, how many services do you need to touch? If the answer is one — the Billing or Order Management service — your boundaries are probably right. If the answer is four, your boundaries are almost certainly wrong.

### The strongest wrong-boundary signal: the synchronous chain

There is one signal that should make you stop, back up, and reconsider your boundaries more urgently than any other: a single user action that requires a synchronous chain through three or more services.

A user clicks "Place Order." Your frontend calls the Order service. The Order service synchronously calls the Inventory service to check stock. The Inventory service synchronously calls the Pricing service to confirm the price. The Pricing service synchronously calls the Discount service to apply any active promotions.

Each hop adds latency. Each hop adds a failure mode. But more importantly, this chain is telling you something about your boundaries: these services are not independently capable. They are fragments of the "place order" capability, carved up in a way that forces them to work together synchronously to complete a single logical operation. That is almost the definition of wrong boundaries.

```mermaid
sequenceDiagram
    participant UI as Client
    participant Order as OrderService
    participant Inv as InventoryService
    participant Price as PricingService
    participant Disc as DiscountService
    UI->>Order: Place Order
    Order->>Inv: Check stock
    Inv->>Price: Confirm price
    Price->>Disc: Apply promotions
    Disc-->>Price: discounted price
    Price-->>Inv: confirmed price
    Inv-->>Order: stock confirmed
    Order-->>UI: Order placed
```
*A single user action forced through four synchronous hops — the strongest signal these boundaries were cut wrong.*

The right response is not to optimize the chain. The right response is to ask: should some of these services be merged into one? Or should the communication be made asynchronous so the chain is not a blocking path? In Rung 5 we will look at sync vs async in depth, but even at this rung the diagnostic is clear: a three-service synchronous chain for one user action is a smell that something was cut wrong.

### Context map relationships

Once you have drawn your bounded contexts, you need to describe how they relate to each other. A context map is a diagram (or even just a list) that documents those relationships. Three relationships are worth knowing at this level:

**Shared kernel.** Two teams agree to share a small, explicitly defined piece of their domain model. This is a deliberate coupling: both teams own the shared piece, both must agree before changing it. It reduces translation work but creates coordination overhead. Use it sparingly and only when the overlap is genuinely small and stable.

**Customer/supplier.** The downstream context (the customer) depends on the upstream context (the supplier). The supplier publishes a contract; the customer consumes it. The supplier has the power and the responsibility to not break the customer. This is the most common relationship in practice: the Order service is a customer of the Inventory service, consuming its API to check availability.

**Anticorruption layer.** When a downstream context needs to integrate with an upstream context whose model is messy, legacy, or badly aligned with the downstream's language, the downstream builds a translation layer — an anticorruption layer (ACL) — that converts the upstream's concepts into the downstream's language before letting any of that data into its own model. The ACL prevents the upstream's model from "leaking" into and corrupting the downstream's clean model. If you are integrating with an external payments provider whose API uses concept names that clash with your own domain language, the ACL translates at the boundary.

### The coarseness spectrum: start coarse, split later

One of the most consequential decisions you will make early in a microservices decomposition is how fine-grained to cut. The temptation is to cut finely — small services feel clean, focused, and micro. But fine-grained cuts made too early are one of the most common and painful mistakes in the field.

Think of the spectrum as going from "coarse" (a few large services, each owning a substantial capability) to "fine" (many small services, each owning a narrow operation). The right starting point is almost always coarser than your instincts suggest.

Here is why: splitting is easy, merging is hard. If you start with an Order Management service and later realize it is too large, you can extract a Fulfillment service from it with a well-defined event stream and a clear data ownership split. The split is a deliberate refactor with a clear seam to cut along. But if you start with seventeen fine-grained services and discover that five of them always change together, always deploy together, and are always in each other's synchronous call paths, merging them back together requires dismantling contracts, migrating data stores, and re-orchestrating teams. The operational cost of that merge is enormous.

The coarseness spectrum also interacts with team size. Conway's Law — the observation that organizations produce systems that mirror their communication structures — tells you that the right granularity of services is roughly the right granularity of teams. If you have four engineers who all know the whole domain, you probably want two or three services, not twelve. If you have twelve engineers split into four independent teams each owning a capability, four or five services starts to make sense. Fine-grained services require fine-grained independent teams to maintain them without coordination overhead eating all your gains.

The practical advice: start with contexts that correspond to organizational capabilities as they exist today. You can always split a service when a team grows and a seam becomes clear. The seam will be obvious when it arrives because the language will have shifted and two sub-teams will already be arguing over the model.

### Event-storming-lite: finding capabilities by following the verbs

Event storming is a facilitated workshop technique where you map out a domain by writing down domain events on sticky notes — things that have happened, expressed in past tense — and then organizing them by the business flows they belong to. It is a rich, full-day process when done thoroughly.

A lighter version is enough to find service seams. The idea: gather everyone who understands the business and ask them to describe what happens in the system, told as a series of events in past tense. "Order was placed." "Payment was confirmed." "Inventory was decremented." "Shipment was dispatched." "Customer was notified." Write each one down. Then look for natural groupings: which events are owned by the same team? Which events are triggered by the same actor? Which events speak the same language?

The clusters that emerge — the groups of events that share ownership, share language, and share a natural lifecycle — are candidate bounded contexts. The places where you have to translate a concept as it moves from one cluster to another — where "order" becomes "invoice," where "customer" becomes "recipient" — are candidate seam locations.

You do not need to be exhaustive. Even a thirty-minute whiteboard session using this approach will surface more boundary insight than hours of architectural theorizing from first principles.

---

## The Workflow (copy this)

Use this process when you are decomposing a new domain or re-evaluating existing service boundaries.

1. **Gather the domain experts.** This means product managers, domain experts, and at minimum one engineer who has worked in each area. The goal is to capture the real language of the business, not the language of the code.

2. **Run an event-storming-lite session.** Ask participants to narrate what the system does as a sequence of past-tense events. Write each event on a card or sticky note. Do not debate structure yet — just get the events on the table. Aim for 20–40 events for a medium-complexity domain.

3. **Look for language shifts.** Go through the events and mark every place where the same real-world concept is described with a different word, or where the same word is used but seems to carry different meaning in different parts of the flow. Circle these moments. They are your candidate seams.

4. **Group events into clusters by ownership and language.** Physically move the event cards into groups where the language is consistent and the ownership is clear. Each group is a candidate bounded context. Name each cluster with a business capability noun: "Order Management," "Inventory," "Billing," "Notifications," not "Service A."

5. **Write a ubiquitous language note for each context.** For each cluster, list three to five key terms and their precise meanings within that context. "Customer in Billing: a legal entity with a payment method and a credit status." This is a one-paragraph note, not a full glossary. It exists to make implicit language differences explicit.

6. **Draw the relationships.** Between each pair of contexts that communicate, label the relationship: customer/supplier, shared kernel, or anticorruption layer. Note which direction the dependency flows — which context depends on which.

7. **Flag uncertain boundaries.** Identify any seam you are not confident about. For each uncertain boundary, name the specific user action or workflow that crosses it and ask: "Does this workflow require a synchronous chain across both sides of this boundary?" If yes, that is your evidence to either merge the contexts or redesign the communication to be asynchronous.

8. **Sanity-check granularity.** Count your contexts. If you have more than one context per engineer on your team, you are probably too fine. If you have fewer contexts than you have genuinely independent teams, check whether a large context is hiding two distinct capabilities that should be separated.

9. **Document the context map.** Produce the artifact below.

---

## Produce the Artifact

A context map for a sample e-commerce domain. Fill in the bracketed sections with your actual domain terms.

```
# Context Map — [Your Domain]
# Produced by: [team / date]
# Domain overview: [one sentence describing the business]

---

## Bounded Contexts

### 1. Order Management
**Capability:** Capturing, validating, and tracking customer orders from placement through fulfillment handoff.
**Ubiquitous language:**
- Order: a confirmed customer intent to purchase specific items at specific prices
- Line item: a single SKU with quantity and agreed price within an order
- Fulfillment status: the lifecycle stage of the order (PLACED, CONFIRMED, PICKING, SHIPPED, DELIVERED)
- Shipping address: the delivery destination attached to this order

### 2. Inventory
**Capability:** Tracking stock levels, reservations, and warehouse locations for all SKUs.
**Ubiquitous language:**
- Stock unit (SKU): a physical product variant tracked by count
- Available quantity: units on hand minus reserved units
- Reservation: a hold placed on quantity by a pending order, not yet deducted
- Warehouse location: physical bin/shelf address for a SKU

### 3. Billing
**Capability:** Generating invoices, processing payments, managing refunds.
**Ubiquitous language:**
- Customer: a legal billing entity with a payment method and billing address (NOT the same as a shopper in Order Management)
- Invoice: a legal document representing the financial obligation for an order
- Payment: a recorded financial transaction against an invoice
- Credit note: a negative invoice issued on a refund

### 4. Notifications
**Capability:** Delivering transactional messages (email, SMS, push) to end users on behalf of other contexts.
**Ubiquitous language:**
- Recipient: a contact handle (email, phone, device token) — Notifications does not know about "customers" or "orders" at all
- Template: a parameterized message definition
- Delivery attempt: one send operation with a recorded outcome

### 5. [Optional: add your 5th context here]
**Capability:** [...]
**Ubiquitous language:** [...]

---

## Relationships

| Upstream (Supplier)  | Downstream (Customer)   | Relationship Type     | Notes                                                       |
|----------------------|-------------------------|-----------------------|-------------------------------------------------------------|
| Inventory            | Order Management        | Customer / Supplier   | Order Management checks availability before confirming      |
| Order Management     | Billing                 | Customer / Supplier   | Billing creates invoice when order is confirmed             |
| Order Management     | Notifications           | Customer / Supplier   | Notifications sends confirmation email on order placed      |
| Billing              | Notifications           | Customer / Supplier   | Notifications sends payment receipt on payment confirmed    |
| [External Payments]  | Billing                 | Anticorruption Layer  | Billing translates provider's PaymentIntent into its own Payment model |

---

## Uncertain Boundaries

### Uncertain: Order Management ↔ Inventory (reservation timing)
**What is unclear:** Should Inventory own the reservation lifecycle, or should Order Management own it and merely instruct Inventory to decrement?
**User action that will expose it:** A customer places an order and the item sells out between placement and payment confirmation — which context decides whether the order proceeds?
**Test to run:** Trace the synchronous call path for this scenario. If it requires three hops, the boundary is wrong or the interaction needs to be redesigned as asynchronous.
**Decision gate:** Review when inventory contention becomes a real operational problem — not before.

---

## Anti-patterns flagged

- [ ] Any service currently named after a noun that is not a capability (e.g., "UserService", "ProductService")
- [ ] Any synchronous call chain longer than 2 hops for a single user action
- [ ] Any context whose "ubiquitous language" note re-uses terms from another context with no translation comment
```

---

## Pitfalls

**Pitfall 1: The Entity Service — "We have a User Service and everything depends on it"**

The tell: Your team names a service after a core domain entity ("User Service," "Product Service," "Order Service") and then every other service calls it constantly. The User Service becomes a synchronous dependency for authentication, profile lookup, permission checks, and notification preferences — all in one.

Fix: Ask what capability owns each of these concerns. Authentication is a security capability. Profile management is a user-settings capability. Notification preferences belong in the Notifications context. The "User Service" is not a capability; it is an entity in disguise. Break it apart by asking "what does this service *do* for the business?" not "what does it *store*?"

**Pitfall 2: Splitting by noun rather than capability**

The tell: You have a "Product Service" that handles catalog display, a "Pricing Service" that computes prices, and an "Inventory Service" that tracks stock — but every single product page load requires synchronous calls to all three. You have split the "browse the catalog" capability into three fragments.

Fix: Consider whether catalog browsing, pricing, and inventory availability belong together in a single "Catalog" bounded context, even if they eventually split when the team grows. The test is: does completing the primary user action (displaying a product page) require reaching outside this context? If yes, the context may be too narrow.

**Pitfall 3: Ignoring the language shift**

The tell: You have a "Customer" model that is shared across five services. It has 47 fields. Billing needs tax IDs and payment methods. Support needs ticket history and sentiment scores. Shipping needs delivery preferences and address validation flags. Every team argues about which fields belong in Customer and the model grows without bound.

Fix: Let the language shift guide you. "Customer" in Billing is a billing entity. "Customer" in Support is a support subject. "Customer" in Shipping is a recipient. Define each one separately in its own bounded context. They will share an identifier (the same customer ID) but not a model. Translation happens at the boundary, not inside a mega-entity.

**Pitfall 4: Too-fine boundaries that create chatty chains**

The tell: You have a "CreateOrder" service, a "ValidateOrder" service, a "PriceOrder" service, and a "ConfirmOrder" service. These were cut along the steps of the order workflow, each step in its own service. To place an order, the request passes through all four in sequence, synchronously.

Fix: Step-of-a-workflow is not a capability. The whole workflow is the capability. Order Management owns the entire lifecycle of an order from placement through handoff. The steps are internal — methods, not services. Merge them. Split again only if a genuine team and language boundary emerges later.

**Pitfall 5: Skipping the context map and going straight to code**

The tell: The team spends two weeks building services without drawing the relationships, and then discovers that two services are talking to each other in circular ways — Service A calls Service B, which calls Service A in a different flow. No one drew this out before coding.

Fix: The context map is a thirty-minute whiteboard exercise, not a weeks-long architecture astronaut project. Draw it first, even roughly. The act of drawing it forces the questions that will save you from circular dependencies: "Why does Billing need to call Order Management? Shouldn't it just consume an event?" That question, asked before coding, costs thirty seconds. Asked after two weeks of implementation, it costs two weeks of rework.

**Pitfall 6: Treating the context map as permanent**

The tell: The team draws the context map at the start of the project and treats it as fixed. Six months later, the Notifications context has grown to include personalization logic, A/B testing, and campaign management. It is now owning a business capability (marketing) that is distinct from transactional messaging, but no one re-examines the boundary.

Fix: The context map is a living document. Review it when a context's team grows significantly, when a context starts owning concepts from a clearly different part of the business conversation, or when a new capability emerges. The map should be updated at least at each major product milestone.

---

## Terms Used

- **Bounded context:** A region of the system — code, data, and team — inside which every domain term has a single, unambiguous meaning. The natural unit of decomposition in Domain-Driven Design.

- **Business capability:** A thing the business does that has value and meaning to non-technical stakeholders. The correct unit for naming and sizing a microservice.

- **Cohesion:** The degree to which the elements inside a service belong together and change together. High cohesion means a service owns one complete capability.

- **Context map:** A document or diagram that names each bounded context and describes the relationships between them, including which direction dependencies flow.

- **Conway's Law:** The observation that organizations design systems that mirror their communication structures. A useful constraint: the right granularity of services roughly matches the right granularity of teams.

- **Coupling:** The degree to which one service depends on the internals of another. Low coupling means services depend only on each other's published contracts, not their implementations.

- **Anticorruption layer (ACL):** A translation layer built by a downstream bounded context to convert an upstream context's model into its own language, preventing the upstream model from leaking into and distorting the downstream model.

- **Domain-driven design (DDD):** A software design approach centered on building a model of the domain in close collaboration with domain experts, using the domain's language as the language of the code.

- **Independently deployable:** The property of a service that can be built, tested, and released without requiring simultaneous deployment of any other service.

- **Service boundary:** The explicit interface — API, event contract, or both — that defines what a service exposes and what it keeps private.

- **Shared kernel:** A context map relationship in which two bounded contexts share a small, explicitly agreed-upon piece of their domain model, with both teams responsible for maintaining it.

- **Customer/supplier (context map relationship):** A relationship in which a downstream context (customer) consumes the API or events published by an upstream context (supplier).

- **Ubiquitous language:** The shared vocabulary used by developers and domain experts within a bounded context, reflected directly in the names of code entities, methods, events, and fields.

- **Microservice:** An independently deployable unit of software that owns a single bounded business capability, including its own data storage, and communicates with other services only through published interfaces.

- **Distributed monolith:** A system deployed as multiple services that are so tightly coupled — through shared databases, synchronous chains, or shared code — that they cannot be deployed independently, combining the operational complexity of microservices with none of the organizational benefits.

---

## Going Deeper

**Read:**
- Eric Evans, *Domain-Driven Design* (2003) — Chapters 2–4 on the ubiquitous language, and Chapter 14 on bounded contexts and context maps. These are the source concepts for everything in this lesson.
- Vaughn Vernon, *Implementing Domain-Driven Design* — More practical and example-driven than Evans; the context maps chapter is particularly concrete.
- Alberto Brandolini's writing on Event Storming — the originator of the technique; his material explains how to run the full workshop, not just the lite version used here.

**Practice:**
- Take a domain you already know well — your day job, a side project, a hobby — and run a twenty-minute event-storming-lite session with yourself. Write ten to twenty past-tense events. Group them. Name the groups. See if a language shift appears.
- Draw a context map for a system you have worked on. Identify one boundary that was drawn wrong by the criteria in this lesson. What would the correct boundary have been? What would have been different about the codebase?

**Bridge to Rung 4:**
This lesson established *where* to draw the boundary — along capability and language. The next lesson asks what happens inside that boundary: who owns the data? The answer is that each bounded context owns its own data store exclusively and exposes that data only through its public interface. Once you have named your contexts, the question becomes: what does it mean that Billing has its own database, Order Management has its own database, and neither can see the other's? Rung 4 is the data ownership story — and the cautionary tale of what happens when teams share a database across context boundaries and slide back into a distributed monolith.
