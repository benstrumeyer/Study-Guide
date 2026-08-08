# Rung 4 — Context Propagation

> **The baton problem**: every hop your request takes is a new process with empty memory — context propagation is the handoff protocol that keeps one request one trace instead of a pile of disconnected fragments.

**Tier:** Novice  ·  **Lesson handle:** A propagation map for one real request path — every hop drawn, every propagation point marked present or absent, the single most likely fragmentation point named, and a concrete fix written down.

---

## Intuition

Picture a relay race. Four runners, each responsible for one leg of the course. The race exists as a continuous event only because the baton passes from hand to hand at each exchange zone. The timers, the judges, the results board — all of them treat the four legs as one race because the baton is the proof of continuity. Now imagine the third runner drops the baton and picks up a completely different one from a bag on the ground. From that point forward, the race officials see two separate races: one that ended at leg two, and a brand new one that started at leg three. The split is invisible to anyone watching only the track. The split is catastrophic to anyone trying to reconstruct what happened.

Context propagation is the relay baton of distributed tracing.

When your frontend calls an API gateway, which calls a backend service, which calls a database and a payment processor — that whole chain is one logical request. The story of that request only makes sense as a single trace, a single tree of spans with a shared trace ID that runs from the first byte received to the last byte returned. But each service is an independent process. Each one starts up with absolutely no knowledge of the request already in flight elsewhere. Without an explicit handoff mechanism, every service would observe that request as a private event — and every service's tracer would assign it a fresh, unrelated trace ID. You would end up with five separate two-second traces instead of one coherent ten-second picture.

The baton in this race is called a context. The exchange zone is called a propagation point. The mechanism for passing the baton through the exchange zone — serializing it onto the wire, reading it back on the other side — is called context propagation. Drop the baton at any exchange zone and the downstream legs of the race become a new, disconnected story.

Most broken traces are not broken because instrumentation is missing. They are broken because one propagation point was missed.

---

## What's Actually Happening

### Context: the in-process carrier

Inside a single running process, OpenTelemetry maintains an object called the **Context**. Think of it as a small, thread-local (or async-local) envelope that the SDK carries alongside whatever code is executing right now. The envelope holds, at minimum, the currently active span — which itself carries the trace ID and span ID that identify where in the trace tree you are.

When you call `tracer.startSpan(...)`, the SDK does not just create a span in isolation. It looks into the current context, finds the parent span ID sitting there, and assigns that as the `parent_span_id` of the new span. This is how the tree gets built automatically. You do not have to manually thread parent IDs through every function call. The context carries that information invisibly alongside the code.

When the span ends, the SDK restores the context to what it was before — typically the parent span becomes active again. Context is a stack. Every new span you start pushes onto it; every span you end pops off of it.

This works beautifully inside one process. The moment you cross a process boundary — making an HTTP call, publishing to a message queue, triggering an async worker — you have a problem. The new process has a completely empty context. It does not know about the trace already in flight. Its tracer will generate a brand new trace ID for whatever spans it creates. The tree breaks.

### The boundary problem in full

Consider Service A receiving an inbound HTTP request. A's SDK creates a root span, puts it in the context, and starts executing. Part of that execution involves calling Service B over HTTP. B is a separate process. When B's server receives that HTTP request, B's SDK looks at B's local context — which is empty, because this is a fresh worker thread or coroutine that has never seen any trace. B's SDK creates a new root span with a new, random trace ID. Everything B does from that point forward belongs to a separate trace that has no connection to A's trace.

When the call graph is later visualized, you see A's trace — complete from A's perspective — and separately, B's trace — complete from B's perspective. The critical fact that B was called by A, that B's latency is a contributing factor to A's total latency, that B's error caused A's error — all of that is gone. You have fragments where you need a whole.

### Propagation: the serialize-out / read-in dance

The fix is straightforward to describe: before Service A sends the HTTP request to Service B, it must serialize the currently active context onto the request. When Service B receives that request, it must read the serialized context and resume it — creating any new spans as children of the span described in the incoming context.

This two-step — serialize out on the sender side, read in on the receiver side — is context propagation.

The exact format used for serialization is called a **propagator**. Different systems have used different propagator formats over the years. The one you should assume everywhere today is the W3C Trace Context standard, which defines two HTTP headers: `traceparent` and `tracestate`.

