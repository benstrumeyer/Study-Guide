# Comprehensions, Generators, and Lazy Iteration
> **Build pipelines, not buckets**: stream data one item at a time instead of loading everything into memory at once.

**Tier:** Novice  ·  **Lesson handle:** Process a file too large to fit in memory by building a lazy generator pipeline (read lines → filter → transform → aggregate) that holds constant memory, then prove with a memory measurement that the comprehension-based eager version would have blown up.

---

## Intuition

Imagine you are assigned to count every word starting with "s" across a library's entire archive — thousands of books stored in filing cabinets. You have two strategies.

**Strategy A (eager):** Photocopy every page from every book, pile the copies on the floor, then count. By the time you are done copying, your room is buried under paper. You haven't even started counting yet. This is what a list comprehension does with a large dataset: it builds the entire collection in memory before any work happens.

**Strategy B (lazy):** Walk to the first cabinet, open the first book, read one page, count the words on that page, put the page back, move on. At any moment you are holding exactly one page. It takes the same total time to count, but your hands never hold more than one page. This is what a generator does.

The deeper insight: for most real-world pipelines — filtering logs, transforming CSV rows, aggregating sensor data — you never actually need all the items in memory simultaneously. You only need one item at a time, processed left-to-right through the pipeline. Generators give you that.

A second intuition about comprehensions: they are not wrong, they are just eager. A list comprehension is the right tool when you need random access, multiple passes, or the resulting list has a bounded, manageable size. The mistake is using a list comprehension out of habit on a dataset that is too large to fit, or inside a tight loop where you only ever consume the first few items.

---

## What's Actually Happening

### The iterator protocol

Python's `for` loop does not know about lists specifically. It knows about *iterators*. Before iterating, Python calls `iter(obj)` on whatever you hand it. That returns an iterator object — an object with a `__next__()` method. Each call to `__next__()` produces the next value, and when the sequence is exhausted it raises `StopIteration`. The `for` loop catches that exception silently and stops.

```python
numbers = [10, 20, 30]
it = iter(numbers)      # calls numbers.__iter__()
print(next(it))         # calls it.__next__() → 10
print(next(it))         # → 20
print(next(it))         # → 30
next(it)                # raises StopIteration
```

Any object that implements `__iter__` and `__next__` is an iterator. Lists, tuples, dicts, strings, and files are all *iterables* (they have `__iter__`), but they are not iterators until you call `iter()` on them. A generator is both at once: it is its own iterator.

### Comprehensions are eager syntactic sugar

A list comprehension `[expr for x in iterable if cond]` is equivalent to:

```python
result = []
for x in iterable:
    if cond:
        result.append(expr)
```

It evaluates the entire iterable immediately and constructs the list before your code can do anything with it. Memory usage is proportional to the size of the output list.

Dict and set comprehensions work identically: `{k: v for ...}` and `{expr for ...}`. They are always eager.

### Generator expressions are lazy list comprehensions

Swap the square brackets for parentheses and you get a *generator expression*:

```python
squares_list = [x**2 for x in range(10)]        # list, built immediately
squares_gen  = (x**2 for x in range(10))         # generator, built lazily
```

The generator object sits idle until you ask it for a value. Each call to `next()` (or each iteration of a `for` loop) runs the internal machinery just far enough to produce one value, then *suspends*. No values are computed in advance.

### Generator functions and `yield`

A generator expression is anonymous. For anything more complex — multi-step logic, local state, cleanup — you write a generator function using `yield`:

```python
def squares(n):
    for i in range(n):
        yield i ** 2
```

When Python sees `yield` inside a function, it transforms the entire function into a generator factory. Calling `squares(5)` does not run any code — it returns a generator object. The code runs only when you iterate:

```python
gen = squares(5)
print(next(gen))   # runs up to the first yield → 0
print(next(gen))   # resumes, runs up to the second yield → 1
```

Each `yield` is a *suspension point*. The generator's local variables and execution position are preserved between calls. When the function returns (falls off the end or hits `return`), `StopIteration` is raised automatically.

