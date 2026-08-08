# Rung 3 — Spans, Traces & Attributes

> **The data model up close**: a span is one named, timed unit of work; a trace is the tree of all spans that make up a single request; and semantic conventions are the shared vocabulary that makes that tree meaningful across every language and vendor.

**Tier:** Novice  ·  **Lesson handle:** Annotate one real trace waterfall (or a faithful sketch): label each span's kind, identify the span that owns the latency, and note for each span whether its key attributes follow OTel semantic conventions or use ad-hoc names that should be fixed.

---

## Intuition

Think about the last time you ordered something online and tracked it obsessively — refreshing the page to watch it move from warehouse to sorting facility to local hub to your door. Every scan event in that tracking system is, conceptually, a span.

Each scan event captures a few specific things. It has a name: "Departed Memphis Distribution Center." It has a timestamp when the event began and a timestamp when it ended — or in the case of a single scan, those two timestamps are essentially the same. It carries attributes: the location code, the carrier agent ID, the package weight, the destination zip. It has a status: did this leg go smoothly, or was there an exception ("delivery attempted, no one home")? And it has a role: is this the origin scan, a transit scan, or a delivery scan? That role shapes how the tracking system interprets the event.

Now imagine all those scan events assembled into a single view. You can see the full journey at a glance. More importantly, you can see *which leg took two days*. The bar from Memphis to Chicago is enormous compared to the bar from Chicago to your local facility. That leg owns the delay. You did not need to read through every line of a log file to find this — the shape of the data made the answer visible.

That is exactly what a distributed trace does for a software request. Each operation in your system — handling an HTTP request, executing a database query, calling a downstream service, running a background job — gets recorded as a span. Those spans assemble into a tree. The tree renders as a waterfall. And the waterfall makes the latency owner immediately visible.

The only difference from package tracking is that a software trace can involve dozens of services, hundreds of spans, and sub-millisecond timings. The structure is the same. A span is a scan event. A trace is the complete journey. Attributes are the metadata on the scan. And semantic conventions are the agreed-upon names for those attributes so that every carrier's scanner — every language, every library, every service — uses the same field names for the same things.

---

## What's actually happening

### The span: one named, timed unit of work

A span is the atomic building block of a trace. It represents a single, bounded operation — something that started, did some work, and finished. The operation might be handling an inbound HTTP request, running a SQL query, sending a message to a queue, calling a remote API, or executing a function you care about.

Every span carries a small, fixed set of fields:

**Name.** A short, human-readable label for the operation. For an HTTP server handler, this is typically the route pattern (`GET /users/:id`), not the actual URL (`GET /users/12345`). Using the route pattern keeps the name low-cardinality — more on why that matters in later rungs. For a database query, the name might be `SELECT users` or the full normalized statement. The name is what shows up as the label on the waterfall bar.

**Start time and end time (duration).** These are precise timestamps, typically in nanoseconds. The span's duration is simply end minus start. This is what makes the waterfall visualization possible — the horizontal position of a bar represents when the span started, and its width represents how long it ran.

**Status.** One of three values: `ok`, `error`, or `unset`. `Unset` is the default and means "nothing was explicitly set" — most backends treat unset the same as ok. `Error` means something went wrong during this span, and the span should carry an event describing the exception. `Ok` is an explicit positive assertion. Setting status deliberately matters because backends use it to color-code spans, drive error rate metrics, and determine whether a trace is a candidate for tail sampling.

**Span kind.** The role this span plays in the distributed system. This is a fixed enumeration with five values, and it significantly changes how backends interpret the span.

**Attributes.** Key-value pairs describing the work. This is where the detail lives.

**Events.** Timestamped points within the span's lifetime — most commonly an exception record, but they can represent any discrete moment worth capturing (a cache hit, a retry attempt).

**Links.** References to other spans outside the direct parent-child relationship — used for fan-in patterns, async queues, and batch jobs where one span is causally related to several others without being their direct parent.

### Span kind: the role matters

Span kind is a small field that carries significant semantic weight. When a backend sees a span, kind tells it what role that span plays in the distributed system, which determines how it should be rendered, how latency should be attributed, and how it connects to other spans.

**Server.** This span received work from a remote caller. An HTTP handler, a gRPC endpoint, a message consumer — these are all server-kind spans. The server span starts when the framework receives the request and ends when the response is sent. It represents the work your service did on behalf of someone else.

