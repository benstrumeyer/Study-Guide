# Lesson 2 — The Operational Tax, Named

> **What feels like a rename costs nine seconds**: every assumption you didn't notice you were making about a function call collapses the moment you cross a process boundary.

**Tier:** Beginner  ·  **Lesson handle:** A one-line-per-fallacy table listing each of the eight fallacies of distributed computing, the concrete service-to-service failure it predicts, and the rung/pattern that counters it.

---

## Intuition

Imagine you're running a restaurant. Your head chef, the sous chef, and the pastry chef all share one kitchen. When the head chef needs a sauce reduced, she turns around and asks the sous chef, who is three feet away. No miscommunication. No delay. If the sous chef burns the sauce, the head chef sees it immediately and corrects course. If the pastry chef accidentally salts the dessert cream instead of sweetening it, the head chef can stop the plate before it leaves the pass. Every exchange is instant, reliable, and observable — because they all share the same physical space.

Now imagine you expand. You open three locations across the city. The head chef at Location A phones Location B to ask what sauces they have ready. Location B might be mid-service and not pick up. The call might drop. When they do connect, Location B describes their inventory in a slightly different vocabulary because they were trained by a different chef. The phone call itself takes time. The head chef at A cannot see Location B's kitchen, cannot see the pots boiling over, cannot know whether the line cook who answered actually checked the walk-in or just guessed. The information that arrives at Location A is stale by the time it's used. And if Location A sends a special order that Location B starts preparing but then the connection drops before confirmation — who knows if it'll be made?

Nothing about the work itself changed. Sauce reduction is sauce reduction. But the moment it crossed a physical boundary, a dozen invisible assumptions exploded.

Microservices work exactly the same way. An in-process function call is the single kitchen. Two services communicating over a network are the restaurants across the city. The work is the same; the physics of coordination is completely different. The eight fallacies of distributed computing are simply a named list of the assumptions that every engineer carries over from the single-kitchen world — and that will eventually break them in the multi-location world.

The lesson here is not "don't use microservices." It is: **name the tax before you spend it**. Once you can name each assumption, you can engineer around it deliberately rather than discovering it at 2 a.m. when production is down.

---

## What's Actually Happening

### The baseline: what an in-process call gives you for free

Before enumerating what you lose, it helps to be precise about what you silently have when two pieces of code call each other inside the same process.

**Speed.** An in-process call is on the order of nanoseconds to microseconds. It's a CPU instruction that jumps to another memory address. There is no serialization, no socket, no kernel involvement, no routing.

**Reliability.** If the function exists and the process is running, the call reaches it. There is no packet loss, no connection refused, no timeout. The only failures are programmer errors (null dereference, stack overflow) or hardware failure of the entire machine — and if the machine fails, your caller goes down with it anyway, so there is no partial failure to handle.

**Transactionality.** Both the caller and the callee share the same database connection, the same transaction context. If you call a function that writes to the database and then your caller rolls back, the callee's write rolls back too. Consistency is automatic; you don't have to design for it.

**Observability.** A stack trace tells you exactly what happened, in what order, with what arguments. A debugger can step through it line by line. Logs from caller and callee are interleaved in perfect chronological order in the same output stream. There is no mystery about which service handled a request.

When you distribute, you lose all four of these properties. They do not come back automatically. Each one must be re-engineered, and the eight fallacies are the map of exactly where the losses appear.

---

### The eight fallacies, each grounded in a concrete failure

These were originally articulated as a list of false assumptions that developers new to distributed systems make. The point is not historical — the point is that each one describes a real category of production incident. Here they are, taken seriously.

---

#### Fallacy 1: The network is reliable

**What the assumption looks like:** You call a remote service and expect a response, the same way you'd call a function and expect a return value. You write no timeout. You write no retry. You write no handling for "I called it and never heard back."

**What actually happens:** Networks drop packets. Load balancers time out idle connections. A deployment restarts the target process mid-request. A container gets OOM-killed between receiving your request and sending a response. The TCP connection gets established, your payload crosses, the remote service starts processing — and then a GC pause on the remote end causes the connection to be torn down before it responds. From your perspective: you sent a request and the universe swallowed it.

