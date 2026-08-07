# L05 — Testing Eventual Consistency: Convergence, Conflicts, and Session Guarantees

## Intuition

Somewhere in your test suite there is a line that looks like this:

```js
await writeToReplicaA(key, value);
await sleep(2000); // "should be enough time to replicate"
const result = await readFromReplicaB(key);
expect(result).toBe(value);
```

This test is lying to you twice. First, `sleep(2000)` is not a claim about the system — it's a claim about whatever load the CI runner happened to be under the day you tuned that number. Under real production load, replication can take 50ms or 5 seconds, and the test has no opinion about which is correct, only about which number made it pass once. Second, and worse: this test cannot fail in the way that matters. If replication silently breaks and never converges, the test doesn't say "replication is broken" — it says "flaky, retry it," and someone bumps the sleep to 5000ms. The bug ships.

Eventual consistency means the system promises convergence *eventually*, with no fixed bound in the model. That's a legitimate design — it's how DynamoDB, Cassandra, CRDTs, and every multi-region cache work. But "eventually" is not "untestable." You can't assert *when* convergence happens, but you absolutely can assert *that* it happens, within a bound you choose for the test environment, and you can assert what happens when two writers disagree about the same key at the same time. That's three different claims eventually-consistent systems make — convergence, conflict resolution, and session guarantees for a single client — and each one needs its own test shape. This lesson is about writing all three so they fail loudly when the guarantee breaks, instead of failing loudly when your sleep duration guessed wrong.

## What's actually happening

An eventually consistent store is really making a handful of separate promises, and teams routinely test only the first one (if that):

