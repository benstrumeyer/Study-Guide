# Lesson 8 — Decoupling With Queues, and the CDN/Load-Balancer Edge

> **The two moves that let your system breathe**: pull expensive work off the synchronous request path with a queue, and push content toward users at the edge with a CDN and load balancer.

**Tier:** Advanced  ·  **Lesson handle:** The design extended with a queue and an edge tier — one piece of work moved to a queue with its delivery semantics and idempotency/dedup scheme, a CDN with what it serves, a load balancer with a named policy, and an explanation of how the app tier was made stateless.

---

## Intuition

Picture a busy restaurant on a Saturday night. Orders come in far faster than any single cook can plate them. Without a system, the waiter would stand at the pass waiting for each dish before taking the next order, and every spike in demand would collapse the kitchen.

What actually happens: the waiter tears off a ticket and clips it to the rail above the hot line, then walks away immediately to take the next order. The cooks pull tickets at whatever pace they can sustain. During a rush the backlog on the rail grows, but the kitchen doesn't explode; when things slow down, the rail empties. The waiter (producer) and the cooks (consumers) are decoupled — they never have to work at the same speed at the same moment.

That rail is your message queue.

Now add a greeter at the front door and ten identical tables. When a group arrives, the greeter seats them at whichever table is free or least busy. Every table is stocked identically, so it does not matter which one a guest gets.

That greeter and those interchangeable tables are your load balancer and stateless application servers. These two images carry almost everything this lesson teaches; the rest is mechanics — what can go wrong, what guarantees the rail makes you, and how to make your tables truly interchangeable.

---

## What's actually happening

### The queue and the log — absorbing spikes, decoupling failure

A **message queue** is a buffer between a producer (the thing that creates work) and a consumer (the thing that does it). The producer writes a message and moves on; the consumer reads when it is ready. The two sides operate at their own pace, and that one property cascades into several architectural wins.

**Spike absorption.** A producer can write ten thousand messages in ten seconds while the consumer processes a steady hundred per second — the backlog just takes a hundred seconds to drain. Without the queue, those ten thousand requests would hit a service that handles a hundred per second, and almost all would fail. The queue converts a spike in *arrival rate* into a steadier *processing rate*.

**Independent failure.** If the consumer crashes, messages wait in the queue; on restart it picks up where it left off, and the producer never knows anything happened. Without a queue, a downstream crash propagates to the caller as an error or forces the caller to implement retries.

**Independent scaling.** Backlog growing? Add consumer instances — don't touch the producer. Producer quiet? Scale consumers down. Each side sizes to its own workload.

**Asynchronous processing** is the umbrella name for this pattern. Any work that doesn't need to finish before the user gets a response is a candidate: sending an email after account creation, generating a thumbnail after an image upload, fan-out-on-write to followers' timelines, re-indexing a search document after an edit. The user taps "upload", gets a "processing" confirmation in under a second, and the heavy work happens behind the scenes.

A **log** (message log, event log) is a close cousin. Where a queue typically deletes a message once acknowledged, a log retains messages for a configurable retention window, and consumers track their own position (offset). Because the data persists, multiple independent consumer groups can replay the same stream — useful when an analytics pipeline and a notification service both need to react to the same upload events without coordinating. The tradeoff is storage: a high-throughput log retaining days of messages needs significant disk, and old messages must be pruned or tiered.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Request handler (producer)
    participant Q as Queue
    participant C as Consumer

    U->>H: upload image
    H->>Q: enqueue "generate thumbnail" (dedup key = upload ID)
    H-->>U: 202 "processing" (fast response)
    Q->>C: deliver message
    C->>C: check dedup key — seen? skip : do work
    C-->>Q: ack
    Note over Q,C: crash before ack → queue redelivers → dedup key prevents duplicate work
