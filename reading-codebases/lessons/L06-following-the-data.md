# Lesson 6 — Following the Data, Not Just the Calls

> **The trucks are not the package**: control flow tells you the route; data flow tells you what changes along the way.

**Tier:** Intermediate  ·  **Lesson handle:** An end-to-end data trace naming the value's shape at each boundary, one backward trace to origin, and a reads/writes impact answer for a field you chose.

---

## Intuition

Picture a postal sorting center. A package enters through the loading dock: it has a sender address, a recipient address, a weight, and a tracking barcode. The first hub scans it, looks up the zip code, re-labels it with a routing code, and loads it onto a truck. A second hub receives it, strips the routing code, reweighs it for customs, attaches a customs declaration form, and transfers it to an international carrier. The international carrier's system translates the customs form into its own schema, assigns a new tracking number, and stores the record in a different database. The recipient's local post office pulls the record, strips it back to the bare delivery address, and hands it to a carrier.

At every hop, the *same underlying package* passes through the system — but its label, its representation, and the data attached to it change. If the weight field on the customs form is wrong, you won't find the bug by reading the truck routes. You'll find it by asking: who last wrote the weight, and what did they write?

That is data flow. The trucks are functions and services — control flow. The package is the value you care about. Following the data means tracking the package's label and contents at every hub, not just listing which trucks it rode.

When you read a codebase by following control flow alone, you end up knowing the order in which functions execute. That is useful but incomplete. You know the trucks' schedules. What you don't know is:

- What shape is the data when it enters function X?
- What does function X actually change?
- Where does this value come from in the first place?
- If I add a new field to the package, which hubs have to be updated?

Rung 5 gave you the call graph and the layer boundaries. Rung 6 adds the second dimension: the data graph. A call graph tells you that `handleRequest` calls `OrderService.create` which calls `OrderRepository.save`. A data trace tells you that the HTTP body enters as a raw JSON object, gets validated and shaped into a `CreateOrderCommand`, gets enriched with a user ID to become an `Order` domain object, gets flattened into an `orders` row with a `created_at` timestamp added, and gets projected back out as an `OrderSummaryDTO` with the internal cost fields stripped. Each of those shapes is a different representation of the same identity — and each boundary between them is where bugs and required changes concentrate.

---

## What's actually happening

### Forward trace — creation to consumption

A value's life in a system usually follows a recognizable arc:

**Creation.** Something creates the value: an HTTP request body arrives, a database read returns a row, a background job constructs a default, a configuration file is parsed at startup. At this moment the value has its initial shape — often the loosest and least validated form it will ever take. In a web API this is typically a raw parsed JSON object or a form-data map: strings for everything, no domain meaning yet, no guarantees about which fields are present.

**Validation.** The system checks that the value is acceptable — required fields exist, types are right, business constraints hold. This is often where the first shape change happens: a plain object becomes a validated command or a typed input struct. The important thing to notice here is that validation often *narrows* the value (dropping unexpected fields, coercing types) and that the code after validation proceeds on the assumption that the checks passed. If you're tracing a bug and the wrong value shows up downstream, the first question is whether the validation step is doing what you think.

**Mapping.** Somewhere between validation and business logic, and again between business logic and persistence, and again between persistence and response, there are mapping steps — sometimes explicit mapper classes or functions, sometimes implicit property assignments, sometimes ORM magic. These are where fields get renamed, combined, dropped, or defaulted. They are the least glamorous code in a system and the site of a disproportionate number of bugs and confusion. A field named `userId` in the request becomes `createdBy` in the domain object and `user_id` in the database row and `author` in the API response. If you don't trace the mapping explicitly, you will lose the value somewhere in that chain.

**Business transform.** The domain layer applies rules to the value: calculates a total, applies a discount, enforces an invariant, enriches it from another data source. This is where the value's meaning changes, not just its shape. A price goes from `null` (not yet set) to a computed value. A status goes from `pending` to `active`. Understanding what transforms are applied — and under what conditions — is the core of understanding the system's behavior.

**Persistence.** The value, or some projection of it, is written to durable storage. Here a domain object becomes a row or document. Not all fields in the domain object are persisted; some are computed on read. Not all persisted fields map cleanly to the domain; some are infrastructure artifacts (row IDs, optimistic lock versions, timestamps). The ORM entity or raw SQL statement is its own shape, distinct from everything above it.

**Consumption and return.** The stored or computed value is read, projected, and returned to the caller or passed to a downstream system. Often this is where the most fields are *stripped* — internal costs, internal IDs, draft states — and a few fields are *added* — display strings, computed aggregates, pagination metadata.

