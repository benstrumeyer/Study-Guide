# Pythonic Idioms and the Standard-Library Toolbelt
> **Stop reinventing the wheel**: reach for the idiom or the battery-included module and your code becomes shorter, clearer, and more trustworthy.

**Tier:** Novice  ·  **Lesson handle:** Refactor a verbose, C-style loop-heavy script into idiomatic Python — replacing manual index loops with `enumerate`/`zip`, hand-rolled counting with `collections.Counter`, and `os.path` string-juggling with `pathlib` — and show it is both shorter and clearer.

---

## Intuition

Imagine two chefs preparing the same dish. Chef A chops every vegetable by hand, measures every spice grain by grain, and describes every step out loud as they go. Chef B reaches for a mandoline, uses pre-measured spice blends, and works silently because the tools encode the intent. Same meal, but Chef B's kitchen is quieter, faster, and less error-prone.

Python is Chef B's kitchen. The language ships with an enormous set of "spice blends" — built-in idioms that encode common patterns so you don't have to spell them out, and a standard library (the "batteries") that covers an enormous range of everyday tasks without a single `pip install`. The Pythonic way is to reach for those tools reflexively, the way an experienced chef reaches for a mandoline instead of a knife when slicing thin.

The flip side: Python also lets you write code that looks like translated C or Java — explicit index loops, manual flag variables, string concatenation to build paths. That code works, but it is noisier than it needs to be. Every extra line is a line a reader must parse, a line that can contain a bug, a line that obscures what the code is actually doing. Pythonic code minimises that noise by trusting the idioms and the stdlib.

This lesson is about building those reflexes. By the end you will look at a verbose script and immediately see the handful of transformations that would make it idiomatic.

---

## What's actually happening

### The language data model enables idioms

Python's "magic" is mostly the data model: the interpreter dispatches a handful of built-in operations to dunder methods on objects. This means that idioms like `for item in collection` or `if value` work uniformly across all objects that implement the right dunders — not just the built-in types. That uniformity is what makes the idioms safe to reach for anywhere.

### Truthiness

Every Python object has a truth value. `0`, `""`, `[]`, `{}`, `None`, and `False` are falsy; almost everything else is truthy. This is enforced through the `__bool__` (or `__len__`) dunder. The implication: you rarely need `== None`, `== []`, or `len(x) > 0` in a boolean context — just write `if x`.

### Unpacking

Assignment in Python is not just "put value in slot" — it is pattern-matched against the right-hand side. `a, b = (1, 2)` and `first, *rest = [1, 2, 3, 4]` both destructure the right-hand side according to the left-hand pattern. Under the hood this calls `__iter__` on the right side and hands out values one by one (or collects the remainder into a list for starred targets). No index arithmetic, no off-by-one errors.

### Iteration protocol

`for x in obj` calls `iter(obj)` to get an iterator, then calls `next()` on that iterator repeatedly until `StopIteration`. Any object that implements `__iter__` and `__next__` participates. The built-in functions `enumerate`, `zip`, `reversed`, `sorted`, and `map` all return iterators (lazy objects) rather than lists. They do no work until you ask for items.

### EAFP vs LBYL

"Easier to Ask Forgiveness than Permission" (EAFP) means trying the operation and catching the exception if it fails. "Look Before You Leap" (LBYL) means checking a precondition first. Python's idiom is EAFP: `try/except` is idiomatic, whereas checking `os.path.exists` before opening a file introduces a race condition and duplicates logic the `open()` call itself performs. EAFP code is shorter and correct under concurrency; LBYL code is longer and can still fail.

### The stdlib philosophy

The Python standard library was designed under the "one obvious way" principle from the Zen of Python (`import this`). For any common task — parsing JSON, walking a directory tree, counting items in a sequence, building a command-line interface — there is a single, well-tested module. The reflex to reach for it rather than rolling your own is the biggest productivity multiplier Python offers.

---

## The workflow (copy this)

Use this procedure every time you look at a verbose Python script and want to make it idiomatic.

1. **Read the script for intent, not mechanics.** Ask: what does each loop or block accomplish in one sentence? Write that sentence as a comment above the block.

2. **Spot index loops.** Any `for i in range(len(x)):` that uses `i` only to access `x[i]` (or `x[i]` and a parallel list `y[i]`) is a candidate. Replace with `for item in x` or `for item_x, item_y in zip(x, y)`. If you also need the index, use `enumerate`.

