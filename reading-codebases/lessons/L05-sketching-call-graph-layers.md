# L05 — Sketching the Call Graph and the Layers

> **Carry the map, not the territory**: externalizing who-calls-whom into a sketch lets you hold a feature's structure in your hand instead of your head.

**Tier:** Intermediate  ·  **Lesson handle:** A call-graph sketch (boxes = functions/modules, arrows = calls) with each box labeled by layer, at least one boundary crossing marked, and one node's contract annotated from its signature alone.

---

## Intuition

Think about the last time you navigated a city you'd never visited. You had two options: memorize the street grid — every block, every turn, every one-way sign — or carry a subway map.

The subway map doesn't show you every rail tie or every rivet. It doesn't tell you the precise distance between stations in meters or the grade of each tunnel. What it shows you is the *structure*: which lines exist, which stations they connect, where the lines cross. That abstraction — achieved by deliberately omitting almost everything — is exactly what makes it useful. You can hold the whole city's transit network in your head at once. You can plan a route. You can hand the map to someone else and they can navigate too.

A call graph sketch is your subway map for a feature.

When you trace a request through an unfamiliar codebase, your working memory fills up fast. Each function you read pushes the previous function slightly further toward forgetting. After three or four hops you can't recall whether you entered from the HTTP handler or the CLI. After ten hops you've lost the shape entirely and you're reading defensively, re-reading things you already passed, second-guessing yourself.

The failure mode isn't stupidity — it's the architecture of human short-term memory. You are not built to carry a call graph in your head. You are built to look at a physical artifact (or an artifact on a screen) and reason about it.

So you draw. Not beautifully. Not in a diagramming tool with aligned boxes and orthogonal arrows. You draw the way a detective scratches names on a whiteboard: fast, rough, good enough to think with. A box labeled `handleCreateOrder`. An arrow to `OrderService.create`. A box. An arrow to `db.insert`. A double line around that last arrow because it crosses a layer boundary. A note next to `OrderService.create` that reads `(orderId: string, payload: OrderPayload) => Promise<Order> | throws ValidationError`.

That sketch, built in five minutes while tracing, is worth more than thirty minutes of reading-without-externalizing. It is a thing you can look at, hand to a teammate, and say: "Here is the shape. Here is where the logic lives. Here is where the system goes outside itself."

Holding a feature's structure in your head is like memorizing the subway instead of carrying the map. You can memorize it — briefly, for a simple system — but you will forget, you will distort, and you will have nothing to give to the person sitting next to you. The sketch is the artifact that lets you think and communicate at the same time.

---

## What's actually happening

### Draw as you trace — rough boxes and arrows; the act of drawing reveals structure

The most important thing to understand about sketching a call graph is that you do it *while* tracing, not after. Not as a summary step at the end. As you follow execution inward hop by hop (the technique from rung 4), you record what you find.

The act of drawing is generative, not transcriptive. When you commit to drawing a box and naming it, you are forced to decide: what is this thing? Is it a function? A class method? A module? That forced naming surfaces confusion you would otherwise paper over. If you can't name the box in three words, you haven't understood what you're looking at well enough yet.

The arrows between boxes tell a different story. Each arrow represents a call — one place in code where control moves from the caller to the callee. When you draw an arrow, ask yourself: is this an unconditional call, or is it inside a branch? The answer often matters more than the call itself. Two functions that both call `UserRepository.find` are related in a way that matters if you're about to change that repository. Drawing both arrows to the same box makes the relationship visible in a way reading each function in isolation never would.

Keep the sketch rough. The enemy of a useful call graph sketch is perfectionism. If you stop to align your boxes, you've lost the thread of the trace. Use a scrap of paper, a whiteboard, a plain-text file with indented names and `->` arrows, a quick ASCII diagram. The format does not matter. What matters is that the sketch exists outside your head, that you can glance at it while reading, and that you can update it when you discover something that contradicts it.

One practical habit: use abbreviations you'll recognize. `HS` for `HttpServer`, `OS` for `OrderService`, `OR` for `OrderRepository`. The point is not readability for others yet — that comes in the cleanup pass at step 5 of the workflow. The point is speed of capture.

### Layering — transport/handler, service/domain, data-access, and the seams between them

Most production server-side codebases, regardless of language or framework, organize their code into strata. The names vary, the strictness varies, and real codebases often blur the lines — but the underlying structure is recognizable once you know what you're looking at.

