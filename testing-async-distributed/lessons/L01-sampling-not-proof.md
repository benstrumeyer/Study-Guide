# L01 — The Sampling Problem: A Green Test Is One Sample, Not a Proof

*A passing async/distributed test only proves one interleaving/ordering worked once — sets up why this whole discipline exists beyond ordinary flaky-test hygiene.*

## Intuition

When you run a synchronous, single-threaded unit test, "green" really does mean something close to "proven for this input." There is one path through the code, the inputs are fixed, and the same call sequence happens every time. Determinism does the proving for you.

Async and distributed code doesn't have that property, and it's easy to keep grading it as if it did. The moment you introduce more than one thing that can happen independently — two goroutines touching the same map, two services racing to acquire a lock, a message that might arrive before or after a related message, a client that might reconnect mid-write — the test stops exercising "the program." It starts exercising "the program, under one specific scheduling of events, this one time." The scheduler (OS thread scheduler, Go runtime, Node event loop, network, database lock manager — pick your poison) chose an order. Your assertions checked that order. They said nothing about the other orders.

This is the sampling problem: a green async/distributed test is a sample drawn from a space of possible interleavings, not a proof that covers the space. Every other discipline in this guide — controllable time, race provocation, fault injection, deterministic simulation, linearizability checking — exists because of this one fact. If you don't internalize it, every later technique looks like paranoid overkill. If you do internalize it, they look like the obvious next question: "okay, I sampled one ordering — how do I sample (or reason about) the rest?"

Compare the two claims side by side, because the gap between them is the entire reason this guide has ten lessons instead of one:

```
Deterministic unit test, green:
  "For input X, this function returns Y."           <- fully substantiated by one run

Concurrent/distributed test, green:
  "For input X, under the one schedule the runtime
   happened to choose this run, this function
   returned Y."                                      <- substantiated only for that schedule
```

The second claim is not wrong to make — it's a real, useful data point. The mistake is silently upgrading it in your head to the first claim's strength, which is exactly what "the CI badge is green" training encourages everyone to do by default.

The practical consequence is a mindset shift: stop asking "did the test pass?" and start asking "what fraction of the interleaving space did this test even have the *ability* to hit, and which slice did it actually land on this run?"

This is a different claim from ordinary flaky-test hygiene, and it's worth being precise about the difference because the two get lumped together constantly. "Flaky test" usually means "a test that fails intermittently for reasons we consider incidental to the thing being tested" — a stale test-fixture, a timing-dependent `sleep(100)` that occasionally isn't enough, a shared test database that another suite polluted. The fix for ordinary flakiness is almost always to *remove* nondeterminism the test shouldn't have had in the first place. The sampling problem is the opposite situation: the nondeterminism *is* the thing under test. A lock-acquisition race, a message-ordering guarantee, a replication convergence bound — these are properties that only exist because concurrency exists, and you cannot "fix" the nondeterminism away without deleting the property you're trying to verify. The discipline this guide teaches is how to keep the nondeterminism (because it's real) while still getting a meaningful verification signal out of it — which requires different tools than "make the flaky thing stop being flaky."

## What's actually happening

**The interleaving space.** Concurrent execution is the interleaving (or "merge") of independent step sequences. If thread A does steps `a1, a2, a3` in order and thread B does steps `b1, b2, b3` in order, the *set of legal executions* is every way to shuffle those two sequences while preserving each thread's internal order. For two 3-step threads that's `C(6,3) = 20` raw shuffles. Add a third actor, add branches (an `if` that only fires depending on what another actor already did), add network delay as a free variable, and the space explodes combinatorially — and most of it is *not* enumerable by hand, because branches make some shuffles collapse into the same observable outcome and others split into further sub-cases depending on timing, not just order.

A single `go test` or `pytest -k` run picks exactly one path through that space — actually fewer degrees of freedom than "one path," because your local machine's scheduler, load, and CPU count bias which interleavings are even reachable. Run the same test on a quiet laptop and a loaded CI runner and you are not repeating the same sample; you're drawing from a differently-shaped distribution over the same space.

A timeline view makes the race window concrete. Two threads, each doing a read-then-write against the same counter:

```
thread A:  ----[read c=0]----------------[write c=1]------->
thread B:  --------[read c=0]---------------------[write c=1]-->
                     ^                                ^
                     both read 0 (race window)     both wrote 1, lost an increment
```

Nothing in either thread's own code is wrong — `c := c + 1` is correct in isolation. The bug lives entirely in the *gap between* the read and the write, and that gap is invisible unless you're specifically looking for the interleaving that lands another actor's operation inside it. This is why code review rarely catches these: reviewing each thread's logic separately (which is how humans read code) structurally can't see a defect that only exists in the cross-product of two threads' timing.

Scaling the raw math: two actors with 3 touchpoints each gives `6!/(3!·3!) = 20` shuffles (the `C(6,3)` from the intuition above). Three actors with 3 touchpoints each gives `9!/(3!·3!·3!) = 1,680` full orderings — and that's still before branches, retries, or a fourth actor (the network) are added. The exact number is almost never the useful output of this exercise; what matters is that it crosses "enumerable by a human in their head" well before you reach real production concurrency levels, which is precisely why an explicit inventory (this lesson's artifact) and later automated provocation (L03) replace "I thought about it and it seemed fine."

