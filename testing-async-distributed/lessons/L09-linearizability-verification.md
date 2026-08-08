# L09 — Verifying the Guarantee: Linearizability Checkers and History-Based Testing

*Go past "seems to work" — record real operation histories under an active fault schedule and run them through a consistency checker to prove or disprove the exact guarantee claimed.*

## Intuition

Every other lesson in this guide ends the same way: you inject a fault, watch the system, and check that nothing looked wrong. No errors, no timeouts, no obviously stale value in the one place you happened to look. That's a real signal, and it's not nothing — but it is not what "linearizable reads on this key" actually promises. That claim isn't "reads usually return something reasonable." It's a precise, falsifiable statement about *every* operation any client ever issues: that each one appears to take effect atomically at some instant between when it was sent and when the response came back, and that those instants can be arranged into a single global order consistent with real time. You cannot verify a claim shaped like that by eyeballing a handful of requests. You verify it by recording *everything* every client did — with real invocation and completion times — and asking an algorithm whether any valid global order could explain what was observed. If no such order exists, the guarantee is broken, full stop, and you have the exact sequence of operations that proves it.

This is the methodology Kyle Kingsbury built into the Jepsen framework, and "Jepsen-style verification" has become the general name for the pattern even outside that specific tool: hammer a real, faulted cluster with concurrent operations from multiple clients, record a precise operation history independent of the system under test, and run that history through a model checker that either produces a valid linearization or proves none exists. It's the difference between "we ran a chaos test and nothing crashed" and "we can mathematically demonstrate this specific read returned a value that no legal ordering of events could have produced."

The uncomfortable part: most systems that advertise linearizability have never actually been checked this way. Teams test the happy path, test a partition-and-heal integration scenario (L06) that asserts "the client eventually got a response," and call the consistency guarantee validated. It usually isn't. Stale-leader reads, split-brain writes, and lost acknowledgments during leadership handoff are exactly the class of bug that produces a system which looks fine under every test that isn't specifically checking real-time ordering — and looks catastrophically broken to a linearizability checker, because the checker doesn't care whether the response "seemed right." It cares whether a legal order exists at all.

## What's actually happening

**Consistency models are promises about order, and they come in a strict hierarchy.** Serializability says transactions behave *as if* run one at a time in some order, with no constraint on which order — useful, but it says nothing about wall-clock time, so a serializable system can legally reorder operations that a human watching would swear happened in a specific sequence. Sequential consistency adds "every process sees operations in the same order," but still doesn't require that order to respect real time. Linearizability is the strong one: every operation must appear to happen at a single, real, physical instant between its invocation and its completion, and the global order of those instants must be consistent with real time whenever two operations don't overlap. If your write to `x` fully completes before my read of `x` even begins, linearizability guarantees my read sees your write (or something later) — no exceptions, no "eventually." That's the specific, checkable promise this lesson is about. (Session guarantees like read-your-writes from L05 are a weaker, per-client version of this same idea; linearizability is the system-wide version.)

