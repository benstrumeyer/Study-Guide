# L03 — Provoking Races on Purpose: Stress Testing and Interleaving Injection

## Intuition

A race condition is a magic trick that only fails when the audience blinks at exactly the wrong moment. Your test suite is the audience. It runs the same handful of interleavings every time — usually the "nice" ones, because schedulers are lazy and CI runners are single-purpose VMs that don't context-switch much under light load — and it applauds. Then the trick runs in production, under real load, with real network jitter and real GC pauses shuffling the deck, and one day the audience blinks at precisely the wrong instant. Now you have a corrupted balance, a double-charged customer, or a cache that serves stale data forever, and a bug report that says "cannot reproduce" in the ticket title.

L01 established that a green test is one sample from a combinatorial space of orderings, not a proof. This lesson is what you do once you've accepted that and want to stop being a passive sampler. Instead of running the test ten thousand times and begging the scheduler to accidentally hit the bad interleaving, you build a harness that reaches into the scheduler's decision and forces the bad interleaving on command. You stop hoping for the race. You provoke it.

This matters because the alternative — "we added a `sleep(50)` between the two goroutines and it seems to trigger the bug more often" — is not a fix, it's a slightly-better-odds lottery ticket. It's still sampling. The goal of this lesson is a test that fails 10 times out of 10 before the fix and passes 10 times out of 10 after it, because you are no longer relying on luck to hit the window — you are holding the window open with your hands.

## What's actually happening

Concurrency bugs don't live in your code's logic space; they live in the scheduler's decision space. Your function is correct for N-1 of the N possible interleavings the runtime could choose between two or more concurrent actors touching shared state. The scheduler picks one interleaving per run, essentially at random, influenced by things you don't control: core count, GOMAXPROCS, GC pauses, syscall latency, cache warmth, other processes on the box. A "flaky" concurrency test isn't flaky because your code is sometimes wrong — it's deterministic-wrong for a narrow set of interleavings and the scheduler only occasionally lands in that set.

Two related but distinct failure classes hide in this space, and conflating them is the single biggest mistake in this lesson:

- **Data race**: two or more goroutines/threads access the same memory location concurrently, at least one is a write, and there's no synchronization establishing a happens-before order between the accesses. This is a well-defined, tool-detectable condition. Race detectors (Go's `-race`, C/C++'s ThreadSanitizer, Java's various instrumented JVMs) work by instrumenting every memory access with a shadow-memory vector clock and flagging any pair of accesses that aren't ordered by a happens-before edge. Critically: **the detector only sees the interleaving that actually executed**. If the racy access never happens to occur back-to-back during your test run, the detector reports nothing, even though the race is very much still in your code.
- **Race condition** (the broader term): any bug where the *outcome* depends on the *order* of concurrent operations, independent of whether individual memory accesses were synchronized. A check-then-act sequence (TOCTOU — time-of-check to time-of-use) can be built entirely out of correctly-locked, individually-synchronized operations and still be logically wrong if the lock is released between the check and the act. A race detector will find **nothing** here — every single access it inspected was properly guarded. This is the trap: teams run `-race`, get a clean bill of health, and ship a TOCTOU bug straight to production.

The combinatorics: with just two threads each performing 3 sequential operations, there are `C(6,3) = 20` possible interleavings. With realistic critical sections (dozens of instructions, multiple shared variables, retries, backoff) the space is astronomically larger. A test run samples exactly one path through that graph. Running it 1,000 times samples 1,000 paths, still typically a vanishingly small fraction of the graph, and with no guarantee the *specific* bad path you care about is among them.

Race-provocation flips this: instead of sampling the graph and hoping to land on the bad path, you use **deterministic-interleaving-injection** — synchronization primitives (channels, barriers, latches, semaphores) inserted at the exact points in the code where you hypothesize the bad ordering occurs, controlled entirely by the test, so that goroutine A is mechanically paused at instruction boundary X until goroutine B has been forced through instruction boundary Y. You are not asking the scheduler to cooperate. You are removing the scheduler from the decision entirely and driving the interleaving by hand.

## The workflow

