# Lesson 8 — Decoupling With Queues, and the CDN/Load-Balancer Edge

> **The two moves that let your system breathe**: pull expensive work off the synchronous request path with a queue, and push content toward users at the edge with a CDN and load balancer.

**Tier:** Advanced  ·  **Lesson handle:** The design extended with a queue and an edge tier — one piece of work moved to a queue with its delivery semantics and idempotency/dedup scheme, a CDN with what it serves, a load balancer with a named policy, and an explanation of how the app tier was made stateless.

---

## Intuition

Picture a busy restaurant on a Saturday night. Orders come in fast — far faster than any single cook can plate them. Without a system, the waiter would stand at the pass waiting for each dish to be finished before taking the next order. The dining room would grind to a halt. Every spike in demand would collapse the kitchen.

What actually happens is different. The waiter tears off a ticket and clips it to the rail — a long horizontal bar above the hot line. The ticket is the order. The waiter walks away immediately, free to take the next table's order. The cooks pull tickets from the rail at whatever pace they can sustain. During a rush, tickets pile up on the rail; the backlog grows, but the kitchen doesn't explode. When things slow down, the rail empties. The waiter (producer) and the cooks (consumers) are decoupled: they never have to be working at the same speed at the same moment.

That rail is your message queue.

Now add one more detail: at the front door, there is a greeter. Ten identical tables are set up in the restaurant. When a group arrives, the greeter doesn't send everyone to table one and leave the other nine empty. She looks across the floor, finds whichever table is free or least busy, and seats the party there. Every table is stocked with the same menus, the same condiments. It does not matter which table a guest sits at — the experience is identical, because every table is a perfect copy of every other.

That greeter and those interchangeable tables are your load balancer and stateless application servers.

These two images — the ticket rail and the interchangeable tables — carry almost everything this lesson will teach. The rest is mechanics: understanding what can go wrong, what guarantees the rail makes you, and exactly how to make your tables truly interchangeable.

---

## What's actually happening

### The queue and the log — absorbing spikes, decoupling failure

A **message queue** is a buffer that sits between a producer (the thing that creates work) and a consumer (the thing that does the work). The producer writes a message and moves on. The consumer reads from the queue when it is ready. The two sides operate at their own pace.

This one property cascades into several architectural wins.

**Spike absorption.** A producer can write ten thousand messages in ten seconds. The consumer can process them at a steady rate of one hundred per second — it will just take a hundred seconds to drain the backlog. Without a queue, those ten thousand requests would arrive simultaneously at a service that can only handle a hundred per second, and almost all of them would fail. The queue converts a spike in *arrival rate* into a slower, steadier *processing rate*. The producer never slows down; the consumer never overwhelms.

**Independent failure.** If the consumer crashes, messages stay in the queue. When the consumer restarts, it picks up where it left off. The producer never knows the consumer was gone. Without a queue, a downstream service crash either propagates to the caller as an error or forces the caller to implement retry logic. The queue absorbs those failures as a brief processing pause.

**Independent scaling.** If the backlog grows, you add more consumer instances. You don't touch the producer. If the producer publishes less, consumers sit idle — you scale them down. The two sides size to their own workloads.

**Asynchronous processing** is the umbrella name for this pattern. Work that does not need to complete before the user gets a response is a candidate: sending an email after account creation, generating a thumbnail after an image upload, fan-out-on-write to followers' timelines, re-indexing a search document after an edit. The user taps "upload", gets a "processing" confirmation in under a second, and the heavy work happens behind the scenes.

A **log** (also called a message log or event log) is a close cousin of the queue. Where a queue typically deletes a message after it is acknowledged, a log retains messages for a configurable retention window. Consumers track their own position (offset) in the log. Because the data persists, multiple independent consumer groups can replay the same stream — useful when you need an analytics pipeline and a notification service both reacting to the same upload events without coordinating. The tradeoff is storage: a high-throughput log that retains messages for days needs significant disk, and older messages must be actively pruned or tiered.

### Delivery semantics — what the queue promises, and what it costs you

Every queue or log makes a promise about what happens to a message in the face of crashes, network failures, and retries. This promise is called the **delivery semantic**. There are three.

**At-most-once.** The queue sends the message once and does not retry. If the consumer crashes mid-processing, the message is gone. Work may be lost. This is the right choice only when loss is cheap and the overhead of guaranteeing delivery is higher than the cost of losing occasional messages — metrics, telemetry, and low-stakes analytics often accept this.

