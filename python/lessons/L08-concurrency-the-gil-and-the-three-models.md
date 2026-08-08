# Concurrency: the GIL and Choosing Among Threads, Processes, and Async

> **Pick the right tool or pay the price**: the GIL makes threads useless for CPU work, ideal for I/O — and knowing which you have is the entire decision.

**Tier:** Expert  ·  **Lesson handle:** Take one CPU-bound workload and one I/O-bound workload, run each under threads vs processes, benchmark all four, and write up which model wins for which workload and why — explicitly attributing the threaded CPU result to the GIL.

---

## Intuition

Picture a busy restaurant kitchen with one head chef (the GIL) who has a single master key to all the burners, knives, and prep surfaces. Many cooks (threads) can stand in the kitchen at once, but only the one holding the master key can actually *do* anything with the Python objects at any given moment. The others wait.

Now consider two types of work:

**CPU-bound work** is like butchering a steak — pure knife-on-board physical effort. The cook holding the key is constantly active. Other cooks waiting for the key get nothing done. You'd be better off with a second kitchen (a second process) with its own burners and its own master key.

**I/O-bound work** is like waiting for a delivery. The cook who ordered supplies puts down the key while waiting. Another cook can pick it up immediately and start a different task. When the delivery arrives, the first cook grabs the key back and keeps going. Here, multiple cooks in one kitchen — shared key and all — stay productive because their actual *waiting* time overlaps.

This is the entire decision tree for Python concurrency. The workload's character — does it burn CPU or does it wait on the outside world? — dictates which tool to reach for. Everything else is implementation detail.

---

## What's Actually Happening

### The GIL: a precise definition

The **Global Interpreter Lock** is a mutex (mutual exclusion lock) built into CPython — the reference implementation of Python that ships with virtually every Linux distro, Homebrew, and python.org installer. It ensures that only one thread executes Python *bytecode* at a time within a single interpreter process.

It exists because CPython's memory management is not thread-safe at the object level. The interpreter maintains reference counts on every Python object to know when to free memory. Incrementing and decrementing reference counts is not an atomic operation on most hardware. Without the GIL, two threads could simultaneously decrement the same object's reference count, race each other to zero, and double-free memory — a class of bug that produces silent corruption or hard crashes. The GIL is a blunt but effective solution: serialize all bytecode execution, and the reference-count logic is automatically safe.

Key facts about the GIL:

