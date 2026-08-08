# Lesson 4 — Aggregates and Invariants

> **The smallest defensible fortress**: An aggregate is the line you draw around a cluster of data so that one business rule is guaranteed to hold, no matter what else is happening in the system at the same time.

**Tier:** Novice  ·  **Lesson handle:** Proposed aggregate boundaries for a domain with 3+ interacting rules: each aggregate and its root, the one invariant each protects, a reference-by-identity example, and one deliberately-accepted eventual-consistency boundary with its safety justification.

---

## Intuition

Imagine a shopping cart at a grocery store. You fill it with items, push it to the register, and check out. The cashier rings everything up as one transaction — all items together, total calculated, payment taken, receipt printed. The store does not let you "half-check-out." You cannot pay for the milk and the bread while leaving the eggs pending. The cart is the unit. Either the whole thing completes or none of it does.

Now imagine trying to do the checkout differently. You bring each item to the register separately, pay for it, and come back for the next one. Suddenly there are problems. Another customer could grab your eggs while you are paying for the milk. The store's inventory could count the eggs as sold before you actually pay for them. A power outage between your first and second trip leaves the system in a half-paid, half-unpaid state that nobody knows how to resolve.

The cart is not just a convenient bag. It is a consistency boundary. Inside it, rules hold: the total always equals the sum of the items, discounts are applied to the whole order, and either everything is purchased or nothing is. The moment you stop treating the cart as a unit, those rules become impossible to enforce reliably.

An aggregate in Domain-Driven Design is exactly this: a cluster of related objects that the system treats as one unit when it comes to enforcing a specific business rule. The cashier, in this analogy, is the aggregate root — the single point of contact you must go through to interact with the cart. You do not reach into the cart and modify items directly while the cashier is ringing you up. Everything goes through the cashier, because the cashier is the one who can ensure the total stays consistent while changes are being made.

This analogy carries further than you might expect, and we will use it throughout the lesson.

---

## What's actually happening

### The problem aggregates solve

Start with a question: where does the rule "an order's total must always equal the sum of its line items" live, and what enforces it?

In a naive design, Order has a `total` field and a collection of `LineItem` objects each with a `price` and `quantity`. The rule is obvious, but where is it enforced? Maybe there is a service method `addLineItem()` that adds the item and recalculates the total. But what stops another piece of code from updating `total` directly without touching the line items? What stops two concurrent requests — one adding a line item, one applying a discount — from both reading the original total, both computing their change independently, and the last write winning? You end up with a total that does not match the items. The invariant has been violated.

An invariant is a rule that must always be true. Not "should usually be true" or "will be true if we're careful." Always, by construction. The database row, the in-memory object, the API response — no matter when you look, the invariant holds.

The aggregate is the mechanism that makes "always" possible. By designating a cluster of objects as a single unit with a single root, you create a gate. All writes to any object inside the cluster must pass through the root. The root is the only thing that can decide whether a requested change preserves the invariant. If the change would violate it, the root refuses. If it would not, the root applies it atomically — meaning the entire cluster changes together, as one database transaction.

That is the full concept, compressed: an aggregate is a cluster of entities and value objects treated as one unit for the purpose of enforcing one business invariant, accessed exclusively through its root, persisted atomically.

### The aggregate root's job

The aggregate root is not just a label. It is a responsibility. The root is the only object in the cluster that code outside the cluster is allowed to hold a reference to. External code calls methods on the root. The root changes its own state and the state of its children. The root never hands out raw references to its internal objects — if it did, those callers could modify internals without the root's knowledge, bypassing the invariant check.

In an `Order` aggregate, `Order` is the root. `LineItem` objects are inside the aggregate. External code can call `order.addItem(product, quantity)` or `order.applyDiscount(coupon)`. What external code cannot do is call `lineItem.setPrice(newPrice)` directly, because that bypasses the order's ability to recompute the total. The line items are implementation details of the order's consistency boundary. They are not public-facing domain objects.