**The transport/handler layer** is the edge of the system. It speaks the protocol — HTTP, gRPC, CLI arguments, message queue events, scheduled jobs. Its job is to receive external input, translate it into something the interior of the system can work with, call the appropriate service, and translate the result back into the external format. A well-designed handler is thin: it parses, validates at the wire level, calls one service method, and serializes the response. You'll recognize this layer because it imports framework-specific types — request objects, response objects, decorators for routes, middleware. When you see those imports, you are in the transport layer.

**The service/domain layer** is where the business logic lives. This is the code that knows about your specific problem domain: what it means for an order to be valid, what the rules are for applying a discount, what happens when a payment fails. A well-designed service layer does not know or care whether it's being called from an HTTP handler, a CLI command, or a test. It operates on domain objects and applies rules. You'll recognize this layer because it imports domain types and other services but not framework-specific request/response types, and not raw database clients.

**The data-access layer** is the code that reads from and writes to durable storage. It speaks the language of your database or external store — SQL queries, ORM methods, cache operations, file I/O. A well-designed data-access layer hides the storage technology from the layers above it: the service layer asks "give me the user with this ID" and gets back a domain object, not a database row. You'll recognize this layer because it imports your ORM or database client and contains queries, key constructions, or serialization logic for storage formats.

Between these layers are seams — points where one layer hands off to another. When you cross a seam in your sketch, mark it. Use a double line, a different color, a note — whatever your notation allows. The seam is where the interesting design decisions happened. It's where the codebase's architecture is most visible. A request that crosses three seams will touch three different kinds of complexity, and knowing where those crossings are tells you where to look when something goes wrong.

In clean codebases, the layers are nearly self-evident: the directory structure mirrors the layering (`handlers/`, `services/`, `repositories/`), and imports only flow downward. In messy codebases, the layering is real but implicit — a handler that directly calls an ORM method, a service that builds a raw SQL string, a repository that applies business rules. Your sketch captures what's actually there, not the idealized version. Labeling each box with its actual layer (even if the label is "handler — but also does business logic, weirdly") is part of the diagnostic value of the exercise.

### Contracts from signatures — what a signature tells you without reading the body

Every function has a signature: its name, the names and types of its parameters, its return type, and (in languages that declare them) the errors or exceptions it can raise. These are not decorative. They are a compressed description of the function's contract: what it needs from its caller and what it promises to deliver.

When you reach a function in your trace that is clearly the entry point to a layer you don't need to read deeply — say, a repository method that your service is calling — read the signature and stop. The signature tells you:

- What the caller must provide (parameter types)
- What the callee will return on success (return type)
- What can go wrong (declared exceptions, error return variants, or — in dynamically typed languages — naming conventions like `getOrNull` vs `getOrThrow`)

A signature like `findOrderById(id: OrderId): Promise<Order | null>` tells you everything you need to know to call it correctly: pass an `OrderId` (not a raw string), get back a `Promise`, expect that the result might be null (handle the null case), and if the promise rejects, the throwing is probably for infrastructure failure, not for "order not found." You do not need to read the body to reason about whether your service layer is handling this correctly.

```typescript
async function findOrderById(id: OrderId): Promise<Order | null> {
  // implementation intentionally not read yet —
  // the signature alone tells the caller everything it needs
}
```
*Nothing in the body is needed to call this correctly: the types are the contract.*

The skill here is developing trust in signatures. In a well-typed, well-named codebase, the signature is the contract and the body implements it. Violating the signature — returning something the return type doesn't cover, throwing an exception the type doesn't declare — is a bug, and if you find it you should mark it explicitly in your sketch ("NOTE: throws undeclared DatabaseError"). In a loosely typed or poorly named codebase, signatures lie more often, and you'll learn over time when to verify by reading the body and when to trust the surface.

For your sketch, annotate at least one node's signature explicitly. Write it out, including the types. This forces you to read carefully enough to capture it correctly and signals to anyone reading your sketch what the contract of that layer boundary actually is.

### Boundaries — where the system reaches outside itself

A boundary or seam in the architectural sense is a point where a request crosses from one coherent region to another. The most important boundaries are the ones where the crossing has a cost or a consequence:

**Outbound HTTP/RPC calls** — the system calls another service or API. This crossing introduces network latency, failure modes, and a dependency on something you don't control. In a call graph, this is a box that represents an external service, and the arrow to it should be marked distinctly.

**Queue publish/subscribe** — the system enqueues a message for asynchronous processing. This crossing changes the temporal structure of your call graph: the downstream processing happens in a different execution context, possibly much later. Two boxes that look adjacent in the code are actually separated by time and a transport system.

**Database round-trips** — the system talks to its storage layer. This is usually inside the data-access layer but is worth marking explicitly because it's where transactions begin and end, where latency spikes are concentrated, and where most data-integrity constraints live.

**Module seams** — even within a single process, crossing a module boundary where the module has a declared interface (or should have one) is worth marking. This is where you can ask whether the calling code is properly isolated from the implementation detail.

Marking boundaries on your sketch has a practical benefit: it tells you where to look when something goes wrong. A bug that only appears sometimes is likely to be a bug at a boundary — a race condition across an async crossing, a type mismatch at a network boundary, a null from the database that isn't handled in the service layer. Your sketch with boundaries marked is a map of where the system is likely to be fragile.

A common mistake is to miss a boundary because it's hidden inside a helper or a utility method. The helper is called by the service, the helper calls the repository, but the service looks like it's doing pure computation. Mark the helper's box too, and mark the boundary that the helper crosses. If the helper is one you'd otherwise skip over because it looks like an internal utility, the repository call inside it is the thing you don't want to miss.

### Happy path vs. error and edge branches — keeping them visually distinct

A call graph sketch that only captures the happy path is a partial sketch. The happy path is usually straightforward — the request comes in, the service runs, the data is stored, the response goes out. The interesting structural questions live in the branches:

- What happens when the input is invalid? Where is that validation, and where does the error response come from?
- What happens when the database is unreachable? Does the error propagate to the handler, or is it swallowed somewhere in the middle?
- What happens when the external service call times out?

You don't need to trace every branch as deeply as the happy path. But you do need to mark their existence. On your sketch, draw a dotted arrow or a branch notation at the points where execution can diverge. Even just writing "throws ValidationError → (handled in handler)" next to a service box tells the reader of your sketch that there's a non-trivial control flow path they might care about.

The reason to keep these visually distinct — not merged into the same arrows as the happy path — is that they change the trust model. A layer that handles errors gracefully and a layer that swallows exceptions silently have very different contracts, even if their happy-path signatures look identical. Your sketch should make that visible.

### The spectrum: clean layering to tangled leakage

Real codebases span a wide spectrum. On one end is the clean layered architecture where transport calls service, service calls repository, and nothing ever goes the other way. On this end, reading layers is pleasant: the boundaries are clear, the contracts are enforced by type systems and convention, and your sketch almost draws itself from the directory structure.

On the other end is what practitioners sometimes call a "big ball of mud": functions that call each other in every direction, handlers that embed SQL, repositories that send emails, business logic sprayed across every layer. On this end, your sketch reveals the tangle — and that revelation is itself valuable. You now know you're in a codebase where you cannot trust layer boundaries to hold, where signatures may lie (because the actual behavior is scattered), and where a "simple" change in the handler might have tentacles reaching to the database.

The intermediate territory — which describes most real production codebases — is where layering is partially adhered to: mostly clean, with a few historical shortcuts that nobody has cleaned up. Your sketch lets you map exactly how clean or tangled a given feature's path is. That information directly informs how carefully you need to read before making a change.

When you encounter leaky abstraction — a layer that doesn't actually hide its internals, like a repository that returns raw database rows instead of domain objects, or a service that accepts a request object from the framework — mark it on the sketch. It doesn't mean the code is broken. It means the boundary is porous, and anything that relies on that porousness will break if the leaking layer changes.

---

## The workflow (copy this)

Use this sequence every time you need to understand a feature's structure before reading deeply or making a change.

**1. Trace and draw simultaneously.**

Start from the entry point you identified in rung 4 (the one carrying the behavior you care about). As you read each function, write a box. Label it with the function or method name. When it calls something, draw an arrow. Don't read more than a few lines of any single function before committing the call to your sketch. The sketch is not a summary — it is a live record built alongside the trace.

Work at the level of function calls, not lines of code. You are not transcribing the implementation; you are recording the call structure.

**2. Label each box's layer.**