3. **Spot manual accumulation.** Any pattern that starts with `result = {}` or `result = []` and grows it inside a loop by checking `if key in result` first is a candidate for `collections.defaultdict` or `collections.Counter`. Apply the right one.

4. **Spot path string-building.** Any code using `os.path.join`, `os.path.dirname`, `os.path.splitext`, or string concatenation to work with file paths is a candidate for `pathlib.Path`. Replace the whole chain with `Path` methods.

5. **Spot conditional assignments.** Any three-line `if/else` that sets a single variable is a candidate for a ternary expression: `value = a if condition else b`.

6. **Spot None/empty checks.** Any `if len(x) > 0`, `if x != []`, or `if x is not None and x != ""` in a boolean context is a candidate for `if x` or `if not x`.

7. **Spot format strings.** Any `"Hello " + name + "!"` or `"Hello %s!" % name` is a candidate for an f-string: `f"Hello {name}!"`.

8. **Spot LBYL guards.** Any `if os.path.exists(path): open(path)` pattern is a candidate for `try/except FileNotFoundError`.

9. **Run tests (or the script) before and after.** The refactor should produce identical output. If you have no tests, write a quick `assert` or two before touching anything.

10. **Measure length.** Count lines before and after. A good Pythonic refactor typically removes 30–50% of lines without losing any information.

---

## Produce the artifact

Below is a concrete before/after refactor. The "before" script is realistic — the kind of code a programmer fluent in another language writes on day one of Python. The "after" is the same logic, idiomatically rewritten.

### The task

Read a directory of `.log` files. For each file, count how many times each HTTP status code appears on lines that look like `200 GET /path`. Produce a summary sorted by count descending. Also print the most common status code across all files.

### Before (C-style Python — 72 lines)

```python
import os
import sys

def main():
    if len(sys.argv) < 2:
        print("Usage: summarise.py <log_dir>")
        sys.exit(1)

    log_dir = sys.argv[1]

    if not os.path.isdir(log_dir):
        print("Not a directory: " + log_dir)
        sys.exit(1)

    # collect log files
    all_files = os.listdir(log_dir)
    log_files = []
    for i in range(len(all_files)):
        fname = all_files[i]
        if fname.endswith(".log"):
            log_files.append(os.path.join(log_dir, fname))

    if len(log_files) == 0:
        print("No log files found.")
        sys.exit(0)

    # count status codes per file
    total_counts = {}  # status_code -> total count across all files

    for i in range(len(log_files)):
        path = log_files[i]
        file_counts = {}

        f = open(path, "r")
        lines = f.readlines()
        f.close()

        for j in range(len(lines)):
            line = lines[j].strip()
            parts = line.split(" ")
            if len(parts) >= 3:
                status = parts[0]
                if status.isdigit():
                    if status not in file_counts:
                        file_counts[status] = 0
                    file_counts[status] = file_counts[status] + 1

        # print per-file summary
        fname = os.path.basename(path)
        print("File: " + fname)
        sorted_codes = sorted(file_counts.keys(), key=lambda k: file_counts[k], reverse=True)
        for k in range(len(sorted_codes)):
            code = sorted_codes[k]
            count = file_counts[code]
            print("  " + code + ": " + str(count))

        # merge into total
        for code in file_counts:
            if code not in total_counts:
                total_counts[code] = 0
            total_counts[code] = total_counts[code] + file_counts[code]

    # find top overall status code
    if len(total_counts) == 0:
        print("No status codes found.")
    else:
        top_code = None
        top_count = 0
        for code in total_counts:
            if total_counts[code] > top_count:
                top_count = total_counts[code]
                top_code = code
        print("Most common overall: " + top_code + " (" + str(top_count) + " times)")

if __name__ == "__main__":
    main()
```

Spend a moment reading it. Notice: four `range(len(...))` loops, manual dict initialisation with `if key not in d: d[key] = 0`, string concatenation for messages, raw `open/close` without a context manager, `os.path` gymnastics, and a hand-rolled "find the maximum" at the end.

### After (idiomatic Python — 38 lines)

