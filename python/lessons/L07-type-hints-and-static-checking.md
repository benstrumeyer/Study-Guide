# Type Hints, Generics, and Static Checking
> **Types as contracts**: Layer a verifiable specification onto Python's dynamism — then let the checker enforce it before the runtime ever runs.

**Tier:** Advanced  ·  **Lesson handle:** Add type hints to an untyped module, define a Protocol to type a duck-typed dependency, and get mypy in strict mode to pass with zero errors — then deliberately introduce a type mismatch and show the checker catches it before runtime.

---

## Intuition

Imagine you are handing off a baton in a relay race. The outgoing runner extends their hand and the incoming runner grabs it — but nobody checks whether both hands are oriented the same way. The baton might be facing the wrong direction. You only find out when someone drops it mid-stride, in front of a crowd.

Python functions are baton hand-offs. Without type hints, you are running that relay blindfolded. A caller might pass an integer where a string is expected, a list where a single item was assumed, or `None` where the code is about to do `.split()`. The interpreter happily accepts the baton. It drops it later — maybe at 2 a.m. in production.

Type hints change the protocol. The outgoing runner now holds the baton in a specific, documented grip. The incoming runner can look at the specification and verify their hand is positioned correctly — before the gun fires. A static checker like mypy plays the role of the race official who inspects every hand-off before the race begins.

The crucial insight: **type hints are not enforcement at runtime**. Python still runs your code the same way with or without them. Hints are read by external tools — mypy, pyright, your IDE's language server — and those tools can say "this baton pass is wrong" without ever executing a line of code. That is exactly what makes them powerful: they are free to check, and they catch entire classes of bugs that tests only catch when you happen to write the right test for the right input.

A second, subtler insight: Python's type system supports *structural* typing through `Protocol`. Rather than requiring inheritance from a base class, you can say "I need any object that has a `.read()` method returning `str`." That maps naturally onto Python's duck-typing culture. You do not have to shoehorn your codebase into a Java-style inheritance hierarchy just to get static checking.

---

## What's Actually Happening

### Gradual typing and the annotation layer

Python annotations (the `: int` and `-> str` syntax) are syntactically part of the language since Python 3.0, but semantically inert at runtime by default. They are stored in `__annotations__` on functions and classes. Nothing in the interpreter enforces them. A type checker is a separate program that reads your source files, builds a type graph, and reports inconsistencies.

This is called *gradual typing*: you can annotate as much or as little as you want. An unannotated function is treated by mypy as returning `Any`, which is compatible with everything — a deliberate escape hatch. Strict mode (`--strict`) narrows that hatch considerably; it flags unannotated functions as errors, forcing you to be explicit.

### `from __future__ import annotations`

In Python 3.10 and earlier, the runtime evaluates annotations eagerly, which means forward references (mentioning a class before it is defined) raise `NameError`. Adding `from __future__ import annotations` at the top of a file makes all annotations strings, evaluated lazily. This also sidesteps circular import issues in large codebases. In Python 3.11+, this is getting baked in more deeply. For maximum compatibility across Python 3.8–3.12, include this import at the top of every typed module.

### The type algebra

The type system gives you a vocabulary:

| Expression | Meaning |
|---|---|
| `x: int` | `x` is exactly an `int` |
| `x: float \| int` | union — either type (modern syntax, Python 3.10+) |
| `x: Optional[str]` | equivalent to `str \| None` |
| `x: list[int]` | a list whose elements are `int` |
| `x: dict[str, Any]` | a dict with `str` keys, values unchecked |
| `x: Sequence[float]` | any readable sequence of floats |
| `x: Callable[[int, str], bool]` | a callable taking `(int, str)`, returning `bool` |
| `x: TypeVar("T")` | a placeholder for a concrete type, resolved at call site |

Union types resolve a classic problem: Python functions often return a value *or* `None` to signal absence. Annotating the return as `str | None` forces every caller to handle the `None` case. mypy will refuse to call `.split()` on such a value without a prior `is not None` check, which is exactly the bug it is trying to prevent.