This sounds strict, and it is. The payoff is that the root can look at any change request, verify whether it would violate the invariant, and reject it with a domain error if it would. The root is the single place where "can this change happen?" is answered. There is no scattered defensive checking. There is one gate.

```mermaid
classDiagram
    class Order {
        +OrderId id
        +CustomerId customerId
        -LineItem[] items
        +addItem(product, quantity)
        +applyDiscount(coupon)
    }
    class LineItem {
        +ProductId productId
        +int quantity
        +Money unitPrice
    }
    Order "1" *-- "many" LineItem : cluster member, no repository of its own
```
*The aggregate boundary: `Order` is the only object external code may hold a reference to; `LineItem` is internal, and `CustomerId` crosses the boundary as an identity, not an object.*

```typescript
class Order {
  private items: LineItem[] = [];
  constructor(readonly id: OrderId, readonly customerId: CustomerId) {}

  addItem(productId: ProductId, quantity: number, unitPrice: Money) {
    this.items.push(new LineItem(productId, quantity, unitPrice));
    // total is derived, never set directly — the invariant can't be bypassed
  }

  get total(): Money {
    return this.items.reduce((sum, i) => sum.add(i.unitPrice.multiply(i.quantity)), Money.of(0, "USD"));
  }
}
```
*`customerId`, not a `Customer` object — the order references its customer by identity, so saving an order never risks saving someone else's aggregate.*

### Invariants: the reason the cluster exists

An aggregate does not exist because a group of tables seems related. It exists because there is a specific invariant that requires those objects to be consistent with each other at the same moment in time.

Ask yourself: what rule requires that these objects be in sync? If you cannot name a concrete rule, you probably do not have a reason to put those objects in the same aggregate. "They seem related" is not a reason. "The order's total must always match its line items" is a reason. "A reservation's seat count must never exceed the event's capacity" is a reason. "A bank account's balance must reflect every posted transaction" is a reason.

Each of those rules names a specific invariant and implies a specific cluster of objects. The order and its line items. The reservation and its seat count (though perhaps not the event itself — we will return to that). The account and its transactions.

One aggregate, one invariant is an oversimplification, but it is a useful starting heuristic. If you find yourself cramming multiple unrelated invariants into one aggregate because they share some data, consider whether you actually have two aggregates that both need a piece of shared data. The answer is usually: make both aggregates small, have each enforce its own invariant, and accept that consistency between them is eventual rather than immediate.

### The cardinal rule: design aggregates small

This is the single most important piece of tactical DDD advice, and it is ignored constantly. The natural instinct when designing a system is to think in terms of rich, interconnected objects. A customer has orders, which have line items, which reference products, which belong to categories. Why not model this as one big cluster?

Because that cluster would have to be loaded, locked, and saved as one unit for every write operation anywhere inside it. Add a line item to an order: lock the customer. Apply a discount: lock the customer. Update the customer's email address: lock all their orders. The bigger the aggregate, the larger the serialization bottleneck. In a system with any meaningful concurrency, giant aggregates become the source of contention, deadlocks, and timeouts.

More subtly: a giant aggregate implies a giant invariant. What is the rule that requires a customer, all their orders, all the line items in those orders, and all the products referenced by those items to always be consistent with each other as one atomic unit? In most real business domains, there is no such rule. You have invented coupling that does not reflect the business, and you are paying for it with every write.

The discipline is to find the smallest cluster of objects that an invariant actually requires to be consistent together. An order and its line items — yes, the total calculation requires that. The order and the customer — no, there is no invariant that requires an order and its customer to change together. The order holds the customer's ID. If the customer updates their address, the order does not need to be locked. The order already captured the shipping address it needs.

### Reference other aggregates by identity, not by object pointer

When aggregate A needs to refer to aggregate B, it should hold B's identifier — a plain value like a UUID or a numeric ID — not a direct object reference to B's root. This is the reference-by-identity principle.

