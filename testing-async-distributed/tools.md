# Testing Async & Distributed Systems: Tools

> The staff engineer's instrument panel — the concrete instruments that turn "a green test is one sample" from a slogan into a workflow, and how to reach for the right one under pressure.

Every tool in this guide exists to do one of four things: **take the clock away from wall time**, **take the interleaving away from the scheduler**, **take the network away from the real network**, or **check a recorded history against a named guarantee instead of eyeballing the final state**. If you can name which of those four a tool does, you know when to reach for it. This page is the panel, labeled.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Virtual clock / fake timer** | "Does my timeout / backoff / TTL / retry branch actually fire, and fire correctly?" | Any test that would otherwise `sleep` to wait out a time boundary. First thing you install. |
| **Race detector** (`-race`, ThreadSanitizer, Helgrind) | "Did two goroutines/threads touch the same memory unsynchronized on the path that just ran?" | Always-on in CI for concurrent code. Confirms/denies a *data* race — not a logic race. |
| **Interleaving-injection harness** (channels, latches, barriers) | "Does this one specific bad schedule I suspect actually corrupt state?" | When you have a *hypothesis* about where the race is and want a 10-of-10 reproduction. |
| **Schedule-exploration frameworks** (jcstress, Rust `loom`) | "Across *all* interleavings of this small critical section, does any forbidden outcome occur?" | Small, hot critical sections where you want near-exhaustive coverage, not a sample. |
| **Stress / soak runner** (`go test -count`, `x/tools/cmd/stress`) | "Is there *any* schedule I didn't think of that breaks this?" | After a fix, and as a standing fuzzing net for interleavings you never hypothesized. |
| **Fault-injecting fake broker** (in-memory test double) | "Does my consumer stay correct when messages reorder / duplicate / drop?" | Unit/integration testing delivery semantics without standing up real infra. |
| **Fault-injecting proxy** (Toxiproxy, `tc`/netem) | "Does my *caller* survive latency, partition, and connection drops to a real dependency?" | Integration layer — timeout, retry, circuit-breaker behavior against a real (or real-ish) server. |
| **Convergence assertion** (poll-with-timeout / `Eventually`) | "Did the replicas actually agree within a bounded budget?" | Any eventually-consistent read. Replaces every `sleep-then-assert`. |
| **Deterministic simulation substrate** (FoundationDB-style, TigerBeetle, Antithesis) | "Can I replay this exact multi-node failure bit-for-bit from a seed?" | Whole-system correctness where reproducibility is worth a large upfront investment. |
| **Linearizability / consistency checker** (Knossos, Elle, Porcupine) | "Is this recorded operation history actually consistent with the guarantee I claim?" | After recording histories under an active fault schedule — the Jepsen move. |

## Core tools, deeply

### Virtual clock / fake timer

**What it is.** A controllable, in-process stand-in for the system clock that the test advances by hand — "advance 30 seconds" — instead of waiting on real time. Under the hood it's a scheduler of pending timers; advancing it fires every callback whose deadline you've now passed, synchronously, in order.

**How a staff engineer actually uses it.** Not as "make the test faster." The real value is that it makes time-dependent branches *deterministic and enumerable*. You stop asking "did the retry fire?" and start driving the clock exactly to `t = backoff₁ − 1ms` (assert no retry yet), then to `t = backoff₁` (assert exactly one retry), then past the cap (assert it stopped retrying). A wall-clock test can only prove "eventually something happened"; a virtual clock lets you assert the *boundary*, which is where timeout and backoff bugs actually live. In JS this is `jest.useFakeTimers()` with `advanceTimersByTime`, or Sinon's `clock.tick`; in Go you inject a clock interface rather than calling `time.Now`/`time.After` directly, because Go's stdlib clock isn't swappable.

**One power move.** Advance the clock *between* two concurrent operations to force an expiry to land in a specific spot — e.g. drive a cache entry to expire in the exact window after a reader checked "is it fresh?" but before it read the value. That fuses time-travel testing with interleaving injection and reproduces TTL-races that are otherwise pure luck.

