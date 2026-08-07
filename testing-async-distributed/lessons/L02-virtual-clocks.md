# L02 — Controlling Time: Virtual Clocks and Time-Travel Testing

## Intuition

Two different things get called "mocking time," and confusing them wastes hours.

**Freezing time** pins `Date.now()` (or `time.Now()`, or whatever your language calls it) to a fixed value so assertions like "this record's `createdAt` is midnight UTC" are deterministic. It's a snapshot. It answers "what time is it right now?" It does nothing about the passage of time — if your code calls `setTimeout(retry, 30_000)`, freezing `Date.now()` does not make that 30 seconds elapse. The timer still needs 30 real seconds, or it never fires and your test either hangs or times out.

**Time travel** is different: it's a clock you can *drive forward*. You tell it "advance 30 seconds," and every timer, timeout, interval, and TTL check that was waiting on that boundary fires — in order, deterministically, in a few milliseconds of real wall-clock time. A five-retry exponential-backoff sequence that would take a real minute and a half to observe end-to-end now takes under a second, because nothing is actually waiting on a real clock at all — the clock itself is a data structure your test owns and mutates.

This distinction matters most exactly where async/distributed correctness lives: retry policies, backoff, circuit breakers, TTL/cache expiry, session timeouts, heartbeat/lease renewal, debounce/throttle. Every one of these is a function of elapsed time, and every one of them has boundary conditions (exactly-at-expiry, one-attempt-before-giving-up, delay-hits-the-cap) that you cannot responsibly claim to have tested unless you can put the system at that exact instant and inspect it. A virtual clock is what makes "exactly at instant T" a reachable, repeatable test state instead of a race you'd have to get lucky to hit with real sleeps.

## What's actually happening

Under the hood, a virtual (fake) clock is a small scheduler: it holds current "now" as a mutable value, and a priority queue (min-heap) of pending callbacks keyed by the virtual instant they're due to fire. Calling `advance(30s)` does three things: bump "now" by 30s, pop every pending callback whose due-time is now `<= now`, and invoke them in due-time order (ties broken by insertion/FIFO order, deterministically — never left to real scheduler nondeterminism). This is what "controllable scheduler" means in this lesson: you're not just controlling the reading of a clock, you're controlling *when and in what order queued work executes*.

There are two ways production code ends up wired to a fake clock, and you'll meet both:

**1. Monkey-patched global fake timers.** Libraries like Sinon (`sinon.useFakeTimers()`), Jest/Vitest fake timers, Python's `freezegun`/`time-machine`, or Node's own `timers/promises` interplay all replace the global `setTimeout`/`setInterval`/`Date` with fake implementations for the duration of a test, no code changes required. Convenient, but it only intercepts calls that go through those global APIs — if some dependency spins its own OS thread, uses a native timer, or calls into a runtime that doesn't route through the patched globals, that code is invisible to the fake clock and will genuinely wait in real time (or, worse, silently never fire because it's synchronized against a `now()` that isn't moving the way the rest of the system thinks it is).

**2. An explicit `Clock` interface, dependency-injected.** You define a small seam — `now()`, and something like `after(duration)` or `sleep(duration)` — and production code depends on the interface, never the global. Tests inject a `FakeClock` with an `Advance(d)` method; production wiring injects a `RealClock` backed by the actual OS clock. This costs a small amount of up-front plumbing but works identically across languages, across goroutine/thread boundaries, and doesn't fight with anything that bypasses monkeypatched globals. This is also the seed of L10 (testability-by-construction): once a codebase has this seam everywhere, virtual-clock testing stops being special-cased per feature and becomes the default way anything time-based gets tested.