1. **Form a hypothesis.** Where is the bad interleaving? Usually sourced from a bug report ("balance went negative"), a code review flag ("this check and this mutation aren't under the same lock acquisition"), or a rare CI flake. Write the suspected schedule down as an ordered list of events across actors before writing any code — if you can't state it as a sequence, you don't have a hypothesis yet, you have a hunch.
2. **Identify the critical section(s) and the shared mutable state.** Name the exact variables and the exact statements that read/write them.
3. **Instrument with injectable synchronization points.** Add hooks — channels, `sync.WaitGroup`s, `CountDownLatch`es — at the boundary between the two moments you want to force apart. These should be test-only seams (build tags, injected callbacks, dependency-injected clocks/hooks), not permanent production branches.
4. **Force the schedule.** Pause actor A at the injected point; drive actor B to completion (or to its own injected pause point); release A in the order that reproduces your hypothesis.
5. **Confirm the failure deterministically.** Run the forced test repeatedly (it should fail every single time, not flakily) — this is your proof the hypothesis is correct, independent of whether a race detector flags anything.
6. **Run under a race detector anyway**, to catch whichever half of the problem (true data race vs. logic-only race condition) you're dealing with, and to catch any *other* unsynchronized access nearby that your hypothesis didn't mention.
7. **Fix the bug.**
8. **Re-run the exact same forced-interleaving test.** It should now either pass, or — better — the injection point should no longer be reachable in a way that produces the bad outcome, because the critical section now spans it.
9. **Add a stress/soak test**: hammer the same code path N=1000+ times with real (unforced) concurrency and the race detector enabled, in a tight loop, to catch interleavings you *didn't* hypothesize. The forced test proves one specific known-bad schedule is fixed; the stress test is your net for the schedules you never thought of.
10. **Keep both tests.** The forced test is a precise regression guard tied to a specific historical bug. The stress test is a fuzzing net. They catch different things and neither substitutes for the other.

Which technique catches what:

| Technique | Forces a specific schedule? | Catches data races | Catches logic-only race conditions (TOCTOU) | Deterministic reproduction | Relative cost |
|---|---|---|---|---|---|
| Plain repeat loop (run test N times) | No, whatever the scheduler picks | Only if `-race`/TSan also enabled | Only if the assertion happens to catch the bad outcome | No | Low |
| Race detector alone (`-race`, TSan) | No | Yes, but only on paths actually executed | No — synchronized-but-wrong access looks fine to it | No, needs the race to occur first | Low–medium (2-10x perf overhead) |
| Forced-interleaving injection (barriers/hooks) | Yes, exact | Yes, when paired with a detector | Yes | Yes | Medium (requires a hypothesis + instrumentation) |
| Stress loop + race detector combined | No, many random samples | Yes | Only via outcome assertions | No | Medium |
| Schedule-aware frameworks (jcstress, Rust loom) | Explores many/most systematically | Yes | Yes | Yes, per discovered bad schedule | Higher setup; near-exhaustive for small critical sections |
| Deterministic simulation testing (L08) | Yes, whole-system, seeded | Yes | Yes | Yes, bit-for-bit | Highest — system-wide investment |

Use forced injection when you already suspect *where* the bug is. Use stress-soak when you don't have a specific hypothesis but want a wide net. Use both when you've just fixed a bug — the forced test proves the specific case, the stress test checks you didn't just narrow the window instead of closing it.

## Produce the artifact

The bug: a bank-account `Withdraw` that checks the balance and decrements it in two separate lock acquisitions. Every individual memory access is correctly guarded by a mutex — a race detector will find nothing wrong here. But the lock is released between the check and the act, so two concurrent withdrawals can both observe a sufficient balance before either one subtracts, producing an overdraft. This is a logic race condition (TOCTOU), not a data race, which is exactly the class of bug `-race` alone cannot find.

```go
type Account struct {
    mu      sync.Mutex
    balance int
}

// BUGGY: check and act are two separate critical sections.
func (a *Account) Withdraw(amount int) bool {
    a.mu.Lock()
    ok := a.balance >= amount
    a.mu.Unlock()

    if ok {
        a.mu.Lock()
        a.balance -= amount
        a.mu.Unlock()
    }
    return ok
}
```

Add an injectable hook so the test — and only the test — can pause execution at the exact seam between check and act:

```go
type withdrawHooks struct {
    afterCheck chan struct{} // signals "I've checked, I'm paused"
    proceed    chan struct{} // test sends on this to release the pause
}

func (a *Account) WithdrawWithHook(amount int, h *withdrawHooks) bool {
    a.mu.Lock()
    ok := a.balance >= amount
    a.mu.Unlock()

    if h != nil {
        h.afterCheck <- struct{}{}
        <-h.proceed
    }

    if ok {
        a.mu.Lock()
        a.balance -= amount
        a.mu.Unlock()
    }
    return ok
}
```

