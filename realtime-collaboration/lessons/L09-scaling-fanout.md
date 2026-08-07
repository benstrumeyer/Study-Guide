# Scaling Fan-out: Pub/Sub, Rooms, and Sharding
> One process can hold thousands of sockets, but not everyone in a room — a pub/sub backplane is what lets them hear each other anyway.

**Tier:** 9/10 - Fan-out at Scale | **Lesson handle:** `scaling-fanout`

## Intuition

Go back to Lesson 4's fan-out model: a client subscribes, the server keeps a registry of who wants what, and one change gets pushed to every interested socket. That model quietly assumed something you never said out loud — that the registry, and every socket in it, lives in the same process. One list, one loop, one `for (const socket of subscribers) socket.send(update)`.

That assumption is fine until it isn't. A single process can hold a lot of open WebSocket connections — tens of thousands is routine. It cannot hold *all* of them, and even if it could, you wouldn't want it to: one process is one restart away from every connected user going dark at once. So you run more than one. Now user A is connected to node 1, user B is connected to node 2, they're both in the same document room, and A makes an edit. Node 1 knows about A. Node 1 has never heard of B. The fan-out loop that used to be a single in-memory iteration now has to cross a process boundary it didn't know existed.

This is the whole lesson in one sentence: **fan-out only works within a process's own memory, so scaling past one process means rebuilding fan-out on top of a message bus that every process can talk to.** Everything else — rooms, sticky sessions, hot-room mitigation — is detail on top of that one structural fact.

## What's actually happening

Picture the single-process world first, because it's the mental model everyone starts with and it's *correct* right up until it isn't.

```mermaid
graph TD
    subgraph "Single process — Lesson 4's world"
        A[Client A] <--> N1[Node]
        B[Client B] <--> N1
        C[Client C] <--> N1
        N1 -->|in-memory subscriber map| N1
    end
```
**One process, one subscriber map, no cross-process problem — until traffic outgrows a single box.**

The moment you add a second node, the in-memory subscriber map stops being the whole truth. Node 1's map only knows about sockets attached to node 1. If you don't do anything about it, an edit from a client on node 1 will silently never reach a client on node 2 who is looking at the exact same document. Nobody gets an error. The message just doesn't go anywhere. This is the failure mode you're defending against, and it's insidious because it works perfectly in dev (one process, one node) and breaks only once you deploy more than one instance — which is usually the first time anyone thinks about scaling at all.

The fix is a **pub/sub backplane**: a message bus that every application node subscribes to, sitting between your app processes. Redis Pub/Sub, NATS, Kafka, a cloud provider's managed pub/sub — the specific product doesn't matter for this lesson; what matters is the shape. When a mutation happens on any node, that node doesn't just fan out to its own local sockets — it *publishes* the event to the backplane, on a channel keyed by room. Every node has previously subscribed to the channels for the rooms it currently has local clients in. The backplane redelivers the event to all subscribed nodes, and each node then does its own local fan-out to whichever of its own sockets are in that room.

```mermaid
sequenceDiagram
    participant A as Client A (Node 1)
    participant N1 as Node 1
    participant PS as Pub/Sub Backplane
    participant N2 as Node 2
    participant B as Client B (Node 2)

    A->>N1: edit(doc-42)
    N1->>N1: apply, fan out to local room-42 subscribers
    N1->>PS: publish(room-42, update)
    PS->>N2: deliver(room-42, update)
    Note over N1,N2: N2 subscribed to room-42 because it has a local client there
    N2->>B: fan out to local room-42 subscribers
```
**Every mutation gets a local fan-out and a backplane publish — the backplane is what lets nodes hear about rooms they don't personally hold sockets for.**

Notice the shape: local fan-out didn't go away. Lesson 4's registry-and-loop is still exactly how a node delivers to its own sockets. Pub/sub doesn't replace that — it's a second, outer layer that keeps every node's local registry in sync with what's happening on every other node. Each node is doing two things now: publish every local mutation to the bus, and subscribe to the bus for rooms it has local interest in, then fan out locally on receipt.

