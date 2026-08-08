# L05 — Instrumentation: Auto vs Manual

> **The spectrum from zero-code breadth to hand-crafted meaning**: auto-instrumentation covers every standard library entry point for free; manual instrumentation turns a trace from a list of HTTP and SQL calls into the story of what the system actually tried to do — and the API/SDK split is the design choice that makes both safe to use in shared code.

**Tier:** Intermediate  ·  **Lesson handle:** An instrumentation plan for one service: a table of what auto-instrumentation covers out of the box, three manually added spans at business-meaningful boundaries with their attribute lists, and a note on where the API/SDK split protects shared-code consumers.

---

## Intuition

Imagine you move into a new house and hire a home security company. On the first day, their crew wires every exterior door, every ground-floor window, and the garage with sensors. You did not have to think about it. The crew knows what standard entry points look like — they have done this a thousand times — and they cover all of them in a morning. That is your auto-instrumentation layer: broad, cheap, opinionated about what matters, and complete for everything the vendor already knows about.

But you also own something the crew knows nothing about: a small fireproof safe bolted to the floor of the study closet. The crew will never wire a sensor to it because they have no idea it exists, let alone that it is the thing you actually care about most. If someone breaks in through a window the crew already covered, climbs upstairs, finds the closet, and opens the safe — every motion sensor on every door will be completely silent. The crew covered the plumbing. They did not cover the meaning.

So you buy a camera, mount it yourself over the safe, and label the feed "safe room." Now you have both: the perimeter sensors give you broad, automatic coverage of all the ordinary entry paths, and the camera gives you the precise, business-meaningful view of the one place only you knew to watch.

That is the whole lesson. Auto-instrumentation is the crew wiring the standard entry points — web servers, HTTP clients, database drivers, message queues — all the library-level plumbing. Manual instrumentation is the camera you place over the safe: a span you open yourself around `validateCart`, `applyDiscount`, `authorizePayment`, named by your domain, carrying the attributes that mean something to your business. Neither replaces the other. A mature instrumented service has both, placed deliberately.

---

## What's actually happening

### Auto-instrumentation: agents and instrumentation libraries

When a framework or language ecosystem adopts OpenTelemetry, someone — either the library author or the OTel project's contrib maintainers — writes instrumentation that hooks into the framework's extension points. For a web server this might be middleware. For an HTTP client it might be an interceptor or a monkey-patch. For a database driver it might be a wrapper around the execute call. For a message consumer it might be a decorator around the handler. These hooks emit spans automatically: one span per inbound request, one span per outbound HTTP call, one span per database query, and so on.

In some languages (Java is the canonical example) this goes even further: a Java agent attached at JVM startup can rewrite bytecode for supported libraries without any code change at all. In Python, Ruby, and Node there are packages you install and register at startup that patch the libraries. In Go the story is slightly different because the language does not support runtime bytecode injection, so instrumentation there is more often compile-time library wrapping, but the effect is the same — you wire it once at startup and it quietly covers everything the library author anticipated.

The result is immediate breadth. A brand-new service with zero existing telemetry can go from nothing to fully traced HTTP flows, database queries, and outbound calls in the time it takes to add one dependency and a few lines of startup configuration. For brownfield teams inheriting large codebases, this breadth is the single biggest lever they have.

### The hard ceiling of auto-instrumentation

The breadth is real, but the ceiling is just as real. The agent knows what it was programmed to know. It understands HTTP, SQL, gRPC, and Kafka at the protocol level. It does not understand `validateCart`. It does not know that your service applies three kinds of discount in sequence and that the third one occasionally silently fails. It does not know that the `payment_provider` attribute on the span is important for your SLO slicing. It cannot tell the difference between a successful authorization and a declined one at the business level — it only sees whether the HTTP call to the payment processor returned a 200.

This creates a characteristic symptom: auto-only traces that look technically complete but explain nothing. You can see a 400ms span named `POST /checkout`. Under it you can see a 12ms database read and a 180ms outbound HTTP call to a payment processor. What you cannot see is that 200ms of that 400ms was spent in a coupon-validation loop that ran eight times because of a subtle cache miss. That loop shows up as nothing — it is pure application logic, invisible to the agent.