### W3C Trace Context: traceparent and tracestate

The `traceparent` header encodes four fields separated by hyphens:

1. A version byte (currently always `00`).
2. The trace ID — a 128-bit identifier, hex-encoded, 32 characters. This is the glue that joins all spans of one request into one trace.
3. The parent span ID — the 64-bit ID of the span that is currently active in the sender. This becomes the `parent_span_id` of the first span the receiver creates.
4. The trace flags — one byte of bit flags. The only bit currently specified is bit zero, the **sampling flag**.

A real `traceparent` looks like this (not a specific version, just the structure):

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^ ^^
             version  trace-id (128-bit, hex)   parent-span-id   flags
```

The `tracestate` header is the companion. It carries vendor-specific or additional metadata alongside `traceparent`. Its value is a comma-separated list of `vendor=opaquevalue` pairs. If you are using a backend that needs to attach routing hints or additional context, it puts them here. Critically, a proxy or intermediary must preserve `tracestate` even if it does not understand its contents. Dropping `tracestate` while passing `traceparent` is a common mistake and can cause vendor-specific features to silently break.

### When it works and when it fails

When propagation works correctly, Service B receives the `traceparent` header, extracts the trace ID and parent span ID, and creates its first span as a child of that parent span ID. From the trace backend's perspective, Service A's span and Service B's first span are linked into one tree. The waterfall view shows A's bar, and underneath it, B's bar starting where A made the call. Causality is visible.

When propagation fails, B creates a new root span with a fresh trace ID. The trace backend sees two unrelated traces. There is no way to join them after the fact — the information that would link them was never written anywhere.

```mermaid
sequenceDiagram
    participant A as Service A
    participant B as Service B

    Note over A: Context holds trace_id abc123, span_id 001
    A->>A: inject(context, headers)
    A->>B: HTTP request<br/>traceparent, 00-abc123-001-01
    Note over B: extract(headers) reads trace_id abc123,<br/>parent_span_id 001
    B->>B: startSpan(parent = 001)
    Note over B: New span shares trace_id abc123 - same trace