One more mechanical detail that trips people up constantly: **advancing the clock and draining the microtask queue are not automatically the same operation.** If firing timer A causes a `.then()` callback to schedule timer B, a naive `tick()` that only pops due timers once per call will fire A but miss B in the same pass — you'd need to call advance again, at zero elapsed time, just to let the chain settle. Modern fake-timer APIs solve this with an async-aware advance (Vitest's `vi.advanceTimersByTimeAsync`, Sinon's `clock.tickAsync`, Rust Tokio's `time::advance` combined with its cooperative scheduler) that flushes microtasks between each timer pop, so a chained retry-schedules-retry sequence cascades correctly inside a single `advance()` call. Using the synchronous, non-async variant on async code is one of the most common sources of "the test just hangs" bug reports in this space.

The three techniques people lump together as "mocking time" actually solve different problems — knowing which one you need before you reach for a library saves an afternoon:

| Technique | Crosses timeout boundaries? | Suite runtime | Determinism | Code changes needed |
|---|---|---|---|---|
| Freeze now (`Date.now` pinned) | No — timers still wait in real time | Real time for any pending timer | High for "what time is it" assertions, irrelevant to scheduling | None |
| Real sleep in tests | Yes | Sum of every real delay in the suite | Low — subject to scheduler jitter, CI load, flaky thresholds | None |
| Virtual/advanceable clock | Yes, to any exact instant | Sub-second regardless of simulated duration | High — fire order and timing are test-owned | Fake-timer library adoption, or an injected Clock seam |

## The workflow

1. **Inventory every wall-clock touchpoint** in the code under test: `Date.now()`, `new Date()`, `setTimeout`/`setInterval`, `time.Sleep`/`time.After`/`time.Now()`, `context.WithTimeout`, any field compared against "now" (TTL/expiry timestamps, lease renewal, session idle timeout).
2. **Introduce or confirm a clock seam.** If production code calls global timer/date APIs directly, either commit to a monkey-patchable fake-timer library for that runtime, or add a minimal injected `Clock` interface. Don't do both halfheartedly — pick one seam per codebase and be consistent, or you'll have code the fake clock can't see.
3. **Wire the fake/virtual clock** in the test: library-provided (`vi.useFakeTimers()`, `clockwork.NewFakeClock()`, `TimeProvider.System` swapped for `FakeTimeProvider` in .NET) or hand-rolled if none exists for your stack.
4. **Structure each test as a sequence of `advance()` calls with assertions in between**, not one big advance to the end. The shape is: given a starting condition, when I advance the clock to instant T, then assert exactly what should and shouldn't have happened by T. This is what makes it "time travel" rather than "time skip" — you're allowed to stop and inspect at any point along the timeline, including points the naive happy-path test would never visit.
5. **Enumerate branches explicitly**, not just the happy path: success on attempt N, exhausting max attempts, backoff hitting its cap, jitter staying within bounds, TTL not-yet-expired vs. exactly-at-expiry vs. past-expiry. Each of these is a distinct test, not a comment in one big test.
6. **Assert on timing, not just outcome.** It's not enough that a retry eventually happened — assert it happened after exactly the expected delay (capture the timestamp from the fake clock inside the callback and diff it), and assert that nothing fires early (advance to `delay - 1ms` and confirm zero additional calls before advancing the last millisecond).
7. **Prove no real waiting happened.** The suite should run in well under a second. If you see a bare `setTimeout`/`sleep` inside the test file itself (as opposed to inside the `advance()` call), that's the tell that a real wait snuck back in — grep for it as part of CI, not just code review.
8. **Cover the exact boundary, not just "before" and "after."** Off-by-one time bugs (`<` vs `<=` on an expiry comparison) are the single most common bug this technique catches that sleep-based tests almost never do, because sleep-based tests can't reliably land on the exact millisecond.

## Produce the artifact

Below is a complete test suite for exponential-backoff retry, built entirely on an advanceable fake clock (TypeScript / Vitest), followed by a compact TTL-expiry example in Go using an injected `Clock` interface — proving the pattern isn't tied to one language's fake-timer library.

**Production code — `retry.ts`:**