**Heisenbugs.** A heisenbug is a bug that changes behavior — often disappears — when you try to observe or reproduce it, classically because the observation itself (a debugger breakpoint, a `print`/log statement, an assertion, running under a race detector) perturbs the timing enough to push execution into a different, non-buggy interleaving. The name is a Heisenberg-uncertainty pun, but the mechanism is mundane: the bug was never about the code's *logic*, it was about one particular *ordering* of concurrent steps, and anything that changes timing changes which ordering you sample. This is why "I added a log line and now I can't repro it" is such a common, maddening distributed-systems experience — you didn't fix the bug, you changed the sample.

Concretely: `fmt.Println` and most structured loggers acquire an internal mutex and flush to an OS pipe, which is slow relative to a memory read or write — often by three or more orders of magnitude. Sprinkle one into each goroutine of the webhook-handler example above and you've just inserted a scheduling point that makes it *dramatically* more likely thread A finishes its entire `R → P → W` sequence before thread B's `R` is even scheduled, because B is now waiting behind A on the logger's mutex. The bug (rows 3–6 in the inventory below) doesn't disappear because it was fixed; it disappears because you changed the odds of which row gets sampled from "already rare" to "vanishingly rare." Race detectors (Go's `-race`, TSan) exist partly because they instrument memory access without the same magnitude of timing distortion a naive `print` debugging session introduces — though even they are not timing-neutral, which is why they catch many races but are not a substitute for the provocation techniques in L03.

**Nondeterminism taxonomy for distributed code.** Not all nondeterminism is the same shape, and conflating them leads to the wrong fix. It's worth naming the sources explicitly:

| Source | What varies run to run | Typical trigger | Example |
|---|---|---|---|
| Thread/goroutine scheduling | Instruction-level interleaving within a process | OS scheduler, GOMAXPROCS, CPU load | Two goroutines both reading a counter before either writes it back |
| Network timing | Message arrival order and latency between processes | Physical network, load balancer, retries | Duplicate webhook delivered twice, second one racing the first's DB write |
| Clock skew / wall-time reads | What "now" is when each node reads it | NTP drift, VM pause, leap seconds | Two nodes disagree on which write is "newer" under last-writer-wins |
| External I/O completion order | When a DB write, disk flush, or RPC call actually completes | DB engine internals, connection pool, disk | `INSERT` on node A commits before or after `INSERT` on node B |
| Randomness / IDs | Values drawn from `rand`, UUIDs, hash iteration order | Language/runtime RNG, map iteration | Load-balancing pick, tie-break in leader election |
| Process/container lifecycle | When a process actually starts serving vs. is still initializing | Orchestrator scheduling, cold start | Client connects during a rolling deploy, hits a half-warm replica |

Each row has a natural home later in this guide — worth previewing so the taxonomy feels load-bearing rather than decorative:

| Taxonomy row | Where this guide teaches you to control it |
|---|---|
| Thread/goroutine scheduling | L03 — race provocation via injected sync points and stress runs |
| Network timing | L04 (message-level) and L06 (partition/latency-level) fault injection |
| Clock skew / wall-time reads | L02 — controllable/virtual clocks |
| External I/O completion order | L05 — convergence testing instead of sleep-and-hope |
| Randomness / IDs | L08 — deterministic simulation with seeded, replayable randomness |
| Process/container lifecycle | L07 — realtime connection lifecycle testing |

The point of the taxonomy isn't trivia — it's that each row calls for a different testing technique later in this guide (virtual clocks for the clock-skew row, fault-injecting brokers for the network row, race detectors and stress runs for the scheduling row, and so on). L01's job is just to get you fluent enough to *classify* a nondeterministic failure before you reach for a fix. Misclassifying is a common and expensive mistake: teams spend a week adding retries to "fix" what turns out to be a scheduling race (retries just re-sample, they don't close the race window), or spend a week hunting a race that was actually clock skew between two nodes reading `time.Now()` a few milliseconds apart. The first question when a distributed test misbehaves intermittently should be "which row of this table is this," not "let me add a retry and see if it goes away."

