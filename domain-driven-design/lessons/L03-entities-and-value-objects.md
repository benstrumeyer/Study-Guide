# Lesson 3 — Entities, Value Objects, and Identity

> **The most load-bearing classification in DDD**: Every domain noun is either tracked through time by its identity or defined entirely by what it holds — and getting this wrong produces bugs that are genuinely hard to find.

**Tier:** Novice  ·  **Lesson handle:** A classification table of every glossary noun as entity or value object with one-line justifications, plus one fully specified immutable, self-validating value object (attributes, the invariant it enforces, why equality is by value).

---

## Intuition

Here is a question that sounds trivial until you sit with it: is an `Address` the same thing as a `Customer`?

Both are nouns in the domain. Both show up in your schema. Both will end up as classes or structs or database rows in your codebase at some point. But they behave completely differently, and if you model them the same way, you will spend months debugging a category of bug that never fully announces itself.

Think about a person first. You have a friend named Alex. Alex moves to a new apartment. Alex dyes their hair. Alex legally changes their name to River. Is this still the same person you went to college with? Of course. You would never say "that person moved, therefore they are no longer the same person." You track River through time by something other than their attributes — something continuous and abstract that we call identity. The name changed, the address changed, the hair changed, but the entity persisted. This is what an **entity** is in domain-driven design: a thing that has a thread of identity running through all its changes, so that "this specific one" is a meaningful and important concept.

Now think about a ten-dollar bill. You have one in your wallet. You hand it to a cashier, they give you change, including a different ten-dollar bill. Are you upset? Do you feel like something was lost? No — because all ten-dollar bills with the same denomination are completely interchangeable. You do not care about the serial number. You do not track this specific bill through time. What matters is not which one it is, but what it holds: a denomination of ten, a currency of USD. Two ten-dollar bills are equal not because they are the same object, but because their attributes are identical. This is what a **value object** is: a thing defined wholly by its attributes, where two instances with the same attributes are the same, and where tracking "this specific one" is both unnecessary and confusing.

The person is an entity. The ten-dollar bill is a value object. And almost every noun in your domain falls cleanly into one of these two buckets — once you know the question to ask.

---

## What's Actually Happening

### The entity: continuous identity through change

An entity is a domain object where identity matters independently of its current attribute values. The canonical example is a user, a customer, an order, an employee, a bank account. These things have a lifecycle. They are created at a point in time, they accumulate changes, and the system needs to track that *this specific customer* placed *this specific order*, not just any customer with these attributes.

Technically, an entity needs an identifier — something stable that survives all attribute changes. In most systems this is an ID: a UUID, an auto-increment integer, a natural key from the domain (a Social Security Number, a passport number, a stock ticker). The identifier is the entity's claim on existence. It is how you find it in the repository, how you relate it to other things, how you answer the question "is this the same one?"

Three things follow directly from having an identity:

**Entities are mutable.** Because identity is stable but attributes change, entities are designed to accept changes over their lifecycle. A customer changes their email. An order transitions from `pending` to `confirmed` to `shipped`. The entity object absorbs these changes while remaining the same entity. Mutation is expected and designed for.

**Entities are compared by identity.** Two entity instances are the same entity if and only if they have the same ID. Even if every attribute matches, two instances with different IDs are different things. This is equality by identity, not equality by value.

**Entities have lifecycle.** You create them, you update them, you sometimes delete or archive them. The lifecycle itself can be a domain concept — "the order was placed, then confirmed, then fulfilled, then closed." The entity lives through this arc.

### The value object: defined by attributes, freed from tracking

A value object is a domain object where there is no meaningful continuous identity — where what something *is* matters more than which specific instance it is.

Classic examples: a money amount, a date range, a geographic coordinate, an email address, a color, a physical measurement like temperature or weight, a postal address. These things describe or qualify entities; they do not stand on their own in the same way.

Two value objects are equal when all their attributes are equal. There is nothing else to compare. A `Money` object representing fifty dollars in USD is equal to any other `Money` object representing fifty dollars in USD — not because they are the same object in memory, but because they hold the same values.