**Client.** This span initiated work by calling out to something remote. An outbound HTTP call, a database query, a cache lookup over the network — these are client-kind spans. The client span wraps the full round-trip: from when your code issued the call to when it received the response. Client spans are usually the children of server spans, and they're frequently where you discover latency problems — the database call inside your handler took 800ms.

**Producer.** This span published a message to a queue or event stream. It represents the act of sending, not the act of processing. The producer span starts when your code calls the publish method and ends when the broker acknowledges receipt.

**Consumer.** This span processed a message from a queue or event stream. It represents the act of receiving and handling. Consumer spans are often the starting point of a new sub-trace rooted in an async boundary — they link back to the producer span via a span link rather than a parent-child relationship.

**Internal.** An in-process operation that isn't crossing a network boundary. A utility function, a business logic computation, a cache lookup in memory. Internal spans add detail to what's happening inside a service without implying any remote communication.

Why does kind matter in practice? Because backends use it to reason about service topology. When you see a client span followed by a server span with the same operation name, the backend knows those two services are connected. It can draw a service map. It can compute the "wire time" — the gap between when the client sent and when the server received. Kind is how a generic data model expresses distributed system semantics.

### Attributes: the detail that makes bars meaningful

A waterfall bar with just a name and a duration is useful. A waterfall bar with attributes is powerful.

Attributes are key-value pairs attached to a span. The keys are strings. The values can be strings, booleans, integers, or floating-point numbers, or arrays of any of those. They describe the work the span was doing: which route, which database, which query, which status code, which user action triggered it.

Some attributes are set when the span starts, because you know them upfront — the HTTP method, the route, the target host. Others are set as the work proceeds or finishes — the response status code, the number of rows returned, the cache outcome. OTel's API lets you set attributes at any point before the span ends.

Consider what happens with and without attributes. Without: "This `GET` handler took 340ms." With: "This `GET /users/:id` handler took 340ms, returned HTTP 200, queried the `users` table, received 1 row." The second version lets you filter across thousands of traces to find all slow `GET /users/:id` calls, or all calls that returned HTTP 500, or all calls that hit a specific database instance. Attributes are what make traces queryable, not just viewable.

```json
{
  "name": "GET /users/:id",
  "kind": "SERVER",
  "status": { "code": "OK" },
  "attributes": {
    "http.request.method": "GET",
    "http.route": "/users/:id",
    "http.response.status_code": 200,
    "db.system": "postgresql",
    "db.name": "users"
  }
}
```
*The same span, before and after attributes turn it from a bar with a duration into a filterable record.*

### The trace: a tree of spans sharing one ID

A trace is not a single thing — it is a relationship. Specifically, it is the set of all spans that share the same `trace_id`.

The `trace_id` is a 128-bit random identifier generated when the first span of a request is created. Every subsequent span created during that request's lifetime — whether in the same process or a downstream service — carries the same `trace_id`. That shared ID is what binds all those individual spans into a single logical trace.

The parent-child relationship between spans is expressed via `parent_span_id`. Every span except the root carries the `span_id` of the span that created it. The root span has no `parent_span_id`. This forms a tree: the root span represents the overall request, and each child span represents an operation triggered by the parent. A database call is a child of the handler that issued it. A call to a downstream service is a child of the handler that made it. The downstream service's server span is a child of that client span.

The full structure, then, is:

```
trace_id: abc123 (shared by all)
│
└── [root] GET /checkout — server span (span_id: 001, no parent)
    │
    ├── validate cart — internal span (span_id: 002, parent: 001)
    │
    ├── SELECT cart_items — client span (span_id: 003, parent: 001)
    │
    └── POST /payment-service — client span (span_id: 004, parent: 001)
        │
        └── POST /payment-service — server span (span_id: 005, parent: 004)
            │
            └── charge card — internal span (span_id: 006, parent: 005)
```

Notice that the client span for the payment service call (span_id: 004) and the server span on the payment service (span_id: 005) share the same trace, linked by parent-child. That linkage only exists because the `trace_id` and `parent_span_id` were propagated across the network call — that propagation is the subject of rung 4.

### Reading the waterfall: finding the latency owner

The waterfall is the canonical way to visualize a trace. Time runs left to right. Each span is a horizontal bar. Its left edge is when it started; its width is its duration. Spans are nested vertically to show the parent-child tree.

Reading a waterfall is a practiced skill, but a few rules cover most situations.