Force the exact bad schedule: goroutine A checks and sees sufficient funds, pauses; goroutine B (no hook, runs like a normal caller) checks, also sees sufficient funds, and completes its withdrawal in full; only then is A released to complete its own withdrawal on top of B's.

```go
func TestWithdraw_ForcedOverdraftInterleaving(t *testing.T) {
    acct := &Account{balance: 100}
    hooks := &withdrawHooks{afterCheck: make(chan struct{}), proceed: make(chan struct{})}

    doneA := make(chan bool, 1)
    go func() { doneA <- acct.WithdrawWithHook(80, hooks) }()

    <-hooks.afterCheck // A has seen balance=100, paused before decrementing

    okB := acct.WithdrawWithHook(80, nil) // B checks (still sees 100), decrements to 20

    hooks.proceed <- struct{}{} // release A to decrement on top of B's result
    okA := <-doneA

    if okA && okB && acct.balance < 0 {
        t.Fatalf("forced overdraft reproduced: okA=%v okB=%v balance=%d", okA, okB, acct.balance)
    }
}
```

```mermaid
sequenceDiagram
    participant Test
    participant A as Goroutine A
    participant B as Goroutine B
    Test->>A: WithdrawWithHook(80)
    A->>A: check balance, 100 >= 80
    A-->>Test: afterCheck signal, A paused
    Test->>B: Withdraw(80), no hook
    B->>B: check balance, 100 >= 80
    B->>B: balance -= 80, balance=20
    Test->>A: proceed
    A->>A: balance -= 80, balance=-60
    Note over Test: forced overdraft reproduced deterministically
```

*The test drives the exact schedule by hand — A is mechanically paused between check and act while B completes a full withdrawal.*

Before the fix, this fails deterministically — not once in a thousand runs, every single run, because the schedule is no longer up to chance:

```
--- FAIL: TestWithdraw_ForcedOverdraftInterleaving (0.00s)
    account_test.go:34: forced overdraft reproduced: okA=true okB=true balance=-60
FAIL
```

The fix: hold the lock across the entire check-and-act sequence so there is no window between them.

```go
func (a *Account) Withdraw(amount int) bool {
    a.mu.Lock()
    defer a.mu.Unlock()
    if a.balance < amount {
        return false
    }
    a.balance -= amount
    return true
}
```

Move the hook *inside* the now-unified critical section to keep the regression test meaningful:

```go
func (a *Account) WithdrawWithHook(amount int, h *withdrawHooks) bool {
    a.mu.Lock()
    defer a.mu.Unlock()
    if h != nil {
        h.afterCheck <- struct{}{}
        <-h.proceed
    }
    if a.balance < amount {
        return false
    }
    a.balance -= amount
    return true
}
```

Confirming the fix isn't "the old test happens to pass now" — it's proving B is mechanically *blocked* on the mutex while A holds it, i.e. the schedule you used to force apart can no longer be forced apart:

```go
func TestWithdraw_FixedSerializesInterleaving(t *testing.T) {
    acct := &Account{balance: 100}
    hooks := &withdrawHooks{afterCheck: make(chan struct{}), proceed: make(chan struct{})}

    doneA := make(chan bool, 1)
    go func() { doneA <- acct.WithdrawWithHook(80, hooks) }()
    <-hooks.afterCheck // A holds the lock, paused inside the critical section

    doneB := make(chan bool, 1)
    go func() { doneB <- acct.WithdrawWithHook(80, nil) }()

    select {
    case <-doneB:
        t.Fatal("B completed while A held the lock — critical section is not exclusive")
    case <-time.After(50 * time.Millisecond):
        // expected: B is blocked waiting for the mutex
    }

    hooks.proceed <- struct{}{}
    okA, okB := <-doneA, <-doneB

    if !(okA && !okB) {
        t.Fatalf("expected exactly one withdrawal to succeed, got okA=%v okB=%v", okA, okB)
    }
    if acct.balance != 20 {
        t.Fatalf("expected balance=20, got %d", acct.balance)
    }
}
```