**Blind spot.** A virtual clock tells you *nothing* about whether your real timeouts are tuned correctly for production latency, and nothing about clock *skew between machines* — it's a single, authoritative, monotonic fiction. Distributed clock-disagreement bugs (LWW resolving the "wrong" way because two nodes' wall clocks differ) are invisible here; you need seeded fault injection or a checker for those.

### Race detector (`-race`, ThreadSanitizer, Helgrind)

**What it is.** Dynamic analysis that instruments every memory access with shadow-memory vector clocks and flags any pair of accesses to the same location with no happens-before edge between them where at least one is a write. Go's `-race`, C/C++'s ThreadSanitizer, Valgrind's Helgrind, instrumented JVMs.

**How a staff engineer actually uses it.** Always on in CI for concurrent code, at a 2–10× perf cost that is simply the price of admission — and with **no illusions about what it proves**. The detector only sees the interleaving that actually executed this run. Clean output means "no data race *on this path*," not "no data race." So a staff engineer runs `-race` *underneath* the stress loop, not instead of it: the stress loop generates many paths, the detector inspects each one. The two together are far stronger than either alone.

**One power move.** Keep `-race` enabled during the stress/soak run specifically, so every one of the N=1000 randomized schedules gets inspected for unsynchronized access — turning a blunt outcome-assertion loop into a fine-grained race hunt for free.

**Blind spot.** It cannot see a **logic-only race condition**. A TOCTOU bug built entirely from correctly-locked individual operations — check under one lock, act under another — has a happens-before edge on every access, so the detector reports nothing while the code is genuinely, reproducibly wrong. This is the single most dangerous false-confidence trap in the domain: teams see clean `-race` output and ship the overdraft.

### Interleaving-injection harness

**What it is.** Test-only synchronization seams — channels, latches, `WaitGroup`s, barriers, injected callbacks — placed at the exact code boundary where you hypothesize the bad ordering happens, so the test can pause actor A mid-operation, drive actor B to a chosen point, and release A only then. You remove the scheduler from the decision and drive the schedule by hand.

**How a staff engineer actually uses it.** Hypothesis-first. You write the suspected schedule down as an ordered list of events *before* touching code — if you can't state it as a sequence, you don't have a hypothesis, you have a hunch. Then you inject the minimum number of seams to force exactly that sequence, and you demand a 10-of-10 failure before the fix and 10-of-10 pass after. The forced test becomes a precise regression guard tied to one historical bug; you keep it forever alongside the stress net.

**One power move.** After the fix, don't just assert "the old test passes now" — move the hook *inside* the now-unified critical section and assert that actor B is *mechanically blocked on the lock* while A holds it. That proves the schedule you used to force apart can no longer be forced apart, which is a structural guarantee, not a lucky pass.

**Blind spot.** It proves exactly one schedule. It says nothing about the other nineteen (or nineteen million) in the space, and the instrumentation itself perturbs timing (the probe effect), which can hide or move an unrelated race while you stare at this one. Never let a single green forced test stand in for coverage.

### Fault-injecting fake broker

**What it is.** An in-memory message-broker test double whose misbehavior — reorder, duplicate, drop, delay — you control explicitly from the test, standing in for Kafka/SQS/RabbitMQ so you can exercise delivery-semantics edge cases without real infra.

**How a staff engineer actually uses it.** To *prove* idempotency and ordering handling rather than assume it. At-least-once delivery means duplicates *will* happen in production; the fake broker lets you redeliver the same message five times and assert the consumer's end state is identical, and deliver messages out of production order to assert the consumer either tolerates it or explicitly rejects it. The staff instinct: make the double misbehave on *command* per-test, not randomly — a random-drop broker gives you a flaky suite; a "drop message #3 exactly" broker gives you a regression test.

**One power move.** Pair the fake broker with a virtual clock so you can test redelivery-after-visibility-timeout deterministically: enqueue, let the consumer take the message, advance the clock past the visibility timeout, and assert the broker redelivers — no real waiting, fully repeatable.

**Blind spot.** A fake broker encodes *your model* of the real broker's semantics. If you believe your queue is exactly-once and build the double that way, the double will happily confirm a consumer that breaks under the real system's actual at-least-once behavior. It tests against your assumptions, not against reality — validate the assumptions with at least one real-broker integration test (Testcontainers or similar).

### Fault-injecting proxy (Toxiproxy, `tc`/netem)