**Why re-running doesn't automatically fix this.** A natural instinct once you know about the sampling problem is "just run the test more times." That helps only if something between runs actually varies the schedule — different goroutine launch order, different CPU contention, an explicit jitter injector. Re-running the exact same test on the exact same idle machine 1,000 times in a tight loop mostly re-samples the same narrow region of the space, because the conditions that determined the original schedule (near-simultaneous launch, low contention, warm caches) are still true on run 1,000. This is the reasoning behind L03's deliberate provocation and L08's seeded simulation: both exist because passively re-running is a weak sampling strategy, and the guide's later lessons are all, in one way or another, about sampling *on purpose* instead of sampling *by accident*.

**Sampling vs. proof, stated precisely.** "Proof" here doesn't mean formal verification — it means the everyday engineering claim a green test is implicitly making: "this code does the right thing." For deterministic code, one passing run substantiates that claim for the tested input. For concurrent/distributed code, one passing run substantiates a strictly weaker claim: "this code did the right thing under *at least one* schedule." It says nothing about the schedules you didn't sample, and — this is the part teams get wrong — it says nothing about whether the schedule you *did* sample was even a representative or likely one in production. A test that only ever samples the "happy, sequential-looking" interleaving (A finishes completely before B starts) is worse than useless for catching race bugs: it's a false signal of safety, because that's usually the *one* interleaving that was never going to be the problem.

## The workflow