### TypeVar and generics

A `TypeVar` is a named placeholder. When you write:

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]
```

You are saying: "Whatever type goes into the list, the same type comes out of the function." If you call `first([1, 2, 3])`, mypy infers the return type as `int`. If you call `first(["a", "b"])`, it infers `str`. The TypeVar acts as a shared variable across the signature that gets solved at each call site.

You can constrain a TypeVar: `T = TypeVar("T", int, float)` means T can only be `int` or `float`. Or you can use a bound: `T = TypeVar("T", bound=Comparable)` means T must be a subtype of `Comparable`.

`Generic[T]` lets you build generic classes:

```python
from typing import Generic, TypeVar

T = TypeVar("T")

class Stack(Generic[T]):
    def __init__(self) -> None:
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()
```

A `Stack[int]` and a `Stack[str]` are distinct types that the checker treats separately.

### Protocol: structural typing without inheritance

`Protocol` (from `typing`, since Python 3.8) lets you define a structural interface — what methods and attributes an object must have — without requiring that object to inherit anything. It is Python's answer to Go interfaces.

```python
from typing import Protocol

class Closeable(Protocol):
    def close(self) -> None: ...
```

Any class that has a `close(self) -> None` method satisfies `Closeable`, even if it has never heard of `Closeable`. You can pass file handles, database connections, network sockets — any duck that quacks like a `Closeable` — and mypy will accept it without a class hierarchy.

This matters enormously in real codebases. You may have a function that only needs its argument to support `.read()` and `.seek()`. Rather than writing `def process(f: io.RawIOBase)` (which excludes many valid file-like objects), you write a Protocol capturing exactly the methods you use, and suddenly your function works with in-memory buffers, test fakes, network streams — anything structurally compatible.

### `@overload`

Sometimes a function has genuinely different return types depending on argument types. `@overload` lets you declare multiple signatures:

```python
from typing import overload

@overload
def parse(value: str) -> int: ...
@overload
def parse(value: bytes) -> str: ...
def parse(value: str | bytes) -> int | str:
    if isinstance(value, bytes):
        return value.decode()
    return int(value)
```

The checker picks the right overload at each call site. The actual implementation signature is the fallback seen only internally.

### `Literal` and `TypedDict`

`Literal` pins a variable to specific values: `direction: Literal["left", "right"]`. The checker will reject `direction = "up"`.

`TypedDict` gives a dict a named schema:

```python
from typing import TypedDict

class UserRecord(TypedDict):
    id: int
    name: str
    email: str