**The wide bar that starts late owns the latency.** If the root span took 1,200ms and you see a child span that is 900ms wide and starts 100ms into the request, that child span owns most of the latency. Everything else is noise by comparison. You do not need to reason through the entire waterfall — find the widest bar.

**Nesting shows causality.** A child span cannot start before its parent or end after its parent (in the synchronous case). If a child span runs for 800ms inside a parent that runs for 850ms, the parent was essentially just that child call plus 50ms of overhead. That context helps you understand whether the parent itself is doing expensive work or is just passing through.

**Gaps between siblings show serial overhead.** If one child span ends at T=100ms and the next begins at T=150ms, there is 50ms of unaccounted work in the parent between those two operations. That gap might be fine (business logic, data transformation) or it might be a missing span — work that wasn't instrumented.

**Overlapping siblings show concurrency.** If two child spans start at approximately the same time and run in parallel, the parent issued both calls concurrently. The total latency is bounded by the slower sibling, not their sum. This is a good sign architecturally, but it means the slower of the two concurrent calls controls the parent's duration.

**Short, flat spans after a long one suggest a thundering herd or lock.** A series of spans that each wait for the previous one to finish, where each individual span is fast but their total is slow, often indicates a connection pool exhaustion or a lock on a shared resource.

### Semantic conventions: the shared vocabulary

Here is the fundamental tension in distributed tracing. You want your traces to be meaningful across every language, every library, every service, and every backend. But each of those is built independently by different people who, left to their own devices, will name things differently.

One developer calls the attribute `http.status_code`. Another calls it `http_status`. A third calls it `statusCode`. A fourth calls it `response.status`. All four are recording the same thing — the HTTP response status code — but with four different names. Now try to write a query that finds all 500 errors across your fleet. You can't. You have to know which name each service uses. Cross-service correlation breaks.

Semantic conventions are OTel's answer to this problem. They are a standardized dictionary of attribute names and span-naming rules, published by the OTel project, covering the most common categories of operations: HTTP, databases, messaging, RPC, cloud providers, networking, system-level resources, and more.

When semantic conventions exist for an operation, you use them. The HTTP server span gets `http.request.method`, `url.path`, `http.response.status_code`, and `server.address`. The database client span gets `db.system`, `db.name`, `db.statement`. The messaging producer gets `messaging.system`, `messaging.destination.name`, `messaging.operation`. The names are specified. The semantics are documented. Any backend that understands OTel semantic conventions can interpret your spans correctly, regardless of what language they came from.

Conventions have stability levels. Some attributes are marked stable, meaning OTel commits to not changing them in breaking ways. Others are experimental or in the process of stabilization. The stability level matters when you depend on an attribute in a dashboard or alert — an experimental attribute can be renamed before it stabilizes. The OTel specification documentation lists stability levels for every attribute and every convention group.

Semantic conventions also cover span naming rules. The convention specifies how to construct the span name for each operation type. For HTTP servers, the convention says to use the route pattern (`GET /users/:id`), not the URL (`GET /users/12345`). This keeps span names low-cardinality — they serve as meaningful category labels rather than unique identifiers. For database spans, the convention might specify a normalized form of the query.

### The smell: inventing names where conventions exist

The most common mistake in manual instrumentation is inventing attribute names when a semantic convention already exists for the operation.

Suppose you're adding a span around an HTTP call and you write `span.set_attribute("my_service.http_method", "GET")` and `span.set_attribute("my_service.response_code", 200)`. Those names are reasonable. They are also wrong, in the sense that they fragment your telemetry from every other service that correctly uses `http.request.method` and `http.response.status_code`.

The downstream consequence is concrete: any backend feature, dashboard, query, or alert that uses the standard attribute names will not pick up your spans. Any auto-generated service map or dependency graph that looks for standard HTTP attributes will have a gap where your service should be. You have instrumented your service but cut it off from the ecosystem.

This is not a theoretical concern. It is the most common reason teams complain that their traces are "not useful" — the data is there, the names are just different from what everything else expects. OTel's entire value proposition is that you instrument once and the data works everywhere. That value only materializes if the instrumentation follows the conventions.

The fix is always the same: look up the semantic convention for your operation category before writing attributes. The OTel specification maintains these. Auto-instrumentation libraries handle this for you — they were written against the conventions. The problem arises in manual spans, where a developer writes attributes from memory.

---