1. **Identify the concurrent actors in the code under test.** Not "is this code called from multiple places" — literally, how many independent step-sequences can be in flight at once against shared state? Two goroutines, two HTTP handlers serving concurrent requests, a producer and a consumer on a channel, a client and a server-side retry loop, two replicas applying the same write — enumerate them by name (A, B, C, ...) so the rest of the exercise has stable labels. If you can't name the actors, you can't build the inventory; go back to the code and find where `go`, `async`/`await` combined with `Promise.all`, a thread pool submission, or a second RPC-handling goroutine actually forks execution.
2. **Identify the shared state and the operations that touch it.** Reads and writes to the same row, same in-memory map, same lock, same message log, same file handle, same connection-pool slot. This is where interleavings become *observable* — two actors that never touch shared state can't race, no matter how you order them, so this step is also a filter: it's common to start with five "actors" and find only two of them ever actually interact.
3. **Write down each actor's step sequence as an ordered list of the operations that touch shared state** (ignore steps that are purely local/non-interacting — they don't contribute new interleavings worth tracking). Keep the granularity at the level your language's concurrency primitives actually guarantee atomicity at — a Go `map[string]int` increment is not one step, it's a read and a write; a single SQL `UPDATE ... WHERE` with a database-enforced row lock might genuinely be one step from the outside.
4. **Enumerate the interleavings that are structurally possible**, then collapse them into equivalence classes by *observable outcome*, not by raw shuffle count — two shuffles that produce the same final state and the same side effects are one class for testing purposes. Doing this by hand past 3 touchpoints per actor gets tedious fast; the goal isn't a complete formal enumeration (that's what model checkers and deterministic simulation in L08 are for), it's enough classes to reason about qualitatively different outcomes: "correct," "double-processed," "lost update," "deadlock," "silent data loss."
5. **For the test you already have, trace which class it actually landed in.** Don't guess — instrument it. Add temporary logging with sequence numbers at each shared-state touchpoint, or run the test under a race detector (`go test -race`, ThreadSanitizer, Java's `-Xcheck:jni` family, `pytest-repeat` combined with `faulthandler`), and run it enough times to see the distribution, not just one more pass. 50–500 runs with something injecting jitter (extra goroutines competing for CPU, `GOMAXPROCS=1` to force more preemption, deliberately loading the machine) is a reasonable starting budget — the point is to sample a materially different slice of the space than your first, idle-machine run did.
6. **Mark every class the test did not observe as unverified**, and rank them by real-world plausibility and blast radius. A double-charge race that's structurally reachable and financially costly outranks a redundant no-op that's structurally reachable but harmless; a class that requires an actor to crash mid-write between two specific instructions might be structurally possible but practically negligible unless your platform (e.g., spot instances, aggressive autoscaling) makes mid-operation kills common.
7. **Write the interleaving inventory** (see below) as a durable artifact — not a one-time debugging note, something that lives next to the test (a comment block, a linked `.md` file, a table in the PR description that gets copied into the repo) so the next person doesn't have to redo step 1–6 from scratch when they touch this code again.
8. **Feed the unverified-and-plausible classes forward** into the provocation and fault-injection techniques in L03–L07 — this lesson's job is to *find* the gaps, not close them. Closing a gap means either changing the code (add a proper lock, make the operation atomic, add an idempotency key with a unique constraint) or building a test that reliably forces that specific class and asserts it's handled correctly.

## Produce the artifact

The artifact is a written **interleaving inventory** for one real async/concurrent test in your codebase: every plausible ordering the code under test could hit, which ones the single run actually sampled, and which remain unverified. Below is a fully worked example so the shape is concrete — swap in your own test and shared state.

Pick the test to inventory deliberately, not arbitrarily — the exercise is far more useful on a test you already half-suspect, or one that guards a genuinely concurrent code path, than on something safely single-threaded. Good candidates: anything with `go func`, `Promise.all`, `asyncio.gather`, `Thread(target=...)`, or a message-queue consumer in the same test body as a producer; anything guarding an idempotency key, a distributed lock, a rate limiter, or a cache invalidation; anything where the test author left a comment like `// this should be safe but` or added a `time.Sleep` to "make the race less likely." That last one is a tell — a sleep inserted to *avoid* hitting a race is a sleep inserted to bias the sample toward the boring interleaving, which is precisely the failure mode this lesson exists to name.

**The code under test** — an idempotent webhook handler guarding against duplicate delivery with a check-then-act pattern:

```go
func HandleWebhook(ctx context.Context, eventID string) error {
    exists, err := dedupStore.Exists(ctx, eventID)   // R: read
    if err != nil {
        return err
    }
    if exists {
        return nil // treat as already-processed, no-op
    }
    if err := processPayment(ctx, eventID); err != nil { // P: external side effect
        return err
    }
    return dedupStore.Insert(ctx, eventID)             // W: write
}
```

**The existing test:**

```go
func TestConcurrentWebhookDedup(t *testing.T) {
    var wg sync.WaitGroup
    wg.Add(2)
    go func() { defer wg.Done(); _ = HandleWebhook(ctx, "evt_123") }()
    go func() { defer wg.Done(); _ = HandleWebhook(ctx, "evt_123") }()
    wg.Wait()
    require.Equal(t, 1, paymentGateway.ChargeCount("evt_123"))
}
```

This test *looks* like it's testing the race. Whether it actually does depends entirely on which interleaving got sampled — which is exactly what the inventory below makes visible.

**Step 1 — actors and shared-state touchpoints.** Two actors, call them A and B (the two goroutines). Each has the step sequence `R -> [P -> W]` where `P` and `W` are conditional on `R` returning `exists=false`. Shared state: the dedup store's row for `evt_123`, and the payment gateway's charge log.

