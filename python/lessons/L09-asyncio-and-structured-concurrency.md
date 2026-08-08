# asyncio and Structured Concurrency
> **One loop, thousands of tasks**: schedule I/O-bound work concurrently without spawning a single thread, then bound concurrency so you don't overwhelm your dependencies.

**Tier:** Expert  ·  **Lesson handle:** Build an async client that fetches many endpoints concurrently with a bounded concurrency limit, handles per-task timeouts and cancellation cleanly, and demonstrably outperforms the sequential version on I/O-bound work without ever blocking the event loop.

---

## Intuition

Picture a single, very attentive restaurant waiter.

The kitchen has fifty tables to serve. A naive restaurant hires one waiter per table — that is threads. A broken restaurant has one waiter who stands at table 1 until the food arrives, then moves to table 2 — that is synchronous, blocking I/O. But a good restaurant uses one attentive waiter who takes table 1's order, submits it to the kitchen, walks to table 2 while the kitchen works, takes their order, checks whether table 1's food is ready yet, delivers it, and so on. The waiter never stands idle waiting for the kitchen; they always have something productive to do.

`asyncio` is that waiter. Your process has one thread running one **event loop**. The loop continuously checks a queue of things to do. When a coroutine hits an `await`, it is saying "I'm waiting on something external — put me aside and do other things until I'm ready." The loop services other coroutines in the meantime. The moment the network data arrives, the OS notifies the loop, and the suspended coroutine resumes exactly where it left off.

There is no true parallelism here — the GIL isn't the constraint, there's literally one thread. The win comes from **latency hiding**: when your code is bottlenecked on round-trip time rather than CPU cycles, you can pipeline hundreds of requests over one thread as efficiently as many threads would, without the scheduling overhead, stack memory, and synchronization hazards that threads bring.

The crucial rule that makes this possible: **you must never block the event loop.** A blocking call in a coroutine — `time.sleep()`, a synchronous file read, heavy computation — freezes the entire process for its duration. Every other coroutine waits. This is the one discipline the async model demands of you.

---

## What's Actually Happening

### The Event Loop

The event loop is the scheduler. `asyncio.run(main())` creates a fresh loop, runs `main` as a coroutine until it completes, then closes the loop. Inside `main`, you can schedule more coroutines. The loop's internal implementation (on Linux, typically `epoll`; on macOS, `kqueue`; on Windows, IOCP) registers file descriptors with the OS and asks to be woken when they become readable or writable. This is why network I/O is naturally compatible with asyncio: sockets are file descriptors.

### Coroutines, Tasks, and Awaitables

A **coroutine function** is defined with `async def`. Calling it returns a **coroutine object** — it has not run yet. You make it run by either `await`-ing it (suspending the caller until it finishes) or wrapping it in a **Task** (`asyncio.create_task(coro())`).

A **Task** is a coroutine scheduled to run on the loop *concurrently* with whatever is already running. This is the essential distinction:

```python
# Sequential — main suspends until fetch(url) completes before continuing
result = await fetch(url)

# Concurrent — both tasks are scheduled immediately; main continues
t1 = asyncio.create_task(fetch(url1))
t2 = asyncio.create_task(fetch(url2))
r1, r2 = await asyncio.gather(t1, t2)
```

The term **awaitable** means anything you can `await`: coroutines, Tasks, and Futures. A `Future` is a low-level promise object that is resolved when a result or exception is assigned to it. You rarely create Futures directly; the library machinery creates them for you.

### `asyncio.gather` vs. `asyncio.TaskGroup`

`asyncio.gather(*awaitables)` schedules all awaitables concurrently and returns their results as a list in the same order. If one raises, by default gather cancels nothing and lets the others continue (you can change this with `return_exceptions=True`). Error semantics are subtle.

`asyncio.TaskGroup` (Python 3.11+) is the structured concurrency primitive. It is an async context manager that spawns tasks inside a `async with` block. When the block exits — normally or via exception — the task group **waits for all tasks** and, if any task raises an unhandled exception, **cancels the remaining tasks** and re-raises as an `ExceptionGroup`. This is safer: no task silently escapes its scope.