```python
import sys
from collections import Counter
from pathlib import Path

def main():
    if len(sys.argv) < 2:
        print("Usage: summarise.py <log_dir>")
        sys.exit(1)

    log_dir = Path(sys.argv[1])

    if not log_dir.is_dir():
        print(f"Not a directory: {log_dir}")
        sys.exit(1)

    log_files = sorted(log_dir.glob("*.log"))

    if not log_files:
        print("No log files found.")
        sys.exit(0)

    total: Counter = Counter()

    for path in log_files:
        file_counts: Counter = Counter()

        with path.open() as f:
            for line in f:
                parts = line.split()
                if len(parts) >= 3 and parts[0].isdigit():
                    file_counts[parts[0]] += 1

        print(f"File: {path.name}")
        for code, count in file_counts.most_common():
            print(f"  {code}: {count}")

        total.update(file_counts)

    if not total:
        print("No status codes found.")
    else:
        top_code, top_count = total.most_common(1)[0]
        print(f"Most common overall: {top_code} ({top_count} times)")

if __name__ == "__main__":
    main()
```

Let's walk through every transformation.

---

### Transformation 1: `os.path` → `pathlib.Path`

**Before:**
```python
import os
log_dir = sys.argv[1]
if not os.path.isdir(log_dir):
    ...
log_files.append(os.path.join(log_dir, fname))
fname = os.path.basename(path)
```

**After:**
```python
from pathlib import Path
log_dir = Path(sys.argv[1])
if not log_dir.is_dir():
    ...
# joining is just /
path.name  # basename
```

`pathlib.Path` turns path manipulation into method calls on an object rather than free functions on strings. `Path("dir") / "sub" / "file.txt"` reads as naturally as the path looks. `.name` gives the filename, `.stem` the filename without extension, `.suffix` the extension, `.parent` the containing directory. Glob patterns work too: `log_dir.glob("*.log")` returns an iterator of `Path` objects matching the pattern, replacing the manual `os.listdir` + filter loop entirely.

---

### Transformation 2: Manual filter loop → `glob` or a comprehension

**Before:**
```python
all_files = os.listdir(log_dir)
log_files = []
for i in range(len(all_files)):
    fname = all_files[i]
    if fname.endswith(".log"):
        log_files.append(os.path.join(log_dir, fname))
```

**After:**
```python
log_files = sorted(log_dir.glob("*.log"))
```

Six lines collapse to one. The `sorted()` call makes the order deterministic across operating systems (directory listing order is not guaranteed). Wrapping a lazy iterator in `sorted()` forces it eagerly — that is fine here because we need all the files anyway.

---

### Transformation 3: Manual dict accumulation → `collections.Counter`

**Before:**
```python
file_counts = {}
...
if status not in file_counts:
    file_counts[status] = 0
file_counts[status] = file_counts[status] + 1
```

**After:**
```python
file_counts: Counter = Counter()
...
file_counts[parts[0]] += 1
```

`Counter` is a dict subclass that returns `0` for missing keys, so the guard check disappears. It also provides `.most_common()`, which returns items in descending count order — eliminating the manual sort entirely.

The merge pattern also simplifies:

**Before:**
```python
for code in file_counts:
    if code not in total_counts:
        total_counts[code] = 0
    total_counts[code] = total_counts[code] + file_counts[code]
```

**After:**
```python
total.update(file_counts)
```

`Counter.update` adds counts from another counter (or any iterable). One line replaces five.

---

### Transformation 4: `range(len(...))` → direct iteration

**Before:**
```python
for i in range(len(log_files)):
    path = log_files[i]
    ...
for j in range(len(lines)):
    line = lines[j].strip()
```

**After:**
```python
for path in log_files:
    ...
for line in f:  # files are iterable line-by-line
```

`range(len(x))` exists so you can write `x[i]`. If you only need the value, not the index, iterate directly. File objects are iterable: `for line in f` yields lines one at a time without reading the entire file into memory first — a bonus for large logs.

If you need both index and value, use `enumerate`:
```python
for i, path in enumerate(log_files):
    print(f"Processing file {i+1} of {len(log_files)}: {path.name}")
```

---

### Transformation 5: Raw `open/close` → `with` statement

**Before:**
```python
f = open(path, "r")
lines = f.readlines()
f.close()
```

**After:**
```python
with path.open() as f:
    for line in f:
        ...
```

