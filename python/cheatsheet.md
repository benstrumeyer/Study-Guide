# Python Cheatsheet

## The one screen

```python
# ---- truthiness & data model ----
# Falsy: False None 0 0.0 0j "" () [] {} set() range(0)  — everything else truthy
bool(obj)          # calls __bool__, else __len__ != 0, else True
obj == other        # calls __eq__          obj is other   # identity, not equality

# ---- collections & comprehensions ----
[x*x for x in range(5) if x % 2 == 0]        # list comp
{x: x*x for x in range(5)}                    # dict comp
{x for x in range(5)}                         # set comp
(x for x in range(5))                         # generator — lazy, one pass
xs[1:3]  xs[::-1]  xs[::2]  xs[-1]            # slicing: start:stop:step

# ---- functions ----
def f(a, b=1, *args, c, d=2, **kwargs): ...   # c,d are keyword-only (after *args)
def f(a, /, b, *, c): ...                     # a positional-only, c keyword-only
def f(items=None):                            # NEVER default to a mutable
    items = items if items is not None else []

# ---- classes ----
class Point:
    __slots__ = ("x", "y")           # no __dict__, less memory, no dynamic attrs
    def __init__(self, x, y): self.x, self.y = x, y
    def __repr__(self): return f"Point({self.x!r}, {self.y!r})"
    def __eq__(self, other): return (self.x, self.y) == (other.x, other.y)
    def __add__(self, o): return Point(self.x + o.x, self.y + o.y)

# ---- context managers & generators ----
with open("f.txt") as fh: data = fh.read()    # calls __enter__/__exit__
def gen():
    yield 1
    x = yield 2          # generators are the basis of coroutines/async
def gen2():
    yield from range(3)  # delegate to a sub-iterable

# ---- exceptions ----
try:
    risky()
except (ValueError, KeyError) as e:
    raise RuntimeError("wrapped") from e   # preserves __cause__
finally:
    cleanup()

# ---- typing ----
def f(x: int | None = None) -> str: ...        # PEP 604 union, py3.10+
class Repo(Protocol):
    def save(self, x: int) -> None: ...        # structural typing, no inheritance needed

# ---- asyncio ----
async def main():
    async with lock:
        await asyncio.gather(task1(), task2())
```

**Three answers that separate senior from junior:** a mutable default argument (`def f(x=[])`) is evaluated **once** at function-definition time and shared across every call — the classic bug; closures in loops bind late, capturing the *variable*, not its value at iteration time, so a list of lambdas built in a loop all see the loop's final value; and the GIL means threads don't give you CPU parallelism in pure Python (use them for I/O-bound work only) — for CPU-bound work you need `multiprocessing` or a C-extension that releases the GIL.

---

*Full reference below.*

## Data model & truthiness

```python
bool(x)          # __bool__ → else __len__ != 0 → else True
len(x)            # __len__
str(x) / repr(x)  # __str__ / __repr__ (repr should be unambiguous, eval-able if possible)
x == y            # __eq__ (value equality)
x is y            # identity — same object in memory
hash(x)           # __hash__ — required if object used as dict key / in a set
```

Falsy values: `False None 0 0.0 0j "" () [] {} set() range(0)`.

## `is` vs `==`

```python
a = [1, 2]; b = [1, 2]
a == b   # True  — same value
a is b   # False — different objects
a is None    # correct — None is a singleton, use `is`/`is not`
x is 1000    # NEVER rely on this — small-int caching is an implementation detail
```

## Sequences, dicts, sets

```python
xs = [1, 2, 3]                    # list — mutable
t = (1, 2, 3)                     # tuple — immutable, hashable if elements are
d = {"a": 1, "b": 2}               # dict — insertion-ordered since 3.7
s = {1, 2, 3}                      # set — unordered, unique
fs = frozenset({1, 2})             # immutable set, hashable

d.get("a", default)   d.setdefault("k", [])   d.pop("a", None)
d | other             # dict merge (3.9+)     d |= other  # in-place merge
xs.append(x)  xs.extend(ys)  xs.insert(0, x)  xs.pop()  xs.sort(key=..., reverse=True)
```

## Comprehensions