**At-least-once.** The queue retains the message until the consumer explicitly acknowledges it. If the acknowledgement never arrives — because the consumer crashed, timed out, or the network hiccuped — the queue delivers the message again. This means the consumer *may receive the same message more than once*. At-least-once is the default choice for most work queues because it guarantees no message is lost, but it shifts a burden onto the consumer: the consumer must handle duplicate delivery without performing duplicate work. This is the idempotency requirement, and it is the most commonly skipped step when engineers first add a queue to a system.

**Effectively-once** (also called exactly-once in some systems). The infrastructure ensures each message is processed exactly once, typically by coordinating the consumer's state change with the queue acknowledgement in a transaction. This is expensive and difficult to implement correctly across a distributed system. It is available in some systems under specific conditions but should not be assumed.

The practical takeaway: you will use at-least-once the vast majority of the time. That means every consumer you write must be idempotent.

### Idempotency — doing the same work twice without doing it twice

An operation is **idempotent** if performing it multiple times produces the same result as performing it once. Charging a credit card is not naturally idempotent: if you charge the same card twice with the same amount, the customer is billed twice. Sending an email is not naturally idempotent: two deliveries means two emails in the inbox. Setting a user's status to "active" *is* naturally idempotent: setting it twice leaves it active.

For non-idempotent operations, you need a strategy.

**Dedup key.** Each message carries a unique identifier — typically set by the producer at the time of creation, not by the queue infrastructure. Before the consumer executes the side effect, it checks whether it has already processed a message with that ID. If yes, it skips the work and acknowledges the message. The dedup key is usually stored in a fast key-value store with a TTL long enough to cover the queue's redelivery window. The consumer's logic becomes: "look up this ID, if seen skip, if not seen do the work and record the ID."

**Outbox pattern.** The producer writes the work item to a database table (the outbox) in the *same transaction* as the business-side change. A separate background process (the relay) polls the outbox and publishes messages to the queue, marking each row as published once the queue acknowledges. If the relay crashes mid-publish, it retries — the database row is still unpublished. Because the outbox write and the business change are atomic, you never get a state change without a message or a message without a state change. This eliminates a whole class of phantom-publish and missed-publish bugs that arise from trying to write to a database and a queue in two separate operations.

The dedup key is simpler and works well when the producer can assign stable identifiers. The outbox pattern is more robust when the producer's business logic and the queue must stay in sync.

### Ordering and backlog growth as new failure modes

Two failure modes emerge once you add a queue that engineers often discover the hard way.

**Ordering.** Most queues do not guarantee global ordering, only ordering within a partition or topic. If you need "process event B only after event A for the same user", and your queue fans events across multiple partitions, you may not get that. The fix is to route events for the same entity (user, order, object) to the same partition by using that entity's ID as the partition key — the same idea as the partition key from rung 7. Once you need strict ordering, you pay with reduced parallelism: the only way to guarantee sequence is a single consumer for a single partition.

**Backlog growth.** A queue's backlog is the number of messages waiting to be processed. Under normal conditions the backlog stays near zero — consumers drain it as fast as producers fill it. When the consumer is slow (slow external call, a bug causing retries, upstream latency), the backlog grows. If it grows faster than it drains, messages accumulate indefinitely. The queue's storage fills. In the worst case, very old messages time out their acknowledgement window and are redelivered, making the consumer even slower. The tell is a backlog metric that rises monotonically. The fix is to add consumers, optimize the consumer's hot path, or rate-limit the producer. **Monitor the backlog continuously.** It is the queue's health signal.

### The CDN — caches content near users, slashes origin load

A **CDN (content delivery network)** is a geographically distributed set of servers — called **edge** nodes or points of presence — that cache content closer to the user. Instead of every user in London fetching a JavaScript bundle from a data center in Virginia, the bundle is cached at an edge node in Frankfurt. The round-trip shrinks from ~100 ms to ~5 ms, and your origin server in Virginia handles one fetch per cache population instead of thousands.

CDNs work by acting as a reverse proxy in front of your **origin** (your application server or object storage). The CDN sits at the DNS level: your domain resolves to the CDN, and the CDN either serves from its cache or fetches from your origin and caches the response.

What belongs on the CDN: static assets (images, fonts, CSS, JavaScript), videos, large binary downloads, and any API responses that are the same for all users (a public product catalog, a sports score page). What does not belong on the CDN: personalized content, responses that vary per user or per session, write operations.

The cache key is typically the URL. The CDN respects cache-control headers your origin sends; a `Cache-Control: public, max-age=86400` header tells the CDN to keep the content for one day before re-fetching. Getting these headers wrong is the most common CDN mistake: forgetting to set them leaves your origin exposed to full load, and setting them on personalized endpoints causes users to see each other's data.

