# L08 — Deterministic Simulation Testing: Replacing the World With a Seed

*One seed, one universe: run the whole system against a simulated clock, network, and disk driven by a single PRNG, so cluster behavior under faults is bit-for-bit reproducible and exhaustively fuzzable instead of accidentally sampled.*

## Intuition

Every lesson before this one attacked one axis of nondeterminism with a purpose-built fake: L02 fakes the clock, L04 fakes the broker, L06 fakes the network, L07 fakes a fleet of realtime clients. Each is real progress — but each is also its own bespoke harness, testing its own slice of the system, with its own idea of what "replay this failure" means. Stitch enough of these together and you still can't answer the question that actually matters for a stateful, safety-critical core: "under this exact combination of a slow disk, a partitioned link, and a client retry storm, does the replication protocol ever lose an acknowledged write?" That question spans every axis at once, and no single-purpose fake covers the intersection.

Deterministic simulation testing (DST) is the answer FoundationDB and TigerBeetle converged on independently: instead of building N fakes for N nondeterminism sources, build one simulated universe — clock, network, and disk all driven by a single seeded PRNG — and run your actual production code inside it, with only the I/O boundary swapped out. Every "random" decision the universe makes (when a message arrives, whether it's dropped, when a disk write tears, when a node crashes) is a deterministic function of the seed. Run seed `4821` twice and you get the identical execution, down to the byte, every time.

That one property changes the economics of testing completely. A bug the simulator finds isn't a flaky report you shrug off — it's a seed number. `go run ./sim -seed=4821` reproduces it on demand, forever, on any machine, without a debugger attached, without a race detector slowing things down, without praying the timing lines up again. And because simulated time is free — a simulated cluster-day can execute in milliseconds of wall-clock time, since nothing actually sleeps or waits on a real network — you can run tens of thousands of simulated cluster-years overnight in CI, searching the interleaving space named back in L01 instead of hoping a stray production incident samples it for you. FoundationDB famously ran years of simulated cluster time before their first production deployment and credits the technique with the multi-year stretch where no simulator-missed data-corrupting bug reached production. TigerBeetle builds the same idea into its core development loop with a simulator nicknamed "the VOPR" (a wink at *WarGames*' WOPR), fuzzing millions of simulated transaction-hours per CI run.

The trade is real: DST is the most expensive technique in this guide to build, because it requires the production code itself to be written so every real-world touchpoint is swappable. It is not a drop-in test helper you add to an existing service in an afternoon. It is a capstone investment you make for the one or two components in your system where correctness under faults is the whole point — a replicated log, a consensus core, a storage engine — not something you reach for by default.

## What's actually happening

**Single-threaded simulated time, not "faster real concurrency."** The core trick is to stop using real threads, real sockets, and a real clock altogether, and instead run the entire simulated cluster — every node, every actor — as cooperatively scheduled tasks inside one single-threaded event loop. "Concurrency" becomes an illusion the scheduler produces on purpose: at each step, the scheduler consults the PRNG to decide which of the currently-runnable tasks executes next. Because there is exactly one real thread and every scheduling decision is a PRNG draw, the entire execution — task order, timing, faults — is a pure function of the seed. This is a discrete-event simulation (DES): a priority queue of `(fireAt, event)` pairs, where "now" is whatever the earliest queued event says it is, not a `time.Now()` read.

**The three substrates.** Everything the production code would normally do to touch the outside world gets redirected through an injectable interface with two implementations — a `Real*` one that wraps the OS, and a `Sim*` one the harness controls:

| Substrate | Real implementation | Simulated implementation |
|---|---|---|
| Clock | `time.Now()`, `time.Sleep`, OS timers | Virtual `now` advanced only by the event queue; "sleeping" schedules a future event, it does not block a thread |
| Network | TCP/UDP sockets | In-memory message queues; `Send` schedules a future `deliver` event on the target's inbox, with a PRNG-drawn delay, and possible drop/duplicate/reorder/corrupt |
| Disk | File writes, `fsync` | In-memory byte log with PRNG-drawn partial ("torn") writes, out-of-order flush relative to `fsync` calls, and full corruption on simulated crash |

The point of building all three together, instead of one at a time as earlier lessons do, is that real production bugs live in the *intersection* — a message that arrives late because of simulated network delay, exactly overlapping a disk write that tears because of a simulated crash. Single-axis fakes structurally can't produce that intersection; only a shared substrate driven by one clock can.

**Seeded fault injection.** The PRNG isn't only choosing scheduling order and network jitter — the same draws decide the *fault schedule*: which node crashes and when, which link partitions and for how long, which disk write is torn, which message is dropped versus merely delayed. FoundationDB calls the code-level hooks that expose rare paths to this fault injector `BUGGIFY` — a macro sprinkled through the real codebase that says, in effect, "when running under simulation, let the PRNG decide whether to take the unlikely branch here (retry, timeout, buffer-full) instead of only the common one." This is what makes DST fuzzing rather than a fixed fault scenario: you aren't hand-writing "test partition A-B for 3 seconds," you are handing the PRNG a budget of chaos and letting it compose fault combinations no human would have thought to script.

**Replay from seed.** When an invariant checker (see below) fires during a run, the harness's entire output is one number: the seed. Because nothing in the simulated path reads real wall-clock time, real OS randomness, or performs real I/O, `RunSimulation(seed=4821)` is a pure function — same seed in, byte-identical execution out, every time, on every machine. This converts "a bug we can't reliably repro" into "a one-line CI failure with a rerun command attached," and it's the property that separates DST from ordinary chaos testing (L06): a chaos-engineering fault injection against a live staging cluster produces a story, DST produces a replayable input.

**Scale through cheapness, a search over the interleaving space.** Because simulated time costs nothing, a nightly CI job can execute a huge seed range — 10,000, 100,000 runs — each one a different composition of scheduling order, network fault, and disk fault, each completing in milliseconds because no run actually waits on a timer or a socket. This is literally the interleaving-space search that L01 says a single green test can't perform on its own: DST doesn't eliminate sampling, it makes sampling cheap enough to be exhaustive-in-practice over the fault dimension, and gives you the specific sample (the seed) the moment it finds a violation.

**Where DST sits relative to the rest of this guide:**

| Technique | What it fakes | Reproducible on failure? | Cost to build | When to reach for it |
|---|---|---|---|---|
| Virtual clock (L02) | Time only | Yes, if test is otherwise deterministic | Low | Any timeout/backoff/TTL logic |
| Fault-injecting broker (L04) | One message channel | Usually | Low–medium | Consumer idempotency/ordering |
| Fault-injecting proxy (L06) | Network path to one real dependency | Partially — real dependency still nondeterministic | Medium | Integration-layer partition/latency behavior |
| Chaos engineering (production) | Real infrastructure, real traffic | No — real system, real entropy | Medium (tooling) + high (blast-radius risk) | Validating production resilience assumptions, not correctness proofs |
| Deterministic simulation (this lesson) | Clock + network + disk, whole system | Yes — bit-for-bit, by seed | High — requires I/O injectable by construction | The one or two components whose correctness under faults is the product |

## The workflow

1. **Pick one component with real, statable invariants** — not "the app," a specific subsystem where "this must never happen" is a sentence you can write down (a replicated log, a lease manager, a storage engine's crash-recovery path). DST is not worth building for a component whose worst failure mode is "user sees a spinner."
2. **Inventory every real-world touchpoint the component's code makes**: every `time.Now()`, every socket read/write, every disk write/`fsync`, every `rand`/UUID call. This list becomes your substrate interface surface — anything not on the list is a leak you'll have to find later (see Pitfalls).
3. **Define injectable interfaces** (`Clock`, `Network`, `Disk`, `Random`) and implement `Real*` (thin wrappers over the OS) and `Sim*` (driven by the shared PRNG and event queue) for each. The production binary should compile in either mode from the same business logic — that's the non-negotiable design constraint DST imposes on the code, not just the tests (foreshadows L10's testability-by-construction).
4. **Build the single-threaded deterministic scheduler**: one PRNG, seeded once; one event queue; a loop that pops the earliest event, executes it, and lets that execution enqueue more events. Nothing outside this loop may read time or randomness.
5. **Write invariant checkers as always-on assertions**, run after every event (not just at test teardown) — e.g., "no two nodes ever accept different values for the same log index," "no client-acknowledged write is ever unrecoverable after a single-node crash." These are the safety properties the whole exercise exists to defend.
6. **Build the seeded fault injector** as draws from the same PRNG: per-event odds of message delay/drop/duplicate/reorder, per-write odds of a torn write, per-tick odds of a node crash-and-restart. Tune the odds so faults are rare enough to resemble reality but common enough to actually get exercised across a seed sweep.
7. **Run a seed range in CI** (start with hundreds, grow to tens of thousands once the harness is trusted), fail fast and loud with the exact seed the instant an invariant checker fires.
8. **On failure, replay the seed locally**, step through the deterministic event log, and root-cause with full reproducibility — no debugger heisenbug risk, because observing the replay doesn't change it.
9. **Pin the failing seed as a permanent regression case** in the suite once fixed, so this specific bug can never silently regress (see Pitfalls — an unpinned fix is not a durable fix).

## Produce the artifact

The artifact has three parts: a short design document for the full harness, a minimal working prototype of one component (the substrate + scheduler), and one documented seed that reproduced a real bug.

### Part 1 — Design document (outline)

```
DST Harness for TinyReplica (2-node primary-backup replicated log)

Goal
  Prove: any write the client received an ack for survives a single-node
  crash, regardless of network/disk fault timing.

Substrate
  SimClock  — virtual `now`, advanced only by the event queue
  SimNetwork — inboxes per node; Send() schedules a `deliver` event with
               PRNG-drawn delay; independent PRNG draws for drop/dup/reorder
  SimDisk   — per-node in-memory log; Append() may tear on simulated crash;
               Fsync() is the durability boundary the invariant depends on

Scheduler
  Single event queue, one PRNG (seed as CLI/env input), pop-execute-enqueue
  loop. No goroutine, socket, or timer may exist outside this loop.

Fault injector (draws from the shared PRNG)
  - network: per-message 2% drop, 1% duplicate, 5% reorder-within-100ms
  - disk: per-Append 0.1% torn write, correlated with a crash event
  - process: per-tick 0.05% crash-and-restart of a random node

Invariants (checked after every event)
  INV-1: if Client.Write() returned success, the value is present in at
         least one node's disk log after any single-node crash+restart.
  INV-2: no two nodes ever have divergent values at the same log index.

CI integration
  Nightly: seeds 1..100_000, fail-fast, report seed + event trace on
  violation. Fixed bugs get their seed pinned as `regression_seeds.txt`,
  replayed every run forever.

Replay tooling
  `./sim -seed=N -verbose` re-executes seed N and dumps the full event
  log (schedule + faults) for offline inspection.
```

### Part 2 — Minimal prototype (the substrate + scheduler)

```go
// --- Injectable substrate interfaces ---

type Clock interface {
    Now() SimTime
}

type Network interface {
    Send(from, to NodeID, msg Message)
    Inbox(node NodeID) []Message // drained each time the node runs
}

type Disk interface {
    Append(rec []byte) error
    ReadAll() ([][]byte, error)
}

// --- Deterministic scheduler: one PRNG, one event queue ---

type Event struct {
    FireAt SimTime
    Run    func(sched *Scheduler)
}

type Scheduler struct {
    rng     *rand.Rand // seeded once, from the CLI seed
    now     SimTime
    queue   *EventHeap // priority queue ordered by FireAt
    nodes   map[NodeID]*Node
    faults  *FaultInjector
}

func NewScheduler(seed int64) *Scheduler {
    return &Scheduler{
        rng:   rand.New(rand.NewSource(seed)),
        queue: NewEventHeap(),
    }
}

func (s *Scheduler) Run(until SimTime) {
    for s.queue.Len() > 0 {
        ev := s.queue.Pop()
        if ev.FireAt > until {
            break
        }
        s.now = ev.FireAt
        ev.Run(s) // may enqueue more events; may call s.faults.*
        s.checkInvariants()
    }
}

// SimNetwork.Send draws delay/drop/reorder from the scheduler's one PRNG —
// never from math/rand's global source, and never from real time.
func (n *SimNetwork) Send(sched *Scheduler, from, to NodeID, msg Message) {
    if sched.faults.ShouldDrop(sched.rng) {
        return // message silently lost, deterministically, for this seed
    }
    delay := sched.faults.NetworkDelay(sched.rng) // e.g. 1-50ms, PRNG-drawn
    sched.queue.Push(Event{
        FireAt: sched.now + delay,
        Run: func(s *Scheduler) {
            n.inboxes[to] = append(n.inboxes[to], msg)
        },
    })
}

// SimDisk.Append draws torn-write faults from the same PRNG. A torn write
// truncates the record to a PRNG-chosen prefix length — the classic
// crash-mid-fsync failure mode real disks exhibit.
func (d *SimDisk) Append(sched *Scheduler, rec []byte) error {
    if sched.faults.ShouldTear(sched.rng) {
        n := sched.rng.Intn(len(rec))
        rec = rec[:n] // durable prefix only — the rest never landed
    }
    d.log = append(d.log, rec)
    return nil
}
```

The invariant checker is intentionally simple and runs after *every* event, not just at the end of the run — catching a violation the instant it happens, while the event that caused it is still on top of the trace:

```go
func (s *Scheduler) checkInvariants() {
    for idx := range s.committedIndices() {
        vals := s.valuesAtIndex(idx)
        if !allEqual(vals) {
            s.reportViolation("INV-2: divergent value at index %d, seed=%d", idx, s.seed)
        }
    }
}
```

### Part 3 — A seed that reproduced a bug manual and chaos testing missed

Running the prototype above across seeds `1..50000` in CI, seed **`31847`** failed `INV-1` ("an acknowledged write must survive a single-node crash"). The replayed event trace showed a two-fault intersection:

1. At simulated `t=118ms`, the primary appends the write to its own disk and sends a `Replicate` message to the backup, then acks the client (async replication for latency — the backup ack is not awaited).
2. The `Replicate` message is reordered (a legal, PRNG-drawn network fault) to arrive *after* a later, unrelated heartbeat message already in flight — placing it just outside the backup's window for treating it as "still catching up," so the backup silently drops it as a stale duplicate.
3. At `t=119ms`, before the backup's periodic disk flush, the primary crashes. Its own disk `Append` from step 1 turns out to have been a torn write (the second PRNG-drawn fault, independently chosen, landing in the same tick) — so on restart, the primary's log shows the write truncated.

Neither fault alone breaks the invariant: a torn write on the primary is recoverable from the backup's copy; a reordered/dropped replicate message is recoverable from the primary's own disk. It's the *specific intersection*, at the *specific tick*, that loses the write for good — the client got a success response for data that no longer exists anywhere. Manual QA never found this: reproducing it by hand requires forcing a crash and a network reorder to land in the same ~1ms window, something nobody was going to script by accident. A staging chaos-engineering pass (L06-style partition injection) never found it either, across three separate fault-injection sessions — the failure rate against real infrastructure was empirically under 1-in-20,000 write-crash coincidences, below what a few hours of chaos testing samples. The nightly DST sweep found it on seed `31847` out of 50,000, in under four minutes of wall-clock time, and `./sim -seed=31847` reproduces the identical three-event sequence on demand. The fix — wait for the backup's ack before acking the client, i.e. make replication synchronous for the durability-critical path — was verified by re-running seed `31847` (now green) and then pinning it permanently in `regression_seeds.txt` so a future "let's make replication async again for latency" refactor gets caught immediately instead of silently reintroducing the bug.

## Pitfalls

- **Building DST for the whole system before it's needed.** This is the most expensive technique in the guide — it requires rewriting I/O boundaries across the codebase, not adding a test file. Reserve it for the one or two components where correctness under faults *is* the product (consensus, replication, storage); everywhere else, L02–L07's lighter fakes give most of the value for a fraction of the cost.
- **Nondeterminism leaking in through an un-injected source.** A stray `time.Now()`, an unseeded `math/rand.Intn`, a real `go func()` the scheduler doesn't own, or even map-iteration order in a language that doesn't guarantee it — any of these silently break the "same seed, same execution" guarantee. The harness will *look* like it's working until two "identical" runs of the same seed diverge, and you'll have no idea why. Add a canary check (hash the full event trace at the end of a run; assert two runs of the same seed produce the same hash) to catch this class of leak early, not after a false "unreproducible DST bug" wastes a day.
- **Treating "no invariant violation across 100,000 seeds" as proof of correctness.** DST only catches violations of properties you wrote a checker for. It doesn't invent invariants, and it doesn't validate that your invariants are the *right* ones. This is L01's sampling-vs-proof lesson recurring one level up: DST massively narrows the sampling gap, it doesn't close the "did we ask the right question" gap.
- **Simulated fidelity gap.** The simulated network and disk are models of reality, not reality. If your `Sim*` implementations don't include a fault mode real hardware actually has (silent bit rot, a specific filesystem's `fsync` semantics, a NIC firmware bug, a kernel scheduler quirk), no number of seeds will ever find a bug from that class — the simulator is faithfully exploring the wrong universe. DST complements production chaos engineering (L06) and real operation-history verification (L09); it does not replace either.
- **Finding a bug and not pinning the seed.** A fix verified only by "seed 31847 is green now" is one refactor away from silently reintroducing the same bug with no alarm. The seed that found a real violation belongs in a permanent regression corpus, replayed every CI run forever — that's what converts a one-time debugging win into a durable guarantee.
- **Letting free simulated time hide un-validated real-world timeout values.** Because everything is instant in sim time, it's easy to ship retry/timeout constants that were only ever exercised against the simulator's latency distribution, not production's. Periodically validate the fault injector's delay/drop/tear probabilities and latency distributions against real telemetry, or the simulation quietly drifts away from reality.
- **Reaching for DST as a substitute for the rest of this guide.** It is a capstone for a narrow, invariant-rich core. The realtime-client testing in L07, the convergence testing in L05, the message-ordering testing in L04 are each cheaper and more targeted for the layers they cover — don't rebuild all of them inside a simulator when a purpose-built fake already answers the question.

## Terms used

- **Deterministic simulation testing (DST)** — running the whole system (or one critical component) against a simulated clock/network/disk substrate driven by a single seeded PRNG, so any execution — including its faults — is a pure, replayable function of the seed.
- **Simulated I/O substrate** — the `Sim*` implementations of the clock, network, and disk interfaces that stand in for the real OS/hardware inside the simulation; the thing the production code is compiled or configured against in simulation mode instead of the real world.
- **Seeded fault injection** — drawing not just timing/ordering but the fault schedule itself (drops, torn writes, crashes) from the same PRNG that drives scheduling, so a given seed reproducibly composes both a specific interleaving and a specific set of faults.
- **Replay from seed** — the property that re-running the harness with the same seed reproduces the identical execution, because nothing in the simulated path reads real time, real randomness, or performs real I/O; turns "we can't repro this" into a rerun command.
- **Discrete-event simulation (DES)** — the scheduling architecture underlying DST: a single-threaded loop popping the earliest event off a priority queue and executing it, with "now" defined by the event, not a wall-clock read.
- **BUGGIFY-style hooks** — code-level injection points (named for FoundationDB's macro) that let the fault injector probabilistically force an unlikely branch (a retry path, a full buffer, a stale-duplicate check) only when running under simulation.
- **Invariant checker / safety property** — an always-on assertion evaluated after every simulated event (not just at test teardown) that encodes a "this must never happen" property of the system under test; the actual thing DST is defending.
- **Regression seed corpus** — the pinned list of seeds that previously reproduced real bugs, replayed on every CI run forever so a fix can never silently regress without the exact fault composition that originally broke it being re-exercised.

## Going deeper

- **[[./L01-sampling-not-proof.md]]** — DST is the strongest practical answer to L01's problem: instead of hoping a test samples the dangerous interleaving, you make the sample space cheap enough to search exhaustively and every found violation reproducible by seed.
- **[[./L02-virtual-clocks.md]]** — the `SimClock` here is a virtual clock taken further: its advance amount and step count are seed-derived, not manually driven by a test script.
- **[[./L03-provoking-races.md]]** — race provocation forces one suspected-bad interleaving by hand; DST searches the whole interleaving-and-fault space automatically and reproduces whatever it finds.
- **[[./L04-message-ordering-delivery.md]]** — the `SimNetwork`'s drop/duplicate/reorder logic is the same delivery-semantics fault model as L04's fake broker, generalized into the shared substrate.
- **[[./L05-eventual-consistency.md]]** — convergence and conflict-resolution invariants are exactly the kind of always-on checker DST runs after every event, rather than a one-shot "poll until converged" test.
- **[[./L06-network-fault-injection.md]]** — the CI-layer/production-chaos distinction from L06 applies here too, sharpened: DST is white-box and simulated (cheap, exhaustive, deterministic), chaos engineering is black-box and real (expensive, sampled, irreplaceable for fidelity gaps).
- **[[./L07-realtime-streaming-testing.md]]** — reconnection and backpressure scenarios are naturally expressible as simulated-network fault sequences once a component has a DST harness.
- **[[./L09-linearizability-verification.md]]** — DST's inline invariant checkers are one route to correctness verification; L09 covers the complementary route (recording real histories and checking them post hoc against a named consistency model), useful when you can't or haven't built a full simulation harness.
- **[[./L10-testability-by-construction.md]]** — the injectable-substrate requirement this lesson imposes on production code (Clock/Network/Disk as interfaces, no direct OS calls in business logic) is the concrete, load-bearing example of what "testability by construction" means org-wide.

Related guides in this corpus: [[../distributed-systems/_index.md]] for the replication/consensus protocols DST is usually built to defend; [[../concurrency/_index.md]] for the single-threaded-scheduler-simulating-concurrency technique itself; [[../message-queues/_index.md]] for the delivery-fault model the simulated network generalizes; [[../testing-strategy/_index.md]] for where a multi-month DST investment fits in an overall test pyramid; [[../testing-in-ci/_index.md]] for running large seed sweeps as a nightly (not per-PR) CI job; [[../sre-reliability-engineering/_index.md]] for how simulated fault findings relate to production incident postmortems; [[../debugging/_index.md]] for replay-driven root-causing once a seed is in hand; and [[../quality-assurance/_index.md]] for justifying this investment to a team that hasn't built one before.