This is the key difference from a regular function: a regular function runs to completion and returns once. A generator function can return many values, one at a time, pausing between each.

```mermaid
stateDiagram-v2
    [*] --> Created: call generator function
    Created --> Running: next() called
    Running --> Suspended: yield reached
    Suspended --> Running: next() called again
    Running --> Exhausted: function returns
    Exhausted --> [*]
```
*A generator is a state machine: each `next()` call resumes it until the next `yield` or until it exhausts.*

### `yield from`

When one generator needs to delegate to another iterable, `yield from` saves you the manual loop:

```python
def chain(a, b):
    yield from a   # equivalent to: for x in a: yield x
    yield from b
```

`yield from` also wires up `send()` and `throw()` correctly if you are doing advanced coroutine work, which is why it is preferred over the manual loop even for simple delegation.

### `itertools` as a lazy pipeline toolkit

The `itertools` module in the standard library is a collection of lazy iterator-building blocks. Everything in it returns an iterator, consuming memory proportional to one item at a time (with a few exceptions like `tee`).

Key tools for everyday pipelines:

| Function | What it does |
|---|---|
| `itertools.islice(it, n)` | Take the first n items (lazy head) |
| `itertools.chain(*iterables)` | Concatenate iterables without materializing them |
| `itertools.filterfalse(pred, it)` | Items where pred is False |
| `itertools.takewhile(pred, it)` | Items until pred fails |
| `itertools.dropwhile(pred, it)` | Skip items until pred fails, then yield rest |
| `itertools.accumulate(it, func)` | Running aggregate (like a lazy `reduce`) |
| `itertools.groupby(it, key)` | Group consecutive equal keys (requires sorted input) |
| `itertools.starmap(func, it)` | Like `map`, but unpacks each item as args |
| `itertools.tee(it, n)` | Fork one iterator into n independent copies (uses memory — use sparingly) |

Built-in `map()`, `filter()`, and `zip()` are also lazy in Python 3. They return iterator objects, not lists.

### Memory model: eager vs. lazy

```
Eager pipeline (list comprehensions):

[disk] → [full list A in RAM] → [full list B in RAM] → [full list C in RAM] → result

Lazy pipeline (generators):

[disk] → item → item → item → result
         (one at a time, constant memory)
```

The eager pipeline uses memory proportional to the size of each intermediate collection. The lazy pipeline uses memory proportional to one item regardless of dataset size. For a 10 GB log file, the difference is the difference between crashing and not.

---

## The Workflow (copy this)

Use this five-step procedure whenever you need to build a lazy data pipeline.

**1. Sketch the stages as plain English.**

Write out what needs to happen to each record:
- Read lines from file
- Skip blank lines and comments
- Parse each line into a structured record
- Filter to records matching a condition
- Transform records into output values
- Aggregate into a final result

**2. Write each stage as a generator function.**

One function per concern. Each function accepts an iterable and yields values. This makes stages independently testable and reusable.

```python
def read_lines(path):
    with open(path) as f:
        yield from f

def skip_blanks(lines):
    for line in lines:
        stripped = line.strip()
        if stripped:
            yield stripped

def parse(lines):
    for line in lines:
        parts = line.split(",")
        yield parts  # or a dataclass, dict, etc.

def filter_by(records, column, value):
    for record in records:
        if record[column] == value:
            yield record

def extract_field(records, column):
    for record in records:
        yield record[column]
```

**3. Compose the pipeline.**

Wire the stages together by passing each generator into the next. Nothing runs yet:

```python
lines   = read_lines("data.csv")
clean   = skip_blanks(lines)
records = parse(clean)
hits    = filter_by(records, column=0, value="ERROR")
values  = extract_field(hits, column=2)
```

**4. Aggregate with a single eager terminal operation.**

The pipeline is lazy until you consume it. Use one terminal call — `sum()`, `max()`, `collections.Counter()`, a `for` loop, etc. — to drive the pipeline to completion:

```python
total = sum(float(v) for v in values)
```

**5. Measure and verify.**

Use `tracemalloc` to confirm constant memory usage (see the artifact section below).

---

## Produce the Artifact

Below is a complete, runnable script. It generates a fake large dataset, processes it two ways, and prints the memory difference.

```python
"""
L03 artifact: lazy generator pipeline vs. eager list comprehension.
Run with: python l03_pipeline.py
"""

import tracemalloc
import itertools
import random
import string
import os
import tempfile

# ── 1. Generate a large fake CSV file ───────────────────────────────────────

LEVELS  = ["DEBUG", "INFO", "WARNING", "ERROR"]
MODULES = ["auth", "db", "api", "cache", "worker"]

def generate_log_file(path: str, n_rows: int = 500_000) -> None:
    """Write n_rows lines of fake log CSV: level,module,value"""
    with open(path, "w") as f:
        f.write("level,module,value\n")          # header
        for _ in range(n_rows):
            level  = random.choice(LEVELS)
            module = random.choice(MODULES)
            value  = random.randint(1, 10_000)
            f.write(f"{level},{module},{value}\n")

# ── 2. Generator pipeline ────────────────────────────────────────────────────

def read_lines(path: str):
    """Yield raw lines from a file, skipping the header."""
    with open(path) as f:
        next(f)                # skip header
        yield from f

def parse_row(lines):
    """Parse each CSV line into a (level, module, value) tuple."""
    for line in lines:
        parts = line.rstrip("\n").split(",")
        if len(parts) == 3:
            level, module, raw_value = parts
            try:
                yield level, module, int(raw_value)
            except ValueError:
                pass           # skip malformed rows

def only_errors(rows):
    """Keep only ERROR-level rows."""
    for level, module, value in rows:
        if level == "ERROR":
            yield level, module, value

def extract_values(rows):
    """Yield just the integer value from each row."""
    for _level, _module, value in rows:
        yield value

def lazy_sum(path: str) -> int:
    """Process the file in constant memory and return the sum of ERROR values."""
    lines  = read_lines(path)
    parsed = parse_row(lines)
    errors = only_errors(parsed)
    values = extract_values(errors)
    return sum(values)

# ── 3. Eager equivalent ──────────────────────────────────────────────────────

def eager_sum(path: str) -> int:
    """Load everything into lists, then aggregate. Memory-intensive version."""
    with open(path) as f:
        raw_lines = f.readlines()            # entire file into one list

    # skip header, parse all rows
    all_rows = [
        (parts[0], parts[1], int(parts[2]))
        for line in raw_lines[1:]
        if len(parts := line.rstrip("\n").split(",")) == 3
        and parts[2].isdigit()
    ]

    # filter to errors
    error_rows = [row for row in all_rows if row[0] == "ERROR"]

    # extract values
    error_values = [row[2] for row in error_rows]

    return sum(error_values)

# ── 4. Memory measurement harness ────────────────────────────────────────────

def measure(label: str, fn, *args) -> tuple[int, int]:
    """Run fn(*args), return (result, peak_memory_in_bytes)."""
    tracemalloc.start()
    result = fn(*args)
    _current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print(f"[{label}]  result={result:,}  peak_memory={peak / 1024**2:.2f} MB")
    return result, peak

# ── 5. Main ──────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    with tempfile.NamedTemporaryFile(
        mode="w", suffix=".csv", delete=False
    ) as tmp:
        tmp_path = tmp.name

    try:
        N = 500_000
        print(f"Generating {N:,} log rows → {tmp_path}")
        generate_log_file(tmp_path, n_rows=N)
        size_mb = os.path.getsize(tmp_path) / 1024**2
        print(f"File size: {size_mb:.1f} MB\n")

        lazy_result,  lazy_peak  = measure("lazy (generators)", lazy_sum,  tmp_path)
        eager_result, eager_peak = measure("eager (lists)     ", eager_sum, tmp_path)

        assert lazy_result == eager_result, "Results diverged — bug!"
        ratio = eager_peak / lazy_peak if lazy_peak else float("inf")
        print(f"\nEager used {ratio:.1f}x more peak memory than lazy.")
    finally:
        os.unlink(tmp_path)
```