```ts
export interface RetryOptions {
  maxAttempts: number;
  baseDelayMs: number;
  maxDelayMs: number;
}

export async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  opts: RetryOptions
): Promise<T> {
  let attempt = 0;
  while (true) {
    try {
      return await fn();
    } catch (err) {
      attempt++;
      if (attempt >= opts.maxAttempts) throw err;
      const delay = Math.min(opts.baseDelayMs * 2 ** (attempt - 1), opts.maxDelayMs);
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

**Test suite — `retry.test.ts`:**

```ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import { retryWithBackoff } from './retry';

describe('retryWithBackoff', () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers()); // never let fake timers leak into the next test file

  it('succeeds immediately without waiting or scheduling anything', async () => {
    const fn = vi.fn().mockResolvedValue('ok');
    const result = await retryWithBackoff(fn, { maxAttempts: 5, baseDelayMs: 100, maxDelayMs: 5000 });
    expect(result).toBe('ok');
    expect(fn).toHaveBeenCalledTimes(1);
    expect(vi.getTimerCount()).toBe(0);
  });

  it('retries with exponential backoff: 100ms, 200ms, 400ms', async () => {
    const fn = vi.fn()
      .mockRejectedValueOnce(new Error('fail 1'))
      .mockRejectedValueOnce(new Error('fail 2'))
      .mockRejectedValueOnce(new Error('fail 3'))
      .mockResolvedValueOnce('ok');

    const promise = retryWithBackoff(fn, { maxAttempts: 5, baseDelayMs: 100, maxDelayMs: 5000 });

    // attempt 1 runs on microtask, fails, schedules a 100ms timer
    await vi.advanceTimersByTimeAsync(99);
    expect(fn).toHaveBeenCalledTimes(1); // not yet — one ms early, retry must not fire

    await vi.advanceTimersByTimeAsync(1); // land exactly on the 100ms boundary
    expect(fn).toHaveBeenCalledTimes(2);

    await vi.advanceTimersByTimeAsync(200);
    expect(fn).toHaveBeenCalledTimes(3); // 100 + 200 = 300ms total, delay doubled

    await vi.advanceTimersByTimeAsync(400);
    expect(fn).toHaveBeenCalledTimes(4); // 100 + 200 + 400 = 700ms total, succeeds

    await expect(promise).resolves.toBe('ok');
    expect(vi.getTimerCount()).toBe(0); // nothing left pending after success
  });

  it('caps delay at maxDelayMs instead of growing unbounded', async () => {
    const fn = vi.fn().mockRejectedValue(new Error('always fails'));
    const promise = retryWithBackoff(fn, { maxAttempts: 5, baseDelayMs: 1000, maxDelayMs: 3000 })
      .catch((e: Error) => e);

    // Uncapped sequence would be 1000, 2000, 4000, 8000 — capped it's 1000, 2000, 3000, 3000
    for (const expectedDelay of [1000, 2000, 3000, 3000]) {
      await vi.advanceTimersByTimeAsync(expectedDelay);
    }

    const err = await promise;
    expect(err.message).toBe('always fails');
    expect(fn).toHaveBeenCalledTimes(5); // maxAttempts reached, loop gave up
    expect(vi.getTimerCount()).toBe(0); // proves no 5th timer was scheduled after giving up
  });

  it('gives up after maxAttempts and schedules no further timer', async () => {
    const fn = vi.fn().mockRejectedValue(new Error('boom'));
    const promise = retryWithBackoff(fn, { maxAttempts: 3, baseDelayMs: 50, maxDelayMs: 1000 })
      .catch((e: Error) => e);

    await vi.advanceTimersByTimeAsync(50);
    await vi.advanceTimersByTimeAsync(100);

    const err = await promise;
    expect(err.message).toBe('boom');
    expect(fn).toHaveBeenCalledTimes(3);
    expect(vi.getTimerCount()).toBe(0); // the "no leaked timer" assertion — cheap and easy to skip, don't
  });
});
```

Run time for this file: well under 100ms. The equivalent test written with real `setTimeout` delays would take roughly 6.7 real seconds for the backoff-cap case alone (1000+2000+3000+3000ms), multiplied across every test in the file, multiplied again every time CI runs it. That gap is the whole argument for this technique — not correctness alone, but correctness *and* a suite people will actually keep running locally.

**Secondary example — TTL-expiry boundary in Go, injected clock (`clockwork` library):**

```go
type TTLCache struct {
	clock clockwork.Clock
	mu    sync.Mutex
	data  map[string]entry
}