**The concrete failure:** Your service calls the inventory service to check stock before completing a purchase. It waits. And waits. And waits. Because there's no timeout, the calling thread (or goroutine, or event loop slot) sits blocked. Eventually every worker in your thread pool is blocked waiting for inventory. Your service is now unresponsive — not because your code is broken, but because the network was unreliable and you assumed it wasn't.

```mermaid
sequenceDiagram
    participant Caller as OrderService
    participant Callee as InventoryService
    Caller->>Callee: POST /reserve, check stock
    Note over Callee: GC pause, then crash before responding
    Callee--xCaller: response lost
    Note over Caller: No timeout set, thread blocks forever
```
*The caller cannot tell "never received" apart from "received, processed, response lost" — both look identical without a timeout.*

**The counter:** Rung 7 — timeouts, retries, circuit breakers. The pattern is: treat every remote call as if the network might swallow it.

---

#### Fallacy 2: Latency is zero

**What the assumption looks like:** You design a loop that calls a remote service once per item. In local development, you run the service on the same laptop, so the round-trip is a millisecond or two. You iterate over a hundred items. It feels fine.

**What actually happens:** In production, the two services might be in the same datacenter but different machines. A single round-trip might be two to five milliseconds. Across availability zones, ten to twenty milliseconds. Across regions, fifty to two hundred milliseconds. A loop of one hundred items that did one hundred remote calls is now a ten-second operation that was a hundred-millisecond operation locally.

**The concrete failure:** The classic N+1 pattern, distributed. You fetch a list of orders from the order service, then for each order you call the customer service to look up the customer name. One hundred orders, one hundred sequential remote calls. Each call is twenty milliseconds. That's two seconds — for what was a single JOIN in the monolith.

**The counter:** Rung 3 and 4 — boundary design. If you are making N remote calls to answer one question, you may have cut your service boundaries in the wrong place. The medium-term answer is batching, caching, or denormalization. The root answer is questioning whether those two things should be separate services at all.

---

#### Fallacy 3: Bandwidth is infinite

**What the assumption looks like:** You design a service that returns a full entity — every field, every nested object, everything the database row contains — because that's what you'd return from a function. The caller only needs three fields, but the contract returns everything.

**What actually happens:** Bandwidth has a real cost in both dollars and latency. A payload that is 200 KB instead of 2 KB is two orders of magnitude more expensive to transmit. On a hot path called thousands of times per second, this adds up to measurable latency and real cloud bills.

**The concrete failure:** A user profile object grows over time. New engineers add fields. The profile endpoint now returns the user's entire event history embedded in the response because it was convenient for one consumer. Other consumers now pay to receive and deserialize a large payload they discard. Response times for user-profile lookups start creeping upward in a way that is hard to trace because "it's just a profile lookup."

**The counter:** Design lean interfaces. Return only what the consumer needs. If different consumers need different shapes, consider backend-for-frontend patterns (Rung 6). Compression helps but is not a substitute for intentional payload design.

---

#### Fallacy 4: The network is secure

**What the assumption looks like:** You design the external API with authentication — JWTs, API keys, OAuth. But the internal services talk to each other without credentials because "they're internal." You assume that anything inside the network perimeter is trusted.

**What actually happens:** The network perimeter is not as solid as assumed. Misconfigured firewalls, compromised services, insider threats, SSRF vulnerabilities in one service that let an attacker reach others — the internal network is not a fortress. If east-west traffic (service-to-service) is unauthenticated, a compromised service can impersonate any other service, read data it should not see, and trigger operations it should not trigger.

**The concrete failure:** A vulnerability in your public-facing web service lets an attacker issue arbitrary HTTP requests from inside your network. Because the payment service trusts any caller on the internal network without authentication, the attacker calls the payment service directly and triggers refunds to an account they control.

**The counter:** Mutual TLS (mTLS) for service-to-service calls, handled at the infrastructure layer by a service mesh (Rung 6). Zero-trust networking as a principle: authenticate every call regardless of origin.

---

#### Fallacy 5: Topology doesn't change