```

You can now annotate `user: UserRecord` and the checker enforces key names and value types when you access them.

### mypy in strict mode

Running `mypy --strict yourmodule.py` enables a cluster of flags that together mean "no escape hatches":

- `--disallow-untyped-defs`: every function must be fully annotated
- `--disallow-any-generics`: `list` alone is not enough; you must say `list[str]`
- `--warn-return-any`: returning `Any` from a typed function is flagged
- `--no-implicit-optional`: `x: str = None` is not allowed; you must say `x: str | None = None`
- Several others covering imports, redefinitions, and unused ignores

Getting to zero errors under `--strict` is a meaningful milestone. It means every path through your module has been given a type-level specification that the checker accepts as consistent.

---

## The Workflow (copy this)

**Goal:** Take an untyped utility module, annotate it completely, define a `Protocol` for a duck-typed dependency, reach `mypy --strict` zero-error state, then demonstrate a caught type error.

**Prerequisites:** `pip install mypy` (or use a virtualenv). No third-party stubs needed for the exercises here.

**Steps:**

1. **Audit the untyped module.** Read through every function signature. For each parameter and return value, ask: what types are actually valid here? Note any places that accept "duck-typed" objects (things you only interact with through a subset of their methods).

2. **Add `from __future__ import annotations` at the top.** This ensures forward references work cleanly and you are not fighting evaluation order.

3. **Annotate simple functions first** — those that take and return plain scalars or standard containers. Confirm mypy reports no errors on each as you go. Run mypy after each batch of changes rather than all at once.

4. **Identify duck-typed dependencies.** Any parameter where you only call a few specific methods is a Protocol candidate. Write out which methods you actually call (not which methods the real object has — only the ones your function uses).

5. **Define a Protocol** in a `protocols.py` (or at the top of the module). Use `runtime_checkable` only if you need `isinstance` checks at runtime — otherwise leave it off.

6. **Annotate the functions using Protocol types** for their duck-typed parameters.

7. **Handle `Optional` / `None` return paths explicitly.** Search for any function that can return `None`. Annotate the return as `T | None`, then find every call site and add a guard: `if result is not None:`.

8. **Add TypeVar for any generic utilities** — functions that work uniformly over a type parameter rather than a specific type.

9. **Run `mypy --strict module.py`**. Address errors one at a time. Common first-pass errors: missing return type, `Any` from an untyped import, bare `list` or `dict` without a type parameter.

10. **Confirm zero errors.** The output should be `Success: no issues found in 1 source file`.

11. **Introduce a deliberate type mismatch** in a scratch file (do not commit it). Pass a wrong type to one of your annotated functions. Run mypy. Observe the error. Restore.

---

## Produce the Artifact

Below is a complete worked example. The scenario: a small report-generation utility that reads records from a "data source" (duck-typed), formats them, and writes output. Start from the untyped version, then study the fully annotated version.

### Step 0 — Untyped original (`report_untyped.py`)

```python
# report_untyped.py  (before)

def clamp(value, lo, hi):
    """Return value clamped between lo and hi."""
    if value < lo:
        return lo
    if value > hi:
        return hi
    return value


def format_row(record):
    """Format a single record dict as a CSV row string."""
    name = record["name"]
    score = clamp(record["score"], 0, 100)
    return f"{name},{score}"


def write_report(source, dest):
    """Read records from source and write formatted rows to dest."""
    for record in source.read_records():
        line = format_row(record)
        dest.write(line + "\n")
    dest.flush()
```

Notice:
- `clamp` works on any ordered type (int, float, even str), but the caller might accidentally pass mixed types.
- `source` is used only for `.read_records()` — a Protocol opportunity.
- `dest` is used only for `.write(str)` and `.flush()` — another Protocol.
- `record` is a `dict` but its shape is undocumented.

### Step 1 — Define Protocols and TypedDict

```python
# protocols.py
from __future__ import annotations

from typing import Iterator, Protocol, runtime_checkable


class RecordSource(Protocol):
    """Anything that can yield record dicts."""
    def read_records(self) -> Iterator[dict[str, object]]: ...


class TextSink(Protocol):
    """Anything that can accept string writes and be flushed."""
    def write(self, s: str) -> int: ...
    def flush(self) -> None: ...
```

And a TypedDict for the record shape:

```python
# records.py
from __future__ import annotations
from typing import TypedDict


class ScoreRecord(TypedDict):
    name: str
    score: float
```

### Step 2 — Fully annotated module (`report.py`)

```python
# report.py  (after — mypy --strict clean)
from __future__ import annotations

from typing import Iterator, Protocol, TypeVar


# ── Protocols ──────────────────────────────────────────────────────────────

class RecordSource(Protocol):
    def read_records(self) -> Iterator[dict[str, object]]: ...


class TextSink(Protocol):
    def write(self, s: str) -> int: ...
    def flush(self) -> None: ...


# ── TypedDict ──────────────────────────────────────────────────────────────

from typing import TypedDict

class ScoreRecord(TypedDict):
    name: str
    score: float


# ── Generic utility ────────────────────────────────────────────────────────

from typing import SupportsLessThanT  # not real — see note below
```

> **Note:** Python's standard library does not ship a `SupportsLessThan` protocol out of the box (though some type stubs include one). For the `clamp` function, the idiomatic approach is to use a bound TypeVar against a locally defined `Comparable` Protocol, or simply constrain to `int | float` if that is the realistic call surface. Here is the clean pattern:

```python
# report.py  (complete, correct version)
from __future__ import annotations