After drawing a box, decide: is this transport/handler, service/domain, or data-access? Write the label small next to the box. If a function is clearly in one layer, the label is quick. If a function sits ambiguously between layers, that ambiguity is itself the finding — write "handler+service" and note it.

Three labels cover most cases. For systems with additional layers (anti-corruption layers, gateway adapters, event buses, caches), name what you see. Don't force reality into a three-layer schema if the codebase has more structure than that.

**3. Mark every boundary crossing.**

Scan the arrows on your sketch. Every arrow that crosses between layers gets a mark — a double line, a circle, a different color. Every arrow that represents an outbound call (external HTTP, queue publish, database round-trip) gets a distinct mark to indicate it crosses a process boundary. Don't rely on memory for this — the marks are the record.

If you discover a boundary that was hidden inside a helper (a utility function that looks innocent but contains a database call), go back and add that layer to the sketch. The helper gets its own box. The boundary crossing gets its mark.

**4. Annotate one contract from its signature.**

Pick the most important layer boundary your sketch includes — typically the seam between the service and data-access layers, or between the handler and the service. Find the function that sits at that boundary (usually the one the calling layer calls). Read its signature carefully: parameter names and types, return type, any declared errors. Write the signature — abbreviated but type-accurate — next to the box.

This annotation is what distinguishes a sketch from a doodle. It gives the sketch informational density: someone reading it can understand not just the structure but the shape of the contract at the most important crossing.

**5. Verify the sketch is teammate-usable.**

Step back from the sketch — literally, if you're at a whiteboard — and read it as if you didn't make it. Ask:

- Can I follow the request from entry point to storage from this sketch alone?
- Is every layer boundary marked?
- Would a colleague know what the annotated contract means?
- Is the happy path visually distinguishable from the error paths?

If the answer to any of these is no, spend two minutes cleaning the sketch to the point where the answer is yes. This is not vanity — it is the difference between a sketch that helps you communicate and a sketch that only you can decode.

---

## Produce the artifact

Copy this template into a text file, a comment block, a whiteboard photo, or a design doc. Fill it in as you trace.

```
CALL GRAPH SKETCH — [Feature Name]
Traced from: [entry point file + function]
Date / branch: [date, branch or commit]

LEGEND
------
  [ box ]           = function or module
  -->               = calls (happy path)
  --->              = calls (error/edge path)
  [[ box ]]         = layer boundary crossing (internal, e.g. service→repo)
  [[ box ]]~~       = process boundary crossing (DB, external HTTP, queue)
  CONTRACT: ...     = signature annotated at boundary

SKETCH
------

  [HTTP handler: handleCreateOrder(req, res)]           LAYER: transport
          |
          |--> validates req.body shape (inline, not extracted)
          |
          v
  [[ OrderService.create(payload: CreateOrderPayload): Promise<Order> ]]   LAYER: service
  CONTRACT: (payload: { userId: string, items: OrderItem[] })
            => Promise<Order>
            throws: ValidationError (business rules)
                    (infrastructure errors propagate uncaught)
          |
          |--> applyDiscountRules(payload, user)         LAYER: service (internal)
          |
          v
  [[ OrderRepository.insert(order: Order): Promise<OrderId> ]]~~  LAYER: data-access
                                                                   BOUNDARY: DB round-trip
          |
          v
  [[ external: EmailService.sendConfirmation(orderId) ]]~~         BOUNDARY: outbound HTTP
          (called after successful insert, before response)

ERROR PATHS
-----------
  ValidationError thrown by OrderService.create
    --> caught in handleCreateOrder --> 400 response

  DB error from OrderRepository.insert
    --> NOT caught in OrderService (propagates)
    --> caught in framework error middleware --> 500 response

  EmailService failure
    --> NOT caught (fire-and-forget call, failure is silent)
    *** NOTE: silent failure — email may not send on DB write success ***

BOUNDARY SUMMARY
----------------
  1. handler --> service            (module seam, internal process)
  2. service --> repository         (module seam, internal process)
  3. repository --> DB              (process boundary, network)
  4. service --> EmailService       (process boundary, outbound HTTP)

ANNOTATED CONTRACT
------------------
  OrderService.create
    IN:  payload.userId  — string (not validated as existing user ID here)
         payload.items   — OrderItem[] (validated: non-empty, quantities > 0)
    OUT: Promise<Order>  — full Order domain object with generated orderId
    ERR: ValidationError — items empty, quantity <= 0, price mismatch
    NOTE: does NOT check userId existence — caller's responsibility
```