Tracing forward means walking this arc and writing down the shape at each stop. You don't need to read every line of every function. You need to identify the moments where the shape changes and understand what the new shape is.

### Backward trace — from wrong value to last correct assignment

You will frequently encounter this scenario: a value is wrong somewhere downstream. A price is off. A status is stale. A name is `null` when it shouldn't be. You could start at the top and trace forward until you find the problem. But the efficient move is often to work backward from where the value is wrong.

The backward trace asks a tighter question: *at what point was this value last correct?* If it is wrong in the response, is it wrong in the persistence layer too? If it's also wrong in persistence, is it wrong in the domain object? If it's also wrong in the domain object, is it wrong in the incoming request? If not — it was correct on entry and became wrong during the business transform or mapping. You've just bounded the search to one step.

This works because data flows in a direction. Assignments and transformations move a value from its source toward its destination. The bug lives in the step between the last correct representation and the first incorrect one. You find that step by halving the search space: check the middle, not the top.

In practice: find where the value is persisted (or returned) and check if it's wrong there. Then find where it was computed, one step up, and check it there. Most backward traces in a real codebase converge in two or three hops.

### Data model as map

In rung 4 and 5, you read signatures to understand contracts. At rung 6 you add a second primary document: the data model. In a relational system this is the schema — the tables, columns, types, nullable constraints, and foreign keys. In a document database it is the shape of the documents as defined by indexes, validators, or the application code that reads them. In a typed language it is the type definitions: interfaces, structs, classes, enums.

Read the data model as a first-class artifact before you trace. It is the system's memory made explicit. The entity names in the schema often tell you the bounded contexts of the domain. The foreign keys tell you the relationships the data model knows about. The nullable columns and the columns with default values tell you which fields are optional versus required, which is directly relevant to any change you might make.

If the codebase has ORM entity classes, read those alongside the schema. The ORM entity is often where the mapping between database columns and object fields is defined, and it frequently contains lazy/eager loading annotations, computed properties, and lifecycle hooks that affect behavior invisibly. An entity field annotated as `@Transient` or `lazy: true` behaves very differently from a plain persisted field, and if you don't notice that annotation you will misread the trace.

In a loosely typed codebase (Python without type annotations, JavaScript without TypeScript) the data model is implicit. You reconstruct it by tracing what fields are accessed on an object across all the code that handles it. This is harder but the same principle applies: write down the shape.

### Shape changes at boundaries

Every layer boundary is a candidate shape-change point. Boundaries in a typical web backend include:

- HTTP body / query params → validated request object
- Validated request → command or input DTO
- Command → domain object (enriched with context, e.g. the authenticated user)
- Domain object → persistence entity (flattened, annotated with metadata)
- Persistence entity → domain object (on read — often different from the write path)
- Domain object → response DTO (projected, stripped, renamed)
- Response DTO → serialized JSON / protobuf / XML

Each of these is a potential location for a mapper function, a constructor call, or an implicit assignment. In a well-structured codebase these mappings are explicit and centralized — a `toEntity(domain)` function, an `OrderMapper` class, a serializer. In a less-structured codebase the mappings are scattered across service methods, sometimes done inline with object spread or direct property assignment, sometimes done inside the ORM or serialization framework without any code you can easily read.

The practical skill is learning to spot boundary crossings and then asking: is there a mapper here, and if so, does it handle this field? A very common class of bug is a field that was added to the domain object but not added to the mapper from domain to persistence, or added to persistence but not added to the mapper from persistence to response. The field exists in one shape and is silently dropped in another.

```mermaid
flowchart LR
    A["Raw JSON body<br/>productId, quantity as string"] --> B["CreateOrderDto<br/>productId: UUID, quantity: number"]
    B --> C["CreateOrderCommand<br/>productId, quantity, discount"]
    C --> D["Order domain object<br/>id, items, subtotal, discount, total"]
    D --> E["orders row<br/>id, subtotal_cents, discount_cents"]
    E --> F["OrderResponseDto<br/>id, total, status"]
```
*The same order value reshaped at each layer boundary — this is what a forward trace is actually recording.*

### Identity vs. representation

One concept that will untangle a lot of confusion in a real trace: the same underlying entity is represented many different ways in the same codebase. A user might appear as:

- A row in the `users` table with a UUID primary key
- An ORM `User` entity with a `roles` relationship that is lazy-loaded
- A `UserDTO` passed between services with only `id`, `email`, and `displayName`
- A `CurrentUser` object attached to the request context with a JWT claim set
- A `PublicUserProfile` in the API response with email stripped
- An `AuthorSummary` inside a `PostResponseDTO` with only `id` and `displayName`