```
*Inject on the way out, extract on the way in — this is the entire propagation contract.*

The failure is silent. No error is thrown. No warning appears. The tracer happily creates spans, the backend happily stores them, and the only indication something is wrong is that your traces look weirdly shallow and your services look weirdly disconnected in the dependency graph.

### The sampling flag and why it propagates

The sampling flag in `traceparent` is a single bit. When set to `1`, it signals that the trace originator decided to keep this trace. When `0`, it signals keep-or-drop is not decided or the trace was dropped.

Why does this matter downstream? Because if every service made its own independent sampling decision, you would get partial traces. Service A might keep one percent of traces. Service B might keep a different one percent. The intersection — traces that both A and B kept — would be tiny and statistically misleading. Worse, you would often have A's spans with no corresponding B spans, meaning the trace is structurally broken even when stored.

The sampling flag lets the decision propagate. Once the originating service (or head sampler) decides to keep a trace, it sets the flag, and every downstream service that reads `traceparent` should honor that decision. The whole trace either gets kept or gets dropped, not random subsets of it. This is the foundation for understanding rung 8's discussion of head sampling versus tail sampling — the flag is the mechanism, and the sampling strategy determines when and how the flag gets set.

### Failure modes: where propagation actually breaks

Understanding where propagation breaks is more valuable than understanding the happy path. Most real-world trace fragmentation comes from a small set of predictable failure modes.

#### Message queues and async messaging

HTTP clients instrumented by auto-instrumentation typically inject `traceparent` into outgoing headers automatically. But a message queue is not an HTTP call. Publishing a message to Kafka, RabbitMQ, SQS, or any similar system is a different operation: you create a message, you call a publish API, the message sits in a queue, and later — possibly minutes or hours later, possibly on a different machine — a consumer picks it up and processes it.

The queue does not understand `traceparent`. There is no standard mechanism that automatically carries trace context through message metadata unless you explicitly put it there. Most queue client libraries, even when instrumented, create a producer span when the message is published and a consumer span when the message is consumed, but the two spans belong to different traces unless you explicitly propagate the trace context through the message's metadata or header fields.

The producer must read the current context, serialize it, and write it into the message payload or message headers (most queue systems support per-message header maps). The consumer must read those headers, deserialize the context, and set it as the active context before processing begins. If either side skips that step, the consumer starts a fresh root trace and the link to the producer — and to the upstream request that triggered the publish — is gone.

Batch jobs are even trickier. A batch job that processes a hundred messages in a loop could reasonably be treated as one trace (one trace per batch) or as a hundred traces (one per message). There is no universally correct answer. The important thing is that it is an explicit decision, not an accident.

#### Fire-and-forget calls

A common optimization pattern: instead of waiting for a downstream service to respond, you fire off a call and immediately return to the caller. The downstream work happens asynchronously, possibly long after the original request has finished. From the tracing perspective, the original trace is over before the downstream work completes. Even if you propagate `traceparent` into the fire-and-forget call, the downstream spans will complete after the parent span is closed, which causes some backends to display them as orphaned or out-of-tree.

The honest representation is a link rather than a parent-child relationship. OTel supports span links — a mechanism for pointing from one span to another across trace boundaries, when the relationship is causal but not strictly parent-child. For fire-and-forget patterns, a link from the async span back to the originating span conveys the causal relationship without implying synchronous nesting.

#### Libraries and frameworks that rebuild requests

Certain middleware layers, caching proxies, or HTTP client wrappers will read an incoming request and create a new outgoing request rather than forwarding the original. When they do this naively, they copy headers they know about and drop headers they do not recognize. If the library predates W3C Trace Context, or if it was written by someone who did not know about trace propagation, `traceparent` and `tracestate` may simply be omitted from the rebuilt request.

This is hard to detect from the outside. The trace looks fine up until the point where the unaware library is in the call path, then fragments. The fix is to identify those libraries and either configure them to pass arbitrary headers through, or add explicit propagation by injecting context into the request that the library is about to send.

#### Async and thread-pool boundaries inside one process

This failure mode surprises people because it happens entirely within one service, not across a network boundary. It is worth dwelling on.

When you create a thread pool, a Go goroutine, a JavaScript promise chain, or any other async unit of work, the new execution context starts blank unless you explicitly copy the current context into it. The OTel SDK typically provides utilities for doing this — wrapping a function to capture and restore context, or passing a context object explicitly. But if you create a raw goroutine, a raw `CompletableFuture`, or a raw worker thread without propagating context, the new execution context has no active span. Any spans created inside it will be root spans — new traces — even though they are logically part of the same request.

The result is that even a single service can fragment its own traces. A request comes in, the service starts a span, and then hands off work to a thread pool. The thread pool worker starts a new root trace. The span the service started and the spans the worker created are visible in two separate traces. Latency analysis becomes impossible because no tool can see the causal chain.

This is not a propagation-across-network problem. It is a propagation-across-execution-context problem. The solution is always the same: capture the current context before spawning async work, and restore it inside the async work before creating any spans.

### Baggage: propagating application data alongside context

W3C Baggage is a second propagation mechanism, distinct from Trace Context. Where `traceparent` carries the trace identifiers, Baggage carries arbitrary application-level key-value pairs that you want available at every downstream service without having to pass them explicitly through every function signature.

Common use cases: a tenant ID that needs to be accessible deep in a call graph for logging and attribution; a feature flag or experiment ID that needs to be readable by downstream services; a session or user identifier that should flow through for compliance logging.

Baggage is propagated automatically once set. Any span, log, or piece of code in any downstream service can read the baggage values by inspecting the current context. Across network hops, the OTel SDK serializes baggage into a `baggage` header and deserializes it on the other side.

This sounds convenient, but it comes with significant caveats that are worth understanding before you start storing things in it.

First, every baggage item rides every hop. If your baggage contains a large value — a serialized object, a long string — that value is serialized into every outgoing HTTP header, every queue message header, every cross-service call. Multiply that by every request in your system and the overhead becomes real.

Second, baggage reaches untrusted systems. If your call graph passes through a third-party service, an external API, or a service owned by a different organization, baggage headers go along for the ride. If baggage contains anything sensitive — user data, internal identifiers, security tokens — you have just leaked that data to a third party. Unlike span attributes, which stay inside your telemetry backend, baggage is on the wire.

Third, baggage is distinct from span attributes. Setting a value in baggage does not make it an attribute on any span. If you want it to show up in trace queries, you still need to explicitly read it from context and record it as a span attribute. Baggage is a carrier mechanism, not a telemetry mechanism.

The practical rule: put in baggage only what is small, non-sensitive, and genuinely needed by multiple downstream services. Put everything else in span attributes on the specific span that generates it.

---

## The Workflow (Copy This)

This workflow produces the propagation map that is this lesson's handle. It is most useful as a deliberate exercise for a real system you work on — something you can run in a design review or incident retrospective to find the fragmentation point before it causes a production outage.

**Step 1: List every service and component in your request path.**

Start with the outermost entry point — the browser, the mobile client, the external API caller. Follow the request forward through every hop it takes: API gateway, auth service, backend services, databases, caches, external APIs, async workers. Include components you do not own: third-party payment processors, CDN edges, feature flag services. Do not skip anything because it feels minor. Minor hops are where propagation gaps hide.

**Step 2: For each hop, classify the transport.**

Label each arrow between components:
- Synchronous HTTP or gRPC (the happy path — auto-instrumentation usually handles this)
- Synchronous TCP or raw socket (probably not auto-instrumented)
- Message queue / pub-sub (requires explicit metadata propagation)
- Event bus (same as queue — requires explicit propagation)
- Async worker / thread pool / goroutine / promise chain within one service
- Batch job or scheduled task
- Fire-and-forget call
- Third-party / external service (baggage security boundary)

**Step 3: For each hop, mark whether traceparent is propagated.**

For each arrow you drew, answer honestly: does `traceparent` actually travel across this boundary? Check the code, not the assumption. Common traps: "our HTTP framework auto-instruments so of course it propagates" — verify this is true for your specific client library version. "We use a queue SDK that's OTel-instrumented" — verify the producer is injecting headers and the consumer is extracting them.

Mark each hop: propagated (green), not propagated (red), or unknown (yellow).

**Step 4: Identify the most likely fragmentation point.**

Look at your map. Any red or yellow hop is a potential fragmentation point. If you have multiple, rank by traffic volume — the highest-traffic gap will fragment the most traces. If you have a queue between your API tier and your worker tier and it is red, every single asynchronous trace in your system is currently fragmented. That is usually the answer.

**Step 5: Write the fix.**

For each fragmentation point you identify, write down the specific change needed:
- For a queue: which field in the message metadata will carry the serialized context? What specific API calls in the producer inject it? What specific API calls in the consumer extract it?
- For an async boundary in code: which context copy/propagation utility does your SDK provide? Where in the spawn call does it need to be invoked?
- For a library that strips headers: is there a configuration option to allow unknown headers through? Is there an explicit injection point after the library reconstructs the request?

The fix should be specific enough that a different engineer could implement it without asking you questions.

---

## Produce the Artifact

Here is the propagation map template. Fill it out for a real request path in your system — pick the most important user-facing request if you are unsure where to start.

```
## Propagation Map — [Request name / user action]