In code, this means `Order` has a `customerId: CustomerId` field, not a `customer: Customer` field. When you load an order from the database, you get the order and its line items. You do not automatically get the full customer object. If you need customer data to process a request, you load the customer separately, through its own repository.

Why does this matter? Several reasons.

First, it enforces the aggregate boundary. If `Order` holds a direct reference to `Customer`, it is tempting (and technically possible) for code inside the order to call `this.customer.someMethod()`, which mutates the customer. Now you have one transaction that is trying to save both the order and the customer atomically. You have accidentally expanded your transaction boundary.

Second, it prevents the "loading the world" problem. Eager loading a direct object reference means loading the entire referenced aggregate every time. That customer might have hundreds of orders of their own. Reference-by-identity means you load exactly what you need for a given operation.

Third, it makes the aggregate's boundary visible and honest. When you see `customerId: CustomerId` in the order's definition, you know immediately that the customer is a separate root, not part of this aggregate. There is no ambiguity.

This does mean that if you want to display an order with customer details, you need to load both separately and combine them in your application layer. That combination is a read-side concern, not a domain-model concern. The domain model keeps aggregates clean; read models assemble whatever view the UI needs.

### Eventual consistency between aggregates: the deliberate price

If aggregates are small and cross-aggregate references are by identity, how do you enforce rules that span two aggregates? The honest answer is: you usually do not enforce them atomically. You accept eventual consistency between them.

Consider an e-commerce system where, when an order is placed, the product's inventory count must decrease. `Order` is one aggregate. `Inventory` is another. The rule "placing an order reduces available inventory" spans both. You cannot change both in one transaction without merging them into a single aggregate — which would mean every inventory adjustment locks all related orders, a disastrous bottleneck.

Instead, you change one aggregate per transaction. The order is placed; the order aggregate enforces its own invariants (totals, discount validity, etc.) and saves. Then — either via a domain event, a background job, or a saga — the inventory aggregate is updated. For a brief window, the order exists and the inventory has not yet decremented. That window is the eventual consistency gap.

Is that acceptable? In many cases, yes. The business may already accept this: if two customers simultaneously order the last item, the second one might get an apology email rather than a real-time rejection. That is a product decision the team makes deliberately, not a technical accident. The key is that the eventual consistency is chosen and reasoned about, not stumbled into.

The rule of thumb that makes this tractable: one transaction modifies one aggregate. If you find yourself writing a transaction that touches two aggregate roots, stop. Either you have found a missing invariant that means those two things should actually be one aggregate, or you have an eventual consistency boundary that you should make explicit.

### Consistency-now versus consistency-soon: choosing per rule

Not all business rules are equal. Some require immediate consistency. "This order's total must match its line items right now, before we show the confirmation screen" — that is a now rule. It belongs inside an aggregate.

Others are naturally eventual. "When a user places an order, send them a confirmation email" — nobody expects the email to be sent inside the same database transaction as the order being saved. The email might arrive thirty seconds later. That is fine; that is the expected behavior. It is an eventually consistent side effect.

The question to ask for each rule: if there is a brief window (milliseconds, seconds, maybe minutes) where this rule does not hold, is the business consequence catastrophic or tolerable? Catastrophic means it should be inside an aggregate. Tolerable means eventual consistency may be the right answer, and you should design for it explicitly.

This is not a technical decision. It is a business decision, and the domain expert is the right person to make it. "Is it okay if the inventory count lags by a few seconds?" is a question for someone who understands what happens operationally when inventory goes negative. The engineer's job is to translate that answer into a consistency design.

### Repositories: the aggregate's persistence partner

A repository is the pattern responsible for loading and storing aggregates. Each aggregate root gets its own repository. The repository speaks the language of the domain — you ask it for an `Order` by `OrderId`, not for a row from the `orders` table joined with `order_items`. The repository handles the translation between the domain model and whatever persistence mechanism is in use.

This matters for aggregate design because it reinforces the aggregate-as-unit principle. You save an entire aggregate at once. You load an entire aggregate at once. You do not partially load an aggregate (loading the order but not its line items), because a partially loaded aggregate cannot safely enforce its invariants — it does not have full visibility of its own state.