**What the assumption looks like:** You hardcode the address of a service — an IP address, a hostname, a specific port — because it was easier than setting up service discovery. It works. You move on.

**What actually happens:** Containers restart and get new IPs. Kubernetes assigns new pod IPs on every deploy. Services scale horizontally and now there are five instances, not one. The instance you hardcoded goes away during a rolling deploy. Auto-scaling adds instances whose addresses you never knew.

**The concrete failure:** You deploy a new version of Service A. During the rolling deploy, half the old instances shut down. Service B, which had three of those IP addresses hardcoded into its configuration file, starts failing because two of its three hardcoded targets no longer exist — and the new instances have different IPs it doesn't know about.

**The counter:** Service discovery and service registries (Rung 6). Services register their addresses on startup and discover each other by name, not IP. DNS, environment-variable injection by an orchestrator, or a dedicated service registry are all valid implementations.

---

#### Fallacy 6: There is one administrator

**What the assumption looks like:** You build a company-internal protocol — a custom JSON shape, a specific field naming convention, a version of protobuf — and you assume everyone will upgrade together, because you control everything.

**What actually happens:** In a microservices system, teams deploy independently. This is the whole point. Service A is on version 3 of the shared schema. Service B, owned by a different team, is still on version 2 because they haven't had time to upgrade. Service C is using a slightly different serialization library that interprets a null field differently than the reference implementation.

**The concrete failure:** Team A renames a field in the order event schema from `customerId` to `customer_id` (switching from camelCase to snake_case) because they're standardizing. They deploy. Service B, which was parsing `customerId`, now receives events where that field is missing, interprets the customer as null, and silently writes null to its database for every order processed in the next four hours.

```json
// Before — what Service B's parser expects
{ "eventType": "OrderPlaced", "customerId": "cus_8841", "total": 42.50 }

// After — Team A's independent deploy
{ "eventType": "OrderPlaced", "customer_id": "cus_8841", "total": 42.50 }
```
*Nothing threw an exception — `customerId` was simply absent, and the field silently defaulted to null.*

**The counter:** Backward-compatible schema evolution. Consumer-driven contract testing. Explicit versioning of interfaces. Additive-only changes: add new fields, never remove or rename old ones until all consumers have migrated. This touches Rung 5 (communication contracts) and Rung 8 (event schema evolution).

---

#### Fallacy 7: Transport cost is zero

**What the assumption looks like:** You treat a remote call the same as a function call — there's the operation you want done, and that's all you think about. You don't think about the envelope: serialization, deserialization, HTTP headers, TLS handshake, connection establishment, middleware execution.

**What actually happens:** Every remote call carries an overhead layer that the function call doesn't. JSON serialization and deserialization, while fast, is not free — particularly for large payloads or at high request volumes. TLS handshakes require cryptographic computation. HTTP/1.1 with per-request connection setup adds round-trips. At very high throughput, these overheads become measurable.

**The concrete failure:** A high-frequency internal call — say, a cache lookup service called on every page render — is implemented over HTTP with a fresh connection per request (no connection pooling). Under modest load this is fine. As traffic scales, the cost of establishing thousands of TCP connections per second becomes a visible CPU and latency cost on both sides. The "simple HTTP call" is burning 15% of CPU on TLS overhead alone.

**The counter:** Connection pooling. Binary protocols like gRPC where performance matters. Batching. Caching aggressively at the call site. Understanding where your hottest paths are and being deliberate about transport choice on those paths (Rung 5).

---

#### Fallacy 8: The network is homogeneous

**What the assumption looks like:** You build your services in one language, using one serialization library, communicating over one protocol. You assume all services will stay this way, or at least that any new service will interoperate seamlessly.

**What actually happens:** Microservices invite polyglotism. A team adds a Python service. A third-party vendor provides a service that speaks a different version of the protocol. A legacy service that predates the standardization effort speaks XML where everything else speaks JSON. A new team uses a slightly different date format (RFC 3339 vs Unix epoch) for the same timestamp field.