```mermaid
flowchart TD
    H["handleCreateOrder(req, res)<br/>LAYER: transport"] --> S["OrderService.create(payload)<br/>LAYER: service"]
    S --> DR["applyDiscountRules(payload, user)<br/>LAYER: service, internal"]
    S -->|"DB round-trip"| R["OrderRepository.insert(order)<br/>LAYER: data-access"]
    S -->|"outbound HTTP"| E["EmailService.sendConfirmation(orderId)<br/>external"]
```
*The same sketch above, externalized as a diagram — layers labeled, boundary crossings distinguished from internal calls.*

The sketch does not need to be this complete on first pass. Build it iteratively: start with just boxes and arrows, add layer labels on pass two, mark boundaries on pass three, annotate the contract last.

---

## Pitfalls

**Pitfall 1: Drawing every call into uselessness**

The tell: your sketch has thirty or forty boxes for a feature that should be five to eight. You've drawn every helper, every utility call, every string formatter and logger invocation. The sketch looks like a plate of spaghetti and you can no longer follow the main thread.

Fix: Prune to the load-bearing calls. Ask yourself: if this box disappeared, would the feature stop working? If no — if it's logging, formatting, a convenience wrapper — abstract it away. Draw the module or the meaningful semantic boundary, not every function within it. You can always zoom in on a specific sub-section as a separate sketch if needed.

**Pitfall 2: Inventing layers a messy codebase doesn't actually have**

The tell: you've labeled every box "service" or "repository" to match the clean-layering ideal, but the actual imports and calls don't respect those boundaries. The sketch looks orderly but it doesn't reflect what the code does.

Fix: Label what you see, not what you wish were there. If a function labeled "service" contains a raw database query, label it "service (contains DB call)". If a handler directly calls a repository, draw the arrow directly and note the missing layer. A sketch that accurately represents a messy architecture is more useful than a sketch that presents a false tidiness. The messiness is information.

**Pitfall 3: Reading bodies you could have trusted via signature**

The tell: you're twenty minutes into reading the internals of a repository method when you realize you don't actually need to know how the query is built — you just needed to know what it returns and what errors it can throw. Both were in the signature.

Fix: Before descending into a function, read its signature and ask: does this signature fully answer my question? If the question is "what does this give back and what can go wrong?" — the signature usually answers it. Reserve body-reads for when the signature is ambiguous, incomplete, or when you've found a bug and need to verify. Trust the signature until you have a reason not to.

**Pitfall 4: Missing a boundary crossing hidden in a helper**

The tell: your sketch shows the service calling a utility function and you've labeled the utility as "internal" — but the utility is where the database call actually lives. The boundary crossing is invisible on your sketch because you abstracted the helper away.

Fix: Before abstracting away a helper, check what it imports and calls. If a function that looks like an internal utility imports a database client, an HTTP library, or a queue producer, it is a boundary crossing even if it doesn't have "repository" in its name. Make it visible on the sketch. The boundary is defined by what the function reaches out to, not by how it's named.

**Pitfall 5: Treating the sketch as final rather than as a working model**