```python
[x for x in xs if cond(x)]                    # list
{k: v for k, v in pairs}                       # dict
{x for x in xs}                                # set
(x for x in xs)                                # generator expression — lazy
[x for row in matrix for x in row]             # nested/flatten, left-to-right order
```

## Slicing

```python
xs[start:stop:step]     # stop is exclusive; any part can be omitted
xs[::-1]                # reversed copy
xs[:3]  xs[3:]  xs[::2] # first 3 / from index 3 / every other
xs[1:1] = [x]            # insert without removing
```

## Functions

```python
def f(a, b=1, *args, c, d=2, **kwargs): ...
# a, b: positional-or-keyword | *args: extra positionals | c, d: keyword-only | **kwargs: extra keywords

def f(a, /, b, *, c): ...     # / marks end of positional-only, * marks start of keyword-only

f(*[1, 2], **{"c": 3})        # unpack into a call
def f(x=None):
    x = [] if x is None else x   # avoid mutable default arguments
```

## Late-binding closures

```python
fns = [lambda: i for i in range(3)]
[f() for f in fns]              # [2, 2, 2] — all share the same `i`

fns = [lambda i=i: i for i in range(3)]
[f() for f in fns]              # [0, 1, 2] — default arg captures the value now
```

## Decorators

```python
def timer(func):
    @functools.wraps(func)              # preserves __name__, __doc__
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(time.perf_counter() - start)
        return result
    return wrapper

@timer
def slow(): ...

def repeat(n):                          # decorator factory (takes args)
    def deco(func):
        def wrapper(*a, **kw): return [func(*a, **kw) for _ in range(n)]
        return wrapper
    return deco

class C:
    @staticmethod
    def helper(): ...
    @classmethod
    def create(cls): return cls()
    @property
    def value(self): return self._value
    @value.setter
    def value(self, v): self._value = v
```

## Classes & dunder methods

```python
class Vector:
    def __init__(self, x, y): self.x, self.y = x, y
    def __repr__(self): return f"Vector({self.x}, {self.y})"
    def __eq__(self, other): return (self.x, self.y) == (other.x, other.y)
    def __hash__(self): return hash((self.x, self.y))
    def __add__(self, o): return Vector(self.x + o.x, self.y + o.y)
    def __len__(self): return 2
    def __getitem__(self, i): return (self.x, self.y)[i]
    def __iter__(self): yield self.x; yield self.y
    def __enter__(self): return self
    def __exit__(self, exc_type, exc, tb): return False   # False re-raises

class Base:
    def run(self): raise NotImplementedError

class Impl(Base):
    def run(self): return super().run() if False else "done"   # super() for MRO-aware calls
```

| Dunder | Triggered by |
|---|---|
| `__init__` / `__new__` | instantiation (`__new__` creates, `__init__` initializes) |
| `__repr__` / `__str__` | `repr(x)` / `str(x)`, `print(x)` |
| `__eq__` / `__hash__` | `==`, use as dict key / set member |
| `__len__` / `__getitem__` / `__iter__` | `len()`, `x[i]`, `for` loop |
| `__enter__` / `__exit__` | `with` statement |
| `__call__` | `x()` — makes an instance callable |

## Dataclasses

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, slots=True, order=True)
class Point:
    x: int
    y: int = 0
    tags: list = field(default_factory=list)   # safe way to default a mutable
    _cache: dict = field(default_factory=dict, repr=False, compare=False)

p = Point(1, 2)   # __init__, __repr__, __eq__ generated for you
```

`frozen=True` → immutable + hashable. `order=True` → generates `<`, `<=`, etc. from field order.

## Context managers

```python
with open("f.txt") as fh: ...            # closes even on exception

from contextlib import contextmanager
@contextmanager
def managed():
    resource = acquire()
    try:
        yield resource
    finally:
        resource.release()

with open("a") as a, open("b") as b: ...  # multiple in one statement
```

## Iterators & generators

```python
def counter(n):
    i = 0
    while i < n:
        yield i
        i += 1

it = iter([1, 2, 3])
next(it)             # StopIteration when exhausted