**The concrete failure:** A Go service sends a timestamp as a Unix epoch integer. A Python consumer, assuming ISO 8601 format, tries to parse it as a string and fails silently, storing every timestamp as zero. The bug is invisible in unit tests (each service tests in isolation), invisible in integration tests (they used a mock), and only surfaces when real data flows end-to-end.

**The counter:** Explicit, versioned, schema-enforced contracts. Anticorruption layers at integration points with legacy or third-party systems. Shared schema registries. Consumer-driven contract testing. This bridges into Rung 3 (boundary design) and Rung 5 (contract discipline).

---

### The four-property asymmetry, stated precisely

The eight fallacies distribute across four lost properties. It's worth naming these cleanly because they map directly forward to later rungs.

**Speed** (Fallacies 2 and 7). A function call is sub-microsecond. A network call in a well-run datacenter is single-digit milliseconds at best. Cross-region can be one hundred milliseconds or more. This is not an optimization problem; it is a physics difference of three to six orders of magnitude. The implication is that the number of remote calls you make matters enormously. An architecture that requires five sequential remote calls to serve one user request has a floor latency of five times the round-trip time of the slowest call. You cannot optimize your way out of that without rethinking the call graph.

**Reliability** (Fallacies 1 and 5). An in-process call either works or it doesn't, and you know immediately. A remote call can: succeed, fail cleanly (connection refused, HTTP 500), or — most dangerously — fail ambiguously. The ambiguous case is: you sent the request, you don't know if it arrived, you don't know if it was processed, you don't know if the response just got lost. This is the "lost response" problem and it is the root of most distributed correctness bugs. Reliability must be re-engineered with timeouts (so you stop waiting), retries (so you try again), and idempotency (so retrying is safe).

**Transactionality** (Fallacy 1, combined with the distributed data model). In a monolith, two writes in the same transaction either both commit or both roll back. In a distributed system, you make two separate network calls to two separate services, each with their own database. There is no global transaction manager. If the first succeeds and the second fails, you have inconsistent state. Re-engineering transactionality requires sagas and the transactional outbox pattern — the subject of Rung 8.

**Observability** (Fallacy 8, broadly). When something goes wrong in a monolith, you have one log stream, one stack trace, one process to attach a debugger to. In a distributed system, a single user request fans out across multiple services. The logs are in different places. The error might have originated three hops back from where it surfaced. Re-engineering observability requires distributed tracing: propagating a unique identifier through every hop so you can reconstruct the full call chain after the fact. This is the subject of Rung 9.

---

### The tax varies by distance

Not all network calls carry the same tax. It helps to think of it as a spectrum.

**Same process, different threads:** No network at all. The function-call model applies fully. The baseline.

**Same machine, different processes (e.g., sidecar container in a pod):** Loopback traffic. Latency is sub-millisecond. Reliability is very high — machine failure takes both down together. Still involves serialization overhead. TCP or Unix domain sockets. Partial failure is theoretically possible but uncommon.

**Same datacenter, different machines:** This is the typical microservices case. Round-trip latency is in the low single-digit milliseconds. Reliability is high but not perfect — machines fail, NICs malfunction, switches have bugs. The full tax applies: timeouts are necessary, the lost-response case is real, observability must be engineered.

**Same cloud region, different availability zones:** Latency climbs to the range of single-digit to low double-digit milliseconds. Network reliability is somewhat lower. This is common for systems that span AZs for redundancy.

**Cross-region:** Latency is fifty to two hundred milliseconds depending on physical distance. This is a qualitatively different regime. Anything that requires synchronous cross-region calls on a hot path will be slow. Cross-region architectures typically push toward async communication and accept eventual consistency rather than paying the synchronous latency tax.

The implication: same-datacenter microservices and global microservices are very different engineering problems. The fallacies apply to both, but the severity of each fallacy's consequences scales with distance.

---

### How the losses map forward through the guide

You do not need to solve all of these at Rung 2. The value of naming them now is that every subsequent rung is, in part, a targeted answer to one of these losses.