```python
async with asyncio.TaskGroup() as tg:
    t1 = tg.create_task(fetch(url1))
    t2 = tg.create_task(fetch(url2))
# Both tasks are done here, or an ExceptionGroup was raised
```

### Cancellation

Every Task can be cancelled: `task.cancel()` injects a `CancelledError` at the next `await` point inside the coroutine. Correct cancellation handling means:

1. Don't swallow `CancelledError` with a bare `except Exception`.
2. If you must catch it, re-raise it after cleanup.
3. Wrap cancellation-sensitive sections with `asyncio.shield()` only when you have a deliberate reason.

`asyncio.timeout(seconds)` (Python 3.11+) or `asyncio.wait_for(coro, timeout=seconds)` (all versions) implement per-task timeouts. Internally, they cancel the task if the deadline passes, then raise `TimeoutError`.

### Bounded Concurrency with Semaphores

Launching 10,000 coroutines at once is valid Python, but it may hammer a server with 10,000 simultaneous connections. An `asyncio.Semaphore(n)` is a counter: it allows at most `n` concurrent acquirers. Any additional coroutine waiting to acquire blocks (without blocking the loop) until a slot is released.

```python
sem = asyncio.Semaphore(20)

async def bounded_fetch(url):
    async with sem:
        return await fetch(url)
```

```mermaid
sequenceDiagram
    participant Main
    participant TG as TaskGroup
    participant T1 as fetch_one(url1)
    participant T2 as fetch_one(url2)
    participant T3 as fetch_one(url3)
    participant Sem as Semaphore(2)

    Main->>TG: create tasks T1, T2, T3
    TG->>T1: start
    TG->>T2: start
    T1->>Sem: acquire, ok
    T2->>Sem: acquire, ok
    TG->>T3: start
    T3->>Sem: acquire, blocks
    T1-->>Sem: release on completion
    Sem-->>T3: acquire, ok
    T3-->>TG: complete
    T2-->>TG: complete
    TG-->>Main: all tasks done
```
*A semaphore of size 2 lets two fetches run at once; the third waits its turn without blocking the event loop.*

### Async Context Managers and Async Iterators

`async with` calls `__aenter__` and `__aexit__`, which are coroutines. This lets a context manager do async I/O during setup and teardown — for example, acquiring a database connection, or opening an HTTP session.

`async for` calls `__anext__`, which is a coroutine. This lets you iterate over a stream of data that arrives asynchronously — for example, lines from a socket, or paginated API results.

```python
class AsyncDBConnection:
    async def __aenter__(self):
        self._conn = await connect_to_db()
        return self._conn

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self._conn.close()

async def paginated_results(client, query):
    page = await client.fetch_page(query, offset=0)
    while page.items:
        for item in page.items:
            yield item
        page = await client.fetch_page(query, offset=page.next_offset)

# usage
async with AsyncDBConnection() as conn:
    async for row in paginated_results(conn, "SELECT * FROM users"):
        process(row)
```

### Not Blocking the Loop

Three patterns for keeping the loop clear:

1. **Use async-native libraries.** `aiohttp` instead of `requests`. `aiofiles` instead of `open()`. `asyncpg` instead of `psycopg2`.
2. **Offload sync work to a thread pool.** `await asyncio.get_event_loop().run_in_executor(None, sync_function, arg)` submits the call to a `ThreadPoolExecutor` and suspends the coroutine (non-blocking) until the thread finishes.
3. **Offload CPU-bound work to a process pool.** `run_in_executor(ProcessPoolExecutor(), cpu_heavy, arg)` bypasses the GIL. This is the bridge back to `multiprocessing` from Lesson 8.

### The Colored Function Problem

In async Python, any `await` must live inside an `async def`. This means if you need to call an async function, your caller must also be async, which means *its* caller must be async, all the way up to `asyncio.run`. This propagation is sometimes called the "colored function" problem — async functions are "colored" differently from sync functions and the color spreads.

The practical consequence: if you are adding async I/O to an existing synchronous codebase, you will either restructure the call chain or use `asyncio.run()` at well-chosen boundaries. There is no free lunch; the coloring is the honest price of the model's guarantees.

---

## The Workflow (copy this)

**Goal:** A concurrent URL fetcher with bounded concurrency, per-request timeouts, clean cancellation, and a measured speedup over sequential.

