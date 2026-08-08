Testing Async Distributed. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/high-level-lesson.md)
5. [Sampling Not Proof](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L01-sampling-not-proof.md)
6. [Virtual Clocks](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L02-virtual-clocks.md)
7. [Provoking Races](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L03-provoking-races.md)
8. [Message Ordering Delivery](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L04-message-ordering-delivery.md)
9. [Eventual Consistency](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L05-eventual-consistency.md)
10. [Network Fault Injection](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L06-network-fault-injection.md)
11. [Realtime Streaming Testing](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L07-realtime-streaming-testing.md)
12. [Deterministic Simulation Testing](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L08-deterministic-simulation-testing.md)
13. [Linearizability Verification](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L09-linearizability-verification.md)
14. [Testability By Construction](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/lessons/L10-testability-by-construction.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/testing-async-distributed/_design.md)


Part 1. Index.

Testing Async & Distributed Systems.

A passing test for async or distributed code is one sample from a combinatorial interleaving/ordering space, not a proof of correctness, this guide teaches the discipline for closing that gap: virtual clocks that fast forward through timeouts and backoff, fault injecting brokers and proxies that reorder, duplicate, and drop on command, convergence and linearizability checks that replace "sleep and hope," and the deterministic simulation testing technique that makes distributed faults bit for bit reproducible. It finishes with the org wide convention setting that makes injectable time, network, and randomness the default instead of a retrofit.

Map.
Rubric, rate yourself 1 10 across the dimensions that separate a novice from an architect
Concepts, the route up, rung by rung
Dictionary, every term used in this guide, defined

Lessons.
The Sampling Problem: A Green Test Is One Sample, Not a Proof
Controlling Time: Virtual Clocks and Time Travel Testing
Provoking Races on Purpose: Stress Testing and Interleaving Injection
Message Ordering and Delivery Semantics Under Test
Testing Eventual Consistency: Convergence, Conflicts, and Session Guarantees
Simulating the Network: Partitions, Latency, and Partial Failure in CI
Testing Realtime and Streaming Systems: Reconnection, Backpressure, Fan out
Deterministic Simulation Testing: Replacing the World With a Seed
Verifying the Guarantee: Linearizability Checkers and History Based Testing
The Architect: Testability by Construction Across the Org


Part 2. Rubric.

Testing Async & Distributed Systems, Rubric.

Rate yourself 1 10 on each dimension. The anchors describe what that score band actually looks like in practice, not just a vibe.


Part 3. Concepts.

Testing Async & Distributed Systems, Concepts (the route up).
sampling vs proof, Start here: internalize that a passing async/distributed test is one sample drawn from a combinatorial interleaving/ordering space, not a proof that every ordering is correct. Everything else in this guide exists to shrink the gap between "sampled once" and "verified."
controllable time, Replace "freeze now" with an advanceable virtual clock so timeouts, backoff, retries, and TTL expiry can be fast forwarded through instantly instead of waited out in real time.
race provocation, Stop hoping a suspected bad thread or goroutine interleaving shows up in CI by accident; deliberately force it with injected sync points, then confirm both the provocation and the fix with race detector tooling and stress/soak runs.
delivery semantics under test, Build a fault injecting fake broker that reorders, duplicates, and drops messages on command, and use it to prove a consumer's idempotency and ordering handling actually holds rather than merely looking correct on the happy path.
convergence testing, Replace "sleep and hope it replicated" with bounded poll until converged assertions, then extend the same discipline to conflict resolution and session guarantees like read your writes.
network fault injection in ci, Bring fault injection down from production chaos experiments into the integration test layer, using fault injecting proxies to simulate partitions and latency safely and repeatably in CI.
realtime connection lifecycle testing, Apply everything so far to a live domain: simulate multiple streaming clients to test reconnection/resume, backpressure under a slow consumer, and ordering across fan out.
deterministic simulation testing, Go further still, run the whole system against a seeded, simulated network/disk/clock substrate so cluster behavior under faults becomes bit for bit reproducible and exhaustively fuzzable.
correctness verification, Stop asking "does it seem to work" and start recording real operation histories under an active fault schedule, then check them against a named consistency model with a linearizability checker, Jepsen style.
testability by construction, Turn the lesson into a platform convention: injectable clock, network, ID, and random sources become the default for every service from day one, not a retrofit bolted on after the first outage.
flaky by nature ci policy, Finish at the top: set stability gates, seed replay requirements, and quarantine rules for a class of test that is probabilistic by design, distinguishing that from ordinary flaky by bug tests that just need fixing.


Part 4. High Level Lesson.

Testing Async & Distributed Systems, The Complete Ladder.

Async and distributed code breaks the one assumption that makes ordinary unit testing trustworthy: that a green test proves the code correct. The moment two things can happen independently, two goroutines, two services, a message that might arrive early or late, a client that might reconnect mid write, a passing test only proves one schedule worked, not that every schedule works. This lesson teaches you, level by level, how to close that gap: from simply recognizing it exists, through controlling time, forcing races, faking brokers and networks, testing realtime systems, all the way up to deterministic simulation, formal consistency verification, and making all of it an organizational default instead of a retrofit. By the end you'll be able to look at any flaky async test and know exactly which nondeterminism source is at fault, which technique closes it, and how to build the artifact that proves the fix actually worked.

How to use this lesson: Read the levels in order, each one builds vocabulary and habits the next one assumes. After each level, try to state the "Prove it" artifact for a real test in your own codebase before moving on. Use me for spoken Q&A: ask "why does X matter," "give me another example," or "quiz me" at any point.

The 10 Level Map.

Level 1, Sampling vs. Proof.

Capability: Identify every nondeterminism source in an async/distributed code path and know which are already solved at the unit level vs. which require system level technique.

Concepts in this level's cluster: sampling vs proof; interleaving space; heisenbug; nondeterminism taxonomy; check then act / TOCTOU.

Teaching.

A deterministic unit test's "green" really does mean "proven for this input", one path, fixed inputs, same order every time. The moment concurrency enters (two goroutines touching shared state, a message that could arrive before or after another, a client racing a server side retry), the test stops exercising "the program" and starts exercising "the program, under the one schedule the runtime happened to pick, this one time." That's the interleaving space: the full set of legal orderings in which independent actors' operations on shared state can merge, given each actor's own internal order is preserved. Two actors with 3 touchpoints each already gives 20 possible shuffles; three actors gives 1,680, and that's before branches, retries, or a fourth actor (the network) are added. A single test run samples exactly one point in that space, and worse, your local machine's scheduler bias (core count, load, warm caches) determines which points are even reachable, running the same test on a quiet laptop versus a loaded CI runner isn't repeating a sample, it's drawing from a differently shaped distribution.

This is a different problem from ordinary flakiness. Ordinary "flaky test" means nondeterminism that's incidental and should be removed, a stale fixture, a shared test database. The sampling problem is the opposite: the nondeterminism is the property under test (a lock race, an ordering guarantee, a convergence bound), and you can't fix it away without deleting the thing you're verifying. The discipline this whole guide teaches is how to keep the nondeterminism while still extracting a meaningful verification signal, which needs different tools than "make the flaky thing stop."

A heisenbug is the sharpest illustration: a bug that changes behavior, often vanishes, when you try to observe it, because the observation (a log line, a breakpoint, a debugger) perturbs timing enough to shift which interleaving gets sampled. fmt.Println acquires a mutex and flushes to an OS pipe, slow relative to a memory access by orders of magnitude, so adding one log line to a racy goroutine can make the "bug" disappear not because it's fixed, but because you changed the odds of hitting the bad schedule from rare to vanishingly rare. Race detectors (Go's, ThreadSanitizer) are less timing distorting than print debugging but are not neutral either, and critically they only see interleavings that actually executed.

Not all nondeterminism is the same shape, and misclassifying it wastes real time, teams spend a week adding retries to "fix" a scheduling race (retries just re sample; they don't close the window) or spend a week hunting a race that was actually clock skew. The nondeterminism taxonomy: thread/goroutine scheduling (fixed by race provocation, Level 3), network timing (fixed by fault injecting brokers/proxies, Levels 4 & 6), clock skew (fixed by virtual clocks, Level 2), I/O completion order (fixed by convergence testing, Level 5), randomness/IDs (fixed by seeded determinism, Level 8), process lifecycle (fixed by realtime lifecycle testing, Level 7). The first question when a test misbehaves intermittently should be "which row is this," not "let me add a retry."

The canonical shape of the bug this exposes is check then act / TOCTOU (time of check to time of use): read state to decide what to do, then act on that decision, with a window between the two where another actor can invalidate the read. A dedup guarded webhook handler that reads "have I seen this event" and then writes "mark it seen" as two separate steps can double charge a customer if two deliveries race through that window, and a test with two goroutines racing that handler can be green for months without ever actually landing in the dangerous interleaving, because one goroutine reliably wins the scheduler on that hardware.

The workflow to build an interleaving inventory: name the concurrent actors and the shared state they touch; write each actor's step sequence; enumerate interleavings and collapse them into observable outcome classes (not raw shuffle counts); trace which class your existing test actually samples (instrument it, don't guess); mark unverified but plausible classes as the real risk; write the inventory down as a living artifact next to the test. Re running the same test many times on an idle machine mostly re samples the same narrow slice, it only helps if something between runs actually varies the schedule (load, jitter, forced sync points).

Prove it: Write a documented interleaving inventory for one real concurrent test in your codebase, every plausible ordering, which ones the existing test actually samples (measured, not assumed), and which remain unverified.

Level 2, Controllable Time.

Capability: Replace real sleeps and fixed waits with virtual clocks or bounded observable condition polling, never a longer sleep.

Concepts: controllable time; virtual clock / fake timer; time travel testing; controllable scheduler; clock seam.

Teaching.

Two different things get called "mocking time," and conflating them wastes hours. Freezing time pins to a fixed value, a snapshot, useful for "this record's timestamp is X" assertions, but it does nothing about the passage of time. If code calls, freezing the clock doesn't make 30 seconds elapse; the timer still needs real time or never fires. Time travel is different: a virtual clock you can drive forward. Tell it "advance 30 seconds" and every pending timer, timeout, or TTL check that was waiting on that boundary fires deterministically in milliseconds of real time, a five retry exponential backoff sequence that would take 90 real seconds now takes under one.