The traces are not wrong. They are just shallow. They answer the question "what IO did this request touch?" but not "what did the system try to do and where did it go sideways?"

### Manual instrumentation: making traces meaningful

Manual instrumentation is the act of opening spans yourself around the parts of your code that have business meaning. This does not mean instrumenting every function. It means identifying the decision points, the retry loops, the validation gates, the major state transitions — the moments where, if something goes wrong, you will wish you had a named span with context to look at.

A manually created span has the same structure as any other span: a name, a start time, an end time, a status, and a set of attributes. The name is where business meaning lives — `cart.validate`, `discount.apply`, `payment.authorize` are immediately understandable in a trace waterfall, whereas the SQL query text buried in a `db.query` span tells you what the database did but not why.

Attributes are where domain context lives. The auto-instrumentation layer will put `http.response.status_code` and `db.statement` on its spans. Your manual spans carry `order.id`, `discount.code`, `discount.amount_cents`, `payment.provider`, `payment.outcome` — the vocabulary of your domain. When an on-call engineer opens this trace at 2 AM, those attributes let them read the story: the order ID to cross-reference in other systems, the discount code that triggered the unusual path, the payment provider that started returning errors.

Recording exceptions on manual spans is equally important. When you catch an exception inside a span, recording it (the OTel API has a `recordException` method) attaches the exception type, message, and stack trace to the span as a structured event. Setting the span's status to error means the trace waterfall will highlight this span as the failure point. Without those two calls, an exception might be silently swallowed from the trace's perspective — the span completes with no indication anything went wrong, even if your logs are full of stack traces.

```python
with tracer.start_as_current_span("payment.authorize") as span:
    span.set_attribute("payment.provider", "stripe")
    span.set_attribute("order.amount_cents", amount_cents)
    try:
        result = charge(order)
        span.set_attribute("payment.outcome", result.outcome)
    except GatewayTimeout as e:
        span.record_exception(e)
        span.set_status(Status(StatusCode.ERROR, "gateway timeout"))
        raise
```
*A manual span pairs business-meaningful attributes with explicit exception recording — the two calls auto-instrumentation cannot make for you.*

### The spectrum, not the binary

It helps to resist the framing of "auto vs manual" as a choice you make once. It is a spectrum you navigate per service and per code path.

At one end: a thin API gateway that mostly proxies requests. Auto-instrumentation might give you ninety percent of the value with no manual work at all — it is plumbing all the way down.

At the other end: a pricing engine with complex rule evaluation, multi-step discount cascades, and external provider fallbacks. Auto-instrumentation will show you the skeleton (the DB calls, the HTTP calls), but the meaning lives entirely in the business logic. Here, manual spans around each pricing stage carry most of the observability value.

Most services live in the middle. A typical pattern is: let auto-instrumentation cover all the library-level IO, then add manual spans at three to five major business boundaries where the trace would otherwise be unreadable — the boundaries where, if a span were missing, you could not tell from the trace alone what the system tried to do.

### The API/SDK split: the load-bearing design choice

This is the part of OTel's architecture that most engineers overlook until they try to instrument a shared library and realize why it matters.

The OTel API is a thin, lightweight, stable interface for creating spans, recording metrics, and reading/writing context. It has no opinions about where telemetry goes. It has no configuration for exporters or samplers. It is, on its own, essentially a set of no-ops — unless something configures an SDK behind it.

The OTel SDK is the full implementation: the tracer provider with its sampler, the span processors (batch, simple), and the exporters (OTLP, console, whatever). The SDK is configured once, at process startup, by the application owner.

The separation is deliberate and has one primary payoff: a library author can instrument their code against the API — open spans, set attributes, record exceptions — without forcing any particular backend, or any telemetry at all, on the people who use the library.

Consider what happens without this split. If a database driver or an HTTP client baked an SDK into its dependency tree and configured its own exporter, every application that imported it would suddenly have an exporter running, sending data somewhere, possibly conflicting with the application's own telemetry setup. That is intolerable. Library authors have historically avoided adding observability precisely because the cost to consumers was too high.