1. **Install dependencies.**
   ```
   pip install aiohttp
   ```
   `aiohttp` is the standard async HTTP client. Never use `requests` inside a coroutine — it blocks.

2. **Write the sequential baseline first.** Before you optimize, measure. Write a plain `requests`-based loop that fetches each URL in turn and records wall-clock time.

3. **Create the async fetcher coroutine.** Accept a `ClientSession` (never create a session per request — that's expensive). Apply a per-request timeout using `asyncio.timeout()` or `asyncio.wait_for()`. Catch `TimeoutError` and `aiohttp.ClientError` separately and return a structured result rather than raising, so one bad URL doesn't cascade.

4. **Apply a semaphore for bounded concurrency.** Wrap the session call with `async with semaphore:`. Keep the semaphore outside the fetcher so it is shared across all concurrent calls.

5. **Schedule tasks with TaskGroup (or gather).** Inside `asyncio.run()`, create all tasks inside a TaskGroup. The group's exit guarantees no task escapes.

6. **Handle cancellation at the group level.** If the TaskGroup is cancelled (e.g., the user hits Ctrl-C, which sends SIGINT and raises `KeyboardInterrupt` → `CancelledError`), all child tasks are cancelled automatically. You don't need to wire this up manually.

7. **Measure and compare.** Print sequential time vs. async time. On genuine I/O-bound work with real network latency, the async version should be dramatically faster — often approaching the time of the single slowest request rather than the sum of all request times.

8. **Verify the loop is never blocked.** Insert a deliberate `time.sleep(1)` in one coroutine and observe that all other tasks freeze for that second. Then replace it with `await asyncio.sleep(1)` and observe that other tasks proceed normally.

---

## Produce the Artifact

Below is the complete reference implementation. Read it section by section, then run it yourself.

```python
"""
L09 artifact: async concurrent fetcher with bounded concurrency,
per-request timeouts, and clean cancellation.

Run:
    pip install aiohttp
    python fetcher.py
"""

import asyncio
import time
from dataclasses import dataclass
from typing import Any

import aiohttp

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------

# A list of public endpoints that respond quickly. Substitute your own.
URLS = [
    "https://httpbin.org/delay/0",
    "https://httpbin.org/delay/1",
    "https://httpbin.org/delay/0",
    "https://httpbin.org/status/200",
    "https://httpbin.org/status/404",
    "https://httpbin.org/delay/0",
    "https://httpbin.org/get",
    "https://httpbin.org/uuid",
    "https://httpbin.org/delay/1",
    "https://httpbin.org/get",
] * 3  # 30 URLs total — enough to see concurrency effects

CONCURRENCY_LIMIT = 5   # max simultaneous open connections
REQUEST_TIMEOUT   = 4.0 # seconds per request before we give up


# ---------------------------------------------------------------------------
# Result type — structured, never raises out of the fetcher
# ---------------------------------------------------------------------------

@dataclass
class FetchResult:
    url: str
    status: int | None        # HTTP status code, or None on error
    body_bytes: int           # response body length
    elapsed: float            # seconds for this request
    error: str | None = None  # human-readable error, if any


# ---------------------------------------------------------------------------
# The async fetcher
# ---------------------------------------------------------------------------

async def fetch_one(
    session: aiohttp.ClientSession,
    url: str,
    semaphore: asyncio.Semaphore,
) -> FetchResult:
    """
    Fetch a single URL.

    - Acquires a semaphore slot before opening the connection (bounds concurrency).
    - Applies a per-request timeout.
    - Returns FetchResult regardless of success or failure.
    - Never blocks the event loop.
    """
    start = time.perf_counter()

    async with semaphore:  # blocks (non-blocking!) until a slot is free
        try:
            async with asyncio.timeout(REQUEST_TIMEOUT):
                async with session.get(url) as resp:
                    body = await resp.read()
                    return FetchResult(
                        url=url,
                        status=resp.status,
                        body_bytes=len(body),
                        elapsed=time.perf_counter() - start,
                    )

        except TimeoutError:
            return FetchResult(
                url=url,
                status=None,
                body_bytes=0,
                elapsed=time.perf_counter() - start,
                error=f"timed out after {REQUEST_TIMEOUT}s",
            )

        except aiohttp.ClientError as exc:
            return FetchResult(
                url=url,
                status=None,
                body_bytes=0,
                elapsed=time.perf_counter() - start,
                error=str(exc),
            )

        # Do NOT catch CancelledError here — let it propagate so the
        # TaskGroup can cancel cleanly.


# ---------------------------------------------------------------------------
# Concurrent entry point
# ---------------------------------------------------------------------------

async def fetch_all_concurrent(urls: list[str]) -> list[FetchResult]:
    """
    Fetch all URLs concurrently, bounded to CONCURRENCY_LIMIT at a time.

    Uses TaskGroup so every spawned task is cancelled automatically if
    fetch_all_concurrent itself is cancelled (e.g., Ctrl-C).
    """
    semaphore = asyncio.Semaphore(CONCURRENCY_LIMIT)
    results: list[FetchResult] = [None] * len(urls)  # type: ignore[list-item]

    # aiohttp recommends reusing one ClientSession for the life of the run.
    # connector=aiohttp.TCPConnector(limit=CONCURRENCY_LIMIT) additionally
    # caps at the TCP layer — belt and suspenders.
    connector = aiohttp.TCPConnector(limit=CONCURRENCY_LIMIT)
    async with aiohttp.ClientSession(connector=connector) as session:
        async with asyncio.TaskGroup() as tg:
            for i, url in enumerate(urls):
                # Capture i in the default-arg closure to avoid the
                # classic "late binding" bug in loop-created lambdas.
                async def _task(url=url, i=i) -> None:
                    results[i] = await fetch_one(session, url, semaphore)

                tg.create_task(_task())

    return results


# ---------------------------------------------------------------------------
# Sequential baseline (for comparison)
# ---------------------------------------------------------------------------

def fetch_all_sequential(urls: list[str]) -> list[FetchResult]:
    """
    Fetch URLs one at a time using requests (sync).
    We import requests lazily so the module works without it installed
    if you only run the async path.
    """
    import requests  # noqa: PLC0415

    results = []
    for url in urls:
        start = time.perf_counter()
        try:
            resp = requests.get(url, timeout=REQUEST_TIMEOUT)
            results.append(FetchResult(
                url=url,
                status=resp.status_code,
                body_bytes=len(resp.content),
                elapsed=time.perf_counter() - start,
            ))
        except requests.exceptions.Timeout:
            results.append(FetchResult(
                url=url, status=None, body_bytes=0,
                elapsed=time.perf_counter() - start,
                error="timed out",
            ))
        except requests.exceptions.RequestException as exc:
            results.append(FetchResult(
                url=url, status=None, body_bytes=0,
                elapsed=time.perf_counter() - start,
                error=str(exc),
            ))
    return results


# ---------------------------------------------------------------------------
# Report
# ---------------------------------------------------------------------------

def print_report(results: list[FetchResult], label: str, wall: float) -> None:
    ok      = sum(1 for r in results if r.error is None)
    errors  = sum(1 for r in results if r.error is not None)
    total_b = sum(r.body_bytes for r in results)

    print(f"\n{'='*60}")
    print(f"  {label}")
    print(f"{'='*60}")
    print(f"  URLs fetched : {len(results)}")
    print(f"  Success      : {ok}")
    print(f"  Errors       : {errors}")
    print(f"  Bytes total  : {total_b:,}")
    print(f"  Wall time    : {wall:.2f}s")
    print()

    for r in results:
        status_str = str(r.status) if r.status else "ERR"
        err_str    = f"  [{r.error}]" if r.error else ""
        print(f"  {status_str:>3}  {r.elapsed:5.2f}s  {r.url}{err_str}")


# ---------------------------------------------------------------------------
# Demonstration: blocking the loop
# ---------------------------------------------------------------------------

async def demo_blocking_vs_nonblocking() -> None:
    """
    Show concretely what 'blocking the loop' means.
    Run two tasks: one that sleeps, one that prints a heartbeat.
    With time.sleep, the heartbeat freezes. With asyncio.sleep, it does not.
    """
    print("\n--- Blocking demo ---")

    async def heartbeat(label: str, interval: float, count: int) -> None:
        for i in range(count):
            print(f"  [{label}] heartbeat {i+1}")
            await asyncio.sleep(interval)

    async def bad_sleeper() -> None:
        print("  [bad] about to block the loop with time.sleep(2) ...")
        time.sleep(2)  # THIS BLOCKS EVERYTHING
        print("  [bad] done blocking")

    async def good_sleeper() -> None:
        print("  [good] about to yield with asyncio.sleep(2) ...")
        await asyncio.sleep(2)  # yields control back to the loop
        print("  [good] done sleeping")

    print("\n  With time.sleep (blocking):")
    async with asyncio.TaskGroup() as tg:
        tg.create_task(bad_sleeper())
        tg.create_task(heartbeat("hb", 0.4, 6))

    await asyncio.sleep(0.1)

    print("\n  With asyncio.sleep (non-blocking):")
    async with asyncio.TaskGroup() as tg:
        tg.create_task(good_sleeper())
        tg.create_task(heartbeat("hb", 0.4, 6))


# ---------------------------------------------------------------------------
# Main
# ---------------------------------------------------------------------------

async def main() -> None:
    # 1. Blocking demo
    await demo_blocking_vs_nonblocking()

    # 2. Sequential baseline
    print(f"\nRunning SEQUENTIAL fetch of {len(URLS)} URLs ...")
    seq_start = time.perf_counter()
    try:
        seq_results = fetch_all_sequential(URLS)
        seq_wall = time.perf_counter() - seq_start
        print_report(seq_results, "SEQUENTIAL", seq_wall)
    except ImportError:
        print("  (skipping sequential — 'requests' not installed)")
        seq_wall = None

    # 3. Concurrent async
    print(f"\nRunning CONCURRENT async fetch of {len(URLS)} URLs "
          f"(limit={CONCURRENCY_LIMIT}) ...")
    async_start = time.perf_counter()
    async_results = await fetch_all_concurrent(URLS)
    async_wall = time.perf_counter() - async_start
    print_report(async_results, "CONCURRENT ASYNC", async_wall)

    # 4. Speedup summary
    if seq_wall:
        speedup = seq_wall / async_wall
        print(f"\n  Speedup: {speedup:.1f}x  "
              f"({seq_wall:.2f}s -> {async_wall:.2f}s)")
        print("  (Approaches the time of the slowest single request "
              "when limit >= number of distinct latencies.)\n")


if __name__ == "__main__":
    asyncio.run(main())
```

### What to observe when you run this

- The blocking demo shows the heartbeat freezing for two seconds during `time.sleep`, then printing six beats in rapid succession — it was starved. With `asyncio.sleep`, beats come at steady intervals.
- The sequential run takes approximately `sum(all_request_times)`.
- The concurrent run with `CONCURRENCY_LIMIT=5` takes closer to `ceil(30/5) * avg_latency` — one "wave" per batch of 5 requests.
- If you set `CONCURRENCY_LIMIT=30`, the total approaches the time of the single slowest URL in the batch.

### Exercises

1. Set `CONCURRENCY_LIMIT = 1` and verify the async run takes about the same time as sequential (you've defeated concurrency).
2. Change one URL to something that never resolves. Observe that only that task hits the timeout; others complete normally.
3. Raise `CancelledError` manually inside `fetch_one` (via `asyncio.current_task().cancel()`) and watch the TaskGroup propagate cancellation and re-raise.
4. Replace `asyncio.TaskGroup` with `asyncio.gather` and add `return_exceptions=True`. Notice you must manually inspect each result to detect failures — contrast with ExceptionGroup propagation.

---

## Pitfalls

### 1. Creating a new `ClientSession` per request

```python
# BAD — creates and destroys a connection pool for every URL
async def fetch_one(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.read()
```

```python
# GOOD — one session, shared across all requests
async with aiohttp.ClientSession() as session:
    results = await asyncio.gather(*[fetch_one(session, url) for url in urls])
```

Each `ClientSession` creates its own `TCPConnector` and connection pool. Recreating it per request eliminates connection reuse and can exhaust OS file descriptors.

### 2. Swallowing `CancelledError`

```python
# BAD — this task cannot be cancelled
async def fetch_one(...):
    try:
        ...
    except Exception:  # catches CancelledError in Python < 3.8; be careful
        return FetchResult(...)
```

`CancelledError` is a subclass of `BaseException` in Python 3.8+, so `except Exception` won't catch it. But if you explicitly write `except BaseException` or `except CancelledError` and don't re-raise, you break the cancellation contract. Always let `CancelledError` propagate — or catch-and-reraise after minimal cleanup.

### 3. Calling blocking code without an executor

```python
# BAD — blocks the event loop for the duration of the file read
async def process(path):
    data = open(path).read()  # synchronous!
    ...
```

```python
# GOOD — offload to the default thread pool executor
import asyncio, aiofiles

async def process(path):
    async with aiofiles.open(path) as f:
        data = await f.read()
    # OR, for a truly sync library you can't replace:
    loop = asyncio.get_running_loop()
    data = await loop.run_in_executor(None, open(path).read)
```

### 4. Forgetting that `asyncio.gather` does not cancel siblings on failure

```python
# gather's default: if task 1 raises, tasks 2–N continue running
results = await asyncio.gather(task1(), task2(), task3())
```

With `return_exceptions=False` (default), the first exception propagates to the caller but the other tasks are **not cancelled** — they continue running as orphans until they finish or the loop closes. Use `TaskGroup` if you want automatic sibling cancellation, or call `asyncio.gather(..., return_exceptions=True)` and check results manually.

### 5. The late-binding closure bug in loops

```python
# BAD — all tasks capture the same variable 'url' by reference
tasks = []
for url in urls:
    async def _task():
        return await fetch_one(session, url, sem)  # 'url' is looked up at call time
    tasks.append(asyncio.create_task(_task()))
# Every task fetches the last url in the list!
```

```python
# GOOD — capture the value at definition time with a default argument
for url in urls:
    async def _task(url=url):
        return await fetch_one(session, url, sem)
    tasks.append(asyncio.create_task(_task()))

# Or more cleanly, make the coroutine a proper named function:
async def _task(url):
    return await fetch_one(session, url, sem)

tasks = [asyncio.create_task(_task(url)) for url in urls]
```

### 6. Using `asyncio.run` inside a running loop

```python
# BAD — asyncio.run() creates a new event loop; you can't nest them
async def main():
    result = asyncio.run(fetch_one(...))  # RuntimeError: This event loop is already running
```

If you're already inside a coroutine, just `await` the coroutine directly. If you need to call `asyncio.run` from a Jupyter notebook (which has its own loop), use `nest_asyncio` or `await` the coroutine from a cell directly.

### 7. Not setting a limit on `TCPConnector`

`aiohttp.TCPConnector(limit=N)` caps simultaneous connections at the TCP level. If you use a semaphore for application-level bounding but forget to set the connector limit, aiohttp may still attempt to open more connections than the semaphore suggests, because connections are pooled and reused in ways that interact non-obviously with the semaphore. Set both for belt-and-suspenders protection.

### 8. Misreading speedup expectations

Async concurrency hides I/O latency; it does not add CPU parallelism. If your "I/O" is actually CPU-heavy (parsing a large JSON blob after each request), the async run will barely beat sequential because the CPU work still serializes on the single thread. Profile with `cProfile` or `pyinstrument` before concluding async is slow — often the bottleneck is post-response processing, not the network.

---

## Terms Used

**awaitable**
Any object you can `await`: a coroutine, a Task, or a Future. Awaiting suspends the current coroutine until the awaitable produces a result.

**coroutine**
A function defined with `async def`. Calling it returns a coroutine object that has not begun executing. It runs when it is awaited or wrapped in a Task.

**coroutine object**
The suspended computation returned by calling a coroutine function. Not a thread, not a process — just a Python object that the event loop knows how to resume.

**event loop**
The scheduler at the heart of asyncio. Maintains a queue of ready callbacks and a set of I/O registrations. Runs continuously: pick a ready callback, execute it until it yields, register its I/O interest, repeat.

**Task**
A coroutine scheduled to run concurrently on the event loop, created with `asyncio.create_task()`. Wraps a coroutine in a Future-like object that the loop drives.

**Future**
A low-level placeholder for a result that has not yet been produced. When the result arrives, the Future is "resolved" and any coroutines awaiting it are resumed.

**TaskGroup**
An async context manager (Python 3.11+) that spawns tasks and ensures they all complete before the block exits. If any task raises, the group cancels remaining tasks and re-raises as an ExceptionGroup. The structured concurrency primitive.

**structured concurrency**
A discipline where every concurrent task has a well-defined lifetime tied to a lexical scope. Tasks cannot outlive the scope that created them. TaskGroup enforces this.

**CancelledError**
A `BaseException` subclass injected into a coroutine when its Task is cancelled. Must not be silently swallowed — re-raise after any cleanup.

**asyncio.Semaphore**
An async-aware counter. `async with sem:` decrements the count; if it would go negative, the coroutine suspends (without blocking the loop) until another acquirer releases.

**asyncio.timeout / asyncio.wait_for**
Mechanisms for deadline-bounding an awaitable. On expiry, the awaitable is cancelled and `TimeoutError` is raised at the call site.

**TCPConnector**
The aiohttp component that manages the underlying connection pool. The `limit` parameter caps simultaneous open connections.

**executor**
A `concurrent.futures.Executor` (thread or process pool) that asyncio uses to run synchronous blocking code without freezing the event loop. Accessed via `loop.run_in_executor()`.

**colored function problem**
The observation that `async def` functions can only be called from other `async def` functions (or the top-level `asyncio.run()`), so the "async color" propagates through the call stack. A fundamental consequence of the cooperative scheduling model.

**backpressure**
The mechanism by which a downstream component signals it is overwhelmed, causing the upstream producer to slow down. In asyncio, a Semaphore is the common tool for imposing backpressure on a concurrent producer.

**ExceptionGroup**
A Python 3.11+ exception type that bundles multiple exceptions into one object. Raised by TaskGroup when more than one child task fails. Handled with `except*` syntax.

**GIL (Global Interpreter Lock)**
The CPython mutex that allows only one thread to execute Python bytecode at a time. Irrelevant to asyncio's concurrency model (asyncio is single-threaded) but becomes relevant when you need to offload CPU work to `ProcessPoolExecutor`.

---

## Going Deeper

**Official docs.** The `asyncio` documentation in the Python standard library reference is unusually good — especially the section on "Developing with asyncio" and the event loop policy reference. Read it with the understanding that the high-level API (`asyncio.run`, `TaskGroup`, `timeout`) is what you should reach for first.

**aiohttp.** The aiohttp documentation covers `ClientSession`, `TCPConnector`, response streaming, WebSockets, and server-side async handlers. Streaming large responses with `async for chunk in resp.content:` avoids loading them entirely into memory.

**`asyncio.Queue` for producer–consumer pipelines.** When your workload is naturally a stream (items arrive continuously rather than in a known batch), replace the Semaphore pattern with a bounded `asyncio.Queue`. A producer puts items; a fixed pool of worker coroutines gets and processes them. The queue's `maxsize` provides backpressure.

**Trio and AnyIO.** Trio is an alternative async library that pioneered structured concurrency (TaskGroup's design is directly inspired by Trio's nursery concept). AnyIO is an abstraction layer that runs over both `asyncio` and Trio. If you find yourself wanting stricter nursery semantics or better cancellation ergonomics, these are worth studying.

**`uvloop`.** A drop-in replacement for asyncio's event loop built on libuv (the same C library that powers Node.js). On Linux, it typically delivers meaningfully higher throughput for network-heavy workloads. Drop it in with two lines: `import uvloop; asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())`. Verify current benchmark numbers — they change with Python releases.

**`asyncio.Queue` + `asyncio.PriorityQueue`.** For workloads where some tasks are more urgent than others (e.g., a web crawler that should follow high-value links first), the priority queue lets you implement fair scheduling without building a custom scheduler.

**Bridging into Rung 10.** The final lesson treats Python as an engineered system: packaging, testing, and performance. The async fetcher you built here is a natural target for that treatment — package it as an installable CLI tool, add a `pytest-asyncio` test suite, and profile it with `pyinstrument` to see where the remaining time goes. You will find the packaging and testing discipline from Rung 10 applies just as naturally to async code as to synchronous code, with only minor adaptation for the `@pytest.mark.asyncio` decorator and async fixtures.
