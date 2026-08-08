# L07 — Testing Realtime and Streaming Systems: Reconnection, Backpressure, Fan-out

## Intuition

Everything in L01 through L06 was building toward this. You learned that a green test is one sample from an interleaving space (L01), that you need to control time instead of sleeping through it (L02), that races have to be provoked on purpose (L03), that delivery is reorder/duplicate/drop until proven otherwise (L04), and that convergence needs bounded polling, not hope (L05). Realtime and streaming systems — chat apps, live dashboards, collaborative editors, trading feeds, multiplayer games — are the domain where all of that lands at once, on a long-lived connection, with a human staring at the screen waiting for the next update.

The thing that makes realtime testing distinct from "just another async test" is duration and state. An HTTP request-response test lives for milliseconds and has no memory. A WebSocket or SSE connection lives for minutes or hours, accumulates server-side state (a subscription, a cursor position, a "last seen sequence number"), and can die and come back at any point in that lifetime. Testing it well means testing three separate failure axes that a request/response test never has to think about:

1. **Lifecycle** — connect, subscribe, disconnect, reconnect, resume. Did the client pick up exactly where it left off, with nothing lost and nothing replayed twice?
2. **Flow control** — what happens when the producer is faster than one particular consumer? Does the system apply backpressure, drop messages, buffer unboundedly (memory leak), or kill the slow client?
3. **Fan-out** — when the same event stream is broadcast to N clients, does every client see events for a given key in the same relative order, even though the clients themselves are running at different speeds and on different threads/processes?

None of these are solved by "it worked when I clicked around in the browser for two minutes." They're solved by writing a test harness that can simulate many clients, kill and resurrect connections on command, throttle one consumer deliberately, and then assert precise invariants about what each client saw.

## What's actually happening

A realtime feature usually has this shape, regardless of transport:

```
Producer(s) -> Broker / fan-out layer -> per-connection buffer -> Client
```

- **Producer**: something emits events keyed by an entity (a chat room, a document, a stock symbol, a user).
- **Fan-out layer**: a pub/sub component (Redis pub/sub, a WebSocket hub, Kafka consumer groups, a Postgres LISTEN/NOTIFY bridge) that routes each event to every subscribed connection.
- **Per-connection buffer**: an outbound queue between "event is ready to send" and "bytes are on the wire," because the network write is not instantaneous and the client's TCP receive window is finite.
- **Client**: holds a cursor (last sequence number / offset / timestamp seen) so it can ask "resume from here" after a disconnect.

Three things go wrong in this pipeline that request/response testing never exercises:

**1. The resume point is a shared contract, and it's easy to get off-by-one.** The client says "I last saw sequence 41142." Does the server resend from 41142 (duplicate) or from 41143 (correct) or does it treat "resume from 41142" as "resume from the next checkpoint after 41142" (gap)? This is a boundary condition exactly like an array index bug, except it only shows up when a connection actually drops mid-stream, which manual testing rarely reproduces on purpose.

**2. Backpressure has four possible policies, and most systems pick one by accident rather than by design.** When the per-connection outbound buffer fills up because a client's reads are slower than the producer's writes, the system must choose:
   - **Block the producer** (fine for one slow consumer, catastrophic for fan-out — one slow client stalls everyone if the hub is single-threaded and not careful).
   - **Drop the oldest buffered messages** (client silently misses history; fine for a "latest price" ticker, disastrous for a chat log).
   - **Drop new messages** (client stalls further behind, catches up eventually — fine if messages are idempotent/replayable).
   - **Disconnect the slow client** (forces a resume/backfill cycle — turns backpressure into the reconnection problem).

   If nobody chose deliberately, the actual behavior is whatever the underlying library defaults to, and that default is almost never documented or tested.

**3. Fan-out ordering is per-key, not global, and conflating the two produces false failures or false confidence.** "All clients see messages in the same order" is too strong a claim for most systems — global total order across unrelated keys (chat room A vs. chat room B) usually isn't guaranteed and usually doesn't need to be. What must hold is **per-key ordering**: every client subscribed to room A sees room A's messages in the same relative order as every other client subscribed to room A. Testing "all clients agree on everything" will either be unnecessarily strict (chasing a guarantee the system never made) or, worse, miss the actual bug because a global-order assertion can pass by accident while per-key order is violated by a producer that fans out across multiple worker threads.

This lesson is the applied capstone: you're not learning a new primitive, you're learning to assemble a **multi-client, fault-injecting, time-controlled harness** around a live-ish server and assert on what each simulated client actually received.

## The workflow