The `with` statement guarantees `f.close()` even if an exception is raised mid-loop. The before version leaks the file handle on any exception. Also, iterating over `f` directly streams lines; `f.readlines()` loads everything into memory at once. For a large log file the streaming approach is meaningfully better.

---

### Transformation 6: String concatenation → f-strings

**Before:**
```python
print("File: " + fname)
print("  " + code + ": " + str(count))
print("Most common overall: " + top_code + " (" + str(top_count) + " times)")
```

**After:**
```python
print(f"File: {path.name}")
print(f"  {code}: {count}")
print(f"Most common overall: {top_code} ({top_count} times)")
```

F-strings (formatted string literals, introduced in Python 3.6) evaluate expressions inside `{}` at runtime. No `str()` calls, no `+` operators, no mismatched parentheses. They support format specs inside the braces: `f"{count:,}"` formats with thousands separators, `f"{ratio:.1%}"` formats as a percentage, `f"{name!r}"` calls `repr()`. They are consistently faster than the older `%` and `.format()` styles.

---

### Transformation 7: Hand-rolled max → `Counter.most_common`

**Before:**
```python
top_code = None
top_count = 0
for code in total_counts:
    if total_counts[code] > top_count:
        top_count = total_counts[code]
        top_code = code
```

**After:**
```python
top_code, top_count = total.most_common(1)[0]
```

`Counter.most_common(n)` returns a list of `(element, count)` tuples in descending order. Passing `1` gives the single top entry. Unpacking that tuple into `top_code, top_count` in one assignment replaces eight lines of explicit loop.

---

### Bonus idioms worth knowing (not in the main refactor above)

**`zip` for parallel iteration:**
```python
# Before
for i in range(len(names)):
    print(names[i] + ": " + str(scores[i]))

# After
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

`zip` stops at the shorter sequence. If you need to continue to the end of the longer one, use `itertools.zip_longest`.

**Ternary expression:**
```python
# Before
if count > 1:
    label = "times"
else:
    label = "time"

# After
label = "times" if count > 1 else "time"
```

Use sparingly — a full `if/else` is clearer when the condition or the branches are complex.

**Chained comparisons:**
```python
# Before
if x >= 0 and x <= 100:

# After
if 0 <= x <= 100:
```

Python evaluates this correctly as math notation. Other languages do not.

**Truthy defaults with `or`:**
```python
name = user_input or "Anonymous"
```

If `user_input` is falsy (empty string, `None`, `0`), `name` gets `"Anonymous"`. This is idiomatic but dangerous with numeric inputs where `0` is a valid value — use `if user_input is None` in that case.

**`collections.defaultdict` for grouped accumulation:**
```python
from collections import defaultdict

files_by_extension = defaultdict(list)
for path in some_paths:
    files_by_extension[path.suffix].append(path)
```

`defaultdict(list)` creates an empty list automatically for any new key, so `files_by_extension[ext].append(path)` always works. Compare to the before-version which would require an `if ext not in files_by_extension: files_by_extension[ext] = []` guard.

**`collections.namedtuple` for lightweight records:**
```python
from collections import namedtuple

LogEntry = namedtuple("LogEntry", ["status", "method", "path"])
entry = LogEntry("200", "GET", "/api/users")
print(entry.status)   # "200"
print(entry[0])       # also "200" — it's a tuple
```

`namedtuple` creates a tuple subclass with named fields. Zero overhead over a plain tuple, but far more readable than `entry[0]`. For mutable records, consider `dataclasses.dataclass` (covered in later lessons).

**`itertools` for common iteration patterns:**
```python
import itertools

# chain multiple iterables together without building a list
for item in itertools.chain(list_a, list_b, list_c):
    process(item)

# group consecutive items by a key
for status, group in itertools.groupby(sorted_entries, key=lambda e: e.status):
    count = sum(1 for _ in group)
    print(f"{status}: {count}")

# sliding window (Python 3.10+)
for a, b in itertools.pairwise([1, 2, 3, 4]):
    print(a, b)  # (1,2) (2,3) (3,4)
```

`itertools` is the place to look before writing any loop that combines or transforms multiple iterables.

**`pathlib` extras:**
```python
p = Path("data/logs/access.log")
p.stem          # "access"
p.suffix        # ".log"
p.parent        # Path("data/logs")
p.with_suffix(".gz")   # Path("data/logs/access.gz")
p.read_text()   # read entire file as string
p.write_text("hello")  # write string to file
p.stat().st_size        # file size in bytes

