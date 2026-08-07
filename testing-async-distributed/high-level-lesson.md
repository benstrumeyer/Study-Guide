# Testing Async & Distributed Systems — The Complete Ladder

Async and distributed code breaks the one assumption that makes ordinary unit testing trustworthy: that a green test proves the code correct. The moment two things can happen independently — two goroutines, two services, a message that might arrive early or late, a client that might reconnect mid-write — a passing test only proves *one* schedule worked, not that every schedule works. This lesson teaches you, level by level, how to close that gap: from simply recognizing it exists, through controlling time, forcing races, faking brokers and networks, testing realtime systems, all the way up to deterministic simulation, formal consistency verification, and making all of it an organizational default instead of a retrofit. By the end you'll be able to look at any flaky async test and know exactly which nondeterminism source is at fault, which technique closes it, and how to build the artifact that proves the fix actually worked.

**How to use this lesson**: Read the levels in order — each one builds vocabulary and habits the next one assumes. After each level, try to state the "Prove it" artifact for a real test in your own codebase before moving on. Use me for spoken Q&A: ask "why does X matter," "give me another example," or "quiz me" at any point.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Sampling vs. proof | Recognize a green async/distributed test as one sample from an interleaving space, not a proof |
| 2 | Controllable time | Replace sleeps with an advanceable virtual clock to hit exact timing boundaries instantly |
| 3 | Race provocation | Force a suspected-bad interleaving on purpose and confirm the fix with a race detector and stress runs |
| 4 | Delivery semantics | Build a fault-injecting fake broker to prove a consumer survives reordering, duplication, and drops |
| 5 | Eventual consistency | Replace sleep-and-hope with bounded poll-until-converged tests, plus conflict resolution and session guarantees |
| 6 | Network fault injection | Bring chaos-style fault injection into CI with a fault-injecting proxy, safely and repeatably |
| 7 | Realtime/streaming | Simulate multiple streaming clients to test reconnection, backpressure, and fan-out ordering |
| 8 | Deterministic simulation | Run the whole system on a seeded, simulated network/disk/clock so faults are bit-for-bit reproducible |
| 9 | Correctness verification | Record real operation histories under active faults and check them against a named consistency model |
| 10 | Testability by construction | Make injectable seams and flaky-by-nature CI policy an org-wide default, not a one-off fix |

---

## Level 1 — Sampling vs. Proof

**Capability**: Identify every nondeterminism source in an async/distributed code path and know which are already solved at the unit level vs. which require system-level technique.

**Concepts in this level's cluster**: sampling-vs-proof; interleaving space; heisenbug; nondeterminism taxonomy; check-then-act / TOCTOU.

### Teaching

A deterministic unit test's "green" really does mean "proven for this input" — one path, fixed inputs, same order every time. The moment concurrency enters (two goroutines touching shared state, a message that could arrive before or after another, a client racing a server-side retry), the test stops exercising "the program" and starts exercising "the program, under the one schedule the runtime happened to pick, this one time." That's the **interleaving space**: the full set of legal orderings in which independent actors' operations on shared state can merge, given each actor's own internal order is preserved. Two actors with 3 touchpoints each already gives 20 possible shuffles; three actors gives 1,680 — and that's before branches, retries, or a fourth actor (the network) are added. A single test run samples exactly one point in that space, and worse, your local machine's scheduler bias (core count, load, warm caches) determines which points are even reachable — running the same test on a quiet laptop versus a loaded CI runner isn't repeating a sample, it's drawing from a differently-shaped distribution.

This is a different problem from ordinary flakiness. Ordinary "flaky test" means nondeterminism that's incidental and should be *removed* — a stale fixture, a shared test database. The sampling problem is the opposite: the nondeterminism *is* the property under test (a lock race, an ordering guarantee, a convergence bound), and you can't fix it away without deleting the thing you're verifying. The discipline this whole guide teaches is how to keep the nondeterminism while still extracting a meaningful verification signal — which needs different tools than "make the flaky thing stop."

A **heisenbug** is the sharpest illustration: a bug that changes behavior — often vanishes — when you try to observe it, because the observation (a log line, a breakpoint, a debugger) perturbs timing enough to shift which interleaving gets sampled. `fmt.Println` acquires a mutex and flushes to an OS pipe — slow relative to a memory access by orders of magnitude — so adding one log line to a racy goroutine can make the "bug" disappear not because it's fixed, but because you changed the odds of hitting the bad schedule from rare to vanishingly rare. Race detectors (Go's `-race`, ThreadSanitizer) are less timing-distorting than print debugging but are not neutral either, and critically they only see interleavings that actually executed.

Not all nondeterminism is the same shape, and misclassifying it wastes real time — teams spend a week adding retries to "fix" a scheduling race (retries just re-sample; they don't close the window) or spend a week hunting a race that was actually clock skew. The **nondeterminism taxonomy**: thread/goroutine scheduling (fixed by race provocation, Level 3), network timing (fixed by fault-injecting brokers/proxies, Levels 4 & 6), clock skew (fixed by virtual clocks, Level 2), I/O completion order (fixed by convergence testing, Level 5), randomness/IDs (fixed by seeded determinism, Level 8), process lifecycle (fixed by realtime lifecycle testing, Level 7). The first question when a test misbehaves intermittently should be "which row is this," not "let me add a retry."

The canonical shape of the bug this exposes is **check-then-act / TOCTOU** (time-of-check-to-time-of-use): read state to decide what to do, then act on that decision, with a window between the two where another actor can invalidate the read. A dedup-guarded webhook handler that reads "have I seen this event" and then writes "mark it seen" as two separate steps can double-charge a customer if two deliveries race through that window — and a test with two goroutines racing that handler can be green for months without ever actually landing in the dangerous interleaving, because one goroutine reliably wins the scheduler on that hardware.

The workflow to build an **interleaving inventory**: name the concurrent actors and the shared state they touch; write each actor's step sequence; enumerate interleavings and collapse them into observable-outcome classes (not raw shuffle counts); trace which class your existing test actually samples (instrument it, don't guess); mark unverified-but-plausible classes as the real risk; write the inventory down as a living artifact next to the test. Re-running the same test many times on an idle machine mostly re-samples the same narrow slice — it only helps if something between runs actually varies the schedule (load, jitter, `-race`, forced sync points).