The repository also acts as the boundary between domain code and infrastructure code. Domain logic does not know about SQL, ORM sessions, or connection pools. It hands an aggregate root to the repository and trusts that the root and all its associated objects will be persisted correctly. The repository's implementation handles the details.

Keep repositories thin. Their job is persistence, not business logic. A repository should not be making decisions about whether a save is valid; that is the aggregate root's job. The repository saves what it is given, trusting that the aggregate has already validated its own state.

---

## The workflow (copy this)

Follow this sequence every time you are designing aggregates for a new part of the domain:

1. **List all the invariants.** Write down every business rule that uses the word "must," "always," "never," or "cannot." These are candidates. Concrete examples: "an order's total must equal the sum of its line items," "a reservation cannot exceed the venue's capacity," "a bank account cannot go below its overdraft limit."

2. **For each invariant, identify the data it touches.** What objects need to be visible and consistent in order for this rule to be checked? For "order total equals sum of line items," you need the order and all its line items. For "reservation does not exceed capacity," you need the reservation's seat count — but do you need the full event object, or just its capacity number?

3. **Draw the smallest cluster that contains what the invariant needs.** Resist the urge to add objects "because they seem related." If the invariant does not require object X to be part of the same atomic transaction, X stays out. Draw a literal circle on paper around the objects the invariant requires.

4. **Identify the root.** Which object in the cluster is the natural entry point? Which one owns the invariant conceptually? In most cases, there is an obvious answer. The order is the root of the order+line-items cluster. The reservation is the root of the reservation+seat-count cluster. The root is what external code will hold a reference to.

5. **Replace all cross-aggregate object references with IDs.** Walk through the cluster and identify every reference to something outside the boundary. Replace each one with the target aggregate's identifier type. `Customer customer` becomes `CustomerId customerId`. This makes the boundary visible and honest in the code.

6. **Name the eventual-consistency boundaries explicitly.** For each pair of aggregates that have a rule between them (not inside either one, but spanning both), write down: what is the rule, what triggers the cross-aggregate update, what is the acceptable lag, and what happens if the lag window causes an inconsistency? Writing this down forces you to reason about it deliberately rather than discover it in production.

7. **Review for over-inflation.** Look at each aggregate you have drawn and ask: is there any object in here that could be outside the boundary if I redesigned the invariant slightly? Could a piece of data be a reference by ID instead of an included object? Smaller is almost always better. When in doubt, split.

8. **Validate with a concurrent write scenario.** For each aggregate, invent two simultaneous write requests that both target it. Ask: could they conflict? Would a transaction on the aggregate serialize them correctly? If the conflict scenario reveals a missing invariant, you may need to expand the boundary. If it reveals unnecessary contention, you need to shrink it.

---

## Produce the artifact

For each aggregate you design, fill out this specification block:

```
AGGREGATE: <Name>
Root: <Entity that is the sole entry point>
Cluster members: <List of entities and value objects inside the boundary>

Invariant enforced:
  "<Write the invariant as a single declarative sentence.>"

Data the invariant requires:
  - <Field or object from the cluster>
  - <Field or object from the cluster>
  (Everything the root must see to check the invariant.)

External references (by identity only):
  - <OtherAggregateName>: held as <FieldName: IdType>
  (No direct object references cross this line.)

Eventual-consistency boundary:
  Rule: "<The cross-aggregate rule that is NOT enforced atomically>"
  Trigger: <What causes the update — domain event, scheduled job, saga step>
  Acceptable lag: <Seconds / minutes / "business day" — a real answer>
  Failure consequence: <What happens if the lag window causes an inconsistency, and why the business accepts it>
```

A worked example for an e-commerce order subdomain:

```
AGGREGATE: Order
Root: Order
Cluster members: Order, LineItem (value object collection), ShippingAddress (value object)

Invariant enforced:
  "The order's calculated total must always equal the sum of (quantity * unit price)
   across all line items, adjusted by any applied discount."

Data the invariant requires:
  - LineItem.quantity
  - LineItem.unitPrice
  - Order.discountAmount

External references (by identity only):
  - Customer: held as customerId: CustomerId
  - Product: held as productId: ProductId (on each LineItem)

Eventual-consistency boundary:
  Rule: "Placing an order must decrement the product's available inventory count."
  Trigger: OrderPlaced domain event -> InventoryService handles async
  Acceptable lag: Up to ~5 seconds in normal operation
  Failure consequence: Two customers may order the last unit simultaneously;
    the second order is flagged for manual review. Operations team accepts
    this rate (<0.01% of orders) as cheaper than locking inventory during checkout.
```

Produce one block like this for each aggregate in your subdomain before writing any code. If you cannot fill in the invariant sentence, you do not have an aggregate — you have a table.

---

## Pitfalls

**Pitfall 1: The giant aggregate** — pulling everything that is "related" into one boundary.

The tell: your aggregate root is something like `Customer`, and inside it you have the customer's profile, all their orders, all the order line items, their payment methods, and their address history. Any write operation anywhere in the customer's domain requires loading and locking this entire object graph.

Fix: ask "what invariant actually requires all of this to be consistent at the same moment?" In most systems, no such invariant exists. Customer profile, orders, and payments each have their own invariants. Draw three separate aggregates. The customer root holds a `customerId`; orders hold a `customerId` as an ID reference. Shrink until each aggregate contains only what its invariant requires.

---

**Pitfall 2: An invariant that spans two aggregates** — which is a signal the boundary is wrong.

The tell: you have two separate aggregates, but you find yourself writing a transaction that modifies both, because there is a rule that "if X changes on aggregate A, Y must change on aggregate B, atomically." You keep reaching for a distributed transaction.

Fix: first, question whether this is really an atomic requirement or an eventual-consistency tolerance that you have not yet discussed with the domain expert. If it truly must be atomic, it means the objects in both aggregates are actually part of the same consistency boundary — merge them into one aggregate. If it can tolerate a lag, make the eventual consistency explicit with a domain event and a handler, and remove the cross-aggregate transaction.

---

**Pitfall 3: Object references across aggregate boundaries** — holding a direct pointer instead of an ID.

The tell: your `Order` aggregate has a field `private Customer customer` (or the ORM equivalent, an eager-loaded navigation property). When you load an order, you get the entire customer object graph loaded with it. When you save the order, your ORM is watching whether the customer changed and may try to save that too.

Fix: replace every cross-boundary object reference with an identity field. `private Customer customer` becomes `private CustomerId customerId`. If you need customer data to execute a command, load the customer separately in your application service before calling the domain method. The domain method receives only what it needs — not a full object graph.

---

**Pitfall 4: One transaction, many aggregates** — the most common sign of a design that has not been fully thought through.

The tell: your application service or command handler opens one database transaction and then calls `orderRepository.save(order)`, `inventoryRepository.save(inventory)`, and `customerRepository.save(customer)` inside it. You need all three to either commit or roll back together.

Fix: you have found an eventual-consistency boundary you have been avoiding. Decide which aggregate owns the initiating action (probably the order). That aggregate's transaction commits. Everything else reacts to a domain event that the order publishes when it is saved. Design each downstream handler to be idempotent. Accept that there will be a brief window of inconsistency, and justify it in your aggregate spec with a real business rationale.

---

**Pitfall 5: Modeling database tables as aggregates** — letting the persistence layer drive the domain model.

The tell: your "aggregates" map one-to-one with your database tables. `OrderAggregate` wraps the `orders` table. `LineItemAggregate` wraps the `line_items` table. Each has its own repository. You are calling `lineItemRepository.save(lineItem)` directly from application code, bypassing the order entirely.

