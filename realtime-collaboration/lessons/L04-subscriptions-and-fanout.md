# Subscriptions and Fan-out
> A client says "tell me about X" once, and the server pushes every future change to X without being asked again.

**Tier:** 4/10 - Fan-out | **Lesson handle:** `subscriptions-and-fanout`

## Intuition

Think about the difference between calling a friend every ten minutes to ask "anything new?" and giving them your number so they text you the moment something happens. The first is polling. The second is a subscription. Almost every realtime feature you've touched so far in this ladder — presence in Lesson 2, cursors in Lesson 3 — assumed the client was already "in the room" and updates just... arrived. This lesson is about the mechanism that makes that assumption true: how a client registers interest in something once, how the server remembers who's interested in what, and how one change gets pushed out to every interested party without the server doing a full table scan of its connection list on every write.

The word "subscription" gets used loosely in industry, so let's be precise about what it means here: a subscription is a standing registration — client says "notify me about topic T" — after which the server pushes matching events to that client for as long as the subscription is alive, with no further request needed. This is different from a request (client asks once, gets one answer) and different from a poll (client asks repeatedly on a timer). A subscription is the thing that turns a request/response API into a live one.

This lesson also introduces the piece of server-side state that everything downstream in this ladder depends on: the **subscription registry** — the data structure mapping "topic" to "set of interested sockets." Reconnect/resync (Lesson 7), per-document authorization (Lesson 8), and scaling fan-out across processes (Lesson 9) are all, underneath, registry problems. Get the registry model right here and those lessons will feel like natural extensions instead of new concepts.

## What's actually happening

Recall from Lesson 1 that a room is a persistent session with a server holding authoritative state and clients holding possibly-stale local views. A room is actually a special case of something more general: a **topic**. A topic is just a name for "a stream of updates about one thing" — it might be a whole room, or it might be much narrower: one document, one field within a document, one user's presence, one query's result set. The room from Lesson 1 is the topic granularity you get almost for free (one room = one topic). Real products usually need finer granularity than that, and that's where fan-out design gets interesting.

**The registry.** At its simplest, the registry is a map from topic key to a set of subscriber handles (socket IDs, or connection objects, or whatever your transport uses as an identity):

```
registry: Map<topicKey, Set<connectionId>>
```

When a client subscribes to `doc:42`, the server adds that client's connection ID to `registry["doc:42"]`. When something changes about document 42, the server looks up `registry["doc:42"]`, gets the set of subscribers, and sends the update to each one. When the client unsubscribes or disconnects, the server removes it from every set it was in — this cleanup step is where presence leaks (Lesson 8) and stale broadcast targets come from if you get it wrong.

Note the registry is usually indexed the other direction too — connection ID to set of topics — so that on disconnect you can find and clean up every subscription that connection held, instead of scanning every topic looking for it.

```
byConnection: Map<connectionId, Set<topicKey>>
```

Both maps must be kept in sync. This dual-index pattern (topic→subscribers, subscriber→topics) is the backbone of almost every realtime server you'll build or read the source of.

**Subscribe is not query.** This is the conceptual crux of the lesson, worth sitting with. A query asks "what is the current value of X?" and gets one answer. A subscription asks "register me for updates about X" and, separately, usually also wants "what is the current value of X right now?" so it isn't starting from nothing. Products almost always need both — but they are two different operations with two different failure modes, and conflating them is a common design mistake.

| | Query | Subscription |
|---|---|---|
| Cardinality | one request, one response | one request, many responses over time |
| When it's "done" | immediately after the response | never, until explicitly unsubscribed or disconnected |
| Server state created | none (or ephemeral, per-request) | a registry entry that persists for the connection's lifetime |
| Failure mode if lost | client just re-asks | client silently stops receiving updates and doesn't know it |
| Cost model | scales with request rate | scales with (subscriber count × update rate) — fan-out cost |
| Typical transport | REST/RPC call | WebSocket message + server push |

The reason to separate them explicitly: if you build "subscribe" as just "a query that happens to also open a channel," you tend to forget the registry cleanup, forget to handle duplicate subscribes, and forget that a subscription needs an initial state snapshot *plus* an update stream, not just one or the other. Treat subscribe as its own primitive with its own lifecycle: **request → initial snapshot → stream of deltas → unsubscribe/disconnect cleanup.**

**Fan-out mechanics.** "Fan-out" is the industry term for one event turning into N outbound messages. The naive version is a loop:

```
function broadcast(topicKey, message) {
  const subscribers = registry.get(topicKey) ?? new Set();
  for (const connId of subscribers) {
    send(connId, message);
  }
}
```