## The workflow (copy this)

Use this workflow whenever you need to evaluate or annotate a trace, whether you're reviewing someone else's instrumentation or auditing your own.

**Step 1: Identify the root span.**
Find the span with no `parent_span_id`. This is the entry point of the request — the first operation recorded. In a synchronous web service, this is typically the server span for the inbound HTTP request. Label it as the root.

**Step 2: Label every span's kind.**
Go through each span in the waterfall. Assign its kind: server, client, producer, consumer, or internal. If a span's kind isn't visible in the UI, look at the attributes — client spans typically have attributes like `server.address` or `db.system`; server spans typically have `http.route` or similar. If you can't determine kind from the data, that itself is a finding: the span's kind is missing or mislabeled.

**Step 3: Find the latency owner.**
Scan the waterfall for the widest bar. Note its name, kind, and duration. Then ask: is this bar wide because it's doing a lot of real work, or because something downstream is slow? Trace its children. The latency owner is the span with no child that is even wider — the buck stops there.

**Step 4: Check the span name for each span.**
For every span, ask: is this name a category (route pattern, normalized query) or an instance (actual URL with path parameters, raw user input)? Instance names in span names are almost always a mistake — they make the span name high-cardinality, which breaks aggregation and bloats your backend. Note any spans where the name looks like an instance.

**Step 5: Audit attribute names against semantic conventions.**
For each span, look at its attributes. For every attribute that relates to a well-known operation (HTTP, database, messaging, RPC), check whether the name matches the current stable OTel semantic convention for that attribute. Mark each attribute as "follows convention," "ad-hoc name — should be fixed," or "no convention exists for this (acceptable custom attribute)."

**Step 6: Note any gaps.**
Look for suspiciously long gaps between sibling spans, or for parent spans with long durations that are not explained by their children. These gaps suggest uninstrumented work — operations that should have spans but don't.

**Step 7: Produce the annotated waterfall artifact.**
Using the template in the next section, write out your findings span by span.

---

## Produce the artifact

Copy this template and fill it in for the trace you are annotating. If you don't have a real trace handy, sketch a representative one based on a request flow you know well — the point is to practice the annotation, not to have a perfect trace.

```
TRACE ANNOTATION
================
trace_id: [redact or placeholder]
Root span: [span name]
Total duration: [Xms]

SPAN INVENTORY
--------------

Span: [name]
  Kind: [server | client | producer | consumer | internal]
  Duration: [Xms]
  Start offset: [Xms from trace start]
  Latency owner?: [YES — this span owns the most wall-clock time | no]
  Attributes:
    [attribute key] = [value]  → [follows convention | AD-HOC: should be <correct name> | no convention exists]
    [attribute key] = [value]  → [follows convention | AD-HOC: should be <correct name> | no convention exists]
  Findings: [anything notable — high-cardinality name, missing attributes, wrong kind, etc.]

Span: [name]
  Kind: [...]
  Duration: [Xms]
  Start offset: [Xms]
  Latency owner?: [...]
  Attributes:
    ...
  Findings: [...]

[repeat for each span]

SUMMARY
-------
Total spans: [N]
Latency owner: [span name] — [Xms] of [total]ms
Ad-hoc attributes found: [N] — list them
Gaps (uninstrumented work): [describe any notable gaps]
Span kind issues: [any mislabeled or missing kinds]
```

**Worked example (sketch):**

Imagine a checkout request that calls a payment service. A simplified annotation might look like:

```
TRACE ANNOTATION
================
trace_id: [redacted]
Root span: POST /checkout
Total duration: 920ms

Span: POST /checkout
  Kind: server
  Duration: 920ms
  Start offset: 0ms
  Latency owner?: no — see payment client span
  Attributes:
    http.request.method = POST       → follows convention
    http.route = /checkout           → follows convention
    http.response.status_code = 200  → follows convention
  Findings: none

Span: validate_cart
  Kind: internal
  Duration: 12ms
  Start offset: 5ms
  Latency owner?: no
  Attributes:
    cart.item_count = 3              → no convention exists (acceptable custom)
  Findings: none

Span: SELECT cart_items
  Kind: client
  Duration: 28ms
  Start offset: 18ms
  Latency owner?: no
  Attributes:
    db.system = postgresql           → follows convention
    db.statement = SELECT * FROM ... → follows convention
    db.name = shopdb                 → follows convention
  Findings: none

Span: POST /payment-service
  Kind: client
  Duration: 860ms
  Start offset: 48ms
  Latency owner?: YES — 860ms of 920ms total
  Attributes:
    myHttpMethod = POST              → AD-HOC: should be http.request.method
    targetService = payment          → AD-HOC: should be server.address
  Findings: ad-hoc attribute names break cross-service correlation; fix before shipping

Span: POST /payment-service (payment-svc)
  Kind: server
  Duration: 840ms
  Start offset: 65ms
  Latency owner?: (latency is downstream of this span — see charge_card)
  Attributes:
    http.request.method = POST       → follows convention
    http.route = /payment            → follows convention
  Findings: 17ms wire time between client and server span (65 - 48 = 17ms) — acceptable

Span: charge_card
  Kind: internal
  Duration: 820ms
  Start offset: 80ms
  Latency owner?: YES — this is the real owner; external payment processor latency
  Attributes:
    payment.processor = stripe       → no convention exists (acceptable custom)
    payment.currency = USD           → no convention exists (acceptable custom)
  Findings: latency is expected for external processor; no issue

SUMMARY
-------
Total spans: 6
Latency owner: charge_card — 820ms of 920ms
Ad-hoc attributes found: 2 — myHttpMethod, targetService (both on POST /payment-service client span)
Gaps: none significant
Span kind issues: none
```

---

## Pitfalls

**Pitfall 1: Ad-hoc attribute names where a convention exists**

The tell: you open a span in your backend and see attributes like `httpMethod`, `responseCode`, `dbQuery`, `serviceName` — camel-cased, snake-cased, or otherwise formatted differently from the rest of your traces. Queries that filter on `http.request.method` return no results for this service.

Fix: before writing any attribute for a known operation category (HTTP, DB, messaging, RPC), look up the current OTel semantic convention for that category. Use the exact name specified. If the convention hasn't stabilized yet, use it anyway and note the stability level — it's still better than an invention. The OTel specification is the authoritative source; don't rely on a blog post or a tutorial that may reference an old draft.

**Pitfall 2: Span names that are instances, not categories**

The tell: span names in your waterfall look like `GET /users/12345` or `SELECT * FROM orders WHERE id = 98765` or `process message [uuid-here]`. Every span has a slightly different name. Your backend shows thousands of unique span names instead of a handful of recognizable operations. Aggregation is impossible.

Fix: span names should be the operation category, not the operation instance. For HTTP, use the route pattern (`GET /users/:id`). For database queries, use a normalized or abbreviated form (`SELECT orders`). For message processing, use the topic or queue name. Put the instance-specific data in attributes, where it belongs — `url.full`, `db.statement`, `messaging.message.id`. The name is for humans scanning a list; attributes are for queries and filters.

**Pitfall 3: Mislabeling span kind**

The tell: your service map looks wrong. Client calls are showing up as server spans, creating phantom services. Or internal spans are labeled as client spans, making the system appear to make network calls it doesn't actually make. Latency attribution in the backend is confused.

Fix: be precise about kind. If the span crosses a network boundary by *initiating* a call, it's a client span. If it *receives* a call from a remote, it's a server span. If it publishes to a queue, it's a producer. If it consumes, it's a consumer. If it stays in-process, it's internal. When in doubt, ask: is this span making a network connection, or receiving one, or neither?

**Pitfall 4: One giant span instead of meaningful children**

The tell: your trace has a root span of 2 seconds and nothing else. Or a service has a single span that wraps everything it does — a single `handle_request` span with no children. The waterfall is flat. You can see the request is slow but you cannot see why.

Fix: spans are cheap. Add children for each meaningful sub-operation: the database call, the downstream service call, the cache lookup, the computation step that sometimes takes too long. You don't need to instrument every function — just the ones that could own significant time or that you'd want to filter on in an investigation. A flat trace with one giant span is only marginally better than no trace at all.

**Pitfall 5: Copying attribute names from a stale source**

The tell: your attributes mostly look right but a few are subtly wrong — they match what a tutorial or blog post written two years ago specified, but the semantic conventions have since been updated. For example, some attributes in the HTTP conventions were renamed as the specification stabilized. Your spans use old names that current backends don't recognize for their built-in HTTP features.

Fix: the OTel semantic conventions are versioned and evolve. When starting a new instrumentation effort, always read the current specification rather than copying from a third-party tutorial. Check the stability level of attributes you depend on. When the conventions change, update your instrumentation — usually the changes are additive or rename an experimental attribute on the path to stabilization.

