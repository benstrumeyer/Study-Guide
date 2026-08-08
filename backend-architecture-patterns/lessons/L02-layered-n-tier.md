# L02 — Layered and N-Tier Architecture — The Default Structure

> **The blueprint everyone starts with**: Layered architecture is the pattern you are already using, even if you have never heard the name — understanding it consciously is what turns instinct into craft.

**Tier:** Beginner  ·  **Lesson handle:** Refactor the Rung 1 mud endpoint into presentation, service/business, and data-access layers, and state the single dependency rule each layer must obey — then point to the one dependency that still feels backwards.

---

## Intuition

Imagine a restaurant. When you sit down and order, your interaction is entirely with the waiter. You never walk into the kitchen. You certainly never descend into the basement to retrieve your own wine from the cellar. The waiter takes your order, translates it into kitchen language, and hands food back to you. The kitchen takes orders from waiters, cooks the food, and coordinates with the cellar for ingredients. The cellar just stores things and responds to requests from the kitchen.

Now notice the rule that makes this work: communication only flows downward, and responses flow back up. You do not shout through the wall at the chef. The chef does not call you to ask if you want salt. The cellar does not text the waiter directly. Each layer talks only to the layer directly below it. If that rule breaks — if the cellar starts calling diners directly, or if a waiter skips the kitchen and plates food himself — the restaurant descends into chaos. Orders get lost. Food comes out wrong. Nobody knows who is responsible for what.

Layered architecture applies exactly this restaurant logic to software. You divide your application into horizontal bands, each with a single responsibility, and you enforce a rule: a layer may only depend on the layer directly below it. Never upward. Never skip-layer. This one constraint — absurdly simple on paper — is what separates maintainable code from the Big Ball of Mud you met in L01.

---

## What's Actually Happening

### The Three-Layer Model

The version you will encounter most often in textbooks, job interviews, and production codebases has three layers:

**1. Presentation Layer** — also called the UI layer, the interface layer, or (in web APIs) the controller layer. This is everything that touches the outside world: HTTP request parsing, input validation (structural, not business), response formatting, authentication token verification, and routing. The presentation layer knows about HTTP status codes, JSON serialisation, and how to turn a `400 Bad Request` into a sensible error message. It knows nothing about your database, your business rules, or how an order gets fulfilled. It only knows how to receive a call, hand it inward, and format whatever comes back.

**2. Business Layer** — also called the service layer, the domain layer, or the application layer depending on which tradition you are reading. This is where the rules of your problem domain live. "An order cannot be placed if the user's account is suspended." "A transfer between accounts must be atomic." "A discount applies if the cart total exceeds fifty dollars." None of these rules belong in your HTTP handlers, and none of them belong in your SQL queries. They live here, in plain code, expressed as methods on service classes or domain objects. The business layer calls downward into the data-access layer to read and write data, but it has no idea whether that data lives in Postgres, Redis, or a flat file.

**3. Data-Access Layer** — also called the persistence layer, the repository layer, or the DAL. This is the only place in the application that is allowed to speak directly to a database, a file system, a remote API, or any other external storage. It translates between the language of your application (domain objects, plain structs, typed records) and the language of storage (SQL queries, ORM calls, HTTP calls to a third-party service). The data-access layer does not make business decisions. It just reads and writes.

Here is what that looks like in pseudocode for a simple "create order" endpoint:

```
// Presentation Layer — the HTTP handler
function POST /orders (request):
    body = parse_json(request.body)
    validate_shape(body)           // is the JSON even valid?
    user_id = authenticate(request) // who is calling?
    order = OrderService.create(user_id, body.items)
    return 201, json(order)

// Business Layer — the service
class OrderService:
    function create(user_id, items):
        user = UserRepository.find_by_id(user_id)
        if user.account_suspended:
            raise BusinessError("Account suspended")
        if items is empty:
            raise BusinessError("Order must have at least one item")
        total = calculate_total(items)
        order = Order(user_id, items, total, status="pending")
        return OrderRepository.save(order)

// Data-Access Layer — the repository
class OrderRepository:
    function save(order):
        db.execute(
            "INSERT INTO orders (user_id, total, status) VALUES (?, ?, ?)",
            order.user_id, order.total, order.status
        )
        return order.with_id(db.last_insert_id())
```