- It is **released** during I/O operations, time.sleep(), and calls into C extensions that explicitly drop it (NumPy's computational routines do this, for example).
- It is **not** released during pure Python computation — list comprehensions, arithmetic on Python ints, string processing, dictionary lookups.
- It operates at the level of the **bytecode interpreter**, not at the level of individual Python statements. CPython switches threads every N bytecode instructions (the "check interval") or when a thread voluntarily releases the GIL.
- It is a property of **CPython**, not of Python the language. PyPy, Jython, and GraalPy have their own memory models.

### The three concurrency models

**Threading (`threading`, `concurrent.futures.ThreadPoolExecutor`)**

All threads share one process's memory space and one GIL. They are cheap to create (no fork overhead) and share state without serialization. This makes them excellent for I/O-bound work: while one thread is blocked waiting on a network socket or disk read, the GIL is released and other threads run. For CPU-bound work, threads offer almost no parallelism — they take turns at the GIL and often *slow down* due to GIL contention and scheduling overhead compared to a single-threaded baseline.

**Multiprocessing (`multiprocessing`, `concurrent.futures.ProcessPoolExecutor`)**

Each process gets its own interpreter, its own GIL, and its own memory space. True parallelism: N processes can genuinely run N Python bytecode streams simultaneously across N CPU cores. The cost is the fork overhead at startup and the requirement that all data exchanged between processes must be **pickled** (serialized) and sent through a pipe or queue. This makes multiprocessing excellent for CPU-bound work (embarrassingly parallel computations, image processing, number crunching) and poor for workloads where workers need to share a large, frequently-mutated data structure — the serialization round-trip becomes the bottleneck.

**Async I/O (`asyncio`, covered in depth in L09)**

A single thread, a single process, a single GIL — but a cooperative scheduler (the event loop) that switches between coroutines at `await` points instead of at the OS scheduler's discretion. No parallelism at all, but excellent *concurrency* for I/O-bound work: thousands of network connections can be in-flight simultaneously on one thread because each yields control at the `await` while waiting. The tradeoff is that everything in the async world must be explicitly written as a coroutine — you can't call a blocking function without freezing the entire event loop. Threading tolerates opaque blocking calls; async does not.

### The deciding axis: CPU-bound vs I/O-bound

A workload is **CPU-bound** if the bottleneck is computation: the cores are the constraint. Crunching numbers, parsing text, compressing data, hashing, encoding video.

A workload is **I/O-bound** if the bottleneck is waiting: network latency, disk seeks, database query time, external API calls. The CPU is idle most of the time.

Rule of thumb:

| Workload | Threads | Processes | Async |
|---|---|---|---|
| CPU-bound (pure Python) | Bad (GIL) | Good | Bad |
| CPU-bound (C-extension that drops GIL) | Good | Good | Bad |
| I/O-bound (many tasks) | Good | Wasteful | Best |
| I/O-bound (few tasks, blocking libs) | Good | Wasteful | N/A |

```mermaid
flowchart TD
    A{"Is the bottleneck CPU computation or waiting on I/O?"} -->|CPU-bound| B{"Pure Python, or a C-extension that releases the GIL?"}
    A -->|I/O-bound| C{"How many concurrent tasks?"}
    B -->|Pure Python| D["Use multiprocessing<br/>(ProcessPoolExecutor)"]
    B -->|"Releases GIL (e.g. NumPy)"| E["Threads can work<br/>(ThreadPoolExecutor)"]
    C -->|Tens to low hundreds| F["Use threads<br/>(ThreadPoolExecutor)"]
    C -->|Thousands| G["Use asyncio<br/>(single event loop)"]
```
*The entire Python concurrency decision, reduced to two questions: what's the bottleneck, and how many tasks.*

### Data sharing and pickling hazards

When threads share state, all the usual hazards apply: race conditions, deadlocks, check-then-act bugs. The GIL protects CPython's internals but does NOT protect your application-level data structures. Two threads can still interleave in ways that corrupt a shared list or dict at the *operation* level even though each individual bytecode instruction is atomic.

When processes share data, the main mechanisms are:
- **Queues and Pipes**: `multiprocessing.Queue` pickles objects before sending and unpickles on receipt. Safe but slow for large objects.
- **Shared memory** (`multiprocessing.shared_memory`, `multiprocessing.Value`, `multiprocessing.Array`): raw bytes or typed arrays visible across processes, no pickling, but requires careful synchronization.
- **Manager objects**: a server process holds Python objects and other processes access them via proxies. Flexible but slow.

Not everything is picklable. Lambda functions, local functions defined inside another function, file handles, sockets, and certain third-party objects cannot be pickled. This means they cannot be passed directly to a process pool worker. The workaround is usually to rebuild the un-picklable object *inside* the worker function.

```python
from multiprocessing import Queue
from multiprocessing.shared_memory import SharedMemory

# Queue: pickles each item across the process boundary
q = Queue()
q.put({"status": 200, "path": "/api/users"})
item = q.get()  # unpickled automatically on receipt

# shared_memory: raw bytes, no pickling, but manual synchronization
shm = SharedMemory(create=True, size=1024)
shm.buf[:5] = b"hello"
shm.close()
shm.unlink()
```

### `concurrent.futures`: the unifying API

`concurrent.futures` gives you a single interface for both threading and multiprocessing:

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

with ThreadPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(my_function, items))

with ProcessPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(my_function, items))
```

The API is identical. Swapping one executor for the other is a one-word change — which makes it easy to benchmark both. Under the hood, `ThreadPoolExecutor` uses `threading.Thread` and `ProcessPoolExecutor` uses `multiprocessing.Process`.

`pool.map()` blocks until all results are ready. `pool.submit()` returns a `Future` immediately, which you can poll or `.result()` block on later. `concurrent.futures.as_completed()` lets you iterate results in completion order rather than submission order.

### The shifting landscape: free-threaded Python

Starting with Python 3.13, an experimental **free-threaded build** (also called "no-GIL" mode, compile flag `--disable-gil`) is available. In this build, the GIL is removed and CPython uses per-object fine-grained locking instead. True parallelism in threads becomes possible for CPU-bound Python code.

As of mid-2026, this is still experimental: some C extensions assume the GIL and break without it, the performance characteristics are still being tuned, and the ecosystem hasn't fully adapted. It is not yet the default build. The decision tree above describes the GIL-present CPython that you will encounter in virtually all production environments for the foreseeable future. Keep an eye on PEP 703 and the Python 3.13+ release notes for the current state.

---

## The Workflow (copy this)

Follow these steps to produce the four-way benchmark artifact.

**1. Define a CPU-bound task**

Choose something that spends its entire time computing in pure Python — no network, no disk, no NumPy. A good candidate: computing a large number of prime numbers by trial division, or computing a hash digest in a loop, or running a recursive Fibonacci. The key property is that it pegs a CPU core and never releases the GIL voluntarily.

```python
def cpu_task(n):
    """Count primes up to n using trial division. Pure Python, GIL-holding."""
    count = 0
    for candidate in range(2, n):
        is_prime = True
        for divisor in range(2, int(candidate**0.5) + 1):
            if candidate % divisor == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count
```

**2. Define an I/O-bound task**

Simulate network latency without actually hitting the network — use `time.sleep()`. The GIL is released during `time.sleep()`, making it a faithful stand-in for a real blocking I/O call in terms of GIL behavior. (If you have a real HTTP endpoint available, use `urllib.request.urlopen` instead.)

```python
import time

def io_task(duration):
    """Simulate a blocking I/O call (e.g., network fetch) of given duration."""
    time.sleep(duration)
    return duration
```

**3. Write a `run_benchmark` helper**

Wrap each executor variant in a timing measurement:

```python
import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def run_benchmark(label, executor_class, fn, args_list, max_workers):
    start = time.perf_counter()
    with executor_class(max_workers=max_workers) as pool:
        results = list(pool.map(fn, args_list))
    elapsed = time.perf_counter() - start
    print(f"{label:40s}  {elapsed:.3f}s")
    return elapsed
```

**4. Run the four combinations**

```python
CPU_WORKLOAD = [500_000] * 4    # 4 tasks, each counting primes up to 500k
IO_WORKLOAD  = [0.5] * 16       # 16 tasks, each sleeping 0.5s (8s total sequential)
WORKERS = 4

print("=== CPU-bound ===")
run_benchmark("threads (CPU)", ThreadPoolExecutor, cpu_task, CPU_WORKLOAD, WORKERS)
run_benchmark("processes (CPU)", ProcessPoolExecutor, cpu_task, CPU_WORKLOAD, WORKERS)

print("\n=== I/O-bound ===")
run_benchmark("threads (I/O)", ThreadPoolExecutor, io_task, IO_WORKLOAD, WORKERS)
run_benchmark("processes (I/O)", ProcessPoolExecutor, io_task, IO_WORKLOAD, WORKERS)
```

Also time the sequential baselines:

```python
print("\n=== Sequential baselines ===")
start = time.perf_counter()
for n in CPU_WORKLOAD:
    cpu_task(n)
print(f"{'sequential (CPU)':<40}  {time.perf_counter() - start:.3f}s")

start = time.perf_counter()
for d in IO_WORKLOAD:
    io_task(d)
print(f"{'sequential (I/O)':<40}  {time.perf_counter() - start:.3f}s")
```

**5. Read the results and write your explanation**

After running, you should observe something like this pattern (exact numbers depend on your machine):

```
=== CPU-bound ===
threads (CPU)                             ~T_seq      # near sequential — GIL serializes
processes (CPU)                           ~T_seq / N  # true parallel speedup

=== I/O-bound ===
threads (I/O)                             ~T_single   # all overlap during sleep
processes (I/O)                           ~T_single   # works but overkill
```

Write three sentences explaining each result in terms of GIL mechanics.

**6. Verify pickling constraints**

Add a deliberate failure to understand the boundary:

```python
from concurrent.futures import ProcessPoolExecutor

fn = lambda x: x * 2   # local lambda — not picklable

try:
    with ProcessPoolExecutor() as pool:
        list(pool.map(fn, [1, 2, 3]))
except Exception as e:
    print(f"Pickling failed as expected: {type(e).__name__}: {e}")