**Pitfall 6: Putting high-cardinality data in span names or the wrong attributes**

The tell: your span count in the backend is enormous relative to your request volume. Each span seems to have a unique name or a unique combination of attributes. Your backend is slow to query, your costs are higher than expected for your traffic, and some queries time out.

Fix: this is a light preview of a concept covered in depth in rung 8, but the basic rule is: never put unbounded values (user IDs, UUIDs, session tokens, raw input) in span names. Be thoughtful about which attributes you set on every span — attributes that are highly unique per request increase the cardinality of the trace data and can impose costs. For now, avoid setting anything in a span attribute that you would not also want to appear in a database index.

---

## Terms used

- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.

- **Span kind** — the role of a span: server (received work from a remote), client (called out to a remote), producer (published to a queue/stream), consumer (processed from a queue/stream), or internal (in-process, no network boundary).

- **Span attributes** — key-value pairs on a span describing the work (e.g., `http.route`, `db.statement`, `http.response.status_code`). The detail that makes a waterfall bar meaningful and queryable.

- **Span status** — a span's outcome marker: `ok`, `error`, or `unset`. `Error` should be set explicitly when the operation failed; backends use it for error rate calculations and sampling decisions.

- **Trace** — the record of a single request's journey across every service and operation it touched, represented as a tree of spans sharing one `trace_id`.

- **trace_id** — the 128-bit identifier shared by every span in one trace. The key that binds disparate spans, across services and processes, into a single logical request.

- **parent_span_id** — the field on a span that points to the span that created it. This establishes the parent-child tree that makes the waterfall visualization possible.

- **Trace waterfall** — the UI rendering of a trace as nested horizontal time bars. The wide bar that starts late owns the latency; nesting shows causality; overlapping siblings show concurrency.

- **Semantic conventions** — OTel's standardized dictionary of attribute names and span-naming rules, ensuring that `http.request.method` means the same thing across Go, Python, Java, and every library that implements it. Enables cross-language dashboards, queries, and backends.

- **Instrumentation** — the act of adding code or agents that make a system emit telemetry, including creating spans, setting attributes, and recording events.

- **Telemetry** — the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.

- **OpenTelemetry (OTel)** — the open, vendor-neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.

- **Trace–log correlation** — stamping `trace_id` and `span_id` onto every log record so you can pivot from a span to its exact logs and back. Enabled by the shared `trace_id` across the request.

- **Context** — the in-process carrier of the currently active span and its trace/span IDs, so new spans attach to the right parent. How spans know their parent without explicit argument threading.

---

## Going deeper

**Read:**
- The OTel specification section on the trace data model covers every field on a span with precise semantics — worth reading once carefully so you understand what each field is and isn't for.
- The semantic conventions section of the OTel specification is the authoritative reference for attribute names. Bookmark it. Check it before writing any attribute name for a known operation category.
- Your backend's documentation for how it renders span kind and semantic convention attributes — understanding how the backend uses this data makes the discipline feel less abstract.

**Practice:**
- Take a production trace from your system (or any trace you can access). Do the full annotation workflow from this lesson. Label every span's kind. Find the latency owner. Audit every attribute. Note every ad-hoc name. Count how many of your spans fully follow conventions and how many don't.
- If you don't have a production trace, write a 5-span sketch of a request you understand — a web request that hits a cache, then a database, then calls a downstream service. Fill in the attribute names you *think* you'd use, then audit them against the semantic conventions. This exercise often surfaces surprising gaps.
- Deliberately add a span with a mislabeled kind to a test service and observe how your backend's service map changes. Understanding the effect of kind on backend interpretation makes you much less likely to mislabel it in production.

**Bridge to rung 4:**
The tree structure described in this lesson only exists when spans across services share the same `trace_id` and correct `parent_span_id` values. But spans in different services run in different processes — sometimes on different machines, in different data centers. How does a downstream service know what `trace_id` to use? How does it know the `span_id` of the upstream client span, so it can set its own `parent_span_id` correctly? The answer is context propagation: the mechanism that serializes the active trace context into a network call so the downstream service can pick it up and continue the same trace. Without propagation, every service starts a fresh, disconnected trace. Rung 4 covers exactly this — and the reason most broken traces are a missing or misconfigured propagation point.