**An operation history is the raw material, and it has a very specific shape.** For every request any client issues, you need: which process/client issued it, what operation it was (`read`, `write`, `cas`, on what key, with what arguments), the real time it was invoked, the real time it completed, and what it returned — including the crucial case where it *never definitively returned*, because the connection dropped or timed out. A history is not a log of "what the server did" (you often can't know that from outside); it's a log of "what each client observed," which is the only thing you actually need for a checker, because linearizability is defined entirely in terms of client-observable invocation/completion intervals.

**Concurrent operations are the ones whose intervals overlap in real time.** If op A's completion happens strictly before op B's invocation, real-time order fixes A before B — no checker needs to search anything there. But if A and B overlap at all (A is still in flight when B starts, or vice versa), either order is *legal* under linearizability, and the checker has to consider both when hunting for a valid global order. The more concurrent operations you push into a history, the larger the space of orderings a checker has to search — which is why linearizability checking is a genuinely hard computational problem (proven NP-complete by Gibbons and Korach), not just a fiddly implementation detail. This is also exactly why the artifact you produce for this lesson needs a workload with real concurrency in it — a history where every client waited politely for the previous one to finish proves almost nothing, for the same reason a sequential "concurrent" write test in L05 proved nothing about conflict resolution.

**Indeterminate operations are the detail every homegrown version of this gets wrong.** When a client's request times out or the connection drops mid-flight, you genuinely do not know whether the write applied on the server before the failure or not. The correct move — and the one Jepsen encodes as an `:info` result — is to treat that operation's completion as *unknown*, meaning its interval effectively extends to infinity (or at least to the end of the test), so the checker must consider both "it happened" and "it didn't happen" as legal possibilities when searching for an ordering. Silently dropping timed-out operations from the history, or worse, assuming they failed and asserting the value was never written, systematically hides real violations (a write that actually landed, silently) or manufactures fake ones (treating a legitimately-applied-but-slow-to-ack write as if it never happened). Handling indeterminate results correctly is not optional polish; get it wrong and every result the checker produces is untrustworthy.

**Checkers work by modeling the abstract data type and searching for a witness ordering.** You don't hand a checker raw application logic — you hand it a small, precise model of how the object *should* behave: a register model says `read` returns the value of the last `write`, and `cas(old, new)` only succeeds if the current value equals `old`. The checker (classically, Wing & Gong's algorithm; in practice, tools like **Knossos** — Jepsen's original checker — or **Porcupine**, a much faster reimplementation used widely because Knossos chokes on long histories) searches for *some* interleaving of the recorded operations that (a) respects every real-time ordering constraint from non-overlapping operations and (b) is a legal execution of the model. Find one, and the history is linearizable — full stop, this run. Fail to find one after an exhaustive search, and the checker hands back a **minimal counterexample**: the smallest sub-sequence of operations it could not reconcile with any legal order, which is your bug report.

**Not every guarantee reduces to a single-register model.** If the real claim is about multi-key transactions (serializability, snapshot isolation, "read committed"), a register-per-key checker is the wrong tool — you need something like **Elle**, which builds a dependency graph across an entire transactional history and looks for cycles that correspond to named isolation anomalies (dirty reads, lost updates, write skew — the Adya taxonomy). Using the wrong model doesn't just under-test; it can pass histories that clearly violate the guarantee you actually sold, because the checker was never looking for that class of violation in the first place. Matching the checker to the exact claimed guarantee is as load-bearing as running the checker at all.

**Property-based distributed invariants generalize past "did this look like a register."** Some guarantees don't map cleanly onto a named consistency model at all — "total money across all accounts is conserved," "no order ever ships with a null customer ID," "a message is never delivered to two different partitions." For these, you write the invariant as a predicate over the recorded history (or over periodic snapshots of system state) and use a property-based generator to throw large, randomized, genuinely concurrent operation sequences at the system, shrinking any failing sequence down to the smallest one that still reproduces the violation. This is the same "generate broadly, shrink to minimal" discipline property-based testing brings to single-process code, aimed instead at a distributed operation history.

## The workflow

1. **Name the exact guarantee, not a vague label.** "Linearizable reads and writes on a single key" is checkable. "Strongly consistent" is not — it doesn't tell you which model to check against.
2. **Instrument a history recorder that lives outside the system under test.** It talks to the cluster as an ordinary client, over the same network path real clients use, and logs invoke/complete times using its own local clock — never the server's internal clock, and never a clock you're deliberately skewing as part of the fault schedule.
3. **Build a workload generator that creates real concurrency.** Multiple client processes issuing overlapping `read`/`write`/`cas` calls against a small set of hot keys — few enough keys that operations actually collide, because a workload spread across a million distinct keys never produces the overlapping intervals a checker needs to test anything interesting.
4. **Design the fault schedule (the "nemesis").** Decide, on a timeline, what gets broken, when, and for how long: partitions, process pauses, hard kills, clock skew, one-way (asymmetric) network drops. Faults should overlap with active workload traffic, not run between clean sequential phases.
5. **Run workload and nemesis concurrently, recording continuously.** The history file and a separate fault-timeline log (what broke, when, what healed, when) are both artifacts of the run — you'll need to line them up afterward to explain *why* a violation happened, not just *that* it happened.
6. **Pick or build the checker and model that matches the named guarantee from step 1.** Register model + Knossos/Porcupine for single-key linearizability; Elle for multi-key transactional isolation; a custom property checker for domain invariants that don't fit a named model.
7. **Run the checker offline against the recorded history.** This is a batch job, not a live assertion inside the test — the whole point is that the checker gets to do an expensive, exhaustive-ish search after the fact, unconstrained by the fault run's real-time deadlines.
8. **Treat "no linearization found" as a first-class, reproducible bug report** — attach the raw history, the fault timeline, and the checker's minimal counterexample together, so anyone can see exactly which operations couldn't be reconciled and under which fault.
9. **Repeat across multiple seeds and fault schedules before trusting a clean result**, and re-run after any change to leadership/lease/replication code. One clean history is a sample, exactly as in L01 — it proves this run didn't hit the bad interleaving, not that the bad interleaving can't occur.

## Produce the artifact

**The guarantee under test:** "Reads and writes on any single key in the config store are linearizable" — a 5-node Raft-backed KV cluster (think etcd/Consul-shaped), fronted by a client library that talks to whichever node currently claims leadership.

**1. The fault schedule.**

| t (offset) | Fault | Mechanism | Duration | Why this fault, specifically |
|---|---|---|---|---|
| 0s | none — warmup | generator ramps to 8 concurrent clients on 3 hot keys | — | establish a clean baseline history segment for comparison |
| 10s | symmetric partition, isolates leader + 1 follower (minority) | `iptables -A INPUT/OUTPUT -j DROP` between the two groups | 15s | forces a leadership election; tests whether the isolated old leader keeps serving reads |
| 25s | partition heals | `iptables -F` | — | tests reconciliation: does the old leader step down and catch up before serving again? |
| 40s | process pause on the new leader | `kill -STOP` then `kill -CONT` after 5s | 5s | simulates a GC pause / VM stall; tests whether followers correctly detect the stall and re-elect rather than waiting indefinitely |
| 50s | clock skew, two followers jump +30s | `date -s '+30 seconds'`, held, then reset | 20s | tests whether lease/lock timing depends on synchronized wall clocks rather than monotonic local time |
| 70s | hard kill on current leader | `kill -9`, node restarts and rejoins 10s later | until rejoin | tests crash recovery: no split-brain, no accepted writes lost |
| 90s | asymmetric partition — leader can send, can't receive acks | one-directional `iptables DROP` on the ack path only | 15s | the classic "leader thinks it's still leader" scenario; tests fencing, not just connectivity |
| 110s | end faults, drain in-flight ops, stop generator | — | — | close the history cleanly so every op is either `:ok`, `:fail`, or `:info` |

**2. The history recorder.** Runs as its own process per client, logs newline-delimited JSON, one line per invocation and one per completion, using a monotonic local clock:

```json
{"process": 3, "type": "invoke", "f": "write", "key": "cfg:feature-x", "value": 2, "req_id": "a91f", "invoke_ns": 100234000}
{"process": 3, "type": "ok",     "f": "write", "key": "cfg:feature-x", "value": 2, "req_id": "a91f", "complete_ns": 120884000, "node": "n2"}
{"process": 7, "type": "invoke", "f": "read",  "key": "cfg:feature-x", "req_id": "c410", "invoke_ns": 150102000}
{"process": 7, "type": "ok",     "f": "read",  "key": "cfg:feature-x", "value": 1, "req_id": "c410", "complete_ns": 151877000, "node": "n0"}
{"process": 4, "type": "invoke", "f": "cas",   "key": "cfg:feature-x", "value": [1, 3], "req_id": "d221", "invoke_ns": 152000000}
{"process": 4, "type": "info",   "f": "cas",   "key": "cfg:feature-x", "req_id": "d221", "complete_ns": 158000000, "error": "timeout"}
```

Fields captured on every record: `process` (client identity), `type` (`invoke`/`ok`/`fail`/`info`), `f` (operation), `key`, `value`, a `req_id` linking invoke to completion, `invoke_ns`/`complete_ns` on this client's own monotonic clock, and — on completion — which node actually served the request. The nemesis writes a parallel log of exactly what broke and when, keyed to the same clock base, so a violation can be correlated to the fault active at that moment.

**3. The checker and model.** A register model, checked with Porcupine (chosen over Knossos here for speed on a several-thousand-operation history):

```go
kvModel := porcupine.Model{
    Init: func() interface{} { return registerState{} },
    Step: func(state, input, output interface{}) (bool, interface{}) {
        st := state.(registerState)
        switch in := input.(type) {
        case readOp:
            out := output.(readResult)
            return out.value == st.values[in.key], st // read must match current value
        case writeOp:
            st.values[in.key] = in.value
            return true, st // writes always succeed
        case casOp:
            out := output.(casResult)
            if out.ok {
                if st.values[in.key] != in.expected {
                    return false, st // claimed success but precondition didn't hold
                }
                st.values[in.key] = in.newValue
            }
            return true, st
        }
        return false, st
    },
}
result, illegal := porcupine.CheckOperationsVerbose(kvModel, history, 0)
```

`result` is `Ok` only if at least one legal linearization exists for the whole history; otherwise `illegal` contains the minimal counterexample.

**4. One concrete violation this setup is designed to catch.** Take the partition at t=10s. Process 3 writes `cfg:feature-x = 2` and it *completes* (`:ok`) at t=20.9s — well before the partition heals at t=25s, served by the majority-side new leader. Process 7, still routed (by stale client-side leader info) to the old, minority-side node, issues a read at t=30.1s — five seconds *after* process 3's write fully completed — and gets back `value: 1`, the old value, because that node never stepped down from believing it was still leader and served the read from stale local state without confirming its lease against the majority.

```mermaid
sequenceDiagram
    participant P3 as Process 3
    participant NL as New Leader, majority side
    participant OL as Old Leader, minority side
    participant P7 as Process 7
    P3->>NL: write(feature-x, 2)
    NL-->>P3: ok, completes at t=20.9s
    Note over OL: partition heals at t=25s, but OL never confirmed its lease
    P7->>OL: read(feature-x) at t=30.1s
    OL-->>P7: value=1, stale
    Note over P7: violates linearizability, the write fully completed before this read began
```

*No legal ordering can place this read before the write, yet the old leader served a stale value — the minimal counterexample Porcupine reports.*

By real-time ordering alone, process 3's write interval (`[10.0s, 20.9s]`) ends before process 7's read interval (`[30.1s, 30.2s]`) even begins — no overlap, so linearizability *requires* the read to see `2` or something later. It returned `1`. No legal linearization can place this read anywhere in the global order and still satisfy the register model, because every ordering consistent with real time has the write strictly before the read. Porcupine's search exhausts the (small, since these two operations don't overlap) space of candidate placements and reports the pair as the minimal counterexample: `[write(feature-x, 2) @ process 3, read(feature-x) -> 1 @ process 7]`, flagged illegal. Cross-referencing the fault-timeline log shows this pair straddles the t=10s–25s partition window and pins the root cause precisely: the old leader is serving reads without a lease check. That is the exact class of bug — stale-leader read — that a fault-injection test asserting only "no errors" would sail straight past, because both operations returned `200 OK`.

