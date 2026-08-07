# Distributed Systems Fundamentals — When the Network Stops Being Invisible

This is a self-contained mini-course on distributed systems: what happens the moment your code has to talk to another machine instead of calling a function in its own process. The single idea underneath all ten levels — **the network is unreliable, slow, and partitionable, and every comfortable assumption you carry from single-machine programming quietly breaks the moment a message has to cross it.** By the end you will be able to design a real system's failure handling, delivery guarantees, ordering strategy, consistency model, replication topology, and use of consensus so that they reinforce each other instead of quietly contradicting each other — and defend those choices under hostile questioning in a design review.

The levels build strictly on each other. Levels 1–2 establish *why* remote calls are categorically different from local ones. Levels 3–5 give you the client-side discipline (timeouts, retries, idempotency) and the honest vocabulary for what delivery guarantees actually mean. Levels 6–8 tackle ordering, staleness, and the availability/consistency tradeoff. Level 9 is the hard core — how machines agree on one truth. Level 10 is synthesis: making all of it fit together in one coherent design instead of nine locally-sensible, globally-incoherent pieces.

**How to use this lesson:** Read it top to bottom once, out loud is fine. Then use me (whoever is reading this to you) to quiz yourself on the "Prove it" prompt at the end of each level — talk through your answer instead of writing it, and I'll push back where you're hand-waving. The Glossary at the end is your fast-lookup reference for any term that feels slippery mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand that a remote call has a third outcome — silence — that a local call never has |
| 2 | Beginner | Name the eight fallacies of distributed computing and explain partial failure / the dead-or-slow problem |
| 3 | Novice | Write the client side of a call correctly: timeouts, exponential backoff, jitter, retry budgets, circuit breakers |
| 4 | Novice | Design idempotent operations so retries are safe, not just frequent |
| 5 | Intermediate | Explain why exactly-once delivery is impossible and name the three honest delivery semantics |
| 6 | Intermediate | Order events across machines using causality instead of wall clocks (Lamport/vector clocks) |
| 7 | Advanced | Place a system precisely on the consistency spectrum and describe the user-visible anomaly at each point |
| 8 | Advanced | Treat CAP as a daily per-subsystem dial, and configure replication topologies and quorums |
| 9 | Expert | Explain how machines reach consensus under failure (Raft), and the FLP result's real meaning |
| 10 | Master | Compose all of the above into one coherent, honestly-defended distributed design |

---

## Level 1 — The Network Is Not a Function Call

**Capability:** You understand that calling another machine is categorically different from calling a function in your own process, and you've stopped trusting the comforting lie that a remote call behaves like a local one.

**Cluster:** the third outcome; RPC's leaking abstraction; the confidence spectrum of errors.

**Teaching**

A local function call has exactly two outcomes: it returns a value, or it throws — either way, the process shares fate, and you always find out which happened. A remote call adds a third, genuinely worse outcome: **silence**. The request may have crossed the wire, been processed, changed state on the far side, and then had its response evaporate on the way back. From where you stand, a lost response and a request that never arrived look *identical*. Both are just... nothing coming back.