| Loss | Root fallacy/ies | Addressed at |
|---|---|---|
| Calls don't arrive or hang | Fallacy 1 (reliability) | Rung 7: timeouts, retries, circuit breakers |
| Too many slow calls | Fallacy 2 (latency) | Rung 3 & 4: boundary and data design |
| Writes are not atomic across services | Reliability + transactionality | Rung 8: transactional outbox, sagas |
| Can't trace what happened | Fallacy 8 (heterogeneity) | Rung 9: distributed tracing, correlation IDs |
| Addresses hardcoded | Fallacy 5 (topology) | Rung 6: service discovery, registries |
| Schema mismatches | Fallacy 6 & 8 | Rung 5: contracts; Rung 3: boundary design |

Carrying this table in your head means you can look at a proposed remote call and immediately ask: which fallacy is most likely to bite here, and have I designed a counter?

---

## The Workflow (copy this)

Use this workflow every time you propose adding a new service-to-service call. It takes about three minutes and prevents hours of production debugging.

**Step 1: Name the call.**
Write down: what service is calling what service, what operation, and whether it is synchronous (caller waits for a response) or asynchronous (caller fires and moves on).

**Step 2: Walk the fallacy checklist.**
For each of the eight fallacies, ask: does this call assume the fallacy is false? Specifically:

1. **Reliability** — What happens if this call never gets a response? Is there a timeout? Is there retry logic?
2. **Latency** — Is this call on a hot path? Is it inside a loop? What is the expected round-trip time at p99, not p50?
3. **Bandwidth** — How large is the payload? Is the consumer using all of it?
4. **Security** — Is this call authenticated? What can a caller do if they can reach this endpoint unauthenticated?
5. **Topology** — Is the target's address hardcoded anywhere? How does the caller discover the target?
6. **Administration** — Who owns the target service? What is the process for evolving the schema?
7. **Transport cost** — How frequently is this called? Is connection pooling in place?
8. **Homogeneity** — Are caller and callee using the same protocol version and serialization format? Is this verified by a contract test?

**Step 3: Identify the top two risks.**
You don't have to solve everything now. Pick the two fallacies most likely to cause an incident for this specific call, and write down what you'll do about each.

**Step 4: Note the forward references.**
If you're deferring a solution (e.g., "we'll add circuit breakers in Rung 7"), make a note so it doesn't get forgotten.

**Step 5: Make the decision explicit.**
Synchronous or asynchronous? Why? This forces you to think about temporal coupling before you write code. If the answer is synchronous, you are accepting that the caller's availability is bounded by the callee's availability. Name that tradeoff.

---

## Produce the Artifact

The handle for this lesson is a fallacy table. Here is the template — fill in the "specific failure" column for your system, and the "our counter" column as you build out rungs 5–9.

```markdown
# Fallacy Table — <Your System Name>

| # | Fallacy | Concrete failure in our system | Counter / Rung |
|---|---------|-------------------------------|----------------|
| 1 | Network is reliable | A call to <ServiceX> hangs indefinitely; caller thread pool exhausted | Timeout + circuit breaker (Rung 7) |
| 2 | Latency is zero | N+1 calls to <ServiceY> inside order loop; 100 orders = 2s on cold path | Batch endpoint + denormalization (Rung 3–4) |
| 3 | Bandwidth is infinite | <ServiceZ> returns full user profile; most callers use 3 fields | Lean response contract; BFF for heavy consumers (Rung 6) |
| 4 | Network is secure | East-west calls unauthenticated; SSRF could reach internal APIs | mTLS via service mesh (Rung 6) |
| 5 | Topology doesn't change | <ServiceA> address hardcoded in <ServiceB> config | Service registry + DNS-based discovery (Rung 6) |
| 6 | One administrator | Field rename in order event broke <ServiceC> silently | Additive-only schema changes; contract tests (Rung 5) |
| 7 | Transport cost is zero | Cache lookup called 10k/s with per-request TLS handshake | Connection pooling; gRPC for high-frequency paths (Rung 5) |
| 8 | Network is homogeneous | Python service parses Go's epoch int as ISO string; timestamps become zero | Schema registry; consumer-driven contract tests (Rung 5) |
```

The power of this artifact is not in filling it out once — it's in revisiting it every time you propose a new integration point. Over time, it becomes a living map of the operational risks your architecture carries.

---