Under the hood a virtual clock is a small scheduler: a mutable "now" plus a priority queue (min heap) of pending callbacks keyed by due time. bumps "now," pops every callback due, and invokes them in due time order, deterministically, never left to real OS scheduling. This is what controllable scheduler means: you control not just what time it is, but when and in what order queued work executes. Two wiring patterns exist: monkey patched global fake timers (Sinon, Jest/Vitest, Python's freezegun/time machine) that intercept global APIs with no code changes but go blind the moment some dependency spins a native thread outside those globals; and an explicit injected clock seam, a Clock interface with now/ that production code depends on instead of the global, costing more upfront plumbing but working uniformly and seeding Level 10's org wide convention.

A subtlety that causes real bugs: advancing the clock and draining the microtask queue are not automatically the same operation. If firing timer A schedules timer B via a, a naive synchronous tick fires A but misses B in the same pass. Modern async aware advance APIs (advanceTimersByTimeAsync, tickAsync, Tokio's ) flush microtasks between each timer pop so chained retries cascade correctly, using the sync variant on async code is a top cause of tests that just hang.

The workflow: inventory every wall clock touchpoint (Date.now, setTimeout, TTL comparisons); introduce or confirm one clock seam per codebase (don't half commit to two approaches); structure each test as a sequence of advance calls with assertions in between, not one big jump to the end, this is what makes it "time travel" rather than "time skip"; enumerate every branch explicitly (success on attempt N, exhausting max attempts, backoff hitting its cap, TTL exactly at expiry vs. one tick before); assert on timing, not just outcome, that a retry fired at exactly the expected delay and that nothing fired one millisecond early; and prove no real waiting happened by keeping the suite under a second.

Pitfalls compound quickly: a single leftover direct call silently opts that code out of the fake clock entirely (grep for it in CI); split brain clocks happen when part of a system uses the injected fake and another still reads the real OS clock; jittered backoff  defeats exact value assertions unless you also inject a seeded random source, same principle applied to entropy instead of time; and "happy path only" branch coverage, showing three retries succeed proves nothing about whether a fourth would have wrongly fired, so always assert the negative ( after the sequence ends).

Prove it: A complete retry/backoff (or TTL cache) test suite built entirely on an advanceable fake clock, asserting exact timing at each boundary, including the negative assertion that nothing pending remains after the sequence ends, running in well under a second with zero real sleeps.

Level 3, Provoking Races on Purpose.

Capability: Design a test that deliberately provokes a specific suspected race and confirms both the provocation and the fix with a race detector.

Concepts: race provocation; deterministic interleaving injection; race detector tooling; data race vs. race condition; happens before; stress/soak testing; probe effect.

Teaching.

L01 established that a green test is one sample. This level is what you do once you stop passively sampling and start provoking on purpose: instead of running a test ten thousand times hoping the scheduler stumbles into the bad interleaving, you build a harness that reaches into the scheduling decision and forces it, every time.

The single biggest mistake here is conflating two failure classes. A data race is the narrow, tool detectable case: two or more threads access the same memory location concurrently, at least one is a write, and there's no happens before edge (a synchronization established order) between the accesses. Race detectors instrument every memory access with shadow memory vector clocks and flag unordered concurrent pairs, but they only see the interleaving that actually executed, so a racy access that never lands back to back in a given run produces a clean report even though the race is real. A race condition (the broader term) is any bug where outcome depends on order of operations, independent of synchronization, a check then act sequence can be built entirely from correctly locked, individually synchronized operations and still be wrong if the lock is released between the check and the act. A race detector finds nothing here, because every access it inspected was properly guarded. Teams run, get a clean bill, and ship a TOCTOU bug straight to production, this is the trap.

Deterministic interleaving injection is the fix: synchronization primitives (channels, barriers, latches, semaphores) inserted at the exact points where you hypothesize the bad ordering occurs, so goroutine A is mechanically paused at instruction boundary X until goroutine B is forced through boundary Y. You're not asking the scheduler to cooperate, you're removing it from the decision and driving the interleaving by hand. The canonical worked example: a bank Withdraw that checks balance and decrements it in two separate lock acquisitions. Every individual access is guarded, finds nothing, but the lock releases between check and act, so two concurrent withdrawals can both observe sufficient funds before either subtracts, producing an overdraft. Adding a test only hook (afterCheck/proceed channels) lets a test pause goroutine A right after its check, let goroutine B complete a full withdrawal, then release A, reproducing the overdraft deterministically, every single run, not once in a thousand.

The fix is holding the lock across the entire check and act sequence, closing the window rather than narrowing it. Confirming the fix isn't "the old test happens to pass", it's proving goroutine B is mechanically blocked on the mutex while A holds it (assert B doesn't complete within a timeout while A is paused mid critical section). Then run under the race detector anyway, to catch any other unsynchronized access your hypothesis didn't mention, and add a stress/soak test, hammering the same path N=1000+ times with real, unforced concurrency and the detector enabled, as the net for interleavings you didn't specifically hypothesize. The forced test proves one known bad schedule is fixed; the stress test is your fuzzing net for the schedules you never thought of. Keep both, they catch different things.

Watch for the probe effect: instrumentation itself perturbs timing, so a hook added to test one seam can change the odds of hitting an unrelated race elsewhere. Keep hooks minimal and scoped. And watch for under provisioned stress runs, too few goroutines or on a small CI box may never force preemption at the contended instruction, giving a false clean result.

Prove it: A forced interleaving test that fails deterministically before a fix and passes deterministically after (using barriers/hooks, not sleep based nudging), paired with a race detector run and an N=1000+ stress/soak run under real concurrency.

Level 4, Message Ordering and Delivery Semantics.

Capability: Build or wield a fault injecting harness to test reordering, duplication, and drops on command.

Concepts: delivery semantics under test; fault injecting fake broker; idempotent consumer test; out of order delivery test; ordering guard; DLQ redrive; partition ordering.

Teaching.

No real message broker hands your consumer a single, perfectly ordered, exactly once stream. Kafka guarantees order only within a partition, a rebalance can hand a partition to a different worker mid stream, so a lower offset message can genuinely be processed after a higher offset one. SQS standard queues promise no ordering at all. Duplication is the default cost of not losing messages: an at least once broker redelivers if it doesn't get an ack in time, including the entirely normal case where your consumer processed fine but crashed a millisecond before committing the offset, the ack protocol can't distinguish "processed but not acked" from "not processed." Drops are real too (low durability producer settings, DLQ discard policies), and the fix for drops is never "prevent them," it's "make redelivery idempotent", which pushes the drop problem into the duplication problem you already have to solve. The upshot: there's no such thing as "exactly once" as a feature you turn on and trust end to end for an arbitrary side effect. What you build is effectively once processing, at least once delivery plus a consumer engineered and tested to be duplicate and reorder safe.

The consumer needs two independent defenses, neither sufficient alone: a dedup store keyed by message id (catches the exact same delivery redelivered) and an ordering guard keyed by a per entity monotonic sequence, partition offset or producer assigned version, never wall clock time (catches a different, stale message for a key that already moved forward). Dedup alone doesn't stop a different message applying out of order; the ordering guard alone doesn't stop the same message reapplying if it still passes the "newer than what I have" check.

A fault injecting fake broker simulates a broker's failure surface, not its API surface, independently dialing reordering, duplication, and drop rates, seeded so every failing run replays. Establish a canonical, fault free run first as your oracle; every faulted run's assertion is "state equals canonical," the same fixed point instinct as Level 5's convergence testing. Run each fault dimension in isolation first (pure reorder, pure duplicate, pure drop then retry) so a failure tells you which defense broke, then run them combined, production faults compound, and a rebalance produces duplication and reordering in the same few seconds. DLQ redrive, modeling drop then retry as two explicit phases, first delivery then a redrive sweep of whatever never showed up, is the phase that actually exercises the ordering guard, because the redriven message is now stale relative to whatever already landed. Iterate over 20 50 seeds per fault profile, not one, and on failure print the seed and the exact delivered sequence so a red CI run is a reproducible bug report, not a shrug.

Pitfalls that quietly invalidate this whole exercise: testing the fault injector instead of the consumer (the assertion must always land on consumer end state); confusing broker level message id dedup with business level idempotency (a client that times out, retries, and the original request actually succeeded produces two different message ids meaning the same charge, that needs a business idempotency key, a superset of what message id dedup covers); using wall clock time as the ordering guard (producer clock skew and delayed retries silently reintroduce the exact bug); and splitting "mark as seen" and "apply the state change" into two non atomic steps, if a consumer commits "I've seen X" then crashes before applying X's effect, the redelivered X is silently swallowed by your own dedup store, a self inflicted drop. The seen write and the state write must be the same transaction.

Prove it: A self contained fault injecting fake broker plus an idempotent, order tolerant consumer, with a test suite proving convergence to canonical end state under reordering, duplication, and drop then retry, separately and combined, across at least 20 seeds each.

Level 5, Testing Eventual Consistency.

Capability: Write a convergence/'eventually' test without relying on fixed sleeps, and state the empirically observed convergence window.

Concepts: convergence testing; bounded poll until converged; conflict resolution rule; genuine concurrency; session guarantees; CRDT algebraic properties; empirically observed convergence window.

Teaching.

lies twice. First, is a claim about whatever load the CI runner had the day you tuned the number, not about the system, production replication might take 50ms or 5 seconds, and the test has no opinion on which is correct, only which number happened to pass once. Second, and worse, this test cannot fail in the way that matters: if replication silently breaks and never converges, the test says "flaky, retry it," someone bumps the sleep to 5000ms, and the bug ships.

An eventually consistent store actually makes three separable promises, and teams routinely test only the first: convergence (if writes stop, all replicas eventually agree, says nothing about how long, which is exactly why a fixed sleep is wrong: you're hard coding a number the spec explicitly refuses to give you); conflict resolution (when two writers touch the same key with no causal relationship, a deterministic rule picks the outcome, last write wins by timestamp, vector clock causal merge, CRDT semilattice merge, documented somewhere, and the test's job is to prove the implementation matches the documented rule, not to guess what "seems reasonable"); and session guarantees (a single client's own view stays sane even mid convergence, read your writes, monotonic reads, monotonic writes, layered on top by sticky routing or causal tokens, and prone to silent regression when someone "simplifies" the routing logic).

The fix for sleep and hope is bounded poll until converged: write, then poll on a short interval until either the value matches or a timeout elapses, failing explicitly and only on timeout, and recording how long convergence actually took so the assertion becomes "converged within N seconds, here's the observed number" rather than "converged in exactly the time I guessed." Log or emit that number every run; if it creeps from 40ms to 4 seconds over a month of commits, you want a paper trail before it becomes an incident.

Conflict tests need genuine concurrency, not sequential calls with close timestamps, is ordered by definition and tests trivial overwrite, not conflict, no matter how close the clocks look. You need a sync barrier forcing both writes in flight before either commits, or hand constructed conflicting versions fed straight to the merge function. Test the resolution rule against its edge cases: last write wins needs an exact tie test (what breaks the tie, is it documented?); vector clocks need both a genuinely concurrent pair and a genuinely causal pair, proving the system tells "no relationship" apart from "B saw A"; CRDT merges need their algebraic properties checked directly, (commutativity) and (idempotency), because a subtle bug (a G Set implemented as an array instead of a set) can violate idempotency while every "normal" scenario test still passes.

Session guarantees must be tested against deliberately forced staleness, force one replica to lag (pause its replication feed), write through the client, read immediately from the session (which the underlying routing would otherwise send to the lagging replica), and assert the client still sees its own write. Testing against a replica that happened to already catch up proves nothing.

Prove it: A convergence test using bounded polling that logs the empirically observed convergence window, plus a companion conflict resolution test that forces two genuinely concurrent writes (via barrier, not sequential awaits) and asserts the resolved value matches the documented rule deterministically on every run, including an exact tie case.

Level 6, Simulating the Network in CI.

Capability: Build or wield a fault injecting proxy to test partitions and latency safely and repeatably in CI.

Concepts: network fault injection in ci; fault injecting proxy; split brain integration test; black hole/partition; chaos vs CI fault injection; circuit breaker states.

Teaching.

A mocked HTTP client can trivially fake "throw an exception" or "return garbage," but it structurally cannot fake the two failure shapes that actually break resilience code in production: a connection that's accepted but never answers (a black hole/partition, the TCP handshake succeeds, so only a read/deadline timeout saves you, not a connect timeout, this is the closest analog to a real network partition: an LB with a dead target still in rotation, a follower that can reach clients but not its leader), and corrupted/partial HTTP responses. Mocks resolve synchronously in test time; they don't model when a byte arrives relative to your deadline, and they don't hold a real socket open while your code's real timer races it.

The bridge is a fault injecting proxy (Toxiproxy is the default recommendation, HTTP controlled, scriptable, language agnostic) sitting in front of a real, disposable dependency (docker compose or testcontainers), so protocol behavior stays authentic and only the transport path gets corrupted on command. Name the resilience contract before touching the proxy, timeout after 2s, retry up to 3x with jittered backoff, open the circuit after 5 consecutive failures, half open after a 10s cooldown, if it's not written down, this test is what forces you to write it down. Then script a fault timeline against the proxy's own control API (add a latency toxic, drive calls, remove it, add a black hole toxic, drive calls, heal it) and assert on your own client's observable, caller facing behavior and telemetry, did the timeout fire near the configured deadline, did the breaker transition to OPEN and then fail fast in microseconds without touching the network, did it recover once healed, never on the proxy's internal state.

A split brain integration test is the sharper version applied to topology: sever one specific link (service to primary) while everything else, the replica link, the client facing link, stays healthy. This is the case "just stop the container" never exercises, and the one that actually produces double writes and dueling leaders in production. The assertion that matters isn't "did a request succeed," it's "did the system ever produce a response implying a guarantee it couldn't back up", it must never silently accept a write as if it reached the primary, and it must never let two nodes both believe they hold the primary role.

Circuit breaker states, closed (calls flow normally), open (calls fail fast without touching the network after a threshold), half open (a single probe call tests recovery after cooldown), are exactly what this test tunes: run the same test at threshold 3, 5, and 10 failures against both a total black hole and intermittent 30% packet loss, because a pure consecutive failure breaker never opens against sustained intermittent loss (an intervening success keeps resetting the streak), even though sustained loss is often operationally worse than a clean outage.

The crucial distinction, worth internalizing precisely: CI layer fault injection vs. production chaos engineering are not the same activity, even though both inject real faults. CI layer injection is hermetic, one dependency, one proxy, no real traffic, no blast radius, runs on every PR against a pre declared contract, and its job is to catch a regression before merge. Chaos engineering (Chaos Monkey, game days) is exploratory, real infrastructure, real traffic, unfamiliar interactions, requires blast radius limits and an abort mechanism, and its job is to surface failure modes nobody hypothesized. A green CI fault injection suite does not mean the system survives a real AZ outage; a successful chaos game day doesn't mean the next PR won't quietly remove the timeout that made it pass. They're complementary, not substitutes.

Prove it: An integration test suite using a fault injecting proxy in front of a real, disposable dependency that scripts a healthy becomes degraded becomes partitioned becomes healed timeline and asserts the client's timeout, retry count, and circuit breaker transitions match a pre declared contract, plus a split brain variant severing exactly one link.

Level 7, Realtime and Streaming Connection Lifecycle.

Capability: Test realtime/streaming reconnection, backpressure, and cross client ordering, not just the happy path.

Concepts: realtime connection lifecycle testing; reconnection/resume testing; backpressure testing; multi client ordering test.

Teaching.

Everything from Levels 1 6 lands at once here, on a long lived connection, with a human watching the screen. An HTTP request response test lives for milliseconds and has no memory; a WebSocket or SSE connection lives for hours, accumulates server side state (a subscription, a cursor, a last seen sequence number), and can die and come back at any point. Three failure axes a request/response test never has to think about:

Lifecycle, connect, subscribe, disconnect, reconnect, resume. The resume point is a shared contract and it's easy to get off by one: the client says "I last saw sequence 41142", does the server resend from 41142 (duplicate), from 41143 (correct), or treat it as "resume after the next checkpoint" (gap)? This is exactly an array index bug, except it only shows up when a connection actually drops mid stream, which manual clicking around testing rarely reproduces on purpose. Test it precisely: drop between two publishes (clean boundary), drop during delivery of a batch (was it partially applied?), and reconnect with a null cursor (does "resume from nothing" correctly mean "from the beginning," or crash?). Don't just assert "client eventually catches up", assert the exact sequence received has no gap and no duplicate.

Backpressure, when a producer outpaces one slow consumer's outbound buffer, the system must choose a policy: block the producer (catastrophic for fan out if the hub isn't careful, one slow client stalls everyone), drop the oldest buffered messages (silent history loss, fine for a price ticker, disastrous for a chat log), drop new messages (client falls further behind but catches up, fine if messages are idempotent), or disconnect the slow client (forces a resume cycle, turning backpressure back into the reconnection problem). If nobody chose deliberately, the actual behavior is whatever the library defaults to, undocumented and untested. The test must assert the client observable contract of whichever policy is chosen (a detectable sequence gap, a disconnect event, a bounded buffer), not just "it didn't crash", silent data loss the client has no way to distinguish from "nothing happened" is the failure mode worth naming explicitly, and it requires a monotonic sequence number on every message to even be detectable.

Fan out ordering is per key, not global, and conflating the two produces false failures or false confidence. "All clients agree on everything" is too strong, global order across unrelated keys (chat room A vs. room B) usually isn't guaranteed and doesn't need to be. What must hold is per key ordering: every client subscribed to room A sees room A's messages in identical relative order to every other room A client. A multi client ordering test stands up N clients on the same key plus a decoy client on an unrelated key with interleaved publishes, the decoy isn't decoration, it catches a hub that accidentally serializes all publishes through one global lock and therefore only looks ordered because nothing else was happening concurrently.

The harness itself matters: build an in process harness instantiating the real server's hub/broker object directly, with simulated clients as objects implementing the same interface a real socket would, fast, deterministic, and it exercises the actual connection handling and buffer code, not a reimplementation of it. Give each simulated client a controllable identity: a cursor, a pause/resume toggle (simulating a slow consumer's read loop without needing a real slow network, controllable time thinking applied to throughput), and a kill switch. Reserve a thin layer of real socket tests for protocol/framing smoke coverage (Level 6's fault injecting proxy applies here too, kill the TCP connection, not just call ). Finally, borrow Level 3's stress discipline: a seeded randomized soak run interleaving connect/disconnect/pause/resume/publish across many clients for thousands of steps, asserting invariants (no loss, no duplication, per key order, bounded memory) hold every time, individually green lifecycle, backpressure, and fan out tests can still miss the bug that only appears when all three collide.

Prove it: A test suite with a fake in process transport covering (1) reconnect with resume showing no gap/no duplicate across a mid stream drop, (2) a forced slow consumer proving the configured backpressure policy actually fires and is client detectable, and (3) N clients plus a decoy key proving per key fan out order holds under staggered pacing.

Level 8, Deterministic Simulation Testing.

Capability: Explain deterministic simulation testing and judge when it's worth building versus when chaos/integration testing suffices.

Concepts: deterministic simulation testing (DST); simulated I/O substrate; seeded fault injection; replay from seed; discrete event simulation; BUGGIFY style hooks.

Teaching.

Every prior level attacked one axis of nondeterminism with a purpose built fake, L02 fakes the clock, L04 fakes the broker, L06 fakes the network. Real production bugs, though, often live in the intersection of axes: a message that arrives late because of network delay, exactly overlapping a disk write that tears because of a simulated crash. No single purpose fake can produce that intersection. Deterministic simulation testing (DST), the technique FoundationDB and TigerBeetle each independently converged on, builds one simulated universe instead: clock, network, and disk all driven by a single seeded PRNG, running the actual production code with only the I/O boundary swapped out. Run seed 4821 twice, get the byte identical execution both times.

The core trick is discrete event simulation (DES): stop using real threads and a real clock, and run every simulated node as a cooperatively scheduled task inside one single threaded event loop, a priority queue of pairs, where "now" is whatever the earliest queued event says it is. Every "concurrency" decision, which task runs next, when a message arrives, whether it drops, when a disk write tears, when a node crashes, is a pure function of PRNG draws seeded once. This is the simulated I/O substrate: injectable Clock/Network/Disk interfaces, each with a implementation wrapping the OS and a implementation the harness controls, so the same business logic compiles against either.

Seeded fault injection means the PRNG isn't only choosing scheduling order, the same draws decide the fault schedule itself: which node crashes and when, which link partitions, which disk write tears. FoundationDB's BUGGIFY style hooks are code level injection points sprinkled through the real codebase saying "when running under simulation, let the PRNG decide whether to take the unlikely branch here", this is what makes DST fuzzing rather than a fixed, hand scripted scenario. Replay from seed is the payoff: because nothing in the simulated path reads real time or real randomness, is pure, a bug found isn't a flaky report to shrug off, it's a rerun command, reproducible forever on any machine without a debugger attached. And because simulated time is free, a nightly job can execute tens of thousands of simulated cluster years in minutes, searching the interleaving space Level 1 says a single green test can't cover, DST doesn't eliminate sampling, it makes sampling cheap enough to be exhaustive in practice, and hands you the exact seed the moment it finds a violation.

Invariant checkers run as always on assertions after every simulated event, not just at teardown ("no two nodes ever accept different values for the same log index," "no client acknowledged write is ever unrecoverable after a single node crash"), these safety properties are the whole reason the exercise exists. A worked example: a two node replicated log finds, on seed 31847 out of 50,000, that an acknowledged write is lost because a network reorder pushes a replicate message past its "still catching up" window at the exact tick the primary's own disk write turns out to be torn, neither fault alone breaks the invariant, but their intersection at that specific tick does. Manual QA and a staging chaos engineering session both missed it across three sessions; DST found it in under four minutes because it can afford to search combinations no human would script by hand. The fix (make replication synchronous before acking) gets verified by replaying the same seed, then the seed is pinned permanently as a regression case, an unpinned fix is one refactor away from silently reintroducing the exact bug.

The honest cost/benefit: DST is the most expensive technique in this guide, it requires the production code itself to be written so every real world touchpoint is swappable, not a test file bolted on in an afternoon. Reserve it for the one or two components where correctness under faults is the product (a replicated log, a consensus core, a storage engine), not as a default. And it complements, never replaces, chaos engineering (L06) and history based verification (L09): the simulated substrate is a model of reality, and any fault mode it doesn't include (silent bit rot, a specific filesystem's fsync quirk) will never be found no matter how many seeds you run.

Prove it: A short design document for a full DST harness (substrate, scheduler, fault injector, invariants), a minimal working prototype of the substrate + scheduler for one component, and one documented seed that reproduces a real found bug.

Level 9, Verifying the Guarantee: Linearizability Checking.

Capability: Design a Jepsen style verification plan (fault schedule, history recorder, consistency checker) for a real, named guarantee.

Concepts: correctness verification; operation history recorder; linearizability checker; Jepsen style verification; indeterminate operation; register model; property based distributed invariants.

Teaching.

Every prior level ends the same way: inject a fault, watch the system, confirm nothing looked obviously wrong. That's a real signal but not what "linearizable reads on this key" actually promises, a precise, falsifiable claim that every operation appears to take effect atomically at some instant between invocation and completion, and those instants can be arranged into a single global order consistent with real time. You can't verify a claim shaped like that by eyeballing requests; you verify it by recording everything every client did, with real timestamps, and asking an algorithm whether any valid global order could explain what was observed.

Linearizability sits at the top of a strict hierarchy: serializability says transactions behave as if run one at a time in some order (no real time constraint); sequential consistency adds "every process sees the same order" but still doesn't respect real time; linearizability requires the global order of instants to respect real time whenever two operations don't overlap, if your write to x fully completes before my read even begins, I must see your write or something later, no exceptions. (Level 5's session guarantees are the weaker, per client version of this same idea; linearizability is the system wide version.)

An operation history recorder logs, for every client request: process id, operation type, real invocation and completion times (its own trustworthy local clock, never the server's), and what it returned, including the crucial case where it never definitively returned. Concurrent operations are the ones whose intervals overlap in real time; if A's completion precedes B's invocation, real time order fixes A before B and the checker doesn't need to search anything there, but overlapping intervals mean either order is legal and the checker must consider both, which is why linearizability checking is provably NP complete, not just fiddly. An indeterminate operation ( in Jepsen's terms), a timeout or dropped connection mid request, must be modeled with an open ended completion interval so the checker considers both "it applied" and "it didn't," rather than silently dropped (which hides real violations) or assumed failed (which manufactures fake ones).

A linearizability checker (classically Wing & Gong's algorithm; in practice Knossos or the faster Porcupine) is handed a small, precise register model, read returns the last written value, write always succeeds, only succeeds if current equals old, and searches for some interleaving of the recorded operations that both respects real time constraints and is a legal execution of the model. Find one and the history is linearizable, full stop; fail after exhaustive search and the checker returns a minimal counterexample, the smallest sub sequence it couldn't reconcile with any legal order, which is your bug report. A single register model is the wrong tool for multi key transactional claims (serializability, snapshot isolation), that needs something like Elle, which builds a dependency graph and hunts for cycles corresponding to named isolation anomalies. Using the wrong model doesn't just under test, it can certify a history clean while missing exactly the violation class you claimed to prevent. Property based distributed invariants generalize further, for claims that don't map to a named consistency model at all ("total balance across accounts is conserved"), a predicate checked over the history, exercised with large randomized concurrent operation sequences and shrunk to the minimal failing case.

Jepsen style verification ties it together: a workload generator producing genuine concurrency on a small set of hot keys (a workload spread across a million distinct keys never produces overlapping intervals worth checking) runs concurrently with a scheduled fault sequence (the "nemesis": partitions, process pauses, hard kills, clock skew, asymmetric one way drops), while the recorder captures everything, and the checker runs offline afterward as an expensive batch job unconstrained by the run's real time deadlines. A worked example that a chaos style "no errors" test would sail straight past: during a partition, a write to a config key completes on the majority side new leader, and five full seconds later, well outside any overlap window, a client still routed to the stale minority side old leader reads the old value, because that node never confirmed its lease before serving. Both operations returned 200 OK; the bug is entirely in the value, checkable only against real time interval ordering. Porcupine's search finds no legal placement and flags exactly this pair as the minimal counterexample, pinpointing a stale leader read.

Prove it: A full Jepsen style verification plan, a fault schedule ("nemesis") timeline, an operation history recorder capturing real invocation/completion times including indeterminate results, a checker and model matched to one named, real guarantee, plus one concrete violation case the plan is designed to catch.

Level 10, Testability by Construction (and Flaky by Nature CI Policy).

Capability: Make injectable time/network/ID/random sources the default for every service from day one, and set org wide conventions distinguishing flaky by nature tests from flaky by bug tests.

Concepts: testability by construction; retrofit cost curve; flaky by nature ci policy; stability gate; quarantine SLA; org wide fault injection program; heisenbug triage playbook; blast radius.

Teaching.

Every technique in Levels 1 9 quietly assumed the code in front of you can be tested that way, that time, network, identity, and randomness are already seams, not ambient global calls scattered through the codebase. They almost never are by default. The failure mode this level exists to prevent: an engineer excited about Level 2 goes to add a virtual clock test and discovers the retry loop calls directly in forty three places across six files, none behind an interface. That's a multi day refactor with regression risk, not an afternoon, and the retrofit cost curve means the cost of adding a seam grows with how much other code already depends on its absence: call sites accumulate, timestamps get persisted into storage formats, downstream services assume particular ID shapes. Day zero, a seam is a five line interface; two years later it's a migration with a deprecation cycle. Nobody schedules "make service X testable" as its own project, it happens reactively, after an incident, which is exactly the compounding cost testability by construction exists to avoid by paying a small cost upfront as a platform default.

Four seams belong in the platform, not the feature: an injectable Clock (enables L02 and timestamp based L05 conflict tests), an injectable network client (enables L04's fake brokers, L06's fault injecting proxies, L07's realtime harnesses), an injectable ID/UUID generator (enables deterministic test fixtures and L08's seeded reproducibility, a DST run needs IDs to be a function of the seed, not wall clock entropy), and an injectable random source (enables L03's reproducible stress tests and L08/L09's seeded fault schedules). None of these are exotic, each is "take an interface in your constructor instead of calling the ambient global directly." The entire retrofit problem exists because that one habit was left to individual discipline instead of made the default. Building the library isn't enough, without lint/CI enforcement banning the raw global calls outside the platform package (with a shrinking exceptions list as a migration tracker), adoption plateaus at whichever teams already agreed with you.

The flaky by nature ci policy is the mechanical classification CI needs to make correctly, because Level 1's whole premise is that some tests are supposed to be probabilistic, a soak test hitting a race window 1 in 200 runs, a convergence test with a generous bounded poll timeout, a DST run exploring a huge seed space. Treat every intermittent failure identically ("flaky, retry it") and you get both failure modes at once: real bugs hide behind a blanket shrug, and the deliberately probabilistic tests get disabled under deadline pressure because nobody distinguished them from noise. The decision table that separates them mechanically: does the failure rate stay stable and match a known, documented probability, or does it correlate with recent changes and trend upward? Does it reproduce with its own recorded seed (flaky by nature should, reliably; if a flaky by nature test doesn't reproduce with its own seed, that itself is a bug, nondeterminism leaking outside the injected seams)? Can the owner explain why it's probabilistic in one sentence citing the mechanism, or is the answer "it's always been like that"? This becomes a real stability gate: a deterministic lane with zero tolerance for intermittent failure, and a flaky by nature lane requiring seed capture on every run and a documented statistical pass threshold, with replay by seed as the mandatory first triage response, never "just rerun and see."

A quarantine SLA (e.g., 14 days) is what keeps a confirmed flaky by bug test from becoming a permanent, unmonitored graveyard, unresolved past the SLA, the test is deleted, not left quarantined indefinitely. And teams will mislabel flaky by bug as flaky by nature to dodge the fix unless the "it's probabilistic because." explanation has to be written down and citable, not just asserted.

Fault injection has to be an org wide fault injection program with a named owner and published cadence, not a one time chaos day, Level 6's CI layer injection running on every PR, Level 8's DST runs weekly, staging chaos days monthly, production game days quarterly, each with an explicit blast radius (scope, abort criteria, a named kill switch owner) signed off before the run, because a production game day run without one is how the exercise becomes the outage it was meant to prevent.

Finally, the heisenbug triage playbook exists because the instinct under on call pressure is precisely backwards: add a log line, re run, see it pass, close the ticket, the exact move most likely to hide a real bug (Level 1's observer effect mechanism) rather than confirm its absence. A one page playbook overrides that instinct: check the flaky by nature lane and replay by seed first; if it's supposed to be deterministic, classify which of the six nondeterminism taxonomy sources it is; reproduce with a race detector or stress harness, never print debugging; write the interleaving inventory row before fixing; confirm the fix under the same provocation mechanism that reproduced the bug; and if the root cause was a missing seam, file it against the migration tracker so the next engineer doesn't redo the whole investigation on the same service.

Prove it: An org level charter document with four concrete parts, the platform seam library plus its lint enforcement rule, a stability gate and quarantine policy with an SLA, a fault injection program cadence table with named owners and blast radius per row, and a one page heisenbug triage playbook tested by having someone who didn't write it use it on a real historical ticket.

Glossary.

Heisenbug, A bug that changes behavior or disappears when observed, because the observation (logging, breakpoints) perturbs the exact timing/interleaving that triggers it.

Interleaving space, The full set of possible orderings in which concurrent operations could execute or arrive relative to each other; a single test run samples one point.

Sampling vs. proof, A green async/distributed test demonstrates one interleaving worked once, not that every interleaving is correct.

Virtual clock / fake timer, A controllable substitute for the system clock that a test can advance programmatically instead of waiting on real wall clock time.

Time travel testing, Jumping a virtual clock forward past timeouts/backoff/expiry boundaries to exercise time dependent branches without real sleeps.

Race detector, Tooling (Go, ThreadSanitizer) that instruments concurrent code to detect unsynchronized concurrent memory access.

Deterministic interleaving injection, Deliberately forcing a specific suspected bad ordering via inserted synchronization points, so a rare race can be reproduced on demand.

Stress / soak testing, Running a concurrent operation many times in a loop (stress) or over duration (soak) to surface intermittent races or leaks.

Idempotent consumer test, Proving a message consumer reaches the same end state no matter how many times a message is redelivered.

Fault injecting fake broker, An in memory broker whose reordering/duplication/dropping behavior a test can control explicitly.

Out of order delivery test, Delivering messages in a shuffled order and verifying the consumer tolerates or correctly rejects the reordering.

Convergence test, Writing to one replica and asserting, within a bounded time budget, that other replicas eventually observe the same value.

Eventually assertion (poll with timeout), Repeatedly polling a condition until true or timeout, failing fast on timeout rather than sleeping a fixed duration.

Session guarantee testing (read your writes), Testing that a client observes its own prior writes even under only eventual consistency between replicas generally.

Conflict resolution testing (LWW / CRDT merge), Testing that concurrent conflicting writes resolve per the documented rule, not arbitrarily.

Fault injecting proxy, A network proxy between a test and a real dependency that injects latency, drops, or partitions on command.

Split brain integration test, Simulating a partition splitting a cluster into two groups that each still process requests, verifying correct detection/resolution.

Backpressure testing, Testing that a system signals, throttles, or sheds load correctly when a downstream consumer is too slow.

Reconnection / resume testing, Testing that a disconnected then reconnected streaming client resumes from the correct point, no gap, no duplicate.

Multi client ordering test, Verifying per key/per stream ordering guarantees hold across several simultaneously connected clients.

Deterministic simulation testing (DST), Running the entire system against a simulated network/disk/clock driven by a single seeded PRNG, so any run (faults included) replays bit for bit identically.

Seeded fault injection, Injecting faults into a deterministic simulation using randomness derived from one seed, so the exact fault sequence can be reproduced.

Replay from seed, Re executing a failing simulation run from its seed to get the exact same sequence of events.

Simulated I/O substrate, The fake network, disk, and clock implementations a deterministic simulation runs real system logic against.

Operation history recorder, Instrumentation recording every client operation and its timing, producing the raw history a consistency checker analyzes.

Linearizability checker, A tool that determines whether a recorded operation history is consistent with a named consistency model, or points to a violation.

Jepsen style verification, Combining an active fault schedule, a history recorder, and a consistency checker to prove or disprove a claimed guarantee under real faults.

Property based distributed invariant, An invariant checked against many generated operation sequences and fault schedules, rather than one hand written example.

Testability by construction, Injectable clock, network, ID, and random sources as the default way services are built from day one.

Stability gate, A CI policy requiring a minimum pass rate or clean repeated runs before a probabilistic by design test can block merges.

Quarantine policy, A process for temporarily isolating a flaky test from CI with an expiry/ownership rule so it doesn't rot unfixed forever.

Flaky by nature test, A test category that is inherently probabilistic by design (samples an interleaving/timing space), distinct from a flaky by bug test whose instability signals a real defect.


Part 5. Sampling Not Proof.

L01, The Sampling Problem: A Green Test Is One Sample, Not a Proof.

A passing async/distributed test only proves one interleaving/ordering worked once, sets up why this whole discipline exists beyond ordinary flaky test hygiene.

Intuition.

When you run a synchronous, single threaded unit test, "green" really does mean something close to "proven for this input." There is one path through the code, the inputs are fixed, and the same call sequence happens every time. Determinism does the proving for you.

Async and distributed code doesn't have that property, and it's easy to keep grading it as if it did. The moment you introduce more than one thing that can happen independently, two goroutines touching the same map, two services racing to acquire a lock, a message that might arrive before or after a related message, a client that might reconnect mid write, the test stops exercising "the program." It starts exercising "the program, under one specific scheduling of events, this one time." The scheduler (OS thread scheduler, Go runtime, Node event loop, network, database lock manager, pick your poison) chose an order. Your assertions checked that order. They said nothing about the other orders.

This is the sampling problem: a green async/distributed test is a sample drawn from a space of possible interleavings, not a proof that covers the space. Every other discipline in this guide, controllable time, race provocation, fault injection, deterministic simulation, linearizability checking, exists because of this one fact. If you don't internalize it, every later technique looks like paranoid overkill. If you do internalize it, they look like the obvious next question: "okay, I sampled one ordering, how do I sample (or reason about) the rest?"

Compare the two claims side by side, because the gap between them is the entire reason this guide has ten lessons instead of one:

The second claim is not wrong to make, it's a real, useful data point. The mistake is silently upgrading it in your head to the first claim's strength, which is exactly what "the CI badge is green" training encourages everyone to do by default.

The practical consequence is a mindset shift: stop asking "did the test pass?" and start asking "what fraction of the interleaving space did this test even have the ability to hit, and which slice did it actually land on this run?"

This is a different claim from ordinary flaky test hygiene, and it's worth being precise about the difference because the two get lumped together constantly. "Flaky test" usually means "a test that fails intermittently for reasons we consider incidental to the thing being tested", a stale test fixture, a timing dependent that occasionally isn't enough, a shared test database that another suite polluted. The fix for ordinary flakiness is almost always to remove nondeterminism the test shouldn't have had in the first place. The sampling problem is the opposite situation: the nondeterminism is the thing under test. A lock acquisition race, a message ordering guarantee, a replication convergence bound, these are properties that only exist because concurrency exists, and you cannot "fix" the nondeterminism away without deleting the property you're trying to verify. The discipline this guide teaches is how to keep the nondeterminism (because it's real) while still getting a meaningful verification signal out of it, which requires different tools than "make the flaky thing stop being flaky."

What's actually happening.

The interleaving space. Concurrent execution is the interleaving (or "merge") of independent step sequences. If thread A does steps in order and thread B does steps in order, the set of legal executions is every way to shuffle those two sequences while preserving each thread's internal order. For two 3 step threads that's raw shuffles. Add a third actor, add branches (an if that only fires depending on what another actor already did), add network delay as a free variable, and the space explodes combinatorially, and most of it is not enumerable by hand, because branches make some shuffles collapse into the same observable outcome and others split into further sub cases depending on timing, not just order.

A single or run picks exactly one path through that space, actually fewer degrees of freedom than "one path," because your local machine's scheduler, load, and CPU count bias which interleavings are even reachable. Run the same test on a quiet laptop and a loaded CI runner and you are not repeating the same sample; you're drawing from a differently shaped distribution over the same space.

A timeline view makes the race window concrete. Two threads, each doing a read then write against the same counter:

Nothing in either thread's own code is wrong, is correct in isolation. The bug lives entirely in the gap between the read and the write, and that gap is invisible unless you're specifically looking for the interleaving that lands another actor's operation inside it. This is why code review rarely catches these: reviewing each thread's logic separately (which is how humans read code) structurally can't see a defect that only exists in the cross product of two threads' timing.

Scaling the raw math: two actors with 3 touchpoints each gives shuffles (the from the intuition above). Three actors with 3 touchpoints each gives full orderings, and that's still before branches, retries, or a fourth actor (the network) are added. The exact number is almost never the useful output of this exercise; what matters is that it crosses "enumerable by a human in their head" well before you reach real production concurrency levels, which is precisely why an explicit inventory (this lesson's artifact) and later automated provocation (L03) replace "I thought about it and it seemed fine."

Heisenbugs. A heisenbug is a bug that changes behavior, often disappears, when you try to observe or reproduce it, classically because the observation itself (a debugger breakpoint, a print/log statement, an assertion, running under a race detector) perturbs the timing enough to push execution into a different, non buggy interleaving. The name is a Heisenberg uncertainty pun, but the mechanism is mundane: the bug was never about the code's logic, it was about one particular ordering of concurrent steps, and anything that changes timing changes which ordering you sample. This is why "I added a log line and now I can't repro it" is such a common, maddening distributed systems experience, you didn't fix the bug, you changed the sample.

Concretely: fmt.Println and most structured loggers acquire an internal mutex and flush to an OS pipe, which is slow relative to a memory read or write, often by three or more orders of magnitude. Sprinkle one into each goroutine of the webhook handler example above and you've just inserted a scheduling point that makes it dramatically more likely thread A finishes its entire sequence before thread B's R is even scheduled, because B is now waiting behind A on the logger's mutex. The bug (rows 3, 6 in the inventory below) doesn't disappear because it was fixed; it disappears because you changed the odds of which row gets sampled from "already rare" to "vanishingly rare." Race detectors (Go's, TSan) exist partly because they instrument memory access without the same magnitude of timing distortion a naive print debugging session introduces, though even they are not timing neutral, which is why they catch many races but are not a substitute for the provocation techniques in L03.

Nondeterminism taxonomy for distributed code. Not all nondeterminism is the same shape, and conflating them leads to the wrong fix. It's worth naming the sources explicitly:

Each row has a natural home later in this guide, worth previewing so the taxonomy feels load bearing rather than decorative:

The point of the taxonomy isn't trivia, it's that each row calls for a different testing technique later in this guide (virtual clocks for the clock skew row, fault injecting brokers for the network row, race detectors and stress runs for the scheduling row, and so on). L01's job is just to get you fluent enough to classify a nondeterministic failure before you reach for a fix. Misclassifying is a common and expensive mistake: teams spend a week adding retries to "fix" what turns out to be a scheduling race (retries just re sample, they don't close the race window), or spend a week hunting a race that was actually clock skew between two nodes reading a few milliseconds apart. The first question when a distributed test misbehaves intermittently should be "which row of this table is this," not "let me add a retry and see if it goes away."

Why re running doesn't automatically fix this. A natural instinct once you know about the sampling problem is "just run the test more times." That helps only if something between runs actually varies the schedule, different goroutine launch order, different CPU contention, an explicit jitter injector. Re running the exact same test on the exact same idle machine 1,000 times in a tight loop mostly re samples the same narrow region of the space, because the conditions that determined the original schedule (near simultaneous launch, low contention, warm caches) are still true on run 1,000. This is the reasoning behind L03's deliberate provocation and L08's seeded simulation: both exist because passively re running is a weak sampling strategy, and the guide's later lessons are all, in one way or another, about sampling on purpose instead of sampling by accident.

Sampling vs. proof, stated precisely. "Proof" here doesn't mean formal verification, it means the everyday engineering claim a green test is implicitly making: "this code does the right thing." For deterministic code, one passing run substantiates that claim for the tested input. For concurrent/distributed code, one passing run substantiates a strictly weaker claim: "this code did the right thing under at least one schedule." It says nothing about the schedules you didn't sample, and, this is the part teams get wrong, it says nothing about whether the schedule you did sample was even a representative or likely one in production. A test that only ever samples the "happy, sequential looking" interleaving (A finishes completely before B starts) is worse than useless for catching race bugs: it's a false signal of safety, because that's usually the one interleaving that was never going to be the problem.

The workflow.
Identify the concurrent actors in the code under test. Not "is this code called from multiple places", literally, how many independent step sequences can be in flight at once against shared state? Two goroutines, two HTTP handlers serving concurrent requests, a producer and a consumer on a channel, a client and a server side retry loop, two replicas applying the same write, enumerate them by name (A, B, C.) so the rest of the exercise has stable labels. If you can't name the actors, you can't build the inventory; go back to the code and find where go, async/await combined with Promise.all, a thread pool submission, or a second RPC handling goroutine actually forks execution.
Identify the shared state and the operations that touch it. Reads and writes to the same row, same in memory map, same lock, same message log, same file handle, same connection pool slot. This is where interleavings become observable, two actors that never touch shared state can't race, no matter how you order them, so this step is also a filter: it's common to start with five "actors" and find only two of them ever actually interact.
Write down each actor's step sequence as an ordered list of the operations that touch shared state (ignore steps that are purely local/non interacting, they don't contribute new interleavings worth tracking). Keep the granularity at the level your language's concurrency primitives actually guarantee atomicity at, a Go increment is not one step, it's a read and a write; a single SQL with a database enforced row lock might genuinely be one step from the outside.
Enumerate the interleavings that are structurally possible, then collapse them into equivalence classes by observable outcome, not by raw shuffle count, two shuffles that produce the same final state and the same side effects are one class for testing purposes. Doing this by hand past 3 touchpoints per actor gets tedious fast; the goal isn't a complete formal enumeration (that's what model checkers and deterministic simulation in L08 are for), it's enough classes to reason about qualitatively different outcomes: "correct," "double processed," "lost update," "deadlock," "silent data loss."
For the test you already have, trace which class it actually landed in. Don't guess, instrument it. Add temporary logging with sequence numbers at each shared state touchpoint, or run the test under a race detector (, ThreadSanitizer, Java's family, combined with faulthandler), and run it enough times to see the distribution, not just one more pass. 50, 500 runs with something injecting jitter (extra goroutines competing for CPU, to force more preemption, deliberately loading the machine) is a reasonable starting budget, the point is to sample a materially different slice of the space than your first, idle machine run did.
Mark every class the test did not observe as unverified, and rank them by real world plausibility and blast radius. A double charge race that's structurally reachable and financially costly outranks a redundant no op that's structurally reachable but harmless; a class that requires an actor to crash mid write between two specific instructions might be structurally possible but practically negligible unless your platform (e.g., spot instances, aggressive autoscaling) makes mid operation kills common.
Write the interleaving inventory (see below) as a durable artifact, not a one time debugging note, something that lives next to the test (a comment block, a linked file, a table in the PR description that gets copied into the repo) so the next person doesn't have to redo step 1, 6 from scratch when they touch this code again.
Feed the unverified and plausible classes forward into the provocation and fault injection techniques in L03, L07, this lesson's job is to find the gaps, not close them. Closing a gap means either changing the code (add a proper lock, make the operation atomic, add an idempotency key with a unique constraint) or building a test that reliably forces that specific class and asserts it's handled correctly.

Produce the artifact.

The artifact is a written interleaving inventory for one real async/concurrent test in your codebase: every plausible ordering the code under test could hit, which ones the single run actually sampled, and which remain unverified. Below is a fully worked example so the shape is concrete, swap in your own test and shared state.

Pick the test to inventory deliberately, not arbitrarily, the exercise is far more useful on a test you already half suspect, or one that guards a genuinely concurrent code path, than on something safely single threaded. Good candidates: anything with, Promise.all, asyncio.gather, or a message queue consumer in the same test body as a producer; anything guarding an idempotency key, a distributed lock, a rate limiter, or a cache invalidation; anything where the test author left a comment like or added a time.Sleep to "make the race less likely." That last one is a tell, a sleep inserted to avoid hitting a race is a sleep inserted to bias the sample toward the boring interleaving, which is precisely the failure mode this lesson exists to name.

The code under test, an idempotent webhook handler guarding against duplicate delivery with a check then act pattern:

The existing test:

This test looks like it's testing the race. Whether it actually does depends entirely on which interleaving got sampled, which is exactly what the inventory below makes visible.

Step 1, actors and shared state touchpoints. Two actors, call them A and B (the two goroutines). Each has the step sequence where P and W are conditional on R returning. Shared state: the dedup store's row for evt 123, and the payment gateway's charge log.

Step 2, interleaving inventory table.

Seven rows, not twenty, because collapsing raw shuffles into observable outcome classes (step 4 of the workflow) merges most of the 20 raw permutations into rows 1, 6, and adds row 7 for a failure mode the raw interleaving math doesn't even capture (I/O errors, not just ordering).

Row 3 of the interleaving inventory made concrete: both goroutines observe "not seen" before either writes, producing the double charge.

Step 3, what the inventory tells you. The existing test is green, and it has been green in CI for months. But it has never once sampled rows 3, 6, the actual race window the test was written to catch, because both goroutines are launched close enough together that on this hardware, one of them (usually A) reliably wins the "check" step and finishes its "act" step before the other's Exists call returns. The test's assertion  is real and correct, but it is checking a claim that has only ever been substantiated for the boring interleaving. The dangerous interleaving is unverified, not disproven.

Step 4, write it down next to the test. A short header comment or adjacent note stating: which rows are covered, which aren't, and why (e.g., "needs a forced sync point between A.R and B.R to reach rows 3, 6, see L03 for provocation technique") turns a one time debugging insight into institutional memory instead of something the next engineer has to rediscover the hard way. In this repo's convention, that looks like:

How to fill each column, for your own inventory:

A second, smaller example for contrast, a retry with timeout test, to show the same method applies outside a "two writers" shape:

Here the "actors" aren't two application goroutines, they're FetchWithRetry's loop versus the caller's context deadline versus the server's actual response latency, three independent clocks racing each other. The interleaving inventory for this shape isn't about shared mutable state, it's about which event crosses the finish line first on each attempt: response before timeout (success, class A), timeout before response then retry also times out (exhausted retries, class B), context cancelled mid backoff (early exit, class C), response arrives after context cancelled was already returned (a leaked/ignored late response, the class most tests never check, and the one most likely to leak a goroutine or double log an error). The same six column table shape applies, just with "which clock wins this attempt" as the ordering axis instead of "which thread's write lands first." This is the connection point to L02, once timing itself becomes the variable under test, virtual/controllable clocks replace real time.Sleep based races as the way to reach each class on demand.

When you build your own inventory: pick a real test with a / Promise.all / asyncio.gather / message race / multi clock race shape, write the actor step sequences, build the same table, and be honest in the last column, most teams find their "concurrency test" samples zero of the interesting rows.

Pitfalls.

A quick diagnostic for the most common misreadings of an intermittent async/distributed failure, check this before reaching for a fix:
Treating repeated green runs as increased confidence without changing what varies between runs. Running the same test 100 times on the same idle machine mostly re samples the same interleaving 100 times; it doesn't broaden coverage the way people assume. If nothing perturbs scheduling (load, jitter, forced sync points), you're re drawing from a narrow, biased slice of the space.
"It passed in CI" as false authority. CI machines have their own scheduling bias (often more uniform than dev machines because they're consistently loaded), so CI green can systematically hide the same class of race every time rather than sampling more broadly.
Debugging a heisenbug by adding logging and declaring victory when it "goes away." The bug didn't go away; the timing perturbation from the logging pushed you into a different, non buggy interleaving. Confirm a fix with a mechanism that doesn't itself perturb timing (a race detector, a deterministic scheduler, a repro that survives 500 runs) before trusting it.
Conflating "flaky" with "wrong." A test that fails 1 in 200 runs is not noise to be retried away, by the sampling model, it just told you it can reach a bad interleaving 0.5% of the time, and production traffic will find that 0.5% eventually, probably at 3am. See L03's stress testing approach and the flaky by nature CI policy in L10 for how to triage this correctly instead of adding.
Enumerating raw shuffles instead of observable outcome classes. For real code with branches and early returns, the naive permutation count wildly overstates the interesting space and undercounts failure modes that come from I/O errors, timeouts, or partial writes rather than pure reordering (see row 7 above). Build the table by outcome, not by mechanically listing every shuffle.
Writing the inventory once and never updating it. The interleaving space changes every time the code under test changes (a new early return, a new shared state touch, a retry loop added). Treat the inventory as living documentation tied to the test, not a one off artifact from a debugging session.
Assuming more assertions fix sampling gaps. Adding require.NoError calls or checking more fields doesn't change which interleaving got exercised, it only checks more things about the one sample you already have. Coverage of the interleaving space and coverage of the assertion surface are orthogonal problems.
Over mocking the shared state out of the test. It's tempting to mock dedupStore with an in memory stub to make the test fast and hermetic, but if the stub isn't itself safe to call concurrently (e.g., a plain Go map with no mutex, versus the real database's row locking), the test either panics with "concurrent map read and write" (masking the actual logic race behind a Go runtime crash) or accidentally serializes access in a way the real database wouldn't, hiding the race entirely. Match the concurrency semantics of the real dependency, not just its interface.
Goroutine/task leaks silently changing which interleavings are reachable on the next run. A test that spawns concurrent work but doesn't or await everything before asserting can leave stray work running into the next test, contaminating shared package level state or a shared test database and producing failures that look like a race in test N when the actual race was between test N 1's leaked goroutine and test N's setup.
Single core or single vCPU CI runners hiding true parallel races. With (common on small CI instances) Go goroutines still interleave, but only at explicit preemption points, which is a narrower and more predictable slice of the space than genuine multi core parallelism. A test suite that's "always green" on a 1 vCPU CI runner and suddenly flaky on developers' 8 core laptops isn't regressing, it's finally sampling the wider space it always had.

Terms used.
Sampling vs. proof, the core claim of this lesson: a passing concurrent/distributed test substantiates "correct under at least one observed schedule," not "correct under all schedules." Treat green as a data point, not a verdict.
Interleaving space, the full set of legal orderings in which independent actors' operations on shared state can be merged, given each actor's own internal ordering is preserved. Grows combinatorially with actor count and shared state touchpoints; branches make raw permutation counts an overestimate of the truly distinct outcomes.
Heisenbug, a bug whose reproducibility changes (typically disappears) when you add observation (logging, breakpoints, assertions) because the observation perturbs timing and shifts which interleaving gets sampled. Named for the observer effect pun, not for anything actually quantum.
Nondeterminism taxonomy for distributed code, the practice of classifying why a run varies (thread scheduling, network timing, clock skew, I/O completion order, randomness, process lifecycle) before choosing a fix, because each source calls for a different testing technique later in this guide.
Check then act / TOCTOU (time of check to time of use), the specific race shape in the worked example: reading state to decide what to do, then acting on that decision, with a window between the two where another actor can invalidate the read. The single most common source of production concurrency bugs.
Race window, the span between a check and its corresponding act (or between two writes) during which another actor's interleaved operation changes the correct outcome. Naming the window explicitly is what makes it targetable for provocation (L03).
Outcome class, a group of raw interleavings that produce the same observable result (same final state, same side effects). Building the inventory by outcome class rather than raw permutation count keeps it tractable and meaningful.
Schedule, one specific, fully ordered interleaving actually chosen by the runtime/OS/network for a given execution; "sampling the interleaving space" means observing which schedule occurred.
Actor, this lesson's term for any independently scheduled sequence of steps that can interleave with another (a goroutine, an HTTP handler invocation, a node in a cluster, a client connection). Distinct from "actor model" in the Erlang/Akka sense, though the two share the intuition of independent, message driven units of execution.
Sample, one concrete execution and its outcome, produced by running the test once under one schedule. The statistical framing (sample vs. population) is deliberate: it's what justifies later techniques (running N times with jitter, deterministic simulation with many seeds) as increasing sample size against a known space rather than ad hoc repetition.
Quiescence, the state where all in flight concurrent actors have finished their shared state touching work and the system has settled; a test that asserts before reaching quiescence (missing a, an unflushed channel, an async write that hasn't landed) can pass or fail based on timing that has nothing to do with the actual interleaving being tested, a confound worth ruling out before trusting any row in an inventory.

Going deeper.

This lesson only establishes the problem and the habit of inventorying it, it deliberately stops short of doing anything about the unverified rows. That's the rest of the guide./L02 virtual clocks.md, once you're inventorying schedules, timeouts/backoff/TTL dependent orderings become a second axis; virtual clocks let you fast forward through them instead of guessing./L03 provoking races.md, how to force execution into the unverified rows of an inventory like the one above (injected sync points, stress/soak runs, race detector confirmation), rather than hoping a stray run stumbles into them./L04 message ordering delivery.md, the same sampling problem applied specifically to message delivery: reordering, duplication, and drops as an interleaving space of their own./L05 eventual consistency.md, sampling problems in convergence: "it replicated in my test" is exactly this lesson's fallacy applied to eventual consistency./L06 network fault injection.md, widening the actor model beyond threads to network partitions and partial failure between services./L07 realtime streaming testing.md, interleaving spaces for long lived connections: reconnect races, backpressure, fan out ordering./L08 deterministic simulation testing.md, the strongest answer to "which schedule did I sample?": make the schedule a controlled, replayable input instead of an accident./L09 linearizability verification.md, once you can produce many schedules, how to mechanically check whether any observed schedule violated the consistency model you claim to provide./L10 testability by construction.md, making the inventory habit (and the injectable seams it requires) an org wide default instead of a one off exercise for a suspicious test.

Related guides in this corpus./concurrency/ index.md for the shared state primitives (locks, channels, atomics) that create the interleavings in the first place./distributed systems/ index.md for why network spanning actors make the space worse than single process concurrency./message queues/ index.md for delivery order nondeterminism specifically./writing good tests/ index.md and./testing strategy/ index.md for how this fits the broader test quality picture./integration e2e testing/ index.md and./testing in ci/ index.md for where these tests actually run and how CI's own scheduling bias factors in./debugging/ index.md for heisenbug hunting technique beyond the inventory habit./sre reliability engineering/ index.md for the production incident side of the same nondeterminism./websockets/ index.md for a concrete realtime connection instance of the interleaving problem; and./quality assurance/ index.md for where this discipline sits in an overall QA program.

Beyond this guide: the sampling vs proof framing here is the applied engineering cousin of formal methods work on concurrent correctness, Leslie Lamport's TLA+ exists largely to let you specify and exhaustively model check the interleaving space instead of sampling it, and Kyle Kingsbury's Jepsen write ups are the best public record of teams discovering, the hard way, that their green test suite was sampling a comfortable corner of the space while production found the rest. Neither is required to apply this lesson, but both are worth knowing exist once the inventory habit makes you start wanting exhaustive answers instead of sampled ones, that appetite is exactly what L08 and L09 are for.


Part 6. Virtual Clocks.

L02, Controlling Time: Virtual Clocks and Time Travel Testing.

Intuition.

Two different things get called "mocking time," and confusing them wastes hours.

Freezing time pins (or, or whatever your language calls it) to a fixed value so assertions like "this record's createdAt is midnight UTC" are deterministic. It's a snapshot. It answers "what time is it right now?" It does nothing about the passage of time, if your code calls, freezing does not make that 30 seconds elapse. The timer still needs 30 real seconds, or it never fires and your test either hangs or times out.

Time travel is different: it's a clock you can drive forward. You tell it "advance 30 seconds," and every timer, timeout, interval, and TTL check that was waiting on that boundary fires, in order, deterministically, in a few milliseconds of real wall clock time. A five retry exponential backoff sequence that would take a real minute and a half to observe end to end now takes under a second, because nothing is actually waiting on a real clock at all, the clock itself is a data structure your test owns and mutates.

This distinction matters most exactly where async/distributed correctness lives: retry policies, backoff, circuit breakers, TTL/cache expiry, session timeouts, heartbeat/lease renewal, debounce/throttle. Every one of these is a function of elapsed time, and every one of them has boundary conditions (exactly at expiry, one attempt before giving up, delay hits the cap) that you cannot responsibly claim to have tested unless you can put the system at that exact instant and inspect it. A virtual clock is what makes "exactly at instant T" a reachable, repeatable test state instead of a race you'd have to get lucky to hit with real sleeps.

What's actually happening.

Under the hood, a virtual (fake) clock is a small scheduler: it holds current "now" as a mutable value, and a priority queue (min heap) of pending callbacks keyed by the virtual instant they're due to fire. Calling does three things: bump "now" by 30s, pop every pending callback whose due time is now, and invoke them in due time order (ties broken by insertion/FIFO order, deterministically, never left to real scheduler nondeterminism). This is what "controllable scheduler" means in this lesson: you're not just controlling the reading of a clock, you're controlling when and in what order queued work executes.

There are two ways production code ends up wired to a fake clock, and you'll meet both:

1. Monkey patched global fake timers. Libraries like Sinon, Jest/Vitest fake timers, Python's freezegun/, or Node's own interplay all replace the global setTimeout/setInterval/Date with fake implementations for the duration of a test, no code changes required. Convenient, but it only intercepts calls that go through those global APIs, if some dependency spins its own OS thread, uses a native timer, or calls into a runtime that doesn't route through the patched globals, that code is invisible to the fake clock and will genuinely wait in real time (or, worse, silently never fire because it's synchronized against a now that isn't moving the way the rest of the system thinks it is).

2. An explicit Clock interface, dependency injected. You define a small seam, now, and something like or, and production code depends on the interface, never the global. Tests inject a FakeClock with an method; production wiring injects a RealClock backed by the actual OS clock. This costs a small amount of up front plumbing but works identically across languages, across goroutine/thread boundaries, and doesn't fight with anything that bypasses monkeypatched globals. This is also the seed of L10 (testability by construction): once a codebase has this seam everywhere, virtual clock testing stops being special cased per feature and becomes the default way anything time based gets tested.

One more mechanical detail that trips people up constantly: advancing the clock and draining the microtask queue are not automatically the same operation. If firing timer A causes a callback to schedule timer B, a naive tick that only pops due timers once per call will fire A but miss B in the same pass, you'd need to call advance again, at zero elapsed time, just to let the chain settle. Modern fake timer APIs solve this with an async aware advance (Vitest's vi.advanceTimersByTimeAsync, Sinon's clock.tickAsync, Rust Tokio's combined with its cooperative scheduler) that flushes microtasks between each timer pop, so a chained retry schedules retry sequence cascades correctly inside a single advance call. Using the synchronous, non async variant on async code is one of the most common sources of "the test just hangs" bug reports in this space.

The three techniques people lump together as "mocking time" actually solve different problems, knowing which one you need before you reach for a library saves an afternoon:

The workflow.
Inventory every wall clock touchpoint in the code under test, setTimeout/setInterval, time.Sleep/time.After/, context.WithTimeout, any field compared against "now" (TTL/expiry timestamps, lease renewal, session idle timeout).
Introduce or confirm a clock seam. If production code calls global timer/date APIs directly, either commit to a monkey patchable fake timer library for that runtime, or add a minimal injected Clock interface. Don't do both halfheartedly, pick one seam per codebase and be consistent, or you'll have code the fake clock can't see.
Wire the fake/virtual clock in the test: library provided (, TimeProvider.System swapped for FakeTimeProvider in.NET) or hand rolled if none exists for your stack.
Structure each test as a sequence of advance calls with assertions in between, not one big advance to the end. The shape is: given a starting condition, when I advance the clock to instant T, then assert exactly what should and shouldn't have happened by T. This is what makes it "time travel" rather than "time skip", you're allowed to stop and inspect at any point along the timeline, including points the naive happy path test would never visit.
Enumerate branches explicitly, not just the happy path: success on attempt N, exhausting max attempts, backoff hitting its cap, jitter staying within bounds, TTL not yet expired vs. exactly at expiry vs. past expiry. Each of these is a distinct test, not a comment in one big test.
Assert on timing, not just outcome. It's not enough that a retry eventually happened, assert it happened after exactly the expected delay (capture the timestamp from the fake clock inside the callback and diff it), and assert that nothing fires early (advance to and confirm zero additional calls before advancing the last millisecond).
Prove no real waiting happened. The suite should run in well under a second. If you see a bare setTimeout/sleep inside the test file itself (as opposed to inside the advance call), that's the tell that a real wait snuck back in, grep for it as part of CI, not just code review.
Cover the exact boundary, not just "before" and "after." Off by one time bugs ( vs on an expiry comparison) are the single most common bug this technique catches that sleep based tests almost never do, because sleep based tests can't reliably land on the exact millisecond.

Produce the artifact.

Below is a complete test suite for exponential backoff retry, built entirely on an advanceable fake clock (TypeScript / Vitest), followed by a compact TTL expiry example in Go using an injected Clock interface, proving the pattern isn't tied to one language's fake timer library.

Production code, retry.ts:

Test suite, retry.test.ts:

Run time for this file: well under 100ms. The equivalent test written with real setTimeout delays would take roughly 6.7 real seconds for the backoff cap case alone (1000+2000+3000+3000ms), multiplied across every test in the file, multiplied again every time CI runs it. That gap is the whole argument for this technique, not correctness alone, but correctness and a suite people will actually keep running locally.

Secondary example, TTL expiry boundary in Go, injected clock (clockwork library):

The same clock instance drives both Set and every subsequent Get, this is deliberate and required, not incidental (see Pitfalls, split brain clocks).

Pitfalls.

Monkeypatched timers with a blind spot. Fake timer libraries only intercept the global APIs they patch. A dependency that spins a native OS thread, uses Worker threads, or reaches into a runtime that bypasses the patched global will keep running on real wall clock time while the rest of your test thinks time is frozen, producing intermittent hangs that look unrelated to the code you're testing.

Forgetting the async aware advance. Using a synchronous tick/advanceTimersByTime on code where a fired timer's callback schedules another timer via a promise chain will silently stop after the first hop. The fix is the async variant (advanceTimersByTimeAsync, tickAsync) which flushes microtasks between timer pops, but it's easy to reach for the sync version out of habit and get a test that hangs waiting on a promise that will never resolve.

Fake timer leakage across test files. Skipping leaves the fake clock installed globally for whatever runs next, and unrelated tests that depend on real I/O timing hang indefinitely with no obvious link back to the offending file.

The one leftover call site. After adding a Clock seam, a single remaining direct call to / somewhere in the dependency chain silently opts that code out of the fake clock entirely. Grep for bare timer/date calls outside the clock module as a standing CI check, not a one time cleanup.

Split brain clocks. If part of a system is wired to the injected fake clock and another part still reads the real OS clock, "now" disagrees between components by however much real time the test takes to run, usually harmless, occasionally the exact bug you were trying to catch. Thread one clock instance through everything under test (as in the Go example above).

Jitter defeats determinism. Backoff with randomized jitter  makes exact value assertions flaky unless you also inject a seeded/fake random source alongside the fake clock, same principle, applied to entropy instead of time. Either inject the RNG or assert a bound  instead of an exact number.

Clock advance is not I/O completion. Advancing the fake clock fires timers; it does not resolve a real network call. If fn in the retry example does actual I/O instead of being mocked, advancing the clock will trigger the next retry attempt correctly, but that attempt's outcome still depends on real network behavior. Fake the clock and fake the I/O boundary, they are two separate seams and conflating them is a common source of "the test is fast but still flaky" confusion.

Happy path only branch coverage. A test that shows three retries succeeding proves nothing about whether a fourth retry would have (wrongly) fired. Assert the negative explicitly, and after the sequence ends, this is L01's sampling vs proof problem showing up inside a single feature: "it retried and eventually succeeded" is one sample, not proof the give up boundary is correct.

Terms used.
virtual clock, a clock implementation, injected or monkey patched, whose "now" value is a controllable data structure rather than the OS clock; it holds pending timers in a due time ordered queue and only fires them when explicitly advanced.
time travel testing, testing by moving a virtual clock forward (or in some designs backward, e.g. for clock skew tests) to arbitrary instants and asserting system state at each stop along the way, rather than only observing the end state after a real wait.
controllable scheduler, the mechanism inside a virtual clock that determines which pending callbacks fire and in what order when time advances; "controllable" means the order is deterministic and test owned, not left to real OS/runtime scheduling.
fake timers, the general term for a library provided virtual clock that patches global timer/date APIs (Sinon, Jest, Vitest, freezegun/time machine) so existing code needs no changes to be tested this way.
clock seam, an injected Clock/TimeProvider interface that production code depends on instead of calling global timer/date APIs directly, allowing a fake implementation to be substituted in tests without monkeypatching.
microtask flush, draining the promise/microtask queue between timer pops so a callback that itself schedules a new timer (a chained retry) cascades correctly within one advance call.
backoff cap, the ceiling (maxDelayMs) that stops exponential growth from producing unbounded delays; a distinct branch that needs its own boundary test.
TTL boundary, the exact instant a time to live expires; tested as "one unit before" (still valid) and "exactly at" (expired), not just "long before" and "long after."

Going deeper.
L01 (sibling), the sampling vs proof framing this lesson's "assert the negative" pitfall depends on: a green retry test is one sample of the timeline, not proof every branch was visited.
L03 (sibling), provoking races on purpose; virtual clocks control when things happen, race provocation controls which order concurrent things happen in, related but separate controllable scheduler concerns.
L08 (sibling), deterministic simulation testing generalizes this lesson's single fake clock into a fully seeded substrate (clock, network, disk, randomness) so an entire distributed system's behavior under faults becomes bit for bit reproducible, not just one feature's timing.
L10 (sibling), the org wide version of "introduce a clock seam": making injectable clock/random/ID sources the default construction pattern, not a retrofit done one feature at a time.
Real libraries worth knowing by name: Sinon (useFakeTimers), Jest/Vitest fake timers, Python freezegun (freeze only) vs. (advance capable, faster), Go clockwork and, Rust Tokio's built in (advanceable time is a first class feature of the async runtime itself).NET 8+ TimeProvider /, Java's java.time.Clock abstraction with a hand rolled mutable test clock.
Corpus guides: for why exponential backoff and TTL/lease patterns exist in the first place; and for where clock seam testing fits in a broader test pyramid; for the thread/goroutine issues that arise when a fake clock and real concurrency mix.


Part 7. Provoking Races.

L03, Provoking Races on Purpose: Stress Testing and Interleaving Injection.

Intuition.

A race condition is a magic trick that only fails when the audience blinks at exactly the wrong moment. Your test suite is the audience. It runs the same handful of interleavings every time, usually the "nice" ones, because schedulers are lazy and CI runners are single purpose VMs that don't context switch much under light load, and it applauds. Then the trick runs in production, under real load, with real network jitter and real GC pauses shuffling the deck, and one day the audience blinks at precisely the wrong instant. Now you have a corrupted balance, a double charged customer, or a cache that serves stale data forever, and a bug report that says "cannot reproduce" in the ticket title.

L01 established that a green test is one sample from a combinatorial space of orderings, not a proof. This lesson is what you do once you've accepted that and want to stop being a passive sampler. Instead of running the test ten thousand times and begging the scheduler to accidentally hit the bad interleaving, you build a harness that reaches into the scheduler's decision and forces the bad interleaving on command. You stop hoping for the race. You provoke it.

This matters because the alternative, "we added a between the two goroutines and it seems to trigger the bug more often", is not a fix, it's a slightly better odds lottery ticket. It's still sampling. The goal of this lesson is a test that fails 10 times out of 10 before the fix and passes 10 times out of 10 after it, because you are no longer relying on luck to hit the window, you are holding the window open with your hands.

What's actually happening.

Concurrency bugs don't live in your code's logic space; they live in the scheduler's decision space. Your function is correct for N 1 of the N possible interleavings the runtime could choose between two or more concurrent actors touching shared state. The scheduler picks one interleaving per run, essentially at random, influenced by things you don't control: core count, GOMAXPROCS, GC pauses, syscall latency, cache warmth, other processes on the box. A "flaky" concurrency test isn't flaky because your code is sometimes wrong, it's deterministic wrong for a narrow set of interleavings and the scheduler only occasionally lands in that set.

Two related but distinct failure classes hide in this space, and conflating them is the single biggest mistake in this lesson:
Data race: two or more goroutines/threads access the same memory location concurrently, at least one is a write, and there's no synchronization establishing a happens before order between the accesses. This is a well defined, tool detectable condition. Race detectors (Go's, C/C++'s ThreadSanitizer, Java's various instrumented JVMs) work by instrumenting every memory access with a shadow memory vector clock and flagging any pair of accesses that aren't ordered by a happens before edge. Critically: the detector only sees the interleaving that actually executed. If the racy access never happens to occur back to back during your test run, the detector reports nothing, even though the race is very much still in your code.
Race condition (the broader term): any bug where the outcome depends on the order of concurrent operations, independent of whether individual memory accesses were synchronized. A check then act sequence (TOCTOU, time of check to time of use) can be built entirely out of correctly locked, individually synchronized operations and still be logically wrong if the lock is released between the check and the act. A race detector will find nothing here, every single access it inspected was properly guarded. This is the trap: teams run, get a clean bill of health, and ship a TOCTOU bug straight to production.

The combinatorics: with just two threads each performing 3 sequential operations, there are possible interleavings. With realistic critical sections (dozens of instructions, multiple shared variables, retries, backoff) the space is astronomically larger. A test run samples exactly one path through that graph. Running it 1,000 times samples 1,000 paths, still typically a vanishingly small fraction of the graph, and with no guarantee the specific bad path you care about is among them.

Race provocation flips this: instead of sampling the graph and hoping to land on the bad path, you use deterministic interleaving injection, synchronization primitives (channels, barriers, latches, semaphores) inserted at the exact points in the code where you hypothesize the bad ordering occurs, controlled entirely by the test, so that goroutine A is mechanically paused at instruction boundary X until goroutine B has been forced through instruction boundary Y. You are not asking the scheduler to cooperate. You are removing the scheduler from the decision entirely and driving the interleaving by hand.

The workflow.
Form a hypothesis. Where is the bad interleaving? Usually sourced from a bug report ("balance went negative"), a code review flag ("this check and this mutation aren't under the same lock acquisition"), or a rare CI flake. Write the suspected schedule down as an ordered list of events across actors before writing any code, if you can't state it as a sequence, you don't have a hypothesis yet, you have a hunch.
Identify the critical section(s) and the shared mutable state. Name the exact variables and the exact statements that read/write them.
Instrument with injectable synchronization points. Add hooks, channels, sync.WaitGroups, CountDownLatches, at the boundary between the two moments you want to force apart. These should be test only seams (build tags, injected callbacks, dependency injected clocks/hooks), not permanent production branches.
Force the schedule. Pause actor A at the injected point; drive actor B to completion (or to its own injected pause point); release A in the order that reproduces your hypothesis.
Confirm the failure deterministically. Run the forced test repeatedly (it should fail every single time, not flakily), this is your proof the hypothesis is correct, independent of whether a race detector flags anything.
Run under a race detector anyway, to catch whichever half of the problem (true data race vs. logic only race condition) you're dealing with, and to catch any other unsynchronized access nearby that your hypothesis didn't mention.
Fix the bug.
Re run the exact same forced interleaving test. It should now either pass, or, better, the injection point should no longer be reachable in a way that produces the bad outcome, because the critical section now spans it.
Add a stress/soak test: hammer the same code path N=1000+ times with real (unforced) concurrency and the race detector enabled, in a tight loop, to catch interleavings you didn't hypothesize. The forced test proves one specific known bad schedule is fixed; the stress test is your net for the schedules you never thought of.
Keep both tests. The forced test is a precise regression guard tied to a specific historical bug. The stress test is a fuzzing net. They catch different things and neither substitutes for the other.

Which technique catches what:

Use forced injection when you already suspect where the bug is. Use stress soak when you don't have a specific hypothesis but want a wide net. Use both when you've just fixed a bug, the forced test proves the specific case, the stress test checks you didn't just narrow the window instead of closing it.

Produce the artifact.

The bug: a bank account Withdraw that checks the balance and decrements it in two separate lock acquisitions. Every individual memory access is correctly guarded by a mutex, a race detector will find nothing wrong here. But the lock is released between the check and the act, so two concurrent withdrawals can both observe a sufficient balance before either one subtracts, producing an overdraft. This is a logic race condition (TOCTOU), not a data race, which is exactly the class of bug alone cannot find.

Add an injectable hook so the test, and only the test, can pause execution at the exact seam between check and act:

Force the exact bad schedule: goroutine A checks and sees sufficient funds, pauses; goroutine B (no hook, runs like a normal caller) checks, also sees sufficient funds, and completes its withdrawal in full; only then is A released to complete its own withdrawal on top of B's.

The test drives the exact schedule by hand, A is mechanically paused between check and act while B completes a full withdrawal.

Before the fix, this fails deterministically, not once in a thousand runs, every single run, because the schedule is no longer up to chance:

The fix: hold the lock across the entire check and act sequence so there is no window between them.

Move the hook inside the now unified critical section to keep the regression test meaningful:

Confirming the fix isn't "the old test happens to pass now", it's proving B is mechanically blocked on the mutex while A holds it, i.e. the schedule you used to force apart can no longer be forced apart:

Now confirm with the race detector, note it wouldn't have caught the original bug (every access was individually locked), but it's still worth running to catch any unsynchronized access you didn't hypothesize about, such as the hook fields themselves or a debug counter someone bumps without a lock:

For contrast, here's what an actual data race looks like in output, this is the class of bug the detector is built for, e.g. an early draft that forgot to lock the read at all:

Finally, the stress/soak run, the net for interleavings you didn't specifically hypothesize, N=1000 fresh account instances hammered by concurrent withdrawals, still under the race detector:

on Go's own test runner, or the stress utility, gives you the same idea with parallel test binary reruns instead of a hand rolled loop, useful when you want to burn CPU hunting for a flake rather than confirm a specific known one.

The complete artifact for this lesson is: the forced interleaving test (fails before the fix, passes after, proving the specific hypothesized schedule is fixed), the race detector run (proving no unsynchronized access slipped in), and the N=1000 stress run (proving no other schedule reintroduces the bug).

Pitfalls.
Sleep based "nudging" instead of real injection. between two goroutines to "usually" trigger the race is still sampling, just with better odds. It is not deterministic, will flake in CI under load, and gives no proof the fix actually closed the window. Use blocking synchronization primitives (channels, barriers, latches), not timing guesses.
Confusing data race with race condition. Relying solely on /TSan gives false confidence for TOCTOU style bugs where every individual access is properly synchronized but the sequence is wrong. The withdraw example above is the canonical case: clean race detector output, real bug.
Declaring victory on one forced test. A forced interleaving test proves exactly one schedule is now safe. It says nothing about the other 19 (or 19 million) schedules in the space. Always pair it with a stress/soak run, and treat both together as increased confidence, not proof, this is the same sampling vs proof caveat from L01, just with a denser sample and one specific case proven by construction.
Probe effect / Heisenbug. Instrumentation itself perturbs timing. A hook that adds channel sends and receives changes the scheduling landscape enough that an unrelated race elsewhere may become harder (or easier) to hit while you're staring at a different one. Keep hooks minimal and scoped to the one seam you're testing.
Hooks leaking into production code paths. A global mutable hook variable, or an check left in the hot path, is dead weight at best and a footgun at worst if some future code accidentally wires a hook in prod. Guard with build tags or dependency injected interfaces, and delete hooks that no longer back an active regression test.
Unbuffered channel hangs. If the "producer" goroutine panics or returns early before signaling its hook channel, the test goroutine blocks forever and the test suite hangs instead of failing. Wrap waits in a select with a timeout, not a bare.
Under provisioned stress runs. A stress loop with too few goroutines, too few iterations, or run on a CI box with may never actually force preemption at the contended instruction, giving a false "clean" result. Tune goroutine count and iteration count relative to actual core count, and consider calls to encourage preemption at points that wouldn't otherwise yield.
Over instrumenting. Adding hooks at every lock in the codebase "just in case" is speculative work with no hypothesis behind it, it bloats the code and buys nothing. Only inject at the seam you have a specific reason to suspect; remove the hook (or gate it behind a build tag) once the regression test around it is established.

Terms used.
race provocation: deliberately forcing a suspected bad thread/goroutine interleaving to occur, rather than waiting for the scheduler to hit it by chance, then confirming with race detector tooling and/or stress runs.
deterministic interleaving injection: the mechanism behind race provocation, synchronization points (barriers, latches, channels, semaphores) inserted at specific code locations so the test can pause one actor at an exact instruction boundary and release it only after another actor has been driven to a chosen point, making a specific schedule 100% reproducible instead of probabilistic.
race detector tooling: dynamic analysis (Go's, ThreadSanitizer/TSan for C/C++, instrumented JVM tools for Java) that tracks happens before relationships via shadow memory and flags concurrent unsynchronized accesses to the same location where at least one is a write. Detects only what occurs on the executed path, and does not detect logic only race conditions where every access is individually synchronized.
stress soak testing: running a concurrent operation a large number of times (N=1000+) under real, unforced concurrency, ideally with the race detector enabled, to surface interleavings that weren't specifically hypothesized, as a complement to (not a replacement for) forced injection.
data race vs race condition: a data race is the narrow, tool detectable case (unsynchronized concurrent access, ≥1 write); a race condition is the broader case (any outcome that depends on operation order), which includes TOCTOU bugs that pass a race detector cleanly.
TOCTOU (time of check to time of use): a bug pattern where a condition is checked and then acted on in two separate steps, with a window between them where another actor can invalidate the checked condition.
happens before: the partial order a memory model guarantees between operations (e.g., a mutex unlock happens before the next lock of the same mutex); race detectors flag pairs of accesses with no happens before edge between them.
probe effect / Heisenbug: a bug that changes behavior (often disappears) when instrumentation, logging, or debugging tools are added, because the instrumentation itself perturbs timing.

Going deeper./L01 sampling not proof.md, this lesson is L01's problem turned into a weapon: instead of accepting that a green test is one sample, you pick the specific sample you're worried about and force it to occur./L08 deterministic simulation testing.md, the systemic version of this same idea: instead of hand placing one or two barriers at one suspected seam, the entire scheduler, network, disk, and clock are virtualized under a seed so every run is a forced, reproducible, bit for bit interleaving./L09 linearizability verification.md, once you're running stress/soak loops and recording operation histories, this is how you check those histories against a formal consistency model instead of eyeballing the final balance./L04 message ordering delivery.md, the same "force the bad case instead of hoping for it" instinct, applied to reordering/duplicating/dropping messages instead of thread interleavings.
Tooling landscape beyond Go's: Java has jcstress (JDK Concurrency Stress tests), a framework purpose built for exactly this lesson, you annotate methods and it forces many JVM level interleavings across forked runs, aggregating observed outcomes into a histogram so a forbidden outcome (like a double withdrawal) fails the build directly. Rust has loom, which goes further than sampling or hand placed barriers: it exhaustively model checks all interleavings of a small critical section against the C11/C++11 style memory model, giving an actual proof (not a sample) for code that fits in loom's exploration budget, the closest thing on this ladder to L08's promise, but scoped to one function instead of a whole system. C/C++ relies on ThreadSanitizer (TSan) and Valgrind's Helgrind for the detector half of this lesson. JavaScript/Node rarely has true data races (single threaded event loop), but async interleaving bugs are very real across await boundaries and microtask ordering, the same forced injection technique applies, just with Promise resolution order as the seam instead of goroutine scheduling.
Corpus guides./concurrency/ index.md for the underlying primitives this lesson tests./distributed systems/ index.md for when the "actors" are processes instead of threads./debugging/ index.md for the systematic root causing method that produces the hypothesis in step 1 of the workflow./sre reliability engineering/ index.md for how soak testing here relates to production load/chaos testing./testing in ci/ index.md for the flaky by nature CI policy (seed replay, quarantine rules) this class of test needs.


Part 8. Message Ordering Delivery.

L04, Message Ordering and Delivery Semantics Under Test.

Intuition.

Imagine a mail carrier who is honest about the job but not heroic about it. Most days your mail arrives once, in the order it was sent. Some days a letter arrives twice because the carrier wasn't sure you got it the first time. Some days Tuesday's bill shows up after Wednesday's magazine because it got stuck in a different sorting bin. Some days a letter is lost outright, and it only reappears a week later after you call and ask them to check again.

You don't fix this by yelling at the postal service until it promises perfect delivery, it can't, not economically, not at scale. You fix it by building an inbox process that produces the correct filed paperwork state no matter which of those things happens: you check the postmark before you act on a letter, you keep a log of letters you've already filed so you don't file the same one twice, and you have a rule for treating a late arriving letter correctly instead of blindly overwriting what you already know.

Message brokers are the same deal. Kafka, SQS, RabbitMQ, Pub/Sub, NATS, none of them hand your consumer a single, ordered, exactly once stream in the way people mentally model it. They hand you some ordering guarantee, scoped narrowly (usually per partition or per key), and at least one delivery, with retries that can duplicate and rebalances that can reorder. Your consumer's job is to reach the correct end state regardless. This lesson is about building an "evil mail carrier" you control on command, a fake broker that reorders, duplicates, and drops messages, and using it to prove your consumer's idempotency and ordering handling actually survives contact with reality, instead of just looking clean on the one lucky path your integration test happens to exercise.

What's actually happening.

Three things are true about almost every production message broker, and none of them are edge cases, they are the normal operating mode under rebalances, retries, autoscaling, and ordinary network jitter:
Duplication is the default cost of not losing messages. A broker configured for at least once delivery will redeliver a message if it doesn't get an ack in time, including the completely normal case where your consumer processed the message fine but crashed, restarted, or lost the connection a millisecond before committing the offset. The message isn't broken; the ack protocol just can't tell "processed but not acked" apart from "not processed at all," so it re sends. Consumer group rebalances also routinely cause a brief window where two consumer instances both think they own a partition and both process the same batch.
Ordering is scoped, not global. Kafka guarantees order within a partition, not across partitions, and a consumer group rebalance can hand a partition to a different worker mid stream, so a message with a lower offset can genuinely be processed after one with a higher offset if the two land on different workers with different processing latency. SQS standard queues explicitly promise no ordering at all; FIFO queues promise order only within a message group. "The event that logically happened first" and "the message that is handled first" are two different things unless you go out of your way to make them the same thing.
Drops are real, and retries are how you paper over them. A message can go missing because a producer used a low durability ack setting, because a consumer's DLQ policy silently discards after N failed attempts, or because a network partition ate the response even though the write actually landed. The fix is never "make drops impossible", it's "make redelivery idempotent," which pushes the drop problem into the duplication problem you already have to solve.

The consequence: there is no such thing as "exactly once delivery" as a broker feature you can just turn on and trust end to end (Kafka's transactional producer + idempotent producer combo gets you exactly once within a Kafka to Kafka pipeline, under specific conditions, it does not extend to an arbitrary external side effect like a database write or an email send). What you actually build is effectively once processing: at least once delivery from the broker, plus an idempotent, order tolerant consumer, so that duplication and reordering are absorbed before they become duplicate side effects or corrupted state.

This lesson is about proving the third row actually holds, instead of assuming it because the code "looks idempotent."

The workflow.
Pin down what "correct end state" means for your consumer, independent of delivery order. Usually this is a final field value ("account status is active"), not a count of how many times something ran. If the correct end state genuinely depends on order of arrival being preserved exactly (e.g., an append only audit log), that's a different, stronger requirement than what this lesson covers, say so explicitly rather than silently testing the weaker property.
Build or reuse a fault injecting fake broker that can independently dial in reordering, duplication, and drop rates, seeded so every failing run is reproducible. It should not "simulate a broker's API surface", it should simulate a broker's failure surface. A fake that only ever delivers messages once, in order, in a loop, isn't testing delivery semantics; it's testing your happy path with extra steps.
Establish a canonical run first: fault free publish and deliver, apply once each, record the resulting state. This is your oracle. Every faulted run's assertion is "state equals the canonical state," not some hand derived expected value per test, this is the same fixed point assertion instinct as convergence testing (L05), scoped to one consumer instead of a replica set.
Write the consumer with two independent defenses, not one:
A dedup store keyed by message id, so a re delivered message is a no op.
An ordering guard keyed by a monotonic per entity sequence (partition offset, or a producer assigned version number, never wall clock time), so a message that arrives late doesn't clobber a value that a later message already set.

Either defense alone is insufficient: dedup alone doesn't stop a different message for the same key from applying out of order; an ordering guard alone doesn't stop the exact same message from applying twice if it happens to still pass the "newer than what I have" check (e.g., replayed before anything newer has landed).
Run each fault dimension in isolation first, pure reordering, pure duplication, pure drop then retry, so a failure tells you which defense broke. Then run them combined, because production faults compound: a rebalance produces both duplication and reordering in the same few seconds.
Model drop then retry as two phases, not a single pass: first delivery (with some messages dropped), then an explicit redrive step that redelivers whatever never showed up. This mirrors how real systems recover drops, DLQ redrive, producer retry on timeout, manual replay, and it's the phase where the ordering guard earns its keep, because the redriven message is now stale relative to whatever already landed.
Iterate over many seeds, not one. A single seed proves one interleaving works. Twenty to fifty seeds per fault profile, run in CI every time (not just once when you wrote the test), is what actually exercises the space, same discipline as the stress/soak habit from L03, applied to delivery order instead of thread interleaving.
On failure, print the seed and the exact delivered sequence. A delivery semantics test that fails and gives you no way to replay the exact faulted sequence is worse than not having the test, you'll "fix" it by loosening an assertion instead of fixing the bug.

Produce the artifact.

The artifact below is a self contained, in memory fault injecting broker, an idempotent+order tolerant consumer, and a pytest suite that proves the consumer converges to the same end state under duplication, reordering, and dropped then retried delivery. It's deliberately small enough to read in one sitting, the point is the shape of the defenses and the shape of the tests, which you port to your real broker client (or wrap around testcontainers/EmbeddedKafka/LocalStack once the logic is proven here).

broker.py:

consumer.py:

The two independent defenses inside: dedup by message id, then an ordering guard by per key offset.

test delivery semantics.py:

Run it. Every parametrized case that fails prints the seed in its id, so a red run in CI is a reproducible bug report, not a "huh, flaky" shrug.

Notice what each test actually proves, mapped back to what must teach here: FaultInjectingBroker is the fault injecting fake broker; test duplicate delivery is idempotent is the idempotent consumer test; test out of order delivery converges is the out of order delivery test; and the whole suite together, especially the combined worst case test, is what it means to actually verify delivery semantics rather than assume them from a broker's marketing page.

Pitfalls.
Testing the fault injector instead of the consumer. If your "test" only asserts that sometimes returns messages out of order, you've tested your fake, not your system. The assertion always has to land on consumer end state, checked against the canonical run.
Testing faults in isolation and never combined. Reordering only and duplication only tests can both pass while the combined case fails, because the offset guard's comparison interacts differently when a duplicate arrives between two out of order originals. Always keep a combined "worst case" test, not just the three clean ones.
Confusing broker level message id dedup with business level idempotency. Message id dedup only catches the same message redelivered. It does nothing for two different messages that both mean "charge this customer $10", e.g., an HTTP client that times out, retries, and the original request actually succeeded, so now two distinct requests with two distinct message ids hit the broker. That needs a business idempotency key (client supplied dedup token, natural key) checked against a durable dedup table, which is a superset of what this lesson's message id dedup covers, don't let one give false confidence about the other.
Using wall clock time as the ordering guard. Producer clocks skew, retries can be issued minutes after the original, and "latest timestamp wins" silently reintroduces the exact bug you're testing for. Use a per key monotonic sequence assigned at publish time (partition offset, producer side version counter), never.
Splitting "mark as seen" and "apply the state change" into two non atomic steps. If a consumer commits "I've seen message X" and then crashes before applying X's effect, the redelivered X is now silently swallowed by your own dedup store, a self inflicted drop. The seen set write and the state write must be the same transaction (same DB commit, or an outbox pattern), or the dedup mechanism itself becomes a source of data loss.
Choosing an unrealistic reorder window. A global shuffle across the entire message log doesn't resemble any real broker's failure mode, Kafka's per partition ordering means skew is bounded to roughly a rebalance window's worth of in flight messages, not the whole topic history. An unbounded fake reorder window either makes the test impossible to pass for good reason (you're testing a guarantee no real system needs to provide) or gives false confidence if it happens to pass (you tested something harder than production, so you stopped looking for the actual bug).
Skipping the "drop with no retry" case. Some delivery semantics failures are configuration bugs, not consumer bugs, producers, DLQ policies that discard after N attempts, dead consumer groups nobody's redriving. No amount of idempotent consumer cleverness recovers a message that was genuinely never resent. Have a test (or a documented, deliberate non test) that names this as an at least once configuration requirement, not something the consumer can paper over.
Asserting on state immediately after a redrive with no timing model. Real DLQ redrive and retry backoff are asynchronous and have latency. A test written against a real broker (as opposed to this lesson's synchronous fake) that doesn't account for that will pass locally and flake in CI. Pair this pattern with L02's virtual clock approach, fast forward through the backoff instead of sleep and hope.
Running one seed and calling it proven. Twenty seeds isn't a proof either, but one seed is barely a sample. Keep the seed count in the parametrization, run it every CI build, and treat a newly red seed as a real bug report, not noise to increase the reorder tolerance until it goes away.

Terms used.
fault injecting fake broker, an in memory stand in for a real message broker whose delivery behavior (order, duplication, presence) is controllable on command via explicit knobs, so tests can drive specific fault combinations deterministically instead of hoping a real broker happens to misbehave during a test run.
idempotent consumer test, a test that delivers the same message more than once and asserts the consumer's observable state and side effects are identical to a single delivery; proves the dedup defense, not just that the code "looks idempotent."
out of order delivery test, a test that delivers a known set of messages in a shuffled sequence and asserts the consumer's final state matches what fault free, in order delivery would have produced; proves the ordering guard, not just that most orderings happen to work.
delivery semantics, the actual guarantee a broker configuration provides about how many times and in what order a message is delivered: at most once (can silently drop), at least once (can duplicate, never silently drops), or effectively once (at least once delivery plus a consumer built and tested to be duplicate and reorder safe).
dedup store / idempotency key, the durable record of "message ids already processed," checked before applying any effect; the idempotency key is the field used for that lookup (broker message id for delivery level dedup, a business/client supplied token for request level dedup).
ordering guard, a per entity monotonic sequence check (offset, version number) that rejects a message as stale if a message with an equal or higher sequence for the same key has already been applied.
DLQ redrive, manually or automatically replaying messages that landed in a dead letter queue (or otherwise failed to deliver) back through the consumer, after the original delivery window has already closed.
partition ordering, the scope at which a broker's ordering guarantee actually applies (typically per partition or per key), as distinct from a false assumption of global, topic wide ordering.

Going deeper.

This lesson sits directly next to L01 in spirit: a delivery semantics test suite that passes under twenty seeds is still a sample of the interleaving space, not a proof, see./L01 sampling not proof.md for why the seed count and the "what does green actually mean" framing matter here too. When the drop then retry test needs to model real backoff timing instead of a synchronous redrive call, reach for the virtual clock pattern in./L02 virtual clocks.md. The stress/soak discipline of running many seeds and treating a new failure as a real bug, not noise, is the same habit built in./L03 provoking races.md, aimed at thread interleaving instead of message ordering.

Moving forward from this lesson./L05 eventual consistency.md takes the same "converge to a correct end state regardless of arrival order" idea and scales it from one consumer reading one broker to multiple replicas reconciling with each other, poll until converged assertions and conflict resolution are the natural next step once single consumer delivery semantics are solid./L06 network fault injection.md generalizes fault injection from "this one broker's delivery" to the whole network layer (partitions, latency, partial failure) via fault injecting proxies./L07 realtime streaming testing.md applies the same instinct to long lived streaming connections, reconnection, backpressure, fan out ordering, which is delivery semantics under a persistent connection instead of a queue. If you need something stronger than "matches a canonical run,"./L09 linearizability verification.md covers recording real operation histories and checking them against a named consistency model instead of one hand picked invariant. And./L10 testability by construction.md is where this stops being one team's clever test fixture and becomes an org wide convention, injectable broker clients and idempotency scaffolding available by default, not retrofitted per service after the first duplicate charge incident.

For the surrounding corpus./message queues/ index.md covers broker mechanics and configuration (ack modes, partitioning, DLQ policy) that this lesson assumes./distributed systems/ index.md and./concurrency/ index.md cover the theory this lesson tests against in practice./integration e2e testing/ index.md and./testing strategy/ index.md cover where a fake broker test suite like this one sits relative to unit tests and real broker integration tests (short version: fake broker tests are fast and should run on every commit; a smaller number of real broker tests, e.g. via testcontainers against real Kafka/LocalStack SQS, should run less frequently to catch client library and config drift the fake can't see)./sre reliability engineering/ index.md covers what happens when these same faults occur in production instead of in a test harness./testing in ci/ index.md covers seed replay and flake quarantine policy for tests that are, by design, probabilistic; and./writing good tests/ index.md./debugging/ index.md, and./quality assurance/ index.md cover the general test design and failure diagnosis skills this lesson specializes for the messaging domain./websockets/ index.md is the closest relative outside the queue world, persistent connection delivery has its own ordering and redelivery quirks, picked up fully in L07.


Part 9. Eventual Consistency.

L05, Testing Eventual Consistency: Convergence, Conflicts, and Session Guarantees.

Intuition.

Somewhere in your test suite there is a line that looks like this:

This test is lying to you twice. First, is not a claim about the system, it's a claim about whatever load the CI runner happened to be under the day you tuned that number. Under real production load, replication can take 50ms or 5 seconds, and the test has no opinion about which is correct, only about which number made it pass once. Second, and worse: this test cannot fail in the way that matters. If replication silently breaks and never converges, the test doesn't say "replication is broken", it says "flaky, retry it," and someone bumps the sleep to 5000ms. The bug ships.

Eventual consistency means the system promises convergence eventually, with no fixed bound in the model. That's a legitimate design, it's how DynamoDB, Cassandra, CRDTs, and every multi region cache work. But "eventually" is not "untestable." You can't assert when convergence happens, but you absolutely can assert that it happens, within a bound you choose for the test environment, and you can assert what happens when two writers disagree about the same key at the same time. That's three different claims eventually consistent systems make, convergence, conflict resolution, and session guarantees for a single client, and each one needs its own test shape. This lesson is about writing all three so they fail loudly when the guarantee breaks, instead of failing loudly when your sleep duration guessed wrong.

What's actually happening.

An eventually consistent store is really making a handful of separate promises, and teams routinely test only the first one (if that):
Convergence, if writes stop, all replicas will eventually hold the same value for every key. This says nothing about how long "eventually" takes, which is exactly why is the wrong tool: you're hard coding a number the spec explicitly refuses to give you.
Conflict resolution, when two writers touch the same key concurrently (no causal relationship between them), the system has a deterministic rule for what wins: last write wins by timestamp, vector clock causality with app level merge, CRDT semilattice merge, application defined merge functions, whatever. The rule is documented somewhere (or should be). The test's job is to prove the implementation matches the documented rule, not to guess what "seems reasonable."
Session guarantees, a single client's own view of the world should behave sanely even while the cluster is still converging. Read your writes (you don't see your own write disappear on your next read), monotonic reads (you don't see time run backwards), monotonic writes (your writes apply in the order you issued them). These are per session properties layered on top of an otherwise weakly consistent store, and they're usually implemented with sticky routing, session tokens, or causal metadata, code that can silently regress.

The reason is so common is that convergence testing looks like it should be an integration test with a fixed wait, and the failure mode of a too short sleep (flaky test) gets "fixed" by a human who doesn't understand this taxonomy, they just make the flake go away. The fix for flakiness is never "wait longer," it's "poll with a bound and make timeout itself the failure."

Different resolution strategies need different test setups, and conflating them is a common source of tests that pass without ever exercising the real rule:

There's a second reason this area gets neglected: conflict resolution tests require you to manufacture the exact scenario the system is supposed to protect against, genuine concurrency, not "run these two calls in sequence and hope the timestamps land close." Sequential calls under await are ordered by definition, so a naive "concurrent write" test using never actually exercises the conflict path at all, it tests sequential last write wins, which is nearly a tautology. You have to force both writes to be in flight before either commits, and you often have to control clock or version vector values directly to hit the exact tie or near tie the resolution rule cares about.

The workflow.

Step 1, Establish the topology under test. Decide whether you're testing against real infrastructure (two Cassandra nodes in Docker Compose, an actual DynamoDB Local instance, a real Postgres logical replication pair), or a fake/in memory model of the store with injectable replication delay. Real infra gives you truth about the actual conflict resolution code; a fake gives you speed and determinism for the 95% of tests that don't need the real engine. Most teams want both: a small number of tests against real infra (see L06 for fault injection at this layer) and a larger, fast suite against a fake with the same documented merge rule reimplemented in test code as an oracle.

Step 2, Write the convergence test as bounded polling, not a sleep. The shape is: write, then poll the second replica on a short interval until either (a) the value matches, or (b) a timeout elapses, and fail explicitly and only in case (b). Crucially, record how long convergence actually took and assert against a generous ceiling, not the value you expect on a good day, the assertion is "converged within N seconds," not "converged in exactly the time I guessed."

Step 3, Separate "convergence when idle" from "conflict resolution under concurrent writes." These are different tests with different setups. Convergence tests write once and wait. Conflict tests fire two writes that are guaranteed to overlap in flight, using a barrier, a controllable clock, or directly constructing the two conflicting versions and feeding them to the merge function, and then assert the resolved value matches the documented rule, deterministically, every run.

Step 4, Test the resolution rule against its own edge cases, not just the happy case. Last write wins needs a tie break test (identical timestamps, what breaks the tie? node ID? Nothing, and it's nondeterministic, is that documented and acceptable?). Vector clocks need a genuine concurrent (unordered) pair and a genuine causal (ordered) pair, so you prove the system correctly detects "no relationship" vs. "B saw A." CRDT merges need commutativity and idempotency checked directly: and, because those two properties are the entire reason the CRDT is safe to use, and a subtle bug (e.g., a G Set implemented as an array instead of a set) can violate idempotency while every "normal" test still passes.

Step 5, Test session guarantees against the client's own session, deliberately reading from a replica that hasn't converged. Read your writes: write through the client, then immediately read, from a replica that is known (via test harness control) to be behind, and assert the client still sees its own write, because the session layer is supposed to route around or paper over that lag. Don't test this against a replica that's already caught up; that proves nothing. Force the lag, then prove the guarantee holds anyway. A minimal shape for this:

The pauseReplication call is the whole point: without forcing genuine staleness, a read your writes test can pass by accident because the background replication happened to finish before the read ran.

Step 6, Report the observed convergence window, don't just assert pass/fail. Log or emit (to test output, to a metrics sink, to a CI artifact) the actual observed convergence latency each run. This turns your test suite into a low grade continuous benchmark: if convergence time creeps from 40ms to 4 seconds over a month of commits, you want a paper trail, not just a suite that still barely passes under its generous timeout.

Produce the artifact.

Two companion tests. The first proves convergence with a bounded poll instead of a guessed sleep, and reports the empirically observed window. The second forces two genuinely concurrent conflicting writes and asserts the outcome matches the documented resolution rule.

A slower, fresh reader should be able to look at these two files and answer, without reading any other code: how do we know replication actually finishes (not just "probably finishes"), how long does it currently take, and what happens when two clients step on each other at the same instant. If any of those three questions can't be answered from the test file, the artifact isn't done yet.

Pitfalls.

The sleep that "usually works." The original example at the top of this lesson. It doesn't fail when convergence breaks, it fails (flakily) when convergence is merely slow, and passes silently when convergence never happens but the sleep happened to outlast some other delay in the harness. Bounded polling with an explicit timeout failure is the fix; there is no version of a fixed sleep that is acceptable here.

Sequential writes disguised as concurrent ones. is not a conflict test no matter how close the timestamps are, it's a same key overwrite test, and it will always pass trivially because there was never any real race. If your conflict test doesn't use a barrier, a controllable clock, or hand constructed versions fed directly to the merge function, you likely haven't tested conflict resolution at all.

Testing against a replica that already converged. A read your writes test that reads from a replica which happened to catch up before the read runs proves nothing, the guarantee wasn't exercised. You need the test harness to force staleness (hold node B's replication queue open, or point the session at a replica you control directly) so the assertion is actually meaningful.

Confusing "no observed conflict in N runs" with "no possible conflict." This is L01's sampling vs proof problem showing up locally: running the conflict test 100 times without a failure tells you the barrier forced race reliably reproduces the scenario you built, not that every interleaving the real system can produce is covered. Pair targeted conflict tests like these with soak/stress runs (L03) for broader interleaving coverage, and don't treat a green conflict resolution suite as a correctness proof by itself.

Merge functions that aren't actually commutative or idempotent. For CRDT based stores, skipping the direct and checks means you're relying on convergence tests to catch a violation indirectly, which they often won't, a G Set backed by an array with duplicates can look convergent in a two node happy path test and still be provably broken. Test the merge function's algebraic properties directly, not just its observable output in one scenario.

Timeout values chosen to make the test pass, not to reflect the system's actual SLA. If the store's design doc says "converges within 1s p99," the test timeout should be meaningfully larger than that (say 3 5x, to absorb CI jitter) but should still be a real ceiling tied to a real number, not "whatever number stopped the test from flaking on my laptop." A convergence test with no documented basis for its timeout is a coin flip with extra steps.

Ignoring session guarantees entirely because "the store is eventually consistent anyway." Teams often correctly test convergence and conflict resolution and then skip session guarantees, reasoning that "eventual consistency" already covers it. It doesn't, read your writes, monotonic reads, and monotonic writes are guarantees layered on top of eventual consistency by application code (sticky sessions, causal tokens), and that layering code is exactly the kind of thing that regresses silently when someone "simplifies" the routing logic.

Not reporting the observed convergence window anywhere durable. A convergence test that only asserts pass/fail throws away the most useful signal it produces, the actual latency. Without logging or emitting that number, a slow regression (40ms to 4s over months) hides inside a test that keeps passing right up until it doesn't.

Terms used.
Convergence, the guarantee that, absent new writes, all replicas eventually hold the same value for a given key. No fixed time bound is part of the model; a convergence test asserts that it happens within a chosen, generous test environment bound, not when it happens in production.
Bounded poll until converged, the replacement pattern for: check on a short interval, succeed as soon as the condition is met, and fail explicitly only after an explicit timeout elapses. The timeout is a real failure signal, not a magic wait.
Conflict resolution rule, the deterministic policy the store uses to pick a winner (or produce a merge) when two writes to the same key have no causal relationship: last write wins by timestamp, vector clock causality with app level merge on true concurrency, or CRDT semilattice merge. "Documented rule" means this policy is written down somewhere authoritative that the test can be checked against.
Genuine concurrency (in a test), two writes that are provably in flight simultaneously, forced via a sync barrier, controllable clock, or directly hand constructed conflicting versions, as opposed to two sequential awaited calls that merely have close timestamps.
Session guarantees, client session scoped consistency properties layered on an eventually consistent store: read your writes (a client sees its own prior write), monotonic reads (a client's successive reads never go backward in time), monotonic writes (a client's writes apply in the order it issued them). Implemented via sticky routing, session tokens, or causal metadata, and testable by deliberately reading from a replica known to be lagging.
CRDT algebraic properties, commutativity  and idempotency, the two properties that make conflict free replicated data types safe to merge in any order and any number of times; testable directly against the merge function, independent of any particular replication scenario.
Empirically observed convergence window, the actual measured elapsed time from write to observed convergence in a test run, logged or emitted as a metric so that convergence latency regressions are visible over time, not just at the moment a fixed timeout finally trips.

Going deeper.
This lesson is the "does the guarantee hold under one manufactured scenario" layer. For the deeper question, "does the guarantee hold under every interleaving a real fault schedule could produce", see L09 Verifying the Guarantee, which checks recorded operation histories against a named consistency model instead of asserting one scripted outcome.
For forcing the underlying network conditions (partitions, latency, dropped acks between replicas) that make convergence and conflict scenarios realistic rather than purely logical, see L06 Simulating the Network.
For the concurrency primitive side of "force the bad interleaving on purpose" that this lesson's barrier based conflict test borrows from, see L03 Provoking Races on Purpose.
For controlling the clock directly when your resolution rule is timestamp based (rather than hand passing timestamps into the fake, as in this lesson's artifact), see L02 Controlling Time.
If your "two replicas" are actually message queue consumers and the ordering guarantee is delivery order rather than replica convergence, that's a different test shape, see L04 Message Ordering and Delivery Semantics.
For running the exact same convergence/conflict scenario against the real distributed system with a seeded, reproducible fault schedule instead of a fake, see L08 Deterministic Simulation Testing.
Background reading on the distributed systems theory behind these guarantees (CAP, PACELC, vector clocks, CRDTs) lives in./distributed systems/ index.md.
For how flaky by design tests like these should be gated, quarantined, and replayed in CI rather than treated as ordinary deterministic tests, see L10 The Architect and./testing in ci/ index.md.


Part 10. Network Fault Injection.

L06, Simulating the Network: Partitions, Latency, and Partial Failure in CI.

Intuition.

Your retry loop looks correct on the whiteboard. Your circuit breaker config has the right numbers. Your unit tests are green. None of that tells you what happens the first time a real request is halfway out the door when the network stops answering, because in a unit test, "the network" is a mock that returns instantly, either with a canned success or a canned exception. It never makes you wait. It never accepts a connection and then goes silent. It never partitions two things that are each individually healthy.

Production chaos engineering (Chaos Monkey, Gremlin, Chaos Mesh, game days) answers the question "does our system survive this failure class" by actually causing the failure class in a real environment, with real traffic, with an on call engineer holding an abort button. That's the right tool for validating unknown unknowns in your live topology, but it's the wrong tool for the question you actually want answered on every single pull request: "did this diff break the documented resilience contract of this one client?" You don't want to page someone to find out your new deploy accidentally removed the timeout. You want a test that fails in CI in nine seconds.

The bridge between "my code has a try/catch around a fetch call" and "my code provably survives a partition" is a fault injecting proxy: a small, controllable relay you put between your code under test and a real dependency, so you can lie to your code about the network on command, inject latency mid request, black hole a connection, sever a link entirely, while the dependency on the other side stays real. This lesson is about building that proxy into your integration tests, asserting on the behavior contract it's supposed to prove (timeout fires, retries stop, breaker opens, breaker recovers), and being precise about why that is not the same activity as chaos engineering in production, even though the two rhyme.

What's actually happening.

Not all "the network is bad" is the same failure, and treating it as one undifferentiated blob is the single biggest reason these tests under cover reality. There are at least four distinct shapes:
Full outage / connection refused, nothing is listening on the other end. connect fails immediately. Cheap to detect, cheap to test, and the one almost everyone already covers by "just stop the docker container."
Degraded network, added latency, jitter, packet loss. The peer is alive and will eventually answer, but slower or less reliably than your SLA assumes. This is where timeout tuning and retry vs give up decisions actually live.
Partition / black hole, the connection is accepted (TCP handshake succeeds) but no data ever comes back, or a link between two otherwise healthy nodes is severed while each side is independently fine. This is materially different from "connection refused": your client thinks it's talking to something, so only a read/deadline timeout, not a connect timeout, will save you. It is also the closest analog to what a real network partition looks like: an ELB with a dead target still in rotation, a firewall silently dropping packets, a follower that can reach clients but not its leader.
Corruption / partial response, TCP resets mid stream, truncated bodies, a 200 with a malformed payload, a load balancer's own 502 injected mid response. This lives one layer up from raw sockets and needs an HTTP aware tool, not just a kernel level one.

A mocked HTTP client can trivially fake the first and last of these ("throw an exception," "return garbage") but structurally cannot fake the middle two, because mocks resolve synchronously in test time, they don't model when a byte arrives relative to your deadline, and they don't hold a real socket open while your code's actual timer races it. If your resilience code's job is to notice "this took too long" or "this peer looks partitioned but not dead," you need a component on the other end of a real socket that can be told to behave that way and then actually does it, in real time, under your code's real I/O stack.

That component is the fault injecting proxy. It sits in front of a real dependency, a real Postgres, a real downstream HTTP service, a real Redis, whatever you'd normally run in a docker compose file or via testcontainers, so protocol behavior (serialization, connection pooling, TLS handshakes, HTTP semantics) stays authentic. Only the transport path between your client and that dependency gets corrupted, and only for the duration and shape you script. Common tools: Toxiproxy (Shopify's purpose built fault proxy, HTTP controlled, the one used in the artifact below), Pumba (Docker network level fault injection), tc/netem (Linux kernel level latency/loss, no HTTP awareness), mitmproxy (HTTP aware, scriptable, good for corrupted response cases), or a hand rolled TCP proxy for the simplest cases.

A split brain integration test is the sharper version of this idea applied to topology rather than a single link: instead of taking the whole dependency down, you sever one specific link while everything else stays reachable. For example: your service can still reach a database replica and can still reach clients, but its link to the primary (or to a leader election arbiter, or to a peer in a cluster) is cut. Both sides of the cut are alive; each may independently believe it's healthy, or worse, each may believe it's the primary. This is the case that "just stop the container" never exercises, and it's the case that actually produces double writes, stale read served as fresh, and dueling leaders in production. If your only fault injection story is "kill the dependency," you have tested total unavailability and nothing about partial, asymmetric unavailability, which is the more common and more dangerous shape in practice.

Picking a tool is mostly about which layer the fault needs to live at:

Toxiproxy is the default recommendation for this lesson's artifact because it's HTTP controlled (scriptable from the test itself, no shelling out), fast to reset between tests, and language agnostic, the client under test never knows it's talking to a proxy instead of the real thing.

The workflow.
Name the contract before you touch a proxy. What is the caller supposed to do under fault? Concretely: timeout after 2s; retry up to 3 times with jittered exponential backoff; open the circuit after 5 consecutive failures (or a 50% error rate over a 10 call window); on open circuit, fail fast without touching the network; on cooldown expiry, half open and probe. If this contract isn't written down anywhere, this test is the thing that forces you to write it down, that's a feature, not scope creep.

The three state breaker lifecycle the contract in step 1 names, this is what the test in this lesson's artifact asserts transitions through.
Stand up the real dependency, disposable and local, a docker compose service scoped to the CI job, or testcontainers. Never a shared or production adjacent instance; see Pitfall 8.
Put the fault injecting proxy in front of it, and point the code under test at the proxy's address instead of the dependency's real address. This is the only seam you need: your client's configured endpoint, nothing else. If your client hardcodes an endpoint or can't be pointed at an alternate host in tests, that's the actual prerequisite this technique exposes (see L10).
Script a fault timeline against the proxy's control API, not against your code. Toxiproxy exposes an HTTP API for adding/removing named "toxics" (latency, timeout/black hole, bandwidth, slicer, reset). You add a toxic, drive calls, remove it, add the next one, building up a timeline: healthy becomes degraded becomes partitioned becomes healed.
Drive real calls into that timeline and assert on observable, caller facing behavior, not on the proxy's internal state. Did the timeout fire around the configured deadline (not 3x it)? Did retry count stop at the configured max? Did the breaker transition to OPEN, and once open, did further calls fail in microseconds without touching the network at all? Did it recover once the partition healed?
Assert on your own telemetry, not proxy internals: returned error type/message, elapsed time envelope, breaker state transition events, retry count counters/logs. The proxy is scaffolding; the thing under test is your resilience code, and the assertions should read that way.
Be explicit about which clock is real. The partition itself has to run in wall clock time, the proxy is holding a live socket open or asleep for real, and there's no virtual clock trick that fakes a TCP stack. But the backoff/TTL math your client uses to decide when to retry can still be built on an injectable clock (L02) if you want faster, deterministic assertions on backoff spacing specifically. Don't conflate the two: virtualizing the retry scheduler's clock doesn't virtualize the network, and this lesson is about the network. If you want to virtualize the network itself too, that's the deterministic simulation rung (L08), not this one.

Produce the artifact.

Setup: a docker compose stack with Toxiproxy in front of a real, and an OrdersClient configured with a 2s timeout, 3 retries with jittered backoff, and a circuit breaker (5 consecutive failures becomes open, 10s cooldown becomes half open).

Test, in TypeScript, talking to Toxiproxy's HTTP control API directly so the test file has no hidden client library magic:

Split brain variant. Run two proxies: one in front of the primary DB, one in front of a read replica. Cut only the primary link while the replica link and the client facing link both stay healthy:

Then assert the app does one of two acceptable things, never a third: it fails over to serving reads from the replica in an explicitly degraded/read only mode (with that mode visible in its telemetry), or it fails closed with a specific, typed error. What it must never do is silently accept a write as if it reached the primary when it didn't, and it must never let two nodes both believe they hold the primary role at once. The assertion that matters here isn't "did a request succeed", it's "did the system ever produce a response that implied a guarantee it couldn't back up."

The threshold values in a breaker config (5 consecutive failures, 10s cooldown) aren't arbitrary, and this test is where you should be tuning them, not guessing them at design time. Too sensitive and a single degraded latency blip trips the breaker and stops sending traffic to a dependency that was actually fine; too lax and the breaker never opens during a real partition, so every caller keeps queuing requests against a timeout instead of failing fast. Run the same test with the threshold at 3, 5, and 10 failures against both the black hole and the intermittent loss fault shapes from the table above, and let the results, not intuition, pick the number that ships.

CI layer fault injection vs. production chaos engineering, why these are not the same activity. Both inject real faults and both are legitimate, but they answer different questions at different points in the lifecycle, and conflating them leads teams to skip one thinking the other covers it. CI layer fault injection is hermetic: one dependency, one proxy, no real traffic, no blast radius, run on every pull request against a pre declared contract ("this client must open its breaker within 5 failures and must not retry more than 3 times"), its job is to catch a regression before merge, and it can be exhaustive about the fault shapes it checks because nothing real is at risk. Production chaos engineering is exploratory: real infrastructure, real traffic, unfamiliar interactions between services that were never tested together, requires blast radius limits, an abort mechanism, and usually a human watching, its job is to surface the failure modes nobody hypothesized, in the topology as it actually exists today, not as a docker compose file models it. A green CI fault injection suite does not mean your system survives a real AZ outage; a successful chaos game day does not mean the next PR won't quietly remove the timeout that made that game day pass. They're complementary rungs of the same ladder, CI layer tests are cheap, fast, deterministic per fault, and enforce a contract; chaos engineering is expensive, exploratory, and finds the contract you forgot to write.

Pitfalls.
Mocking the transport instead of proxying a real one. A mock that throws after a proves your test harness works, not that your actual HTTP client's deadline/AbortController wiring is connected to anything real. If the mock and the real client diverge (e.g., someone bypasses the shared client and calls fetch directly somewhere), this test will never catch it.
Only testing connection refused, never the black hole. "Stop the container" is the easy 20% of coverage. Accept then silence is the common production shape (dead target still in an LB pool, silent firewall drop, a hung peer) and it's the one that actually exercises your read timeout, not just your connect timeout. If your test suite never opens a socket that never answers, you don't know your read deadline works.
Conflating flaky by design with flaky by accident. These tests hold real sockets open for real seconds, they are inherently slower and higher variance than unit tests. Without an explicit stability policy (a separate CI stage, seed/run logging, quarantine rules) they get labeled "flaky, just skip it" by the next engineer who hits a slow CI run, and the coverage silently rots. This class is probabilistic by design; treat it accordingly (see L10).
Leaking a toxic across tests. A test that adds a black hole toxic and fails its assertion before reaching a cleanup step will poison every test that runs after it. Always heal in afterEach/afterAll with a finally equivalent, and prefer one proxy instance per test file/worker over a shared global one.
Transport only fault injection when the real failure is HTTP shaped. and raw TCP proxies can delay or drop packets but can't hand back a 200 with a truncated JSON body, a mid stream 502 from an intermediate load balancer, or a header on a 503. Those need an HTTP aware tool (mitmproxy, or Toxiproxy toxics operating at the stream level with response mangling), don't assume kernel level fault injection covers application level corruption.
Breaker thresholds validated only against a clean, total outage. A pure consecutive failure breaker will never open against 40% intermittent packet loss, because every few failures an intervening success resets the streak, even though sustained 40% loss is often operationally worse than a clean outage. Test both fault shapes (total black hole and intermittent loss) against the same breaker config; a breaker that passes one and fails the other has a real bug, not a flaky test.
Asserting "eventually succeeds" and missing a retry storm. If the only assertion is that the call eventually returns data, you can pass this test while still shipping a client whose retries synchronize and hammer the dependency the instant a partition heals, every instance retrying in lockstep. Assert retry count explicitly, and if backoff is jittered, assert the jitter actually spreads attempts rather than trusting it by construction.
Running this against a shared or production adjacent dependency "because it's easier." The moment the dependency behind the proxy isn't disposable, this stops being a hermetic CI test and becomes an unannounced chaos experiment with a real blast radius. The dependency must be local and ephemeral, testcontainers or a compose service scoped to the job, full stop.
Not waiting for the proxy itself to be ready. If Toxiproxy (or any fault injecting layer) isn't up and healthy before the first assertion runs, you get a flaky "circuit opened" result that has nothing to do with your resilience code and everything to do with test infrastructure race conditions. Poll the proxy's own health/control endpoint before the test body starts.
Racing the toxic against the in flight request. Adding or removing a toxic is itself an async control plane call; if you fire it and immediately start the next request without confirming it applied, some CI runs will catch the fault and some won't, producing a test that's flaky for a reason that has nothing to do with either the proxy or your code. Await the toxic management call, and where the proxy supports it, confirm the toxic is listed before proceeding, don't just fire and forget.

Terms used.
network fault injection in tests / network fault injection in ci, deliberately corrupting the transport (latency, drops, partitions, corruption) between a code under test and a real dependency, at the integration test layer, in order to verify a specific pre declared resilience contract on every change, rather than exploring unknown failure modes in a live system.
fault injecting proxy, a controllable relay (Toxiproxy, mitmproxy, a hand rolled TCP proxy) placed between the client under test and a real dependency; it corrupts only the transport path on command while leaving the dependency's real protocol behavior intact, so the test proves the client's resilience code, not a fake.
split brain integration test, a fault injection test that severs one specific link in a topology (e.g., service to primary) while every other link stays healthy, distinguishing "one side thinks it's fine but is cut off" from total unavailability; it's the shape that actually produces dual writes and dueling leaders if handled wrong.
chaos vs ci fault injection, the distinction between exploratory, real traffic, real blast radius fault injection in production (chaos engineering, game days) and hermetic, deterministic, contract asserting fault injection at the CI/integration layer; both are legitimate and complementary, neither substitutes for the other.
black hole / partition, a connection that is accepted (or a link that looks up) but never produces a response, distinct from connection refused; requires a read/deadline timeout to detect, not a connect timeout.
circuit breaker states (closed / open / half open), closed: calls flow normally; open: calls fail fast without touching the network, entered after a failure count or error rate threshold; half open: a probe call is allowed through after a cooldown to test recovery.

Going deeper., a fault injection test passing once is one sample of one scripted fault timeline, not proof the client survives every timing of that fault; run it more than once, and vary the timing., the tension called out in step 7: the partition itself needs wall clock time on a real socket, but the backoff/TTL math around it can still run on an injectable clock for faster, deterministic assertions on spacing., a different fault axis (thread/goroutine interleaving) attacking the same underlying problem: production only bugs that a single lucky timing unit test run will never surface., split brain fault injection is where "testing eventual consistency" and "testing partition tolerance" overlap; a partition is often the trigger that makes convergence and conflict resolution logic actually run., applies this same proxy technique to long lived connections (WebSockets/SSE), where the interesting assertions shift to reconnection and backpressure rather than a single request's timeout., the fuller version of this idea: instead of hand scripting one fault timeline against one real socket, run the whole system against a seeded, simulated network substrate so every fault schedule is reproducible bit for bit., once you're injecting partitions, the next question is whether the history of operations recorded under that fault schedule actually satisfies the consistency model you claim to offer., the org wide precondition that makes step 3 ("point the client at the proxy") a one line config change instead of a refactor: injectable endpoints/clients as the default, not a retrofit., background on partition models and the CAP adjacent tradeoffs this lesson tests against., where production chaos engineering, game days, and blast radius controls are covered in full., stability gates, quarantine policy, and CI stage separation for tests that are legitimately slower and higher variance by design., how this fault injecting proxy pattern fits alongside testcontainers and other real dependency integration test setups., protocol level detail behind the reconnection/backpressure scenarios extended in L07., techniques for diagnosing which of the four fault shapes (outage, degraded, partition, corruption) actually caused a given production incident, to decide which one to add a test for next.


Part 11. Realtime Streaming Testing.

L07, Testing Realtime and Streaming Systems: Reconnection, Backpressure, Fan out.

Intuition.

Everything in L01 through L06 was building toward this. You learned that a green test is one sample from an interleaving space (L01), that you need to control time instead of sleeping through it (L02), that races have to be provoked on purpose (L03), that delivery is reorder/duplicate/drop until proven otherwise (L04), and that convergence needs bounded polling, not hope (L05). Realtime and streaming systems, chat apps, live dashboards, collaborative editors, trading feeds, multiplayer games, are the domain where all of that lands at once, on a long lived connection, with a human staring at the screen waiting for the next update.

The thing that makes realtime testing distinct from "just another async test" is duration and state. An HTTP request response test lives for milliseconds and has no memory. A WebSocket or SSE connection lives for minutes or hours, accumulates server side state (a subscription, a cursor position, a "last seen sequence number"), and can die and come back at any point in that lifetime. Testing it well means testing three separate failure axes that a request/response test never has to think about:
Lifecycle, connect, subscribe, disconnect, reconnect, resume. Did the client pick up exactly where it left off, with nothing lost and nothing replayed twice?
Flow control, what happens when the producer is faster than one particular consumer? Does the system apply backpressure, drop messages, buffer unboundedly (memory leak), or kill the slow client?
Fan out, when the same event stream is broadcast to N clients, does every client see events for a given key in the same relative order, even though the clients themselves are running at different speeds and on different threads/processes?

None of these are solved by "it worked when I clicked around in the browser for two minutes." They're solved by writing a test harness that can simulate many clients, kill and resurrect connections on command, throttle one consumer deliberately, and then assert precise invariants about what each client saw.

What's actually happening.

A realtime feature usually has this shape, regardless of transport:
Producer: something emits events keyed by an entity (a chat room, a document, a stock symbol, a user).
Fan out layer: a pub/sub component (Redis pub/sub, a WebSocket hub, Kafka consumer groups, a Postgres LISTEN/NOTIFY bridge) that routes each event to every subscribed connection.
Per connection buffer: an outbound queue between "event is ready to send" and "bytes are on the wire," because the network write is not instantaneous and the client's TCP receive window is finite.
Client: holds a cursor (last sequence number / offset / timestamp seen) so it can ask "resume from here" after a disconnect.

Three things go wrong in this pipeline that request/response testing never exercises:

1. The resume point is a shared contract, and it's easy to get off by one. The client says "I last saw sequence 41142." Does the server resend from 41142 (duplicate) or from 41143 (correct) or does it treat "resume from 41142" as "resume from the next checkpoint after 41142" (gap)? This is a boundary condition exactly like an array index bug, except it only shows up when a connection actually drops mid stream, which manual testing rarely reproduces on purpose.

2. Backpressure has four possible policies, and most systems pick one by accident rather than by design. When the per connection outbound buffer fills up because a client's reads are slower than the producer's writes, the system must choose:
Block the producer (fine for one slow consumer, catastrophic for fan out, one slow client stalls everyone if the hub is single threaded and not careful).
Drop the oldest buffered messages (client silently misses history; fine for a "latest price" ticker, disastrous for a chat log).
Drop new messages (client stalls further behind, catches up eventually, fine if messages are idempotent/replayable).
Disconnect the slow client (forces a resume/backfill cycle, turns backpressure into the reconnection problem).

If nobody chose deliberately, the actual behavior is whatever the underlying library defaults to, and that default is almost never documented or tested.

3. Fan out ordering is per key, not global, and conflating the two produces false failures or false confidence. "All clients see messages in the same order" is too strong a claim for most systems, global total order across unrelated keys (chat room A vs. chat room B) usually isn't guaranteed and usually doesn't need to be. What must hold is per key ordering: every client subscribed to room A sees room A's messages in the same relative order as every other client subscribed to room A. Testing "all clients agree on everything" will either be unnecessarily strict (chasing a guarantee the system never made) or, worse, miss the actual bug because a global order assertion can pass by accident while per key order is violated by a producer that fans out across multiple worker threads.

This lesson is the applied capstone: you're not learning a new primitive, you're learning to assemble a multi client, fault injecting, time controlled harness around a live ish server and assert on what each simulated client actually received.

The workflow.
Pick (or build) a harness that runs the real server code with fake transport. You want the actual connection handling logic, sequence tracking, and buffer code under test, not a reimplementation of it. Two common shapes:
In process harness: instantiate the server's hub/broker object directly in the test process, and connect "clients" that are just objects implementing the same interface a real socket would (an in memory duplex stream, or a fake WebSocket that records what was sent to it). This is fast and deterministic, prefer it by default.
Real socket harness: spin up the actual server on a local port and connect real WebocketClient/EventSource instances from the test. This is slower and less deterministic but catches serialization/protocol framing bugs the in process harness can't. Use it as a smaller, second tier suite (integration layer, see L06).
Give every simulated client a controllable identity: a cursor, a speed, and a kill switch. A minimal client double looks like:

The point of pause/resume isn't to simulate a UI pause, it's to simulate a consumer whose network read loop or event loop turn is slow, without actually needing a slow network. That's controllable time thinking applied to throughput instead of to clocks: you're making "slowness" a variable you can flip on and off deterministically instead of something you wait for.

The resume from cursor protocol: messages published while the client is offline are replayed on reconnect, in order, with no gap and no duplicate.
Drive a disconnect/reconnect mid stream and assert the resume window precisely. Don't just assert "client eventually catches up", assert the exact set and order of messages relative to the drop point:

Run this three ways to cover the real bug surface: drop between two publishes (clean boundary), drop during delivery of a batch (the hardest case, did the in flight batch get partially applied?), and drop before any message was ever sent (cursor is null, does resume from null correctly mean "from the beginning" or does it crash?).
Force the backpressure path with a genuinely slow consumer and assert the chosen policy, not just "it didn't crash." Pick one client, pause it, flood the producer past the buffer's high water mark, and check the documented policy actually fires:

Then write the sibling test for whatever policy you actually run in production, if it's "drop oldest," assert the buffer contains only the newest N messages and that the client's next delivery has a detectable gap it can react to (not a silent loss it can't detect). The failure mode worth naming here: silent data loss that the client has no way to distinguish from "nothing happened." If your protocol doesn't put a monotonic sequence number on every message, a dropped oldest policy is invisible to the client and untestable from the outside, that's a design bug this test will surface long before backpressure testing does.
Stand up N fan out clients on the same key plus a decoy key, and assert per key order under concurrent, differently paced consumption. This is where the multi client harness earns its keep:

The decoy key is not decoration, it's there to catch a hub that accidentally serializes all publishes through one global lock or queue and therefore only looks ordered because nothing else is happening concurrently. Real fan out bugs hide behind single key tests that never exercise cross key concurrency.
Combine axes in at least one soak/stress pass. Individually green lifecycle, backpressure, and fan out tests can still miss the bug that only appears when a client reconnects while another client is being throttled while a third joins fan out late. Borrow L03's stress run discipline: run a scenario generator that randomly interleaves connect/disconnect/pause/resume/publish across many simulated clients for a few thousand iterations with a fixed seed, and assert the invariants (no loss, no duplication, per key order, no unbounded memory growth) hold every time. Treat any failure as a seed to replay and shrink, exactly as in L01/L03.

Produce the artifact.

Build a test suite for a chat room feature (works equally for a live dashboard) with:
SimClient / SimHub test doubles (in process, fake transport, deterministic).
pollUntil/waitFor style bounded polling helper (from L05) instead of raw sleeps.
Test 1, lifecycle/reconnect: client connects, receives messages, disconnects mid stream, server keeps publishing while it's offline, client reconnects with resumeFrom, asserts the exact sequence received has no gap and no duplicate. Include the null cursor (first connection) and mid batch drop variants as separate cases.
Test 2, backpressure: one client paused/throttled, producer flooded past the buffer threshold, assert the configured policy (block / drop oldest / drop newest / disconnect) actually happened and that a fast sibling client was unaffected. Assert the client can detect any loss via sequence gap, not just that the system didn't crash.
Test 3, fan out ordering: N clients on the same key plus at least one decoy key with interleaved publishes and staggered pacing (some clients paused/resumed mid run); assert every same key client's received order is identical, and that the decoy key's presence didn't perturb it.
Test 4 (stretch), a seeded randomized soak test that interleaves connects/disconnects/pauses/publishes across 10 clients for 1000 steps and asserts the same three invariants (no loss, no dup, per key order) hold on every run; log the seed on failure so it's reproducible per L01/L03.

Keep the harness transport agnostic (fake in process pub/sub) as the primary suite; optionally add one real WebSocket smoke test per L06's integration layer to catch protocol/framing issues the fake transport can't.

Pitfalls.
Testing only the happy reconnect, not the boundary. "Client disconnects, reconnects, gets new messages" passes trivially and proves nothing about the resume point contract. The bug lives at the boundary: the message published in the exact instant of the drop, the message published while offline, and the very first message after resumeFrom, test all three explicitly.
Silent data loss with no sequence numbers. If your wire protocol has no monotonic identifier per message per key, you cannot write a loss detection test, and neither can your production client. Fix the protocol before you fix the test.
Asserting global order instead of per key order. A test that expects all clients to agree on the interleaving of unrelated rooms/keys will be flaky against a correct system (no such guarantee exists) or, worse, will pass against a broken per key ordering system because it happened to only observe one key at a time. Always add a decoy/second key to your fan out tests.
Backpressure tests that only check "no crash." A policy that silently drops messages without the client noticing is a passing test and a production incident. Assert the client observable contract (gap detection, disconnect event, or blocked producer), not just process survival.
Using real timers/real sockets for the whole suite. A suite of real WebSocket, real setTimeout tests for every scenario in this lesson will be slow and flaky and will retrain the team to increase timeouts instead of fixing bugs. Keep the bulk of the suite in process and time controlled (L02); reserve a thin layer of real socket tests for protocol level smoke coverage.
One client per test. Reconnection bugs and backpressure bugs are usually fine in isolation and only appear with a second client sharing the same hub/broker resource (lock contention, shared buffer, single dispatch loop). If your suite never runs 2+ concurrent clients, it isn't testing the fan out layer at all, it's testing a degenerate single subscriber path.
No stress/soak pass at all. Deterministic single scenario tests catch the bugs you thought of. The bug that ships to production is usually the interleaving nobody thought to write by hand, reconnect racing with a policy triggered disconnect racing with a late joining fan out client. A seeded randomized soak run (mirroring L03's race provocation discipline) is what catches that class before a user does.
Forgetting memory/buffer growth assertions. A backpressure policy of "buffer until the client catches up" without a cap is a slow motion OOM. If you test backpressure at all, assert the buffer size has an upper bound, not just that messages eventually arrive.

Terms used.
realtime connection lifecycle testing: The umbrella practice this lesson teaches, simulating multiple streaming clients to exercise reconnection/resume, backpressure under a slow consumer, and fan out ordering, as a deliberate test category distinct from request/response testing.
reconnection resume testing: Verifying that a client which disconnects and reconnects mid stream resumes from the correct point, no gap (lost messages), no overlap (duplicates), including edge cases like dropping mid batch or reconnecting with no prior cursor.
backpressure testing: Deliberately slowing one consumer relative to the producer to force the system's flow control policy (block, drop oldest, drop newest, or disconnect) to trigger, then asserting that policy's client observable contract holds and that other consumers are unaffected.
multi client ordering test: Running several simulated clients subscribed to the same key (plus a decoy on a different key) with staggered pacing, and asserting every same key client observed messages in identical relative order, testing per key ordering, not a false global order guarantee.
sampling vs proof (L01): a passing realtime test with 5 clients and one interleaving is still one sample; the soak/stress pass in step 6 is what pushes coverage further, per L01.
controllable time (L02): applied here to buffer/consumption speed (pause/resume) as well as clocks, making "slow" a deterministic toggle instead of a real wait.
race provocation (L03): the seeded randomized soak test that interleaves connect/disconnect/pause/publish is race provocation applied to the connection lifecycle domain.
delivery semantics under test (L04): the sequence number/no gap/no duplicate assertions in the reconnection tests are delivery semantics under test applied to a live connection instead of a queue consumer.
convergence testing (L05): is the same bounded poll pattern from L05, applied to "has this client caught up" instead of "has this replica converged."

Going deeper./websockets/ index.md, protocol level detail on WebSocket/SSE framing, ping/pong keepalive, and close code semantics that the real socket smoke layer (step 1's second tier) needs to account for./message queues/ index.md, if your fan out layer is backed by a real broker (Kafka, Redis Streams, NATS) rather than an in process hub, its consumer group and partition key semantics are what actually determine your per key ordering guarantee, read this before assuming "per key order" is free./concurrency/ index.md, the shared buffer/single dispatch loop bugs that only show up with 2+ concurrent clients (see Pitfalls) are concurrency bugs; L03's race provocation techniques apply directly to the hub/broker's internals, not just to the test harness./L04 message ordering delivery.md, the sequence number and idempotent consumer patterns this lesson's reconnection tests depend on are specified in depth there./L05 eventual consistency.md, the pollUntil convergence polling pattern used throughout this lesson's assertions is taught there in full./L06 network fault injection.md, for the real socket smoke test tier, combine it with a fault injecting proxy (kill the TCP connection, not just the application level disconnect) to catch bugs the in process harness's clean disconnect call can't reach./L08 deterministic simulation testing.md, the natural next step if step 6's seeded soak test isn't enough: running the entire hub/broker against a simulated network substrate for bit for bit reproducible fault scenarios./sre reliability engineering/ index.md, production chaos engineering and the backpressure policy decision (which of the four options to pick) are operational/reliability decisions this lesson assumes were already made; that guide covers making them.


Part 12. Deterministic Simulation Testing.

L08, Deterministic Simulation Testing: Replacing the World With a Seed.

One seed, one universe: run the whole system against a simulated clock, network, and disk driven by a single PRNG, so cluster behavior under faults is bit for bit reproducible and exhaustively fuzzable instead of accidentally sampled.

Intuition.

Every lesson before this one attacked one axis of nondeterminism with a purpose built fake: L02 fakes the clock, L04 fakes the broker, L06 fakes the network, L07 fakes a fleet of realtime clients. Each is real progress, but each is also its own bespoke harness, testing its own slice of the system, with its own idea of what "replay this failure" means. Stitch enough of these together and you still can't answer the question that actually matters for a stateful, safety critical core: "under this exact combination of a slow disk, a partitioned link, and a client retry storm, does the replication protocol ever lose an acknowledged write?" That question spans every axis at once, and no single purpose fake covers the intersection.

Deterministic simulation testing (DST) is the answer FoundationDB and TigerBeetle converged on independently: instead of building N fakes for N nondeterminism sources, build one simulated universe, clock, network, and disk all driven by a single seeded PRNG, and run your actual production code inside it, with only the I/O boundary swapped out. Every "random" decision the universe makes (when a message arrives, whether it's dropped, when a disk write tears, when a node crashes) is a deterministic function of the seed. Run seed twice and you get the identical execution, down to the byte, every time.

That one property changes the economics of testing completely. A bug the simulator finds isn't a flaky report you shrug off, it's a seed number. reproduces it on demand, forever, on any machine, without a debugger attached, without a race detector slowing things down, without praying the timing lines up again. And because simulated time is free, a simulated cluster day can execute in milliseconds of wall clock time, since nothing actually sleeps or waits on a real network, you can run tens of thousands of simulated cluster years overnight in CI, searching the interleaving space named back in L01 instead of hoping a stray production incident samples it for you. FoundationDB famously ran years of simulated cluster time before their first production deployment and credits the technique with the multi year stretch where no simulator missed data corrupting bug reached production. TigerBeetle builds the same idea into its core development loop with a simulator nicknamed "the VOPR" (a wink at WarGames' WOPR), fuzzing millions of simulated transaction hours per CI run.

The trade is real: DST is the most expensive technique in this guide to build, because it requires the production code itself to be written so every real world touchpoint is swappable. It is not a drop in test helper you add to an existing service in an afternoon. It is a capstone investment you make for the one or two components in your system where correctness under faults is the whole point, a replicated log, a consensus core, a storage engine, not something you reach for by default.

What's actually happening.

Single threaded simulated time, not "faster real concurrency." The core trick is to stop using real threads, real sockets, and a real clock altogether, and instead run the entire simulated cluster, every node, every actor, as cooperatively scheduled tasks inside one single threaded event loop. "Concurrency" becomes an illusion the scheduler produces on purpose: at each step, the scheduler consults the PRNG to decide which of the currently runnable tasks executes next. Because there is exactly one real thread and every scheduling decision is a PRNG draw, the entire execution, task order, timing, faults, is a pure function of the seed. This is a discrete event simulation (DES): a priority queue of pairs, where "now" is whatever the earliest queued event says it is, not a read.

The three substrates. Everything the production code would normally do to touch the outside world gets redirected through an injectable interface with two implementations, a one that wraps the OS, and a one the harness controls:

The point of building all three together, instead of one at a time as earlier lessons do, is that real production bugs live in the intersection, a message that arrives late because of simulated network delay, exactly overlapping a disk write that tears because of a simulated crash. Single axis fakes structurally can't produce that intersection; only a shared substrate driven by one clock can.

Seeded fault injection. The PRNG isn't only choosing scheduling order and network jitter, the same draws decide the fault schedule: which node crashes and when, which link partitions and for how long, which disk write is torn, which message is dropped versus merely delayed. FoundationDB calls the code level hooks that expose rare paths to this fault injector BUGGIFY, a macro sprinkled through the real codebase that says, in effect, "when running under simulation, let the PRNG decide whether to take the unlikely branch here (retry, timeout, buffer full) instead of only the common one." This is what makes DST fuzzing rather than a fixed fault scenario: you aren't hand writing "test partition A B for 3 seconds," you are handing the PRNG a budget of chaos and letting it compose fault combinations no human would have thought to script.

Replay from seed. When an invariant checker (see below) fires during a run, the harness's entire output is one number: the seed. Because nothing in the simulated path reads real wall clock time, real OS randomness, or performs real I/O, is a pure function, same seed in, byte identical execution out, every time, on every machine. This converts "a bug we can't reliably repro" into "a one line CI failure with a rerun command attached," and it's the property that separates DST from ordinary chaos testing (L06): a chaos engineering fault injection against a live staging cluster produces a story, DST produces a replayable input.

Scale through cheapness, a search over the interleaving space. Because simulated time costs nothing, a nightly CI job can execute a huge seed range, 10,000, 100,000 runs, each one a different composition of scheduling order, network fault, and disk fault, each completing in milliseconds because no run actually waits on a timer or a socket. This is literally the interleaving space search that L01 says a single green test can't perform on its own: DST doesn't eliminate sampling, it makes sampling cheap enough to be exhaustive in practice over the fault dimension, and gives you the specific sample (the seed) the moment it finds a violation.

Where DST sits relative to the rest of this guide:

The workflow.
Pick one component with real, statable invariants, not "the app," a specific subsystem where "this must never happen" is a sentence you can write down (a replicated log, a lease manager, a storage engine's crash recovery path). DST is not worth building for a component whose worst failure mode is "user sees a spinner."
Inventory every real world touchpoint the component's code makes: every, every socket read/write, every disk write/fsync, every rand/UUID call. This list becomes your substrate interface surface, anything not on the list is a leak you'll have to find later (see Pitfalls).
Define injectable interfaces (Clock, Network, Disk, Random) and implement (thin wrappers over the OS) and (driven by the shared PRNG and event queue) for each. The production binary should compile in either mode from the same business logic, that's the non negotiable design constraint DST imposes on the code, not just the tests (foreshadows L10's testability by construction).
Build the single threaded deterministic scheduler: one PRNG, seeded once; one event queue; a loop that pops the earliest event, executes it, and lets that execution enqueue more events. Nothing outside this loop may read time or randomness.
Write invariant checkers as always on assertions, run after every event (not just at test teardown), e.g., "no two nodes ever accept different values for the same log index," "no client acknowledged write is ever unrecoverable after a single node crash." These are the safety properties the whole exercise exists to defend.
Build the seeded fault injector as draws from the same PRNG: per event odds of message delay/drop/duplicate/reorder, per write odds of a torn write, per tick odds of a node crash and restart. Tune the odds so faults are rare enough to resemble reality but common enough to actually get exercised across a seed sweep.
Run a seed range in CI (start with hundreds, grow to tens of thousands once the harness is trusted), fail fast and loud with the exact seed the instant an invariant checker fires.
On failure, replay the seed locally, step through the deterministic event log, and root cause with full reproducibility, no debugger heisenbug risk, because observing the replay doesn't change it.
Pin the failing seed as a permanent regression case in the suite once fixed, so this specific bug can never silently regress (see Pitfalls, an unpinned fix is not a durable fix).

Produce the artifact.

The artifact has three parts: a short design document for the full harness, a minimal working prototype of one component (the substrate + scheduler), and one documented seed that reproduced a real bug.

Part 1, Design document (outline).

Part 2, Minimal prototype (the substrate + scheduler).

The invariant checker is intentionally simple and runs after every event, not just at the end of the run, catching a violation the instant it happens, while the event that caused it is still on top of the trace:

Part 3, A seed that reproduced a bug manual and chaos testing missed.

Running the prototype above across seeds in CI, seed failed ("an acknowledged write must survive a single node crash"). The replayed event trace showed a two fault intersection:
At simulated, the primary appends the write to its own disk and sends a Replicate message to the backup, then acks the client (async replication for latency, the backup ack is not awaited).
The Replicate message is reordered (a legal, PRNG drawn network fault) to arrive after a later, unrelated heartbeat message already in flight, placing it just outside the backup's window for treating it as "still catching up," so the backup silently drops it as a stale duplicate.
At, before the backup's periodic disk flush, the primary crashes. Its own disk Append from step 1 turns out to have been a torn write (the second PRNG drawn fault, independently chosen, landing in the same tick), so on restart, the primary's log shows the write truncated.

Neither fault alone breaks the invariant: a torn write on the primary is recoverable from the backup's copy; a reordered/dropped replicate message is recoverable from the primary's own disk. It's the specific intersection, at the specific tick, that loses the write for good, the client got a success response for data that no longer exists anywhere. Manual QA never found this: reproducing it by hand requires forcing a crash and a network reorder to land in the same 1ms window, something nobody was going to script by accident. A staging chaos engineering pass (L06 style partition injection) never found it either, across three separate fault injection sessions, the failure rate against real infrastructure was empirically under 1 in 20,000 write crash coincidences, below what a few hours of chaos testing samples. The nightly DST sweep found it on seed out of 50,000, in under four minutes of wall clock time, and reproduces the identical three event sequence on demand. The fix, wait for the backup's ack before acking the client, i.e. make replication synchronous for the durability critical path, was verified by re running seed (now green) and then pinning it permanently in regression seeds.txt so a future "let's make replication async again for latency" refactor gets caught immediately instead of silently reintroducing the bug.

Pitfalls.
Building DST for the whole system before it's needed. This is the most expensive technique in the guide, it requires rewriting I/O boundaries across the codebase, not adding a test file. Reserve it for the one or two components where correctness under faults is the product (consensus, replication, storage); everywhere else, L02, L07's lighter fakes give most of the value for a fraction of the cost.
Nondeterminism leaking in through an un injected source. A stray, an unseeded, a real the scheduler doesn't own, or even map iteration order in a language that doesn't guarantee it, any of these silently break the "same seed, same execution" guarantee. The harness will look like it's working until two "identical" runs of the same seed diverge, and you'll have no idea why. Add a canary check (hash the full event trace at the end of a run; assert two runs of the same seed produce the same hash) to catch this class of leak early, not after a false "unreproducible DST bug" wastes a day.
Treating "no invariant violation across 100,000 seeds" as proof of correctness. DST only catches violations of properties you wrote a checker for. It doesn't invent invariants, and it doesn't validate that your invariants are the right ones. This is L01's sampling vs proof lesson recurring one level up: DST massively narrows the sampling gap, it doesn't close the "did we ask the right question" gap.
Simulated fidelity gap. The simulated network and disk are models of reality, not reality. If your implementations don't include a fault mode real hardware actually has (silent bit rot, a specific filesystem's fsync semantics, a NIC firmware bug, a kernel scheduler quirk), no number of seeds will ever find a bug from that class, the simulator is faithfully exploring the wrong universe. DST complements production chaos engineering (L06) and real operation history verification (L09); it does not replace either.
Finding a bug and not pinning the seed. A fix verified only by "seed 31847 is green now" is one refactor away from silently reintroducing the same bug with no alarm. The seed that found a real violation belongs in a permanent regression corpus, replayed every CI run forever, that's what converts a one time debugging win into a durable guarantee.
Letting free simulated time hide un validated real world timeout values. Because everything is instant in sim time, it's easy to ship retry/timeout constants that were only ever exercised against the simulator's latency distribution, not production's. Periodically validate the fault injector's delay/drop/tear probabilities and latency distributions against real telemetry, or the simulation quietly drifts away from reality.
Reaching for DST as a substitute for the rest of this guide. It is a capstone for a narrow, invariant rich core. The realtime client testing in L07, the convergence testing in L05, the message ordering testing in L04 are each cheaper and more targeted for the layers they cover, don't rebuild all of them inside a simulator when a purpose built fake already answers the question.

Terms used.
Deterministic simulation testing (DST), running the whole system (or one critical component) against a simulated clock/network/disk substrate driven by a single seeded PRNG, so any execution, including its faults, is a pure, replayable function of the seed.
Simulated I/O substrate, the implementations of the clock, network, and disk interfaces that stand in for the real OS/hardware inside the simulation; the thing the production code is compiled or configured against in simulation mode instead of the real world.
Seeded fault injection, drawing not just timing/ordering but the fault schedule itself (drops, torn writes, crashes) from the same PRNG that drives scheduling, so a given seed reproducibly composes both a specific interleaving and a specific set of faults.
Replay from seed, the property that re running the harness with the same seed reproduces the identical execution, because nothing in the simulated path reads real time, real randomness, or performs real I/O; turns "we can't repro this" into a rerun command.
Discrete event simulation (DES), the scheduling architecture underlying DST: a single threaded loop popping the earliest event off a priority queue and executing it, with "now" defined by the event, not a wall clock read.
BUGGIFY style hooks, code level injection points (named for FoundationDB's macro) that let the fault injector probabilistically force an unlikely branch (a retry path, a full buffer, a stale duplicate check) only when running under simulation.
Invariant checker / safety property, an always on assertion evaluated after every simulated event (not just at test teardown) that encodes a "this must never happen" property of the system under test; the actual thing DST is defending.
Regression seed corpus, the pinned list of seeds that previously reproduced real bugs, replayed on every CI run forever so a fix can never silently regress without the exact fault composition that originally broke it being re exercised.

Going deeper./L01 sampling not proof.md, DST is the strongest practical answer to L01's problem: instead of hoping a test samples the dangerous interleaving, you make the sample space cheap enough to search exhaustively and every found violation reproducible by seed./L02 virtual clocks.md, the SimClock here is a virtual clock taken further: its advance amount and step count are seed derived, not manually driven by a test script./L03 provoking races.md, race provocation forces one suspected bad interleaving by hand; DST searches the whole interleaving and fault space automatically and reproduces whatever it finds./L04 message ordering delivery.md, the SimNetwork's drop/duplicate/reorder logic is the same delivery semantics fault model as L04's fake broker, generalized into the shared substrate./L05 eventual consistency.md, convergence and conflict resolution invariants are exactly the kind of always on checker DST runs after every event, rather than a one shot "poll until converged" test./L06 network fault injection.md, the CI layer/production chaos distinction from L06 applies here too, sharpened: DST is white box and simulated (cheap, exhaustive, deterministic), chaos engineering is black box and real (expensive, sampled, irreplaceable for fidelity gaps)./L07 realtime streaming testing.md, reconnection and backpressure scenarios are naturally expressible as simulated network fault sequences once a component has a DST harness./L09 linearizability verification.md, DST's inline invariant checkers are one route to correctness verification; L09 covers the complementary route (recording real histories and checking them post hoc against a named consistency model), useful when you can't or haven't built a full simulation harness./L10 testability by construction.md, the injectable substrate requirement this lesson imposes on production code (Clock/Network/Disk as interfaces, no direct OS calls in business logic) is the concrete, load bearing example of what "testability by construction" means org wide.

Related guides in this corpus./distributed systems/ index.md for the replication/consensus protocols DST is usually built to defend./concurrency/ index.md for the single threaded scheduler simulating concurrency technique itself./message queues/ index.md for the delivery fault model the simulated network generalizes./testing strategy/ index.md for where a multi month DST investment fits in an overall test pyramid./testing in ci/ index.md for running large seed sweeps as a nightly (not per PR) CI job./sre reliability engineering/ index.md for how simulated fault findings relate to production incident postmortems./debugging/ index.md for replay driven root causing once a seed is in hand; and./quality assurance/ index.md for justifying this investment to a team that hasn't built one before.


Part 13. Linearizability Verification.

L09, Verifying the Guarantee: Linearizability Checkers and History Based Testing.

Go past "seems to work", record real operation histories under an active fault schedule and run them through a consistency checker to prove or disprove the exact guarantee claimed.

Intuition.

Every other lesson in this guide ends the same way: you inject a fault, watch the system, and check that nothing looked wrong. No errors, no timeouts, no obviously stale value in the one place you happened to look. That's a real signal, and it's not nothing, but it is not what "linearizable reads on this key" actually promises. That claim isn't "reads usually return something reasonable." It's a precise, falsifiable statement about every operation any client ever issues: that each one appears to take effect atomically at some instant between when it was sent and when the response came back, and that those instants can be arranged into a single global order consistent with real time. You cannot verify a claim shaped like that by eyeballing a handful of requests. You verify it by recording everything every client did, with real invocation and completion times, and asking an algorithm whether any valid global order could explain what was observed. If no such order exists, the guarantee is broken, full stop, and you have the exact sequence of operations that proves it.

This is the methodology Kyle Kingsbury built into the Jepsen framework, and "Jepsen style verification" has become the general name for the pattern even outside that specific tool: hammer a real, faulted cluster with concurrent operations from multiple clients, record a precise operation history independent of the system under test, and run that history through a model checker that either produces a valid linearization or proves none exists. It's the difference between "we ran a chaos test and nothing crashed" and "we can mathematically demonstrate this specific read returned a value that no legal ordering of events could have produced."

The uncomfortable part: most systems that advertise linearizability have never actually been checked this way. Teams test the happy path, test a partition and heal integration scenario (L06) that asserts "the client eventually got a response," and call the consistency guarantee validated. It usually isn't. Stale leader reads, split brain writes, and lost acknowledgments during leadership handoff are exactly the class of bug that produces a system which looks fine under every test that isn't specifically checking real time ordering, and looks catastrophically broken to a linearizability checker, because the checker doesn't care whether the response "seemed right." It cares whether a legal order exists at all.

What's actually happening.

Consistency models are promises about order, and they come in a strict hierarchy. Serializability says transactions behave as if run one at a time in some order, with no constraint on which order, useful, but it says nothing about wall clock time, so a serializable system can legally reorder operations that a human watching would swear happened in a specific sequence. Sequential consistency adds "every process sees operations in the same order," but still doesn't require that order to respect real time. Linearizability is the strong one: every operation must appear to happen at a single, real, physical instant between its invocation and its completion, and the global order of those instants must be consistent with real time whenever two operations don't overlap. If your write to x fully completes before my read of x even begins, linearizability guarantees my read sees your write (or something later), no exceptions, no "eventually." That's the specific, checkable promise this lesson is about. (Session guarantees like read your writes from L05 are a weaker, per client version of this same idea; linearizability is the system wide version.)

An operation history is the raw material, and it has a very specific shape. For every request any client issues, you need: which process/client issued it, what operation it was (read, write, cas, on what key, with what arguments), the real time it was invoked, the real time it completed, and what it returned, including the crucial case where it never definitively returned, because the connection dropped or timed out. A history is not a log of "what the server did" (you often can't know that from outside); it's a log of "what each client observed," which is the only thing you actually need for a checker, because linearizability is defined entirely in terms of client observable invocation/completion intervals.

Concurrent operations are the ones whose intervals overlap in real time. If op A's completion happens strictly before op B's invocation, real time order fixes A before B, no checker needs to search anything there. But if A and B overlap at all (A is still in flight when B starts, or vice versa), either order is legal under linearizability, and the checker has to consider both when hunting for a valid global order. The more concurrent operations you push into a history, the larger the space of orderings a checker has to search, which is why linearizability checking is a genuinely hard computational problem (proven NP complete by Gibbons and Korach), not just a fiddly implementation detail. This is also exactly why the artifact you produce for this lesson needs a workload with real concurrency in it, a history where every client waited politely for the previous one to finish proves almost nothing, for the same reason a sequential "concurrent" write test in L05 proved nothing about conflict resolution.

Indeterminate operations are the detail every homegrown version of this gets wrong. When a client's request times out or the connection drops mid flight, you genuinely do not know whether the write applied on the server before the failure or not. The correct move, and the one Jepsen encodes as an result, is to treat that operation's completion as unknown, meaning its interval effectively extends to infinity (or at least to the end of the test), so the checker must consider both "it happened" and "it didn't happen" as legal possibilities when searching for an ordering. Silently dropping timed out operations from the history, or worse, assuming they failed and asserting the value was never written, systematically hides real violations (a write that actually landed, silently) or manufactures fake ones (treating a legitimately applied but slow to ack write as if it never happened). Handling indeterminate results correctly is not optional polish; get it wrong and every result the checker produces is untrustworthy.

Checkers work by modeling the abstract data type and searching for a witness ordering. You don't hand a checker raw application logic, you hand it a small, precise model of how the object should behave: a register model says read returns the value of the last write, and only succeeds if the current value equals old. The checker (classically, Wing & Gong's algorithm; in practice, tools like Knossos, Jepsen's original checker, or Porcupine, a much faster reimplementation used widely because Knossos chokes on long histories) searches for some interleaving of the recorded operations that (a) respects every real time ordering constraint from non overlapping operations and (b) is a legal execution of the model. Find one, and the history is linearizable, full stop, this run. Fail to find one after an exhaustive search, and the checker hands back a minimal counterexample: the smallest sub sequence of operations it could not reconcile with any legal order, which is your bug report.

Not every guarantee reduces to a single register model. If the real claim is about multi key transactions (serializability, snapshot isolation, "read committed"), a register per key checker is the wrong tool, you need something like Elle, which builds a dependency graph across an entire transactional history and looks for cycles that correspond to named isolation anomalies (dirty reads, lost updates, write skew, the Adya taxonomy). Using the wrong model doesn't just under test; it can pass histories that clearly violate the guarantee you actually sold, because the checker was never looking for that class of violation in the first place. Matching the checker to the exact claimed guarantee is as load bearing as running the checker at all.

Property based distributed invariants generalize past "did this look like a register." Some guarantees don't map cleanly onto a named consistency model at all, "total money across all accounts is conserved," "no order ever ships with a null customer ID," "a message is never delivered to two different partitions." For these, you write the invariant as a predicate over the recorded history (or over periodic snapshots of system state) and use a property based generator to throw large, randomized, genuinely concurrent operation sequences at the system, shrinking any failing sequence down to the smallest one that still reproduces the violation. This is the same "generate broadly, shrink to minimal" discipline property based testing brings to single process code, aimed instead at a distributed operation history.

The workflow.
Name the exact guarantee, not a vague label. "Linearizable reads and writes on a single key" is checkable. "Strongly consistent" is not, it doesn't tell you which model to check against.
Instrument a history recorder that lives outside the system under test. It talks to the cluster as an ordinary client, over the same network path real clients use, and logs invoke/complete times using its own local clock, never the server's internal clock, and never a clock you're deliberately skewing as part of the fault schedule.
Build a workload generator that creates real concurrency. Multiple client processes issuing overlapping read/write/cas calls against a small set of hot keys, few enough keys that operations actually collide, because a workload spread across a million distinct keys never produces the overlapping intervals a checker needs to test anything interesting.
Design the fault schedule (the "nemesis"). Decide, on a timeline, what gets broken, when, and for how long: partitions, process pauses, hard kills, clock skew, one way (asymmetric) network drops. Faults should overlap with active workload traffic, not run between clean sequential phases.
Run workload and nemesis concurrently, recording continuously. The history file and a separate fault timeline log (what broke, when, what healed, when) are both artifacts of the run, you'll need to line them up afterward to explain why a violation happened, not just that it happened.
Pick or build the checker and model that matches the named guarantee from step 1. Register model + Knossos/Porcupine for single key linearizability; Elle for multi key transactional isolation; a custom property checker for domain invariants that don't fit a named model.
Run the checker offline against the recorded history. This is a batch job, not a live assertion inside the test, the whole point is that the checker gets to do an expensive, exhaustive ish search after the fact, unconstrained by the fault run's real time deadlines.
Treat "no linearization found" as a first class, reproducible bug report, attach the raw history, the fault timeline, and the checker's minimal counterexample together, so anyone can see exactly which operations couldn't be reconciled and under which fault.
Repeat across multiple seeds and fault schedules before trusting a clean result, and re run after any change to leadership/lease/replication code. One clean history is a sample, exactly as in L01, it proves this run didn't hit the bad interleaving, not that the bad interleaving can't occur.

Produce the artifact.

The guarantee under test: "Reads and writes on any single key in the config store are linearizable", a 5 node Raft backed KV cluster (think etcd/Consul shaped), fronted by a client library that talks to whichever node currently claims leadership.

1. The fault schedule.

2. The history recorder. Runs as its own process per client, logs newline delimited JSON, one line per invocation and one per completion, using a monotonic local clock:

Fields captured on every record: process (client identity), type (invoke/ok/fail/info), f (operation), key, value, a req id linking invoke to completion, invoke ns/complete ns on this client's own monotonic clock, and, on completion, which node actually served the request. The nemesis writes a parallel log of exactly what broke and when, keyed to the same clock base, so a violation can be correlated to the fault active at that moment.

3. The checker and model. A register model, checked with Porcupine (chosen over Knossos here for speed on a several thousand operation history):

result is Ok only if at least one legal linearization exists for the whole history; otherwise illegal contains the minimal counterexample.

4. One concrete violation this setup is designed to catch. Take the partition at t=10s. Process 3 writes and it completes  at t=20.9s, well before the partition heals at t=25s, served by the majority side new leader. Process 7, still routed (by stale client side leader info) to the old, minority side node, issues a read at t=30.1s, five seconds after process 3's write fully completed, and gets back, the old value, because that node never stepped down from believing it was still leader and served the read from stale local state without confirming its lease against the majority.

No legal ordering can place this read before the write, yet the old leader served a stale value, the minimal counterexample Porcupine reports.

By real time ordering alone, process 3's write interval  ends before process 7's read interval  even begins, no overlap, so linearizability requires the read to see or something later. It returned. No legal linearization can place this read anywhere in the global order and still satisfy the register model, because every ordering consistent with real time has the write strictly before the read. Porcupine's search exhausts the (small, since these two operations don't overlap) space of candidate placements and reports the pair as the minimal counterexample, flagged illegal. Cross referencing the fault timeline log shows this pair straddles the t=10s, 25s partition window and pins the root cause precisely: the old leader is serving reads without a lease check. That is the exact class of bug, stale leader read, that a fault injection test asserting only "no errors" would sail straight past, because both operations returned.

Pitfalls.
Treating "no errors, no timeouts" as passing. Every operation in the violation above returned successfully. The bug is entirely in the value, checked against real time ordering, something no assertion on status codes will ever catch.
Dropping or mishandling indeterminate  results. Discarding timed out operations from the history, or unilaterally deciding they "must have failed," biases the checker in ways that hide real violations or invent phantom ones. Record them as indeterminate and let the checker consider both outcomes.
Using the wrong model for the claimed guarantee. A single key register model will happily certify a history as "linearizable" while missing multi key transactional anomalies the system never promised to avoid but also never actually avoided, reach for Elle (or an equivalent dependency graph checker) when the real claim spans multiple keys.
Recording history timestamps from a clock you're also skewing as a fault. The recorder's own invocation/completion ordering has to stay trustworthy through the whole run; use each client's local monotonic clock for interval boundaries, not a wall clock you're deliberately jumping around on the server side.
Letting the workload run too sequentially. If clients politely wait for each other, every operation's interval is disjoint from every other, real time order fully determines the expected result, and the checker has nothing genuinely concurrent to search, you get a clean result that proves almost nothing, the same trap L05 calls out for conflict resolution tests.
State space blowup from unbounded concurrency or history length. Checking is worst case exponential in the number of concurrent operations; keep the hot key set small and the run length bounded, or lean on a faster checker (Porcupine over Knossos) and, where genuinely safe, partition the history by key and check each key's sub history independently, valid only if the system makes no cross key ordering promises.
Running the checker once and calling the guarantee proven. A clean run is a sample of one fault schedule and one seed, per L01's core lesson. Vary the fault timing and workload seed across runs, and re run after any change to leadership, leasing, or replication code, a guarantee verified against last quarter's code is not verified against today's.
Confusing "the checker ran" with "the checker checked the right thing." A checker configured with the wrong model, a workload with no real concurrency, or a history missing the fault timeline correlation can all produce a green result that means nothing. Verify the artifact answers all three: what was claimed, what was actually recorded, and what the checker was actually searching for.

Terms used.
Operation history recorder, a client external logger that captures every operation's invocation time, completion time, arguments, and result (including indeterminate/timeout results) on its own trustworthy local clock, independent of the system under test. The raw material every checker consumes.
Linearizability, the guarantee that every operation appears to take effect atomically at a single real time instant between its invocation and completion, with the resulting global order consistent with real time for any two non overlapping operations. The strongest common consistency model, and the one this lesson's tooling is built to check.
Linearizability checker, an algorithm/tool (Knossos, Porcupine) that searches a recorded operation history for at least one ordering that is both real time consistent and a legal execution of a given abstract data type model, returning either "valid" or a minimal counterexample.
Nemesis, the fault injection component of a Jepsen style test: a process that toggles partitions, kills, pauses, and clock skew on a schedule (or randomly) while the workload runs concurrently, and logs what it did and when.
Indeterminate operation, an operation whose completion is unknown because the client's connection failed or timed out mid request; modeled with an open ended completion interval so the checker considers both "it applied" and "it didn't" as legal possibilities.
Register model, the abstract data type most linearizability checks run against: read returns the last written value, write always succeeds, succeeds only if the current value equals old. Swap in other models (set, queue, counter) to match the actual data structure under test.
Property based distributed invariants, domain specific correctness predicates checked over a recorded history or generated operation sequence (e.g., "total balance conserved") using property based generation and shrinking, for guarantees that don't map onto a named consistency model.
Jepsen style verification, the overall methodology this lesson teaches: concurrent workload plus scheduled fault injection, recorded as a precise operation history, verified offline by a model checker against a named consistency model, as distinct from fault injection testing (L06) that only checks for errors or timeouts.
Minimal counterexample, the smallest sub sequence of operations a checker could not reconcile with any legal ordering, returned when no linearization exists; the actual bug report a violation produces.

Going deeper./L01 sampling not proof.md, the checker result from one run is still a sample of one fault schedule and one seed; this lesson's "repeat across seeds" step is L01's discipline applied to verification itself./L03 provoking races.md, the concurrency forcing techniques (sync points, stress runs) that make a workload generator actually produce overlapping, checkable intervals instead of accidentally sequential traffic./L05 eventual consistency.md, convergence and conflict resolution testing check a scripted scenario against a documented rule; this lesson checks every recorded operation against a formal model, the harder and more general version of the same question./L06 network fault injection.md, supplies the partition/latency mechanics this lesson's fault schedule uses; the difference is what you do with the results afterward, error checking there, history checking here./L08 deterministic simulation testing.md, a seeded simulation substrate can generate exhaustively varied, perfectly reproducible fault schedules to feed this lesson's recorder and checker pipeline, turning "repeat across seeds" into a tractable search rather than trial and error./L10 testability by construction.md, for verification like this to be routine rather than a one off audit, the client library needs an injectable seam for the history recorder, and CI needs a policy for how often to re run it, an org wide convention, not a personal habit.
Related guides in this corpus./distributed systems/ index.md for the consistency model theory (CAP, Raft/Paxos leadership and leasing) behind the violation in this lesson's artifact./concurrency/ index.md for the interval/overlap reasoning checkers are built on./sre reliability engineering/ index.md for what a stale leader read costs in production and how it's usually first noticed./testing strategy/ index.md and./writing good tests/ index.md for where this expensive, offline checked verification fits relative to your fast day to day suite./quality assurance/ index.md for treating a passing checker run as evidence, not a permanent certificate.


Part 14. Testability By Construction.

L10, The Architect: Testability by Construction Across the Org.

Set the org wide conventions, injectable time/network/randomness as a platform default, a CI policy for flaky by nature tests, and a chaos/DST program, so every team inherits testable async/distributed code instead of relearning L01 L09 from an outage.

Intuition.

Every lesson before this one assumed something you don't actually get for free: that the code in front of you can be tested the way the lesson describes. L02 assumed you can inject a clock. L04 and L06 assumed you can swap in a fake broker or a fault injecting proxy instead of the real network. L08 assumed the whole system was built against a substrate that can be seeded and replayed. None of that is true by default. It's only true if someone, earlier, made time, network, identity, and randomness into seams, explicit, swappable dependencies, instead of ambient global calls sprinkled through the codebase.

Here's the failure mode this lesson exists to prevent: a strong engineer reads L01 through L09, gets excited, goes to add a virtual clock test to a service, and discovers the retry loop calls directly forty three times across six files, none of them behind an interface. Retrofitting a clock seam into code that was never built with one is a multi day refactor with regression risk, not an afternoon. Multiply that by every service in the org and you get the actual steady state most companies live in: these techniques are known, maybe even taught in a wiki page somewhere, and almost nobody uses them, because the cost of adopting them is paid one service at a time, after the fact, usually only once that service has already caused an incident. The org relearns L01 L09 the hard way, service by service, outage by outage, instead of once.

The fix isn't "write better lessons", you're reading the better lesson. The fix is architectural and organizational: make the seams a platform default that new services get for free from day one (testability by construction), make CI able to tell the difference between a test that's flaky because concurrency is genuinely probabilistic and a test that's flaky because someone wrote a bug (the flaky by nature CI policy), run a standing program that actually exercises faults instead of only theorizing about them (the org wide fault injection program), and give a new engineer a fast, repeatable procedure for the moment they open a "failed once, can't reproduce" ticket (the heisenbug triage playbook). This lesson is the org chart and the checklist for making the other nine lessons the default instead of the exception.

What's actually happening.

Retrofitting is a cost curve, not a fixed cost. The cost of adding a clock/network/randomness seam to a piece of code grows with how much other code already depends on its absence, how many call sites, how many tests already implicitly assume real time, how many downstream services assume its IDs are real UUIDs generated a particular way. Day zero, a seam is a five line interface and a constructor argument. Two years and forty engineers later, it's a migration with a deprecation cycle. Nobody schedules "go back and make service X testable" as its own project, it only happens reactively, after an incident makes the lack of testability visible and expensive. Testability by construction is the practice of paying the (small) cost at day zero, as a platform default, so it never compounds.

The four seams that belong in the platform, not the feature. Every lesson in this guide leaned on one of these. If they live in a shared platform library that new services import by default, every team inherits L01 L09's tooling without having to rediscover it:

The common thread: none of these are exotic. Each is "don't call the ambient global directly, take an interface in your constructor." The entire retrofit cost problem exists because that one habit wasn't the default on day one, it was left to individual engineer discipline, which is inconsistent across forty teams by construction.

Flaky by nature vs. flaky by bug is a classification problem CI has to make correctly, or the whole discipline collapses. L01's core claim is that some tests are supposed to be probabilistic, a soak test that provokes a race 1 in 200 runs (L03), a convergence test with a generous bounded poll timeout (L05), a DST run exploring a large seed space (L08) are all, by design, not going to pass 100.000% of the time under every condition. If your CI treats every intermittent failure identically, "flaky, retry it, move on", you get two failure modes at once: real bugs hide behind a blanket "it's just flaky" shrug, and the deliberately probabilistic tests get quietly disabled by an engineer under deadline pressure because nobody distinguished them from noise. The org needs a policy that tells these apart mechanically, not by vibes:

This table is the actual decision tool a CI bot or a human triager applies to a red build, it's the operational form of the sampling vs proof idea from L01, turned into a policy the org can automate.

Fault injection has to be a program, not a one time initiative. A single "chaos day" run once, written up, and never repeated tells you about the system as it existed on that day. Services change weekly; the fault tolerance behavior that was correct in March silently regresses by June because nobody re verified it. The techniques in L06 (network fault injection in CI) and L08 (deterministic simulation testing) are tools; the org wide fault injection program is the cadence and ownership that keeps those tools pointed at production shaped systems on a schedule, with a name attached to the results and a documented blast radius limit so the exercise doesn't itself cause the outage it's trying to prevent.

Heisenbugs need a triage playbook because the instinct under pressure is exactly wrong. L01 explained the mechanism: observation perturbs timing, which shifts which interleaving gets sampled, which makes bugs look like they "fixed themselves" when they didn't. Under on call pressure, a new engineer's first instinct is almost always to add a console.log, re run, see it pass, and close the ticket, which is precisely the move most likely to hide the bug rather than confirm its absence. A playbook exists to override that instinct with a checklist that doesn't depend on the engineer already having internalized L01 L09.

The workflow.

Rolling out testability by construction across an org is itself a project with phases, it does not happen by memo.
Audit the current seam coverage. Grep the codebase (or use static analysis) for direct calls to /, direct client construction (, outside a factory), direct / calls, outside of an approved platform package. This produces a service by service score, not a pass/fail, it's the baseline you're improving against, and it tells you which services are cheapest to convert first (fewest call sites) so early wins are visible.
Build the four seams as a platform library, not as a convention documented in a wiki page that nobody reads. A library that ships platform.Clock, platform.NetworkClient, platform.IDGenerator, platform.RandomSource interfaces plus real and fake implementations, with the fake implementations wired to the service scaffolding template so a brand new service gets them by default and has to opt out deliberately rather than opt in.
Add enforcement, not just availability. A library nobody is required to use gets used by the three teams that already agreed with you. Add a lint rule or static analysis check that fails CI on a direct call to the banned globals outside the platform package itself, with an explicit, logged exception list for the services still mid migration (see step 5) so the rule can ship without requiring the whole org to convert simultaneously.
Define and publish the flaky by nature CI policy (the decision table above, formalized) plus the tooling to act on it automatically: seed capture on every stress/soak/DST style test failure, a quarantine label with an SLA, and a dashboard that separates the flaky by nature failure rate (expected to be nonzero, tracked as a trend) from the flaky by bug quarantine backlog (expected to trend toward zero).
Migrate existing services incrementally, prioritized by incident history, not by codebase size. A service that has already caused a heisenbug shaped incident is the one to convert first, because you have concrete proof the seam gap has already cost real time; use the lint exception list from step 3 as the literal migration tracker, the list only ever shrinks.
Stand up the fault injection/DST program with a named owner and a cadence, not an ad hoc "let's chaos test sometime." Typically a platform/reliability team owns the tooling and schedule; each service team owns responding to findings against their own service within an agreed window. Publish the cadence (see the artifact below) so it's a calendar commitment, not a favor someone does when they have spare time.
Write the heisenbug triage playbook and put it where a paged engineer will actually find it, linked from the on call runbook and the "flaky test" issue template, not buried in a design doc. Test it by having someone who did not write it triage a real historical heisenbug ticket using only the playbook, and fix whatever step they got stuck on.
Review adoption quarterly, not once. Track the seam coverage score from step 1 over time, the flaky by bug quarantine backlog size, and the fault injection program's finding to fix latency. Testability by construction that isn't remeasured decays the same way any other unmonitored engineering standard does, new services get added by new teams who never saw the memo.

Produce the artifact.

The artifact is the org level charter itself: a document with four parts, each concrete enough that a new engineer or a new service can act on it without a meeting. Below is a worked charter, trim the specifics to your stack, keep the shape.

Part 1, Platform conventions: the four seams.

The enforcement rule that makes this a convention instead of a suggestion, wired into CI as a required check:

Part 2, CI stability gate and quarantine policy.

The line that matters most in that policy: quarantine is a deadline, not a shelf. A quarantine list that only grows is a graveyard, not a safety valve, see Pitfalls.

Part 3, Chaos/DST program: cadence and ownership.

Every row has an owner by name in the real charter, not just by role, "the platform team" without an accountable individual is how a cadence quietly stops happening after the person who cared about it moves teams.

Part 4, One page heisenbug triage playbook (onboarding doc).

Pitfalls.
Building the seam library and never enforcing it. A platform.Clock interface that exists but that most services don't import is a documentation exercise, not an adopted convention. Without the lint/CI enforcement from workflow step 3, adoption plateaus at whichever teams happened to care, and the audit from step 1 never moves.
Quarantine becomes a graveyard. Without the SLA and delete escalation in Part 2, quarantined tests accumulate indefinitely, the backlog dashboard becomes noise nobody looks at, and "quarantined" quietly comes to mean "permanently disabled," which defeats the entire point of distinguishing flaky by bug from flaky by nature in the first place.
Teams mislabel flaky by bug as flaky by nature to dodge the fix. The classification table in "What's actually happening" only works if someone can be challenged on it, require the one sentence mechanism explanation ("this test is flaky by nature because it's exercising a 0.5% race window we've inventoried, see L01") to be written down, not asserted. A label with no citation is a way to make a real bug disappear from the deterministic lane's zero tolerance policy.
A mandate with no migration path for existing services. Announcing "all services must use platform.Clock starting today" without the incremental migration tracker (the lint exceptions file) either blocks every team's CI simultaneously or gets ignored because it's unenforceable at scale. The exceptions list is what makes the rule shippable on day one instead of theoretical.
Chaos/DST program without a declared blast radius. A production game day run without an explicit scope document and a named kill switch owner is how a fault injection exercise becomes the outage it was meant to prevent. Every row in the cadence table needs its blast radius line filled in before the first run, not improvised live.
A program that atrophies because it's too expensive to run at the stated cadence. If the monthly chaos day requires two engineers' full day of prep every time, it will quietly slip to quarterly, then to "whenever we remember." Budget the program's actual operating cost (tooling, engineer hours, on call coverage) against the cadence you publish, or publish a cadence you can actually sustain.
Over standardizing seams for teams that don't need them. A three person team building an internal batch script does not need the full platform seam library wired in from day one, testability by construction is a default for services in the async/distributed critical path, not a mandate applied uniformly regardless of blast radius. Scope the mandate to where L01 L09's techniques actually apply, or the platform team spends its credibility enforcing a rule that looks like bureaucracy in the cases where it doesn't pay for itself.
An onboarding playbook that's aspirational and untested. A triage doc that was written once and never walked through by someone other than its author accumulates gaps at exactly the step where a real engineer would get stuck. Workflow step 7's requirement, have someone else triage a real historical ticket using only the doc, is what catches this before a paged engineer at 3am discovers it the hard way.
Treating this lesson's charter as a one time deliverable. Testability by construction, the CI policy, and the fault injection cadence all decay without the quarterly review in workflow step 8, new services onboard without the seams, the quarantine backlog creeps up, and the chaos program's finding to fix latency grows unnoticed until an incident forces a re audit that could have been routine.

Terms used.
testability by construction, the org wide platform convention that injectable clock, network, ID generator, and random source seams are the default a new service gets from its scaffolding template, not a retrofit performed after an incident exposes their absence. The core idea this lesson operationalizes.
flaky by nature ci policy, the CI classification and handling policy that distinguishes tests which are probabilistic by design (race provocation, convergence, DST, realtime soak) from tests which are flaky due to an accidental defect, using seed replay reproducibility and a documented pass threshold as the deciding signal, with different CI lanes and different actions for each.
org wide fault injection program, the standing cadence and ownership structure (CI layer injection on every PR, weekly DST runs, monthly staging chaos days, quarterly production game days, quarterly consistency audits) that keeps L06/L08/L09's techniques pointed at production shaped systems on a schedule, rather than as one off exercises.
heisenbug triage playbook, the numbered, paged engineer facing procedure that overrides the instinct to "add a log line and re run" with a sequence grounded in L01's observer effect mechanism: classify the nondeterminism source, reproduce without perturbing timing, fix against the real interleaving, and feed seam gaps back into the migration tracker.
retrofit cost curve, the observation that adding an injectable seam to code gets more expensive the longer that code has existed without one, because call sites, persisted data formats, and downstream assumptions accumulate around the seam's absence; the economic argument for why testability by construction has to be a day zero default rather than a planned future cleanup.
stability gate, the CI check that blocks merges based on test lane policy: zero tolerance for the deterministic lane, a documented statistical pass threshold with mandatory seed replay for the flaky by nature lane.
quarantine SLA, the fixed window (e.g., 14 days) a flaky by bug test is allowed to sit disabled with a ticket before automatic escalation to deletion, preventing quarantine from becoming a permanent, unmonitored graveyard.
blast radius, the explicitly declared scope of a fault injection exercise (which environment, which services, which abort criteria, who holds the kill switch) that must be signed off before a chaos day or game day runs, distinguishing deliberate fault injection from an accidental outage.
seed capture / seed replay, recording the seed that drove a probabilistic test's specific run so a failure can be deterministically replayed (per L03/L08) as the first triage step, instead of re running blind and hoping to re sample the same rare interleaving.

Going deeper.

This lesson is the capstone, it doesn't introduce a new testing technique so much as it makes the previous nine the default instead of the exception. Every sibling lesson is both a prerequisite (its technique is what the platform seams and the fault injection program exist to make routine) and a "further reading" for the specific seam or policy area it deep dives./L01 sampling not proof.md, the sampling vs proof framing underlying the entire flaky by nature CI policy, and the interleaving inventory habit the triage playbook's step 5 depends on./L02 virtual clocks.md, the clock seam this lesson's platform library formalizes as an org default; read it for the full advanceable clock implementation this charter only sketches./L03 provoking races.md, the race provocation and seed replay mechanics that the CI stability gate policy and the heisenbug playbook's step 4 both lean on directly./L04 message ordering delivery.md, the fault injecting fake broker pattern the network seam (Part 1) needs to support./L05 eventual consistency.md, a worked example of exactly the kind of documented, bounded probabilistic test the flaky by nature lane in Part 2 is built to accommodate./L06 network fault injection.md, the CI layer fault injection technique that the org wide program's every PR row (Part 3) runs at scale, and the real infra fault injection the chaos day rows extend into staging./L07 realtime streaming testing.md, another concrete flaky by nature test shape (seeded soak tests over simulated clients) the CI policy needs to classify correctly rather than lump in with ordinary flakiness./L08 deterministic simulation testing.md, the seeded substrate that requires the ID generator and random source seams from Part 1 to be wired correctly; the weekly DST run row in Part 3's cadence table is this lesson applied on a schedule./L09 linearizability verification.md, the history based correctness check that the quarterly consistency audit row in Part 3 runs against the chaos/game day fault schedules.

Related guides in this corpus./sre reliability engineering/ index.md for the production facing half of the fault injection program (game days, blast radius discipline, and incident response this charter's Part 3 assumes already exists organizationally)./testing in ci/ index.md for the mechanics of wiring the stability gate lanes and quarantine automation into a real CI pipeline./testing strategy/ index.md and./quality assurance/ index.md for where this charter sits inside a broader org level test strategy and QA program./debugging/ index.md for general debugging technique the heisenbug playbook specializes for the async/distributed case./distributed systems/ index.md and./concurrency/ index.md for the underlying primitives every seam and every fault injection technique in this guide ultimately targets.


Part 15. Debug.

Testing Async & Distributed Systems: Debugging at Staff Level.
The playbook for the bugs that only exist in the gaps between actors, how to triage a "cannot reproduce," cut the search space when the search space is an interleaving graph, corner the classic nightmares, and know when to stop root causing and stabilize.

Debugging in this domain is different in kind, not just degree. In sequential code the bug is in the code and the same input reproduces it. Here the bug is in the ordering, of thread schedules, message deliveries, clock advances, or partition events, and the same input reproduces it only when the environment happens to pick the same bad ordering. The whole discipline is a set of techniques for making an ordering dependent bug behave like an input dependent one long enough to catch it.

How this layer fails.

The characteristic failure modes here are not "wrong logic." They are correct logic that is only correct for most orderings. Know the taxonomy cold, because naming the class is 80% of the fix:
Data race, two actors touch the same memory unsynchronized, at least one writing. Tool detectable (, TSan), and the good case: a detector confirms it and points at the line. If your bug is a data race, you're lucky.
Logic only race condition (TOCTOU), check then act split across two synchronized steps with a window between them. Every individual access is properly locked, so the race detector reports nothing, yet two concurrent actors both pass the check before either acts. The overdraft. The most dangerous class precisely because the tool that should catch it says everything's fine.
Lost / duplicated / reordered message, under at least once delivery a message arrives twice, or arrives before the message that logically precedes it. The consumer that assumed exactly once or in order silently corrupts state, often far downstream of the actual delivery.
Convergence failure / stale read, an eventually consistent read returns a value that's correct but old, or two replicas settle on different values after a conflicting write because last write wins compared two skewed wall clocks. Nothing crashes; the data is just quietly wrong.
Reconnection / resume gap, a streaming client drops and reconnects, and either misses the messages sent during the gap or replays messages it already processed. Looks like data loss or duplication, is actually a cursor bug.
Backpressure collapse, a slow consumer causes an upstream producer to buffer without bound (OOM) or silently shed data, instead of throttling. Manifests as a memory leak or mysterious gaps, not as an obvious "too slow" signal.
Split brain / partition divergence, a partition lets two sides each believe they're authoritative; both accept writes; state diverges and never reconciles. The nastiest, because each side looks perfectly healthy in isolation.
Heisenbug / probe effect, the bug that vanishes when you attach a debugger, add a log line, or enable the detector, because the instrumentation perturbs the exact timing that triggers it. Not a separate bug, a property of all the above that makes them brutal to observe.

The triage sequence.

The first fifteen minutes decide whether you spend an hour or a week. The order below is deliberate: each step either localizes the fault or rules out an entire class, cheapest and most decisive moves first.
Read the symptom for its class before its detail. Is state corrupted (race/TOCTOU), stale (convergence), diverged (split brain), missing/doubled (delivery/resume), or unbounded (backpressure)? The class dictates which instrument you reach for, and reaching for the wrong one burns your whole window. Corrupted balance becomes interleaving. Two replicas disagree becomes convergence or partition. Do this first because it's free and it steers everything after.
Run under the race detector. It's cheap, it's decisive one way, and it splits your world in two: a hit means data race, go fix the missing synchronization, you're nearly done. A clean result on corrupted state is the loud signal that you have a logic only race the detector structurally cannot see, stop trusting it and pivot to interleaving reasoning. Either outcome is progress; that's why it's step two.
Establish reproducibility, or admit you don't have it. Can you make it fail at all on demand? Run the failing test under a stress loop (, stress). If it fails 3 in 1000, you have a foothold; if it never fails, your environment is picking only good schedules and you need to provoke, not wait. Do not start theorizing about the fix until you can make it fail, an un reproduced concurrency bug is a rumor.
Freeze the variables you can. Pin the clock (virtual clock), pin the seed (if you have a deterministic substrate), pin GOMAXPROCS. Every source of nondeterminism you remove shrinks the space the bug can hide in. This is why day one injectable I/O pays off here most of all.
Form the ordering hypothesis and write it down as a sequence. "A checks, B checks, B acts, A acts." If you cannot state the bad schedule as an ordered list of events across named actors, you don't yet understand the bug, and steps 6+ (injection, bisection) have nothing to aim at.

Only after step 5 do you build the forced reproduction. The temptation is to jump straight to a fix at step 1; every one of these steps exists to stop you fixing a bug you haven't actually located.

Localizing the fault.

The search space here isn't lines of code, it's the interleaving graph, and the whole art is cutting that in half. The bisections that work:
Bisect the interleaving, not the code. With an injection harness you can force "A before B" or "B before A" at a chosen seam. Each forced schedule that doesn't reproduce eliminates a whole region of the ordering space. Binary search the seams: put the barrier halfway through the suspected critical section; if forcing the pause there reproduces the bug, the window is before that point; if not, after.
Bisect the actors. Does the bug need three nodes, or does it reproduce with two? One producer and one consumer, or does it require concurrent producers? Reducing actor count is the fastest way to shrink the graph, most "distributed" bugs reproduce with the minimum two actors, and a two actor reproduction is an order of magnitude easier to reason about.
Bisect by fault type. Under a proxy or seeded injector, turn faults on one at a time: latency only, then drops only, then partition only. The single fault class that reproduces the bug tells you which resilience path is broken. A bug that needs latency + drop together is a different (and rarer) animal than one that needs only a drop.
Bisect the seed. In a deterministic simulation, a failing seed is the reproduction. Bisect the code against that fixed seed with git bisect: because the schedule is frozen, any behavior change is attributable to the code delta, not to a different random ordering, the one place in this domain where ordinary bisection Just Works.
Bisect the timeline with a history recorder. Record every operation with call/return timestamps, then find the earliest operation whose observed result is impossible given what came before. The consistency checker does this for you and hands you the specific unreconcilable operations, the tightest possible localization.

The unifying idea: you cannot step through an interleaving in a debugger without changing it (probe effect), so you localize by elimination under forced conditions instead of by observation.

The hard bugs.

The TOCTOU that passes clean. Corrupted state, detector says fine, and every reviewer swears the code is locked correctly, because it is, just not across the whole check act span. A staff engineer corners it by refusing to trust the clean detector output on corrupted state, writing the bad schedule as an explicit sequence, and forcing it with an injection harness until it fails 10 of 10. The tell: two lock acquisitions where there should be one; a check and its dependent mutation in separate critical sections. The fix proof isn't "the test passes now", it's asserting the second actor is mechanically blocked on the lock while the first holds it, so the window can no longer be forced open.

The Heisenbug that dies when observed. Reproduces in prod, vanishes the moment you add a log line or attach a debugger, because your observation perturbed the timing. Cornering it means moving observation out of band: record a history to be analyzed after the run rather than stepping live, use a deterministic substrate where the seed reproduces it with instrumentation fully present, or lean on the race detector's shadow memory (which flags the possibility of a race from happens before analysis, independent of whether the bad timing actually landed this run). You stop trying to watch it happen and start replaying it.

The split brain that reconciles the wrong way. A partition heals and the cluster picks a survivor, the wrong one, or worse, silently merges divergent state. It never reproduces in normal testing because your test network never actually partitions. Corner it with an asymmetric partition (proxy black holing one direction) plus an operation history recording, then a consistency checker to prove whether the post heal state is admissible. The staff move is testing the heal, not just the split, most split brain bugs are in the reconciliation logic, which only runs when the partition ends.

The clock skew conflict resolution. Two replicas take conflicting writes; last write wins keeps the one with the higher timestamp; the "loser" was actually causally later but ran on a node whose wall clock lagged. Data quietly wrong, no error anywhere, and invisible to a virtual clock because a single authoritative fake clock has no skew. Corner it only with seeded fault injection that models divergent clocks across nodes, or by asserting on the conflict resolution rule directly with hand set timestamps that encode the skew. The tell in production: "the update I made stuck, then un stuck."

The backpressure leak. Memory climbs under load, no error, until OOM, because a fast producer is buffering into a slow consumer without bound. Hard because it only appears under sustained realistic load, not in a unit test, and looks like a generic memory leak. Corner it by injecting a deliberately slow consumer (a proxy adding latency, or a test consumer that sleeps) and asserting the producer throttles or sheds rather than buffering, assert on bounded memory or an explicit backpressure signal, not on throughput. The bug is the absence of a signal, so you have to test for the signal's presence.

False trails.

The symptoms below reliably point people at the wrong cause. Knowing them saves days:
"It's flaky, so the test is bad." Sometimes. But an async/distributed test is flaky by nature, it samples an interleaving space, and its flakiness may be faithfully reporting a real, rare bug. Deleting or ing it because it's "flaky" throws away your only detector for a production critical race. Distinguish flaky by bug (fix it) from flaky by nature (gate and seed replay it) before you touch it.
"Adding a sleep fixed it." It did not fix it. It widened the window so the good schedule is now overwhelmingly likely, the bug is 100% still there, now hidden under a timing guess that will flake again under production load or a faster machine. A sleep that "fixes" a race is the strongest possible evidence the race is real and unaddressed.
"The race detector is clean, so there's no race." Only true for data races on the path that ran. Clean output on corrupted state is a pointer toward a logic only race, not exoneration. Reading clean as "no concurrency bug" is the single most common wrong turn in the domain.
"It only fails in CI, so it's a CI infrastructure problem." Usually the opposite: CI runs on different core counts, under different load, with different GOMAXPROCS, so it samples different interleavings than your laptop. "Only in CI" is often CI faithfully hitting a schedule your dev box never does, a signal about your code, not about CI.
"The timeout fired, so the dependency is slow." Maybe the dependency is fine and your timeout is mistuned, or your retry storm is causing the load it's timing out against. A timeout is a symptom of a boundary being crossed; it doesn't tell you which side of the boundary is wrong.
"Both replicas are healthy, so consistency is fine." Each side of a split brain is perfectly healthy in isolation, that's what makes it split brain. Health checks pass on both; the bug is only visible when you compare across them. Per node health is exactly the wrong place to look for divergence.

When to stop debugging.

Root causing an ordering bug can take days, and the system may be actively hurting users while you do it. The staff judgment is knowing when to stop root causing and stabilize, and doing it without destroying the evidence you'll need later.

Mitigate/rollback first when: the bug is corrupting or losing durable data (every minute of debugging is more damage), the blast radius is growing, or the failure is a known bad deploy you can simply revert. Ordering bugs are especially good rollback candidates because they're often load or timing triggered, reverting to a version with a narrower window, or shedding load to change the timing, frequently stops the bleeding even before you understand the mechanism. You are not conceding; you're separating "stop the harm" (minutes) from "understand the cause" (days), which are different jobs on different clocks.

Keep root causing live when: the bug is contained and non corrupting, reproduction is cheap (you already have a failing seed or a forced test), or a blind rollback risks a worse failure than the one you have. A reproducible, contained race is a gift, you rarely get a cleaner shot at it than right now, with the context loaded.

Preserve evidence while you stabilize, this is the part juniors skip and regret. Before you roll back or restart the corrupted process: capture the operation histories (they're the input to any post hoc consistency check), snapshot the divergent state from each replica before they reconcile (post heal, the evidence of how they diverged is gone), record the seed if you have a deterministic substrate (the seed is the reproduction, losing it means losing the bug), and grab logs with timestamps precise enough to reconstruct ordering. A restart that clears the state is a valid mitigation and an evidence catastrophe if you didn't snapshot first. The staff sequence is: snapshot, then stabilize, then root cause from the snapshot, never stabilize in a way that erases the only copy of the failure.

See also.
Tools, the instruments this playbook reaches for, described in depth
Concepts, the route up, rung by rung
Dictionary, every term above, defined
L03, Provoking Races on Purpose, the injection technique behind cornering TOCTOU bugs
L08, Deterministic Simulation Testing, seed as reproduction for the hardest bugs
L09, Linearizability Verification, checking recorded histories against the guarantee
Sibling guides: Concurrency Distributed Systems Debugging


Part 16. Tools.

Testing Async & Distributed Systems: Tools.
The staff engineer's instrument panel, the concrete instruments that turn "a green test is one sample" from a slogan into a workflow, and how to reach for the right one under pressure.

Every tool in this guide exists to do one of four things: take the clock away from wall time, take the interleaving away from the scheduler, take the network away from the real network, or check a recorded history against a named guarantee instead of eyeballing the final state. If you can name which of those four a tool does, you know when to reach for it. This page is the panel, labeled.

The toolbox at a glance.

Core tools, deeply.

Virtual clock / fake timer.

What it is. A controllable, in process stand in for the system clock that the test advances by hand, "advance 30 seconds", instead of waiting on real time. Under the hood it's a scheduler of pending timers; advancing it fires every callback whose deadline you've now passed, synchronously, in order.

How a staff engineer actually uses it. Not as "make the test faster." The real value is that it makes time dependent branches deterministic and enumerable. You stop asking "did the retry fire?" and start driving the clock exactly to (assert no retry yet), then to (assert exactly one retry), then past the cap (assert it stopped retrying). A wall clock test can only prove "eventually something happened"; a virtual clock lets you assert the boundary, which is where timeout and backoff bugs actually live. In JS this is with advanceTimersByTime, or Sinon's clock.tick; in Go you inject a clock interface rather than calling time.Now/time.After directly, because Go's stdlib clock isn't swappable.

One power move. Advance the clock between two concurrent operations to force an expiry to land in a specific spot, e.g. drive a cache entry to expire in the exact window after a reader checked "is it fresh?" but before it read the value. That fuses time travel testing with interleaving injection and reproduces TTL races that are otherwise pure luck.

Blind spot. A virtual clock tells you nothing about whether your real timeouts are tuned correctly for production latency, and nothing about clock skew between machines, it's a single, authoritative, monotonic fiction. Distributed clock disagreement bugs (LWW resolving the "wrong" way because two nodes' wall clocks differ) are invisible here; you need seeded fault injection or a checker for those.

Race detector (, ThreadSanitizer, Helgrind).

What it is. Dynamic analysis that instruments every memory access with shadow memory vector clocks and flags any pair of accesses to the same location with no happens before edge between them where at least one is a write. Go's, C/C++'s ThreadSanitizer, Valgrind's Helgrind, instrumented JVMs.

How a staff engineer actually uses it. Always on in CI for concurrent code, at a 2, 10 no perf cost that is simply the price of admission, and with no illusions about what it proves. The detector only sees the interleaving that actually executed this run. Clean output means "no data race on this path," not "no data race." So a staff engineer runs underneath the stress loop, not instead of it: the stress loop generates many paths, the detector inspects each one. The two together are far stronger than either alone.

One power move. Keep enabled during the stress/soak run specifically, so every one of the N=1000 randomized schedules gets inspected for unsynchronized access, turning a blunt outcome assertion loop into a fine grained race hunt for free.

Blind spot. It cannot see a logic only race condition. A TOCTOU bug built entirely from correctly locked individual operations, check under one lock, act under another, has a happens before edge on every access, so the detector reports nothing while the code is genuinely, reproducibly wrong. This is the single most dangerous false confidence trap in the domain: teams see clean output and ship the overdraft.

Interleaving injection harness.

What it is. Test only synchronization seams, channels, latches, WaitGroups, barriers, injected callbacks, placed at the exact code boundary where you hypothesize the bad ordering happens, so the test can pause actor A mid operation, drive actor B to a chosen point, and release A only then. You remove the scheduler from the decision and drive the schedule by hand.

How a staff engineer actually uses it. Hypothesis first. You write the suspected schedule down as an ordered list of events before touching code, if you can't state it as a sequence, you don't have a hypothesis, you have a hunch. Then you inject the minimum number of seams to force exactly that sequence, and you demand a 10 of 10 failure before the fix and 10 of 10 pass after. The forced test becomes a precise regression guard tied to one historical bug; you keep it forever alongside the stress net.

One power move. After the fix, don't just assert "the old test passes now", move the hook inside the now unified critical section and assert that actor B is mechanically blocked on the lock while A holds it. That proves the schedule you used to force apart can no longer be forced apart, which is a structural guarantee, not a lucky pass.

Blind spot. It proves exactly one schedule. It says nothing about the other nineteen (or nineteen million) in the space, and the instrumentation itself perturbs timing (the probe effect), which can hide or move an unrelated race while you stare at this one. Never let a single green forced test stand in for coverage.

Fault injecting fake broker.

What it is. An in memory message broker test double whose misbehavior, reorder, duplicate, drop, delay, you control explicitly from the test, standing in for Kafka/SQS/RabbitMQ so you can exercise delivery semantics edge cases without real infra.

How a staff engineer actually uses it. To prove idempotency and ordering handling rather than assume it. At least once delivery means duplicates will happen in production; the fake broker lets you redeliver the same message five times and assert the consumer's end state is identical, and deliver messages out of production order to assert the consumer either tolerates it or explicitly rejects it. The staff instinct: make the double misbehave on command per test, not randomly, a random drop broker gives you a flaky suite; a "drop message number 3 exactly" broker gives you a regression test.

One power move. Pair the fake broker with a virtual clock so you can test redelivery after visibility timeout deterministically: enqueue, let the consumer take the message, advance the clock past the visibility timeout, and assert the broker redelivers, no real waiting, fully repeatable.

Blind spot. A fake broker encodes your model of the real broker's semantics. If you believe your queue is exactly once and build the double that way, the double will happily confirm a consumer that breaks under the real system's actual at least once behavior. It tests against your assumptions, not against reality, validate the assumptions with at least one real broker integration test (Testcontainers or similar).

Fault injecting proxy (Toxiproxy, tc/netem).

What it is. A proxy sitting between your caller and a real dependency that injects latency, bandwidth limits, connection drops, or full partitions on command. Toxiproxy (a controllable TCP proxy with per connection "toxics") lives at the app layer; Linux tc with the netem queuing discipline injects delay/loss/reorder at the kernel network layer.

How a staff engineer actually uses it. To bring chaos down from production experiments into CI, safely and repeatably. The target is the caller's resilience machinery: does the timeout fire at the configured bound, does retry back off correctly, does the circuit breaker open and then half open? You script the proxy to add 5s of latency and assert the client gives up at its 2s deadline; you cut the connection mid request and assert clean retry, not a hang. Repeatable because you toggle the fault from the test, not from a human pulling a cable.

One power move. Simulate a partition (not just latency) by having the proxy black hole traffic in one direction only, asymmetric partitions are where split brain and "the leader thinks it's still leader" bugs live, and they're nearly impossible to reproduce any other way.

Blind spot. A proxy fakes the network, not the dependency's internal state. It can drop the connection to your database, but it can't make the database commit then fail to ack, or return stale but well formed data. For those you need the dependency itself in the loop under a deterministic substrate or a Jepsen style setup.

Convergence assertion (poll with timeout / Eventually).

What it is. An assertion that repeatedly polls a condition until it holds or a timeout elapses, failing fast on timeout, the disciplined replacement for.

How a staff engineer actually uses it. As the only acceptable way to assert on an eventually consistent read. A fixed sleep is a bet: too short and it flakes, too long and your suite crawls, and either way it asserts nothing about when convergence actually happened. Eventually with a bounded budget asserts the real condition and surfaces the actual convergence time, so a regression that doubles replication lag shows up as a near timeout instead of hiding under a generous sleep. Extend the same pattern to session guarantees: after a write, Eventually your own read reflects it (read your writes).

One power move. Log the elapsed to converge on success, not just pass/fail. Convergence time trending toward your timeout is an early warning of replication degradation that a boolean assertion throws away.

Blind spot. Eventually only asserts the condition became true and stayed true long enough to observe, it can mask a system that converges, briefly diverges again, and reconverges (a flapping conflict resolution bug), because you sampled during a "good" moment. For that, record a history and run a checker.

Deterministic simulation substrate.

What it is. The whole system run against a simulated network, disk, and clock driven by a single seeded PRNG, so every run, faults included, replays bit for bit from its seed. Pioneered by FoundationDB, adopted by TigerBeetle; Antithesis offers it as a deterministic hypervisor for systems not built for it natively.

How a staff engineer actually uses it. As the highest leverage, highest cost instrument on the panel, you don't retrofit it onto a mature codebase cheaply, which is exactly why L10 argues for building injectable I/O from day one. Once you have it, a failing run's seed is the entire bug report: hand it back to the simulator and get the identical sequence of drops, delays, and process kills every time. You fuzz millions of seeds overnight; each failure is a permanent, replayable regression test.

One power move. When a rare production incident is suspected to be a specific fault ordering, search the seed space for a seed that reproduces the symptom, then bisect the code against that fixed seed, turning a "cannot reproduce" ticket into a deterministic one.

Blind spot. The simulation is only as honest as its models of network, disk, and clock. A disk that never lies about fsync, or a network model missing asymmetric partitions, will give you bit for bit confidence in a world that isn't yours. DST proves your logic against the substrate you built; it can't prove the substrate matches production hardware.

Linearizability / consistency checker.

What it is. A tool that takes a recorded operation history (each op with its call and return time) plus a named consistency model and decides whether the history is admissible under that model, pointing at a specific violation if not. Knossos and Elle ship with Jepsen; Porcupine is a standalone Go linearizability checker.

How a staff engineer actually uses it. To replace "the final balance looked right" with a formal verdict. You record every client operation under an active fault schedule (partitions, kills, clock skew), then let the checker decide whether some valid sequential ordering explains what every client observed. This is the difference between testing that your system usually works and verifying it upholds the guarantee it advertises, and the checker will hand you the exact operations that can't be reconciled, which is a far better bug report than a wrong number.

One power move. Pick the checker to match the guarantee you actually claim, not the strongest one available. Checking a system that only promises read committed against a linearizability model produces noise; Elle is built to check transactional isolation levels specifically, and matching the model to the claim is what makes the verdict actionable.

Blind spot. A checker only judges the histories you fed it. It can't find a violation your fault schedule never provoked, and linearizability checking is NP hard in general, large histories can blow up in time. Clean checker output means "no violation in what we recorded," which is still, unavoidably, sampling.

Choosing under pressure.

"A concurrency test is flaky in CI." First, decide which kind of race: run under the detector to see if it's a data race (fix the missing synchronization) or comes back clean (suspect a logic only TOCTOU). If you can name where the bad ordering is, reach for interleaving injection to make it 10 of 10 reproducible before you touch the fix. Only then a stress loop to confirm you closed the window rather than narrowing it. Do not start by adding a sleep, that's how the flake got here.

"A time dependent test is slow or intermittently fails." Reach for the virtual clock first, always. Almost every slow or flaky timeout/retry/TTL test is a real sleep test in disguise; converting it to an advanceable clock usually fixes both the speed and the flakiness in one move, and lets you assert the boundary you were previously only sampling.

"A consumer might mishandle duplicates or reordering." Fake broker, driven on command, redeliver and reorder deliberately, assert idempotent end state. Add one real broker integration test to validate that your model of the broker's delivery semantics is actually correct.

"We need to know if the cluster upholds its consistency guarantee under faults." This is the heavy end: record operation histories under an active fault schedule (proxy or seeded injection for the faults) and run a consistency checker matched to the exact guarantee you claim. If reproducibility of the failure matters as much as finding it, invest in a deterministic simulation substrate so every failure comes with a replayable seed.

Setup that pays rent.

The staff move is that the incident is not the time to add the instrument. Everything below is configured before you need it, so that when the pager goes off you're reading a panel, not building one.
Injectable clock, network, ID, and randomness from day one. Never call time.Now, open a socket, or generate a UUID directly in domain logic, take them as injected interfaces. This one convention is what makes virtual clocks, fault injection, and (eventually) deterministic simulation possible at all; retrofitting it after the first outage is enormously more expensive than doing it up front. This is L10's whole thesis.
Race detector wired into CI as a standing gate, not a thing someone remembers to run. And wired underneath the stress job specifically, so randomized schedules get inspected.
A stress/soak lane that can burn CPU on demand. A driven or stress utility job you can point at any concurrent test to hunt flakes, tuned so GOMAXPROCS is high enough to actually force preemption, a stress run pinned to one core proves nothing.
Convergence helpers as the house default. A shared Eventually style helper with a sane default budget, so no one reaches for a bare sleep, and so convergence time gets logged for trend watching.
Fault injection points that already exist in the integration harness. A proxy already sitting in front of dependencies in the test topology, dormant until a test asks it to add latency or partition, so injecting a fault is a one line toggle, not a new piece of infrastructure invented mid incident.
Operation history recording ready to switch on. The instrumentation that logs every client op with call/return timestamps, so that when you need to run a checker you already have the histories, you cannot record the history of an incident after it happened.
A stability policy for flaky by nature tests written down before the first probabilistic test lands: stability gates (minimum pass rate over repeated runs), seed replay requirements, and quarantine rules with an expiry so quarantined tests don't rot. This is what keeps a suite that is probabilistic by design from being dismissed as "just flaky."

See also.
Concepts, the route up, rung by rung
Debugging at Staff Level, the playbook for when these instruments are lit up red
Dictionary, every term above, defined
Sibling guides: Concurrency Distributed Systems Testing in CI


Part 17. Dictionary.

Testing Async & Distributed Systems, Dictionary.

Heisenbug, A bug that changes behavior or disappears when you try to observe or reproduce it, typically because timing, instrumentation, or debugging overhead itself perturbs the exact interleaving that triggers it. Common in concurrent and distributed code, where the bug depends on a specific race or ordering rather than a fixed input.

Interleaving space, The full set of possible orderings in which concurrent operations, threads, or messages could execute or arrive relative to each other. A single test run samples one point in this space; most of the space usually goes unexercised.

Sampling vs. proof, The core framing of this guide: a green async/distributed test demonstrates that one interleaving worked once, not that every interleaving in the space is correct. Confusing the two leads to false confidence in code that only happens to pass today.

Virtual clock / fake timer, A controllable, in process substitute for the system clock that a test can advance programmatically (e.g., "advance 30 seconds") instead of waiting on real wall clock time, so timeout and TTL driven code can be exercised instantly and deterministically.

Time travel testing, Testing technique built on a virtual clock where the test jumps the simulated clock forward past timeouts, backoff windows, or expiry boundaries to exercise every time dependent branch without any real sleeps.

Race detector, A tool (e.g., Go's, ThreadSanitizer) that instruments concurrent code at runtime to detect unsynchronized concurrent memory access, confirming a race condition exists (or no longer exists) independent of whether it happened to cause a visible failure in that run.

Deterministic interleaving injection, Deliberately forcing a specific, suspected bad thread or goroutine ordering by inserting synchronization points (barriers, hooks, controlled pauses) into the code under test, so a race that only shows up rarely by chance can be reproduced reliably on demand.

Stress / soak testing, Running a concurrent or distributed operation many times in a tight loop (stress) or over an extended duration (soak) to surface intermittent races, leaks, or degradation that a single run would almost never hit.

Idempotent consumer test, A test proving that a message consumer reaches the same correct end state no matter how many times a given message is redelivered, which is required whenever the messaging system offers at least once (not exactly once) delivery.

Fault injecting fake broker, An in memory or test double message broker whose behavior (reordering, duplicating, dropping messages) can be controlled explicitly by the test, used to exercise a consumer's handling of delivery semantics edge cases without a real message queue.

Out of order delivery test, A test that deliberately delivers messages to a consumer in a different order than they were produced, verifying the consumer either tolerates reordering correctly or explicitly detects and rejects it.

Convergence test, A test for an eventually consistent system that writes to one node/replica and then asserts, within a bounded time budget, that other nodes/replicas eventually observe the same value, replacing a fixed sleep with an explicit, bounded wait on the actual condition.

Eventually assertion (poll with timeout), An assertion pattern that repeatedly polls a condition until it becomes true or a timeout elapses, failing fast on timeout rather than either sleeping a fixed duration or spinning forever.

Session guarantee testing (read your writes), Testing that a client observes its own prior writes on subsequent reads, even in a system that only guarantees eventual (not strong) consistency between replicas in general.

Conflict resolution testing (LWW / CRDT merge), Testing that concurrent, conflicting writes to the same piece of data resolve according to the system's documented rule, last write wins (LWW) by timestamp, or a CRDT merge function, rather than being resolved arbitrarily or inconsistently across replicas.

Fault injecting proxy, A network proxy placed between a test and a real dependency that can inject latency, drop connections, or simulate a partition on command, used to test a caller's timeout, retry, and circuit breaker behavior at the integration layer.

Split brain integration test, A test that simulates a network partition splitting a cluster into two groups that can each still process requests, verifying the system detects and resolves the split correctly rather than producing divergent, unreconciled state.

Backpressure testing, Testing that a system correctly signals, throttles, or sheds load when a downstream consumer is too slow to keep up with an upstream producer, instead of silently buffering without bound or dropping data unexpectedly.

Reconnection / resume testing, Testing that a streaming or realtime client that disconnects and reconnects picks back up from the correct point (no gap, no duplicate replay) rather than losing messages or restarting from scratch.

Multi client ordering test, A test that connects several clients to a fan out or broadcast system simultaneously and verifies that per key or per stream ordering guarantees hold across all of them, not just for a single client in isolation.

Deterministic simulation testing (DST), A technique (popularized by FoundationDB, adopted by TigerBeetle and others) that runs the entire system against a simulated network, disk, and clock driven by a single seeded PRNG, so that any run, faults included, can be replayed bit for bit identically from its seed.

Seeded fault injection, Injecting faults (drops, delays, disk errors, process kills) into a deterministic simulation using randomness derived from a single seed, so the exact same sequence of faults can be reproduced by reusing that seed.

Replay from seed, The property of a deterministic simulation that lets you take the seed from a failing run and re execute it to get the exact same sequence of events, turning a one off failure into a reliably reproducible test case.

Simulated I/O substrate, The fake network, disk, and clock implementations that a deterministic simulation runs the real system logic against, standing in for real I/O so that timing and faults become fully controllable and reproducible.

Operation history recorder, Instrumentation that records every operation a distributed system's clients perform (and when), including operations affected by an active fault schedule, producing the raw history that a consistency checker analyzes afterward.

Linearizability checker, A tool that takes a recorded operation history and an expected consistency model (e.g., linearizability) and determines whether that history is consistent with the model, or points to a specific violation if it is not.

Jepsen style verification, A verification methodology (named for the Jepsen testing project) that combines an active fault schedule (partitions, process kills, clock skew) with an operation history recorder and a consistency checker to prove or disprove a system's claimed guarantees under real faults.

Property based distributed invariant, An invariant about system behavior (e.g., "total balance across accounts never changes") expressed as a property to check against many generated operation sequences and fault schedules, rather than a single hand written example.

Testability by construction, An organizational convention where injectable clock, network, ID generator, and random sources are the default way services are built from the start, so async/distributed testability doesn't require a later retrofit.

Stability gate, A CI policy requiring a test to demonstrate a minimum pass rate or run cleanly across multiple repeated executions before it's trusted to block merges, appropriate for tests that are probabilistic by design.

Quarantine policy, A defined process for temporarily isolating a flaky test from blocking CI while it's investigated, paired with an expiry or ownership rule so quarantined tests don't silently rot forever unfixed.

Flaky by nature test, A test category (async/distributed tests especially) that is inherently probabilistic because it samples from an interleaving or timing space, distinct from a flaky by bug test whose instability indicates a real defect in the code or the test itself.


Part 18. Design.

Design: Testing Async & Distributed Systems.

Cluster: testing
Scope: Testing nondeterminism: fake/controllable clocks, eventual consistency, message ordering, realtime/streaming, race conditions, flaky by nature tests, deterministic simulation.

Ladder (concepts ladder).
sampling vs proof, a passing async/distributed test is one sample from a combinatorial interleaving/ordering space, not a proof of correctness
controllable time, advanceable virtual clocks / time travel testing that fast forward through timeouts, backoff, and TTLs instead of freezing "now"
race provocation, deliberately forcing a suspected bad thread/goroutine interleaving via injected sync points, confirmed with race detector tooling and stress/soak runs
delivery semantics under test, a fault injecting fake broker that reorders, duplicates, and drops messages on command to prove idempotent consumer and ordering handling
convergence testing, replacing "sleep and hope it replicated" with bounded poll until converged assertions, plus testing conflict resolution and session guarantees
network fault injection in ci, fault injecting proxies that simulate partitions/latency at the integration test layer, distinct from production chaos engineering
realtime connection lifecycle testing, simulating multiple streaming clients to test reconnection/resume, backpressure under a slow consumer, and fan out ordering
deterministic simulation testing, running the whole system against a seeded, simulated network/disk/clock substrate so cluster behavior under faults is bit for bit reproducible
correctness verification, recording real operation histories under an active fault schedule and checking them against a named consistency model (Jepsen style, linearizability checkers)
testability by construction, org wide platform convention that injectable clock/network/ID/random sources are the default, not a retrofit
flaky by nature ci policy, stability gates, seed replay requirements, and quarantine rules for a class of test that is probabilistic by design, not by accident

Lessons.

Rubric dimensions.
Identifies every nondeterminism source in an async/distributed code path (time, randomness, ordering, concurrency, network, partial failure) and knows which are already solved by unit level determinism vs. require system level technique
Replaces real sleeps/fixed waits with virtual clocks or bounded observable condition polling, never a longer sleep
Designs a test that deliberately provokes a specific suspected race and confirms both the provocation and the fix with a race detector
Builds or wields a fault injecting harness (fake broker, fault proxy) to test reordering, duplication, drops, latency, and partitions on command
Writes a convergence/'eventually' test for an eventually consistent system without relying on fixed sleeps, and can state the observed convergence window empirically
Tests realtime/streaming reconnection, backpressure, and cross client ordering guarantees, not just the happy path connection
Can explain deterministic simulation testing and judge when it is worth building versus when chaos/integration testing is sufficient
Can design a Jepsen style verification plan (fault schedule, history recorder, consistency checker) for a real, named guarantee
Distinguishes 'flaky because of a real bug the test exposed' from 'flaky because of test design' and applies the correct disposition (fix vs. redesign) rather than reflexive retry
Sets or follows org wide conventions (injectable time/network/IDs) that make async/distributed code testable by construction rather than retrofitted
Can state, under hostile questioning, exactly which guarantees a given test suite verifies versus merely suggests, and what residual risk remains unverified
Knows where CI layer fault injection ends and production chaos engineering begins, and does not conflate the two disciplines or their blast radius rules

Existing guide crosslinks.
distributed systems
concurrency
message queues
writing good tests
integration e2e testing
testing strategy
sre reliability engineering
websockets
testing in ci
debugging
quality assurance

Missing concept guide flagged by design.

None, missing concept guides is empty in the design spec.