This is correct and, for a single process handling a few thousand connections, often good enough — don't reach for anything fancier until you've measured that this loop is actually your bottleneck. The things that make fan-out expensive at scale are (a) very large subscriber sets per topic (a "hot" broadcast topic with tens of thousands of subscribers), (b) very high per-topic update rates (cursor-style churn, though Lesson 3 pushed that onto a separate lossy channel specifically to protect this path), and (c) needing to reach subscribers connected to a *different server process* — which this single-process loop cannot do at all. That last problem is the entire subject of Lesson 9; for this lesson, assume one process, one in-memory registry, and focus on getting the subscribe/unsubscribe/broadcast contract right, because that contract doesn't change when you scale it out — only the implementation of `broadcast()` does.

**Topic granularity is a design decision, not a default.** Should "subscribe to document 42" really deliver *every* change to document 42 to *every* subscriber, even changes to fields they don't render? Often yes, for simplicity — let the client filter client-side. But for large aggregate objects (a big shared spreadsheet, a large document with many independent sections) subscribing at document granularity means every subscriber receives every edit anywhere in the document, which is wasted bandwidth and wasted client-side reconciliation work. The alternative is finer-grained topics (`doc:42:section:7`) with clients subscribing to only the ranges currently in view. This is a real tradeoff: coarse topics are simpler to implement and reason about (one registry entry, no need to reconcile overlapping subscriptions); fine topics reduce fan-out volume but multiply the number of registry entries and require the client to manage subscribe/unsubscribe as its viewport changes (subscribing to new sections on scroll, unsubscribing from ones that leave view). Most products should start coarse and split a topic only when they can show the fan-out volume actually matters.

## The workflow (copy this)

This is the sequence for implementing a subscription-based feature, in order:

1. **Name your topics.** Decide the granularity up front: room-level, document-level, or finer. Write down the topic key format (e.g. `doc:{docId}`) before writing any registry code — this is a schema decision, not an implementation detail, and changing it later means migrating every client's subscribe call.
2. **Build the dual-indexed registry.** `topic → Set<connection>` and `connection → Set<topic>`. Both directions, from day one — retrofitting the reverse index after you already have a cleanup bug is painful.
3. **Implement subscribe as snapshot + stream.** On subscribe: (a) authorize (can this client see this topic? — full treatment in Lesson 8, but even a stub check belongs here from the start), (b) add to both registry maps, (c) send the current state as an initial message, (d) from that point on, the client also receives every future broadcast to that topic. Steps (c) and (d) must not race — see Pitfalls.
4. **Implement unsubscribe and disconnect cleanup as one code path.** An explicit "unsubscribe" message and an abrupt socket close should call the *same* cleanup function. If they're separate implementations, one of them will drift and leak.
5. **Implement broadcast as registry lookup + send loop.** Keep this function dumb on purpose — it should not know anything about business logic, authorization, or conflict resolution. It just delivers a message to a set of connections. Business logic decides *when* to call it and *what* to put in the message.
6. **Decide what "the message" contains.** A full new state? A delta/diff? This interacts hard with Lesson 5 (optimistic edits use sequence numbers on deltas) and Lesson 6 (CRDTs vs OT change what a "delta" even looks like) — for this lesson, just be deliberate: don't silently start sending full snapshots on every change because it's easier, if your data is large, without acknowledging that's a bandwidth decision.
7. **Test the fan-out count, not just correctness.** Subscribe 3+ fake clients to the same topic, fire one change, assert all 3 (and only those 3) received it, and that a 4th unsubscribed/never-subscribed client did not.

## Produce the artifact

Build a minimal in-memory pub/sub registry and prove fan-out works with a concrete test, in whatever language you're using for this ladder. Requirements:

- A `Registry` with `subscribe(topic, connId)`, `unsubscribe(topic, connId)`, `unsubscribeAll(connId)` (for disconnect), and `broadcast(topic, message) -> deliveredTo: connId[]`.
- Internally maintain both the `topic → Set<connId>` and `connId → Set<topic>` maps, and keep them consistent through every operation.
- A fake "send" function that just appends `(connId, message)` to a log instead of touching a real socket, so the test is pure and fast.
- A test that: subscribes A and B to `doc:1`, subscribes C to `doc:2`, broadcasts a change to `doc:1`, and asserts the send log contains exactly A and B — not C, and not any connection that was subscribed and then explicitly unsubscribed before the broadcast.
- A second test that calls `unsubscribeAll(B)` (simulating B's disconnect) and confirms a subsequent broadcast to `doc:1` reaches only A.

This artifact — a working dual-indexed registry with passing fan-out tests — is the thing to keep and extend as you move through the rest of this ladder; Lessons 7-9 all build directly on top of it.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant S as Server (Registry)
    A->>S: subscribe(doc:42)
    S->>S: registry[doc:42].add(A)
    S-->>A: initial snapshot (doc:42)
    B->>S: subscribe(doc:42)
    S->>S: registry[doc:42].add(B)
    S-->>B: initial snapshot (doc:42)
    Note over S: Someone edits doc:42
    S->>S: broadcast(doc:42, delta)
    S-->>A: delta
    S-->>B: delta
    B->>S: unsubscribe(doc:42)
    S->>S: registry[doc:42].remove(B)
    Note over S: Another edit to doc:42
    S->>S: broadcast(doc:42, delta)
    S-->>A: delta
    Note over B: B receives nothing — no longer subscribed
```
**One subscribe registers a client for every future update to that topic — unsubscribe (or disconnect) must remove it from both index directions or the leak becomes a phantom broadcast target.**

## Pitfalls

> **Common misconception:** "Subscribing to a topic is basically the same as making a request for it — I'll just handle it in my normal request handler." No. A request completes and its handler returns. A subscription creates state (a registry entry) that outlives the handler and must be explicitly torn down later, possibly by a *different* event (disconnect) that has nothing to do with the original handler. If your mental model doesn't include "this creates a long-lived server-side object I am responsible for destroying," you will leak registry entries.

- **The snapshot/stream race.** Between "fetch current state to send as the initial snapshot" and "add this connection to the registry," if a broadcast happens in that gap, the client either misses it (registered too late) or gets it twice (registered before the snapshot was read, then the snapshot itself already includes the change, then the broadcast arrives too). The fix is ordering: add to the registry *first*, then read and send the snapshot — a duplicate delivered after a snapshot that already contains it should be a harmless no-op if your update-application logic is idempotent (a real requirement, and one Lesson 7 leans on hard for replay after reconnect). If your client-side apply logic isn't idempotent, this race will eventually produce a corrupted local state, rarely, under load — the kind of bug that shows up in production and never in dev.
- **Forgetting the reverse index, then leaking on disconnect.** If cleanup on disconnect requires scanning every topic's subscriber set looking for the departed connection, it's easy to skip that scan under time pressure ("it's rare, it'll get garbage collected eventually" — it won't, not from an in-memory Set) and the registry accumulates dead connection IDs forever. Symptom: `broadcast()` starts throwing on sends to closed sockets, or silently succeeding into the void, and nobody notices until the subscriber-count metric looks impossibly high.
- **Conflating "subscribed" with "authorized."** Just because a connection is in `registry["doc:42"]` doesn't mean it's still allowed to see document 42 — permissions can change mid-session. This lesson deliberately stubs authorization as a single check at subscribe time; Lesson 8 is entirely about why that's not sufficient on its own and what "revoke mid-session" requires.
- **Broadcasting to a set while iterating and mutating it.** If a message handler triggered by delivery can itself call `unsubscribe` (e.g., an error handler that tears down a bad connection), and you're iterating the subscriber `Set` directly, you can hit a mutate-while-iterating bug depending on your language's iterator semantics. Snapshot the subscriber list (e.g. `Array.from(set)`) before looping to send.
- **One giant topic when you needed several small ones (or vice versa).** Over-coarse topics waste bandwidth on updates nobody asked to see; over-fine topics create registry bookkeeping overhead and subscribe/unsubscribe churn as viewports move. There's no universal right answer — but it must be a deliberate choice at design time, not something that falls out of "whatever was easiest to code first."
- **Treating fan-out as "loop and send" forever without a growth plan.** The single-process loop is correct and fine for a long time. The mistake isn't using it — it's not knowing where its ceiling is, so scaling becomes a fire drill instead of a planned migration to the pub/sub backplane in Lesson 9.

## Terms used

- **Topic** — a named stream of updates about one thing; the unit of subscription. Granularity is a design choice (room-level, document-level, field-level).
- **Subscription registry** — server-side data structure mapping topics to their current subscribers (and, in the reverse direction, subscribers to their current topics).
- **Fan-out** — the act of delivering one event to N subscribers; also used loosely to mean "the whole subscribe→broadcast pipeline."
- **Subscribe / Unsubscribe** — the operations that add/remove a connection from a topic's subscriber set.
- **Snapshot** — the current full state of a topic, sent once at subscribe time so the client isn't starting from nothing before the delta stream begins.
- **Delta** — an incremental change message broadcast to a topic's subscribers, as opposed to a full snapshot.
- **Idempotent apply** — client-side update logic that produces the same result whether a given delta is applied once or more than once; required for safe snapshot/stream race handling and for replay in Lesson 7.
- **Backplane** — (forward reference, Lesson 9) the cross-process message bus that lets fan-out work when subscribers are spread across multiple server processes.

## Going deeper

- Look at how a production realtime product documents its subscription model publicly — for example, search for how Ably, Pusher, or Supabase Realtime describe "channels" and "presence channels" in their own docs. You'll see the same topic/registry/fan-out shape under different vocabulary; note especially how each one draws the line between "channel" (their word for topic) granularity and cost.
- Read about the "publish-subscribe" pattern in general (not realtime-specific) — it predates WebSockets by decades and shows up in message queues (e.g. the general pub/sub concept behind systems like Redis Pub/Sub or Kafka topics). Understanding it outside the browser context makes it clear that subscriptions-and-fan-out is a distributed-systems pattern, not a web trick.
- If you use GraphQL anywhere, look at how GraphQL subscriptions are specified versus queries and mutations — it's a clean, formalized version of exactly the query-vs-subscription distinction this lesson draws informally.

## Check yourself

1. Why is "subscribe" not just "a request that also opens a socket"? What server-side responsibility does treating it that way cause you to forget?
2. Describe the snapshot/stream race in your own words. What ordering avoids it, and what client-side property makes the remaining edge case harmless?
3. Why does the registry need to be indexed in both directions (topic→subscribers and subscriber→topics)? What breaks if you only have one direction?
4. What's the tradeoff between a coarse topic (whole document) and a fine topic (a section of a document)? Name one cost of each.
5. In the artifact test, why does the test explicitly check that a *non*-subscribed or *unsubscribed* client did NOT receive the broadcast, not just that subscribed clients did?

<details><summary>Answers</summary>

1. A request's handler completes and returns — there's nothing left to manage. A subscribe call creates a long-lived registry entry that must later be torn down by a *different* event (explicit unsubscribe, or disconnect) that the original handler doesn't control. Treating it as "just a request" causes you to forget the cleanup path entirely, leading to leaked registry entries.
2. Between reading the current state (to send as the initial snapshot) and adding the connection to the registry, a broadcast could happen and either be missed or double-delivered. Adding to the registry *before* reading and sending the snapshot avoids the missed case; the remaining double-delivery case is harmless only if applying the same delta twice on the client produces the same result (idempotent apply).
3. The reverse index (subscriber→topics) lets disconnect cleanup find every topic a given connection was subscribed to without scanning every topic's subscriber set. Without it, cleanup on disconnect is O(number of topics) or gets skipped for being "too expensive," and dead connection IDs accumulate in subscriber sets forever.
4. Coarse topics (whole document) are simpler — one registry entry, no viewport-driven subscribe/unsubscribe churn — but every subscriber receives every change anywhere in the document, even parts they don't care about, wasting bandwidth and client reconciliation work. Fine topics (per-section) cut wasted delivery but multiply registry entries and require the client to actively manage subscriptions as its view changes.
5. Because fan-out correctness has two failure directions: under-delivery (a real subscriber misses an update) and over-delivery (a message reaches someone who shouldn't get it — a correctness and, later, an authorization/privacy problem per Lesson 8). Only checking that subscribed clients received the message would miss bugs where the registry accidentally broadcasts to everyone regardless of subscription state.

</details>

## TL;DR

- A **subscription** is a standing registration ("notify me about T") that persists until explicitly ended — fundamentally different from a **query** (one request, one answer, no lasting server state).
- The **subscription registry** is a dual-indexed map: topic→subscribers *and* subscriber→topics. Build both directions from the start; retrofitting the reverse index later is where leaks come from.
- Subscribe = authorize → register in the registry → send an initial **snapshot** → then receive the ongoing **delta** stream. Register before snapshotting to avoid the race.
- **Fan-out** is just "look up the topic's subscriber set, send to each" — keep this function dumb; business logic decides when to call it.
- Unsubscribe and disconnect must share one cleanup code path — divergent implementations drift and leak.
- Topic granularity (whole room vs. one document vs. one field) is a deliberate cost tradeoff between bandwidth/relevance and registry/bookkeeping overhead — not a default to fall into.
- A single-process "loop and send" fan-out is correct and fine until measured otherwise; cross-process fan-out is a separate problem, covered in Lesson 9.
- Idempotent client-side delta application is a small investment here that pays off repeatedly — this lesson's race, and Lesson 7's reconnect replay, both lean on it.