### What to expect when you run it

On a typical machine with 500,000 rows, the eager version peaks at somewhere around 50–150 MB (depending on Python version, OS, and row contents). The lazy version peaks at a few hundred kilobytes — roughly two to three orders of magnitude less, flat regardless of how many rows you add.

Try increasing `N` to `5_000_000`. The lazy version's peak barely moves. The eager version's peak climbs linearly. At some N it will either exhaust your available RAM or cause the OS to swap, slowing to a crawl.

### Bonus: using `itertools` in the pipeline

The pipeline above uses hand-written generator functions. You can also compose it using `itertools` and built-in `map`/`filter`:

```python
import itertools

def lazy_sum_itertools(path: str) -> int:
    with open(path) as f:
        next(f)                                   # skip header
        rows   = (line.rstrip("\n").split(",") for line in f)
        valid  = (r for r in rows if len(r) == 3 and r[2].isdigit())
        parsed = ((r[0], r[1], int(r[2])) for r in valid)
        errors = filter(lambda r: r[0] == "ERROR", parsed)
        values = (v for _, __, v in errors)
        return sum(values)
```

This is more compact but harder to test each stage in isolation. Prefer named generator functions for anything non-trivial.

---

## Pitfalls

### 1. Generators are single-use

A generator is exhausted after one pass. Iterating it a second time yields nothing.

```python
gen = (x for x in range(5))
print(list(gen))   # [0, 1, 2, 3, 4]
print(list(gen))   # []  ← exhausted!
```

**Fix:** If you need multiple passes, either materialize the generator into a list first, or re-create the generator from the source each time.

### 2. Forgetting to drive the pipeline

Generator expressions and generator functions do no work until consumed. If you forget the terminal step, nothing happens.

```python
result = (x**2 for x in range(1_000_000))   # no work done
# ... result just sits there

# Fix: consume it
total = sum(result)
```

This also means you cannot "peek" at a generator without consuming from it.

### 3. Abusing comprehensions for side effects

A comprehension's purpose is to produce a collection. Using one solely for side effects is a misuse that confuses readers and wastes memory on a list you immediately discard.

```python
# Bad: builds a list of Nones just for the prints
[print(x) for x in data]

# Good: use a plain loop
for x in data:
    print(x)
```

### 4. Nesting comprehensions too deeply

Two levels of nesting in a comprehension is usually fine. Three or more is a readability problem. Flatten it into named generator functions.

```python
# Hard to read:
result = [
    cell
    for row in matrix
    for block in row
    for cell in block
    if cell > 0
]

# Better: extract a generator
def positive_cells(matrix):
    for row in matrix:
        for block in row:
            for cell in block:
                if cell > 0:
                    yield cell

result = list(positive_cells(matrix))
```

### 5. `itertools.tee` is not free

`tee(it, n)` appears to copy an iterator lazily, but it must buffer every item produced by the original until all n copies have consumed it. If you only advance one copy, the buffer grows unboundedly — worse than materializing the list.

```python
# Dangerous: if you consume a but not b, memory grows to hold all items
a, b = itertools.tee(huge_generator())
for item in a:
    process(item)
# b has buffered everything above ↑

# Fix: if you need two passes, materialize deliberately
items = list(source_generator())
process_pass_one(items)
process_pass_two(items)
```

### 6. Raising `StopIteration` inside a generator

In Python 3.7+, if a `StopIteration` propagates out of a generator function (e.g., because you called `next()` on an exhausted sub-iterator), Python converts it into a `RuntimeError`. This is PEP 479.

```python
def bad_gen(it):
    while True:
        yield next(it)   # StopIteration from next() becomes RuntimeError!

# Fix: use for, or catch StopIteration explicitly
def good_gen(it):
    yield from it
```