These are all representations of the same identity — the same user in the database. When a field is wrong on the `AuthorSummary`, the cause might be in the `UserDTO` construction, or in the `CurrentUser` JWT claim, or in the `PublicUserProfile` projection. You can't assume they stay in sync unless you trace explicitly.

Recognizing that different names in the codebase refer to the same underlying entity, and mapping out which representation is used at each point in the flow, is a key part of reading data flow in a real system.

```typescript
// same identity, four different representations in the same codebase
type UserRow      = { id: string; email: string; password_hash: string };
type UserDTO       = { id: string; email: string; displayName: string };
type CurrentUser   = { sub: string; email: string; roles: string[] };
type AuthorSummary = { id: string; displayName: string };
```
*One user, shaped four different ways — a field wrong in one doesn't mean it's wrong in the others.*

### Shared mutable state and global config threading invisibly

Not all state flows explicitly through function arguments and return values. Some state is shared and mutated: a request-scoped context object, a session, a cache, a global registry, a module-level variable, a thread-local. This state participates in the data flow but is invisible to a pure call-graph reading — you won't see it in function signatures because it's injected through a side channel.

Global config is the most common form. A feature flag checked inside a service method effectively changes that method's behavior based on state that isn't in its arguments. A logging context that accumulates fields as a request passes through layers is state that exists and is read, but doesn't appear in any of the signatures.

When a value is behaving unexpectedly and your forward trace of explicit arguments checks out, the next question is: is there hidden state affecting this? The way to find it is not to guess but to search. Search for reads of the name you suspect: grep for the config key, the context property, the global variable. Find all the places it is read, and find all the places it is written. That gives you its effective data flow.

### The gating question — reads and writes

Any time you're about to make a change to a field or a data shape, the question that prevents you from breaking things is: **what reads this, and what writes it?**

This is not a question you answer by reasoning about the architecture. It is a question you answer by searching. Grep for the field name. Find every place it is assigned (written). Find every place it is accessed (read). That list is the blast radius of your change.

In a typed language with good tooling, this is find-references on the field declaration — it gives you every read and write structurally. In a loosely typed codebase you do it with a content search, which gives you more noise but is still the right move.

The reads/writes question is distinct from the call graph. The call graph tells you function A calls function B. The reads/writes question tells you function B reads `user.email` and function C also reads `user.email` and function D is the only place `user.email` is ever set. That answer determines whether your proposed change is safe, and no amount of architecture reasoning substitutes for it.

### Spectrum: immutable pipeline to shared mutable state

Systems vary along a spectrum. At one end, the data flow is an immutable pipeline: a request object is created, passed through a series of transformations each of which returns a new value, and eventually a response is assembled. No state is mutated in place; every step is explicit in its inputs and outputs. This is the easiest kind of system to trace — you follow the return values.

At the other end, a value is created and then mutated across multiple functions, services, or threads. Properties are set in one place and read in another without a clear handoff. Caches are populated as a side effect and read later. Session state is modified and read across requests. This is harder to trace because the writes and reads are not colocated and may not be connected by a clear call chain.

Most real systems sit somewhere in the middle. Knowing where a system falls on this spectrum changes your tracing strategy: in an immutable pipeline, follow return values; in a mutable system, search for assignments.

---

## The workflow (copy this)

1. **Pick the value.** Name it concretely: not "the user data" but "the `discountPercent` field on the order." The more specific you are, the more useful the trace.

2. **Find creation.** Where is this value first assigned? Grep for the field name with an assignment operator if necessary. Read that spot. Write down: *created at [file:line], initial shape: [describe it].*

3. **Trace forward, naming each transform.** Follow the value through the call graph you sketched in rung 5. At every function that touches the value, write down: *at [file:function], shape is [describe it], transformed by [what the function does to it].* Pay explicit attention to:
   - Layer boundaries — is there a mapper or constructor here?
   - Any place the value is stored in a different variable name
   - Any place the value is merged into a larger structure
   - Any place the value is conditionally set or defaulted

4. **Trace one step backward from a surprise.** If you find a value that is wrong or unexpected at some point, pick a spot one step upstream and check the value there. Repeat until the value is correct. The bug is in the step where it transitions from correct to wrong.

5. **Read the data model.** Find the schema definition or type definition for the entity that holds this value. Read the column/field type, nullability, and any constraints. Note how the ORM or serializer maps it. Compare that to the domain object and the DTO. Are they in sync?

6. **Answer the reads/writes question.** For the field you traced, search for every place it is read and every place it is written. List them. This is your impact assessment for any proposed change.

---

## Produce the artifact

After completing the workflow, write your data trace in this form. One trace per investigation.