The CDN also provides a secondary benefit: DDoS mitigation. Because the CDN absorbs the first hit of traffic and only forwards cache misses to the origin, a volumetric attack that floods your domain hits the CDN's edge, not your servers.

### The load balancer — spreading traffic across an interchangeable tier

A **load balancer** sits in front of your application server tier. Users and CDN cache-misses connect to the load balancer; the load balancer selects a server and forwards the request. The servers never talk directly to the public internet.

Load balancers implement several policies for choosing a server.

**Round-robin.** Requests cycle through servers in order: server 1, server 2, server 3, server 1, server 2... Simple and fair when all requests cost about the same and all servers are equally powerful. Falls apart when requests vary dramatically in cost (a mix of cheap reads and expensive video encodes will pile up on unlucky servers).

**Least-connections.** The load balancer tracks how many open connections each server has and routes the next request to whichever server has the fewest. Better than round-robin when request duration varies significantly. The load balancer needs real-time state to implement this, which adds a small overhead.

**Hashing.** The load balancer hashes some attribute of the request — typically the client's IP address or a session token — and sends all requests with the same hash to the same server. Useful when you need "sticky sessions" — but as you'll see next, sticky sessions are usually a symptom of a design mistake rather than a feature you want.

Load balancers also handle health checks. Every few seconds, the load balancer sends a lightweight probe to each server. If a server stops responding, the load balancer removes it from the pool and stops sending traffic. When the server recovers, it is added back. This gives you **horizontal scaling** without manual intervention: add servers to the pool and the load balancer starts using them; remove them and it stops.

### Statelessness — the quiet prerequisite

Here is the thing that breaks load balancers silently: servers that hold state in memory.

Suppose your application stores each user's session in a hash map in the server process's memory. User Alice authenticates, her session lands on server 2. Her next request gets routed to server 3. Server 3 has no memory of Alice's session. She appears logged out. You've accidentally created a system that only works if Alice's requests always hit the same server — which means you need sticky sessions (IP hashing), which means you can't freely route traffic, which means you can't freely remove or add servers, which means you've lost horizontal scaling.

The fix is to make your application servers **stateless**: they hold no session state or user-specific data between requests. Everything that needs to survive across requests lives in a shared store — a database, a cache, or a session store that all servers can read. A server becomes interchangeable with every other server. The load balancer can send any request to any server. A server can crash and restart without any user noticing. You can add ten more servers during a spike and they immediately start handling real traffic.

Statelessness is not just a nice property — it is the *prerequisite* for everything the load balancer promises. Without it, your horizontal scaling tier is an illusion.

Making an existing stateful app stateless often means: moving session data to a shared in-memory store (with an appropriate TTL for sessions), moving uploaded file buffers to object storage rather than the local disk, and moving any in-process locks or queues out to external services. It is often the most disruptive refactor a team makes, but it pays dividends for every year that follows.

---

## The workflow (copy this)

1. **Find work that doesn't need to finish before you respond.** Look at every action your request handler performs. Ask: "Does the user need this to be done before they receive a response, or do they just need to know we received it?" Email notifications, thumbnail generation, search index updates, downstream fan-outs — almost never need to be synchronous.

2. **Put that work on a queue.** Define a message schema (the data the consumer needs to do the job). Have the request handler write the message and return a response without waiting. The queue is now the handoff point.

3. **Choose your delivery semantic.** Default to at-least-once unless you have a specific reason for at-most-once (low-value telemetry) or have the infrastructure for effectively-once. Write down what you chose and why.

4. **Make the consumer idempotent.** For every consumer, ask: "What happens if this message is delivered twice?" If the answer is "duplicate side effects", implement a dedup key or the outbox pattern. This is not optional — it is the price of at-least-once delivery.

5. **Front static and public cacheable content with a CDN.** Enumerate what your system serves that is the same for all users: assets, public pages, public API responses. Route these through the CDN. Set cache-control headers on your origin responses so the CDN knows how long to cache each resource type. Do not route personalized or write paths through the CDN cache.

6. **Put a load balancer over a stateless app tier.** Ensure your app servers hold no in-process session state. Move session data to a shared store. Choose a load-balancing policy (round-robin for uniform traffic, least-connections for mixed). Verify that health checks are configured so the load balancer removes unhealthy servers automatically.

---

## Produce the artifact

Below is the canonical extension block to add to your existing design document. Fill in the bracketed fields.