Fix: line items are not aggregates; they are internal objects within the order aggregate. They do not have their own identity outside the order, and they cannot be changed without the order knowing about it (because the order's total depends on them). Drop the `LineItemRepository`. Line items are loaded and saved as part of the order, through `OrderRepository`. Let the domain model drive the table design, not the reverse.

---

**Pitfall 6: Forgetting to validate the root's state before saving** — trusting callers to maintain invariants instead of enforcing them at the boundary.

The tell: the aggregate root has public setters on its fields, and callers just set whatever they need: `order.total = 150.00`. The invariant check (total equals sum of items) happens in a service method somewhere, not in the root itself. Callers who bypass the service can corrupt state.

Fix: aggregates enforce their invariants through their own methods, not through external services. The root's state-changing methods are the only way to change its state. Make fields private or read-only from outside. The method `order.addLineItem(product, quantity)` adds the item and recalculates the total internally. The invariant is checked inside `addLineItem` before the state is updated. There is no way to violate it from outside short of reflection.

---

## Terms used

- **Aggregate** — a cluster of entities and value objects treated as a single unit for enforcing a business invariant, with one designated root as the only legal entry point. The cluster is persisted atomically.

- **Aggregate root** — the single entity through which all external access to an aggregate flows. External code holds references only to the root, never to internal objects. The root guarantees the aggregate's invariants by controlling all state changes.

- **Invariant** — a business rule that must always hold true, by construction, at any point in time. An aggregate is the boundary inside which one invariant is enforced atomically. If the rule can be violated between saves, it is not being guarded by an aggregate.

- **Consistency boundary** — the scope within which data is kept transactionally consistent. In DDD, the aggregate is the consistency boundary. Objects inside the boundary change together in one transaction; objects outside it are only eventually consistent with it.

- **Eventual consistency** — the deliberate acceptance that data across aggregate or context boundaries becomes consistent after a delay rather than instantly. It is the price paid for keeping aggregates small and avoiding contention. The delay must be named, reasoned about, and accepted by the business, not stumbled into.

- **Reference-by-identity** — holding another aggregate's identifier (a `CustomerId` value object or a raw UUID) rather than a direct object reference, to keep aggregate boundaries clean and prevent accidental expansion of transaction scope. External aggregates are loaded separately when needed.

- **Repository** — the persistence boundary that loads and stores whole aggregates by their root identifier, abstracting the database from the domain model. Each aggregate root has exactly one repository. Repositories load entire aggregates; they do not load partial clusters or internal objects in isolation.

---

## Going deeper

**Read:** Eric Evans' original treatment of aggregates in *Domain-Driven Design* (the "Blue Book") is worth the time. The chapter on aggregates includes the original four rules: reference the root only, the root guards access, only aggregate roots have repositories, and use eventual consistency for cross-aggregate rules. Vaughn Vernon's *Implementing Domain-Driven Design* has extended worked examples of aggregate design with concrete code across multiple aggregate scenarios.

**Practice:** take a domain you know — a ticketing system, a bank account, a task management app — and write out every business invariant you can think of. For each invariant, identify the minimum cluster of objects the invariant needs. Draw that cluster with a box. Notice when two invariants share some data: do they require the same data to be consistent together, or can they be separate aggregates that each hold a copy or a reference?

**Red-flag drill:** find an existing codebase you work in. Look for application service methods that open one transaction and save more than one thing to different repositories. Count them. Each one is either a design flaw (you have found a missing aggregate boundary) or an unacknowledged eventual-consistency seam (you should extract a domain event). Name which it is for each one you find.

**Bridge to Rung 5:** you have now learned to draw boundaries around clusters of objects to enforce local invariants. But a cluster inside which a language and a model are consistent is a much larger idea than one aggregate. An aggregate enforces one rule inside one model. What defines the model itself — where does the language around `Order` and `LineItem` and `Inventory` apply, and where does a different team use the word "order" to mean something completely different? That larger boundary, the one that governs the whole model and its language, is the bounded context. Rung 5 is about that boundary: why it exists, what happens when you violate it, and how to find it.