from typing import Iterator, Protocol, TypedDict, TypeVar


# ── Protocols ──────────────────────────────────────────────────────────────

class RecordSource(Protocol):
    """Structural type: any object with read_records()."""
    def read_records(self) -> Iterator[dict[str, object]]: ...


class TextSink(Protocol):
    """Structural type: any writable, flushable text stream."""
    def write(self, s: str) -> int: ...
    def flush(self) -> None: ...


class Comparable(Protocol):
    """Structural type: supports < comparison."""
    def __lt__(self, other: object) -> bool: ...
    def __gt__(self, other: object) -> bool: ...


# ── Generic TypeVar ────────────────────────────────────────────────────────

C = TypeVar("C", bound=Comparable)


# ── TypedDict ──────────────────────────────────────────────────────────────

class ScoreRecord(TypedDict):
    name: str
    score: float


# ── Functions ──────────────────────────────────────────────────────────────

def clamp(value: C, lo: C, hi: C) -> C:
    """Return value clamped to [lo, hi]. Works for any Comparable type."""
    if value < lo:
        return lo
    if value > hi:
        return hi
    return value


def format_row(record: ScoreRecord) -> str:
    """Format a ScoreRecord as a CSV row."""
    name: str = record["name"]
    score: float = clamp(record["score"], 0.0, 100.0)
    return f"{name},{score:.2f}"


def write_report(source: RecordSource, dest: TextSink) -> None:
    """Read records from source, write formatted CSV rows to dest."""
    for raw in source.read_records():
        # Narrow the raw dict to a ScoreRecord.
        # In production you would validate with a library like pydantic;
        # here we assert the shape for the purposes of this lesson.
        record: ScoreRecord = {
            "name": str(raw["name"]),
            "score": float(raw["score"]),  # type: ignore[arg-type]
        }
        line = format_row(record)
        dest.write(line + "\n")
    dest.flush()
```

### Step 3 — Verify with mypy

Create a `mypy.ini` (or add a `[mypy]` section to `pyproject.toml`):

```ini
[mypy]
strict = true
python_version = 3.11
```

Then run:

```
mypy report.py
```

Expected output:

```
Success: no issues found in 1 source file
```

### Step 4 — Write a test double that satisfies the Protocols

This demonstrates structural typing in action. Neither class inherits anything:

```python
# test_report.py
from __future__ import annotations

import io
from typing import Iterator
from report import ScoreRecord, write_report


class FakeSource:
    """In-memory RecordSource. No inheritance required."""

    def __init__(self, records: list[dict[str, object]]) -> None:
        self._records = records

    def read_records(self) -> Iterator[dict[str, object]]:
        yield from self._records


def test_write_report() -> None:
    records: list[dict[str, object]] = [
        {"name": "Alice", "score": 95.5},
        {"name": "Bob", "score": 42.0},
        {"name": "Carol", "score": 110.0},  # will be clamped to 100.0
    ]
    source = FakeSource(records)
    dest = io.StringIO()

    write_report(source, dest)

    output = dest.getvalue()
    lines = output.strip().split("\n")
    assert lines[0] == "Alice,95.50"
    assert lines[1] == "Bob,42.00"
    assert lines[2] == "Carol,100.00"  # clamped
    print("All assertions passed.")


if __name__ == "__main__":
    test_write_report()
```

`io.StringIO` has `.write()` and `.flush()` — it satisfies `TextSink` structurally. `FakeSource` has `.read_records()` — it satisfies `RecordSource`. Neither needs to import those Protocols. mypy verifies this at the call site (`write_report(source, dest)`).

### Step 5 — Demonstrate a caught type error

Create `type_error_demo.py`:

```python
# type_error_demo.py  — do NOT keep this; it is the deliberate-bug file
from __future__ import annotations

from report import format_row, ScoreRecord