**What it is.** A proxy sitting between your caller and a real dependency that injects latency, bandwidth limits, connection drops, or full partitions on command. Toxiproxy (a controllable TCP proxy with per-connection "toxics") lives at the app layer; Linux `tc` with the `netem` queuing discipline injects delay/loss/reorder at the kernel network layer.

**How a staff engineer actually uses it.** To bring chaos *down* from production experiments into CI, safely and repeatably. The target is the *caller's* resilience machinery: does the timeout fire at the configured bound, does retry back off correctly, does the circuit breaker open and then half-open? You script the proxy to add 5s of latency and assert the client gives up at its 2s deadline; you cut the connection mid-request and assert clean retry, not a hang. Repeatable because you toggle the fault from the test, not from a human pulling a cable.

**One power move.** Simulate a *partition* (not just latency) by having the proxy black-hole traffic in one direction only — asymmetric partitions are where split-brain and "the leader thinks it's still leader" bugs live, and they're nearly impossible to reproduce any other way.

**Blind spot.** A proxy fakes the *network*, not the *dependency's internal state*. It can drop the connection to your database, but it can't make the database commit-then-fail-to-ack, or return stale-but-well-formed data. For those you need the dependency itself in the loop under a deterministic substrate or a Jepsen-style setup.

### Convergence assertion (poll-with-timeout / `Eventually`)

**What it is.** An assertion that repeatedly polls a condition until it holds or a timeout elapses, failing fast on timeout — the disciplined replacement for `sleep(2s); assert`.

**How a staff engineer actually uses it.** As the *only* acceptable way to assert on an eventually-consistent read. A fixed sleep is a bet: too short and it flakes, too long and your suite crawls, and either way it asserts nothing about *when* convergence actually happened. `Eventually` with a bounded budget asserts the real condition and surfaces the actual convergence time, so a regression that doubles replication lag shows up as a near-timeout instead of hiding under a generous sleep. Extend the same pattern to session guarantees: after a write, `Eventually` your own read reflects it (read-your-writes).

**One power move.** Log the elapsed-to-converge on success, not just pass/fail. Convergence *time* trending toward your timeout is an early warning of replication degradation that a boolean assertion throws away.

**Blind spot.** `Eventually` only asserts the condition *became* true and stayed true long enough to observe — it can mask a system that converges, briefly diverges again, and reconverges (a flapping conflict-resolution bug), because you sampled during a "good" moment. For that, record a history and run a checker.

### Deterministic simulation substrate

**What it is.** The whole system run against a *simulated* network, disk, and clock driven by a single seeded PRNG, so every run — faults included — replays bit-for-bit from its seed. Pioneered by FoundationDB, adopted by TigerBeetle; Antithesis offers it as a deterministic hypervisor for systems not built for it natively.

**How a staff engineer actually uses it.** As the highest-leverage, highest-cost instrument on the panel — you don't retrofit it onto a mature codebase cheaply, which is exactly why L10 argues for building injectable I/O from day one. Once you have it, a failing run's *seed* is the entire bug report: hand it back to the simulator and get the identical sequence of drops, delays, and process kills every time. You fuzz millions of seeds overnight; each failure is a permanent, replayable regression test.

**One power move.** When a rare production incident is suspected to be a specific fault ordering, search the seed space for a seed that reproduces the *symptom*, then bisect the code against that fixed seed — turning a "cannot reproduce" ticket into a deterministic one.

**Blind spot.** The simulation is only as honest as its models of network, disk, and clock. A disk that never lies about `fsync`, or a network model missing asymmetric partitions, will give you bit-for-bit confidence in a world that isn't yours. DST proves your logic against the substrate you built; it can't prove the substrate matches production hardware.

### Linearizability / consistency checker

**What it is.** A tool that takes a recorded operation history (each op with its call and return time) plus a named consistency model and decides whether the history is *admissible* under that model, pointing at a specific violation if not. Knossos and Elle ship with Jepsen; Porcupine is a standalone Go linearizability checker.