Three things follow directly from this:

**Value objects should be immutable.** Because there is no identity to anchor mutations to, and because two equal value objects are interchangeable, changing a value object makes no sense semantically. Instead, you create a new value object. A `DateRange` does not get its end date updated; you replace it with a new `DateRange`. This is both semantically cleaner and the key to preventing the aliasing bugs we will cover shortly.

**Value objects carry their own invariants.** Because a value object is defined entirely by its attributes, and because those attributes must form a valid, meaningful combination, the value object constructor is the right place to reject invalid states. A `DateRange` whose end date is before its start date is not a valid date range — that is not a matter of business rules that shift over time, it is a structural impossibility. The constructor can throw, or return a Result type, ensuring that an invalid `DateRange` simply cannot exist anywhere in the codebase. Every piece of code that receives a `DateRange` can trust it is structurally sound without re-checking.

**Value objects are compared by value.** There is no ID, no `equals` method that looks up a database record. Two `Money` instances are equal if their amount and currency are equal. Period.

### The question that does the classification

There is a single question that cuts through most ambiguity:

> *Does it matter that it's THIS one specifically, or just what it holds?*

If the answer is "it matters that it's this one specifically" — a specific customer, a specific invoice, a specific seat on a specific flight — you have an entity.

If the answer is "I just care what it holds" — a price, a date range, an address that a customer happens to have right now, a color swatch — you have a value object.

Work through a few examples:

- A `Customer` in an e-commerce system: "This specific customer, the one who placed all these orders, the one who has a loyalty balance." Entity.
- A `Money` amount: "Fifty dollars USD. I don't care which fifty dollars." Value object.
- An `Order`: "This specific order, the one that was placed at 3pm Tuesday." Entity.
- An `Address`: depends — see the spectrum section below.
- A `DateRange`: "The period from January 1 to March 31. Any two ranges covering the same days are equal." Value object.
- An `EmailAddress`: "A string with a valid email format. Two instances of the same address string are the same." Value object.
- A seat on an airplane: depends — see the spectrum section below.

### Why getting it wrong actually hurts you

This is not a philosophical classification exercise. Getting it wrong produces two distinct, concrete categories of problems.

**Bug category one: aliasing.** This happens when you model something as a mutable shared object — an entity — when it should be an immutable value object. The archetypal example: you have a `Customer` entity with a mutable `address` property. The address is a plain object: `{ street, city, zip }`. You create a `ShippingLabel` for an order and pass it the customer's address object — not a copy, the actual object reference. Later, the customer updates their address. Your `ShippingLabel` now silently reflects the new address, because both `Customer` and `ShippingLabel` are pointing at the same mutable object. The package ships to the wrong place.

This is aliasing: two references sharing one mutable object, where a change through one reference unexpectedly affects anyone else holding the other reference. It is called aliasing because one object has two names (aliases) and neither name's holder realizes there is a shared backing store.

Immutable value objects eliminate this entirely. If `Address` is immutable, passing it around is safe — no one can mutate it. You always need to create a new `Address` to represent a change. The shipping label holds the address as it was when the label was created, and that value can never be changed out from under it.

**Bug category two: accidental lifecycle complexity.** This happens when you model something as an entity — giving it an ID, a repository, lifecycle events — when it should be a value object. The archetypal example: you decide to give each `Address` a UUID and a row in the `addresses` table, because it "might be useful" to reference addresses across records. Now you have to answer questions that have no real business meaning: does updating a customer's address create a new address record or update the existing one? If two customers have the same street address, do they share a row? What does it mean to "delete" an address? What happens to orders that referenced the old address ID?

You have invented a lifecycle problem where none existed. The domain does not care about address identity. Addresses are just descriptions of locations. Making them entities forces you to manage a lifecycle the business never asked for and which creates bugs whenever two different parts of the system assume different answers to those invented questions.

### Immutability and self-validation: the two superpowers of a well-made value object

A value object that is both immutable and self-validating is extraordinarily useful, because it collapses scattered defensive checks into one place.

Consider `DateRange`. Without a value object, you might have logic like this scattered across the codebase:

```
// In the booking service
if (checkIn >= checkOut) throw new Error("Invalid date range");

// In the pricing engine
if (start >= end) throw new Error("Date range inverted");

// In the availability checker
if (from > to) ... // sometimes checked, sometimes not
```

Every place that creates or receives a date range has to re-validate it. Invariably, some place forgets. Invariably, some place uses slightly different validation logic. Invariably, invalid date ranges make it deeper into the system than they should.

Now replace this with a `DateRange` value object:

```
class DateRange {
  constructor(start, end) {
    if (end <= start) {
      throw new InvalidDateRangeError(
        `End date ${end} must be after start date ${start}`
      );
    }
    this._start = Object.freeze(start);
    this._end = Object.freeze(end);
  }

  get start() { return this._start; }
  get end() { return this._end; }

  equals(other) {
    return this._start.getTime() === other.start.getTime()
        && this._end.getTime() === other.end.getTime();
  }

  contains(date) {
    return date >= this._start && date <= this._end;
  }

  durationInDays() {
    return (this._end - this._start) / (1000 * 60 * 60 * 24);
  }
}
```

Now the invariant is enforced exactly once, at construction. A `DateRange` that reaches any downstream code is structurally guaranteed to be valid. You do not check again. The value object pushes the invariant into the type system itself.

This also gives you a natural home for behavior that operates on the value: `contains`, `durationInDays`, `overlaps`, `merge`. The value object is not just a container; it is a small, coherent piece of the domain model.

### Primitive obsession: the value-object killer

The most common failure mode when building a model is not misclassifying something as an entity — it is reaching for a raw primitive where a value object belongs. This has a name: **primitive obsession**.

You see a money amount and you store it as a `number`. You see an email address and you store it as a `string`. You see a zip code and you store it as a `string`. You see a temperature and you store it as a `number`.

The problem is not the primitive per se. The problem is that a raw `number` carries no domain semantics. You cannot add dollars to euros by mistake if `Money` enforces currency matching. You cannot pass a temperature in Celsius to a function expecting Fahrenheit if `Temperature` carries its unit. You cannot pass an invalid email address through the whole system if `EmailAddress` validates format at construction.

Primitives also fragment behavior. Every function that operates on "a money amount" has to re-implement currency logic, rounding rules, and formatting. A `Money` value object centralizes all of that. The code becomes not just safer but richer — the domain concepts show up in the type signatures, making the code more readable to someone who understands the business.

```typescript
class Money {
  private constructor(private readonly cents: number, readonly currency: string) {}

  static of(amount: number, currency: string): Money {
    return new Money(Math.round(amount * 100), currency);
  }

  add(other: Money): Money {
    if (other.currency !== this.currency) throw new Error("currency mismatch");
    return new Money(this.cents + other.cents, this.currency);
  }

  equals(other: Money): boolean {
    return this.cents === other.cents && this.currency === other.currency;
  }
}

const fee = Money.of(50, "USD");
```
*A `Money` value object: no identity, arithmetic that refuses to mix currencies, equality by value.*

The cost of extracting a value object from a primitive is very low. The benefit compounds across the entire codebase. It is almost always worth it for any domain concept that has:

- A structural invariant (must be positive, must be a valid format, two parts that must relate a certain way)
- Behavior that operates on it (arithmetic, formatting, comparison, containment)
- Domain-specific equality (two email addresses are equal if they are the same string; two money amounts are equal if amount and currency match)

### The spectrum: the same concept can shift between entity and value object

Here is where the classification gets interesting, and where it foreshadows a major theme of later rungs.

**Address.** In an e-commerce system that ships packages, an address is almost always a value object. The customer has an address; the address describes a location; two identical address strings describe the same location; the address does not have a lifecycle independent of its holder.

But in a real estate application, an address might be an entity. A specific property at 123 Elm Street has a continuous identity through time. It has a history of owners, a zoning classification, a tax record, an inspection history. "This specific property" is a meaningful concept that survives attribute changes (the zip code boundary shifts, the street gets renamed). Here, the address is an entity.