```

**The user's response never waits on the heavy work — and redelivery after a crash is made harmless by the dedup check before the ack.**

### Delivery semantics — what the queue promises, and what it costs you

Every queue or log makes a promise about what happens to a message in the face of crashes, network failures, and retries. This promise is the **delivery semantic**. There are three.

**At-most-once.** The queue sends the message once and does not retry. If the consumer crashes mid-processing, the message is gone. Right only when loss is cheap and cheaper than guaranteeing delivery — metrics, telemetry, low-stakes analytics.

**At-least-once.** The queue retains the message until the consumer explicitly acknowledges it. If the ack never arrives — consumer crash, timeout, network hiccup — the queue delivers again, so the consumer *may receive the same message more than once*. This is the default choice for most work queues because no message is lost, but it shifts a burden onto the consumer: handle duplicate delivery without duplicate work. That is the idempotency requirement, and it is the most commonly skipped step when engineers first add a queue.

**Effectively-once** (called exactly-once in some systems). The infrastructure ensures each message is processed exactly once, typically by coordinating the consumer's state change with the ack in a transaction. Expensive, hard to implement correctly across a distributed system, available only in some systems under specific conditions — never assume it.

The practical takeaway: you will use at-least-once the vast majority of the time, so every consumer you write must be idempotent.

> **Common misconception:** "Exactly-once means my consumer will never see a duplicate message." It doesn't — even systems advertising exactly-once typically deliver duplicates under the hood and make *processing effects* apply once, only within the boundaries of that system (its own state store or transactions). Any side effect outside those boundaries (an email, a third-party API call) still needs your own idempotency handling.

### Idempotency — doing the same work twice without doing it twice

An operation is **idempotent** if performing it multiple times produces the same result as performing it once. Charging a credit card is not naturally idempotent: charge twice, bill twice. Sending an email is not: two deliveries, two emails. Setting a user's status to "active" *is*: setting it twice leaves it active.

For non-idempotent operations, you need a strategy.

**Dedup key.** Each message carries a unique identifier — set by the producer at creation time, not by the queue infrastructure. Before executing the side effect, the consumer checks whether it has already processed that ID; if yes, it skips the work and acks. The key is usually stored in a fast key-value store with a TTL long enough to cover the queue's redelivery window. The consumer's logic: "look up this ID; if seen, skip; if not, do the work and record the ID."

**Outbox pattern.** The producer writes the work item to a database table (the outbox) in the *same transaction* as the business-side change. A background relay polls the outbox, publishes to the queue, and marks each row published once the queue acknowledges. If the relay crashes mid-publish, it retries — the row is still unpublished. Because the outbox write and the business change are atomic, you never get a state change without a message or a message without a state change. This eliminates the phantom-publish and missed-publish bugs that come from writing to a database and a queue in two separate operations.

The dedup key is simpler and works well when the producer can assign stable identifiers. The outbox pattern is more robust when the producer's business logic and the queue must stay in sync.

### Ordering and backlog growth as new failure modes

Adding a queue introduces two failure modes engineers often discover the hard way.

**Ordering.** Most queues do not guarantee global ordering, only ordering within a partition or topic. If you need "process event B only after event A for the same user" and your queue fans events across partitions, you may not get it. The fix is to route events for the same entity (user, order, object) to the same partition using that entity's ID as the partition key — the same idea as the partition key from rung 7. Strict ordering costs parallelism: the only way to guarantee sequence is a single consumer per partition.

**Backlog growth.** The backlog is the count of messages waiting to be processed; normally it stays near zero. When the consumer slows (slow external call, a bug causing retries, upstream latency) and the backlog grows faster than it drains, messages accumulate, the queue's storage fills, and in the worst case old messages exceed their ack window and are redelivered — making the consumer even slower. The tell is a backlog metric rising monotonically. The fix: add consumers, optimize the consumer's hot path, or rate-limit the producer. **Monitor the backlog continuously.** It is the queue's health signal.

> **Common misconception:** "The queue fixed my overload problem." A queue doesn't add capacity — it buys *time*. If producers outrun consumers on average (not just in spikes), the backlog grows without bound and the queue merely delays the failure. Sustained imbalance needs more consumer throughput or less producer volume, not a bigger buffer.

### The CDN — caches content near users, slashes origin load

A **CDN (content delivery network)** is a geographically distributed set of servers — **edge** nodes or points of presence — that cache content closer to the user. Instead of every user in London fetching a JavaScript bundle from a data center in Virginia, the bundle is cached at an edge node in Frankfurt: the round-trip drops from roughly a hundred milliseconds to a few, and your origin handles one fetch per cache population instead of thousands.

CDNs act as a reverse proxy in front of your **origin** (your application server or object storage). The CDN sits at the DNS level: your domain resolves to the CDN, which either serves from cache or fetches from origin and caches the response.

What belongs on the CDN: static assets (images, fonts, CSS, JavaScript), videos, large binary downloads, and API responses identical for all users (a public product catalog, a sports score page). What does not: personalized content, responses that vary per user or session, write operations.

The cache key is typically the URL. The CDN respects cache-control headers your origin sends; `Cache-Control: public, max-age=86400` tells it to keep the content for one day before re-fetching. Getting these headers wrong is the most common CDN mistake: omitting them leaves your origin exposed to full load, and setting them on personalized endpoints causes users to see each other's data.

A secondary benefit: DDoS mitigation. Because the CDN absorbs the first hit and forwards only cache misses, a volumetric attack floods the CDN's edge, not your servers.

### The load balancer — spreading traffic across an interchangeable tier

A **load balancer** sits in front of your application server tier. Users and CDN cache-misses connect to the load balancer; it selects a server and forwards the request. The servers never talk directly to the public internet.

Load balancers implement several policies for choosing a server.

**Round-robin.** Requests cycle through servers in order: 1, 2, 3, 1, 2... Simple and fair when requests cost about the same and servers are equally powerful. Falls apart when request costs vary dramatically — a mix of cheap reads and expensive video encodes piles up on unlucky servers.

**Least-connections.** Routes each new request to the server with the fewest open connections. Better than round-robin when request duration varies significantly, at the cost of the balancer tracking real-time state.

**Hashing.** Hashes some attribute of the request — typically client IP or a session token — so all requests with the same hash reach the same server. Useful for "sticky sessions" — but as you'll see next, sticky sessions are usually a symptom of a design mistake rather than a feature you want.

Load balancers also handle health checks: every few seconds a lightweight probe goes to each server, and one that stops responding is removed from the pool until it recovers. This gives you **horizontal scaling** without manual intervention — add servers and the balancer starts using them; remove them and it stops.

### Statelessness — the quiet prerequisite

Here is the thing that breaks load balancers silently: servers that hold state in memory.

Suppose your application stores each user's session in a hash map in the server process's memory. Alice authenticates and her session lands on server 2. Her next request routes to server 3, which has no memory of her session — she appears logged out. You've built a system that only works if Alice always hits the same server, which means sticky sessions, which means you can't freely route traffic, which means you can't freely add or remove servers — you've lost horizontal scaling.

The fix is to make your application servers **stateless**: no session state or user-specific data held between requests. Everything that must survive across requests lives in a shared store — a database, a cache, or a session store all servers can read. Then any request can go to any server, a server can crash and restart without users noticing, and ten new servers added during a spike immediately handle real traffic.

Statelessness is not just a nice property — it is the *prerequisite* for everything the load balancer promises. Without it, your horizontal scaling tier is an illusion.

Making an existing stateful app stateless usually means: session data into a shared in-memory store (with a TTL), uploaded file buffers into object storage rather than local disk, in-process locks and queues out to external services. It is often the most disruptive refactor a team makes, but it pays dividends for every year that follows.

> **Common misconception:** "Adding a load balancer scales my app." The balancer only *distributes* traffic; the scaling comes from a pool of interchangeable servers behind it. If servers hold in-memory session state, the balancer must pin users to servers, and adding servers helps only new sessions — statelessness is what makes the pool actually elastic.

```mermaid
flowchart TD
    R[Incoming request] --> S{Static or identical\nfor all users?}
    S -- yes --> CDN[Serve from CDN edge\ncache miss → origin]
    S -- no --> W{Write / state-changing?}
    W -- yes --> LB[Bypass CDN cache →\nload balancer → any app server]
    W -- no --> P{Personalized?}
    P -- yes --> LB
    P -- no --> CDN
    LB --> Q{Must finish before\nthe response?}
    Q -- yes --> SYNC[Do it in the handler]
    Q -- no --> ENQ[Enqueue it — consumer\ndoes it asynchronously]