```

This drives home that `ProcessPoolExecutor` requires picklable callables.

---

## Produce the Artifact

Below is the complete, self-contained benchmark script. Fill in your `EXPLANATION` strings after running it.

```python
"""
L08 Benchmark: four-way concurrency comparison.

Run with: python l08_benchmark.py

Expected pattern:
  CPU + threads  -> near-sequential (GIL prevents parallel execution)
  CPU + procs    -> ~N× speedup (real parallelism across cores)
  I/O + threads  -> ~N× speedup (GIL released during sleep; overlap)
  I/O + procs    -> ~N× speedup (also works but wastes fork overhead)
"""

import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# ── Workload definitions ──────────────────────────────────────────────────────

def cpu_task(n: int) -> int:
    """Count primes up to n. Pure Python — never releases the GIL."""
    count = 0
    for candidate in range(2, n):
        is_prime = True
        for divisor in range(2, int(candidate**0.5) + 1):
            if candidate % divisor == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count


def io_task(duration: float) -> float:
    """Simulate a blocking I/O call. time.sleep() releases the GIL."""
    time.sleep(duration)
    return duration


# ── Benchmark harness ─────────────────────────────────────────────────────────

def run(label: str, executor_cls, fn, args_list, max_workers: int) -> float:
    start = time.perf_counter()
    with executor_cls(max_workers=max_workers) as pool:
        list(pool.map(fn, args_list))
    elapsed = time.perf_counter() - start
    print(f"  {label:<38}  {elapsed:6.3f}s")
    return elapsed


def sequential(label: str, fn, args_list) -> float:
    start = time.perf_counter()
    for arg in args_list:
        fn(arg)
    elapsed = time.perf_counter() - start
    print(f"  {label:<38}  {elapsed:6.3f}s")
    return elapsed


# ── Main ──────────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    # Tune these so the CPU tasks take a few seconds total on your machine.
    CPU_ARGS   = [400_000] * 4   # 4 tasks, each expensive
    IO_ARGS    = [0.5]    * 16   # 16 tasks, each sleeping 0.5s  (8s sequential)
    N_WORKERS  = 4

    print(f"\nWorkers: {N_WORKERS}\n")

    # ── CPU-bound ─────────────────────────────────────────────────────────────
    print("CPU-bound (prime counting):")
    t_cpu_seq     = sequential("sequential",           cpu_task, CPU_ARGS)
    t_cpu_threads = run("ThreadPoolExecutor",           ThreadPoolExecutor, cpu_task, CPU_ARGS, N_WORKERS)
    t_cpu_procs   = run("ProcessPoolExecutor",          ProcessPoolExecutor, cpu_task, CPU_ARGS, N_WORKERS)

    print(f"\n  Thread speedup vs sequential:  {t_cpu_seq / t_cpu_threads:.2f}×  (expect ~1× — GIL)")
    print(f"  Process speedup vs sequential: {t_cpu_seq / t_cpu_procs:.2f}×  (expect ~{N_WORKERS}×)")

    # ── I/O-bound ─────────────────────────────────────────────────────────────
    print("\nI/O-bound (sleep simulation):")
    t_io_seq      = sequential("sequential",           io_task, IO_ARGS)
    t_io_threads  = run("ThreadPoolExecutor",           ThreadPoolExecutor, io_task, IO_ARGS, N_WORKERS)
    t_io_procs    = run("ProcessPoolExecutor",          ProcessPoolExecutor, io_task, IO_ARGS, N_WORKERS)

    print(f"\n  Thread speedup vs sequential:  {t_io_seq / t_io_threads:.2f}×  (expect ~{N_WORKERS}×)")
    print(f"  Process speedup vs sequential: {t_io_seq / t_io_procs:.2f}×  (expect ~{N_WORKERS}×, overkill)")

    # ── Pickling failure demo ─────────────────────────────────────────────────
    print("\nPickling constraint demo:")
    bad_fn = lambda x: x * 2
    try:
        with ProcessPoolExecutor() as pool:
            list(pool.map(bad_fn, [1, 2, 3]))
        print("  (no error — unexpected)")
    except Exception as exc:
        print(f"  Lambda rejected as expected: {type(exc).__name__}")

    # ── Your written explanation (fill this in after running) ─────────────────
    EXPLANATION = """
    TODO: After running, write 4–6 sentences here.

    1. CPU + threads: explain why the result is near-sequential in GIL terms.
    2. CPU + processes: explain where the speedup comes from and what it costs.
    3. I/O + threads: explain how GIL release during sleep enables overlap.
    4. I/O + processes: note the result is similar but mention the fork overhead
       and why this model is wasteful here.
    """
    print(f"\nYour explanation:\n{EXPLANATION}")