## Pitfalls

- **Treating "no errors, no timeouts" as passing.** Every operation in the violation above returned successfully. The bug is entirely in the *value*, checked against real-time ordering — something no assertion on status codes will ever catch.
- **Dropping or mishandling indeterminate (`:info`) results.** Discarding timed-out operations from the history, or unilaterally deciding they "must have failed," biases the checker in ways that hide real violations or invent phantom ones. Record them as indeterminate and let the checker consider both outcomes.
- **Using the wrong model for the claimed guarantee.** A single-key register model will happily certify a history as "linearizable" while missing multi-key transactional anomalies the system never promised to avoid but also never actually avoided — reach for Elle (or an equivalent dependency-graph checker) when the real claim spans multiple keys.
- **Recording history timestamps from a clock you're also skewing as a fault.** The recorder's own invocation/completion ordering has to stay trustworthy through the whole run; use each client's local monotonic clock for interval boundaries, not a wall clock you're deliberately jumping around on the server side.
- **Letting the workload run too sequentially.** If clients politely wait for each other, every operation's interval is disjoint from every other, real-time order fully determines the expected result, and the checker has nothing genuinely concurrent to search — you get a clean result that proves almost nothing, the same trap L05 calls out for conflict-resolution tests.
- **State-space blowup from unbounded concurrency or history length.** Checking is worst-case exponential in the number of concurrent operations; keep the hot-key set small and the run length bounded, or lean on a faster checker (Porcupine over Knossos) and, where genuinely safe, partition the history by key and check each key's sub-history independently — valid only if the system makes no cross-key ordering promises.
- **Running the checker once and calling the guarantee proven.** A clean run is a sample of one fault schedule and one seed, per L01's core lesson. Vary the fault timing and workload seed across runs, and re-run after any change to leadership, leasing, or replication code — a guarantee verified against last quarter's code is not verified against today's.
- **Confusing "the checker ran" with "the checker checked the right thing."** A checker configured with the wrong model, a workload with no real concurrency, or a history missing the fault-timeline correlation can all produce a green result that means nothing. Verify the artifact answers all three: what was claimed, what was actually recorded, and what the checker was actually searching for.