**Seat on an airplane.** From the airport's perspective: seat 14A on flight UA456 departing at 10am has a specific identity. It can be occupied or empty, assigned to a specific passenger, involved in a specific boarding pass. It is an entity. From the airline's maintenance crew's perspective: any seat of type "economy window" is interchangeable for inventory purposes. It might be a value object in a seat-configuration model.

**Money.** From the customer's perspective: any fifty dollars is the same as any other. Value object. From the central bank's tracking of a specific banknote: the note has a serial number, a provenance, a history. Entity.

The same real-world concept can legitimately be an entity in one model and a value object in another. This is not a contradiction — it is evidence that the model is doing its job. The model is a *simplification* built for a *purpose*, and the purpose determines which properties matter.

This also means that classification decisions are decisions about what the business cares about. Ask the domain expert: "Do you ever need to trace the history of this specific address? Or do you only care about what the address currently says?" Their answer tells you which way to classify.

---

## The Workflow (copy this)

Follow these steps whenever you are modeling a new area of the domain or reviewing an existing model.

**Step 1: List every noun in your domain glossary or bounded context.**

Write down every concept that appears in the ubiquitous language: Customer, Order, OrderLine, Money, Address, DateRange, ShippingLabel, Product, SKU, Email, PhoneNumber, Discount, Tax, and so on. Do not filter or classify yet. Just list.

**Step 2: For each noun, ask the identity question.**

> *Does it matter that it's THIS one specifically, or just what it holds?*

Also useful: *Would a domain expert ever say "I need to find order number 10045" or "I need to find an order worth $47.50"?* The first phrasing implies identity (entity). The second implies attribute matching (value object).

**Step 3: Classify, write one-line justifications.**

For each noun, write "entity" or "value object" and a single sentence explaining why. Force yourself to write the justification — it will surface ambiguity. If you cannot write a clear justification, the concept needs more discussion with domain experts.

**Step 4: Check for primitive obsession in the value objects.**

For every value object on your list, ask: *Is this currently modeled as a raw primitive?* If yes, mark it as a candidate for extraction. Prioritize ones with invariants (format constraints, numeric bounds, multi-field rules) or shared behavior (arithmetic, formatting).

**Step 5: For each value object, draft its invariant.**

What makes a valid instance of this value object? Write the rule in plain English first: "A DateRange's end must be strictly after its start." "A Money amount must be non-negative." "An EmailAddress must match a valid email format." "A Percentage must be between 0 and 100 inclusive."

**Step 6: Harden the two to three most important value objects.**

Pick the value objects that appear most often, carry the most behavior, or guard the most important invariants. For each:
- Define the attributes (types and names)
- Write the invariant the constructor enforces
- Define `equals` (attribute-by-attribute comparison)
- Write one or two domain behaviors (`contains`, `add`, `format`, `overlaps`)
- Freeze/seal the object after construction

**Step 7: Review entities for accidental entity-ness.**

For each entity, ask: *Did I give this an ID because the domain needs it, or because my framework or ORM made it easy?* If the latter, reconsider. An entity that exists only because of persistence mechanics, not because the domain tracks its identity, is a candidate for being a value object.

**Step 8: Walk the classification past a domain expert.**

Describe your classification in plain English. "We treat an Order as a thing with a specific identity that persists through status changes. We treat Money as interchangeable — any fifty dollars equals any other fifty dollars." Watch their face. If something sounds wrong to them, the model needs revision.

---

## Produce the Artifact

Below is the template for your lesson handle. Fill it in for your target area of the domain.

### Part 1: Classification Table

```
| Noun             | Entity / Value Object | Justification (one line)                                              |
|------------------|-----------------------|-----------------------------------------------------------------------|
| Customer         | Entity                | The business tracks this specific person's history, loyalty, orders.  |
| Order            | Entity                | Each order is distinct; tracked from placement through fulfillment.   |
| OrderLine        | Entity                | Has identity within an order; quantity and price can change.          |
| Money            | Value Object          | Fifty USD equals any other fifty USD; no meaningful identity.         |
| Address          | Value Object          | Describes a location; interchangeable if all fields match.            |
| DateRange        | Value Object          | Defined by its start and end; any equal pair of dates is the same.    |
| EmailAddress     | Value Object          | An email string with format validity; no lifecycle or identity.       |
| Discount         | Value Object          | A percentage or amount; defined by its value, not its history.        |
| SKU              | Value Object          | A product identifier string; interchangeable if the string matches.   |
| ShippingLabel    | Entity                | Tracks a specific physical artifact with a barcode and lifecycle.     |
```