### Request path

[Draw as a table or ASCII diagram — one row or node per component]

| # | Component              | Transport to next | traceparent propagated? | Notes                          |
|---|------------------------|-------------------|-------------------------|--------------------------------|
| 1 | Browser / client       | HTTPS             | [Yes / No / Unknown]    |                                |
| 2 | CDN / load balancer    | HTTP              | [Yes / No / Unknown]    | Does CDN strip headers?        |
| 3 | API Gateway            | HTTP              | [Yes / No / Unknown]    | Auth injection rewrite risk    |
| 4 | Auth service           | HTTP              | [Yes / No / Unknown]    |                                |
| 5 | Backend service A      | gRPC              | [Yes / No / Unknown]    |                                |
| 6 | Message queue          | Kafka / SQS / ... | [Yes / No / Unknown]    | Metadata field: ____________   |
| 7 | Async worker           | Internal dispatch | [Yes / No / Unknown]    | Thread pool context copy?      |
| 8 | External payment API   | HTTPS             | [Yes / No / Unknown]    | BAGGAGE SECURITY BOUNDARY      |
| 9 | Database               | N/A (leaf)        | —                       | Not a propagation hop          |

### Most likely fragmentation point

Hop # _____ : ______________________________________

Why: ________________________________________________

### Fix