# WRONG: passing a plain dict, not a ScoreRecord
bad_record = {"name": "Dave", "score": "not-a-number"}  # score is str, not float
result = format_row(bad_record)  # mypy will flag this
```

Run mypy:

```
mypy type_error_demo.py
```

mypy output (paraphrased):

```
type_error_demo.py:7: error: Argument 1 to "format_row" has incompatible type
  "dict[str, str]"; expected "ScoreRecord"  [arg-type]
Found 1 error in 1 file (checked 1 source file)
```

The runtime would not crash until `clamp(record["score"], 0.0, 100.0)` — where `"not-a-number" < 0.0` would raise `TypeError`. mypy caught it before you ran a single line.

---

## Pitfalls

### 1. Using bare `list`, `dict`, `tuple` without type parameters

**Mistake:**
```python
def names(records: list) -> dict:  # mypy --strict will reject this
    ...
```

**Fix:**
```python
def names(records: list[ScoreRecord]) -> dict[str, float]:
    ...
```

mypy's `--disallow-any-generics` flag (part of `--strict`) catches bare generics. Always parameterize them.

---

### 2. Conflating `Optional[X]` with "nullable by default"

**Mistake:**
```python
def find(name: str) -> str:
    ...
    return None  # whoops
```

**Fix:**
```python
def find(name: str) -> str | None:
    ...
    return None
```

And every call site must guard:
```python
result = find("Alice")
if result is not None:
    print(result.upper())  # now mypy knows result is str here
```

Without `--no-implicit-optional` (included in `--strict`), older mypy versions silently allowed `Optional` coercion. Strict mode closes this.

---

### 3. Annotating the Protocol with methods you do not actually use

**Mistake:** Copying the entire interface of a concrete class into your Protocol.

**Fix:** Include *only* the methods your function calls. If `write_report` uses `.write()` and `.flush()`, your `TextSink` Protocol has exactly those two methods. This is the "interface segregation" idea: smaller Protocols are more reusable and easier to satisfy with fakes.

---

### 4. Reaching for `cast()` or `# type: ignore` too quickly

**Mistake:**
```python
value: str = cast(str, some_function())  # suppresses the error
```

`cast` is a lie to the type checker — it does nothing at runtime and suppresses legitimate warnings. `# type: ignore` is similar.

**Fix:** Before ignoring, ask why mypy is unhappy. Usually there is a real type annotation missing somewhere upstream (an untyped third-party library, a function returning `Any`). Install the library's stubs (`pip install types-requests`, for example) or write a stub file. Reserve `# type: ignore[specific-code]` for cases you have genuinely investigated and accepted.

---

### 5. Forgetting that type narrowing requires explicit guards

**Mistake:**
```python
def process(val: str | None) -> str:
    # mypy error: returning str | None, not str
    return val.upper()
```

**Fix:**
```python
def process(val: str | None) -> str:
    if val is None:
        return ""
    return val.upper()  # mypy narrows val to str here
```

After `if val is None: return`, mypy knows the remaining code sees only `str`. This narrowing also works with `isinstance`, `assert`, and assignment-based narrowing.

---

### 6. TypeVar used inconsistently across a signature

**Mistake:**
```python
T = TypeVar("T")

def bad(x: T, y: T) -> T:
    return x + y  # T has no guarantee of supporting +
```

**Fix:** Bound the TypeVar to a Protocol that defines `__add__`, or use `int | float` directly if generality is not needed. Do not use TypeVar just to avoid being concrete — use it only when the relationship between input and output types matters.

---

### 7. Assuming `@runtime_checkable` means the Protocol checks method signatures

`@runtime_checkable` lets `isinstance(obj, MyProtocol)` work at runtime — but it only checks for the *existence* of methods, not their signatures or return types. It is structural only at the surface level. Do not rely on runtime checks for type safety; that is what the static checker is for.

---

### 8. Forgetting `from __future__ import annotations` with forward references

If class `A` references class `B` defined later in the same file, you will get a `NameError` at import time without this import. Add it at the top of every typed module as a habit.

---

## Terms Used

**Gradual typing** — A type system where some parts of a codebase are annotated and checked, while others are left unannotated and treated as `Any`. Python's type system is gradual by design.