This is the root fact of the entire field. The corollary that trips people hardest: an observed error does not mean the operation didn't happen. If your payment call times out, the charge may have gone through — the processor authorized it, committed it, sent "200 OK," and the response got eaten by a flaky hop. You log "payment failed," the user retries, and now they're charged twice. Replace the mental model "error means it didn't happen" with "error on a remote call means I don't know what happened." Some errors are confidence-inspiring (connection refused before you sent anything — the operation almost certainly didn't happen); some are near-total uncertainty (a timeout after the bytes left your machine — you genuinely cannot tell).

```mermaid
flowchart TD
    A[Send remote request] --> B{Response comes back?}
    B -->|Success response| C[It happened — you know]
    B -->|Refused before send| D[Confident failure — almost certainly didn't happen]
    B -->|Silence / timeout after bytes left| E[Unknown — may or may not have happened]
    E --> F[Naive retry here risks double execution]
```

**The third outcome — silence after the request left your machine — is the one a local call never has, and the only one where a naive retry is dangerous.**

Once you accept the third outcome, the network's other rude behaviors follow: it can delay a message for unbounded time (no local call does this — GC pauses, congested switches, and swapping all masquerade as "still working"), deliver two messages out of order, duplicate a message, and partition a group of machines so they talk internally but not across the divide. None of this happens in local memory.

RPC (remote procedure call) makes a remote call *look* like a local one syntactically. This resemblance is a comfortable lie — useful in the happy path, catastrophic the moment load or failure reveals the network's true nature, because the calling code was never written to expect a third outcome. The right posture: every remote call needs an explicit timeout, and for every error path ask "do I actually know whether this happened, or am I guessing?"

> **Common misconception:** "The call errored, so the operation was rolled back / never ran." An error on a remote call is a statement about *your knowledge*, not about the far side's state. Only a confident-failure error (refused before send) tells you nothing happened.

**Prove it:** Take one real remote interaction (say, a mobile app POSTing a payment). Write a half-page "three outcomes" note: the success case, the confident-failure case, and the silent middle case — and state in one sentence what breaks if the client naively retries the middle case.

---

## Level 2 — The Eight Fallacies and the Shape of Partial Failure

**Capability:** You can recite and explain the eight fallacies of distributed computing with a concrete bite for each, and you understand partial failure and the "dead-or-slow" problem — the central, structurally unsolvable question of the field.

**Cluster:** the eight fallacies; partial failure; the dead-or-slow problem; why health checks are insufficient.

**Teaching**

The eight fallacies (Deutsch/Gosling, Sun Microsystems, 1990s) are the comfortable assumptions every newcomer smuggles in, and each has a signature production bug:

1. **The network is reliable** → missing timeouts, hung threads, thread-pool exhaustion.
2. **Latency is zero** → chatty N+1 call patterns that are fine locally and collapse cross-region.
3. **Bandwidth is infinite** → fetching whole rows/objects when you need two fields; silent degradation as volume grows.
4. **The network is secure** → plaintext internal service-to-service traffic, observed by a co-tenant or compromised host; damage surfaces on the attacker's schedule, not yours.
5. **Topology doesn't change** → hardcoded IPs that work in staging and fail randomly after autoscaling or a deploy.
6. **There is one administrator** → a firewall change blocked by another team's change window; both teams assume it's the other's problem.
7. **Transport cost is zero** → a daily cross-AZ data copy that's fine at low volume and a shocking egress bill at high volume.
8. **The network is homogeneous** → a timestamp or null-encoding mismatch between services written in different languages, silently corrupting downstream results.

The deeper idea underneath all eight is **partial failure**. Inside one process, failure is total — everything crashes together. Across a network, one node can be dead while everything around it is perfectly healthy, and — the sharpest point in the whole lesson — **from the outside you frequently cannot distinguish a dead node from a merely slow one.** A node doing a GC pause, swapping to disk, sitting behind a congested link, or stuck waiting on its own downstream dependency looks *exactly* like a crashed node. This is the **dead-or-slow problem**, and it is not solvable in principle — no network operation definitively proves a remote machine is dead. A ping only proves the kernel's network stack answered ICMP; the application can be completely broken while ping succeeds.

This is why health checks are necessary but radically insufficient: they only catch the case where the process has exited. A process can pass its health check while its thread pool is exhausted, its downstream calls are all hanging, or it's returning silently wrong results from a bad config. All practical failure detectors are probabilistic — they *suspect* failure based on the absence of expected messages within an expected window, they never *prove* it. That window is a timeout, and a timeout is a decision to act as if failure occurred, not a detection that it did. Every technique in the rest of this course — timeouts, retries, circuit breakers — exists because of this one unresolvable ambiguity.

> **Common misconception:** "A health check that passes means the service is healthy." It means only that the process is up enough to answer the health endpoint. A hung thread pool, a stalled downstream, or a bad config all pass a naive health check.

**Prove it:** Produce a one-line-per-fallacy table (fallacy, concrete way it bites a system you know, the observable symptom), plus two sentences defining partial failure and the dead-or-slow problem in your own words.

---

## Level 3 — Timeouts, Retries, Backoff, and Jitter

**Capability:** You can write the client side of a remote call correctly — you know every call needs a timeout, that naive retries are dangerous, and you can implement exponential backoff with jitter, retry budgets, and circuit breakers.

**Cluster:** mandatory timeouts and deadline propagation; retry storms; exponential backoff; jitter; retry budgets; circuit breakers; retryable vs. non-retryable errors.

**Teaching**

Because silence is always possible, **every** network call needs a timeout — an unbounded wait is a hang waiting for a bad day. One hung call parks a thread; enough hung calls exhaust a thread pool and take down a service that had nothing wrong with it (cascading failure). Choosing the timeout is a judgment: set it near the high end of the *healthy* latency distribution for that specific call (e.g., the 95th–99th percentile), not a copy-pasted 30 seconds. In multi-hop chains, timeouts compound — service A calling B calling C with 10s timeouts at each layer can stall the whole chain for 30s over a 50ms operation. The fix is **deadline propagation**: pass the original caller's deadline downstream so any layer can fail fast once the budget is already spent.

The counterintuitive fact that must become instinct: **retries add load to a system precisely when it is already struggling.** If a dependency's success rate drops to 50% and every caller retries once, load just went up 50% on the already-degraded system — this is a **retry storm**, and it can turn a partial outage into a total one entirely through the well-intentioned behavior of every client.

**Exponential backoff** — waiting longer after each failure (e.g., doubling: 100ms, 200ms, 400ms...) — gives a struggling dependency room to recover. But backoff alone creates synchronized waves if many clients failed at the same instant: they'll all retry at the same intervals. **Jitter** — randomizing the wait within the backoff window — breaks that synchronization and prevents the **thundering herd**. A **retry budget** caps retries as a fraction of total traffic (e.g., no more than 10% of outbound calls may be retries) so that even a 100% failure rate can't multiply your load beyond a bounded ceiling — trading some individual-request success rate for system-level recovery speed. A **circuit breaker** goes further: closed (normal), open (fail fast, no calls attempted, after a failure-rate threshold trips), half-open (probe cautiously to see if recovery happened). This makes "the dependency is down" a microsecond-cheap failure instead of a multi-second timeout for every caller.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate crosses threshold
    Open --> HalfOpen: cooldown timer elapses
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
    note right of Closed: calls pass through normally
    note right of Open: fail fast, no calls attempted
    note right of HalfOpen: allow one probe call
```

**A circuit breaker turns "the dependency is down" into a microsecond-cheap fast-fail, and only re-tests with a single probe rather than flooding a recovering service.**

Finally, not all errors deserve a retry. Retry-worthy: timeouts, connection resets, 429/502/503/504 — signals of transient trouble. Never retry 400/401/403/404/422 — the request itself is wrong, and retrying just wastes load and hides a client bug. 500 is a judgment call. Above all: **retrying a non-idempotent operation risks executing it twice** — which is exactly the problem Level 4 solves.

**Prove it:** Write annotated `callWithRetry` pseudocode with a per-attempt timeout, exponential backoff, jitter, a max-attempt cap, and a guard against retrying non-retryable errors — label each line with the specific failure it prevents.

---

## Level 4 — Idempotency: Making Retries Safe

**Capability:** You can design an operation so that running it once or many times produces the same result, converting the honest "at-least-once" default into a system where retries never cause double effects.

**Cluster:** idempotency defined precisely; naturally-idempotent vs. dangerous-on-replay operations; the idempotency-key protocol; durability alignment; atomic check-and-act; retention windows; exactly-once effect vs. delivery.

**Teaching**

Level 3 established that retries are necessary; this level makes them *safe*. An operation is **idempotent** if `f(f(x)) = f(x)` — applying it once produces the same final state as applying it any number of times. This is a statement about state, not side effects: DELETE-by-id is idempotent (delete it twice, it's still gone) even though it has a side effect. Naturally idempotent: setting a field to an absolute value, delete-by-id, upsert, plain reads. Dangerous-on-replay: charging a card, incrementing a counter, appending to a log, sending an email, transferring funds — each execution does something *new*, so two executions do it twice.

At-least-once delivery — the honest default for any reliable messaging system — guarantees you *will* see duplicates eventually: timeouts after the server finished, client crashes before the ack, load-balancer retries to a second instance, message-queue redelivery, or a human double-clicking submit. This is routine, not exceptional.

The standard fix is the **idempotency key**: the client generates a stable, unique identifier for the logical operation *before* the first attempt and sends it with every retry (never regenerating it). The server checks a durable dedup store: if the key is seen, return the stored result without re-executing; if not, execute and store atomically. Three engineering details make or break this pattern:

**Durability alignment** — the dedup record must be *at least as durable as the effect it guards*. If the effect is a Postgres row, the dedup record must commit in the *same transaction*. Storing it in an in-memory cache while the effect lands in a durable database is the single most dangerous implementation error in this whole pattern: a crash between the two leaves the effect committed but the key gone, so the next retry double-executes.

**Atomic check-and-act** — a naive "SELECT then INSERT" has a race window where two concurrent duplicates both check "not found" and both proceed. Let the storage layer enforce it: a unique constraint on the key column, or a conditional write ("only write if not exists"). The unique-constraint violation *is* the correct signal, not an error to be surprised by — catch it, read the stored result, return it.

**Retention window** — keep the dedup record long enough to outlive any retry the client could plausibly send, including slow human-initiated retries and long message-queue visibility timeouts. 24 hours is a common norm for payments; too short a window means a late retry after expiry is treated as fresh and re-executes.

This is how you get **exactly-once effect** even though the network can only honestly offer at-least-once *delivery* — a distinction Level 5 makes rigorous. When the server detects a duplicate, it should return the *same success response* as the original, not an error — otherwise the client may loop retrying against an "already done" response.

> **Common misconception:** "My endpoint is idempotent because it's a PUT / because I have an idempotency key." Idempotency is a property of the *effect*, enforced end-to-end. A key stored non-atomically with the effect, or a downstream hop that isn't idempotent, breaks it regardless of the HTTP verb.

**Prove it:** Design a one-page idempotency scheme for a dangerous-on-replay operation (charging a card): key generation, server storage location, the exact atomic check-then-act sequence, the retention window, and what a duplicate request returns. Name the one race that breaks it if store-and-effect aren't atomic.

---

## Level 5 — The Two Generals, Exactly-Once, and Honest Guarantees

**Capability:** You can explain why the Two Generals Problem proves guaranteed common knowledge is impossible over an unreliable channel, and you can state — for any given system — which of the three honest delivery semantics it actually provides, not which its marketing claims.

**Cluster:** the Two Generals proof; common knowledge; at-most-once / at-least-once / exactly-once-effect; the delivered-vs-performed gap; inbox/outbox pattern; end-to-end checks.

**Teaching**

Two generals on opposite hills must attack simultaneously or lose; their only communication is messengers who may be captured crossing the valley. No matter how many rounds of acknowledgment-of-acknowledgment they exchange, the *last* messenger's fate is always unknown to its sender — there is no finite message sequence that produces **common knowledge** (both sides certain, certain the other is certain, forever). This is a proof, not a puzzle with a clever answer: guaranteed common knowledge is unattainable over a lossy channel, full stop. It directly implies true exactly-once *delivery* is impossible, and it's why distributed commit (two systems atomically agreeing to both commit or both roll back) is genuinely hard — the same problem in different clothes.

So the honest move is to stop promising what the channel can't deliver, and name which of three real semantics you provide:

- **At-most-once**: fire and forget; may lose the message, never duplicates. Right when duplication is worse than loss (or loss is cheap — logging, metrics).
- **At-least-once**: retry until acked; never loses, may duplicate. The honest default for "reliable" messaging.
- **Exactly-once effect**: at-least-once delivery *plus* idempotent dedup at the consumer (Level 4's mechanism), so the outcome happens once even though the message may arrive many times.

There is no honest "exactly-once delivery" — any system advertising it is either wrong or quietly means exactly-once effect underneath. The distinction that trips every engineer at least once: **an acknowledgment tells you the message arrived somewhere along the chain — it does not tell you the downstream action was performed.** A service can receive a message, actually charge the card, then crash before writing "charged=true" or sending its own ack. The caller sees silence, retries, and the card gets charged twice — not because any component "failed," but because of the inherent gap between delivered and performed. This is the **end-to-end argument**: only the communicating endpoints can truly verify a correctness property; intermediate brokers and proxies cannot substitute for an application-level check.

The patterns that bridge this gap: **acknowledgments** (necessary, not sufficient), **deduplication keys** (Level 4), the **inbox/outbox pattern**, and **end-to-end checks**. The outbox solves the producer-side gap — writing the business state change and the outgoing-message intent in one atomic transaction, then a relay process publishes from the outbox and retries on failure. The inbox solves the consumer-side gap — before acting, check a durable table of seen message IDs in the same transaction as the action. Outbox without inbox prevents loss but not duplication; you need both. For flows where the cost of being wrong is severe, add an **end-to-end check**: query the actual downstream state to confirm the effect happened, rather than trusting a broker's acknowledgment.

Choosing the right semantic per flow means asking three questions: what happens if lost? what happens if duplicated? is the operation naturally idempotent? A duplicate notification email is annoying; a duplicate charge is a lawsuit. Match the semantic — and its cost — to the actual requirement, flow by flow.

> **Common misconception:** "Our broker guarantees exactly-once, so we're safe." Exactly-once at the transport layer is unattainable; a broker's "exactly-once" is either scoped narrowly (broker-internal, not end-to-end) or is exactly-once *effect* achieved by dedup you still have to align with your own effects.

**Prove it:** Write a one-page "guarantees we actually make" statement for a two-flow system (e.g., a payment and a notification email): for each flow, the delivery semantic, the user-visible consequence, the enforcing mechanism, and one guarantee you explicitly do NOT make.

---

## Level 6 — Time, Clocks, and Ordering

**Capability:** You no longer trust the wall clock to order events across machines. You can explain the happened-before relation, Lamport clocks, and vector clocks, and you know what last-write-wins actually discards.

**Cluster:** clock drift and skew; NTP jumps; happened-before; concurrent events; Lamport logical clocks; vector clocks; last-write-wins; CRDTs.

**Teaching**

The intuitive fix for "which write wins?" is "the one with the later timestamp." This silently corrupts data across machines, because **physical clocks drift** (every oscillator runs at a slightly different rate) and **NTP**, the protocol that corrects drift, can make time jump — including *backward* (a "step" correction, as opposed to a gentle "slew"). Even well-synchronized machines can disagree by single-digit-to-tens of milliseconds, which is enormous next to a write that takes microseconds. Two nodes can disagree by enough that a genuinely later write loses to an earlier one — and no error is ever thrown.

So you stop trusting wall clocks for cross-machine ordering and track causality directly. The **happened-before relation** (Lamport, 1978): event A happened-before B if (1) they're on the same node and A came first, (2) A is a message send and B is its receipt, or (3) transitively through some C. This is a **partial order** — not every pair of events is comparable. If neither A→B nor B→A, they are **concurrent**: neither could have influenced the other. Concurrency is not a bug — it's the normal condition of a live distributed system, and the wall clock's fatal flaw is that it forces every pair into a total order, hiding genuine concurrency and sometimes reporting it backward.

**Lamport logical clocks** capture this cheaply: an integer per node, incremented on every local event, set to `max(local, received)+1` on message receipt. Property: A→B implies L(A)<L(B) — but the converse is false, so **Lamport clocks cannot detect concurrency**; two concurrent events can have any relationship between their values. **Vector clocks** fix this: one counter per node, carried in full on every message. Two vectors are comparable (one happened-before the other) if one dominates element-wise; if neither dominates, the events are **concurrent — a conflict has been detected**, not silently missed.

**Last-write-wins (LWW)** is the cheapest conflict-resolution rule — keep the higher timestamp, discard the other — and it is a *choice with a cost*: the losing client's write vanished with no error, an acknowledged success that was a lie. LWW is fine when data is *substitutive* (a profile picture: last edit really should win) or a recomputable cache. It is catastrophic when data is *additive*: a concurrently-incremented counter loses an increment; a concurrently-modified set loses an element; concurrent money transfers lose a transaction — silently, forever. The alternative to picking a loser is **CRDTs** (conflict-free replicated data types) — data structures with a merge operation that is commutative, associative, and idempotent, so concurrent updates from any replica always converge without losing any of them (e.g., a grow-only counter that sums per-node counts instead of overwriting).

> **Common misconception:** "We use timestamps, so the latest write always wins." Under clock skew the "latest" timestamp may belong to the *earlier* real event. Timestamp-ordering is causality's approximation, and a wrong one whenever two writes are concurrent.

**Prove it:** Trace a two-node concurrent write to the same key twice: once under LWW with physical timestamps (show the data loss under clock skew, with actual values at each step), and once under vector clocks (show the conflict getting detected instead of silently resolved).

---

## Level 7 — Consistency Models as a Spectrum

**Capability:** You can place a system precisely on the consistency spectrum and translate its position into the specific, concrete anomaly a user will experience — not an abstraction.

**Cluster:** linearizability; sequential consistency; causal consistency; eventual consistency; session guarantees (read-your-writes, monotonic reads, monotonic writes, writes-follow-reads); the cost gradient; choosing the weakest sufficient model.

**Teaching**

"Consistent" is not a boolean — it's a spectrum of contracts between storage and application, from strongest/most-expensive to weakest/cheapest, and every point is a legitimate engineering choice, not a failing.

**Linearizability** is the gold standard: the system behaves as if there's a single copy of the data, and every operation takes effect atomically at one instant respecting real-time order. Once a write completes, *everyone* sees it — no window where some see old, some see new. The cost: coordination on every operation (a round trip to a majority of replicas), and during a partition the minority side must refuse rather than risk divergence. Use it for: distributed locks, leader election, inventory decrements, anything where two clients must never both believe they won.

**Sequential consistency** relaxes real-time ordering: all nodes agree on *one* total order, but that order need not match wall-clock time. Rare in practice as an off-the-shelf guarantee; more of an academic waypoint.

**Causal consistency** is often the sweet spot: causally related operations (a reply to a message) are seen in that order *everywhere*; concurrent, unrelated operations may be seen in different orders on different replicas, and that's fine. This matches human intuition almost exactly — you never see a reply before the message it replies to — while requiring only that causal metadata travel with writes, not global per-operation coordination.

**Eventual consistency** is the floor: replicas converge *if writes stop* — which in a live system they never do, so practically it means "stale for a while, usually milliseconds, sometimes much longer under load." It produces specific, predictable anomalies: the stale profile edit that vanishes on refresh, the disappearing comment, the flickering like count, the resurrected deletion. These are not bugs in the colloquial sense — they're the *defined* behavior of the model, and they become bugs only when your product promised something stronger.

**Session guarantees** patch the worst of eventual consistency's gaps without paying for global coordination: **read-your-writes** (you always see your own last write, even if nobody else does yet — eliminates the vanishing-edit anomaly), **monotonic reads** (a value you already saw won't disappear on your next read — eliminates the flickering anomaly), and **monotonic writes** / **writes-follow-reads** (your own writes apply in the order you issued them). These are cheap: sticky routing or a version token the client presents on reads, not global consensus.

The cost gradient is real and monotonic: every step toward stronger consistency costs latency (more round-trips) and, during a partition, availability. The engineering rule that ties this all together: **use the weakest model that still keeps the product correct** — not the weakest you can get away with, not the strongest because it feels "safer." A flash-sale inventory counter needs linearizability (overselling is a business problem); a social feed is fine with bare eventual consistency; your own profile settings need read-your-writes but nothing stronger; a comment thread needs causal consistency (never show a reply before its parent) but not linearizability.

| Model | Guarantee | Typical cost | User-visible anomaly if you pick it |
|---|---|---|---|
| Linearizable | Single-copy, real-time order | Majority round-trip per op; minority refuses during partition | None (that's what you pay for) |
| Causal | Cause-before-effect everywhere | Causal metadata on writes | Concurrent items may reorder across replicas |
| Read-your-writes | See your own last write | Sticky routing / version token | Others may still see stale |
| Eventual | Converges if writes stop | Cheapest | Vanishing edits, flicker, resurrected deletes |

**Every step up this table buys correctness with latency and partition-time availability — pick the lowest row the product can tolerate.**

**Prove it:** For one real feature, write the user-visible behavior under three models (linearizable, read-your-writes, bare eventual), describe the concrete anomaly under each weaker one, and decide — with a one-sentence justification — which model the feature actually needs.

---

## Level 8 — CAP as a Daily Dial, and Replication

**Capability:** You treat CAP as a constraint tuned per-subsystem, per-request during a partition, and PACELC as the always-live latency/consistency tradeoff even without one. You can pick and defend a replication topology and concrete quorum numbers.

**Cluster:** CAP theorem (correctly read); PACELC; leader/follower replication and failover risk; multi-leader and conflict resolution; leaderless quorum (N/R/W); sloppy quorum and hinted handoff; read repair and anti-entropy.

**Teaching**

CAP is usually mis-taught as "pick two of three forever." The useful reading is narrower: **during a network partition**, for **each subsystem**, per request, you choose between staying **available** (AP — serve possibly-stale data) or staying **consistent** (CP — refuse to serve rather than risk divergence). "Consistency" here specifically means linearizability, not ACID or schema integrity. A shopping cart leans AP (take the order, reconcile later — the cost is paid at reconciliation); a bank ledger leans CP (refuse the withdrawal rather than double-spend — the cost is paid at request time, as an error). **AP pays at reconciliation, CP pays at request time — you're always paying, the choice is which moment.**

**PACELC** completes the picture: *else* (no partition), you still trade **latency** against **consistency** on every write, because every synchronous replica you wait for before acknowledging costs milliseconds. The dial never turns off — this is why "we're a CP system" as a blanket, permanent identity is a category error; it should be a per-subsystem, per-moment decision.

> **Common misconception:** "CAP means you permanently pick two of the three." The choice only bites *during a partition*, applies *per subsystem/request*, and "C" means linearizability specifically. The rest of the time PACELC's latency-vs-consistency dial is what you're actually tuning.

The mechanics that implement your position are the replication topologies:

**Leader/follower** — one node accepts all writes, replicates to followers; reads can go to the leader (consistent) or followers (possibly stale). Simple to reason about, but **failover is the dangerous moment**: if replication was asynchronous, un-replicated writes are lost when a follower is promoted; if the old leader wasn't actually dead, you get **split-brain** — two nodes both believing they're authoritative, diverging until merge, at which point there's no clean answer.

**Multi-leader** — writes accepted at multiple nodes, useful for cutting cross-region write latency, but it *guarantees* concurrent conflicting writes, so you're back to Level 6's resolution toolkit (LWW, CRDTs, merge, or surfacing the conflict).

**Leaderless quorum** — reads and writes go to several replicas directly, success determined by counts. The invariant **R + W > N** (read quorum + write quorum > replication factor) guarantees any read set overlaps any write set, so some replica in your read set has the latest value. Concretely with N=3: W=3,R=1 is strongly consistent on reads but fragile on writes (any node down blocks writes); W=1,R=3 is the reverse; W=2,R=2 is the balanced choice, tolerating one node down on either path. **Sloppy quorum** trades strict correctness for availability during partial outages — writes land on stand-in nodes and get delivered later via **hinted handoff** — an explicitly AP-leaning move. **Read repair** (patch a stale replica inline when a read notices disagreement) and **anti-entropy** (background reconciliation using something like Merkle trees) are what makes eventual consistency's "eventually" a bounded reality rather than a theoretical forever.

The practical discipline: choosing N, R, and W *is* choosing your consistency/availability position directly, and you must verify R+W>N explicitly for every configuration — it is not automatically true.

**Prove it:** For a system with two subsystems needing different answers (e.g., cart vs. account balance): state each one's CAP choice during a partition with a one-line justification, its PACELC stance normally, and a replication topology. For the quorum subsystem, pick concrete N/R/W and explain what they buy and what fails with one node down.

---

## Level 9 — Consensus and Agreement Under Failure

**Capability:** You can explain, at whiteboard-talk confidence, how a group of machines agrees on a single value or an ordered log despite crashes — majority quorums, Raft's leader election and log commit, and the FLP result's actual meaning.

**Cluster:** consensus defined; majority quorum overlap; why odd cluster sizes; the minority-must-stop rule; Raft (terms, election timeout, log replication, commit); the control-plane/data-plane split; FLP.

**Teaching**

Consensus is the problem of getting a group of machines to agree on a single value or, more commonly, on the order of an append-only log — who's the leader, what's the current config, what's the next log entry — despite crashes and lost messages. It is the hard core the easier patterns (replication, quorum reads) quietly depend on.

The non-negotiable mechanism is the **majority quorum**: a decision only commits once more than half the cluster acknowledges it. The reason this works is pure combinatorics: **any two majorities in the same cluster overlap in at least one node** — in a 5-node cluster, any two groups of 3 must share a member (3+3=6>5). That overlapping node can't have voted for two contradictory decisions, so two conflicting decisions can never both reach majority. This is why **cluster sizes should be odd**: a 4-node cluster needs a majority of 3 (same as a 5-node cluster) but only tolerates 1 failure instead of 2 — you paid for a node and gained nothing. 3, 5, and 7 are the standard choices, trading fault tolerance against per-commit round-trip cost.

The corollary is the **minority-must-stop rule**, non-negotiable: a partitioned minority — a group that cannot reach a majority on its own — must refuse writes, full stop. The moment a minority accepts a write, it has diverged from whatever truth is forming on the majority side; on reconnection, that's **split-brain**, ranging from painful to catastrophic to fix. Every real split-brain incident has a human decision point where someone overrode this rule under pressure.

**Raft** is the consensus algorithm designed to be understandable.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: election timeout, no heartbeat
    Candidate --> Leader: wins majority of votes
    Candidate --> Follower: sees higher term / another leader
    Candidate --> Candidate: split vote, new election
    Leader --> Follower: sees higher term
    note right of Leader: appends client writes, replicates,\ncommits once a majority stores the entry
```

**A Raft node is always a follower, candidate, or leader; a message from a higher term always forces a step down, which is how stale leaders get cleaned up.**

Its pieces: **terms** are numbered logical epochs with at most one leader each — a node hearing a message from a higher term immediately steps down. **Election timeout** is a randomized wait after which a follower with no heartbeat becomes a candidate, increments the term, votes for itself, and requests votes; randomization is critical because it makes one follower usually time out first and win before others even notice, avoiding a deadlock where everyone starts an election simultaneously. A candidate wins with votes from a majority (and only if its log is at least as current as the voter's — this is what prevents a stale node from overwriting committed entries). Once leader, it appends client writes to its own log, replicates to followers, and **commits an entry only once a majority has stored it** — safety follows directly from the overlap property, since any future leader's log must contain any majority-committed entry. Consensus underpins leader election, distributed locks, configuration stores, and database metadata layers — but it costs a majority round-trip per decision, so it belongs on the **control plane** (small, slow-moving, must-be-correct metadata) and never on the **data plane** (high-volume actual data, served by cheaper replication).

The honest caveat is the **FLP result**: in a fully asynchronous network (no bound on message delay), no deterministic protocol can *guarantee* consensus if even one node may fail — because you can never *prove* a node is dead versus merely slow, and an adversarial network can exploit that indefinitely. This sounds devastating but isn't: real systems escape it by using timeouts and randomization, which aren't "deterministic" in FLP's formal sense — they make indefinite stalling astronomically unlikely rather than provably impossible. Raft works in practice; FLP just tells you why you can never get a formal, timer-free guarantee, and reminds you a sufficiently pathological network can still stall a real cluster.

**Prove it:** Write a one-page plain-English Raft explainer covering the randomized election timeout, why a majority is required, what a minority partition must do, one concrete real-world use of consensus, and a correct one-sentence statement of FLP.

---

## Level 10 — Composing a Distributed System Honestly

**Capability:** You can take a real product and lay out a coherent design where failure handling, delivery semantics, ordering, consistency, replication, and consensus all reinforce each other — and you can defend, in plain English, exactly which guarantees you make, which you refuse, and what a user sees during a partition.

**Cluster:** coherence as a design property; per-data-class consistency decisions; recurring incoherence patterns; network hostility as a first-class default; deliberate ordering; incident-response mental models; the honesty move.

**Teaching**

The final level isn't a new technique — it's the judgment to assemble everything below into one design where the choices *reinforce* rather than fight each other. The recurring failure mode is a system that is locally sensible in every component and globally incoherent: strong consistency promised at the API but an eventually-consistent cache underneath it; idempotency keys on the payment path firing into a non-idempotent downstream fulfillment event; a CP consensus-backed config store sitting behind an AP load balancer that happily routes traffic to the partitioned minority. None of these are bugs in any one component — they're gaps *between* components that only show up under load or failure.

**Coherence** means deciding, **per data-class**, what consistency it actually needs, and paying for coordination only where correctness genuinely demands it. A real system typically has 4–8 data classes: financial ledger data (linearizable, high durability — the blast radius is real money and legal exposure), user session data (read-your-writes is enough — the blast radius is mild annoyance), analytics/telemetry (at-most/at-least-once, approximate is fine), configuration/feature flags (consensus-backed source of truth with a cheap TTL cache in front), and derived/materialized data (eventually consistent against the source is usually fine if staleness is bounded and visible). The rule: **every consistency guarantee bought beyond what correctness requires is a tax on latency, availability, and complexity** — the skill is knowing exactly where correctness demands it and nowhere else.

The master move is making the network's hostility a **first-class input, not an afterthought**: idempotency and end-to-end correctness checks are defaults from day one, not patches bolted on after an incident (retrofitting them is expensive and always leaves gaps — a chain with one non-idempotent downstream link isn't idempotent at all). Timeouts, backoff, retry budgets, and circuit breakers are present on every dependency from the start. Ordering is constructed deliberately (Lamport/vector clocks, consensus-backed logs) exactly where it matters for correctness, and explicitly *waived* — documented, not forgotten — everywhere it doesn't.

Running an incident with the right mental model matters as much as the design itself: the dead-or-slow problem is almost always present, and treating a merely-slow node as dead triggers premature failover and split-brain; treating a genuinely dead node as slow extends the incident. Retry storms are a constant risk without budgets and breakers in place. Split-brain reasoning — what happens if both partition halves believe they're authoritative — must be decided *before* the incident, not improvised during it.

The **honesty move** is the single most underrated practice in the field: state out loud, in plain English, exactly which guarantees you make and which you deliberately refuse, and trace each one to the actual mechanism that enforces it. "We guarantee no double charge" is either backed by an idempotency chain extending through every downstream hop plus reconciliation, or it's a hope, not a guarantee. "During a partition, reads may be stale for up to 30 seconds" is honest, testable, and tells your product team and downstream consumers exactly what not to build on top of it. The guarantees you refuse matter as much as the ones you make — saying "we do not guarantee search reflects writes within any window" prevents someone building a feature that silently assumes otherwise.

**Prove it:** Produce an end-to-end distributed design dossier for a real product: a per-data-class consistency table; delivery semantics and idempotency scheme for each critical write; the failure-handling defaults applied everywhere; the CAP/PACELC stance and replication topology per subsystem; where (and whether) you use consensus and what it costs; and a 3–4 paragraph plain-English defense — guarantees made, guarantees refused, and the exact user-visible behavior during a partition — that survives hostile questioning in a design review.

---

## TL;DR

- A remote call has three outcomes, not two: success, confident failure, and **silence** — and silence is the only one where a naive retry is dangerous, because an error never proves the operation didn't happen.
- The **dead-or-slow problem** is unsolvable in principle: you can never prove a remote node is dead versus merely slow. Every timeout, retry, and circuit breaker exists because of this one ambiguity.
- Every network call needs a **timeout**; retries need **exponential backoff + jitter + a retry budget + a circuit breaker**, or well-meaning clients turn a partial outage into a total one (retry storm).
- Make retries safe with **idempotency**: a client-generated key, a dedup record committed *atomically and as durably as the effect it guards*, and a duplicate returns the original success response.
- **Exactly-once delivery is impossible** (Two Generals); the honest semantics are at-most-once, at-least-once, and **exactly-once effect** (at-least-once + idempotent dedup). An ack proves *delivered*, never *performed*.
- Don't order cross-machine events by wall clock (drift + NTP jumps). Track causality with **happened-before**; Lamport clocks miss concurrency, **vector clocks detect it**. LWW silently discards concurrent writes — fine for substitutive data, catastrophic for additive; use **CRDTs** when nothing may be lost.
- Consistency is a **spectrum**, not a boolean: linearizable → causal → read-your-writes → eventual. Pick the **weakest model that still keeps the product correct** — every step up costs latency and partition-time availability.
- **CAP** is a per-subsystem, per-request choice *during a partition* (AP serves stale, CP refuses); **PACELC** is the latency-vs-consistency dial the rest of the time. For leaderless quorums, verify **R + W > N** explicitly.
- **Consensus** (Raft) rests on **majority overlap**: any two majorities share a node, so a minority partition must stop writing or risk split-brain. Use odd cluster sizes; keep consensus on the control plane, not the data plane. **FLP** says no timer-free deterministic guarantee exists — timeouts and randomization are how real systems escape it.
- The master skill is **coherence + honesty**: decide consistency per data-class, make network hostility a day-one default, and state plainly which guarantees you make, which you refuse, and what a user sees during a partition.

## Glossary

- **Acknowledgment (ack)** — confirmation a request was received; necessary but never sufficient proof the action was performed.
- **Asynchronous network** — a network model with no bound on message delay; the model FLP's impossibility result applies to.
- **Asynchronous replication** — acknowledging a write before replicas confirm it; lower latency, risk of lost writes on leader failure.
- **At-least-once** — delivery semantic: never lost, may duplicate. The honest default for reliable messaging.
- **At-most-once** — delivery semantic: may be lost, never duplicated.
- **Atomic check-and-act** — performing the "seen this key?" check and the resulting effect as one indivisible operation via a unique constraint or conditional write.
- **Availability (CAP)** — responding to every request during a partition, possibly with stale data.
- **Blast radius** — the scope of damage when a component or decision fails.
- **CAP theorem** — during a partition, a system must choose availability or consistency (linearizability), not both.
- **Cascading failure** — one hung/overloaded component drags down its callers.
- **Causal consistency** — causally related operations seen in causal order everywhere; concurrent ones may differ across replicas.
- **Causality** — cause-and-effect ordering: if A could have influenced B, B comes after A.
- **Circuit breaker** — stop calling a clearly-failing dependency (open), then probe cautiously (half-open), failing fast meanwhile.
- **Clock drift** — gradual divergence of two physical clocks running at slightly different rates.
- **Clock skew** — the instantaneous difference between two clocks at a given moment.
- **Coherence (design)** — a system's failure handling, delivery, ordering, consistency, replication, and consensus choices reinforcing rather than contradicting each other.
- **Commit** — the point a log entry is durably agreed by a majority and safe to apply.
- **Common knowledge** — all parties knowing a fact, knowing the others know it, ad infinitum — unattainable over an unreliable network.
- **Concurrent events** — neither happened-before the other; wall clocks can't reveal this, vector clocks can.
- **Consensus** — getting machines to agree on a single value or ordered log despite crashes and lost messages.
- **Consistency model** — the contract defining what values a read may legally return relative to recent writes.
- **Control plane vs. data plane** — the consensus-backed metadata/coordination layer vs. the high-volume data-serving layer.
- **Coordination** — synchronization (sync replication, consensus) that buys stronger guarantees at a latency/availability cost.
- **CRDT** — a data structure with commutative, associative, idempotent merge, guaranteeing lossless convergence of concurrent updates.
- **Data-class** — a category of data grouped by its consistency/durability/availability needs.
- **Dead-or-slow problem** — the fundamental inability to distinguish a crashed node from a merely slow one.
- **Deduplication (dedup)** — recognizing and discarding a duplicate via a stored idempotency key.
- **Distributed lock** — a cross-machine lock, typically consensus-backed.
- **Election timeout** — a randomized wait after which a follower with no heartbeat starts an election.
- **End-to-end argument** — only the communicating endpoints can truly verify a correctness property.
- **End-to-end check** — verifying the actual outcome at the endpoints rather than trusting delivery implies effect.
- **Eventual consistency** — replicas converge if writes stop; no bound on when or in what order otherwise.
- **Exactly-once delivery** — an impossible transport-layer guarantee over an unreliable channel.
- **Exactly-once effect** — the achievable outcome: at-least-once delivery + idempotent dedup = the action happens once.
- **Exponential backoff** — increasing wait between retries so clients back off a struggling dependency.
- **Failover** — promoting a follower to leader after leader failure; risks lost writes or split-brain.
- **Failure detector** — a component that suspects (never proves) a node has failed.
- **Fallacies of distributed computing** — the eight false assumptions: reliable, zero-latency, infinite-bandwidth, secure, static-topology, one-admin, free-transport, homogeneous networks.
- **FLP result** — no deterministic protocol guarantees consensus in a fully asynchronous network with even one faulty node.
- **Happened-before relation** — the partial order defining causality across events and nodes.
- **Hinted handoff** — temporarily storing writes for an unreachable replica elsewhere, delivered on recovery.
- **Idempotency** — one execution or many produce the same result and effect.
- **Idempotency key** — a unique client-generated identifier attached to every attempt of a logical operation.
- **Incident response** — operating a live system during failure with correct dead-vs-slow, retry-storm, and split-brain reasoning.
- **Inbox/outbox pattern** — durably recording send-intent (outbox) and dedup-on-receive (inbox) in the same transaction as the business change.
- **Jitter** — randomization added to backoff so failed-together clients don't retry together.
- **Lamport logical clock** — a per-node counter capturing happened-before but not concurrency.
- **Last-write-wins (LWW)** — keep the higher timestamp, silently discard the concurrent write.
- **Leader election** — choosing one node as write coordinator, in Raft via randomized timeouts and majority vote.
- **Leader/follower replication** — single write path through a leader, replicated to followers.
- **Leaderless replication** — reads/writes go to multiple replicas directly, success determined by quorum.
- **Linearizability** — the system behaves as one copy, each operation atomic at one instant, respecting real-time order.
- **Log replication** — the Raft leader copying entries to followers; commits once a majority has stored an entry.
- **Majority** — more than half the nodes; any two majorities overlap by at least one node.
- **Message broker** — transport middleware; its honest guarantees are at-most/at-least-once.
- **Monotonic reads** — once you've seen version V, you never see an older version later.
- **Monotonic writes** — a client's writes are applied in the order it issued them.
- **Multi-leader replication** — writes accepted at multiple nodes; guarantees conflicts requiring resolution.
- **N/R/W** — replication factor, read quorum, write quorum; R+W>N guarantees read/write set overlap.
- **NTP** — Network Time Protocol; corrects clock drift but can jump time forward or backward.
- **Partial failure** — one node can fail while others run fine; the defining property of distributed systems.
- **Partition (network)** — groups of nodes can talk within but not across the divide.
- **Physical clock** — hardware wall-clock time; unreliable for cross-machine ordering.
- **PACELC** — even without a partition, a system trades latency against consistency.
- **Quorum** — the minimum node count required for an operation to count as successful.
- **Raft** — an understandable consensus algorithm built on leader election and a replicated log.
- **Read repair** — patching a stale replica inline during a read when disagreement is found.
- **Read-your-writes** — a client always sees its own most recent write in subsequent reads.
- **Remote call** — invoking code on another machine; adds the third outcome, silence, vs. a local call.
- **Replica lag** — the delay between a write hitting the leader and a replica reflecting it.
- **Retry** — re-issuing a failed call; safe only with backoff, budgets, and idempotency.
- **Retry budget** — a cap on retries as a fraction of total traffic.
- **Retry storm** — a self-amplifying flood of retries turning a partial outage total.
- **RPC** — remote procedure call; makes a remote call look syntactically local, hiding the realities that make it not.
- **Sequential consistency** — all nodes agree on one total order, not necessarily matching real time.
- **Session guarantee** — a consistency promise scoped to one client's session (read-your-writes, monotonic reads/writes).
- **Split-brain** — two partition halves both believing they're authoritative, diverging irreconcilably.
- **Stale read** — a read returning an older value than the latest committed write.
- **Synchronous replication** — waiting for replica confirmation before acknowledging a write.
- **Term** — a Raft logical epoch with at most one leader; used to detect and reject stale leaders.
- **Thread pool exhaustion** — running out of worker threads because hung calls never time out.
- **Thundering herd** — many clients simultaneously retrying and overwhelming a resource.
- **Timeout** — a bound on how long a caller waits before giving up; mandatory on every network call.
- **Two Generals Problem** — the proof that two parties cannot achieve guaranteed common knowledge over a lossy channel.
- **Upsert** — an insert-or-update, naturally idempotent on its key.
- **Vector clock** — a per-node array of counters that can detect concurrency, unlike a Lamport clock.
