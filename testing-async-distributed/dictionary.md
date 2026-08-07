# Testing Async & Distributed Systems — Dictionary

**Heisenbug** — A bug that changes behavior or disappears when you try to observe or reproduce it, typically because timing, instrumentation, or debugging overhead itself perturbs the exact interleaving that triggers it. Common in concurrent and distributed code, where the bug depends on a specific race or ordering rather than a fixed input.

**Interleaving space** — The full set of possible orderings in which concurrent operations, threads, or messages could execute or arrive relative to each other. A single test run samples one point in this space; most of the space usually goes unexercised.

**Sampling vs. proof** — The core framing of this guide: a green async/distributed test demonstrates that one interleaving worked once, not that every interleaving in the space is correct. Confusing the two leads to false confidence in code that only happens to pass today.

**Virtual clock / fake timer** — A controllable, in-process substitute for the system clock that a test can advance programmatically (e.g., "advance 30 seconds") instead of waiting on real wall-clock time, so timeout- and TTL-driven code can be exercised instantly and deterministically.

**Time-travel testing** — Testing technique built on a virtual clock where the test jumps the simulated clock forward past timeouts, backoff windows, or expiry boundaries to exercise every time-dependent branch without any real sleeps.

**Race detector** — A tool (e.g., Go's `-race`, ThreadSanitizer) that instruments concurrent code at runtime to detect unsynchronized concurrent memory access, confirming a race condition exists (or no longer exists) independent of whether it happened to cause a visible failure in that run.

**Deterministic interleaving injection** — Deliberately forcing a specific, suspected-bad thread or goroutine ordering by inserting synchronization points (barriers, hooks, controlled pauses) into the code under test, so a race that only shows up rarely by chance can be reproduced reliably on demand.

**Stress / soak testing** — Running a concurrent or distributed operation many times in a tight loop (stress) or over an extended duration (soak) to surface intermittent races, leaks, or degradation that a single run would almost never hit.

**Idempotent consumer test** — A test proving that a message consumer reaches the same correct end state no matter how many times a given message is redelivered, which is required whenever the messaging system offers at-least-once (not exactly-once) delivery.

**Fault-injecting fake broker** — An in-memory or test-double message broker whose behavior (reordering, duplicating, dropping messages) can be controlled explicitly by the test, used to exercise a consumer's handling of delivery-semantics edge cases without a real message queue.

**Out-of-order delivery test** — A test that deliberately delivers messages to a consumer in a different order than they were produced, verifying the consumer either tolerates reordering correctly or explicitly detects and rejects it.

**Convergence test** — A test for an eventually-consistent system that writes to one node/replica and then asserts, within a bounded time budget, that other nodes/replicas eventually observe the same value — replacing a fixed sleep with an explicit, bounded wait on the actual condition.

**Eventually assertion (poll-with-timeout)** — An assertion pattern that repeatedly polls a condition until it becomes true or a timeout elapses, failing fast on timeout rather than either sleeping a fixed duration or spinning forever.

**Session guarantee testing (read-your-writes)** — Testing that a client observes its own prior writes on subsequent reads, even in a system that only guarantees eventual (not strong) consistency between replicas in general.

**Conflict resolution testing (LWW / CRDT merge)** — Testing that concurrent, conflicting writes to the same piece of data resolve according to the system's documented rule — last-write-wins (LWW) by timestamp, or a CRDT merge function — rather than being resolved arbitrarily or inconsistently across replicas.

**Fault-injecting proxy** — A network proxy placed between a test and a real dependency that can inject latency, drop connections, or simulate a partition on command, used to test a caller's timeout, retry, and circuit-breaker behavior at the integration layer.

**Split-brain integration test** — A test that simulates a network partition splitting a cluster into two groups that can each still process requests, verifying the system detects and resolves the split correctly rather than producing divergent, unreconciled state.

**Backpressure testing** — Testing that a system correctly signals, throttles, or sheds load when a downstream consumer is too slow to keep up with an upstream producer, instead of silently buffering without bound or dropping data unexpectedly.

**Reconnection / resume testing** — Testing that a streaming or realtime client that disconnects and reconnects picks back up from the correct point (no gap, no duplicate replay) rather than losing messages or restarting from scratch.

**Multi-client ordering test** — A test that connects several clients to a fan-out or broadcast system simultaneously and verifies that per-key or per-stream ordering guarantees hold across all of them, not just for a single client in isolation.

**Deterministic simulation testing (DST)** — A technique (popularized by FoundationDB, adopted by TigerBeetle and others) that runs the entire system against a simulated network, disk, and clock driven by a single seeded PRNG, so that any run — faults included — can be replayed bit-for-bit identically from its seed.

**Seeded fault injection** — Injecting faults (drops, delays, disk errors, process kills) into a deterministic simulation using randomness derived from a single seed, so the exact same sequence of faults can be reproduced by reusing that seed.

**Replay-from-seed** — The property of a deterministic simulation that lets you take the seed from a failing run and re-execute it to get the exact same sequence of events, turning a one-off failure into a reliably reproducible test case.

**Simulated I/O substrate** — The fake network, disk, and clock implementations that a deterministic simulation runs the real system logic against, standing in for real I/O so that timing and faults become fully controllable and reproducible.

**Operation history recorder** — Instrumentation that records every operation a distributed system's clients perform (and when), including operations affected by an active fault schedule, producing the raw history that a consistency checker analyzes afterward.

**Linearizability checker** — A tool that takes a recorded operation history and an expected consistency model (e.g., linearizability) and determines whether that history is consistent with the model, or points to a specific violation if it is not.

**Jepsen-style verification** — A verification methodology (named for the Jepsen testing project) that combines an active fault schedule (partitions, process kills, clock skew) with an operation history recorder and a consistency checker to prove or disprove a system's claimed guarantees under real faults.

**Property-based distributed invariant** — An invariant about system behavior (e.g., "total balance across accounts never changes") expressed as a property to check against many generated operation sequences and fault schedules, rather than a single hand-written example.

**Testability by construction** — An organizational convention where injectable clock, network, ID-generator, and random sources are the default way services are built from the start, so async/distributed testability doesn't require a later retrofit.

**Stability gate** — A CI policy requiring a test to demonstrate a minimum pass rate or run cleanly across multiple repeated executions before it's trusted to block merges, appropriate for tests that are probabilistic by design.

**Quarantine policy** — A defined process for temporarily isolating a flaky test from blocking CI while it's investigated, paired with an expiry or ownership rule so quarantined tests don't silently rot forever unfixed.

**Flaky-by-nature test** — A test category (async/distributed tests especially) that is inherently probabilistic because it samples from an interleaving or timing space, distinct from a flaky-by-bug test whose instability indicates a real defect in the code or the test itself.