```
DATA TRACE — [field or value name]
Repo: [repo name]   Date: [YYYY-MM-DD]

=== FORWARD TRACE ===

[1] CREATION
  File:     src/api/orders/orders.controller.ts : 42
  Shape:    raw JSON body — { productId: string, quantity: string, couponCode?: string }
  Notes:    quantity arrives as a string from HTTP body; not yet validated

[2] VALIDATION / FIRST SHAPE CHANGE
  File:     src/api/orders/create-order.dto.ts : 15
  Shape:    CreateOrderDto — { productId: UUID, quantity: number, couponCode?: string }
  Notes:    class-validator coerces quantity to number; couponCode is optional and may be absent

[3] MAPPING — DTO → Domain Command
  File:     src/orders/order.mapper.ts : createCommand()
  Shape:    CreateOrderCommand — { productId: UUID, quantity: number, discount: number | null }
  Notes:    couponCode is looked up in CouponService here; resolved to discount value or null
            *** this is a DB call hidden inside the mapper ***

[4] BUSINESS TRANSFORM — domain logic
  File:     src/orders/order.service.ts : 88
  Shape:    Order (domain object) — { id: UUID, items: OrderItem[], subtotal, discount, total, status: 'pending' }
  Notes:    total = subtotal - discount; discount is 0 if null from mapper

[5] PERSISTENCE
  File:     src/orders/order.repository.ts : 55
  Shape:    orders row — { id, user_id, subtotal_cents, discount_cents, total_cents, status, created_at }
  Notes:    money fields stored as integers (cents); domain uses floats — conversion here
            discount_cents = Math.round(domain.discount * 100)

[6] RESPONSE PROJECTION
  File:     src/orders/order.mapper.ts : toResponseDto()
  Shape:    OrderResponseDto — { id, total: string, status, createdAt }
  Notes:    discount is NOT in the response DTO — stripped here

=== BACKWARD TRACE ===

Observed: total in response is wrong (too high)
Check [6] toResponseDto: total comes from order.total — was it wrong there?
  → YES, order.total was already wrong in the domain object
Check [4] order.service.ts:88: total = subtotal - discount — was discount wrong?
  → YES, discount was 0 when it should have been 15
Check [3] order.mapper.ts createCommand(): couponCode lookup — did it return null?
  → YES — couponCode lookup failed silently (coupon expired, returned null instead of throwing)
  BUG IS HERE: mapper should have thrown a validation error, not defaulted to 0

=== DATA MODEL ===

Table: orders
  id            UUID NOT NULL PRIMARY KEY
  user_id       UUID NOT NULL REFERENCES users(id)
  subtotal_cents INTEGER NOT NULL
  discount_cents INTEGER NOT NULL DEFAULT 0
  total_cents   INTEGER NOT NULL
  status        VARCHAR(20) NOT NULL DEFAULT 'pending'
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()

ORM entity: Order (src/orders/order.entity.ts)
  Maps cents ↔ float via @Column({ transformer: centsTransformer })
  No computed fields; no lazy relations on this entity

=== READS / WRITES for discount_cents ===

WRITES:
  src/orders/order.repository.ts : 55  (INSERT on create)
  src/orders/order.repository.ts : 91  (UPDATE on refund — sets discount_cents to 0)

READS:
  src/orders/order.repository.ts : 120 (findById — returns to service)
  src/reports/revenue.service.ts  : 44  (aggregate sum for revenue report)
  src/admin/orders.controller.ts  : 77  (admin detail view — discount shown)

Impact of changing field: 3 read sites; revenue report and admin view would need updates
```

---

## Pitfalls

**Pitfall 1: Tracing calls but never the data**

The tell: you can describe the order in which functions execute, but you cannot say what shape the value has when it enters or leaves any of them. You've read the call graph but not the data flow.

Fix: at each function in your trace, stop and ask "what is the value's type or shape here, and does this function change it?" If you can't answer, read that function's body at just enough altitude to find the assignments and return values. You don't need to read every line — you need to find the shape.

**Pitfall 2: Missing a transformation at a boundary mapper**

The tell: you trace from the service into the repository and back out again, but you jump over the mapper function that sits between them because it looks like boilerplate. The bug lives there.

Fix: treat every mapper, constructor call, `toEntity`, `fromEntity`, `toDto`, serializer invocation, or spread/assign as a mandatory stop in your trace. These are where field names change, where fields are dropped, and where defaults are introduced. They are not boilerplate — they are the seams.

**Pitfall 3: Ignoring shared mutable state**

The tell: your forward trace of explicit arguments checks out — everything looks correct — but the value is still wrong at the end. You've been tracing only what is passed explicitly.