## Pitfalls

**Pitfall 1: Assuming retries are free**
The tell: a service adds retry logic to a POST endpoint and sees occasional duplicate records in the database. Retries are not safe unless the target operation is idempotent — meaning that calling it twice produces the same result as calling it once. A retry on a "create order" endpoint that is not idempotent creates two orders. The fix: either make the endpoint idempotent (accept an idempotency key in the request, deduplicate on the server side) or use the HTTP method semantics correctly (GET and PUT are idempotent by definition; POST is not). Never add retries to a call without first asking whether the callee can safely receive the same request twice.

**Pitfall 2: Ignoring the lost-response case**
The tell: your error handling has two branches — "success" and "error response from the server." What it doesn't handle: the case where you sent the request, the server received and processed it, but the response never made it back (network partition, crash mid-response). From the caller's perspective, this looks identical to "the server never got the request" — but the server did process it. If you retry, you may be sending a duplicate. If you don't retry, you may have a silent partial write. The fix: design for at-least-once delivery with idempotent consumers, or use the transactional outbox pattern (Rung 8). The lost-response case is the hardest part of distributed correctness.

**Pitfall 3: Treating slow as down**
The tell: a service starts responding slowly instead of failing. Callers that only handle "connection refused" or "HTTP 500" keep waiting. Threads pile up. Eventually the caller goes down too. Slow is more dangerous than down because it's contagious — a slow downstream infects your thread pool and propagates the failure upstream. The fix: timeouts on every outbound call (Rung 7). A call that doesn't respond within your SLA budget should be failed fast, not waited on indefinitely. Circuit breakers then prevent you from hammering a slow service repeatedly.

**Pitfall 4: Measuring averages instead of tails**
The tell: your dashboard shows average response time for service calls is 12ms — looks fine. But 1% of calls are taking 3 seconds. That 1% doesn't move the average much, but it means 1 in 100 user requests is slow. At moderate traffic, that's a noticeable UX issue. At high traffic, tail latency can dominate — many users hit a slow request, and if slow requests hold threads, the 1% becomes a 10% or 50% incident. The fix: measure and alert on percentile latency, specifically p99 and p999. Average latency is a vanity metric for distributed systems. This is explored in depth at Rung 9.

**Pitfall 5: Assuming the network failure you tested is the only network failure**
The tell: your integration tests mock the target service to return HTTP 500, and your error handling handles it gracefully. But the real network doesn't just return 500 — it also drops connections silently, closes them mid-stream, returns responses with partial bodies, and causes DNS to time out before the TCP connection is even established. Your mock only tested clean failures; production has messy failures. The fix: chaos engineering tools (even simple ones — randomly delay or drop calls in staging) and a design philosophy that treats every failure mode as eventually possible, not just the ones you've seen.

**Pitfall 6: Letting the fallacy table live only in your head**
The tell: a new engineer joins the team, adds a synchronous call inside a loop to a third-party API, and ships it. They didn't know about the Fallacy 2 issue that bit the team six months ago. The institution's knowledge of the operational tax is not in the codebase. The fix: make the fallacy table (or a version of it appropriate to your system) part of the architecture decision record. New integrations require explicitly naming which fallacies they might trigger and how they're mitigated. Institutional knowledge about distributed systems should be written down, not carried only in senior engineers' heads.

---

## Terms Used

- **Operational tax**: The additional engineering complexity incurred by distributing a system across process boundaries — timeouts, retries, partial failure handling, observability, schema evolution — that is not present in an in-process call.

- **Eight fallacies of distributed computing**: A list of eight false assumptions that engineers commonly make when first building distributed systems: (1) the network is reliable, (2) latency is zero, (3) bandwidth is infinite, (4) the network is secure, (5) topology doesn't change, (6) there is one administrator, (7) transport cost is zero, (8) the network is homogeneous.

- **Network call vs function call**: A function call is a CPU instruction within a single process — sub-microsecond, fully reliable, fully observable, sharing the caller's transaction context. A network call crosses a process boundary via a network stack — millisecond or higher latency, subject to packet loss and topology change, requiring explicit serialization, authentication, and failure handling.