Now confirm with the race detector — note it wouldn't have caught the *original* bug (every access was individually locked), but it's still worth running to catch any unsynchronized access you didn't hypothesize about, such as the hook fields themselves or a debug counter someone bumps without a lock:

```
go test -race -run TestWithdraw -v ./...
```

For contrast, here's what an actual data race looks like in `-race` output — this is the class of bug the detector *is* built for, e.g. an early draft that forgot to lock the read at all:

```
==================
WARNING: DATA RACE
Write at 0x00c0000140a0 by goroutine 8:
  main.(*Account).Withdraw()
      account.go:15 +0x64
Previous read at 0x00c0000140a0 by goroutine 7:
  main.(*Account).Withdraw()
      account.go:9 +0x44
==================
```

Finally, the stress/soak run — the net for interleavings you didn't specifically hypothesize, N=1000 fresh account instances hammered by concurrent withdrawals, still under the race detector:

```go
func TestWithdraw_Stress(t *testing.T) {
    for i := 0; i < 1000; i++ {
        acct := &Account{balance: 100}
        var wg sync.WaitGroup
        for j := 0; j < 20; j++ {
            wg.Add(1)
            go func() {
                defer wg.Done()
                acct.Withdraw(5)
            }()
        }
        wg.Wait()
        if acct.balance < 0 {
            t.Fatalf("iteration %d: overdraft, balance=%d", i, acct.balance)
        }
    }
}
```

```
go test -race -run TestWithdraw_Stress -count=1 -v ./...
```

`-count=1000` on Go's own test runner, or the `stress` utility (`golang.org/x/tools/cmd/stress`), gives you the same idea with parallel test-binary reruns instead of a hand-rolled loop — useful when you want to burn CPU hunting for a flake rather than confirm a specific known one.

The complete artifact for this lesson is: the forced-interleaving test (fails before the fix, passes after — proving the specific hypothesized schedule is fixed), the race-detector run (proving no unsynchronized access slipped in), and the N=1000 stress run (proving no *other* schedule reintroduces the bug).

## Pitfalls

- **Sleep-based "nudging" instead of real injection.** `time.Sleep(10 * time.Millisecond)` between two goroutines to "usually" trigger the race is still sampling — just with better odds. It is not deterministic, will flake in CI under load, and gives no proof the fix actually closed the window. Use blocking synchronization primitives (channels, barriers, latches), not timing guesses.
- **Confusing data race with race condition.** Relying solely on `-race`/TSan gives false confidence for TOCTOU-style bugs where every individual access is properly synchronized but the *sequence* is wrong. The withdraw example above is the canonical case: clean race-detector output, real bug.
- **Declaring victory on one forced test.** A forced-interleaving test proves exactly one schedule is now safe. It says nothing about the other 19 (or 19 million) schedules in the space. Always pair it with a stress/soak run, and treat both together as *increased confidence*, not proof — this is the same sampling-vs-proof caveat from L01, just with a denser sample and one specific case proven by construction.
- **Probe effect / Heisenbug.** Instrumentation itself perturbs timing. A hook that adds channel sends and receives changes the scheduling landscape enough that an *unrelated* race elsewhere may become harder (or easier) to hit while you're staring at a different one. Keep hooks minimal and scoped to the one seam you're testing.
- **Hooks leaking into production code paths.** A global mutable hook variable, or an `if h != nil` check left in the hot path, is dead weight at best and a footgun at worst if some future code accidentally wires a hook in prod. Guard with build tags or dependency-injected interfaces, and delete hooks that no longer back an active regression test.
- **Unbuffered channel hangs.** If the "producer" goroutine panics or returns early before signaling its hook channel, the test goroutine blocks forever and the test suite hangs instead of failing. Wrap waits in a `select` with a timeout, not a bare `<-channel`.
- **Under-provisioned stress runs.** A stress loop with too few goroutines, too few iterations, or run on a CI box with `GOMAXPROCS=1` may never actually force preemption at the contended instruction, giving a false "clean" result. Tune goroutine count and iteration count relative to actual core count, and consider `runtime.Gosched()` calls to encourage preemption at points that wouldn't otherwise yield.
- **Over-instrumenting.** Adding hooks at every lock in the codebase "just in case" is speculative work with no hypothesis behind it — it bloats the code and buys nothing. Only inject at the seam you have a specific reason to suspect; remove the hook (or gate it behind a build tag) once the regression test around it is established.

## Terms used