```

---

## Pitfalls

### Pitfall 1: Using threads for CPU-bound work and wondering why it's slow

**Mistake:** Spawning 16 threads to parallelize a matrix multiplication written in pure Python and seeing no speedup — or worse, a slowdown from GIL contention and context-switch overhead.

**Fix:** Profile first. Confirm the task is CPU-bound (CPU pegged, no waiting). Then switch to `ProcessPoolExecutor`. If you're using NumPy, check whether its operations already release the GIL — if they do, threads may already parallelize correctly.

---

### Pitfall 2: Forgetting `if __name__ == "__main__":` with `ProcessPoolExecutor`

**Mistake:** On Windows (and sometimes macOS), `multiprocessing` uses the `spawn` start method, which re-imports the module in each child process. If your pool startup code runs at module level, each child process spawns more children — an infinite fork bomb.

**Fix:** Always guard the entry point:

```python
if __name__ == "__main__":
    with ProcessPoolExecutor() as pool:
        ...
```

This is not optional on Windows. On Linux (where the default is `fork`), you'll get away without it, which is why this bug often doesn't surface in development but explodes in production on different OS.

---

### Pitfall 3: Passing un-picklable objects to a process pool

**Mistake:** Wrapping a method call in a lambda and passing it to `pool.map()`, then getting a cryptic `AttributeError` or `PicklingError`.

**Fix:** Define your worker function at module level (not inside another function or as a lambda). If the function needs context, pass it as an explicit argument or use `functools.partial`. If you need to pass a class instance, make sure the class is importable and all its attributes are picklable.

```python
# Bad — lambda is not picklable
pool.map(lambda x: transform(x, config), items)

# Good — top-level function
def worker(x):
    return transform(x, config)   # config captured from module scope

pool.map(worker, items)

# Also good — functools.partial
from functools import partial
pool.map(partial(transform, config=config), items)
```

---

### Pitfall 4: Assuming threads are safe because the GIL exists

**Mistake:** Writing code like this and thinking it's thread-safe:

```python
counter = 0

def increment():
    global counter
    for _ in range(100_000):
        counter += 1
```

**Reality:** `counter += 1` compiles to multiple bytecodes (LOAD, ADD, STORE). The GIL can switch threads between any two of them. The final value of `counter` is a data race.

**Fix:** Use `threading.Lock` for shared mutable state, or use `queue.Queue` to pass data between threads rather than sharing it. Or redesign so each thread owns its own data and results are collected at the end.

```python
import threading

counter = 0
lock = threading.Lock()

def safe_increment():
    global counter
    for _ in range(100_000):
        with lock:
            counter += 1