```

**Route each request by three questions — cacheable for everyone → CDN; otherwise through the load balancer to any stateless server; and inside the handler, anything the user doesn't need finished goes to the queue.**

---

## The workflow (copy this)

1. **Find work that doesn't need to finish before you respond.** For every action your request handler performs, ask: "Does the user need this done before the response, or just to know we received it?" Email notifications, thumbnail generation, search index updates, downstream fan-outs — almost never synchronous.

2. **Put that work on a queue.** Define a message schema (the data the consumer needs). Have the handler write the message and return without waiting.

3. **Choose your delivery semantic.** Default to at-least-once unless you have a specific reason for at-most-once (low-value telemetry) or the infrastructure for effectively-once. Write down what you chose and why.

4. **Make the consumer idempotent.** For every consumer, ask: "What happens if this message is delivered twice?" If the answer is "duplicate side effects", implement a dedup key or the outbox pattern. This is not optional — it is the price of at-least-once delivery.

5. **Front static and public cacheable content with a CDN.** Enumerate what your system serves that is identical for all users: assets, public pages, public API responses. Route these through the CDN, and set cache-control headers on origin responses so the CDN knows how long to cache each resource type. Do not route personalized or write paths through the CDN cache.

6. **Put a load balancer over a stateless app tier.** Ensure app servers hold no in-process session state — move it to a shared store. Choose a policy (round-robin for uniform traffic, least-connections for mixed). Verify health checks are configured so unhealthy servers are removed automatically.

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

The tell: duplicate emails, double charges, duplicate rows — side effects happening twice for a single user action, correlating with consumer restarts, deployments, or network blips (exactly when the queue retries).

Fix: audit every consumer with "what happens on a second delivery of the same message?" If the answer involves a write, a charge, an email, or any external call, implement a dedup key: set by the producer at message creation from a stable identifier (upload ID, order ID, a UUID generated at request time), checked by the consumer against a short-lived store before doing work and recorded after. Treat idempotency as a design contract, not an afterthought.

**Pitfall 2: An unmonitored backlog that silently grows**

The tell: asynchronous work (thumbnails, emails, index updates) takes longer and longer — minutes, then hours. By the time on-call investigates, the backlog is enormous and consumers are drowning in retries.

Fix: treat backlog as a first-class operational metric. Alert on sustained growth (e.g., backlog rising for five consecutive minutes, or exceeding N messages). The alert tells you whether to add consumers, fix a slow external dependency, or scale back the producer. A queue without a backlog monitor is a blind spot.

**Pitfall 3: Assuming ordering without paying for it**

The tell: a timeline shows events out of order; a consumer state machine receives "order shipped" before "order placed", or a delete before the create it depends on.

Fix: ordering is not free and not the default in partitioned systems. If you need "all events for entity X in sequence", route them to one partition by hashing the entity ID — and accept that for that entity there is a single consumer, so throughput scales with the number of distinct entities, not consumer instances. If you need cross-entity global ordering, redesign — distributed global ordering is expensive and almost never actually required.

**Pitfall 4: Storing session state in server memory, then adding a load balancer**

The tell: users randomly log out mid-session; features work in local development (one server, no balancer) but break in staging (two servers behind one); adding a second server "breaks things" in ways that are hard to diagnose.

Fix: move session state to a shared external store *before* adding a second server. It may require refactoring session management end-to-end, but the sooner it happens the cheaper it is. Once stateless, you can add and remove servers freely, run zero-downtime deploys by draining a server first, and scale horizontally without routing constraints.

**Pitfall 5: Caching uncacheable or personalized content at the CDN**

The tell: users see other users' data; a logged-in user gets a cached "anonymous" page; one region sees stale pricing after a price change. Hard to reproduce, because it depends on what the CDN cached, when, and at which edge node.

Fix: be explicit about what the CDN caches. Personalized endpoints must return `Cache-Control: private, no-store` (or equivalent); user-specific API endpoints should not be routed through the CDN cache at all. Audit cache-control headers in every feature review. "This response is public and identical for all callers" is an explicit design decision, not an implicit assumption.

**Pitfall 6: Routing write paths through the CDN**

The tell: POST/PUT/DELETE requests occasionally receive cached responses; mutations appear to succeed but the backend never received them; a GET returns stale data immediately after the write that should have invalidated it.

Fix: CDNs are designed for reads. Write paths must bypass the CDN cache and reach the origin, either by configuration (most platforms pass through non-GET/HEAD methods by default) or by routing writes to a separate domain. Do not rely on defaults — verify this explicitly in your configuration.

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
- The conceptual writing on message queues and event-driven architecture from any reputable distributed-systems curriculum covers delivery-semantic tradeoffs in depth. Focus on consumer groups, offset management, and partition assignment.
- For the outbox pattern specifically, search for "transactional outbox" — it has become a canonical name and is well-documented in microservices literature.
- For CDN configuration, major providers' documentation explains cache-control header semantics clearly; `Vary`, `stale-while-revalidate`, and cache invalidation APIs are valuable reading.

**Practice:**
- Take the image-upload or notification system you designed in earlier rungs. Identify every synchronous step in the post-upload handler, move each non-essential step to a queue consumer, and write out each consumer's idempotency contract explicitly.
- Design the fan-out step for a social feed: when user A posts, how does the post reach A's followers' timelines? Put the fan-out on a queue. Decide: fan out to all followers at write time (fan-out-on-write), or assemble the timeline at read time (fan-out-on-read)? How does the queue fit each model?
- Audit an existing design for statelessness. List every piece of data the app server holds in process memory; for each, name the shared store it should move to.

**Bridge to Rung 9:** You now have every major tool: a data store modeled for access patterns, indexes on the hot queries, caches reducing read pressure, replicas for read scale and survival, sharding for write scale, a queue decoupling async work, a CDN and load balancer forming a resilient front door, and a stateless app tier that scales horizontally. Rung 9 asks you to compose them into one coherent design for a real product — a social feed, a ride-hailing matcher — and to deep-dive the single hardest sub-problem in it. The skills are all there; rung 9 demands judgment: which tools, in which order, for a given set of constraints, under time pressure. That is the move from advanced to expert.

---

## Check yourself

1. Your queue is at-least-once and the consumer charges a credit card. What exactly goes wrong, and what are the two standard fixes?
2. A producer publishes 200 msg/s sustained while consumers drain 150 msg/s. What happens, how do you detect it, and what are your three options?
3. Why does storing sessions in app-server memory quietly destroy horizontal scaling, even with a load balancer in place?
4. Which of these belongs behind the CDN cache, and why: a public product-catalog GET, a logged-in user's order history, a POST that creates an order?
5. You need all events for a given order processed in sequence. How do you get that from a partitioned queue, and what do you give up?

<details><summary>Answers</summary>

1. Redelivery (after a crash, timeout, or network blip before the ack) causes a second charge. Fixes: a dedup key — a producer-assigned stable ID the consumer checks in a fast store before executing and records after — or the outbox pattern, writing the message and the business change in one database transaction with a relay publishing to the queue.
2. The backlog grows without bound: async work gets ever slower, storage fills, and old messages can exceed their ack window and be redelivered, slowing consumers further. Detect it with a continuously monitored backlog metric alerting on sustained growth. Options: add consumers, optimize the consumer's hot path (or fix the slow dependency), or rate-limit the producer.
3. Requests routed to a different server find no session, so users appear logged out. The workaround — sticky sessions — pins users to servers, so you can no longer freely route, drain, remove, or add servers; the pool stops being elastic. Statelessness (session data in a shared store) is the prerequisite for real horizontal scaling.
4. Only the public catalog GET: it is identical for all callers. The order history is personalized (must be `Cache-Control: private, no-store` or bypass the CDN cache) and the POST is a write, which must bypass the cache and reach the origin.
5. Route all of that order's events to one partition by using the order ID as the partition key. You give up parallelism for that entity: a single consumer per partition, so throughput scales with the number of distinct orders, not with consumer instances.

</details>

---

## TL;DR

- A queue decouples producer speed from consumer speed: spikes become backlog, consumer crashes become pauses, and each side scales independently. A log is a queue that retains messages so multiple consumer groups can replay them.
- Move any work the user doesn't need finished before the response (emails, thumbnails, fan-out, indexing) onto a queue.
- Delivery semantics: at-most-once (may lose), at-least-once (may duplicate — the default), effectively-once (expensive, rare). At-least-once means every consumer must be idempotent.
- Idempotency strategies: dedup key (producer-assigned ID checked before doing work) or outbox pattern (message and state change in one DB transaction, relay publishes).
- Ordering only holds within a partition — partition by entity ID and accept reduced parallelism. Monitor the backlog; a queue buys time, not capacity.
- CDN edges cache content near users and shield the origin. Cache only what is identical for all users; personalized responses get `private, no-store`; writes bypass the cache entirely. Cache-control headers are the contract.
- The load balancer spreads traffic (round-robin for uniform load, least-connections for variable, hashing for stickiness) and health-checks servers out of the pool.
- Statelessness is the prerequisite: sessions in a shared store, uploads in object storage, no in-process locks. Only then is any server interchangeable and the tier truly horizontally scalable.