**Prove it**: Write a documented interleaving inventory for one real concurrent test in your codebase — every plausible ordering, which ones the existing test actually samples (measured, not assumed), and which remain unverified.

---

## Level 2 — Controllable Time

**Capability**: Replace real sleeps and fixed waits with virtual clocks or bounded observable-condition polling — never a longer sleep.

**Concepts**: controllable-time; virtual clock / fake timer; time-travel testing; controllable scheduler; clock seam.

### Teaching

Two different things get called "mocking time," and conflating them wastes hours. **Freezing time** pins `Date.now()` to a fixed value — a snapshot, useful for "this record's timestamp is X" assertions, but it does nothing about the *passage* of time. If code calls `setTimeout(retry, 30_000)`, freezing the clock doesn't make 30 seconds elapse; the timer still needs real time or never fires. **Time travel** is different: a **virtual clock** you can drive forward. Tell it "advance 30 seconds" and every pending timer, timeout, or TTL check that was waiting on that boundary fires deterministically in milliseconds of real time — a five-retry exponential-backoff sequence that would take 90 real seconds now takes under one.

Under the hood a virtual clock is a small scheduler: a mutable "now" plus a priority queue (min-heap) of pending callbacks keyed by due time. `advance(30s)` bumps "now," pops every callback due `<= now`, and invokes them in due-time order — deterministically, never left to real OS scheduling. This is what **controllable scheduler** means: you control not just what time it is, but when and in what order queued work executes. Two wiring patterns exist: monkey-patched global fake timers (Sinon, Jest/Vitest, Python's freezegun/time-machine) that intercept global APIs with no code changes but go blind the moment some dependency spins a native thread outside those globals; and an explicit injected **clock seam** — a `Clock` interface with `now()`/`after(duration)` that production code depends on instead of the global — costing more upfront plumbing but working uniformly and seeding Level 10's org-wide convention.

A subtlety that causes real bugs: advancing the clock and draining the microtask queue are not automatically the same operation. If firing timer A schedules timer B via a `.then()`, a naive synchronous `tick()` fires A but misses B in the same pass. Modern async-aware advance APIs (`advanceTimersByTimeAsync`, `tickAsync`, Tokio's `time::advance`) flush microtasks between each timer pop so chained retries cascade correctly — using the sync variant on async code is a top cause of tests that just hang.

The workflow: inventory every wall-clock touchpoint (`Date.now`, `setTimeout`, TTL comparisons); introduce or confirm one clock seam per codebase (don't half-commit to two approaches); structure each test as a sequence of `advance()` calls with assertions in between, not one big jump to the end — this is what makes it "time travel" rather than "time skip"; enumerate every branch explicitly (success on attempt N, exhausting max attempts, backoff hitting its cap, TTL exactly-at-expiry vs. one-tick-before); assert on *timing*, not just outcome — that a retry fired at exactly the expected delay and that nothing fired one millisecond early; and prove no real waiting happened by keeping the suite under a second.

Pitfalls compound quickly: a single leftover direct `time.Now()` call silently opts that code out of the fake clock entirely (grep for it in CI); split-brain clocks happen when part of a system uses the injected fake and another still reads the real OS clock; jittered backoff (`delay = base * factor * (1 + rand())`) defeats exact-value assertions unless you also inject a seeded random source — same principle applied to entropy instead of time; and "happy-path-only" branch coverage — showing three retries succeed proves nothing about whether a fourth would have wrongly fired, so always assert the negative (`getTimerCount() === 0` after the sequence ends).

**Prove it**: A complete retry/backoff (or TTL-cache) test suite built entirely on an advanceable fake clock, asserting exact timing at each boundary — including the negative assertion that nothing pending remains after the sequence ends — running in well under a second with zero real sleeps.

---

## Level 3 — Provoking Races on Purpose

**Capability**: Design a test that deliberately provokes a specific suspected race and confirms both the provocation and the fix with a race detector.

**Concepts**: race-provocation; deterministic-interleaving-injection; race-detector-tooling; data race vs. race condition; happens-before; stress/soak testing; probe effect.

### Teaching

L01 established that a green test is one sample. This level is what you do once you stop passively sampling and start provoking on purpose: instead of running a test ten thousand times hoping the scheduler stumbles into the bad interleaving, you build a harness that reaches into the scheduling decision and forces it, every time.

The single biggest mistake here is conflating two failure classes. A **data race** is the narrow, tool-detectable case: two or more threads access the same memory location concurrently, at least one is a write, and there's no **happens-before** edge (a synchronization-established order) between the accesses. Race detectors instrument every memory access with shadow-memory vector clocks and flag unordered concurrent pairs — but they only see the interleaving that actually executed, so a racy access that never lands back-to-back in a given run produces a clean report even though the race is real. A **race condition** (the broader term) is any bug where outcome depends on order of operations, independent of synchronization — a check-then-act sequence can be built entirely from correctly-locked, individually-synchronized operations and still be wrong if the lock is released between the check and the act. A race detector finds **nothing** here, because every access it inspected was properly guarded. Teams run `-race`, get a clean bill, and ship a TOCTOU bug straight to production — this is the trap.

**Deterministic-interleaving-injection** is the fix: synchronization primitives (channels, barriers, latches, semaphores) inserted at the exact points where you hypothesize the bad ordering occurs, so goroutine A is mechanically paused at instruction boundary X until goroutine B is forced through boundary Y. You're not asking the scheduler to cooperate — you're removing it from the decision and driving the interleaving by hand. The canonical worked example: a bank `Withdraw` that checks balance and decrements it in two separate lock acquisitions. Every individual access is guarded — `-race` finds nothing — but the lock releases between check and act, so two concurrent withdrawals can both observe sufficient funds before either subtracts, producing an overdraft. Adding a test-only hook (`afterCheck`/`proceed` channels) lets a test pause goroutine A right after its check, let goroutine B complete a full withdrawal, then release A — reproducing the overdraft deterministically, every single run, not once in a thousand.

The fix is holding the lock across the entire check-and-act sequence — closing the window rather than narrowing it. Confirming the fix isn't "the old test happens to pass" — it's proving goroutine B is mechanically *blocked* on the mutex while A holds it (assert B doesn't complete within a timeout while A is paused mid-critical-section). Then run under the race detector anyway, to catch any *other* unsynchronized access your hypothesis didn't mention, and add a **stress/soak test** — hammering the same path N=1000+ times with real, unforced concurrency and the detector enabled — as the net for interleavings you didn't specifically hypothesize. The forced test proves one known-bad schedule is fixed; the stress test is your fuzzing net for the schedules you never thought of. Keep both — they catch different things.

Watch for the **probe effect**: instrumentation itself perturbs timing, so a hook added to test one seam can change the odds of hitting an unrelated race elsewhere. Keep hooks minimal and scoped. And watch for under-provisioned stress runs — too few goroutines or `GOMAXPROCS=1` on a small CI box may never force preemption at the contended instruction, giving a false-clean result.

**Prove it**: A forced-interleaving test that fails deterministically before a fix and passes deterministically after (using barriers/hooks, not sleep-based nudging), paired with a race-detector run and an N=1000+ stress/soak run under real concurrency.

---

## Level 4 — Message Ordering and Delivery Semantics

**Capability**: Build or wield a fault-injecting harness to test reordering, duplication, and drops on command.

**Concepts**: delivery-semantics-under-test; fault-injecting-fake-broker; idempotent-consumer-test; out-of-order-delivery-test; ordering guard; DLQ redrive; partition ordering.

### Teaching

No real message broker hands your consumer a single, perfectly ordered, exactly-once stream. Kafka guarantees order only within a partition — a rebalance can hand a partition to a different worker mid-stream, so a lower-offset message can genuinely be *processed* after a higher-offset one. SQS standard queues promise no ordering at all. **Duplication is the default cost of not losing messages**: an at-least-once broker redelivers if it doesn't get an ack in time, including the entirely normal case where your consumer processed fine but crashed a millisecond before committing the offset — the ack protocol can't distinguish "processed but not acked" from "not processed." Drops are real too (low-durability producer settings, DLQ discard policies), and the fix for drops is never "prevent them," it's "make redelivery idempotent" — which pushes the drop problem into the duplication problem you already have to solve. The upshot: there's no such thing as "exactly-once" as a feature you turn on and trust end-to-end for an arbitrary side effect. What you build is **effectively-once processing** — at-least-once delivery plus a consumer engineered and *tested* to be duplicate- and reorder-safe.

The consumer needs two independent defenses, neither sufficient alone: a **dedup store** keyed by message id (catches the exact same delivery redelivered) and an **ordering guard** keyed by a per-entity monotonic sequence — partition offset or producer-assigned version, never wall-clock time (catches a *different*, stale message for a key that already moved forward). Dedup alone doesn't stop a different message applying out of order; the ordering guard alone doesn't stop the same message reapplying if it still passes the "newer than what I have" check.

A **fault-injecting-fake-broker** simulates a broker's *failure surface*, not its API surface — independently dialing reordering, duplication, and drop rates, seeded so every failing run replays. Establish a canonical, fault-free run first as your oracle; every faulted run's assertion is "state equals canonical," the same fixed-point instinct as Level 5's convergence testing. Run each fault dimension in isolation first (pure reorder, pure duplicate, pure drop-then-retry) so a failure tells you which defense broke, then run them **combined** — production faults compound, and a rebalance produces duplication and reordering in the same few seconds. **DLQ redrive** — modeling drop-then-retry as two explicit phases, first delivery then a redrive sweep of whatever never showed up — is the phase that actually exercises the ordering guard, because the redriven message is now stale relative to whatever already landed. Iterate over 20-50 seeds per fault profile, not one, and on failure print the seed and the exact delivered sequence so a red CI run is a reproducible bug report, not a shrug.

Pitfalls that quietly invalidate this whole exercise: testing the fault injector instead of the consumer (the assertion must always land on consumer end state); confusing broker-level message-id dedup with business-level idempotency (a client that times out, retries, and the original request actually succeeded produces two *different* message ids meaning the same charge — that needs a business idempotency key, a superset of what message-id dedup covers); using wall-clock time as the ordering guard (producer clock skew and delayed retries silently reintroduce the exact bug); and splitting "mark as seen" and "apply the state change" into two non-atomic steps — if a consumer commits "I've seen X" then crashes before applying X's effect, the redelivered X is silently swallowed by your own dedup store, a self-inflicted drop. The seen-write and the state-write must be the same transaction.

**Prove it**: A self-contained fault-injecting fake broker plus an idempotent, order-tolerant consumer, with a test suite proving convergence to canonical end state under reordering, duplication, and drop-then-retry — separately and combined — across at least 20 seeds each.

---

## Level 5 — Testing Eventual Consistency

**Capability**: Write a convergence/'eventually' test without relying on fixed sleeps, and state the empirically observed convergence window.

**Concepts**: convergence-testing; bounded poll-until-converged; conflict resolution rule; genuine concurrency; session guarantees; CRDT algebraic properties; empirically observed convergence window.

### Teaching

`await writeToReplicaA(); await sleep(2000); expect(readFromReplicaB()).toBe(value)` lies twice. First, `sleep(2000)` is a claim about whatever load the CI runner had the day you tuned the number, not about the system — production replication might take 50ms or 5 seconds, and the test has no opinion on which is correct, only which number happened to pass once. Second, and worse, this test cannot fail in the way that matters: if replication silently breaks and never converges, the test says "flaky, retry it," someone bumps the sleep to 5000ms, and the bug ships.

An eventually consistent store actually makes three separable promises, and teams routinely test only the first: **convergence** (if writes stop, all replicas eventually agree — says nothing about *how long*, which is exactly why a fixed sleep is wrong: you're hard-coding a number the spec explicitly refuses to give you); **conflict resolution** (when two writers touch the same key with no causal relationship, a deterministic rule picks the outcome — last-write-wins by timestamp, vector-clock causal merge, CRDT semilattice merge — documented somewhere, and the test's job is to prove the implementation matches the documented rule, not to guess what "seems reasonable"); and **session guarantees** (a single client's own view stays sane even mid-convergence — read-your-writes, monotonic reads, monotonic writes — layered on top by sticky routing or causal tokens, and prone to silent regression when someone "simplifies" the routing logic).

The fix for sleep-and-hope is **bounded poll-until-converged**: write, then poll on a short interval until either the value matches or a timeout elapses, failing explicitly and only on timeout — and *recording how long convergence actually took* so the assertion becomes "converged within N seconds, here's the observed number" rather than "converged in exactly the time I guessed." Log or emit that number every run; if it creeps from 40ms to 4 seconds over a month of commits, you want a paper trail before it becomes an incident.

Conflict tests need **genuine concurrency**, not sequential calls with close timestamps — `await writeA(); await writeB();` is ordered by definition and tests trivial overwrite, not conflict, no matter how close the clocks look. You need a sync barrier forcing both writes in flight before either commits, or hand-constructed conflicting versions fed straight to the merge function. Test the resolution rule against its edge cases: last-write-wins needs an exact-tie test (what breaks the tie — is it documented?); vector clocks need both a genuinely concurrent pair *and* a genuinely causal pair, proving the system tells "no relationship" apart from "B saw A"; CRDT merges need their **algebraic properties** checked directly — `merge(a,b) == merge(b,a)` (commutativity) and `merge(a,a) == a` (idempotency) — because a subtle bug (a G-Set implemented as an array instead of a set) can violate idempotency while every "normal" scenario test still passes.

Session guarantees must be tested against deliberately-forced staleness — force one replica to lag (pause its replication feed), write through the client, read immediately from the session (which the underlying routing would otherwise send to the lagging replica), and assert the client still sees its own write. Testing against a replica that happened to already catch up proves nothing.

**Prove it**: A convergence test using bounded polling that logs the empirically observed convergence window, plus a companion conflict-resolution test that forces two genuinely concurrent writes (via barrier, not sequential awaits) and asserts the resolved value matches the documented rule deterministically on every run, including an exact-tie case.

---

## Level 6 — Simulating the Network in CI

**Capability**: Build or wield a fault-injecting proxy to test partitions and latency safely and repeatably in CI.

**Concepts**: network-fault-injection-in-ci; fault-injecting-proxy; split-brain-integration-test; black hole/partition; chaos-vs-CI-fault-injection; circuit breaker states.

### Teaching

A mocked HTTP client can trivially fake "throw an exception" or "return garbage," but it structurally cannot fake the two failure shapes that actually break resilience code in production: a connection that's *accepted* but never answers (a **black hole/partition** — the TCP handshake succeeds, so only a read/deadline timeout saves you, not a connect timeout — this is the closest analog to a real network partition: an LB with a dead target still in rotation, a follower that can reach clients but not its leader), and corrupted/partial HTTP responses. Mocks resolve synchronously in test time; they don't model *when* a byte arrives relative to your deadline, and they don't hold a real socket open while your code's real timer races it.

The bridge is a **fault-injecting-proxy** (Toxiproxy is the default recommendation — HTTP-controlled, scriptable, language-agnostic) sitting in front of a real, disposable dependency (docker-compose or testcontainers), so protocol behavior stays authentic and only the transport path gets corrupted on command. Name the resilience contract *before* touching the proxy — timeout after 2s, retry up to 3x with jittered backoff, open the circuit after 5 consecutive failures, half-open after a 10s cooldown — if it's not written down, this test is what forces you to write it down. Then script a fault timeline against the proxy's own control API (add a latency toxic, drive calls, remove it, add a black-hole toxic, drive calls, heal it) and assert on your own client's observable, caller-facing behavior and telemetry — did the timeout fire near the configured deadline, did the breaker transition to OPEN and then fail fast in microseconds without touching the network, did it recover once healed — never on the proxy's internal state.

A **split-brain-integration-test** is the sharper version applied to topology: sever *one specific link* (service-to-primary) while everything else — the replica link, the client-facing link — stays healthy. This is the case "just stop the container" never exercises, and the one that actually produces double-writes and dueling leaders in production. The assertion that matters isn't "did a request succeed," it's "did the system ever produce a response implying a guarantee it couldn't back up" — it must never silently accept a write as if it reached the primary, and it must never let two nodes both believe they hold the primary role.

**Circuit breaker states** — closed (calls flow normally), open (calls fail fast without touching the network after a threshold), half-open (a single probe call tests recovery after cooldown) — are exactly what this test tunes: run the same test at threshold 3, 5, and 10 failures against both a total black hole and intermittent 30% packet loss, because a pure consecutive-failure breaker never opens against sustained intermittent loss (an intervening success keeps resetting the streak), even though sustained loss is often operationally worse than a clean outage.

The crucial distinction, worth internalizing precisely: **CI-layer fault injection vs. production chaos engineering** are not the same activity, even though both inject real faults. CI-layer injection is hermetic — one dependency, one proxy, no real traffic, no blast radius, runs on every PR against a pre-declared contract, and its job is to catch a regression before merge. Chaos engineering (Chaos Monkey, game days) is exploratory — real infrastructure, real traffic, unfamiliar interactions, requires blast-radius limits and an abort mechanism, and its job is to surface failure modes nobody hypothesized. A green CI fault-injection suite does not mean the system survives a real AZ outage; a successful chaos game day doesn't mean the next PR won't quietly remove the timeout that made it pass. They're complementary, not substitutes.

**Prove it**: An integration test suite using a fault-injecting proxy in front of a real, disposable dependency that scripts a healthy→degraded→partitioned→healed timeline and asserts the client's timeout, retry-count, and circuit-breaker transitions match a pre-declared contract — plus a split-brain variant severing exactly one link.

---

## Level 7 — Realtime and Streaming Connection Lifecycle

**Capability**: Test realtime/streaming reconnection, backpressure, and cross-client ordering, not just the happy path.

**Concepts**: realtime-connection-lifecycle-testing; reconnection/resume testing; backpressure testing; multi-client-ordering-test.

### Teaching

Everything from Levels 1-6 lands at once here, on a long-lived connection, with a human watching the screen. An HTTP request-response test lives for milliseconds and has no memory; a WebSocket or SSE connection lives for hours, accumulates server-side state (a subscription, a cursor, a last-seen sequence number), and can die and come back at any point. Three failure axes a request/response test never has to think about:

**Lifecycle** — connect, subscribe, disconnect, reconnect, resume. The **resume point is a shared contract** and it's easy to get off-by-one: the client says "I last saw sequence 41142" — does the server resend from 41142 (duplicate), from 41143 (correct), or treat it as "resume after the next checkpoint" (gap)? This is exactly an array-index bug, except it only shows up when a connection actually drops mid-stream, which manual clicking-around testing rarely reproduces on purpose. Test it precisely: drop between two publishes (clean boundary), drop *during* delivery of a batch (was it partially applied?), and reconnect with a null cursor (does "resume from nothing" correctly mean "from the beginning," or crash?). Don't just assert "client eventually catches up" — assert the exact sequence received has no gap and no duplicate.

**Backpressure** — when a producer outpaces one slow consumer's outbound buffer, the system must choose a policy: block the producer (catastrophic for fan-out if the hub isn't careful — one slow client stalls everyone), drop the oldest buffered messages (silent history loss — fine for a price ticker, disastrous for a chat log), drop new messages (client falls further behind but catches up, fine if messages are idempotent), or disconnect the slow client (forces a resume cycle, turning backpressure back into the reconnection problem). If nobody chose deliberately, the actual behavior is whatever the library defaults to — undocumented and untested. The test must assert the *client-observable* contract of whichever policy is chosen (a detectable sequence gap, a disconnect event, a bounded buffer), not just "it didn't crash" — silent data loss the client has no way to distinguish from "nothing happened" is the failure mode worth naming explicitly, and it requires a monotonic sequence number on every message to even be detectable.

**Fan-out ordering** is per-key, not global, and conflating the two produces false failures or false confidence. "All clients agree on everything" is too strong — global order across unrelated keys (chat room A vs. room B) usually isn't guaranteed and doesn't need to be. What must hold is **per-key ordering**: every client subscribed to room A sees room A's messages in identical relative order to every other room-A client. A **multi-client-ordering-test** stands up N clients on the same key plus a decoy client on an unrelated key with interleaved publishes — the decoy isn't decoration, it catches a hub that accidentally serializes *all* publishes through one global lock and therefore only *looks* ordered because nothing else was happening concurrently.

The harness itself matters: build an in-process harness instantiating the real server's hub/broker object directly, with simulated clients as objects implementing the same interface a real socket would — fast, deterministic, and it exercises the actual connection-handling and buffer code, not a reimplementation of it. Give each simulated client a controllable identity: a cursor, a pause/resume toggle (simulating a slow consumer's read loop without needing a real slow network — controllable-time thinking applied to throughput), and a kill switch. Reserve a thin layer of real-socket tests for protocol/framing smoke coverage (Level 6's fault-injecting proxy applies here too — kill the TCP connection, not just call `.disconnect()`). Finally, borrow Level 3's stress discipline: a seeded randomized soak run interleaving connect/disconnect/pause/resume/publish across many clients for thousands of steps, asserting invariants (no loss, no duplication, per-key order, bounded memory) hold every time — individually-green lifecycle, backpressure, and fan-out tests can still miss the bug that only appears when all three collide.

**Prove it**: A test suite with a fake in-process transport covering (1) reconnect-with-resume showing no gap/no duplicate across a mid-stream drop, (2) a forced slow consumer proving the configured backpressure policy actually fires and is client-detectable, and (3) N clients plus a decoy key proving per-key fan-out order holds under staggered pacing.

---

## Level 8 — Deterministic Simulation Testing

**Capability**: Explain deterministic simulation testing and judge when it's worth building versus when chaos/integration testing suffices.

**Concepts**: deterministic simulation testing (DST); simulated I/O substrate; seeded fault injection; replay-from-seed; discrete-event simulation; BUGGIFY-style hooks.

### Teaching

Every prior level attacked one axis of nondeterminism with a purpose-built fake — L02 fakes the clock, L04 fakes the broker, L06 fakes the network. Real production bugs, though, often live in the *intersection* of axes: a message that arrives late because of network delay, exactly overlapping a disk write that tears because of a simulated crash. No single-purpose fake can produce that intersection. **Deterministic simulation testing (DST)** — the technique FoundationDB and TigerBeetle each independently converged on — builds one simulated universe instead: clock, network, and disk all driven by a single seeded PRNG, running the actual production code with only the I/O boundary swapped out. Run seed 4821 twice, get the byte-identical execution both times.

The core trick is **discrete-event simulation (DES)**: stop using real threads and a real clock, and run every simulated node as a cooperatively scheduled task inside one single-threaded event loop — a priority queue of `(fireAt, event)` pairs, where "now" is whatever the earliest queued event says it is. Every "concurrency" decision — which task runs next, when a message arrives, whether it drops, when a disk write tears, when a node crashes — is a pure function of PRNG draws seeded once. This is the **simulated I/O substrate**: injectable `Clock`/`Network`/`Disk` interfaces, each with a `Real*` implementation wrapping the OS and a `Sim*` implementation the harness controls, so the same business logic compiles against either.

**Seeded fault injection** means the PRNG isn't only choosing scheduling order — the same draws decide the fault schedule itself: which node crashes and when, which link partitions, which disk write tears. FoundationDB's `BUGGIFY`-style hooks are code-level injection points sprinkled through the real codebase saying "when running under simulation, let the PRNG decide whether to take the unlikely branch here" — this is what makes DST fuzzing rather than a fixed, hand-scripted scenario. **Replay-from-seed** is the payoff: because nothing in the simulated path reads real time or real randomness, `RunSimulation(seed=4821)` is pure — a bug found isn't a flaky report to shrug off, it's a rerun command, reproducible forever on any machine without a debugger attached. And because simulated time is free, a nightly job can execute tens of thousands of simulated cluster-years in minutes, searching the interleaving space Level 1 says a single green test can't cover — DST doesn't eliminate sampling, it makes sampling cheap enough to be exhaustive-in-practice, and hands you the exact seed the moment it finds a violation.

Invariant checkers run as always-on assertions after *every* simulated event, not just at teardown ("no two nodes ever accept different values for the same log index," "no client-acknowledged write is ever unrecoverable after a single-node crash") — these safety properties are the whole reason the exercise exists. A worked example: a two-node replicated log finds, on seed 31847 out of 50,000, that an acknowledged write is lost because a network reorder pushes a replicate message past its "still catching up" window at the exact tick the primary's own disk write turns out to be torn — neither fault alone breaks the invariant, but their intersection at that specific tick does. Manual QA and a staging chaos-engineering session both missed it across three sessions; DST found it in under four minutes because it can afford to search combinations no human would script by hand. The fix (make replication synchronous before acking) gets verified by replaying the same seed, then the seed is pinned permanently as a regression case — an unpinned fix is one refactor away from silently reintroducing the exact bug.

The honest cost/benefit: DST is the most expensive technique in this guide — it requires the production code itself to be written so every real-world touchpoint is swappable, not a test file bolted on in an afternoon. Reserve it for the one or two components where correctness under faults *is* the product (a replicated log, a consensus core, a storage engine), not as a default. And it complements, never replaces, chaos engineering (L06) and history-based verification (L09): the simulated substrate is a *model* of reality, and any fault mode it doesn't include (silent bit rot, a specific filesystem's fsync quirk) will never be found no matter how many seeds you run.

**Prove it**: A short design document for a full DST harness (substrate, scheduler, fault injector, invariants), a minimal working prototype of the substrate + scheduler for one component, and one documented seed that reproduces a real found bug.

---

## Level 9 — Verifying the Guarantee: Linearizability Checking

**Capability**: Design a Jepsen-style verification plan (fault schedule, history recorder, consistency checker) for a real, named guarantee.

**Concepts**: correctness-verification; operation-history-recorder; linearizability-checker; Jepsen-style-verification; indeterminate operation; register model; property-based distributed invariants.

### Teaching

Every prior level ends the same way: inject a fault, watch the system, confirm nothing looked obviously wrong. That's a real signal but not what "linearizable reads on this key" actually promises — a precise, falsifiable claim that every operation appears to take effect atomically at some instant between invocation and completion, and those instants can be arranged into a single global order consistent with real time. You can't verify a claim shaped like that by eyeballing requests; you verify it by recording *everything* every client did, with real timestamps, and asking an algorithm whether any valid global order could explain what was observed.

**Linearizability** sits at the top of a strict hierarchy: serializability says transactions behave as if run one at a time in *some* order (no real-time constraint); sequential consistency adds "every process sees the same order" but still doesn't respect real time; linearizability requires the global order of instants to respect real time whenever two operations don't overlap — if your write to x fully completes before my read even begins, I must see your write or something later, no exceptions. (Level 5's session guarantees are the weaker, per-client version of this same idea; linearizability is the system-wide version.)

An **operation-history-recorder** logs, for every client request: process id, operation type, real invocation and completion times (its own trustworthy local clock, never the server's), and what it returned — including the crucial case where it *never definitively returned*. Concurrent operations are the ones whose intervals overlap in real time; if A's completion precedes B's invocation, real-time order fixes A before B and the checker doesn't need to search anything there, but overlapping intervals mean either order is legal and the checker must consider both — which is why linearizability checking is provably NP-complete, not just fiddly. An **indeterminate operation** (`:info` in Jepsen's terms) — a timeout or dropped connection mid-request — must be modeled with an open-ended completion interval so the checker considers both "it applied" and "it didn't," rather than silently dropped (which hides real violations) or assumed-failed (which manufactures fake ones).

A **linearizability-checker** (classically Wing & Gong's algorithm; in practice Knossos or the faster Porcupine) is handed a small, precise **register model** — `read` returns the last written value, `write` always succeeds, `cas(old,new)` only succeeds if current equals `old` — and searches for *some* interleaving of the recorded operations that both respects real-time constraints and is a legal execution of the model. Find one and the history is linearizable, full stop; fail after exhaustive search and the checker returns a **minimal counterexample** — the smallest sub-sequence it couldn't reconcile with any legal order — which is your bug report. A single-register model is the wrong tool for multi-key transactional claims (serializability, snapshot isolation) — that needs something like Elle, which builds a dependency graph and hunts for cycles corresponding to named isolation anomalies. Using the wrong model doesn't just under-test — it can certify a history clean while missing exactly the violation class you claimed to prevent. **Property-based distributed invariants** generalize further, for claims that don't map to a named consistency model at all ("total balance across accounts is conserved") — a predicate checked over the history, exercised with large randomized concurrent operation sequences and shrunk to the minimal failing case.

**Jepsen-style-verification** ties it together: a workload generator producing genuine concurrency on a small set of hot keys (a workload spread across a million distinct keys never produces overlapping intervals worth checking) runs concurrently with a scheduled fault sequence (the "nemesis": partitions, process pauses, hard kills, clock skew, asymmetric one-way drops), while the recorder captures everything, and the checker runs offline afterward as an expensive batch job unconstrained by the run's real-time deadlines. A worked example that a chaos-style "no errors" test would sail straight past: during a partition, a write to a config key *completes* on the majority-side new leader, and five full seconds later — well outside any overlap window — a client still routed to the stale minority-side old leader reads the *old* value, because that node never confirmed its lease before serving. Both operations returned 200 OK; the bug is entirely in the value, checkable only against real-time interval ordering. Porcupine's search finds no legal placement and flags exactly this pair as the minimal counterexample, pinpointing a stale-leader read.

**Prove it**: A full Jepsen-style verification plan — a fault schedule ("nemesis") timeline, an operation-history recorder capturing real invocation/completion times including indeterminate results, a checker and model matched to one named, real guarantee — plus one concrete violation case the plan is designed to catch.

---

## Level 10 — Testability by Construction (and Flaky-by-Nature CI Policy)

**Capability**: Make injectable time/network/ID/random sources the default for every service from day one, and set org-wide conventions distinguishing flaky-by-nature tests from flaky-by-bug tests.

**Concepts**: testability-by-construction; retrofit cost curve; flaky-by-nature-ci-policy; stability gate; quarantine SLA; org-wide-fault-injection-program; heisenbug-triage-playbook; blast radius.

### Teaching

Every technique in Levels 1-9 quietly assumed the code in front of you *can* be tested that way — that time, network, identity, and randomness are already seams, not ambient global calls scattered through the codebase. They almost never are by default. The failure mode this level exists to prevent: an engineer excited about Level 2 goes to add a virtual-clock test and discovers the retry loop calls `time.Now()` directly in forty-three places across six files, none behind an interface. That's a multi-day refactor with regression risk, not an afternoon — and the **retrofit cost curve** means the cost of adding a seam grows with how much other code already depends on its absence: call sites accumulate, timestamps get persisted into storage formats, downstream services assume particular ID shapes. Day zero, a seam is a five-line interface; two years later it's a migration with a deprecation cycle. Nobody schedules "make service X testable" as its own project — it happens reactively, after an incident, which is exactly the compounding cost testability-by-construction exists to avoid by paying a small cost upfront as a platform default.

Four seams belong in the platform, not the feature: an injectable **Clock** (enables L02 and timestamp-based L05 conflict tests), an injectable **network client** (enables L04's fake brokers, L06's fault-injecting proxies, L07's realtime harnesses), an injectable **ID/UUID generator** (enables deterministic test fixtures and L08's seeded reproducibility — a DST run needs IDs to be a function of the seed, not wall-clock entropy), and an injectable **random source** (enables L03's reproducible stress tests and L08/L09's seeded fault schedules). None of these are exotic — each is "take an interface in your constructor instead of calling the ambient global directly." The entire retrofit problem exists because that one habit was left to individual discipline instead of made the default. Building the library isn't enough — without lint/CI enforcement banning the raw global calls outside the platform package (with a shrinking exceptions list as a migration tracker), adoption plateaus at whichever teams already agreed with you.

The **flaky-by-nature-ci-policy** is the mechanical classification CI needs to make correctly, because Level 1's whole premise is that some tests are *supposed* to be probabilistic — a soak test hitting a race window 1-in-200 runs, a convergence test with a generous bounded-poll timeout, a DST run exploring a huge seed space. Treat every intermittent failure identically ("flaky, retry it") and you get both failure modes at once: real bugs hide behind a blanket shrug, and the deliberately-probabilistic tests get disabled under deadline pressure because nobody distinguished them from noise. The decision table that separates them mechanically: does the failure rate stay stable and match a known, documented probability, or does it correlate with recent changes and trend upward? Does it reproduce with its own recorded seed (flaky-by-nature should, reliably; if a flaky-by-nature test doesn't reproduce with its own seed, *that itself* is a bug — nondeterminism leaking outside the injected seams)? Can the owner explain *why* it's probabilistic in one sentence citing the mechanism, or is the answer "it's always been like that"? This becomes a real **stability gate**: a deterministic lane with zero tolerance for intermittent failure, and a flaky-by-nature lane requiring seed capture on every run and a documented statistical pass threshold, with replay-by-seed as the mandatory first triage response — never "just rerun and see."

A **quarantine SLA** (e.g., 14 days) is what keeps a confirmed flaky-by-bug test from becoming a permanent, unmonitored graveyard — unresolved past the SLA, the test is deleted, not left quarantined indefinitely. And teams will mislabel flaky-by-bug as flaky-by-nature to dodge the fix unless the "it's probabilistic because..." explanation has to be written down and citable, not just asserted.

Fault injection has to be an **org-wide-fault-injection-program** with a named owner and published cadence, not a one-time chaos day — Level 6's CI-layer injection running on every PR, Level 8's DST runs weekly, staging chaos days monthly, production game days quarterly, each with an explicit **blast radius** (scope, abort criteria, a named kill-switch owner) signed off before the run, because a production game day run without one is how the exercise becomes the outage it was meant to prevent.

Finally, the **heisenbug-triage-playbook** exists because the instinct under on-call pressure is precisely backwards: add a log line, re-run, see it pass, close the ticket — the exact move most likely to hide a real bug (Level 1's observer-effect mechanism) rather than confirm its absence. A one-page playbook overrides that instinct: check the flaky-by-nature lane and replay by seed first; if it's supposed to be deterministic, classify which of the six nondeterminism-taxonomy sources it is; reproduce with a race detector or stress harness, never print debugging; write the interleaving-inventory row before fixing; confirm the fix under the *same* provocation mechanism that reproduced the bug; and if the root cause was a missing seam, file it against the migration tracker so the next engineer doesn't redo the whole investigation on the same service.

**Prove it**: An org-level charter document with four concrete parts — the platform seam library plus its lint enforcement rule, a stability-gate and quarantine policy with an SLA, a fault-injection program cadence table with named owners and blast radius per row, and a one-page heisenbug triage playbook tested by having someone who didn't write it use it on a real historical ticket.

---

## Glossary

**Heisenbug** — A bug that changes behavior or disappears when observed, because the observation (logging, breakpoints) perturbs the exact timing/interleaving that triggers it.

**Interleaving space** — The full set of possible orderings in which concurrent operations could execute or arrive relative to each other; a single test run samples one point.

**Sampling vs. proof** — A green async/distributed test demonstrates one interleaving worked once, not that every interleaving is correct.

**Virtual clock / fake timer** — A controllable substitute for the system clock that a test can advance programmatically instead of waiting on real wall-clock time.

**Time-travel testing** — Jumping a virtual clock forward past timeouts/backoff/expiry boundaries to exercise time-dependent branches without real sleeps.

**Race detector** — Tooling (Go `-race`, ThreadSanitizer) that instruments concurrent code to detect unsynchronized concurrent memory access.

**Deterministic interleaving injection** — Deliberately forcing a specific suspected-bad ordering via inserted synchronization points, so a rare race can be reproduced on demand.

**Stress / soak testing** — Running a concurrent operation many times in a loop (stress) or over duration (soak) to surface intermittent races or leaks.

**Idempotent consumer test** — Proving a message consumer reaches the same end state no matter how many times a message is redelivered.

**Fault-injecting fake broker** — An in-memory broker whose reordering/duplication/dropping behavior a test can control explicitly.

**Out-of-order delivery test** — Delivering messages in a shuffled order and verifying the consumer tolerates or correctly rejects the reordering.

**Convergence test** — Writing to one replica and asserting, within a bounded time budget, that other replicas eventually observe the same value.

**Eventually assertion (poll-with-timeout)** — Repeatedly polling a condition until true or timeout, failing fast on timeout rather than sleeping a fixed duration.

**Session guarantee testing (read-your-writes)** — Testing that a client observes its own prior writes even under only-eventual consistency between replicas generally.

**Conflict resolution testing (LWW / CRDT merge)** — Testing that concurrent conflicting writes resolve per the documented rule, not arbitrarily.

**Fault-injecting proxy** — A network proxy between a test and a real dependency that injects latency, drops, or partitions on command.

**Split-brain integration test** — Simulating a partition splitting a cluster into two groups that each still process requests, verifying correct detection/resolution.

**Backpressure testing** — Testing that a system signals, throttles, or sheds load correctly when a downstream consumer is too slow.

**Reconnection / resume testing** — Testing that a disconnected-then-reconnected streaming client resumes from the correct point, no gap, no duplicate.

**Multi-client ordering test** — Verifying per-key/per-stream ordering guarantees hold across several simultaneously connected clients.

**Deterministic simulation testing (DST)** — Running the entire system against a simulated network/disk/clock driven by a single seeded PRNG, so any run (faults included) replays bit-for-bit identically.

**Seeded fault injection** — Injecting faults into a deterministic simulation using randomness derived from one seed, so the exact fault sequence can be reproduced.

**Replay-from-seed** — Re-executing a failing simulation run from its seed to get the exact same sequence of events.

**Simulated I/O substrate** — The fake network, disk, and clock implementations a deterministic simulation runs real system logic against.

**Operation history recorder** — Instrumentation recording every client operation and its timing, producing the raw history a consistency checker analyzes.

**Linearizability checker** — A tool that determines whether a recorded operation history is consistent with a named consistency model, or points to a violation.

**Jepsen-style verification** — Combining an active fault schedule, a history recorder, and a consistency checker to prove or disprove a claimed guarantee under real faults.

**Property-based distributed invariant** — An invariant checked against many generated operation sequences and fault schedules, rather than one hand-written example.

**Testability by construction** — Injectable clock, network, ID, and random sources as the default way services are built from day one.

**Stability gate** — A CI policy requiring a minimum pass rate or clean repeated runs before a probabilistic-by-design test can block merges.

**Quarantine policy** — A process for temporarily isolating a flaky test from CI with an expiry/ownership rule so it doesn't rot unfixed forever.

**Flaky-by-nature test** — A test category that is inherently probabilistic by design (samples an interleaving/timing space), distinct from a flaky-by-bug test whose instability signals a real defect.