```

---

### Pitfall 5: Using `ProcessPoolExecutor` for tasks that share a lot of state

**Mistake:** Designing a worker that needs to read from and write to a shared large dictionary, then using a `Manager().dict()` proxy — and watching performance crater.

**Fix:** Rethink the data flow. Process pools work best when workers are stateless: they receive inputs, compute outputs, and return results. Shared mutable state across processes is expensive. If your workers genuinely must share state, that's a signal to reconsider whether multiprocessing is the right model — perhaps a single-process async or threaded design with explicit locking serves better.

---

### Pitfall 6: Ignoring the process startup overhead when benchmarking

**Mistake:** Running a process pool on tasks that are only a few milliseconds each and concluding "multiprocessing is slower than threads" for CPU work.

**Fix:** Process startup cost is real but amortized over the lifetime of the pool (especially with `with ProcessPoolExecutor() as pool:`). The per-process startup happens once; tasks within the pool reuse the worker processes. The overhead matters if tasks are very short-lived — use chunking (`chunksize` argument to `pool.map()`) or batch small tasks into larger ones before dispatching.

---

### Pitfall 7: Choosing between threads and async for I/O

**Mistake:** Reaching for `ThreadPoolExecutor` for a service that makes 10,000 simultaneous HTTP requests, then hitting OS thread limits or memory pressure.

**Fix:** Threads work fine for moderate concurrency (tens to low hundreds of I/O tasks). For high concurrency (thousands of simultaneous connections), `asyncio` is the better model — a single thread scheduling thousands of coroutines is far lighter than thousands of OS threads. L09 covers this in depth. The practical rule: if your framework or library is async-native (aiohttp, httpx, asyncpg), use async. If it's blocking-native (requests, psycopg2), use threads.

---

## Terms Used

**GIL (Global Interpreter Lock)**
A mutex in CPython that allows only one thread to execute Python bytecode at a time. Exists to protect reference-count operations from data races. Released during I/O and C extension calls that opt out of it.

**CPU-bound**
A workload whose bottleneck is computation — the CPU is fully utilized and the program would run faster with more CPU throughput. Example: numerical simulation, text parsing, image encoding.

**I/O-bound**
A workload whose bottleneck is waiting — the CPU is mostly idle while the program waits on network, disk, database, or other external systems. Example: web scraping, database queries, file processing.

**Thread**
A unit of execution within a process that shares the process's memory space. Cheap to create, shares state without serialization, but subject to the GIL in CPython.

**Process**
An independent execution environment with its own memory space and its own GIL instance. Enables true parallelism but requires serialization (pickling) to exchange data.

**Pickling**
Python's object serialization mechanism (`pickle` module). Converting a Python object to a byte stream so it can be passed across process boundaries. Not all objects are picklable.

**`concurrent.futures`**
A standard library module providing `ThreadPoolExecutor` and `ProcessPoolExecutor` with a unified API (`map`, `submit`, `as_completed`, `Future`).

**`ThreadPoolExecutor`**
A thread-based executor from `concurrent.futures`. Manages a pool of threads, dispatches callables to them, and collects results. Good for I/O-bound work.

**`ProcessPoolExecutor`**
A process-based executor from `concurrent.futures`. Manages a pool of subprocesses, dispatches picklable callables, and collects results. Good for CPU-bound work.

**`Future`**
An object representing a computation that hasn't completed yet. Returned by `pool.submit()`. Call `.result()` to block until the value is available.

**Race condition**
A bug where the result of a computation depends on the unpredictable interleaving of multiple threads' operations on shared mutable state.

**Free-threaded Python / no-GIL**
An experimental CPython build (available from Python 3.13 behind a flag) that removes the GIL, enabling true thread-level parallelism for CPU-bound Python. Not yet the default; check current Python release notes for status.

**`spawn` vs `fork` start method**
Multiprocessing start methods on different OSes. `fork` (Linux default) clones the parent process including its memory state — fast but can inherit file handles or locks. `spawn` (Windows and macOS default from Python 3.8) starts a fresh Python interpreter and re-imports the module — safe but slower. Determines whether `if __name__ == "__main__":` is required.

---

## Going Deeper

**From here:**

- **`asyncio` and the event loop model** — Once you've seen that threads are good for moderate I/O concurrency but impractical at scale, L09 shows how `asyncio` handles thousands of concurrent I/O operations on a single thread via cooperative coroutine scheduling. The bridge: threads release the GIL and let other threads run; `asyncio` coroutines `await` and let other coroutines run — same concurrency idea, different mechanism, different constraints.

- **`multiprocessing` internals** — `multiprocessing.Pool` predates `concurrent.futures` and offers finer control (initializers, maxtasksperchild, pool.starmap, pool.apply_async). Worth reading its docs once you've internalized the `concurrent.futures` API.

- **Shared memory** — `multiprocessing.shared_memory` (Python 3.8+) lets processes share raw bytes without pickling. Useful for sharing large NumPy arrays across workers. Read the docs carefully; you manage the lifecycle manually.

- **The `threading` module directly** — `concurrent.futures.ThreadPoolExecutor` is the right abstraction for pools of independent tasks. For coordinating long-running threads with queues, events, barriers, and semaphores, read `threading` directly.

- **NumPy and the GIL** — Many NumPy operations release the GIL during their C-level computation. This means `ThreadPoolExecutor` *can* parallelize NumPy-heavy CPU work. Profile to verify; don't assume.

- **PEP 703 (no-GIL)** — The design document for free-threaded CPython. Worth reading to understand what guarantees disappear without the GIL and what the Python community is doing to replace them.

**Next rung:** L09 — `asyncio` and Structured Concurrency. You know threads release the GIL during I/O and let other threads run; now learn how a single-threaded event loop achieves higher I/O concurrency without threads at all, and why structured concurrency (task groups, cancellation, timeouts) matters for writing correct async code that doesn't leak.