type entry struct {
	value     string
	expiresAt time.Time
}

func (c *TTLCache) Set(key, value string, ttl time.Duration) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.data[key] = entry{value: value, expiresAt: c.clock.Now().Add(ttl)}
}

func (c *TTLCache) Get(key string) (string, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	e, ok := c.data[key]
	if !ok || !c.clock.Now().Before(e.expiresAt) {
		delete(c.data, key)
		return "", false
	}
	return e.value, true
}
```

```go
func TestTTLCache_ExpiryBoundary(t *testing.T) {
	clock := clockwork.NewFakeClock()
	cache := &TTLCache{clock: clock, data: map[string]entry{}}
	cache.Set("session", "abc123", 30*time.Second)

	clock.Advance(29 * time.Second)
	if _, ok := cache.Get("session"); !ok {
		t.Fatal("expected key still valid at 29s")
	}

	clock.Advance(1 * time.Second) // now exactly 30s since Set
	if _, ok := cache.Get("session"); ok {
		t.Fatal("expected key expired at exactly 30s (expiresAt is exclusive)")
	}
}
```

The same `clock` instance drives both `Set` and every subsequent `Get` — this is deliberate and required, not incidental (see Pitfalls, split-brain clocks).

## Pitfalls

**Monkeypatched timers with a blind spot.** Fake-timer libraries only intercept the global APIs they patch. A dependency that spins a native OS thread, uses `Worker` threads, or reaches into a runtime that bypasses the patched global will keep running on real wall-clock time while the rest of your test thinks time is frozen — producing intermittent hangs that look unrelated to the code you're testing.

**Forgetting the async-aware advance.** Using a synchronous `tick()`/`advanceTimersByTime()` on code where a fired timer's callback schedules another timer via a promise chain will silently stop after the first hop. The fix is the async variant (`advanceTimersByTimeAsync`, `tickAsync`) which flushes microtasks between timer pops — but it's easy to reach for the sync version out of habit and get a test that hangs waiting on a promise that will never resolve.

**Fake-timer leakage across test files.** Skipping `afterEach(() => vi.useRealTimers())` leaves the fake clock installed globally for whatever runs next, and unrelated tests that depend on real I/O timing hang indefinitely with no obvious link back to the offending file.

**The one leftover call site.** After adding a `Clock` seam, a single remaining direct call to `Date.now()`/`time.Now()` somewhere in the dependency chain silently opts that code out of the fake clock entirely. Grep for bare timer/date calls outside the clock module as a standing CI check, not a one-time cleanup.

**Split-brain clocks.** If part of a system is wired to the injected fake clock and another part still reads the real OS clock, "now" disagrees between components by however much real time the test takes to run — usually harmless, occasionally the exact bug you were trying to catch. Thread one clock instance through everything under test (as in the Go example above).

**Jitter defeats determinism.** Backoff with randomized jitter (`delay = base * factor * (1 + rand())`) makes exact-value assertions flaky unless you also inject a seeded/fake random source alongside the fake clock — same principle, applied to entropy instead of time. Either inject the RNG or assert a bound (`delay >= floor && delay <= ceiling`) instead of an exact number.

**Clock advance is not I/O completion.** Advancing the fake clock fires timers; it does not resolve a real network call. If `fn()` in the retry example does actual I/O instead of being mocked, advancing the clock will trigger the next retry attempt correctly, but that attempt's outcome still depends on real network behavior. Fake the clock and fake the I/O boundary — they are two separate seams and conflating them is a common source of "the test is fast but still flaky" confusion.

**Happy-path-only branch coverage.** A test that shows three retries succeeding proves nothing about whether a fourth retry would have (wrongly) fired. Assert the negative explicitly — `toHaveBeenCalledTimes(N)` and `getTimerCount() === 0` after the sequence ends — this is L01's sampling-vs-proof problem showing up inside a single feature: "it retried and eventually succeeded" is one sample, not proof the give-up boundary is correct.

## Terms used

- **virtual-clock** — a clock implementation, injected or monkey-patched, whose "now" value is a controllable data structure rather than the OS clock; it holds pending timers in a due-time-ordered queue and only fires them when explicitly advanced.
- **time-travel-testing** — testing by moving a virtual clock forward (or in some designs backward, e.g. for clock-skew tests) to arbitrary instants and asserting system state at each stop along the way, rather than only observing the end state after a real wait.
- **controllable-scheduler** — the mechanism inside a virtual clock that determines which pending callbacks fire and in what order when time advances; "controllable" means the order is deterministic and test-owned, not left to real OS/runtime scheduling.
- **fake timers** — the general term for a library-provided virtual clock that patches global timer/date APIs (Sinon, Jest, Vitest, freezegun/time-machine) so existing code needs no changes to be tested this way.
- **clock seam** — an injected `Clock`/`TimeProvider` interface that production code depends on instead of calling global timer/date APIs directly, allowing a fake implementation to be substituted in tests without monkeypatching.
- **microtask flush** — draining the promise/microtask queue between timer pops so a callback that itself schedules a new timer (a chained retry) cascades correctly within one `advance()` call.
- **backoff cap** — the ceiling (`maxDelayMs`) that stops exponential growth from producing unbounded delays; a distinct branch that needs its own boundary test.
- **TTL boundary** — the exact instant a time-to-live expires; tested as "one unit before" (still valid) and "exactly at" (expired), not just "long before" and "long after."

## Going deeper

- **L01 (sibling)** — the sampling-vs-proof framing this lesson's "assert the negative" pitfall depends on: a green retry test is one sample of the timeline, not proof every branch was visited.
- **L03 (sibling)** — provoking races on purpose; virtual clocks control *when* things happen, race-provocation controls *which order concurrent things happen in* — related but separate controllable-scheduler concerns.
- **L08 (sibling)** — deterministic simulation testing generalizes this lesson's single fake clock into a fully seeded substrate (clock, network, disk, randomness) so an entire distributed system's behavior under faults becomes bit-for-bit reproducible, not just one feature's timing.
- **L10 (sibling)** — the org-wide version of "introduce a clock seam": making injectable clock/random/ID sources the default construction pattern, not a retrofit done one feature at a time.
- Real libraries worth knowing by name: Sinon (`useFakeTimers`), Jest/Vitest fake timers, Python `freezegun` (freeze-only) vs. `time-machine` (advance-capable, faster), Go `clockwork` and `benbjohnson/clock`, Rust Tokio's built-in `tokio::time::{pause, advance}` (advanceable time is a first-class feature of the async runtime itself), .NET 8+ `TimeProvider` / `Microsoft.Extensions.Time.Testing.FakeTimeProvider`, Java's `java.time.Clock` abstraction with a hand-rolled mutable test clock.
- Corpus guides: `../sre-reliability-engineering/_index.md` for why exponential backoff and TTL/lease patterns exist in the first place; `../testing-strategy/_index.md` and `../writing-good-tests/_index.md` for where clock-seam testing fits in a broader test pyramid; `../concurrency/_index.md` for the thread/goroutine issues that arise when a fake clock and real concurrency mix.