**Rooms as the unit of subscription.** This is why "room" as a concept (from Lesson 1) turns out to matter for scaling, not just for organizing state. If your pub/sub channel granularity is "everything" — one global firehose — every node has to filter every message to figure out if it cares, which burns CPU and bandwidth on messages nobody local wants. If the channel granularity is "one channel per room," a node only subscribes to the channels for rooms it actually has clients in right now, and unsubscribes when the last local client leaves that room. This is why rooms are called the **sharding unit**: the room is the natural boundary at which interest is scoped, so it's also the natural boundary at which subscription (and later, placement) is scoped.

**Sticky sessions.** WebSockets are stateful, long-lived TCP connections — unlike a stateless HTTP request, a socket can't be freely load-balanced to a different backend on every message, because the backend holds in-memory state about that connection (which room it's in, what it's authorized for, its sequence numbers from Lesson 5). So the load balancer needs **session affinity**: once a client's WebSocket handshake lands on node 3, every message on that same connection stays on node 3 for the connection's lifetime. This is usually done by hashing something stable about the client (a session cookie, a client ID) to pick the node, or by having the load balancer remember the mapping. Sticky sessions solve *placement of a connection*; they do nothing for cross-node delivery — that's still the backplane's job. The two mechanisms are often confused because they show up together, but they solve different problems: stickiness answers "which node does this socket live on," pub/sub answers "how does an update reach sockets on other nodes."

**Hot rooms.** Sharding by room works well when interest is roughly evenly spread across rooms. It breaks down when one room gets far more traffic or far more concurrent clients than the rest — a viral shared document, a company-wide meeting, a launch-day announcement thread. A hot room can concentrate enough connections and enough message volume that it overwhelms a single node's fan-out loop or a single pub/sub channel's throughput, even though the *rest* of the system is nowhere near capacity. The mitigations are qualitatively distinct approaches with real tradeoffs, not a single trick:

- **Fan-out tree / relay layer** — instead of the origin node publishing directly to every subscriber node, insert an intermediate layer of relay nodes that each hold a slice of subscribers, so no single node's socket list grows unbounded. Trades simplicity for a bound on per-node fan-out.
- **Read replicas of hot state** — for read-heavy hot rooms, replicate the room's current state to multiple nodes so reads don't all funnel through one place, at the cost of extra replication lag to reason about.
- **Splitting the room itself** — if the room's *content* is partitionable (e.g., different document sections, different sub-channels), shard it further so "the room" is no longer a single indivisible unit. Only works if the product semantics tolerate it.
- **Just accepting the ceiling** — for some products, capping room size or degrading gracefully (e.g., switching a huge room to lower-frequency updates) is more honest than building relay infrastructure for a rare case.

None of these are free, and a system without a hot-room story is fine until the one time a room goes viral — which is exactly when you can least afford it to be down.

> **Common misconception:** "Pub/sub replaces the subscriber registry from Lesson 4." It doesn't — it wraps it. Each node still keeps its own local, in-memory registry of *its own* sockets and does the fast local fan-out loop exactly as before. Pub/sub only solves the problem of getting a mutation from the node that received it to the *other* nodes that also have interested sockets. If you rip out local fan-out and route every single delivery through the backplane, including delivery to sockets on the same node, you've added a network hop and a serialization round-trip to the cheapest, most latency-sensitive path in the system for no reason.

## The workflow (copy this)

When you're standing up fan-out that needs to survive more than one process, work through it in this order:

1. **Confirm rooms are already your subscription boundary.** If Lesson 4's registry is keyed by room (not "give me everything" or "give me this one document field"), you're set up correctly for sharding. If it isn't, fix that first — retrofitting room-scoped subscriptions after adding pub/sub is strictly harder.
2. **Pick a pub/sub transport and decide what "at-least-once" means for you.** Most pub/sub backplanes (Redis Pub/Sub especially) do not guarantee delivery — a node that's briefly disconnected from the bus can miss a publish with no recovery, which is a different failure than the reconnect-and-resync problem from Lesson 7 and needs its own answer (durable log like Kafka, or accept the loss and lean on periodic resync).
3. **On every node, subscribe to a pub/sub channel per room the node has at least one local socket in.** Subscribe when the first local client joins a room; unsubscribe when the last local client leaves. Don't subscribe to channels for rooms with zero local interest — that's the whole point of scoping by room.
4. **On mutation, do local fan-out and backplane publish as two separate, both-mandatory steps.** Local fan-out serves your own sockets with minimum latency. The publish is what makes other nodes aware. Neither one substitutes for the other.
5. **On backplane receipt, treat it exactly like a local mutation for fan-out purposes** — same local registry loop from Lesson 4, just triggered by an inbound bus message instead of an inbound client message. Guard against re-publishing what you just received (a node shouldn't re-broadcast a message it got from the bus back onto the bus, or you get an infinite loop).
6. **Configure the load balancer for sticky sessions on the WebSocket upgrade path**, and keep authorization/session state either sticky-local or in a shared store the sticky node can read — don't assume every node can serve every connection interchangeably.
7. **Instrument room size and per-room message rate**, and decide your hot-room policy *before* you need it — relay layer, splitting, or an accepted ceiling. Whichever you pick, write down the number where it kicks in.

## Produce the artifact

Draw the deployment topology for a realtime feature you're building or maintaining, showing: N app nodes, the pub/sub backplane between them, the load balancer with sticky sessions in front, and at least two rooms with clients split across nodes to make the cross-node case explicit (not everyone in the same room on the same node — that hides the whole problem). Annotate one arrow as "local fan-out" and one as "backplane publish" so the two mechanisms are visually distinct. Then write one paragraph: what is your hot-room mitigation, and at what room size or message rate does it activate? If you don't have one yet, write "no mitigation — accepted ceiling of N concurrent clients per room" so the gap is a documented decision, not a silent gap.

## Pitfalls

- **Building and testing only against a single node.** Everything about fan-out works in local dev with one process. The cross-node bug only exists once you run two instances, which means it's invisible until staging or production — test with at least two app instances behind the same load balancer before calling fan-out done.
- **Forgetting to unsubscribe from empty rooms.** If a node never unsubscribes from a room's channel after its last local client leaves, it keeps paying the cost of receiving and discarding messages for rooms it has no one to deliver to — a slow bandwidth and CPU leak that scales with total rooms ever visited, not rooms currently active.
- **Treating pub/sub delivery as reliable when the chosen transport isn't.** Redis Pub/Sub, in particular, drops messages published while a subscriber is disconnected — there's no queue, no replay. If a node bounces for even a second, it misses whatever was published during that window, with no error and no signal. Know your transport's guarantee, and if it's fire-and-forget, lean on your Lesson 7 resync path as the safety net rather than assuming pub/sub alone is durable.
- **Conflating sticky sessions with data consistency.** Sticky sessions guarantee a *connection* stays on one node; they don't guarantee that node has the freshest room state, especially right after a client reconnects and might get routed to a different node than before. Don't use "it's sticky" as an excuse to skip the resync logic from Lesson 7.
- **No hot-room plan until a room actually goes hot.** The room that blows up traffic-wise is rarely the one you load-tested. Decide the mitigation and the threshold in advance; deciding it live, during an incident, on the room your biggest customer is currently in, is the worst possible time.
- **Re-broadcasting bus messages back onto the bus.** If the code path that handles an inbound pub/sub message doesn't distinguish it from a locally-originated mutation, you can accidentally publish it again, creating duplicate delivery or, worse, an amplifying loop across nodes.

## Terms used

- **Pub/sub backplane** — a message bus (Redis Pub/Sub, NATS, Kafka, a managed cloud pub/sub service) that sits between application nodes so a publish on one node is delivered to every other subscribed node, independent of any client connection.
- **Fan-out** — from Lesson 4: delivering one update to every locally-connected socket interested in it, via an in-memory subscriber loop.
- **Room** — from Lesson 1: the unit of shared state and, in this lesson, the unit of pub/sub subscription and sharding — a node subscribes to a room's channel only while it has local sockets in that room.
- **Sticky sessions (session affinity)** — a load-balancer policy that pins a given client connection to the same backend node for the connection's lifetime, required because WebSocket connections carry in-memory state that isn't portable between nodes on every message.
- **Sharding** — splitting total load across multiple nodes by a key (here, room) so no single node has to hold every connection or handle every message.
- **Hot room** — a room whose traffic or connection count is disproportionately larger than typical rooms, capable of overwhelming a single node or channel even when aggregate system load is fine.
- **At-least-once / at-most-once delivery** — whether a pub/sub transport guarantees a message reaches every current subscriber (durable log semantics) or can silently drop it for a temporarily-disconnected subscriber (fire-and-forget semantics, e.g. plain Redis Pub/Sub).

## Going deeper

- Look up how Redis Pub/Sub's delivery guarantees differ from Redis Streams, and why some realtime systems layer a durable log underneath plain pub/sub specifically to survive node restarts.
- Read how collaborative editors that publish their fan-out architecture (search for "presence sharding" or "room sharding websocket" write-ups from companies running large realtime products) describe their hot-room mitigations — the specific numbers will vary by product, but the shape of the tradeoffs (relay layers vs. splitting vs. accepted ceilings) recurs.
- Compare a broker-based backplane (Redis, NATS) against a peer-to-peer gossip approach between app nodes, and consider why almost nobody picks gossip for this — the operational simplicity of a central bus usually wins until you're at a scale most teams never reach.

## Check yourself

1. A client on node 1 edits a document. A different client, in the same room, is connected to node 2. Trace every hop the update takes to reach the second client.
2. Why can't you just make every pub/sub channel "everything, no room scoping" and filter client-side on each node? What does that cost you?
3. What specific problem do sticky sessions solve, and what problem do they *not* solve that people sometimes assume they do?
4. Your pub/sub transport is fire-and-forget (like plain Redis Pub/Sub) and a node's connection to the bus blips for two seconds during a burst of edits. What actually happens to those edits from that node's local clients' perspective, and what mechanism from an earlier lesson is your safety net?
5. Name two structurally different ways to mitigate a hot room, and one situation where "accept a ceiling" is the more honest answer than either.

<details><summary>Answers</summary>

1. Node 1 receives the edit, applies it, fans it out locally to any of its own sockets in that room, and publishes the event to the backplane on the room's channel. Node 2, having previously subscribed to that channel because it has a local client in the room, receives the publish and fans it out locally to its own sockets — including the second client.
2. You'd deliver every message to every node regardless of local interest, forcing each node to receive, deserialize, and filter traffic for rooms it has no clients in — wasted bandwidth and CPU that scales with total system traffic instead of the node's actual local interest, and it gets worse as you add more rooms and more nodes.
3. Sticky sessions solve *where a given connection is served from* — pinning it to one node so that node's in-memory per-connection state stays valid. They do not solve cross-node message delivery (that's pub/sub's job) and they don't guarantee the node a client lands on has the freshest state, especially after a reconnect.
4. Any edits published during that two-second gap are silently dropped for that node — no error, no retry, nothing arrives. The safety net is the reconnect/resync mechanism from Lesson 7: version numbers and a catch-up fetch let the node (and its clients) detect they're behind and pull a fresh snapshot or delta rather than relying on pub/sub having delivered everything.
5. Two structurally different mitigations: (a) inserting a relay/fan-out-tree layer so no single node's subscriber list grows unbounded, and (b) splitting the room's content into shardable sub-units if the product semantics allow it. "Accept a ceiling" is more honest when the hot-room case is rare enough, or the product tolerant enough of degraded behavior at extreme size, that building relay infrastructure would cost more engineering effort than the scenario justifies — better to cap and communicate the limit than build unused machinery.

</details>

## TL;DR

- One process's in-memory fan-out only reaches sockets on that process — scaling past one node means an update from node 1 will never silently reach node 2's clients unless you build a bridge.
- The bridge is a **pub/sub backplane**: every mutation gets a local fan-out (fast, in-memory, unchanged from Lesson 4) *and* a publish to the bus; other nodes receive the publish and do their own local fan-out.
- **Rooms are the sharding unit** — nodes subscribe to a room's channel only while they have local clients in it, keeping the backplane traffic scoped to actual interest instead of a global firehose.
- **Sticky sessions** pin a connection to one node for its lifetime (required because WebSocket state is in-memory and per-node) — this is a separate mechanism from pub/sub and solves a different problem (placement, not delivery).
- Know your pub/sub transport's delivery guarantee — fire-and-forget transports (plain Redis Pub/Sub) can silently drop messages during a brief disconnect; the Lesson 7 resync path is your safety net, not an optional extra.
- **Hot rooms** break the "shard evenly by room" assumption — plan a mitigation (relay layer, state splitting, or an accepted ceiling) before one goes viral, not during the incident.
- Test fan-out with at least two app instances before calling it done — the cross-node bug is invisible in single-process dev and staging setups that only ever run one node.