def gen():
    x = yield 1       # pauses here; caller's .send(v) becomes the value of the yield
    yield x + 1

def relay():
    yield from range(3)   # delegates iteration + exception/return passthrough
```

A generator is an iterator built with `yield`; it computes lazily and can be consumed once.

## Exceptions

```python
try:
    risky()
except ValueError as e:
    handle(e)
except (TypeError, KeyError):
    handle_multiple()
else:
    only_if_no_exception()
finally:
    always_runs()

raise RuntimeError("msg") from original_exc   # chains via __cause__
raise                                          # re-raise current exception

class AppError(Exception):
    def __init__(self, msg, *, code=None):
        super().__init__(msg)
        self.code = code
```

## Typing

```python
from typing import Optional, Union, Protocol, TypedDict, Generic, TypeVar

def f(x: Optional[int]) -> str: ...      # same as int | None
def f(x: Union[int, str]) -> None: ...   # same as int | str (py3.10+ prefer |)

class Movable(Protocol):                 # structural typing — no inheritance required
    def move(self, dx: int, dy: int) -> None: ...

class Movie(TypedDict):
    title: str
    year: int
    rating: float | None                 # NotRequired[float] for optional keys (3.11+)

T = TypeVar("T")
class Box(Generic[T]):
    def __init__(self, item: T) -> None: self.item = item
    def get(self) -> T: return self.item

class Box2[T]:                            # PEP 695 generic syntax, py3.12+
    def __init__(self, item: T) -> None: self.item = item
```

## asyncio basics

```python
import asyncio

async def fetch(url):
    await asyncio.sleep(1)
    return url

async def main():
    results = await asyncio.gather(fetch("a"), fetch("b"))   # run concurrently
    async with asyncio.Lock():
        ...
    async with asyncio.TaskGroup() as tg:                     # py3.11+, structured concurrency
        tg.create_task(fetch("c"))
        tg.create_task(fetch("d"))

asyncio.run(main())        # entrypoint — creates and closes the event loop
```

`async def` defines a coroutine; calling it returns a coroutine object that does nothing until `await`ed or scheduled. `await` only works inside `async def`. One thread, one event loop — concurrency comes from cooperative yielding at `await` points, not parallelism.

## pathlib

```python
from pathlib import Path

p = Path("data") / "file.txt"      # / composes paths
p.exists()  p.is_file()  p.is_dir()
p.read_text()  p.write_text("x")
p.parent  p.name  p.stem  p.suffix
p.mkdir(parents=True, exist_ok=True)
for f in Path(".").glob("**/*.py"): ...
p.resolve()                         # absolute path
```

## Copying

```python
import copy
b = a               # same object — mutating b mutates a
b = a[:]             # shallow copy — new outer container, same inner refs
b = copy.copy(a)      # shallow, works on any type
b = copy.deepcopy(a)  # recursively copies everything
```

## Gotchas

- **Mutable default arguments**: `def f(x=[])` — the list is created once at def-time and shared across every call that doesn't pass `x`. Use `x=None` and default inside the body.
- **Late-binding closures in loops**: `[lambda: i for i in range(3)]` all return the loop's final `i`. Fix with a default arg: `lambda i=i: i`.
- **`is` vs `==`**: `is` checks identity, `==` checks value equality (via `__eq__`). Always use `is`/`is not` for `None`.
- **Shallow copy surprises**: `list(a)` / `a[:]` / `dict(d)` copy one level deep — nested lists/dicts are still shared references.
- **The GIL**: only one thread executes Python bytecode at a time. `threading` helps for I/O-bound work (it releases the GIL during I/O); CPU-bound work needs `multiprocessing` or a GIL-releasing extension (numpy, etc.). Python 3.13+ has an experimental free-threaded build that removes this constraint.
- **Class-level mutable attributes**: `class C: items = []` — `items` is shared by every instance unless reassigned in `__init__`.
- **`except Exception:` swallowing `KeyboardInterrupt`/`SystemExit`**: those inherit from `BaseException`, not `Exception` — usually what you want, but be aware bare `except:` catches everything.
- **Integer/string interning**: small ints (-5 to 256) and some string literals are cached and `is`-identical; never rely on this for other values.