```
## Queue Layer

Work item moved to queue:
  [describe the operation — e.g., "thumbnail generation after image upload"]

Producer:
  [which service/handler writes to the queue, and what triggers it]

Consumer:
  [which service/worker reads from the queue, and what it does]

Delivery semantic: [at-most-once | at-least-once | effectively-once]
Justification: [one sentence — why this semantic fits the workload]

Idempotency / dedup strategy:
  [dedup key stored in ___ with TTL ___ | outbox pattern | naturally idempotent because ___]

Ordering required: [yes | no]
If yes: partition key = [field], implication = [reduced consumer parallelism]

Backlog monitoring: alert when backlog exceeds [N] for longer than [T minutes]

---

## Edge Tier

CDN:
  Serves: [static assets | public API responses | video segments | ...]
  Does NOT serve: [personalized content | write paths | ...]
  Cache-control strategy: [e.g., "assets: immutable + content-hash; public pages: max-age=300"]
  Origin: [where CDN fetches on a cache miss]

Load Balancer:
  Policy: [round-robin | least-connections | consistent hash on ___]
  Health check: [endpoint + interval + failure threshold]
  Backend pool: [N app server instances]

---

## Statelessness Note

Session state stored in: [shared cache / session store, not server memory]
Uploaded files buffered to: [object storage, not local disk]
In-process locks/queues removed: [yes | n/a]
Any server in the pool is interchangeable: [yes | explain exception]
```

---

## Pitfalls

**Pitfall 1: At-least-once delivery with a non-idempotent consumer**

The tell: users report duplicate emails, double charges, duplicate rows appearing in the database, or side effects that happen twice for a single user action. The events correlate with consumer restarts, deployments, or network blips — exactly when the queue retries delivery.

Fix: audit every consumer. For each one, answer "what happens on a second delivery of the same message?" If the answer involves a write, a charge, an email, or any external call, implement a dedup key. The key is set by the producer at message creation time using a stable identifier (the upload ID, the order ID, a UUID generated at request time). The consumer checks the key against a short-lived store before doing work and records the key after. Treat idempotency as a design contract, not an afterthought.

**Pitfall 2: An unmonitored backlog that silently grows**

The tell: users notice that asynchronous work (thumbnails, emails, index updates) takes longer and longer to complete after they trigger it — minutes, then hours. By the time the on-call engineer investigates, the backlog is enormous and consumers are drowning in retries.

Fix: treat the queue backlog as a first-class operational metric. Alert on sustained growth (e.g., backlog has grown for five consecutive minutes, or backlog exceeds N messages at time T). The alert tells you whether to add consumers, fix a slow external dependency, or scale back the producer. A queue without a backlog monitor is a blind spot.

**Pitfall 3: Assuming ordering without paying for it**

The tell: a user's timeline shows events in the wrong order; a state machine in the consumer receives an "order shipped" event before an "order placed" event; a consumer processes a delete before the create it depends on.

Fix: recognize that ordering is not free and is not the default in partitioned systems. If you need "all events for entity X arrive in sequence", route them to the same partition by hashing on the entity ID. Accept the implication: for that entity, you have a single consumer, and throughput scales with the number of distinct entities, not the number of consumer instances. If you need cross-entity global ordering, redesign — distributed global ordering is expensive and almost never actually required.

**Pitfall 4: Storing session state in server memory, then adding a load balancer**

The tell: users randomly log out mid-session; features work fine in local development (one server, no balancer) but break in staging (two servers behind a balancer); adding a second server "breaks things" in a way that's hard to diagnose.

Fix: move session state to a shared external store before you add more than one server. This is not a minor fix — it may require refactoring session management end-to-end. But the sooner it happens, the cheaper it is. Once the app tier is stateless, you can add and remove servers freely, run zero-downtime deploys by draining a server before removing it, and scale horizontally without any routing constraints.

**Pitfall 5: Caching uncacheable or personalized content at the CDN**

The tell: users see other users' data; a logged-in user gets a cached "anonymous" page; a user in one region sees stale pricing because a price change was published after the CDN cached the response. These bugs are hard to reproduce because they depend on what the CDN cached, when, and from which edge node.

Fix: be explicit about what the CDN caches and what it passes through. Personalized endpoints must return `Cache-Control: private, no-store` (or equivalent) so CDN nodes do not cache them. API endpoints that carry user-specific data should never be routed through the CDN cache at all. Audit your cache-control headers as part of every new feature review. Treat "this response is public and identical for all callers" as an explicit design decision, not an implicit assumption.

**Pitfall 6: Routing write paths through the CDN**

The tell: POST/PUT/DELETE requests occasionally receive cached responses from the CDN; mutations appear to succeed from the client's perspective but the backend never received them; the CDN returns a stale GET response immediately after a write that should have invalidated it.