**How a staff engineer actually uses it.** To replace "the final balance looked right" with a formal verdict. You record every client operation under an *active* fault schedule (partitions, kills, clock skew), then let the checker decide whether *some* valid sequential ordering explains what every client observed. This is the difference between testing that your system usually works and verifying it upholds the guarantee it *advertises* — and the checker will hand you the exact operations that can't be reconciled, which is a far better bug report than a wrong number.

**One power move.** Pick the checker to match the guarantee you actually claim, not the strongest one available. Checking a system that only promises read-committed against a linearizability model produces noise; Elle is built to check transactional isolation levels specifically, and matching the model to the claim is what makes the verdict actionable.

**Blind spot.** A checker only judges the histories you fed it. It can't find a violation your fault schedule never provoked, and linearizability checking is NP-hard in general — large histories can blow up in time. Clean checker output means "no violation in what we recorded," which is still, unavoidably, sampling.

## Choosing under pressure

**"A concurrency test is flaky in CI."** First, decide *which kind* of race: run under the detector to see if it's a data race (fix the missing synchronization) or comes back clean (suspect a logic-only TOCTOU). If you can name where the bad ordering is, reach for interleaving injection to make it 10-of-10 reproducible before you touch the fix. Only then a stress loop to confirm you closed the window rather than narrowing it. Do **not** start by adding a sleep — that's how the flake got here.

**"A time-dependent test is slow or intermittently fails."** Reach for the virtual clock first, always. Almost every slow-or-flaky timeout/retry/TTL test is a real-sleep test in disguise; converting it to an advanceable clock usually fixes both the speed and the flakiness in one move, and lets you assert the boundary you were previously only sampling.

**"A consumer might mishandle duplicates or reordering."** Fake broker, driven on command — redeliver and reorder deliberately, assert idempotent end state. Add one real-broker integration test to validate that your model of the broker's delivery semantics is actually correct.

**"We need to know if the cluster upholds its consistency guarantee under faults."** This is the heavy end: record operation histories under an active fault schedule (proxy or seeded injection for the faults) and run a consistency checker matched to the exact guarantee you claim. If reproducibility of the *failure* matters as much as finding it, invest in a deterministic simulation substrate so every failure comes with a replayable seed.

## Setup that pays rent

The staff move is that **the incident is not the time to add the instrument.** Everything below is configured *before* you need it, so that when the pager goes off you're reading a panel, not building one.

- **Injectable clock, network, ID, and randomness from day one.** Never call `time.Now`, open a socket, or generate a UUID directly in domain logic — take them as injected interfaces. This one convention is what makes virtual clocks, fault injection, and (eventually) deterministic simulation *possible at all*; retrofitting it after the first outage is enormously more expensive than doing it up front. This is L10's whole thesis.
- **Race detector wired into CI as a standing gate**, not a thing someone remembers to run. And wired *underneath* the stress job specifically, so randomized schedules get inspected.
- **A stress/soak lane that can burn CPU on demand.** A `-count`-driven or `stress`-utility job you can point at any concurrent test to hunt flakes, tuned so `GOMAXPROCS` is high enough to actually force preemption — a stress run pinned to one core proves nothing.
- **Convergence helpers as the house default.** A shared `Eventually`-style helper with a sane default budget, so no one reaches for a bare sleep, and so convergence *time* gets logged for trend-watching.
- **Fault-injection points that already exist in the integration harness.** A proxy already sitting in front of dependencies in the test topology, dormant until a test asks it to add latency or partition — so injecting a fault is a one-line toggle, not a new piece of infrastructure invented mid-incident.
- **Operation-history recording ready to switch on.** The instrumentation that logs every client op with call/return timestamps, so that when you need to run a checker you already have the histories — you cannot record the history of an incident *after* it happened.
- **A stability policy for flaky-by-nature tests** written down *before* the first probabilistic test lands: stability gates (minimum pass rate over repeated runs), seed-replay requirements, and quarantine rules with an expiry so quarantined tests don't rot. This is what keeps a suite that is probabilistic *by design* from being dismissed as "just flaky."

## See also

- [Concepts](./concepts.md) — the route up, rung by rung
- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments are lit up red
- [Dictionary](./dictionary.md) — every term above, defined
- Sibling guides: [Concurrency](../concurrency/_index.md) · [Distributed Systems](../distributed-systems/_index.md) · [Testing in CI](../testing-in-ci/_index.md)