1. **Pick (or build) a harness that runs the real server code with fake transport.** You want the actual connection-handling logic, sequence tracking, and buffer code under test — not a reimplementation of it. Two common shapes:
   - **In-process harness**: instantiate the server's hub/broker object directly in the test process, and connect "clients" that are just objects implementing the same interface a real socket would (an in-memory duplex stream, or a fake WebSocket that records what was sent to it). This is fast and deterministic — prefer it by default.
   - **Real-socket harness**: spin up the actual server on a local port and connect real WebocketClient/EventSource instances from the test. This is slower and less deterministic but catches serialization/protocol-framing bugs the in-process harness can't. Use it as a smaller, second-tier suite (integration layer, see L06).

2. **Give every simulated client a controllable identity: a cursor, a speed, and a kill switch.** A minimal client double looks like:

   ```ts
   class SimClient {
     received: Envelope[] = [];
     cursor: string | null = null;
     paused = false;

     onMessage(msg: Envelope) {
       if (this.paused) { this.backlog.push(msg); return; }
       this.received.push(msg);
       this.cursor = msg.seq;
     }

     disconnect() { this.hub.remove(this); }
     reconnect() { this.hub.subscribe(this, { resumeFrom: this.cursor }); }
     pause() { this.paused = true; }   // simulates a slow consumer
     resume() { this.paused = false; this.backlog.splice(0).forEach(m => this.onMessage(m)); }
   }
   ```

   The point of `pause`/`resume` isn't to simulate a UI pause — it's to simulate a consumer whose network read loop or event-loop turn is slow, without actually needing a slow network. That's controllable-time thinking applied to throughput instead of to clocks: you're making "slowness" a variable you can flip on and off deterministically instead of something you wait for.

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Hub
    C->>H: subscribe(room-1)
    H-->>C: seq 1, seq 2
    C--xH: disconnect
    H->>H: publish seq 3, client offline
    C->>H: reconnect, resumeFrom seq 2
    H-->>C: seq 3
    H->>H: publish seq 4
    H-->>C: seq 4