**Step 2 — interleaving inventory table.**

| # | Ordering (shorthand) | Outcome class | Charges | Plausible in prod? | Sampled by the existing test? |
|---|---|---|---|---|---|
| 1 | A.R, A.P, A.W, B.R, B.P?, B.W? | A fully completes before B starts; B.R sees `exists=true`, skips P/W | 1 | Yes — slow-network duplicate delivery, common | **Yes, ~95% of local runs** (goroutine A wins the scheduler almost every time on this machine) |
| 2 | B.R, B.P, B.W, A.R, A.P?, A.W? | Symmetric to #1, B first | 1 | Yes | Rare (~5% of local runs, never in CI observed) |
| 3 | A.R, B.R, A.P, A.W, B.P, B.W | **Race window**: both R's happen before either W; both see `exists=false` | **2 — double charge** | Yes — this is the actual production incident this test exists to prevent | **No — never observed locally** |
| 4 | A.R, B.R, B.P, B.W, A.P, A.W | Race window, mirrored | **2 — double charge** | Yes | **No** |
| 5 | A.R, B.R, A.P, B.P, A.W, B.W | Race window, both P's interleaved before either W | **2 — double charge**, plus possible unique-constraint conflict on second `Insert` depending on schema | Yes | **No** |
| 6 | A.R, B.R, A.P, B.P, B.W, A.W | Race window; A's `Insert` runs *after* B's — if `eventID` is a unique key, A.W errors | 2 charges + **unhandled write error swallowed by `return err`, silent** | Yes | **No** |
| 7 | A.R (err), ... | `dedupStore.Exists` itself times out or errors under load | 0 or partial | Yes under DB pressure | **No** — test never injects store errors |

Seven rows, not twenty, because collapsing raw shuffles into observable-outcome classes (step 4 of the workflow) merges most of the 20 raw permutations into rows 1–6, and adds row 7 for a failure mode the raw interleaving math doesn't even capture (I/O errors, not just ordering).

```mermaid
sequenceDiagram
    participant A as Goroutine A
    participant B as Goroutine B
    participant Store as dedupStore
    participant Gateway as paymentGateway
    A->>Store: Exists(evt_123)
    B->>Store: Exists(evt_123)
    Store-->>A: false
    Store-->>B: false
    A->>Gateway: processPayment(evt_123)
    B->>Gateway: processPayment(evt_123)
    Note over Gateway: both charges succeed, evt_123 charged twice
    A->>Store: Insert(evt_123)
    B->>Store: Insert(evt_123)
```

*Row 3 of the interleaving inventory made concrete: both goroutines observe "not seen" before either writes, producing the double charge.*

**Step 3 — what the inventory tells you.** The existing test is green, and it has been green in CI for months. But it has *never once* sampled rows 3–6 — the actual race window the test was written to catch — because both goroutines are launched close enough together that on this hardware, one of them (usually A) reliably wins the "check" step and finishes its "act" step before the other's `Exists` call returns. The test's assertion (`ChargeCount == 1`) is real and correct, but it is checking a claim that has only ever been substantiated for the *boring* interleaving. The dangerous interleaving is unverified, not disproven.

**Step 4 — write it down next to the test.** A short header comment or adjacent `.md` note stating: which rows are covered, which aren't, and why (e.g., "needs a forced sync point between A.R and B.R to reach rows 3–6 — see L03 for provocation technique") turns a one-time debugging insight into institutional memory instead of something the next engineer has to rediscover the hard way. In this repo's convention, that looks like:

```go
// Interleaving coverage: see docs/testing/evt-dedup-interleavings.md
// Covered by this test (observed over 500 runs, jitter injected): rows 1–2.
// NOT covered: rows 3–6 (the actual race window) — requires forced sync
// point between goroutines' R steps. See L03 provocation pattern before
// trusting this test to catch a regression in the dedup logic.
func TestConcurrentWebhookDedup(t *testing.T) { ... }
```

**How to fill each column, for your own inventory:**