1. **Convergence** — if writes stop, all replicas will eventually hold the same value for every key. This says nothing about *how long* "eventually" takes, which is exactly why `sleep(N)` is the wrong tool: you're hard-coding a number the spec explicitly refuses to give you.
2. **Conflict resolution** — when two writers touch the same key concurrently (no causal relationship between them), the system has a deterministic rule for what wins: last-write-wins by timestamp, vector-clock causality with app-level merge, CRDT semilattice merge, application-defined merge functions, whatever. The rule is documented somewhere (or should be). The test's job is to prove the *implementation* matches the *documented* rule, not to guess what "seems reasonable."
3. **Session guarantees** — a single client's own view of the world should behave sanely even while the cluster is still converging. Read-your-writes (you don't see your own write disappear on your next read), monotonic reads (you don't see time run backwards), monotonic writes (your writes apply in the order you issued them). These are per-session properties layered on top of an otherwise weakly consistent store, and they're usually implemented with sticky routing, session tokens, or causal metadata — code that can silently regress.

The reason `sleep-and-hope` is so common is that convergence testing looks like it should be an integration test with a fixed wait, and the failure mode of a too-short sleep (flaky test) gets "fixed" by a human who doesn't understand this taxonomy — they just make the flake go away. The fix for flakiness is never "wait longer," it's "poll with a bound and make timeout itself the failure."

Different resolution strategies need different test setups, and conflating them is a common source of tests that pass without ever exercising the real rule:

| Resolution strategy | What the test must force | What it asserts |
|---|---|---|
| Last-write-wins (timestamp) | Two writes with controlled, close/identical timestamps, in flight simultaneously | Later timestamp wins; documented tie-break rule holds on exact ties |
| Vector clocks / causal versions | One genuinely concurrent (unrelated) pair AND one genuinely causal (B-saw-A) pair | Concurrent pair surfaces as a conflict needing app-level merge; causal pair auto-resolves to the later one, no conflict raised |
| CRDT merge (semilattice) | Two divergent local states fed directly into `merge()`, plus `merge(a,a)` and `merge(b,a)` | Result equals expected merged state; `merge` is commutative and idempotent regardless of replication path |
| Application-defined merge function | Two conflicting versions with a realistic domain shape (e.g. two edits to the same cart) | Merge function's output matches the documented business rule, not just "doesn't throw" |
| Multi-value / sibling return (Riak-style) | A conflicting pair that the store deliberately does *not* auto-resolve | Client receives both siblings and is forced to resolve; test proves the store does NOT silently pick a winner when it shouldn't |

There's a second reason this area gets neglected: conflict-resolution tests require you to *manufacture* the exact scenario the system is supposed to protect against — genuine concurrency, not "run these two calls in sequence and hope the timestamps land close." Sequential calls under `await` are ordered by definition, so a naive "concurrent write" test using `await writeA(); await writeB();` never actually exercises the conflict path at all — it tests sequential last-write-wins, which is nearly a tautology. You have to force both writes to be in flight before either commits, and you often have to control clock or version-vector values directly to hit the exact tie or near-tie the resolution rule cares about.

## The workflow

**Step 1 — Establish the topology under test.** Decide whether you're testing against real infrastructure (two Cassandra nodes in Docker Compose, an actual DynamoDB Local instance, a real Postgres logical-replication pair), or a fake/in-memory model of the store with injectable replication delay. Real infra gives you truth about the actual conflict-resolution code; a fake gives you speed and determinism for the 95% of tests that don't need the real engine. Most teams want both: a small number of tests against real infra (see L06 for fault injection at this layer) and a larger, fast suite against a fake with the same documented merge rule reimplemented in test code as an oracle.

**Step 2 — Write the convergence test as bounded polling, not a sleep.** The shape is: write, then poll the second replica on a short interval until either (a) the value matches, or (b) a timeout elapses, and fail explicitly and only in case (b). Crucially, *record how long convergence actually took* and assert against a generous ceiling, not the value you expect on a good day — the assertion is "converged within N seconds," not "converged in exactly the time I guessed."

**Step 3 — Separate "convergence when idle" from "conflict resolution under concurrent writes."** These are different tests with different setups. Convergence tests write once and wait. Conflict tests fire two writes that are *guaranteed* to overlap in flight — using a barrier, a controllable clock, or directly constructing the two conflicting versions and feeding them to the merge function — and then assert the resolved value matches the documented rule, deterministically, every run.

**Step 4 — Test the resolution rule against its own edge cases, not just the happy case.** Last-write-wins needs a tie-break test (identical timestamps — what breaks the tie? node ID? Nothing, and it's nondeterministic — is that documented and acceptable?). Vector clocks need a genuine concurrent (unordered) pair *and* a genuine causal (ordered) pair, so you prove the system correctly detects "no relationship" vs. "B saw A." CRDT merges need commutativity and idempotency checked directly: `merge(a, b) == merge(b, a)` and `merge(a, a) == a`, because those two properties are the entire reason the CRDT is safe to use, and a subtle bug (e.g., a G-Set implemented as an array instead of a set) can violate idempotency while every "normal" test still passes.

**Step 5 — Test session guarantees against the client's own session, deliberately reading from a replica that hasn't converged.** Read-your-writes: write through the client, then immediately read — from a replica that is *known* (via test harness control) to be behind — and assert the client still sees its own write, because the session layer is supposed to route around or paper over that lag. Don't test this against a replica that's already caught up; that proves nothing. Force the lag, then prove the guarantee holds anyway. A minimal shape for this:

```js
test('read-your-writes holds even when the routed replica is stale', async () => {
  const store = new ReplicatedStore({ nodes: ['A', 'B'] });
  // Force B to lag behind A indefinitely until released.
  store.pauseReplication('A', 'B');

  const session = store.openSession({ stickyTo: null }); // session-token routing, not node-pinned
  await session.write('cart:5', { items: 2 });

  // The store's session layer must route this read correctly (via
  // session token / causal metadata) even though B — the node the
  // session would otherwise land on — has NOT caught up yet.
  const value = await session.read('cart:5');
  expect(value).toEqual({ items: 2 });

  store.resumeReplication('A', 'B'); // cleanup, not part of the assertion
});
```

The `pauseReplication` call is the whole point: without forcing genuine staleness, a read-your-writes test can pass by accident because the background replication happened to finish before the read ran.

**Step 6 — Report the observed convergence window, don't just assert pass/fail.** Log or emit (to test output, to a metrics sink, to a CI artifact) the actual observed convergence latency each run. This turns your test suite into a low-grade continuous benchmark: if convergence time creeps from 40ms to 4 seconds over a month of commits, you want a paper trail, not just a suite that still barely passes under its generous timeout.

## Produce the artifact

Two companion tests. The first proves convergence with a bounded poll instead of a guessed sleep, and reports the empirically observed window. The second forces two genuinely concurrent conflicting writes and asserts the outcome matches the documented resolution rule.

```js
// convergence.test.js
// Store under test: two-node fake replicated KV with async, randomized
// replication delay (0-150ms) to simulate real network jitter.

const { ReplicatedStore } = require('./fakes/replicated-store');

async function pollUntilConverged(check, { timeoutMs = 5000, intervalMs = 20 } = {}) {
  const start = Date.now();
  while (Date.now() - start < timeoutMs) {
    const result = await check();
    if (result.converged) {
      return { converged: true, elapsedMs: Date.now() - start };
    }
    await new Promise(r => setTimeout(r, intervalMs));
  }
  return { converged: false, elapsedMs: Date.now() - start };
}

describe('convergence', () => {
  let store;

  beforeEach(() => {
    store = new ReplicatedStore({ nodes: ['A', 'B'], jitterMs: [0, 150] });
  });

  test('a write to node A eventually becomes visible on node B', async () => {
    await store.write('A', 'cart:42', { items: 3 });

    const { converged, elapsedMs } = await pollUntilConverged(async () => {
      const valueOnB = await store.read('B', 'cart:42');
      return { converged: valueOnB?.items === 3 };
    }, { timeoutMs: 3000, intervalMs: 20 });

    // Report the empirically observed convergence window. This is the
    // number that should show up in CI logs / metrics over time — if it
    // creeps upward across commits, that's a real regression signal even
    // when the assertion below still passes.
    console.log(`[convergence] cart:42 converged in ${elapsedMs}ms`);

    expect(converged).toBe(true);
    // Bound is generous on purpose: this asserts "converges in bounded
    // time," not "converges in exactly the time I saw locally."
    expect(elapsedMs).toBeLessThan(3000);
  });

  test('convergence still completes when node B is under read load', async () => {
    await store.write('A', 'cart:99', { items: 1 });
    const readers = Array.from({ length: 50 }, () => store.read('B', 'unrelated-key'));
    await Promise.all(readers);

    const { converged, elapsedMs } = await pollUntilConverged(async () => {
      const v = await store.read('B', 'cart:99');
      return { converged: v?.items === 1 };
    }, { timeoutMs: 3000, intervalMs: 20 });

    console.log(`[convergence] cart:99 under load converged in ${elapsedMs}ms`);
    expect(converged).toBe(true);
  });
});
```

```js
// conflict-resolution.test.js
// Documented rule (from the store's design doc): last-write-wins by
// wall-clock timestamp; on an exact timestamp tie, the write from the
// lexicographically higher node ID wins. This test exists specifically
// to catch the implementation drifting from that documented rule.

const { ReplicatedStore } = require('./fakes/replicated-store');

describe('conflict resolution: last-write-wins', () => {
  test('two genuinely concurrent writes to the same key resolve to the later timestamp', async () => {
    const store = new ReplicatedStore({ nodes: ['A', 'B'] });

    // A barrier forces both writes in flight *before* either commits, so
    // this actually exercises the conflict path. Sequential `await`s
    // would just test ordinary overwrite, not concurrent conflict.
    const barrier = store.createSyncBarrier(2);

    const writeA = store.write('A', 'profile:7', { name: 'Alice' }, {
      timestamp: 1000,
      beforeCommit: () => barrier.arrive(),
    });
    const writeB = store.write('B', 'profile:7', { name: 'Alicia' }, {
      timestamp: 1050, // later — should win
      beforeCommit: () => barrier.arrive(),
    });

    await Promise.all([writeA, writeB]);
    await store.waitForConvergence('profile:7', { timeoutMs: 3000 });

    const resolvedA = await store.read('A', 'profile:7');
    const resolvedB = await store.read('B', 'profile:7');

    // Both replicas must agree, and the agreed value must match the
    // documented rule (later timestamp wins) — not just "some" value.
    expect(resolvedA).toEqual(resolvedB);
    expect(resolvedA.name).toBe('Alicia');
  });

  test('an exact timestamp tie resolves by node ID, deterministically, every run', async () => {
    const store = new ReplicatedStore({ nodes: ['A', 'B'] });
    const barrier = store.createSyncBarrier(2);

    const writeA = store.write('A', 'profile:8', { name: 'from-A' }, {
      timestamp: 2000,
      beforeCommit: () => barrier.arrive(),
    });
    const writeB = store.write('B', 'profile:8', { name: 'from-B' }, {
      timestamp: 2000, // exact tie
      beforeCommit: () => barrier.arrive(),
    });

    await Promise.all([writeA, writeB]);
    await store.waitForConvergence('profile:8', { timeoutMs: 3000 });

    const resolved = await store.read('A', 'profile:8');
    // Documented rule: higher node ID wins on tie. 'B' > 'A'.
    expect(resolved.name).toBe('from-B');
  });
});
```

A slower, fresh reader should be able to look at these two files and answer, without reading any other code: how do we know replication actually finishes (not just "probably finishes"), how long does it currently take, and what happens when two clients step on each other at the same instant. If any of those three questions can't be answered from the test file, the artifact isn't done yet.

## Pitfalls

**The sleep that "usually works."** The original example at the top of this lesson. It doesn't fail when convergence breaks — it fails (flakily) when convergence is merely slow, and passes silently when convergence never happens but the sleep happened to outlast some other delay in the harness. Bounded polling with an explicit timeout failure is the fix; there is no version of a fixed sleep that is acceptable here.

**Sequential writes disguised as concurrent ones.** `await store.write('A', ...); await store.write('B', ...);` is not a conflict test no matter how close the timestamps are — it's a same-key overwrite test, and it will always pass trivially because there was never any real race. If your conflict test doesn't use a barrier, a controllable clock, or hand-constructed versions fed directly to the merge function, you likely haven't tested conflict resolution at all.

**Testing against a replica that already converged.** A read-your-writes test that reads from a replica which happened to catch up before the read runs proves nothing — the guarantee wasn't exercised. You need the test harness to *force* staleness (hold node B's replication queue open, or point the session at a replica you control directly) so the assertion is actually meaningful.

**Confusing "no observed conflict in N runs" with "no possible conflict."** This is L01's sampling-vs-proof problem showing up locally: running the conflict test 100 times without a failure tells you the barrier-forced race reliably reproduces the scenario you built, not that every interleaving the real system can produce is covered. Pair targeted conflict tests like these with soak/stress runs (L03) for broader interleaving coverage, and don't treat a green conflict-resolution suite as a correctness proof by itself.

**Merge functions that aren't actually commutative or idempotent.** For CRDT-based stores, skipping the direct `merge(a,b) == merge(b,a)` and `merge(a,a) == a` checks means you're relying on convergence tests to catch a violation indirectly, which they often won't — a G-Set backed by an array-with-duplicates can look convergent in a two-node happy-path test and still be provably broken. Test the merge function's algebraic properties directly, not just its observable output in one scenario.

**Timeout values chosen to make the test pass, not to reflect the system's actual SLA.** If the store's design doc says "converges within 1s p99," the test timeout should be meaningfully larger than that (say 3-5x, to absorb CI jitter) but should still be a real ceiling tied to a real number, not "whatever number stopped the test from flaking on my laptop." A convergence test with no documented basis for its timeout is a coin flip with extra steps.

**Ignoring session guarantees entirely because "the store is eventually consistent anyway."** Teams often correctly test convergence and conflict resolution and then skip session guarantees, reasoning that "eventual consistency" already covers it. It doesn't — read-your-writes, monotonic reads, and monotonic writes are guarantees layered *on top of* eventual consistency by application code (sticky sessions, causal tokens), and that layering code is exactly the kind of thing that regresses silently when someone "simplifies" the routing logic.

**Not reporting the observed convergence window anywhere durable.** A convergence test that only asserts pass/fail throws away the most useful signal it produces — the actual latency. Without logging or emitting that number, a slow regression (40ms to 4s over months) hides inside a test that keeps passing right up until it doesn't.

## Terms used

- **Convergence** — the guarantee that, absent new writes, all replicas eventually hold the same value for a given key. No fixed time bound is part of the model; a convergence test asserts *that* it happens within a chosen, generous test-environment bound, not *when* it happens in production.
- **Bounded poll-until-converged** — the replacement pattern for `sleep(N)`: check on a short interval, succeed as soon as the condition is met, and fail explicitly only after an explicit timeout elapses. The timeout is a real failure signal, not a magic wait.
- **Conflict resolution rule** — the deterministic policy the store uses to pick a winner (or produce a merge) when two writes to the same key have no causal relationship: last-write-wins by timestamp, vector-clock causality with app-level merge on true concurrency, or CRDT semilattice merge. "Documented rule" means this policy is written down somewhere authoritative that the test can be checked against.
- **Genuine concurrency (in a test)** — two writes that are provably in flight simultaneously, forced via a sync barrier, controllable clock, or directly hand-constructed conflicting versions — as opposed to two sequential `await`ed calls that merely have close timestamps.
- **Session guarantees** — client-session-scoped consistency properties layered on an eventually consistent store: read-your-writes (a client sees its own prior write), monotonic reads (a client's successive reads never go backward in time), monotonic writes (a client's writes apply in the order it issued them). Implemented via sticky routing, session tokens, or causal metadata, and testable by deliberately reading from a replica known to be lagging.
- **CRDT algebraic properties** — commutativity (`merge(a,b) == merge(b,a)`) and idempotency (`merge(a,a) == a`), the two properties that make conflict-free replicated data types safe to merge in any order and any number of times; testable directly against the merge function, independent of any particular replication scenario.
- **Empirically observed convergence window** — the actual measured elapsed time from write to observed convergence in a test run, logged or emitted as a metric so that convergence-latency regressions are visible over time, not just at the moment a fixed timeout finally trips.

## Going deeper

- This lesson is the "does the guarantee hold under one manufactured scenario" layer. For the deeper question — "does the guarantee hold under *every* interleaving a real fault schedule could produce" — see [L09 Verifying the Guarantee](./L09-linearizability-verification.md), which checks recorded operation histories against a named consistency model instead of asserting one scripted outcome.
- For forcing the underlying network conditions (partitions, latency, dropped acks between replicas) that make convergence and conflict scenarios realistic rather than purely logical, see [L06 Simulating the Network](./L06-network-fault-injection.md).
- For the concurrency-primitive side of "force the bad interleaving on purpose" that this lesson's barrier-based conflict test borrows from, see [L03 Provoking Races on Purpose](./L03-provoking-races.md).
- For controlling the clock directly when your resolution rule is timestamp-based (rather than hand-passing timestamps into the fake, as in this lesson's artifact), see [L02 Controlling Time](./L02-virtual-clocks.md).
- If your "two replicas" are actually message-queue consumers and the ordering guarantee is delivery-order rather than replica-convergence, that's a different test shape — see [L04 Message Ordering and Delivery Semantics](./L04-message-ordering-delivery.md).
- For running the exact same convergence/conflict scenario against the real distributed system with a seeded, reproducible fault schedule instead of a fake, see [L08 Deterministic Simulation Testing](./L08-deterministic-simulation-testing.md).
- Background reading on the distributed-systems theory behind these guarantees (CAP, PACELC, vector clocks, CRDTs) lives in [[../distributed-systems/_index.md]].
- For how flaky-by-design tests like these should be gated, quarantined, and replayed in CI rather than treated as ordinary deterministic tests, see [L10 The Architect](./L10-testability-by-construction.md) and [[../testing-in-ci/_index.md]].