**Type annotation** — The `: Type` syntax after a variable or parameter name, and the `-> Type` syntax after a function's closing parenthesis. Stored in `__annotations__`; not enforced at runtime.

**mypy** — The reference static type checker for Python. Reads annotated source files and reports type inconsistencies without executing code.

**strict mode** — A cluster of mypy flags (`--strict`) that disallow escape hatches: unannotated functions, bare generics, implicit `Any` from untyped imports, and others.

**`Any`** — A special type that is simultaneously a subtype and a supertype of every other type. Code annotated as `Any` bypasses type checking. Gradual typing's escape hatch.

**`Optional[X]`** — Shorthand for `X | None`. A value that might be absent. Callers must guard before using it.

**Union type** — A type that is one of several alternatives: `int | str` means the value is either `int` or `str`. Written as `Union[int, str]` in older code or `int | str` from Python 3.10+.

**`TypeVar`** — A named placeholder type variable. When used in a function signature, it represents a consistent type that the checker resolves at each call site.

**`Generic[T]`** — A base class mixin that makes a class generic over one or more TypeVars. A `Stack[int]` and `Stack[str]` are separate parameterizations of the same generic class.

**`Protocol`** — A class that defines a structural interface through method and attribute declarations. Any object that has the declared methods satisfies the Protocol, without needing to inherit it. Python's form of structural typing (duck typing made checkable).

**`runtime_checkable`** — A decorator on a Protocol that enables `isinstance` checks at runtime. Only checks for attribute existence, not signatures.

**`TypedDict`** — A way to give a plain `dict` a named schema with specific key names and value types. Checked statically; at runtime it is still just a `dict`.

**`Literal`** — A type that pins a value to specific constants: `Literal["left", "right"]`. The checker rejects any value not in the literal set.

**`@overload`** — A decorator that lets you declare multiple distinct signatures for a function. The checker picks the matching overload at each call site; the actual implementation body is not checked by overload consumers.

**type narrowing** — When the checker infers a more specific type inside a branch based on a guard (`if x is None`, `isinstance(x, str)`, etc.). After the guard, the variable's type is narrowed to what passed the check.

**structural typing** — Typing based on an object's shape (what methods and attributes it has) rather than its class lineage. Contrast with nominal typing, where type identity is determined by the class name and inheritance chain.

**stub file (`.pyi`)** — A file containing only type annotations for a module, with no implementation. Used to type-annotate third-party libraries that ship without annotations.

---

## Going Deeper

**Practice extensions from this lesson:**

1. Add `@overload` to `clamp` so it returns `int` when given `int` arguments and `float` when given `float` arguments — without using a generic.
2. Add a `Literal`-annotated `mode` parameter to `write_report` that accepts only `"csv"` or `"tsv"`.
3. Annotate a version of `format_row` that handles two different record shapes (`ScoreRecord` and a new `RankRecord`) using `@overload`.
4. Explore `pyright` (the checker Microsoft ships with VS Code's Pylance) — it is stricter than mypy in some areas and is worth comparing outputs.

**What to study after this lesson:**

- **mypy's `--strict` flag reference** — read the mypy documentation on each individual flag it enables so you understand what is being enforced and why.
- **`typing_extensions`** — backports newer typing features (like `TypeAlias`, `Self`, `TypeGuard`, `ParamSpec`) to older Python versions.
- **`ParamSpec`** — an advanced TypeVar sibling for annotating decorators that forward arbitrary arguments, covered in L04's decorator territory but now checkable.
- **Third-party stubs** — the `typeshed` project (maintained by the mypy team) and packages like `types-requests` annotate the standard library and popular libraries. Know how to install and use them.

**Bridge to Rung 8 (Concurrency):** Having a fully type-annotated module is especially valuable before introducing concurrency. When you split work across threads or processes in L08, the type checker can catch races where a mutable shared object is passed somewhere it should not be — before you discover the bug in a multithreaded timing window. Treat your type annotations as the specification that survives the refactor.