Specific change to implement:
- [ ] Producer injects traceparent into message header field: `___________`
- [ ] Consumer extracts traceparent from message header field: `___________`
- [ ] SDK propagation utility used: `___________`
- [ ] Verify tracestate is preserved (not just traceparent)

### Baggage audit

Items currently in baggage (or proposed):
| Key | Value example | Size | Sensitive? | Reaches external? | Should it be attributes instead? |
|-----|--------------|------|------------|-------------------|----------------------------------|
|     |              |      |            |                   |                                  |
```

When you fill this out for a real system, the propagation map is also a conversation artifact. Walk through it with the team that owns each service. The red hops will generate immediate, actionable work. The yellow hops will generate useful conversations about whether auto-instrumentation has actually been confirmed to work end-to-end. The baggage audit will often reveal items that crept in over time and are now silently riding every request with nobody remembering why.

---

## Pitfalls

**Pitfall 1: Assuming HTTP auto-propagates everywhere**

The tell: your traces look complete across your HTTP services but fragment completely when you add any queue-based or async component. You assume propagation is working everywhere because it works for the easy case.

Fix: explicitly audit every non-HTTP transport. HTTP auto-instrumentation handling `traceparent` injection does not imply that your queue library, your batch job framework, your WebSocket handler, or your server-sent event stream is doing the same. Each one requires its own explicit check. The propagation map exercise exists to make this audit methodical rather than assumed.

**Pitfall 2: Losing context across async execution boundaries within one service**

The tell: a service has spans for the inbound request handling, then a gap, then spans from a worker that look like a fresh root trace with no parent. Everything is in the same service but split across two traces. Latency numbers for the async work are disconnected from the end-to-end trace.

Fix: before spawning any async work — whether a goroutine, a thread pool task, a Promise, a task queue item — capture the current context explicitly and restore it at the start of the async unit. Every OTel SDK provides utilities for this. The exact API differs by language. The invariant is the same: async execution contexts are blank by default; you must carry the baton across the hand-off explicitly.

**Pitfall 3: Dropping tracestate while passing traceparent**

The tell: `traceparent` propagates correctly so traces join up in the trace UI, but vendor-specific features — custom sampling behavior, specific routing hints, certain Collector features — stop working. The problem is invisible in the basic trace view.

Fix: whenever you manually propagate context (writing header values yourself rather than using the SDK's inject/extract APIs), always propagate both `traceparent` and `tracestate` together, even if you do not understand or use `tracestate` values. If your code reads `traceparent` and writes it to a new request, add the same handling for `tracestate`. Better still, use the SDK's TextMapPropagator inject/extract APIs rather than writing headers by hand — they handle both headers automatically.

**Pitfall 4: Putting sensitive data in baggage**

The tell: a team starts using baggage to pass a user's session token, internal authentication state, or PII through the call graph because it is convenient. For a while nothing goes wrong. Then the call graph starts including calls to a third-party service, and baggage headers go with them.

Fix: treat baggage as a shared, semi-public carrier. Before adding any item to baggage, ask: "If this value appeared in a third party's access logs, would that be a problem?" If yes, it does not belong in baggage. Use span attributes for telemetry data (it stays in your backend). Use explicit function parameters or request metadata for values that need to flow through business logic. Reserve baggage for genuinely benign, small, cross-cutting identifiers like tenant IDs or experiment names — and even then, explicitly list the boundary at which baggage stops being propagated.

**Pitfall 5: Confusing baggage with span attributes**

The tell: a developer adds a value to baggage believing it will appear on downstream spans in the trace UI. They look for it in trace queries and cannot find it anywhere. The baggage was propagated correctly but nothing recorded it as telemetry.

Fix: baggage and span attributes are different mechanisms with different purposes. Baggage is a carrier — it moves values around in process and across hops. Span attributes are telemetry — they get recorded in the trace store and become queryable. If you want a baggage value to appear in trace data, you must explicitly read it from context and record it as a span attribute on the specific span where it is relevant. This is a deliberate act. It is not automatic.

**Pitfall 6: Manual header copying that reconstructs only part of the context**

The tell: a developer writes code to manually propagate trace context — they read `traceparent` from an incoming request and write it to an outgoing one. This works for the single-hop case. It stops working when the system adds a second layer of propagation, or when a new OTel feature relies on additional propagators beyond `traceparent`/`tracestate`.

Fix: use the OTel SDK's inject and extract methods — the TextMapPropagator API — rather than reading and writing header names by hand. These methods are configured with the full set of propagators the SDK is registered to use. They handle `traceparent`, `tracestate`, the `baggage` header, and any additional propagators in one call. Manual header copying is fragile and will drift out of sync as the SDK evolves. If you find yourself writing `headers["traceparent"] = ...` by hand, that is a smell — there is almost certainly an SDK method that handles this correctly.

---

## Terms Used

- **Context** — the in-process carrier of the currently active span and its trace/span IDs, so any new span auto-attaches to the right parent. A stack that is pushed when a span starts and popped when it ends.

- **Context propagation** — serializing context across a network or async boundary so a downstream service continues the same trace instead of starting a new one. The two-step: inject on the sender side, extract on the receiver side.

- **W3C Trace Context** — the standard wire format for propagation, using the `traceparent` and `tracestate` HTTP headers. The default propagator in OTel.

- **traceparent** — the W3C Trace Context header carrying the trace ID, parent span ID, and sampling flag across a hop. The four fields: version, trace-id, parent-span-id, trace-flags.

- **tracestate** — the companion W3C header carrying vendor-specific or additional trace state alongside `traceparent`. Must be preserved by intermediaries even if its contents are not understood.

- **Baggage** — a mechanism to propagate arbitrary application key-value pairs (e.g., tenant ID) alongside trace context across hops, with cost and security caveats. Distinct from span attributes; does not automatically become telemetry.

- **Sampling flag** — the bit in `traceparent` that propagates the keep/drop decision so all spans of a trace agree on whether to be recorded. Prevents partial traces from inconsistent per-service sampling.

- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.

- **trace_id** — the identifier shared by every span in one trace, the key that links them into a tree.

- **parent_span_id** — the field on a span pointing to the span that called it, establishing the parent-child trace tree.

- **Span attributes** — key-value pairs on a span describing the work. Recorded as telemetry in the trace store. Distinct from baggage.

- **Trace** — the record of a single request's journey across every service and operation it touched, represented as a tree of spans.

- **Instrumentation** — the act of adding code or agents that make a system emit telemetry.

- **OpenTelemetry (OTel)** — the open, vendor-neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.

---

## Going Deeper

**Read:**
The W3C Trace Context specification is short and worth reading once in full — it clarifies exactly what each field in `traceparent` means and what the requirements are for intermediaries. The W3C Baggage specification is equally brief and defines the precise security model. Both are published at w3.org. The OTel specification's context propagation section describes the TextMapPropagator API and explains the inject/extract contract.

**Practice:**
Take one real request in a system you work on — ideally one that spans at least two services — and run the propagation map exercise from the workflow section above. Do not trust assumptions; look at the actual headers. If you can inspect traffic with a proxy or a tracing debugger, verify that `traceparent` appears on outgoing requests and that the trace IDs match what the upstream service sent. If you have a message queue in the path, verify that the trace context actually appears in the message metadata, not just the HTTP call that triggered the publish.

Try deliberately breaking propagation and watch the trace fragment. Start a span, spawn a goroutine or async callback without capturing context, create a span inside it, and observe in your trace backend that the inner span appears as a root span disconnected from the outer one. Then fix it with the SDK's context propagation utility and verify the trace joins up. Seeing the before and after in a real trace UI cements the concept better than any description.

**Bridge to Rung 5:**
Now that you understand how one request stays one trace across every hop — context in-process, propagation across boundaries, W3C headers on the wire — the next question is: who creates the spans in the first place? So far this lesson has assumed spans exist to be propagated. Rung 5 asks how you decide to create them and what they should contain. The key tension is between **automatic instrumentation**, which gives you broad coverage over known libraries for free, and **manual instrumentation**, which gives you business-meaningful spans around the logic that only you understand. The API/SDK split — the design that lets you instrument library code without forcing a backend on anyone who imports your library — is also Rung 5's territory. Once your traces are whole end-to-end (Rung 4), Rung 5 is about making them rich.