Each layer is doing exactly one kind of thing. If you need to change how orders are stored, you touch `OrderRepository` and nothing else. If you need to add a new business rule (say, a maximum order size), you touch `OrderService` and nothing else. If you need to change the API response format, you touch the handler and nothing else.

### The Downward Dependency Rule

The rule is exact: **dependencies flow only downward**. The presentation layer depends on the business layer. The business layer depends on the data-access layer. The data-access layer depends on nothing inside your application (only on external libraries like database drivers).

"Depends on" means: imports from, instantiates, or calls. If your business layer imports an HTTP library to make a web request, that is fine — it depends on an external tool, not on a higher layer. But if your business layer imports a class from your controller layer, you have inverted a dependency and broken the rule.

Why does the direction matter? Because of the change propagation graph. When you modify a lower layer, the change can ripple upward to every layer that depends on it. When you modify a higher layer, the change cannot ripple downward — lower layers do not know the higher layers exist. If you let dependencies go in both directions, a change anywhere can ripple anywhere, which is the Big Ball of Mud again.

```mermaid
flowchart TD
    A["Presentation layer<br/>(HTTP parsing, response formatting)"] --> B["Business layer<br/>(domain rules, use cases)"]
    B --> C["Data-access layer<br/>(repositories, SQL, ORM)"]
```

*The one legal direction of dependency — nothing below ever imports from above.*

### Layers vs. Tiers: A Crucial Distinction

Here is a source of confusion that trips up even experienced developers: the word "tier" technically means something different from "layer."

A **layer** is a logical grouping — a way of organising code. Layers are about responsibility and dependency, not about where code runs. Your three layers might all live in the same process, the same file, or even the same class (though that last one defeats the purpose).

A **tier** is a physical deployment boundary — a process, a machine, or a network hop. When your presentation layer runs as a browser application, your business layer runs as an application server, and your data-access layer runs as a database server, you have a **three-tier deployment**. But when your presentation, business, and data-access layers all run inside a single Node.js process, you have a single-tier deployment of a three-layer architecture.

The confusion is that people use "n-tier" as a synonym for "n-layer" in casual speech. When someone says "this is a three-tier app," they usually mean three logical layers, not necessarily three separate physical machines. The distinction starts to matter when you are making deployment decisions — a topic that will be central in L03 when you look at monoliths. For now, carry both definitions: logical (layer) and physical (tier).

The classic three-tier deployment — browser on the client, application server in the middle, database at the back — became the dominant model for web applications in the late 1990s and remained so for over two decades. When people in the industry talk about "the traditional architecture," this is usually what they mean.

### Separation of Concerns Made Concrete

"Separation of concerns" is one of those principles that sounds obvious until you try to apply it and discover you have no idea where the lines go.

Here is a concrete test: look at a piece of code and ask yourself, "what reason would I have to change this?" If the answer has multiple independent motivations, you have mixed concerns.

Consider this code in a handler:

```
function POST /orders (request):
    body = parse_json(request.body)
    user = db.query("SELECT * FROM users WHERE id = ?", body.user_id)
    if user.suspended:
        return 403, json({error: "Account suspended"})
    order = db.query("INSERT INTO orders ...")
    return 201, json(order)
```

Why might you change this function?
- The API response format changes (presentation concern)
- The database schema changes (data-access concern)
- The business rule about suspended accounts changes (business concern)
- The HTTP library changes (presentation concern)

Four independent reasons. Each one affects a different stakeholder: your API consumers, your DBA, your product manager, your platform team. When all four concerns are tangled in one function, any of the four can break the others. Separate them, and each concern becomes independently changeable.

### The Business Layer Depends on the Database: The Weakness

Here is the awkward truth about the three-layer model as most people implement it: the business layer knows it is talking to a database. It calls `UserRepository.find_by_id()` and `OrderRepository.save()` — functions that exist because there is a database underneath. The business layer does not directly write SQL, but it still depends on the data-access layer.