| Column | How to fill it | Common mistake |
|---|---|---|
| Ordering | Shorthand actor.step tokens in execution order | Listing only "happy path" orderings and stopping |
| Outcome class | What's actually different about the end state / side effects, not the mechanical shuffle | Treating every distinct shuffle as its own row (unreadable past ~10) |
| Charges / effect | The concrete, measurable consequence — a count, a written value, an error | Vague labels like "bad" instead of a checkable assertion |
| Plausible in prod? | Reason from real traffic patterns (retries, duplicate deliveries, timeouts) — not "could a scheduler theoretically do this" | Dismissing a row as "too unlikely" without checking actual retry/duplicate rates in production logs |
| Sampled by the existing test? | Measured, not assumed — actually instrument and run it | Assuming "the test has two goroutines so it must hit the race" |

**A second, smaller example for contrast** — a retry-with-timeout test, to show the same method applies outside a "two writers" shape:

```go
func FetchWithRetry(ctx context.Context, url string) (*Response, error) {
    for attempt := 0; attempt < 3; attempt++ {
        resp, err := httpClient.Do(req.WithContext(ctx))
        if err == nil {
            return resp, nil
        }
        select {
        case <-time.After(backoff(attempt)):
        case <-ctx.Done():
            return nil, ctx.Err()
        }
    }
    return nil, errTimeout
}
```

Here the "actors" aren't two application goroutines — they're `FetchWithRetry`'s loop versus the caller's context deadline versus the server's actual response latency, three independent clocks racing each other. The interleaving inventory for this shape isn't about shared mutable state, it's about *which event crosses the finish line first on each attempt*: response-before-timeout (success, class A), timeout-before-response-then-retry-also-times-out (exhausted retries, class B), context-cancelled-mid-backoff (early exit, class C), response-arrives-after-context-cancelled-was-already-returned (a leaked/ignored late response — the class most tests never check, and the one most likely to leak a goroutine or double-log an error). The same six-column table shape applies, just with "which clock wins this attempt" as the ordering axis instead of "which thread's write lands first." This is the connection point to L02 — once timing itself becomes the variable under test, virtual/controllable clocks replace real `time.Sleep`-based races as the way to reach each class on demand.

When you build your own inventory: pick a real test with a `go func` / `Promise.all` / `asyncio.gather` / message-race / multi-clock-race shape, write the actor step sequences, build the same table, and be honest in the last column — most teams find their "concurrency test" samples zero of the interesting rows.

## Pitfalls

A quick diagnostic for the most common misreadings of an intermittent async/distributed failure — check this before reaching for a fix:

| Symptom | Common (wrong) diagnosis | Usually the real diagnosis |
|---|---|---|
| Test fails ~1 in 50 runs, always the same assertion | "Flaky test, add a retry" | A real race window being sampled ~2% of the time — see the workflow above |
| Test passes locally, fails in CI | "CI is slow/broken" | CI's different load profile samples a different, often *wider*, slice of the interleaving space |
| Bug reproduces, then vanishes after adding logging | "Must have fixed itself" | Heisenbug — the logging perturbed timing and changed which schedule got sampled |
| Test suite green for months, then one PR "introduces" a race | "New code is buggy" | Often the race was always reachable; the new code just shifted timing enough to make it likely instead of rare |
| Race only reproduces under load testing, never in the unit suite | "Not worth a unit test, we'll catch it in load tests" | The unit test's interleaving space was never being sampled broadly enough — see L03 for provoking it deliberately, cheaply, in-process |