Fix: CDNs are designed for reads. Write paths (state-changing requests) must bypass the CDN cache entirely and go directly to the origin, either by configuration (the CDN passes through non-GET/HEAD methods by default in most platforms) or by routing writes to a separate domain. Do not rely on CDN default behavior — verify this explicitly in your configuration.

---

## Terms used

- **Message queue** — A durable buffer that accepts messages from producers and delivers them to consumers, decoupling the two sides in time and throughput.
- **Log (message log)** — A persistent, ordered sequence of messages that consumers read by tracking their own position (offset); multiple independent consumer groups can replay the same log.
- **Producer** — A component that writes messages to a queue or log.
- **Consumer** — A component that reads and processes messages from a queue or log.
- **Asynchronous processing** — A pattern where work is handed off to a queue and executed later by a consumer, independent of the original request's response time.
- **At-most-once** — Delivery semantic where the queue sends each message once and discards it regardless of whether the consumer processed it; messages may be lost.
- **At-least-once** — Delivery semantic where the queue retains a message and redelivers it until the consumer acknowledges it; messages may be delivered more than once.
- **Effectively-once (exactly-once)** — Delivery semantic where infrastructure guarantees each message is processed exactly once, typically through transactional coordination; expensive and not universally available.
- **Idempotency** — The property of an operation where performing it multiple times produces the same result as performing it once; required for consumers under at-least-once delivery.
- **Dedup key** — A stable identifier set by the producer on each message that the consumer checks before processing to detect and skip duplicate deliveries.
- **Outbox pattern** — A reliability pattern where the producer writes both a business-side change and a queue message to the same database transaction; a relay publishes the message and marks it sent, guaranteeing consistency between state and queue.
- **Ordering** — The guarantee that messages for a given entity are processed in the sequence they were produced; requires routing to a single partition and accepting reduced parallelism.
- **Backlog** — The number of messages waiting in a queue that have not yet been consumed; a growing backlog signals that consumers cannot keep up with producers.
- **CDN (content delivery network)** — A network of geographically distributed edge servers that cache and serve content close to users, reducing latency and origin load.
- **Edge** — The CDN's points of presence — servers distributed globally that cache and serve content close to end users.
- **Origin** — The authoritative server (application server or object storage) that the CDN fetches from on a cache miss.
- **Load balancer** — A component that distributes incoming requests across a pool of application servers, provides health checking, and enables horizontal scaling.
- **Round-robin** — A load-balancing policy that cycles requests through servers in sequence; simple and fair for uniform request costs.
- **Least-connections** — A load-balancing policy that routes each new request to the server with the fewest active connections; better for variable-duration requests.
- **Stateless** — The property of an application server that holds no per-user or per-session state in its own memory; all persistent state lives in a shared external store.
- **Session store** — A shared external store (typically an in-memory key-value store) that holds session data so any app server can service any request.
- **Horizontal scaling** — Adding more server instances to a pool to increase aggregate capacity, as opposed to making a single server larger (vertical scaling).

---

## Going deeper

**Read:**
- The conceptual writing on message queues and event-driven architecture from any reputable distributed-systems curriculum covers the tradeoffs in delivery semantics in depth. Focus on the sections about consumer groups, offset management, and partition assignment.
- For the outbox pattern specifically, search for "transactional outbox" — it has become a canonical name and is well-documented in microservices literature.
- For CDN configuration, the documentation for major providers explains cache-control header semantics clearly; understanding `Vary`, `stale-while-revalidate`, and cache invalidation APIs is valuable reading.

**Practice:**
- Take the image-upload or notification system you designed in earlier rungs. Identify every synchronous step in the post-upload handler. Move each non-essential step to a queue consumer. Write out the idempotency contract for each consumer explicitly.
- Design the fan-out step for a social feed: when user A posts, how do you get that post into the timelines of A's followers? Put the fan-out work on a queue. Decide: do you fan out to all followers at write time (fan-out-on-write), or do you assemble the timeline at read time (fan-out-on-read)? How does the queue fit each model?
- Audit an existing design for statelessness. List every piece of data the app server currently holds in process memory. For each one, name the shared store it should move to.

**Bridge to Rung 9:** You now have every major tool: a data store chosen and modeled for access patterns, indexes on the hot queries, caches reducing read pressure, replicas for read scale and survival, sharding for write scale, a queue decoupling async work, a CDN and load balancer forming a resilient front door, and a stateless app tier that scales horizontally. Rung 9 asks you to compose all of these into one coherent design for a real product — a social feed, a ride-hailing matcher — and to deep-dive the single hardest sub-problem in that design. The skills are all there. What rung 9 demands is judgment: knowing which tools to reach for, in which order, for a given set of constraints, under time pressure. That is the move from advanced to expert.