Why is this a problem? Suppose you want to test your business rules. To run `OrderService.create()`, you need `OrderRepository.save()` to work, and `save()` requires a real database connection. You cannot run a unit test of your business logic without a database. Or you have to set up a test database, populate it with fixtures, and tear it down after each test. That is slow, fragile, and annoying.

The deeper issue: your business rules — the most important, most carefully designed part of your application — depend on an infrastructure detail. The database is infrastructure. Business rules should not need to know it exists.

This is the crack in the layered model. It is not fatal, and the layered model remains enormously useful. But it is the motivating problem for the next wave of architectural patterns — hexagonal architecture, the ports-and-adapters model, clean architecture, onion architecture — all of which exist primarily to invert or eliminate this dependency. Those patterns are the subject of higher rungs. For now, name the weakness clearly: **the business layer depends on the data-access layer, which means it depends on your database technology**.

You can mitigate this in the layered model by keeping your repository interfaces thin and consistent, by defining interfaces/contracts for your repositories and injecting them as dependencies, and by writing integration tests that cover the data-access layer separately. But you cannot eliminate the dependency without moving to a more sophisticated architecture.

### Leaky Layers

A leaky layer is one that lets implementation details from a lower layer bleed through into a higher layer.

The most common example: database objects surfacing in the presentation layer. If your handler returns an ORM entity directly as a JSON response, the shape of your database table is now part of your public API. Change the column name, and you break your API. Add a column with sensitive data (say, `password_hash`), and it shows up in your API responses. The database has leaked through every layer and is touching your users.

The fix is to translate between representations at each layer boundary. The data-access layer returns a domain object. The business layer works with domain objects. The presentation layer transforms domain objects into API response shapes (sometimes called DTOs — Data Transfer Objects). Each layer speaks its own language internally and translates at the boundary.

Leaky layers are the most common failure mode of layered architecture in practice. The layered model does not prevent leaking — it only establishes the rule that should prevent it. Enforcement is a human discipline, supported over time by code review culture, linting, and sometimes module boundary tooling.

```typescript
// What leaks out if the handler returns the ORM row directly:
{ id: 42, first_name: "Ada", last_name: "Lovelace", password_hash: "$2b$12$Kx...", created_at: "2024-01-03" }

// The DTO the presentation layer should return instead:
{ id: 42, name: "Ada Lovelace" }
```

### What About Four, Five, or N Layers?

The three-layer model is the canonical version, but nothing prevents you from adding layers. Common additions:

- **Application layer** (between presentation and business): handles use-case orchestration — "run the create-order use case" — separate from the domain rules themselves. This is the distinction that Domain-Driven Design makes between Application Services and Domain Services.
- **Infrastructure layer**: a catch-all for everything external — email sending, payment gateways, message queues, caches. The data-access layer is often one part of a broader infrastructure layer.
- **Anti-corruption layer**: a thin adapter layer that translates between your domain model and a third-party system's model, preventing the third party's concepts from leaking into your domain.

More layers mean more precision about where each concern lives, at the cost of more boilerplate and more crossing of boundaries. For a small application, three layers is almost always the right choice. For a large domain with many external integrations, more granularity starts to pay.

### The Horizontal vs. Vertical Dimension

One thing the three-layer model does not give you out of the box is a way to organise code by feature. Your `UserService`, `OrderService`, and `PaymentService` all live in the business layer together. Your `UserRepository`, `OrderRepository`, and `PaymentRepository` all live in the data-access layer. As the application grows, the layers become landfills — every new feature dumps code into each layer, and the layers themselves become hard to navigate.

The standard response is to organise within each layer by feature or domain area. Instead of a flat `services/` directory, you might have `services/orders/`, `services/payments/`, `services/users/`. This helps, but you are still cutting horizontally first (by layer) and then vertically (by feature). Architectures that cut vertically first — the modular monolith, microservices — become relevant when horizontal layers get unwieldy. That is a topic for much later rungs.

---

## The Workflow (copy this)

When you are building a new feature or untangling existing code into a layered structure, follow this process:

**1. Identify what the feature touches.**
Write down: What does the user send in? What decisions need to be made? What gets read or written? This maps roughly to: presentation (input/output), business (decisions), data-access (reads/writes).

**2. Start with the data-access layer.**
Define what you need to read and write. Write repository functions with clear, boring names: `find_by_id`, `save`, `list_by_user`. Do not put any conditional logic here. The repository should be dumb.

**3. Write the business layer next.**
Call your repositories. Put every business rule here. Write a function per use case: `create_order`, `cancel_order`, `apply_discount`. If a function is getting long, ask whether it is mixing multiple use cases that should be separate functions.

**4. Write the presentation layer last.**
Parse the request. Call the service function. Format the response. Handle errors from the service by translating them into appropriate HTTP status codes. The handler should be short — often ten to fifteen lines.

**5. Check the dependency direction.**
Read every import statement. Each import should point downward or outward (to external libraries). If you find an upward import, it is a bug in your structure.

**6. Check for leaks.**
Trace a response from the database to the API consumer. Does any raw database object or SQL-level concept reach the presentation layer? If yes, add a translation step at the right boundary.

**7. Write a unit test for the business layer in isolation.**
You will probably need to mock or stub your repositories. If mocking is painful, that is the data-dependency weakness showing itself — note it, and do not fight the friction right now. The friction is real information.

---

## Produce the Artifact

You are going to take the Big Ball of Mud endpoint from L01 and refactor it into three layers. If you did not write a specific endpoint in L01, use this representative example — a "submit comment" endpoint that does everything in one place:

```
// THE MUD
function POST /comments (request):
    token = request.headers["Authorization"]
    payload = jwt_decode(token)              // auth logic
    if payload is invalid:
        return 401, {error: "Unauthorized"}

    body = parse_json(request.body)
    if body.text is empty:
        return 400, {error: "Comment cannot be empty"}
    if body.text.length > 1000:
        return 400, {error: "Comment too long"}

    user = db.query("SELECT * FROM users WHERE id = ?", payload.user_id)
    if user.banned:
        return 403, {error: "User is banned"}

    post = db.query("SELECT * FROM posts WHERE id = ?", body.post_id)
    if post is null:
        return 404, {error: "Post not found"}

    comment_id = db.execute(
        "INSERT INTO comments (user_id, post_id, text) VALUES (?, ?, ?)",
        user.id, post.id, body.text
    )
    return 201, {id: comment_id, text: body.text, user: user.name}
```

**Step 1: Write the data-access layer.**

Pull out every database call. Give each its own function in a repository:

```
// Data-Access Layer
class UserRepository:
    function find_by_id(user_id):
        return db.query("SELECT * FROM users WHERE id = ?", user_id)

class PostRepository:
    function find_by_id(post_id):
        return db.query("SELECT * FROM posts WHERE id = ?", post_id)

class CommentRepository:
    function save(user_id, post_id, text):
        id = db.execute(
            "INSERT INTO comments (user_id, post_id, text) VALUES (?, ?, ?)",
            user_id, post_id, text
        )
        return {id: id}
```

No business logic here. Just SQL wrapped in descriptive function names.

**Step 2: Write the business layer.**

Pull out every decision. The business layer calls repositories; it does not write SQL:

```
// Business Layer
class CommentService:
    function submit_comment(user_id, post_id, text):
        if text is empty:
            raise ValidationError("Comment cannot be empty")
        if text.length > 1000:
            raise ValidationError("Comment too long")

        user = UserRepository.find_by_id(user_id)
        if user is null:
            raise NotFoundError("User not found")
        if user.banned:
            raise ForbiddenError("User is banned")

        post = PostRepository.find_by_id(post_id)
        if post is null:
            raise NotFoundError("Post not found")

        comment = CommentRepository.save(user_id, post_id, text)
        return {id: comment.id, text: text, author: user.name}
```

Notice that `CommentService` calls `UserRepository` and `PostRepository` — it depends on the layer below. That is correct and expected.

**Step 3: Write the presentation layer.**