```

*The resume-from-cursor protocol: messages published while the client is offline are replayed on reconnect, in order, with no gap and no duplicate.*

3. **Drive a disconnect/reconnect mid-stream and assert the resume window precisely.** Don't just assert "client eventually catches up" — assert the exact set and order of messages relative to the drop point:

   ```ts
   test("client resumes with no loss and no duplication across a drop", async () => {
     const hub = new ChatHub();
     const client = new SimClient(hub);
     hub.subscribe(client, { room: "room-1" });

     hub.publish("room-1", { seq: "1", body: "hi" });
     hub.publish("room-1", { seq: "2", body: "there" });
     client.disconnect();                       // drop mid-stream
     hub.publish("room-1", { seq: "3", body: "missed me?" }); // sent while offline
     client.reconnect();                         // resumeFrom: "2"
     hub.publish("room-1", { seq: "4", body: "back online" });

     await pollUntil(() => client.received.length === 4);

     const seqs = client.received.map(m => m.seq);
     expect(seqs).toEqual(["1", "2", "3", "4"]);   // no gap, no dup
   });
   ```

   Run this three ways to cover the real bug surface: drop **between** two publishes (clean boundary), drop **during** delivery of a batch (the hardest case — did the in-flight batch get partially applied?), and drop **before any message was ever sent** (cursor is null — does resume-from-null correctly mean "from the beginning" or does it crash?).

4. **Force the backpressure path with a genuinely slow consumer and assert the chosen policy, not just "it didn't crash."** Pick one client, pause it, flood the producer past the buffer's high-water mark, and check the documented policy actually fires:

   ```ts
   test("slow consumer triggers the configured backpressure policy", async () => {
     const hub = new ChatHub({ maxBufferPerClient: 100, policy: "disconnect" });
     const slow = new SimClient(hub);
     const fast = new SimClient(hub);
     hub.subscribe(slow, { room: "room-1" });
     hub.subscribe(fast, { room: "room-1" });

     slow.pause();
     for (let i = 0; i < 150; i++) hub.publish("room-1", { seq: String(i), body: "x" });

     // fast client is unaffected
     await pollUntil(() => fast.received.length === 150);

     // slow client hit the policy: with "disconnect", it should be forcibly dropped
     expect(hub.isSubscribed(slow)).toBe(false);
     expect(slow.received.length).toBeLessThan(150);
   });
   ```

   Then write the *sibling* test for whatever policy you actually run in production — if it's "drop oldest," assert the buffer contains only the newest N messages and that the client's next delivery has a detectable gap it can react to (not a silent loss it can't detect). The failure mode worth naming here: **silent data loss that the client has no way to distinguish from "nothing happened."** If your protocol doesn't put a monotonic sequence number on every message, a dropped-oldest policy is invisible to the client and untestable from the outside — that's a design bug this test will surface long before backpressure testing does.

5. **Stand up N fan-out clients on the same key plus a decoy key, and assert per-key order under concurrent, differently-paced consumption.** This is where the multi-client harness earns its keep:

   ```ts
   test("all subscribers to the same room see room-local order preserved", async () => {
     const hub = new ChatHub();
     const clients = Array.from({ length: 5 }, () => new SimClient(hub));
     clients.forEach((c, i) => hub.subscribe(c, { room: "room-1" }));
     const decoy = new SimClient(hub);
     hub.subscribe(decoy, { room: "room-2" }); // unrelated key, interleaved publishes

     // pace clients differently: some pause/resume mid-stream
     clients[2].pause();
     for (let i = 0; i < 20; i++) {
       hub.publish("room-1", { seq: String(i), body: `msg-${i}` });
       hub.publish("room-2", { seq: `d${i}`, body: "decoy" }); // interleaved, different key
       if (i === 10) clients[2].resume();
     }

     await pollUntil(() => clients.every(c => c.received.length === 20));

     const orders = clients.map(c => c.received.map(m => m.seq));
     orders.forEach(order => expect(order).toEqual(orders[0])); // per-key order agreement
   });
   ```

   The decoy key is not decoration — it's there to catch a hub that accidentally serializes *all* publishes through one global lock or queue and therefore only *looks* ordered because nothing else is happening concurrently. Real fan-out bugs hide behind single-key tests that never exercise cross-key concurrency.

6. **Combine axes in at least one soak/stress pass.** Individually-green lifecycle, backpressure, and fan-out tests can still miss the bug that only appears when a client reconnects *while* another client is being throttled *while* a third joins fan-out late. Borrow L03's stress-run discipline: run a scenario generator that randomly interleaves connect/disconnect/pause/resume/publish across many simulated clients for a few thousand iterations with a fixed seed, and assert the invariants (no loss, no duplication, per-key order, no unbounded memory growth) hold every time. Treat any failure as a seed to replay and shrink, exactly as in L01/L03.

## Produce the artifact

Build a test suite for a chat-room feature (works equally for a live dashboard) with:

- `SimClient` / `SimHub` test doubles (in-process, fake transport, deterministic).
- `pollUntil`/`waitFor`-style bounded polling helper (from L05) instead of raw sleeps.
- Test 1 — **lifecycle/reconnect**: client connects, receives messages, disconnects mid-stream, server keeps publishing while it's offline, client reconnects with `resumeFrom`, asserts the exact sequence received has no gap and no duplicate. Include the null-cursor (first connection) and mid-batch-drop variants as separate cases.
- Test 2 — **backpressure**: one client paused/throttled, producer flooded past the buffer threshold, assert the configured policy (block / drop-oldest / drop-newest / disconnect) actually happened and that a fast sibling client was unaffected. Assert the client can *detect* any loss via sequence gap, not just that the system didn't crash.
- Test 3 — **fan-out ordering**: N clients on the same key plus at least one decoy key with interleaved publishes and staggered pacing (some clients paused/resumed mid-run); assert every same-key client's received order is identical, and that the decoy key's presence didn't perturb it.
- Test 4 (stretch) — a seeded randomized soak test that interleaves connects/disconnects/pauses/publishes across ~10 clients for ~1000 steps and asserts the same three invariants (no loss, no dup, per-key order) hold on every run; log the seed on failure so it's reproducible per L01/L03.

Keep the harness transport-agnostic (fake in-process pub/sub) as the primary suite; optionally add one real-WebSocket smoke test per L06's integration layer to catch protocol/framing issues the fake transport can't.

## Pitfalls

- **Testing only the happy reconnect, not the boundary.** "Client disconnects, reconnects, gets new messages" passes trivially and proves nothing about the resume-point contract. The bug lives at the boundary: the message published in the exact instant of the drop, the message published while offline, and the very first message after `resumeFrom` — test all three explicitly.
- **Silent data loss with no sequence numbers.** If your wire protocol has no monotonic identifier per message per key, you cannot write a loss-detection test — and neither can your production client. Fix the protocol before you fix the test.
- **Asserting global order instead of per-key order.** A test that expects all clients to agree on the interleaving of unrelated rooms/keys will be flaky against a correct system (no such guarantee exists) or, worse, will pass against a broken per-key-ordering system because it happened to only observe one key at a time. Always add a decoy/second key to your fan-out tests.
- **Backpressure tests that only check "no crash."** A policy that silently drops messages without the client noticing is a passing test and a production incident. Assert the client-observable contract (gap detection, disconnect event, or blocked producer), not just process survival.
- **Using real timers/real sockets for the whole suite.** A suite of real-WebSocket, real-`setTimeout` tests for every scenario in this lesson will be slow and flaky and will retrain the team to increase timeouts instead of fixing bugs. Keep the bulk of the suite in-process and time-controlled (L02); reserve a thin layer of real-socket tests for protocol-level smoke coverage.
- **One client per test.** Reconnection bugs and backpressure bugs are usually *fine* in isolation and only appear with a second client sharing the same hub/broker resource (lock contention, shared buffer, single dispatch loop). If your suite never runs 2+ concurrent clients, it isn't testing the fan-out layer at all — it's testing a degenerate single-subscriber path.
- **No stress/soak pass at all.** Deterministic single-scenario tests catch the bugs you thought of. The bug that ships to production is usually the interleaving nobody thought to write by hand — reconnect racing with a policy-triggered disconnect racing with a late-joining fan-out client. A seeded randomized soak run (mirroring L03's race-provocation discipline) is what catches that class before a user does.
- **Forgetting memory/buffer-growth assertions.** A backpressure policy of "buffer until the client catches up" without a cap is a slow-motion OOM. If you test backpressure at all, assert the buffer size has an upper bound, not just that messages eventually arrive.

## Terms used

- **realtime-connection-lifecycle-testing**: The umbrella practice this lesson teaches — simulating multiple streaming clients to exercise reconnection/resume, backpressure under a slow consumer, and fan-out ordering, as a deliberate test category distinct from request/response testing.
- **reconnection-resume-testing**: Verifying that a client which disconnects and reconnects mid-stream resumes from the correct point — no gap (lost messages), no overlap (duplicates) — including edge cases like dropping mid-batch or reconnecting with no prior cursor.
- **backpressure-testing**: Deliberately slowing one consumer relative to the producer to force the system's flow-control policy (block, drop-oldest, drop-newest, or disconnect) to trigger, then asserting that policy's client-observable contract holds and that other consumers are unaffected.
- **multi-client-ordering-test**: Running several simulated clients subscribed to the same key (plus a decoy on a different key) with staggered pacing, and asserting every same-key client observed messages in identical relative order — testing per-key ordering, not a false global-order guarantee.
- **sampling-vs-proof** (L01): a passing realtime test with 5 clients and one interleaving is still one sample; the soak/stress pass in step 6 is what pushes coverage further, per L01.
- **controllable-time** (L02): applied here to buffer/consumption *speed* (pause/resume) as well as clocks — making "slow" a deterministic toggle instead of a real wait.
- **race-provocation** (L03): the seeded randomized soak test that interleaves connect/disconnect/pause/publish is race-provocation applied to the connection-lifecycle domain.
- **delivery-semantics-under-test** (L04): the sequence-number/no-gap/no-duplicate assertions in the reconnection tests are delivery-semantics-under-test applied to a live connection instead of a queue consumer.
- **convergence-testing** (L05): `pollUntil(() => client.received.length === N)` is the same bounded-poll pattern from L05, applied to "has this client caught up" instead of "has this replica converged."

## Going deeper

- ../websockets/_index.md — protocol-level detail on WebSocket/SSE framing, ping/pong keepalive, and close-code semantics that the real-socket smoke layer (step 1's second tier) needs to account for.
- ../message-queues/_index.md — if your fan-out layer is backed by a real broker (Kafka, Redis Streams, NATS) rather than an in-process hub, its consumer-group and partition-key semantics are what actually determine your per-key ordering guarantee — read this before assuming "per-key order" is free.
- ../concurrency/_index.md — the shared-buffer/single-dispatch-loop bugs that only show up with 2+ concurrent clients (see Pitfalls) are concurrency bugs; L03's race-provocation techniques apply directly to the hub/broker's internals, not just to the test harness.
- ./L04-message-ordering-delivery.md — the sequence-number and idempotent-consumer patterns this lesson's reconnection tests depend on are specified in depth there.
- ./L05-eventual-consistency.md — the `pollUntil` convergence-polling pattern used throughout this lesson's assertions is taught there in full.
- ./L06-network-fault-injection.md — for the real-socket smoke-test tier, combine it with a fault-injecting proxy (kill the TCP connection, not just the application-level `disconnect()`) to catch bugs the in-process harness's clean `disconnect()` call can't reach.
- ./L08-deterministic-simulation-testing.md — the natural next step if step 6's seeded soak test isn't enough: running the entire hub/broker against a simulated network substrate for bit-for-bit reproducible fault scenarios.
- ../sre-reliability-engineering/_index.md — production chaos engineering and the backpressure *policy* decision (which of the four options to pick) are operational/reliability decisions this lesson assumes were already made; that guide covers making them.