## Terms used

- **Operation-history-recorder** — a client-external logger that captures every operation's invocation time, completion time, arguments, and result (including indeterminate/timeout results) on its own trustworthy local clock, independent of the system under test. The raw material every checker consumes.
- **Linearizability** — the guarantee that every operation appears to take effect atomically at a single real-time instant between its invocation and completion, with the resulting global order consistent with real time for any two non-overlapping operations. The strongest common consistency model, and the one this lesson's tooling is built to check.
- **Linearizability-checker** — an algorithm/tool (Knossos, Porcupine) that searches a recorded operation history for at least one ordering that is both real-time-consistent and a legal execution of a given abstract data-type model, returning either "valid" or a minimal counterexample.
- **Nemesis** — the fault-injection component of a Jepsen-style test: a process that toggles partitions, kills, pauses, and clock skew on a schedule (or randomly) while the workload runs concurrently, and logs what it did and when.
- **Indeterminate operation (`:info`)** — an operation whose completion is unknown because the client's connection failed or timed out mid-request; modeled with an open-ended completion interval so the checker considers both "it applied" and "it didn't" as legal possibilities.
- **Register model** — the abstract data type most linearizability checks run against: `read` returns the last written value, `write` always succeeds, `cas(old, new)` succeeds only if the current value equals `old`. Swap in other models (set, queue, counter) to match the actual data structure under test.
- **Property-based-distributed-invariants** — domain-specific correctness predicates checked over a recorded history or generated operation sequence (e.g., "total balance conserved") using property-based generation and shrinking, for guarantees that don't map onto a named consistency model.
- **Jepsen-style-verification** — the overall methodology this lesson teaches: concurrent workload plus scheduled fault injection, recorded as a precise operation history, verified offline by a model checker against a named consistency model — as distinct from fault-injection testing (L06) that only checks for errors or timeouts.
- **Minimal counterexample** — the smallest sub-sequence of operations a checker could not reconcile with any legal ordering, returned when no linearization exists; the actual bug report a violation produces.