The handler's only job is to translate the HTTP request into a service call, and translate the result (or error) back into HTTP:

```
// Presentation Layer
function POST /comments (request):
    user_id = authenticate(request)         // returns user_id or raises 401
    body = parse_json(request.body)

    try:
        result = CommentService.submit_comment(user_id, body.post_id, body.text)
        return 201, json(result)
    catch ValidationError as e:
        return 400, json({error: e.message})
    catch ForbiddenError as e:
        return 403, json({error: e.message})
    catch NotFoundError as e:
        return 404, json({error: e.message})
```

**Step 4: State the dependency rule for each layer.**

Write out these three sentences, in your own words, from memory:

- The presentation layer may only call into the business/service layer. It must not call repositories or the database directly.
- The business layer may only call into the data-access layer. It must not import HTTP libraries, parse request bodies, or know about response formats.
- The data-access layer may only call external storage (database drivers, HTTP clients to third-party APIs). It must not contain business rules or know about HTTP.

**Step 5: Identify the backwards dependency.**

Now look at `CommentService.submit_comment`. It calls `UserRepository.find_by_id`. That means the business layer — the heart of the application, the place where your domain rules live — depends on `UserRepository`, which is a data-access concern. If you wanted to test `submit_comment` in isolation, you would need a database (or a mock of the repository).

This is the dependency that still feels backwards: **the business layer depends on the data-access layer**. Your most important code depends on your most infrastructural code. The business rules — which should be the stable, permanent core of the application — are coupled to a storage detail that might change.

Name it out loud: "My `CommentService` depends on `UserRepository`, which depends on my Postgres database. I cannot test my business rules without a database, and I cannot swap my database without modifying my service." That tension is real. Note it. You do not solve it at this rung — you solve it when you reach hexagonal and clean architecture in later lessons.

---

## Pitfalls

**1. Putting business logic in the handler.**
The handler grows to fifty lines because it feels faster to just add `if user.banned` right there, next to the other validation.
*Fix:* Any conditional that involves your domain rules — not just "is this field present" but "does this action make sense given the current state of the world" — belongs in the service layer. Move it. The pain of the refactor now will save three times the pain later.

**2. Putting database calls in the handler.**
You just need to check one thing, so you import the ORM directly in the handler. Saves creating a repository.
*Fix:* Create the repository. Even a one-line wrapper. The discipline of never letting the handler touch the database is what keeps the separation intact. The moment you allow one exception, the rule erodes.

**3. Making the repository do business decisions.**
`UserRepository.find_active_non_banned_user(id)` — the repository is doing domain filtering.
*Fix:* The repository fetches by identifier. The service decides what to do with what comes back. Split the `find_active_non_banned_user` into `find_by_id` in the repository and `if user.banned raise ForbiddenError` in the service.

**4. Returning ORM objects from the repository into the presentation layer.**
Your SQLAlchemy model / Hibernate entity / Prisma model comes back from the repository, gets passed through the service unchanged, and gets JSON-serialised in the handler. Now your database schema is your API contract.
*Fix:* Define separate return types at each boundary. The repository returns a domain object (a plain struct or a typed record). The service works with domain objects. The handler transforms the domain object into a response DTO. Each boundary has its own translation step.

**5. Skipping layers because it is "just a simple read."**
A GET endpoint that just needs to return a list of comments goes directly from handler to repository, skipping the service.
*Fix:* For genuinely trivial reads where there are zero business rules, going handler → repository is a pragmatic trade-off many teams accept. But be explicit about the exception — do not let it become the default. The risk is that "trivial" reads later acquire business rules (pagination limits, permission checks, filtering) and nobody moves them to the service layer because the pattern was never established.

**6. Layer-to-layer coupling through concrete classes instead of interfaces.**
`CommentService` directly instantiates `new CommentRepository()`. You cannot swap the repository for a test double or a different implementation.
*Fix:* Inject the repository as a dependency. The service takes a repository in its constructor (or as a function parameter). This is dependency injection — a foundational technique that makes layered architecture testable and flexible. Many frameworks provide DI containers to handle this automatically.