With the API/SDK split, a library author depends on the OTel API only. When the library runs inside an application that has configured an OTel SDK, its spans flow through that SDK, route to whatever exporter the application chose, and contribute to the application's traces. When the library runs inside an application that has not configured any SDK — or in a test — the API's calls are cheap no-ops. Nothing is exported. Nothing breaks. The library author pays no cost to consumers.

This is what makes "instrument once, decide destination later" real and safe. A shared internal library can be fully instrumented and its spans appear naturally in whatever service uses it, inheriting that service's sampling and exporter config. The library does not need to know or care.

The practical implication for a service author: when you write instrumentation code in a shared module, use only the OTel API surface. Never configure an SDK, never reference an exporter, never set a sampler. Those decisions belong exclusively in the application's startup path, not in shared code.

---

## The workflow (copy this)

**Goal:** produce an instrumentation plan that gives your service both breadth (auto) and meaning (manual) without over-engineering either.

1. **Inventory your stack.** List the frameworks, HTTP clients, database drivers, and messaging libraries your service uses. For each, check whether an OTel instrumentation library or agent covers it. The OTel project and most major vendors maintain registries of supported instrumentation. If it is on the list, you get spans for it automatically once the agent or library is wired up at startup. Mark it "auto-covered."

2. **Stand up the auto layer first.** Add the instrumentation package(s) for your language, wire the agent or registration call at startup, point the exporter at a local Collector or console, and run a single real request. Look at what comes out. You will typically see: one root server span for the inbound request, child spans for each outbound HTTP call, child spans for each database query. This is your baseline.

3. **Read the trace as if you are on call at 2 AM.** Pretend you have never seen this codebase and something is slow. Can you tell from the trace alone what the service was trying to accomplish? Where would you be lost? Each place where you shrug and say "I have no idea what this service was doing here" is a candidate for a manual span.

4. **Identify three to five business-boundary spans.** Name them by what the system is doing, not what the code is doing. `cart.validate` not `CartValidator.validate`. `payment.authorize` not `HttpClient.post`. `discount.apply` not `SELECT * FROM discounts`. These are your manual instrumentation targets.

5. **For each manual span, list the attributes it should carry.** Think about what an on-call engineer would want to look up: IDs (order ID, user ID, tenant ID), outcomes (did this succeed or fail at the business level, not just the HTTP level), values (amount, count, type). Limit yourself — five to ten well-chosen attributes per span are vastly more useful than thirty noisy ones.

6. **Identify exception-recording points.** For each manual span that wraps a step that can fail meaningfully, make sure you record the exception and set the span status to error when it fails. This is often forgotten and it is one of the highest-value habits to build.

7. **Check for shared code.** If any of your manual spans live in modules that are shared across multiple services, confirm that you are using only the OTel API (no SDK, no exporter configuration) in those modules. Document this constraint in the module's readme or as a comment near the instrumentation code.

8. **Document the plan.** Produce the artifact below. It is the single document that tells a new team member (or future you) why the traces look the way they do and what each manual span is for.

---

## Produce the artifact

An instrumentation plan for one service. Fill this template in for your own service.