- **Partial failure**: A failure mode unique to distributed systems where one component fails while others continue operating. In a monolith, failure of one component typically brings down the whole process. Distributed systems can have one service fail while its callers remain up — requiring callers to handle the absent dependency gracefully.

- **Temporal coupling**: When a caller must wait for a callee to be available and responsive in order to complete its own operation. Synchronous remote calls create temporal coupling: if the callee is slow or down, the caller is blocked.

- **Idempotency**: The property of an operation where executing it multiple times produces the same result as executing it once. An idempotent operation is safe to retry. Example: setting a value to a specific amount is idempotent; incrementing a value is not.

- **Idempotency key**: A unique identifier included in a request by the caller that allows the server to detect and deduplicate duplicate requests caused by retries.

- **Timeout**: A duration after which a caller gives up waiting for a response. Essential on every outbound network call to prevent indefinite blocking.

- **Retry**: The action of re-issuing a failed or timed-out request. Safe only when the target operation is idempotent.

- **At-least-once delivery**: A messaging guarantee where the system ensures a message is delivered at least once, accepting that it may be delivered more than once. Requires idempotent consumers.

- **East-west traffic**: Network traffic between services inside the same system or datacenter — service to service. Distinguished from north-south traffic (client to system). East-west traffic is often less secured by default and is a distinct security concern.

- **Circuit breaker**: A pattern that stops calling a failing or slow downstream service after a threshold of failures, giving it time to recover. Analogous to an electrical circuit breaker — it trips open to protect the rest of the circuit.

- **Tail latency**: The latency experienced by requests at the high end of the distribution — p99, p999. Tail latency is often far higher than average latency and is the metric that affects real user experience in a distributed system.

- **Distributed tracing**: A technique for tracking a request as it propagates through multiple services, by propagating a unique trace identifier and recording timing and metadata at each hop. Allows reconstruction of the full call path after the fact.

- **Correlation ID**: A unique identifier attached to a request at the entry point of a system and propagated through every service that handles it. Allows all log entries related to one request to be found and correlated across services.

- **Schema**: The formal definition of the structure of data exchanged between services — field names, types, and constraints. Schema evolution compatibility (backward/forward) is essential when services deploy independently.

- **Anticorruption layer**: An adapter that translates between the model of one service (or external system) and the model of another, preventing the assumptions and vocabulary of one from leaking into the other.

- **Consumer-driven contract testing**: A testing approach where each consumer of a service defines the subset of the service's API it depends on, and those contracts are verified automatically on every deploy of the provider service.

- **Service mesh**: Infrastructure layer that handles service-to-service communication concerns (mTLS, retries, circuit breaking, observability) transparently, without requiring application-level code in each service.

---

## Going Deeper

**Read:**
- The original list of the eight fallacies is widely attributed to Peter Deutsch (with James Gosling often cited as adding the eighth). Any treatment of them in the context of Java distributed systems history gives useful color.
- "Designing Distributed Systems" (Burns) covers reliability patterns in depth.
- "Release It!" (Nygard) is the canonical treatment of stability patterns in production: timeouts, circuit breakers, bulkheads. It predates the microservices term but is entirely applicable.

**Practice:**
- Take a system you know — a monolith, a side project, anything — and fill in the fallacy table for one integration point it has or might have. You don't need a microservices system to do this. Any HTTP call to an external API exercises all eight fallacies.
- Find the slowest RPC or HTTP call in any system you work in. Measure its p50, p95, and p99 latency. Notice the gap between p50 and p99. That gap is the tail latency — the part that affects real users disproportionately.

**Bridge to Rung 3:**
The operational tax has a specific consequence for how you draw service boundaries: every remote call you create pays the tax. Therefore, you want remote calls to be fewer, not more. But how do you minimize remote calls without collapsing back into a monolith? The answer is to draw boundaries along business capabilities and bounded contexts — so that the data and operations that are needed together are co-located in the same service, minimizing cross-boundary calls. A service boundary that requires a synchronous chain through three services to complete one business operation is a signal that the boundary is wrong. Rung 3 gives you the tools to find the right boundary in the first place.