The tell: you've committed to a design or a PR based on your sketch and then discover mid-implementation that a boundary you marked doesn't actually exist (or does exist where you didn't draw it). You trusted the sketch more than the code.

Fix: The sketch is a working model, not a proof. It is as accurate as the tracing that produced it, and the tracing was intentionally incomplete. Before making a significant change, re-verify the specific nodes and arrows that your change will interact with. Use the sketch to navigate and prioritize reading; don't use it as a substitute for reading the code your change touches.

**Pitfall 6: Stopping at happy-path only and missing silent failures**

The tell: your sketch traces the request from entry to storage cleanly, but the error handling is nowhere on the sketch. Later, a production incident reveals that errors from an external call are silently swallowed — something that a quick scan of the error paths would have shown.

Fix: After sketching the happy path, explicitly ask: at each arrow that represents a fallible operation (network call, database write, external service), where does the error go? Draw the error path with a different notation (dotted line, `--->` arrow, a side-note). Even if you don't trace the error path deeply, marking its existence signals to readers of your sketch that you know it exists and either you checked it or you deliberately left it for later.

---

## Terms used

- **call graph** — a diagram of which functions or modules call which. A directed graph where nodes are functions (or modules, at a higher altitude) and edges represent calls. The sketch you produce in this lesson is an informal call graph.

- **layer / layering** — the separation of a system into strata such as transport/handler, service/domain, and data-access. Each layer is responsible for a distinct concern and (ideally) only calls downward into the layer below it.

- **transport / handler layer** — the edge of the system that speaks an external protocol: HTTP, CLI arguments, queue events, scheduled triggers. Its job is to translate external input into internal domain calls and translate results back.

- **service / domain layer** — the layer where business logic and domain rules live. Knows what operations are valid, what invariants must hold, and what the problem domain looks like in code. Does not know or care about the protocol used to invoke it.

- **data-access layer** — the layer that reads from and writes to durable storage. Speaks the language of the storage technology (SQL, ORM calls, cache keys) and (ideally) hides that technology from the layers above.

- **contract** — what a function or layer promises its callers and expects from its collaborators. Inferable from the signature in a well-designed codebase: the parameter types are what the function requires, the return type is what it delivers, and the declared errors are what it admits can go wrong.

- **signature** — a function's name, parameter names and types, return type, and (where declared) raised errors. The compressed expression of a function's contract.

- **boundary / seam** — a point where a request crosses from one coherent region to another — a layer seam, a process boundary (outbound HTTP, queue publish, DB round-trip), or a module edge. Where complexity and design decisions concentrate.

- **leaky abstraction** — a layer whose boundary doesn't actually hide its internals. The implementation details of one layer become visible and depended upon by the layer above, blurring the layering and making changes to the inner layer risky.

- **control flow** — the order in which functions call one another as a program executes. The call graph captures control flow structure; data flow (rung 6) captures what moves through it.

- **altitude** — how deep you read into a function: skimming for structure and call sites (high) versus reading implementation line by line (low). Signatures are read at high altitude; body-reading is low altitude.

- **happy path** — the normal, successful execution path through a feature, as distinct from error paths and edge-case branches.

- **load-bearing call** — the one call in a function that actually carries the behavior you're investigating. Everything else in that function is scaffolding.

---

## Going deeper

### Read

- The concept of ports and adapters (sometimes called hexagonal architecture) is a formalized version of the layering intuition developed here. The "port" is an explicit interface at a boundary; the "adapter" is the transport-specific implementation. Reading about this pattern will sharpen your ability to recognize clean layer boundaries in the wild.

- In dynamically typed languages (Python, Ruby, JavaScript without TypeScript), signatures carry less information. Reading about duck typing and the conventions these communities use to express contracts (naming conventions, docstrings, type hints, return-type annotations) will help you calibrate how much to trust a signature in these environments.

### Practice

- Take a feature you just shipped or reviewed. Re-trace it from the entry point with the explicit goal of producing a sketch that a colleague could read cold. See how long it takes and where your first draft sketch was inaccurate.

- Find a place in a codebase you know where a layer is clearly leaky. Draw the sketch for that feature. Can you articulate why the leakage exists and what it would cost to fix it?

- Pair with a teammate: you sketch, they navigate. Give them only the sketch — no code — and ask them to answer three questions about the feature from the sketch alone. Where did the sketch fail them? That failure is where your next sketch iteration should focus.

### Bridge to Rung 6

The call graph you've built in this lesson captures *structure* — who calls whom, what layers are crossed, where the boundaries are. But you have only drawn half the picture. Moving through the call graph is control flow; what moves through it is *data*.

At each node in your call graph, a value enters and a value leaves. That value has a shape — a type, a schema — and it transforms as it crosses boundaries. Sometimes the transformation is benign (a DTO becoming a domain object). Sometimes it is a source of bugs (a nullable field that the service layer assumes is never null, or a string that the service layer treats as an enum value that the handler never validated).

Rung 6 teaches you to follow a specific value — say, a user's email address — from where it enters the system to where it is stored, displayed, or transmitted. The call graph sketch you built here is your starting point: it tells you which nodes to visit when following the data. The next question is not just "who calls whom" but "what is passed between them, and how does it change."

When you finish the call graph and find yourself asking "but what is this field and where does it come from?" — that is the moment rung 6 becomes necessary.