# walk a tree
for path in Path(".").rglob("*.py"):
    print(path)
```

**`json` for serialisation:**
```python
import json

data = {"status": "200", "count": 42}
text = json.dumps(data, indent=2)   # pretty-print
print(text)

parsed = json.loads(text)            # back to dict
print(parsed["count"])               # 42

# read/write a file
with open("output.json", "w") as f:
    json.dump(data, f, indent=2)

with open("output.json") as f:
    loaded = json.load(f)
```

**`argparse` for command-line interfaces:**
```python
import argparse

parser = argparse.ArgumentParser(description="Summarise log files.")
parser.add_argument("log_dir", help="Directory containing .log files")
parser.add_argument("--top", type=int, default=5, help="Number of top codes to show")
parser.add_argument("--verbose", action="store_true")
args = parser.parse_args()

log_dir = Path(args.log_dir)
top_n = args.top
```

This replaces manual `sys.argv` parsing, adds `--help` for free, validates types, and raises a clear error for missing arguments. For any script that takes more than one argument, `argparse` is almost always worth it.

**`datetime` for date arithmetic:**
```python
from datetime import datetime, timedelta, timezone

now = datetime.now(tz=timezone.utc)
yesterday = now - timedelta(days=1)
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
parsed = datetime.strptime("2024-01-15", "%Y-%m-%d")
```

Always use `timezone.utc` when you need a timezone-aware datetime. Naïve datetimes (without timezone) are a common source of subtle bugs.

---

## Pitfalls

### 1. Abusing `or` for defaults with falsy-valid values

```python
# Bug: if the user legitimately passes count=0, this replaces it
count = user_count or 10
```

**Fix:** Use an explicit `None` sentinel:
```python
count = user_count if user_count is not None else 10
```

### 2. Modifying a container while iterating over it

```python
# Bug: skips items because the list shrinks under the loop
for item in my_list:
    if should_remove(item):
        my_list.remove(item)
```

**Fix:** Iterate over a copy, or build a new list:
```python
my_list = [item for item in my_list if not should_remove(item)]
```

### 3. Using `zip` when sequences are different lengths

`zip` silently stops at the shorter one. If this is not what you want:
```python
from itertools import zip_longest
for a, b in zip_longest(list_a, list_b, fillvalue=None):
    ...
```

### 4. `pathlib.glob` vs `rglob`

`glob("*.log")` matches only in the top-level directory. `rglob("*.log")` recurses into subdirectories. Forgetting `r` in `rglob` when you meant to recurse is a common mistake.

### 5. `Counter` counts are additive, not replacement

```python
c = Counter()
c.update({"a": 1})
c.update({"a": 1})  # c["a"] is now 2, not 1
```

If you want to replace rather than accumulate, assign directly: `c["a"] = 1`.

### 6. `defaultdict` hides missing-key bugs

A plain `dict` raises `KeyError` for missing keys, which is often the right error. `defaultdict` silently creates an entry, which can mask bugs where you meant to require a key to exist. Use `defaultdict` only when "create on first access" is intentional.

### 7. Ternary expressions that span multiple lines become unreadable

```python
# Borderline — hard to read
result = some_long_value_name if some_long_condition_expression else other_long_value_name
```

**Fix:** Use a full `if/else` block when either branch or the condition is long.

### 8. f-strings do not support backslashes inside the braces

```python
# SyntaxError in older Python versions
print(f"{'\\n'.join(items)}")
```

**Fix:** Compute the expression before the f-string:
```python
joined = "\n".join(items)
print(f"{joined}")
```

(Python 3.12+ relaxed this restriction, but it is still cleaner to pre-compute for readability.)

### 9. Forgetting to consume a `glob` iterator

`Path.glob()` returns a lazy iterator. If you need to use the result more than once, wrap it in `list()` or `sorted()`:
```python
log_files = list(log_dir.glob("*.log"))
print(f"Found {len(log_files)} files")  # len() works because it's a list now
for path in log_files:
    ...