```markdown
# Instrumentation Plan — [Service Name]

## Auto-instrumentation coverage

| Library / Framework       | What it produces                          | Status        |
|---------------------------|-------------------------------------------|---------------|
| [e.g. Express / Gin / Django]  | Server span per inbound request       | auto-covered  |
| [e.g. node-fetch / axios / net/http] | Client span per outbound HTTP call | auto-covered  |
| [e.g. pg / mysql2 / database/sql] | DB span per query with db.statement | auto-covered  |
| [e.g. amqplib / kafka-node / Kafka.go] | Producer/consumer span per message | auto-covered |
| [any library NOT on the list] | (no spans)                           | NOT covered   |

## Manual span specifications

### Span 1: [span name, e.g. cart.validate]

- **Why:** [what business question this span answers]
- **Location:** [file / function where the span opens and closes]
- **Attributes:**
  - `[attribute.name]` — [what it is, e.g. "order.id: the cart's order identifier"]
  - `[attribute.name]` — ...
  - `[attribute.name]` — ...
- **Error handling:** [what exception is recorded here and what span status is set on failure]

### Span 2: [span name, e.g. discount.apply]

- **Why:** ...
- **Location:** ...
- **Attributes:**
  - `discount.code` — the coupon or promo code being evaluated
  - `discount.type` — percentage, flat, or free-shipping
  - `discount.amount_cents` — the computed reduction in cents
  - `discount.applied` — boolean, whether the discount was successfully applied
- **Error handling:** ...

### Span 3: [span name, e.g. payment.authorize]

- **Why:** ...
- **Location:** ...
- **Attributes:**
  - `payment.provider` — the payment processor name
  - `payment.outcome` — authorized, declined, or error
  - `order.amount_cents` — the total being authorized
- **Error handling:** record exception on network failure; set status to error on decline

## API/SDK split notes

| Module / Package          | Uses API only? | Notes                                              |
|---------------------------|----------------|----------------------------------------------------|
| [shared-domain-lib]       | yes            | Instruments cart and discount spans; no SDK config |
| [main service entrypoint] | SDK configured | Wires sampler, batch processor, OTLP exporter      |
```

---

## Pitfalls

**Pitfall 1: Relying on auto-instrumentation alone and wondering why traces don't explain anything**

The tell: your traces show a wall of `db.query` and `http.client` spans but no span is named after anything in the product spec. When an incident happens, you can see that the request was slow, but not which business step was responsible. Engineers end up going back to logs to reconstruct what happened, defeating the purpose of having traces.

Fix: treat auto-instrumentation as the foundation, not the finished product. Do the "on-call read" step — load a trace and ask whether you could diagnose a real incident from it with no other context. If the answer is no, you have found your manual instrumentation targets.

---

**Pitfall 2: Over-instrumenting manually and drowning in noise**

The tell: there are spans for every private method, every helper function, every loop iteration. The trace waterfall is hundreds of rows deep. It takes longer to find the relevant span than it would to read the source code. Worse, every refactor breaks the span structure, so the instrumentation becomes a maintenance burden rather than an asset.

Fix: manual spans belong at business boundaries, not implementation boundaries. A function that could be renamed or moved without the product's behavior changing probably does not need its own span. Aim for a trace that reads like a product specification, not like a call stack. Five meaningful spans beat fifty noisy ones.

---

**Pitfall 3: A shared library hard-wiring an SDK or exporter onto its consumers**

The tell: a library in your internal registry configures a tracer provider, sets a sampler, or registers an exporter in its initialization code. Services that import it suddenly have telemetry going somewhere unexpected, or the library's SDK configuration conflicts with the application's own SDK setup, producing duplicate spans or broken traces. In some cases the library's exporter silently fails and swallows errors.

Fix: any code that lives in a shared module must depend only on the OTel API. SDK configuration (sampler, processor, exporter) belongs exclusively in the application's startup path. Put a comment and a lint rule if your organization's conventions allow it: "this module uses the OTel API only; never configure a provider here."

---

**Pitfall 4: Forgetting to record exceptions and set span status on error**

The tell: your logs are full of stack traces for a given error, but when you look at the trace, the span in question shows status `unset` and no events. The waterfall shows no red spans. A junior engineer looking at the trace concludes everything succeeded, even though the service returned a 500. The trace and the logs tell contradictory stories.

Fix: any time you catch an exception inside a span — or detect a business-level failure that should mark the span as failed — make two calls: record the exception (attaches the exception type, message, and stack to the span as a structured event) and set the span status to error with a description. These two calls together make traces and alerts trustworthy. Without them, error detection via traces is unreliable.

---

**Pitfall 5: Double instrumentation — auto and manual both covering the same call**

The tell: your trace shows two spans for the same database call — one from the auto-instrumentation layer (named `db.query` with the SQL text) and one from a manual span you added (also wrapping the same call, perhaps trying to give it a better name). You end up with nested duplicates, inflated latency accounting, and confusion about which span to look at.