- **Treating repeated green runs as increased confidence without changing what varies between runs.** Running the same test 100 times on the same idle machine mostly re-samples the same interleaving 100 times; it doesn't broaden coverage the way people assume. If nothing perturbs scheduling (load, jitter, `-race`, forced sync points), you're re-drawing from a narrow, biased slice of the space.
- **"It passed in CI" as false authority.** CI machines have their own scheduling bias (often *more* uniform than dev machines because they're consistently loaded), so CI-green can systematically hide the same class of race every time rather than sampling more broadly.
- **Debugging a heisenbug by adding logging and declaring victory when it "goes away."** The bug didn't go away; the timing perturbation from the logging pushed you into a different, non-buggy interleaving. Confirm a fix with a mechanism that doesn't itself perturb timing (a race detector, a deterministic scheduler, a repro that survives 500 runs) before trusting it.
- **Conflating "flaky" with "wrong."** A test that fails 1-in-200 runs is not noise to be retried away — by the sampling model, it just told you it can reach a bad interleaving 0.5% of the time, and production traffic will find that 0.5% eventually, probably at 3am. See L03's stress-testing approach and the flaky-by-nature CI policy in L10 for how to triage this correctly instead of adding `-retry 3`.
- **Enumerating raw shuffles instead of observable-outcome classes.** For real code with branches and early returns, the naive `C(n, k)` permutation count wildly overstates the interesting space and undercounts failure modes that come from I/O errors, timeouts, or partial writes rather than pure reordering (see row 7 above). Build the table by outcome, not by mechanically listing every shuffle.
- **Writing the inventory once and never updating it.** The interleaving space changes every time the code under test changes (a new early return, a new shared-state touch, a retry loop added). Treat the inventory as living documentation tied to the test, not a one-off artifact from a debugging session.
- **Assuming more assertions fix sampling gaps.** Adding `require.NoError` calls or checking more fields doesn't change *which* interleaving got exercised — it only checks more things about the one sample you already have. Coverage of the interleaving space and coverage of the assertion surface are orthogonal problems.
- **Over-mocking the shared state out of the test.** It's tempting to mock `dedupStore` with an in-memory stub to make the test fast and hermetic — but if the stub isn't itself safe to call concurrently (e.g., a plain Go `map` with no mutex, versus the real database's row locking), the test either panics with "concurrent map read and write" (masking the actual logic race behind a Go runtime crash) or accidentally serializes access in a way the real database wouldn't, hiding the race entirely. Match the concurrency semantics of the real dependency, not just its interface.
- **Goroutine/task leaks silently changing which interleavings are reachable on the next run.** A test that spawns concurrent work but doesn't `wg.Wait()` or `await` everything before asserting can leave stray work running into the *next* test, contaminating shared package-level state or a shared test database and producing failures that look like a race in test N when the actual race was between test N-1's leaked goroutine and test N's setup.
- **Single-core or single-vCPU CI runners hiding true parallel races.** With `GOMAXPROCS=1` (common on small CI instances) Go goroutines still interleave, but only at explicit preemption points, which is a narrower and more predictable slice of the space than genuine multi-core parallelism. A test suite that's "always green" on a 1-vCPU CI runner and suddenly flaky on developers' 8-core laptops isn't regressing — it's finally sampling the wider space it always had.

## Terms used

- **Sampling vs. proof** — the core claim of this lesson: a passing concurrent/distributed test substantiates "correct under at least one observed schedule," not "correct under all schedules." Treat green as a data point, not a verdict.
- **Interleaving space** — the full set of legal orderings in which independent actors' operations on shared state can be merged, given each actor's own internal ordering is preserved. Grows combinatorially with actor count and shared-state touchpoints; branches make raw permutation counts an overestimate of the truly distinct outcomes.
- **Heisenbug** — a bug whose reproducibility changes (typically disappears) when you add observation (logging, breakpoints, assertions) because the observation perturbs timing and shifts which interleaving gets sampled. Named for the observer-effect pun, not for anything actually quantum.
- **Nondeterminism taxonomy for distributed code** — the practice of classifying *why* a run varies (thread scheduling, network timing, clock skew, I/O completion order, randomness, process lifecycle) before choosing a fix, because each source calls for a different testing technique later in this guide.
- **Check-then-act / TOCTOU (time-of-check to time-of-use)** — the specific race shape in the worked example: reading state to decide what to do, then acting on that decision, with a window between the two where another actor can invalidate the read. The single most common source of production concurrency bugs.
- **Race window** — the span between a check and its corresponding act (or between two writes) during which another actor's interleaved operation changes the correct outcome. Naming the window explicitly is what makes it targetable for provocation (L03).
- **Outcome class** — a group of raw interleavings that produce the same observable result (same final state, same side effects). Building the inventory by outcome class rather than raw permutation count keeps it tractable and meaningful.
- **Schedule** — one specific, fully-ordered interleaving actually chosen by the runtime/OS/network for a given execution; "sampling the interleaving space" means observing which schedule occurred.
- **Actor** — this lesson's term for any independently-scheduled sequence of steps that can interleave with another (a goroutine, an HTTP handler invocation, a node in a cluster, a client connection). Distinct from "actor model" in the Erlang/Akka sense, though the two share the intuition of independent, message-driven units of execution.
- **Sample** — one concrete execution and its outcome, produced by running the test once under one schedule. The statistical framing (sample vs. population) is deliberate: it's what justifies later techniques (running N times with jitter, deterministic simulation with many seeds) as *increasing sample size against a known space* rather than ad hoc repetition.
- **Quiescence** — the state where all in-flight concurrent actors have finished their shared-state-touching work and the system has settled; a test that asserts before reaching quiescence (missing a `wg.Wait()`, an unflushed channel, an async write that hasn't landed) can pass or fail based on timing that has nothing to do with the actual interleaving being tested — a confound worth ruling out before trusting any row in an inventory.

## Going deeper

This lesson only establishes the problem and the habit of inventorying it — it deliberately stops short of *doing* anything about the unverified rows. That's the rest of the guide:

- **[[./L02-virtual-clocks.md]]** — once you're inventorying schedules, timeouts/backoff/TTL-dependent orderings become a second axis; virtual clocks let you fast-forward through them instead of guessing.
- **[[./L03-provoking-races.md]]** — how to force execution into the unverified rows of an inventory like the one above (injected sync points, stress/soak runs, race-detector confirmation), rather than hoping a stray run stumbles into them.
- **[[./L04-message-ordering-delivery.md]]** — the same sampling problem applied specifically to message delivery: reordering, duplication, and drops as an interleaving space of their own.
- **[[./L05-eventual-consistency.md]]** — sampling problems in convergence: "it replicated in my test" is exactly this lesson's fallacy applied to eventual consistency.
- **[[./L06-network-fault-injection.md]]** — widening the actor model beyond threads to network partitions and partial failure between services.
- **[[./L07-realtime-streaming-testing.md]]** — interleaving spaces for long-lived connections: reconnect races, backpressure, fan-out ordering.
- **[[./L08-deterministic-simulation-testing.md]]** — the strongest answer to "which schedule did I sample?": make the schedule a controlled, replayable input instead of an accident.
- **[[./L09-linearizability-verification.md]]** — once you can produce many schedules, how to mechanically check whether *any* observed schedule violated the consistency model you claim to provide.
- **[[./L10-testability-by-construction.md]]** — making the inventory habit (and the injectable seams it requires) an org-wide default instead of a one-off exercise for a suspicious test.

Related guides in this corpus: [[../concurrency/_index.md]] for the shared-state primitives (locks, channels, atomics) that create the interleavings in the first place; [[../distributed-systems/_index.md]] for why network-spanning actors make the space worse than single-process concurrency; [[../message-queues/_index.md]] for delivery-order nondeterminism specifically; [[../writing-good-tests/_index.md]] and [[../testing-strategy/_index.md]] for how this fits the broader test-quality picture; [[../integration-e2e-testing/_index.md]] and [[../testing-in-ci/_index.md]] for where these tests actually run and how CI's own scheduling bias factors in; [[../debugging/_index.md]] for heisenbug-hunting technique beyond the inventory habit; [[../sre-reliability-engineering/_index.md]] for the production-incident side of the same nondeterminism; [[../websockets/_index.md]] for a concrete realtime-connection instance of the interleaving problem; and [[../quality-assurance/_index.md]] for where this discipline sits in an overall QA program.

Beyond this guide: the sampling-vs-proof framing here is the applied-engineering cousin of formal-methods work on concurrent correctness — Leslie Lamport's TLA+ exists largely to let you specify and exhaustively model-check the interleaving space instead of sampling it, and Kyle Kingsbury's Jepsen write-ups are the best public record of teams discovering, the hard way, that their green test suite was sampling a comfortable corner of the space while production found the rest. Neither is required to apply this lesson, but both are worth knowing exist once the inventory habit makes you start wanting exhaustive answers instead of sampled ones — that appetite is exactly what L08 and L09 are for.