### 7. Generator expressions over mutable objects share references

If the items you yield are mutable (dicts, lists), downstream code that mutates them will affect the source data. This is not generator-specific, but it bites more often with generators because the lazy evaluation makes the timing non-obvious.

```python
rows = [{"val": 1}, {"val": 2}]
gen  = (row for row in rows)
first = next(gen)
first["val"] = 99
print(rows)   # [{"val": 99}, {"val": 2}]  ← rows mutated!

# Fix: yield copies if mutation is a concern
gen = (dict(row) for row in rows)
```

---

## Terms Used

**Iterable**
Any object that can return an iterator when you call `iter()` on it. Lists, tuples, dicts, sets, files, strings, and generators are all iterables. Implements `__iter__`.

**Iterator**
An object with a `__next__()` method that returns the next value or raises `StopIteration`. Also implements `__iter__` (returning itself). Every generator is an iterator.

**Iterator protocol**
The two-method contract (`__iter__` + `__next__`) that Python's `for` loop, `zip`, `map`, `filter`, and most of the standard library rely on.

**Eager evaluation**
Compute all values immediately and store them. A list comprehension is eager.

**Lazy evaluation**
Compute each value only when asked for it. Generator expressions and generator functions are lazy.

**Generator expression**
A lazy comprehension written with parentheses: `(expr for x in it if cond)`. Returns a generator object.

**Generator function**
A function containing at least one `yield` statement. Calling it returns a generator object without running any code. Each `next()` call resumes execution until the next `yield`.

**`yield`**
The keyword that turns a function into a generator factory and marks a suspension point. The yielded value is returned to the caller; the function's state is frozen until the next `next()` call.

**`yield from`**
Delegates iteration to a sub-iterable, wiring up the full generator protocol including `send()` and `throw()`. Preferred over `for x in sub: yield x` for sub-generator delegation.

**Materialization / eager materialization**
The act of consuming a lazy iterator and storing all its results in a concrete collection (usually a list). `list(gen)` materializes a generator.

**`itertools`**
A standard-library module of lazy iterator-building functions. Everything it returns is an iterator; nothing is materialized until consumed.

**`tracemalloc`**
A standard-library module for tracing Python memory allocations. Used here to measure peak heap usage across a code block.

**`StopIteration`**
The exception that signals the end of an iterator. `for` loops catch it silently. PEP 479 converts it into `RuntimeError` if it propagates out of a generator.

**Pipeline**
A chain of processing stages where the output of each stage becomes the input of the next. A lazy pipeline composes generators so only one item moves through all stages at a time.

---

## Going Deeper

### What to study next

**The `functools` module** — `functools.reduce` is the eager complement to `itertools.accumulate`. Understanding when to reduce eagerly versus accumulate lazily rounds out your aggregation toolkit.

**Generator `send()` and two-way communication** — Generators can receive values via `gen.send(value)`, making them coroutines. This is the foundation asyncio builds on. You do not need this for data pipelines, but it is the conceptual bridge to async/await.

**Memory profiling in practice** — Beyond `tracemalloc`, tools like `memory_profiler` (third-party) and `sys.getsizeof` give you line-by-line memory attribution. Practice running them on the artifact from this lesson.

**`more-itertools`** — A well-maintained third-party library that extends `itertools` with many composable tools. Worth knowing exists; check current docs for the latest additions.

**Reading CPython's implementation** — The generator object is defined in `Objects/genobject.c` in the CPython source. If you are curious how `yield` suspension works at the bytecode level, examine the `YIELD_VALUE` opcode in the `dis` module output.

### Bridge to L04

This lesson treated functions as pipelines — things data flows through. The next lesson, **Functions as First-Class Objects: Closures and Decorators**, asks a different question: what happens when a function is itself a value that can be stored, passed around, and wrapped? Once you understand that, you can add behavior to your generator functions — timing, logging, retry logic — without touching their internals.