Fix: understand what the auto layer covers before adding manual spans. If the auto-instrumentation already produces a span for a given call, add context to it via attributes rather than wrapping it in a second span. Manual spans should cover business logic that sits between library calls, not the library calls themselves. When in doubt, look at the auto-only trace first, identify the gaps, and instrument those gaps — not the already-covered points.

---

**Pitfall 6: Naming spans after implementation details instead of business actions**

The tell: the trace waterfall shows spans named `OrderService.process`, `DiscountRepository.findAll`, `HttpClient.executeRequest`. These names mean something to an engineer who wrote this code last week, but they are opaque to anyone else — and they are coupled to the class structure, so every refactor breaks them. More importantly, they answer "what code ran?" not "what was the system trying to accomplish?"

Fix: name spans after business actions and domain concepts: `order.process`, `discount.evaluate`, `payment.authorize`. These names survive refactors, communicate intent to anyone reading the trace, and form a vocabulary that can be shared across services. Think of the span name as the line item on a receipt, not the function name in the call stack.

---

## Terms used

- **Instrumentation** — the act of adding code or agents that make a system emit telemetry.

- **Automatic (zero-code) instrumentation** — an agent or instrumentation libraries that patch known frameworks and clients to emit spans with little or no code change; broad but library-bound.

- **Manual instrumentation** — developer-written spans, attributes, and exception recording around business logic the auto layer cannot see.

- **OTel API** — the lightweight programming surface application and library code depends on to create spans and metrics, independent of any backend.

- **OTel SDK** — the configured implementation of the API (samplers, processors, exporters) wired in once at process startup.

- **API/SDK split** — OTel's design separating the API (depended on by code) from the SDK (the runtime implementation), so libraries can be instrumented without forcing a backend on consumers.

- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.

- **Span attributes** — key-value pairs on a span describing the work (e.g., `http.route`, `db.statement`, `order.id`).

- **Span status** — a span's outcome marker: ok, error, or unset.

- **Span kind** — the role of a span: server (received work), client (called out), producer/consumer (async messaging), or internal (in-process).

- **Trace** — the record of a single request's journey across every service and operation it touched, represented as a tree of spans.

- **Trace waterfall** — the UI rendering of a trace as nested time bars; the wide bar that starts late owns the latency.

- **Semantic conventions** — OTel's standardized dictionary of attribute names and span-naming rules so telemetry is consistent across languages, libraries, and vendors.

- **Telemetry** — the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.

- **Signal** — OTel's term for a category of telemetry (logs, metrics, traces) treated as first-class under a shared data model.

- **Resource** — the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.

- **OpenTelemetry (OTel)** — the open, vendor-neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.

- **Observability** — the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.

---

## Going deeper

**Read:**
- The OTel specification's section on the API vs SDK contract is the primary source for understanding the no-op guarantee. The specification is maintained at opentelemetry.io and is the ground truth for any language implementation.
- Your language's OTel contrib repository lists every auto-instrumentation library available for that ecosystem. Reading the list is itself a useful exercise — it tells you exactly where your coverage ends.

**Practice:**
- Take an existing service, enable auto-instrumentation only, generate ten different requests, and export the traces to a console or local Jaeger instance. Write down every place in the trace where you could not tell what the system was trying to do. That list is your manual instrumentation backlog.
- Instrument a shared internal module against the API only, then run it inside two different services that each configure different exporters. Confirm the module's spans appear in both backends without any change to the module.
- Deliberately cause a business-level failure (a declined payment, an invalid coupon code) and verify that the trace shows a red span, a recorded exception event, and a span status of error — not just an HTTP 4xx from a downstream call.

**Bridge to Rung 6:**
Your spans now carry business meaning — they have names and attributes that tell the story of what the system tried to do. But spans alone are not enough. Complex failures leave breadcrumbs across both traces and logs: the trace shows which step failed; the logs carry the specific error message, the payload that triggered it, the exact line of code. Rung 6 is about making logs first-class and joinable: structuring them as key-value records instead of free text, stamping every log line with the active `trace_id` and `span_id`, and building the pivot from a slow or errored span straight to the log lines that explain it. The instrumentation work you did here — adding `order.id` and `payment.provider` to spans — also tells you exactly which fields belong in your structured logs. The two investments reinforce each other.