*(Add all nouns in your glossary; remove rows that don't apply.)*

### Part 2: Fully Specified Value Object

```
Value Object: DateRange
─────────────────────────────────────────────────────────────

Attributes:
  start   Date   (the first day of the range, inclusive)
  end     Date   (the last day of the range, inclusive)

Invariant enforced at construction:
  end must be strictly after start (end > start)
  — A zero-length or inverted range is not a valid date range.

Equality:
  Two DateRange instances are equal when their start and end
  are identical calendar dates.
  Rationale: There is no identity — any range covering
  Jan 1–Mar 31 is the same range regardless of which object
  in memory represents it.

Immutability:
  All attributes are set at construction and never mutated.
  Any apparent "change" produces a new DateRange instance.

Domain behaviors (pure, no side effects):
  durationInDays() → integer
    Returns the number of days between start and end.
  contains(date: Date) → boolean
    Returns true if the given date falls within [start, end].
  overlaps(other: DateRange) → boolean
    Returns true if this range and another share at least one day.
  extendTo(newEnd: Date) → DateRange
    Returns a new DateRange with this.start and the given newEnd,
    enforcing the invariant on the new instance.

Rejected at construction (with a descriptive error):
  DateRange(start: Jan 15, end: Jan 10)  →  InvalidDateRange
  DateRange(start: Mar 1,  end: Mar 1)   →  InvalidDateRange (zero-length)
```

---

## Pitfalls

**Pitfall 1: Primitive obsession — modeling domain concepts as bare types**

The tell: You have a `price: number`, a `discount: number`, and a function `applyDiscount(price, discount)` where the caller is never sure if discount is a percentage (0.15) or an amount (15.00). You have `email: string` flowing through five layers with no format guarantee. You have `start: Date, end: Date` as separate fields everywhere, with the validation check re-written in four places.

Fix: Extract a value object for any domain concept that has structural invariants, specific equality semantics, or behavior. `Money`, `Percentage`, `EmailAddress`, `DateRange` are the usual first candidates. The extraction cost is low; the compounding benefit across the codebase is high.

**Pitfall 2: Mutable value objects causing aliasing bugs**

The tell: A bug where changing a field on one object unexpectedly changes the same field as seen through a different variable. Often found in code review only after a head-scratching production incident. The bug is reproducible but the root cause is invisible until you trace the object graph.

Fix: Make value objects immutable at construction. In languages with object mutation, freeze the object after setting its properties, copy arrays and nested objects before storing them, and never expose setters on value object fields. Any "update" operation returns a new value object.

**Pitfall 3: Tracking identity where none is needed**

The tell: Your `addresses` table has a UUID primary key. The `products` table has a foreign key into it. You discover two customers with the same mailing address share a row, and now updating one customer's address accidentally updates the other. Or: you are designing migration logic for address records and no one can articulate what it means to "update" versus "replace" an address.

Fix: Ask the identity question ruthlessly. If the answer is "we only care what the address says, not which specific address it is," drop the ID. Model it as a value object embedded in the entity that owns it, or as a column group in the owning entity's table, not as a separately tracked entity.

**Pitfall 4: Equality by reference where it should be by value**

The tell: Code like `if (order.address === customer.address)` fails even when both addresses are identical, because they are different object instances. Or: a cache lookup fails because the key is an object and reference equality is used. Or: a test assertion fails because two `Money` objects with the same amount and currency are not considered equal.

Fix: Implement explicit `equals` methods on all value objects, comparing all attributes. In languages where you can override equality operators or use structural typing, do so. Make it a convention that value objects are compared by value, always.

**Pitfall 5: Giving entities ID-shaped names when only values are needed**

The tell: A function signature reads `getCustomerByEmail(email: string)`. The `email` parameter is a raw string. Someone passes in `"  Bob@Example.COM  "` with leading spaces and uppercase letters. The lookup fails silently. The same normalization logic — trim, lowercase — is copy-pasted in three places.

Fix: Wrap the email in an `EmailAddress` value object that normalizes and validates at construction. Now the function signature is `getCustomerByEmail(email: EmailAddress)`, and the caller is forced to construct a valid, normalized email address before calling. The normalization logic lives in exactly one place.

**Pitfall 6: Conflating the domain classification with the persistence strategy**

The tell: "We can't make Address a value object because it needs its own database table for querying." Or: "We have to give it an ID because the ORM requires a primary key." The persistence mechanism is driving the domain model.

Fix: Keep these concerns separate. A value object can be stored in a separate table for indexing purposes; that is an infrastructure decision, not a domain decision. The domain model says "Address has no meaningful identity." The persistence layer can store it however is efficient. An ORM's requirement for a primary key does not mean the concept needs identity in the domain model — you can have a synthetic primary key for persistence without exposing it in the domain.

---

## Terms Used

- **Entity** — a domain object with a continuous thread of identity that persists through attribute changes; tracked, mutated in place, compared by identity.

- **Value object** — a domain object defined wholly by its attributes, interchangeable when equal, ideally immutable, and compared by value rather than identity.

- **Identity** — the property by which an entity remains the same thing across changes to its attributes, independent of any particular attribute value.

- **Immutability** — the property of an object that cannot change after construction; the default design for value objects to prevent aliasing bugs.

- **Self-validation** — a type that enforces its own invariant at construction (e.g., a `DateRange` that refuses an end before its start), removing scattered defensive checks.

- **Invariant** — a business rule that must always hold true; in this lesson, the structural rule enforced by a value object's constructor to ensure every instance is valid.

- **Primitive obsession** — modeling meaningful domain concepts with raw primitives (a money amount as a bare decimal) instead of proper value objects.

- **Aliasing** — a bug where two references share one mutable object, so changing it in one place unexpectedly changes it in another; avoided by immutable value objects.

- **Model** — a deliberately simplified picture of the domain that the code embodies; a purpose-built selection of concepts, rules, and relationships, never the whole truth.

- **Ubiquitous language** — a single rigorous vocabulary shared by developers and domain experts, where each term has one agreed meaning and that exact term appears in the code.

---

## Going Deeper

**Read:**
- Evans, *Domain-Driven Design* (the blue book), Chapter 5: "A Model Expressed in Software" — the original treatment of entities and value objects, still the most precise.
- Fowler, *Patterns of Enterprise Application Architecture*, "Value Object" pattern — a shorter treatment with implementation notes.
- The concept of "whole value" in Ward Cunningham's pattern language — the motivation for replacing primitives with meaningful types.

**Practice:**
- Take a domain you know well (e-commerce, HR, a personal project). List twenty nouns. Classify each. Write justifications. Find the ones you are uncertain about and bring them to a domain expert or a colleague.
- Pick one concept currently modeled as a raw primitive in a real codebase. Extract it into a value object with immutability and self-validation. Observe how many scattered checks collapse.
- Try to classify `Seat` in both an airline-ticketing context and a theater-seating context. Notice how the same real-world object takes different classifications based on what the business cares about in each system. Write one sentence explaining the difference.

**Bridge to Rung 4:**
You now have a vocabulary of entities (things with identity) and value objects (things defined by attributes). The next rung introduces the question: *when multiple entities and value objects need to cooperate to enforce a single business rule, how do you draw the boundary?*

An `Order` has many `OrderLines`. The rule "an order total may not exceed the customer's credit limit" spans both. Who enforces it? Neither entity can do it alone. This is the job of an **aggregate**: a cluster of entities and value objects that acts as a single unit for enforcing one business invariant, accessed only through a designated root. The entity and value object classification you have done in this lesson is the raw material the next rung assembles.