```

### 10. Using `datetime.now()` without a timezone in networked systems

Naïve datetimes look identical to aware ones but do not compare correctly and behave differently across DST transitions. Default to `datetime.now(tz=timezone.utc)` everywhere.

---

## Terms used

**EAFP (Easier to Ask Forgiveness than Permission)**
The Python idiom of attempting an operation and catching exceptions if it fails, rather than checking preconditions first. Shorter and race-condition-free compared to LBYL.

**LBYL (Look Before You Leap)**
Checking a precondition (e.g., `if key in dict`) before the operation. Common in C-style code; less preferred in idiomatic Python.

**Truthiness**
The implicit boolean value of any Python object. Empty containers, `0`, `None`, and `False` are falsy; almost everything else is truthy. Controlled by `__bool__` / `__len__`.

**Unpacking (destructuring)**
Assigning the elements of an iterable to multiple names in a single statement: `a, b = (1, 2)` or `first, *rest = [1, 2, 3]`. Python pattern-matches the left-hand side against the right-hand side.

**Starred unpacking**
Using `*name` in an unpacking target to collect multiple remaining elements into a list: `first, *middle, last = [1, 2, 3, 4, 5]`.

**`enumerate(iterable, start=0)`**
Built-in that wraps an iterable to yield `(index, value)` pairs. Replaces `range(len(x))` when you need both the index and the value.

**`zip(*iterables)`**
Built-in that yields tuples of corresponding elements from multiple iterables, stopping at the shortest. Replaces parallel-index loops.

**`collections.Counter`**
A dict subclass that counts hashable objects. Missing keys return `0`. Provides `.most_common(n)` and arithmetic operators for combining counts.

**`collections.defaultdict(factory)`**
A dict subclass that calls `factory()` to supply a default value for any missing key. Eliminates the "if key not in d: initialise" pattern.

**`collections.namedtuple(typename, fields)`**
A factory for tuple subclasses with named fields. Read-only, memory-efficient, and usable anywhere a tuple is expected.

**`pathlib.Path`**
An object-oriented representation of a filesystem path. Replaces `os.path.*` functions with methods, and supports the `/` operator for path joining.

**`itertools`**
Standard-library module providing building blocks for iterator combinatorics: `chain`, `groupby`, `pairwise`, `zip_longest`, `islice`, `product`, and more.

**f-string (formatted string literal)**
A string literal prefixed with `f` (or `F`) that evaluates expressions inside `{}` at runtime. Supports format specifications and is the preferred string-formatting method in modern Python.

**Context manager**
An object that defines `__enter__` and `__exit__` and is used with the `with` statement to guarantee setup and teardown. The `with open(...) as f` pattern is the canonical example.

**Ternary expression**
A single-line conditional: `value_if_true if condition else value_if_false`. Idiomatic for simple, short assignments.

**Chained comparison**
Python evaluates `a < b < c` as `a < b and b < c` (and evaluates `b` only once). More readable than the explicit form.

**`itertools.zip_longest`**
Variant of `zip` that continues to the end of the longest iterable, filling missing values with a configurable fill value.

**Lazy iterator**
An iterator that produces values on demand rather than building the entire sequence upfront. `glob`, `zip`, `enumerate`, and `map` all return lazy iterators.

---

## Going deeper

With Pythonic idioms and the stdlib toolbelt in hand, the natural next step is to understand *when* building a full list is wasteful and *how* to avoid it entirely. That is the territory of comprehensions and generators — the subject of Lesson 3.

**What to study before moving on:**

- Read `import this` in a Python shell. Every line of the Zen of Python has a concrete implication for style decisions.
- Browse the `itertools` documentation (docs.python.org) and read the "recipes" section at the bottom — it demonstrates the idiom of composing simple iterators into complex pipelines without materialising intermediate lists.
- Try the refactor exercise in reverse: take the idiomatic "after" version and translate it back into explicit loops. Notice which decisions become ambiguous — that is where idioms encode the most information.
- Explore `collections` beyond `Counter` and `defaultdict`: `OrderedDict`, `deque`, and `ChainMap` each have their specific use cases.
- For path manipulation, read the `pathlib` documentation's comparison table against `os.path` equivalents — it maps every old function to its modern replacement.

**Bridge to Lesson 3 (Comprehensions, Generators, and Lazy Iteration):** The refactor above still materialises the `log_files` list up front and reads each file into memory one line at a time. In Lesson 3 you will learn to describe the entire pipeline — from directory scan through line parsing to counting — as a chain of lazy generators that never build an intermediate list, keeping memory constant even for multi-gigabyte log directories.