**7. Organizing by layer instead of by feature.**
All repositories in `src/repositories/`, all services in `src/services/`. As the app grows, you navigate across three directories to make one coherent change.
*Fix:* Within each layer, organise by feature or domain area. Or, as the app matures, consider whether a feature-first organisation (where each feature folder contains its own presentation/service/repository files) suits you better. The layered model is about dependency rules, not about directory structure.

---

## Terms Used

- **Presentation layer**: The layer responsible for receiving external input, formatting output, and handling communication protocols (HTTP, gRPC, WebSocket). Also called the controller layer or interface layer.
- **Business layer**: The layer containing domain rules and use-case logic. Also called the service layer, application layer, or domain layer. The "why" of your application lives here.
- **Data-access layer (DAL)**: The layer responsible for reading and writing external storage — databases, file systems, third-party APIs. Also called the persistence layer or repository layer.
- **Tier**: A physical deployment boundary — a process, a machine, a network hop. Distinct from a layer (which is logical).
- **Layer**: A logical grouping of code by responsibility and dependency level. Layers may or may not correspond to physical tiers.
- **Three-tier architecture**: The classic deployment pattern with a client tier, an application server tier, and a database tier.
- **Downward dependency rule**: The constraint that each layer may only depend on layers below it, never above or sideways.
- **Separation of concerns**: The principle that each unit of code should have a single, clearly bounded reason to change.
- **Leaky layer**: A layer that exposes implementation details from the layer below it to the layer above — for example, an ORM entity surfacing in an HTTP response.
- **DTO (Data Transfer Object)**: A plain object used to carry data across a layer boundary, with a shape optimised for that boundary rather than for internal logic.
- **Dependency injection**: The practice of providing a component's dependencies from the outside (via constructor, method, or container) rather than having the component instantiate them itself. Makes layers swappable and testable.
- **Repository pattern**: A data-access pattern in which a class encapsulates all persistence logic for a given domain entity, presenting a collection-like interface (`find`, `save`, `delete`) to the layer above.
- **Domain object**: A plain, in-memory representation of a business entity — not tied to any specific database schema or serialisation format.
- **Anti-corruption layer**: A translation layer that sits between your domain and an external system, preventing the external system's data model and concepts from bleeding into your domain.

---

## Going Deeper

**Before you move to L03, practice these:**

1. Take a real codebase you have access to — a side project, an open-source repo you have used. Find one route handler or controller action. Without touching the code, classify every line: is it presentation, business, or data-access? If a line defies classification, it is almost certainly doing more than one thing.

2. Refactor the comment endpoint from the artifact section — but this time, add a fourth concern: sending a notification email to the post author when a comment is submitted. Where does the email call go? The service layer calls into an infrastructure layer (or a notification service). Notice that the question "where does this go" has a clear answer once the layers exist. In the mud, the answer was "wherever there is space."

3. Write a unit test for `CommentService.submit_comment` that does not touch a real database. You will need to pass in mock versions of your repositories. This exercise will make the data-dependency problem visceral rather than theoretical.

4. Read Martin Fowler's *Patterns of Enterprise Application Architecture* (2002), specifically the chapters on Layering and the Repository pattern. It is dated in its examples but precise in its definitions. The vocabulary in this lesson comes largely from that book.

5. Look up "dependency inversion principle" — the D in SOLID. It is the theoretical grounding for why the business-depends-on-data-access feeling is backwards, and it is the hinge on which hexagonal and clean architectures turn.

**The bridge to L03:**

You now have a codebase organised into three layers — presentation, business, and data-access — all running inside a single application process. Everything compiles together, deploys together, and starts together. When you deploy a new version, all three layers go live at once. When the application crashes, all three layers die together. When traffic spikes, you scale all three together.

This deployment strategy — everything in one process — has a name: the **monolith**. The word carries a vaguely negative connotation in 2020s engineering culture, but that reputation is largely undeserved. A well-layered monolith is a mature, capable system, and most successful software products start as one. L03 will take the layered code you just wrote and examine it as a deployment unit — what its properties are, where its real limits are, and why it dominated software for decades before anyone seriously entertained the alternatives.