## Going deeper

- **[[./L01-sampling-not-proof.md]]** — the checker result from one run is still a sample of one fault schedule and one seed; this lesson's "repeat across seeds" step is L01's discipline applied to verification itself.
- **[[./L03-provoking-races.md]]** — the concurrency-forcing techniques (sync points, stress runs) that make a workload generator actually produce overlapping, checkable intervals instead of accidentally-sequential traffic.
- **[[./L05-eventual-consistency.md]]** — convergence and conflict-resolution testing check a *scripted* scenario against a documented rule; this lesson checks *every* recorded operation against a formal model, the harder and more general version of the same question.
- **[[./L06-network-fault-injection.md]]** — supplies the partition/latency mechanics this lesson's fault schedule uses; the difference is what you do with the results afterward — error-checking there, history-checking here.
- **[[./L08-deterministic-simulation-testing.md]]** — a seeded simulation substrate can generate exhaustively-varied, perfectly reproducible fault schedules to feed this lesson's recorder-and-checker pipeline, turning "repeat across seeds" into a tractable search rather than trial and error.
- **[[./L10-testability-by-construction.md]]** — for verification like this to be routine rather than a one-off audit, the client library needs an injectable seam for the history recorder, and CI needs a policy for how often to re-run it — an org-wide convention, not a personal habit.
- Related guides in this corpus: [[../distributed-systems/_index.md]] for the consistency-model theory (CAP, Raft/Paxos leadership and leasing) behind the violation in this lesson's artifact; [[../concurrency/_index.md]] for the interval/overlap reasoning checkers are built on; [[../sre-reliability-engineering/_index.md]] for what a stale-leader read costs in production and how it's usually first noticed; [[../testing-strategy/_index.md]] and [[../writing-good-tests/_index.md]] for where this expensive, offline-checked verification fits relative to your fast day-to-day suite; [[../quality-assurance/_index.md]] for treating a passing checker run as evidence, not a permanent certificate.