- **race-provocation**: deliberately forcing a suspected-bad thread/goroutine interleaving to occur, rather than waiting for the scheduler to hit it by chance, then confirming with race-detector tooling and/or stress runs.
- **deterministic-interleaving-injection**: the mechanism behind race-provocation — synchronization points (barriers, latches, channels, semaphores) inserted at specific code locations so the test can pause one actor at an exact instruction boundary and release it only after another actor has been driven to a chosen point, making a specific schedule 100% reproducible instead of probabilistic.
- **race-detector-tooling**: dynamic analysis (Go's `-race`, ThreadSanitizer/TSan for C/C++, instrumented-JVM tools for Java) that tracks happens-before relationships via shadow memory and flags concurrent unsynchronized accesses to the same location where at least one is a write. Detects only what occurs on the executed path, and does not detect logic-only race conditions where every access is individually synchronized.
- **stress-soak-testing**: running a concurrent operation a large number of times (N=1000+) under real, unforced concurrency — ideally with the race detector enabled — to surface interleavings that weren't specifically hypothesized, as a complement to (not a replacement for) forced injection.
- **data race** vs **race condition**: a data race is the narrow, tool-detectable case (unsynchronized concurrent access, ≥1 write); a race condition is the broader case (any outcome that depends on operation order), which includes TOCTOU bugs that pass a race detector cleanly.
- **TOCTOU (time-of-check to time-of-use)**: a bug pattern where a condition is checked and then acted on in two separate steps, with a window between them where another actor can invalidate the checked condition.
- **happens-before**: the partial order a memory model guarantees between operations (e.g., a mutex unlock happens-before the next lock of the same mutex); race detectors flag pairs of accesses with no happens-before edge between them.
- **probe effect / Heisenbug**: a bug that changes behavior (often disappears) when instrumentation, logging, or debugging tools are added, because the instrumentation itself perturbs timing.

## Going deeper

- **[[./L01-sampling-not-proof.md]]** — this lesson is L01's problem turned into a weapon: instead of accepting that a green test is one sample, you pick the specific sample you're worried about and force it to occur.
- **[[./L08-deterministic-simulation-testing.md]]** — the systemic version of this same idea: instead of hand-placing one or two barriers at one suspected seam, the entire scheduler, network, disk, and clock are virtualized under a seed so *every* run is a forced, reproducible, bit-for-bit interleaving.
- **[[./L09-linearizability-verification.md]]** — once you're running stress/soak loops and recording operation histories, this is how you check those histories against a formal consistency model instead of eyeballing the final balance.
- **[[./L04-message-ordering-delivery.md]]** — the same "force the bad case instead of hoping for it" instinct, applied to reordering/duplicating/dropping messages instead of thread interleavings.
- Tooling landscape beyond Go's `-race`: **Java** has [jcstress](https://github.com/openjdk/jcstress) (JDK Concurrency Stress tests), a framework purpose-built for exactly this lesson — you annotate `@Actor` methods and it forces many JVM-level interleavings across forked runs, aggregating observed outcomes into a histogram so a forbidden outcome (like a double withdrawal) fails the build directly. **Rust** has [loom](https://github.com/tokio-rs/loom), which goes further than sampling or hand-placed barriers: it exhaustively model-checks all interleavings of a small critical section against the C11/C++11-style memory model, giving an actual proof (not a sample) for code that fits in loom's exploration budget — the closest thing on this ladder to L08's promise, but scoped to one function instead of a whole system. **C/C++** relies on ThreadSanitizer (TSan) and Valgrind's Helgrind for the detector half of this lesson. **JavaScript/Node** rarely has true data races (single-threaded event loop), but async interleaving bugs are very real across `await` boundaries and microtask ordering — the same forced-injection technique applies, just with `Promise` resolution order as the seam instead of goroutine scheduling.
- Corpus guides: **[[../concurrency/_index.md]]** for the underlying primitives this lesson tests; **[[../distributed-systems/_index.md]]** for when the "actors" are processes instead of threads; **[[../debugging/_index.md]]** for the systematic root-causing method that produces the hypothesis in step 1 of the workflow; **[[../sre-reliability-engineering/_index.md]]** for how soak testing here relates to production load/chaos testing; **[[../testing-in-ci/_index.md]]** for the flaky-by-nature CI policy (seed replay, quarantine rules) this class of test needs.