Fix: when the explicit trace comes up clean, search for other writes to the value. Grep for the field name as an assignment target across the whole codebase. Look for request-scoped state, caches, and global config that might be affecting the value. Add those sites to your trace.

**Pitfall 4: Confusing identity with representation**

The tell: you find `user.email` is correct in one place and wrong in another and conclude there are two different bugs. In fact, the email is being read from two different representations of the same user that are populated independently, and only one of them is being updated.

Fix: when you see the same entity appearing under multiple names (`User`, `UserDTO`, `CurrentUser`, `AuthorSummary`), list all representations explicitly and trace which representation is populated at each step. Confirm that the representation being read is populated from the same source as the representation that is correct.

**Pitfall 5: Guessing impact instead of following reads and writes**

The tell: you reason that "the discount field is only used in the order total calculation, so I can safely change its type." You are wrong — the revenue report and the admin view also read it, but you didn't find them because you reasoned instead of searched.

Fix: never guess the blast radius of a field change. Always grep or use find-references to enumerate every read and every write. It takes two minutes and it is always worth it. Write the list down as part of your artifact.

**Pitfall 6: Stopping at persistence and not tracing the read path**

The tell: you trace the write path (creation → transform → save) and stop. But the value is wrong in the response, and the bug is actually in the read path — the query, the ORM loading behavior, or the read-side mapper.

Fix: trace both the write path and the read path independently. The write path and the read path are often asymmetric — different mappers, different joins, different projections. When a value is wrong in a response, trace from the response backward through the read path: where does the response come from, where does that come from, all the way to the query.

---

## Terms used

- **data flow** — how a value moves and changes through a system, complementary to control flow; the subject of this entire lesson.

- **state** — data held as a program runs; may be local (in a variable), scoped (per-request), or global (shared across the process).

- **DTO (data transfer object)** — a plain data shape passed between layers; carries no behavior, just fields; often the shape at a boundary.

- **ORM entity** — an object mapped to a database row by an object-relational mapper; may include lazy-loading, computed properties, and lifecycle hooks that affect how data flows.

- **schema** — the declared structure of stored data (tables, columns, types, constraints); read this as a first-class artifact when tracing.

- **mapping / transformation** — converting data from one shape to another, typically at a layer boundary; the most common site of dropped or renamed fields.

- **persistence** — writing data to durable storage; a boundary where the domain shape is flattened to a storage shape.

- **identity vs. representation** — the distinction between what a value is (the underlying entity, e.g., the user in the database) and how it is shaped in a given context (the JWT claim, the DTO, the response projection).

- **shared mutable state** — data that multiple parts of the system can read and change, often threading through the system invisibly without appearing in function signatures.

- **global config** — configuration available everywhere; a common form of hidden shared state that affects behavior without appearing in call signatures.

- **reads / writes** — the set of all places a piece of data is consumed (reads) versus the set of all places it is produced or assigned (writes); used to assess the impact of a change.

- **control flow** — the order in which functions call one another; what the call graph captures; distinct from data flow.

- **boundary / seam** — a point where a request crosses from one layer, service, or module to another; the location of shape changes and mapper functions.

- **blast radius** — the scope of code and behavior a change can affect; assessed by enumerating reads and writes.

---

## Going deeper

**Read:** If the codebase has a typed schema language — TypeScript interfaces, Zod schemas, Pydantic models, Go structs, Java records — read those definitions directly as the authoritative statement of each shape. They are the closest thing to machine-checked documentation of the data model.

**Practice:** Take any field in a codebase you have access to. Don't pick the most important one — pick one that looks boring, like a `status` field or a `createdAt`. Trace it from creation to response. You will almost certainly find at least one shape change you didn't expect and at least one read site you would have missed if you'd guessed.

**Practice:** Make your reads/writes list for a field, then search the codebase for each read site and ask: if this field's type changes from `string` to `number`, does this read site break? Do this for all read sites. This is the discipline that prevents silent regressions.

**Bridge to Rung 7 — Tests as Executable Documentation:** You have now traced what a value's shape should be at each boundary, and you have enumerated what reads and writes a given field. The next natural question is: is this the shape the tests assume? In rung 7, you learn to read the test suite as the only documentation that breaks when it lies. The unit tests for the mapper you found in this lesson should assert the exact input/output shapes you traced. If they don't, that gap is a risk. The integration tests should confirm that the field survives the full round trip. Reading tests with the data trace you built here gives you a much sharper lens: instead of reading tests cold and asking "what is this testing?", you come in already knowing the shapes at each boundary, and the tests either confirm them or reveal that the contract is different from what the code suggests.
