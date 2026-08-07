# Python — Language and Ecosystem: The Complete Ladder

Python looks simple on day one and hides real depth underneath. This is a ten-level mini-course covering the whole language and its ecosystem, from your first script to shipping a packaged, tested, profiled system. Each level builds on the last. By the end you will be able to: write idiomatic Python fluently; build lazy, memory-safe pipelines; wield closures and decorators; make your own types feel native to the language; guarantee resource cleanup under failure; add a verifiable type layer; choose correctly among threads, processes, and async; and ship a package with tests, CI, and profiling discipline behind it.

**How to use this lesson:** Read it top to bottom once for the map, then treat each level as a reference to return to. Ask questions out loud as you go — that's what this format is for. Where the source material hedges on version-specific behavior, this lesson keeps that hedge; verify exact numbers/behaviors against current docs.python.org before relying on them in production.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Write and run a Python file: types, loops, functions, tracebacks, REPL vs script |
| 2 | Novice | Reach for idioms and stdlib reflexively instead of hand-rolling loops |
| 3 | Novice | Write lazy pipelines with comprehensions, generators, and `itertools` |
| 4 | Intermediate | Treat functions as objects; write closures and decorators correctly |
| 5 | Intermediate | Control your objects' behavior via dunder methods; understand the data model |
| 6 | Advanced | Guarantee resource cleanup and disciplined error handling with `with` |
| 7 | Advanced | Layer gradual, checkable types onto code with mypy and Protocol |
| 8 | Expert | Choose correctly among threads, processes, and async using the GIL as the axis |
| 9 | Expert | Write structured, non-blocking concurrent I/O with asyncio |
| 10 | Master | Package, test, profile, and optimize Python as an engineered system |

---

## Level 1 — Fluent Syntax and the Built-in Types

**Capability:** Write and run a Python file from scratch — variables, `if`/`elif`/`else`, loops, functions with positional args and returns. Know the core containers and which are mutable. Use truthiness idiomatically. Read a traceback and find the failing line. Know REPL vs script.

**Cluster:** Core syntax — `list`/`tuple`/`dict`/`set`/`str`, mutability vs immutability, truthiness, `for`/`while`, tracebacks, REPL vs file.

### Teaching

Python is executed by CPython top to bottom: your source is compiled to bytecode in memory and run statement by statement, so an error on line 40 doesn't surface until execution reaches line 40. A crucial mental shift for anyone from another language: **a variable is a name tag, not a box**. `words = ["a","b"]` creates a list object and attaches the name `words` to it; `copy = words` attaches a second name to the *same* object — no data is duplicated. This is why mutating a list through one name is visible through the other, and it matters the moment you pass mutable containers into functions.

The four workhorse containers each have a job:

| Type | Mutable? | Ordered? | Duplicates? | Job |
|---|---|---|---|---|
| `list` | yes | yes | yes | sequences you'll grow, shrink, or sort |
| `tuple` | no | yes | yes | immutable fixed-shape records |
| `dict` | yes | yes (insertion order) | keys no, values yes | key → value lookup, hash table, ~constant-time |
| `set` | yes | no | no | membership tests, deduplication |

`str` is its own type but behaves like a sequence — iterable, sliceable, supports `in`. Because it's immutable, every "modifying" method (`.upper()`, `.replace()`) returns a *new* string; the original is untouched.

`for` loops don't require an index — they ask an object "give me your next item" until it says it's done. Anything supporting this — lists, strings, dicts (yielding keys), open files (yielding lines) — is an *iterable*. This is why `for i in range(len(items))` is a code smell in Python: just write `for item in items`.

**Truthiness** is pervasive: `0`, `0.0`, `""`, `[]`, `{}`, `()`, `set()`, `None`, and `False` are all falsy; everything else is truthy. `if items:` is idiomatic; `if len(items) > 0:` is not.

**Exceptions are the normal error path**, not a failure mode to hide. When something goes wrong, Python raises an exception object; unhandled, it prints a *traceback* and exits. Read a traceback **bottom-up**: the last line names the exception type and message; the lines above trace the call path that got there. Catch the *specific* exception you expect (`except FileNotFoundError:`) — never a bare `except:`, which also swallows `KeyboardInterrupt` and `SystemExit` and hides real bugs.

The classic beginner counting pattern uses `dict.get(key, default)` to avoid `KeyError` on first occurrence: `counts[word] = counts.get(word, 0) + 1`. You'll replace this with `collections.Counter` in Level 2, but understanding *why* `.get()` is needed here is foundational.

Two durable pitfalls: **mutating a list while iterating it** silently skips elements (iterate a copy or build a new list via comprehension instead), and **mutable default arguments** (`def f(x=[])`) are evaluated once at definition time and shared across all calls — use `None` as a sentinel and create the mutable inside the function body.

`if __name__ == "__main__":` guards code that should run only when a file is executed directly, not when imported — every module has a `__name__` that equals `"__main__"` only in the former case.

**Prove it:** Write a single-file script that reads a text file, tallies word frequencies into a `dict`, and prints the top N words — using a `for`-loop, `str` methods, and `dict` access — with no crash on a missing file.

---

## Level 2 — Pythonic Idioms and the Standard-Library Toolbelt

**Capability:** Reach for idiomatic Python naturally — unpacking, `enumerate`, `zip`, f-strings, ternaries, chained comparisons, EAFP over LBYL. Know your stdlib reflexes: `Counter`, `defaultdict`, `namedtuple`, `itertools`, `pathlib`, `datetime`, `json`, `argparse`.

**Cluster:** Idioms over loops.

### Teaching

Python's "magic" idioms are really just the data model working uniformly: `for item in collection` and `if value` work on *any* object implementing the right dunders, not just built-ins — so the idioms are safe to reach for everywhere. **Unpacking** destructures the right-hand side against a left-hand pattern: `a, b = (1, 2)`, or with a star to collect a remainder, `first, *rest = [1,2,3,4]`. No index arithmetic, no off-by-one bugs.

**EAFP vs LBYL** is Python's central style choice: "Easier to Ask Forgiveness than Permission" (try the operation, catch the exception) beats "Look Before You Leap" (check first, then act) because LBYL duplicates logic the operation itself performs and introduces race conditions (a file can vanish between your `exists()` check and your `open()` call). Idiomatic Python defaults to EAFP.

**Reflexes to build**, each replacing a manual pattern:
- `range(len(x))` index loops → `for item in x`, or `for i, item in enumerate(x)` if you need both, or `zip(a, b)` for parallel sequences (stops at the shorter — use `itertools.zip_longest` if you need padding).
- Manual `if key not in d: d[key] = 0` accumulation → `collections.Counter` (auto-zero default, `.most_common(n)` for free) or `collections.defaultdict(factory)` for grouped accumulation.
- `os.path.join`/`os.path.basename`/string-concatenation path work → `pathlib.Path`, which supports `/` for joining and `.name`/`.stem`/`.suffix`/`.parent` as attributes, plus `.glob()`/`.rglob()` for directory walks (remember: `glob` is top-level only, `rglob` recurses).
- Raw `open()`/`close()` → `with path.open() as f:` — guarantees the file closes even on exception, and iterating `for line in f` streams rather than loading everything via `.readlines()`.
- String concatenation → f-strings: `f"{name}: {count}"`, which support format specs (`{val:.2f}`, `{n:,}`, `{name!r}`) and are faster than `%` or `.format()`.
- Three-line `if/else` assigning one variable → a ternary: `label = "times" if count > 1 else "time"` — but don't chain these across multiple lines, that hurts readability.
- `if x >= 0 and x <= 100` → chained comparison `if 0 <= x <= 100`, which Python evaluates correctly as math notation (and only evaluates the middle term once).
- `collections.namedtuple("Point", ["x","y"])` gives you a zero-overhead tuple subclass with named fields — more readable than `entry[0]`.
- `itertools` is the place to look before writing any loop combining/transforming iterables: `chain` (concatenate without materializing), `groupby` (group consecutive equal keys — requires sorted input), `pairwise` (sliding window), `islice`, `product`.
- `json.dumps`/`json.loads` for serialization; `argparse` for any script taking more than one CLI argument (free `--help`, type validation, clear errors on missing args); `datetime.now(tz=timezone.utc)` — always attach a timezone, naive datetimes are a durable source of bugs.

**Pitfalls:** using `or` for defaults breaks when `0` or `""` is a legitimate value (`count = user_count or 10` clobbers an intentional `0` — use `if user_count is not None else 10`); `Counter.update()` is additive, not a replacement — repeated `.update({"a":1})` accumulates; `defaultdict` silently creates missing keys, which can mask bugs where a `KeyError` should have surfaced — use it only when "create on first access" is genuinely intended; forgetting that `Path.glob()` returns a lazy iterator you may need to wrap in `list()`/`sorted()` if you'll traverse it more than once.

**Prove it:** Refactor a verbose, C-style loop-heavy script into idiomatic Python — replacing manual index loops with `enumerate`/`zip`, hand-rolled counting with `Counter`, and `os.path` juggling with `pathlib` — and show the result is shorter and clearer (a real refactor of this kind typically removes 30–50% of lines with no loss of information).

---

## Level 3 — Comprehensions, Generators, and Lazy Iteration

**Capability:** Write comprehensions fluently and know when a plain loop is clearer. Write generator expressions and `yield`-based generators. Understand the iterator protocol well enough to reason about what `for` actually does. Grasp lazy vs. eager materialization.

**Cluster:** Lazy pipelines.

### Teaching

The `for` loop doesn't know about lists specifically — it knows about **iterators**. `iter(obj)` returns an object with `__next__()`; each call produces the next value until `StopIteration` is raised, which `for` catches silently. Any object implementing `__iter__`/`__next__` is an iterator; iterables (lists, dicts, files, strings) have `__iter__` but are not themselves iterators until you call `iter()` on them — a generator is both at once, it *is* its own iterator.

**Comprehensions are eager syntactic sugar.** `[expr for x in it if cond]` builds the entire list immediately — memory proportional to output size — before your code can act on any of it. Swap `[]` for `()` and you get a **generator expression**: `(x**2 for x in range(10))` sits idle until asked for a value, computing one item per `next()` call and then suspending. For anything requiring multi-step logic or local state, write a **generator function** using `yield`: the moment Python sees `yield` inside a `def`, the whole function becomes a generator factory — calling it runs no code, only returns a generator object; execution proceeds only as you iterate, pausing at each `yield` and resuming exactly where it left off (locals and position preserved). `yield from sub_iterable` delegates to a sub-generator, forwarding values (and `send()`/`throw()` if you go there) — prefer it over a manual `for x in sub: yield x`.

The **memory model** difference is the entire point: an eager pipeline holds a full intermediate list in RAM at every stage (`disk → [full list A] → [full list B] → [full list C] → result`); a lazy pipeline holds one item at a time regardless of dataset size. For a multi-gigabyte file, this is the difference between working and crashing.

`itertools` is the standard-library toolkit of lazy building blocks — everything returns an iterator (with the notable exception of `tee`, discussed below): `islice` (lazy head), `chain` (concatenate without materializing), `filterfalse`, `takewhile`/`dropwhile`, `accumulate` (lazy running aggregate — the lazy sibling of `functools.reduce`), `groupby` (needs sorted input), `starmap`. Built-in `map`, `filter`, `zip` are also lazy in Python 3, returning iterator objects.

**Workflow for building a lazy pipeline:** sketch stages in plain English (read → skip blanks → parse → filter → transform → aggregate), write each stage as its own generator function accepting an iterable and yielding values (independently testable), wire the stages together (nothing runs yet — composition is lazy), then drive it with exactly one eager terminal operation (`sum()`, `Counter()`, a `for` loop), and measure with `tracemalloc` to confirm constant memory.

**Pitfalls:** generators are **single-use** — iterate one twice and the second pass yields nothing; forgetting the terminal consumption step means a generator expression just sits there doing nothing; using a comprehension purely for side effects (`[print(x) for x in data]`) wastes memory on a throwaway list — use a plain loop; nesting comprehensions past two levels hurts readability — extract a named generator function instead; `itertools.tee(it, n)` looks like a free lazy copy but actually buffers everything produced until *all* n copies have consumed it — if you only advance one copy, memory grows unboundedly, worse than just materializing a list; in Python 3.7+ (PEP 479) a `StopIteration` that escapes a generator function (e.g. from calling `next()` on an exhausted sub-iterator) is converted to `RuntimeError` — use `for` or `yield from` instead of manual `next()` calls; generator expressions over mutable items (dicts, lists) yield references, so downstream mutation affects the source — yield copies if that's a concern.

**Prove it:** Process a file too large to fit in RAM with a lazy generator pipeline (read lines → filter → transform → aggregate) that holds constant memory, then prove with a `tracemalloc` measurement that an equivalent eager comprehension-based version would have blown up.

---

## Level 4 — Functions as First-Class Objects: Closures and Decorators

**Capability:** Pass, return, and store functions without hesitation. Explain the late-binding closure gotcha. Use `*args`/`**kwargs` for forwarding. Write decorators with and without arguments, always preserving metadata, and predict stacking order. Know `lru_cache` and `partial`. Know when a decorator is the wrong abstraction.

**Cluster:** Higher-order functions.

### Teaching

Every `def` creates a function object and binds it to a name — that name is just a variable like any other, so functions can be assigned, stored in lists, passed as arguments, and returned from other functions. This is what makes decorators feel obvious once internalized: **a decorator is a function that takes a function, wraps it in another function, and returns the wrapper.**

**Closures**: when a function is defined inside another function, it can reference the enclosing scope's variables even after that outer function has returned — it *closes over* them. `make_multiplier(factor)` returning an inner `multiply(x): return x*factor` produces independent closures for each call, each carrying its own captured `factor`.

**The late-binding gotcha** is the single most common closure bug: closures capture *variables*, not *values* — the variable is looked up at call time, not definition time. `funcs = [lambda: i for i in range(3)]` — all three lambdas share the same `i`; by the time you call any of them the loop has finished and `i` is `2`, so all three return `2`. Fix: freeze the value with a default argument evaluated at definition time — `[lambda i=i: i for i in range(3)]`.

`*args`/`**kwargs` let a wrapper accept whatever the wrapped function accepts without knowing its shape in advance — `*args` collects extra positionals into a tuple, `**kwargs` collects extra keywords into a dict, and the same syntax unpacks them again when forwarding: `fn(*args, **kwargs)`.

The `@decorator` syntax is pure sugar: `@my_decorator \n def f(): ...` is exactly `f = my_decorator(f)`, applied immediately after `def` and rebinding the name.

**`functools.wraps` is mandatory in every decorator you write.** Without it, `wrapper` replaces `fn`'s `__name__`, `__doc__`, and other metadata with its own generic values, breaking introspection, `help()`, and some test frameworks. `@functools.wraps(fn)` on the line before `def wrapper(...)` copies that metadata across — it also sets `__wrapped__`, which `inspect.unwrap()` uses to peel back layers.

**Parameterized decorators** need three levels of nesting because `@retry(attempts=3, backoff=2.0)` first calls `retry(...)`, which must itself return a decorator (a callable taking a function): `retry(config) → decorator(fn) → wrapper(*a,**kw)`. Forgetting the outer call (`@retry` instead of `@retry()`) silently passes the function itself as the first config argument — a common and confusing mistake.

**Stacking**: `@a \n @b \n def f(): ...` equals `f = a(b(f))`. The decorator closest to the `def` (bottom) is applied first (innermost wrapper); the topmost decorator is outermost and its code runs first on every call. If you want a timer to measure *all* retry attempts together, `@timeit` must be above `@retry(...)` — reversed, it would only time a single attempt inside the retry loop.

`functools.lru_cache(maxsize=...)` memoizes return values keyed by arguments (which must be hashable) — `@cache` (3.9+) is the unbounded shorthand. `functools.partial(fn, **fixed)` pre-fills some arguments and returns a new callable — not a decorator, but the same first-class-function family.

**When not to use a decorator**: when the wrapping behavior is unique to one function, needs to inspect/modify arguments in non-generic ways, or should be visible at the call site rather than hidden in a layer above. Decorators shine for genuinely cross-cutting concerns (timing, retry, auth, caching); applying them "just in case" is an anti-pattern.

**Pitfalls:** forgetting `functools.wraps`; returning `wrapper()` (calling it) instead of `wrapper` (the object) from inside the decorator — causes the decorator to fire at decoration time instead of call time; swallowing the return value inside the wrapper by not returning `fn(*args, **kwargs)`; wrong stacking order; not re-raising the last exception after exhausting retries (silently returns `None` instead); creating mutable state (like a call-history list) at the `decorator` level instead of the `wrapper` level, which shares that state across *all* calls when you probably wanted per-call freshness.

**Prove it:** Write a parameterized retry decorator (configurable attempts and backoff) that preserves the wrapped function's name and docstring via `functools.wraps`, plus a separate timing decorator, and stack them on a flaky function to demonstrate correct ordering and preserved metadata.

---

## Level 5 — The Object Model and Dunder Methods

**Capability:** Know everything is an object and why that matters. Implement `__repr__`/`__str__`, `__eq__`/`__hash__` together, `__len__`/`__getitem__`, arithmetic dunders purposefully. Use `@property`, `__slots__`, `@dataclass`. Prefer duck typing; navigate MRO/`super()`.

**Cluster:** The data model.

### Teaching

When you write `2 + 3`, Python doesn't have a special built-in instruction — it looks up `int.__add__` and calls it. Operators are a dispatch mechanism: they ask the left operand "do you know how to do this?" **Dunder methods** (double-underscore, also "special" or "magic" methods) are the outlets Python defines; your class supplies the plug. No registration, no base class needed — implement the method and every operator or built-in function that wants "something with a length" (or addition, or hashing) accepts your object.

The dunders that matter most day to day:

- **Identity/representation**: `__repr__` — unambiguous, ideally reconstructable representation, used by the REPL and `repr()`; `__str__` — human-facing, used by `print()`/`str()`, falls back to `__repr__` if absent (not the reverse — define `__repr__` always).
- **Equality/hashing**: `__eq__` (called by `==`) and `__hash__` (must return an int; equal objects **must** have equal hashes — the golden rule `a == b ⟹ hash(a) == hash(b)`). Defining `__eq__` without `__hash__` makes Python auto-set `__hash__ = None`, silently making the class unhashable — you must define both together for anything you want as a dict key or set member.
- **Container protocol**: `__len__` (called by `len()`), `__getitem__` (called by `obj[key]`, key may be int or `slice`), `__contains__` (called by `in`, falls back to iteration if absent), `__iter__`.
- **Arithmetic**: `__add__`/`__sub__`/`__mul__`/etc. for left-hand operators; `__radd__`/`__rmul__`/etc. (reflected) called on the right operand when the left's method returns `NotImplemented` — this is how `3 * vector` works alongside `vector * 3`; `__neg__`/`__pos__`/`__abs__` for unary.
- **Type conversion**: `__bool__` (falls back to `__len__` — zero-length is falsy — if absent).

Python enforces almost none of these contracts beyond nullifying `__hash__` on bare `__eq__`. "Equal objects hash equally," "comparisons are mutually consistent" — these are your responsibility, and violating them corrupts dicts/sets *silently*, which is exactly why they're dangerous.

**`__slots__`** replaces the default per-instance `__dict__` (roughly 200–400 bytes of overhead even before storing anything) with a compact fixed-size array — faster attribute access, dramatically lower memory, but you lose the ability to set attributes not declared in `__slots__`. Use it for value types you'll instantiate in bulk. Inheritance caveat: if a parent lacks `__slots__` its instances get a `__dict__` regardless, and if a subclass omits `__slots__` while the parent has it, the subclass gets a `__dict__` back — either the whole hierarchy declares slots or none do.

**`@dataclass`** auto-generates `__init__`, `__repr__`, `__eq__` from field annotations; `frozen=True` adds `__hash__` too. It doesn't replace dunders you need custom logic for — it just removes the boilerplate ones.

**Duck typing** is Python's structural type system: you don't need to inherit from `Sequence` to *be* a sequence, you just need `__len__` and `__getitem__`. A function calling `len(x)` and `x[0]` works on lists, strings, your custom `Vector` — because they share the outlet shapes. `typing.Protocol` (Level 7) formalizes this for static analysis.

**MRO (Method Resolution Order)** is the linearized search order Python uses across an inheritance chain, computed by the C3 algorithm and accessible via `ClassName.__mro__`. `super()` returns a proxy that starts the search *after* the current class — calling `super().__init__()` in cooperative multiple inheritance ensures every class in the chain initializes properly; skipping it produces mysterious "not initialized" bugs.

**Pitfalls:** defining `__eq__` without `__hash__` (unhashable — `TypeError` in a set); a `__hash__` that doesn't derive from the same fields as `__eq__` (e.g. using `id(self)`) breaks dict lookups even when the object was inserted correctly; returning `None` instead of `NotImplemented` from a binary dunder silently produces `None` as the operation's result instead of letting Python try the reflected method; mutating `self` inside an arithmetic dunder when the type is supposed to be immutable — always return a new instance; combining `__slots__` with a custom `__setattr__` that blocks all writes causes infinite recursion in `__init__` unless you bypass it via `object.__setattr__(self, name, value)`; defining only `__str__` leaves the REPL showing the ugly default `<...object at 0x...>` because the REPL calls `repr()`, which doesn't fall back to `__str__` (only the reverse is true); an `__eq__` that crashes with `AttributeError` on an unexpected type instead of guarding with `isinstance` and returning `NotImplemented`.

**Prove it:** Implement a custom immutable `Vector` (or `Money`) type with correct `__repr__`, value equality with a consistent `__hash__`, indexing/`len`, and arithmetic operators — then verify it works correctly as a `dict` key and inside a `set`.

---

## Level 6 — Context Managers, Resource Safety, and Error Discipline

**Capability:** Write and use context managers via `__enter__`/`__exit__` and `@contextmanager`. Use `ExitStack`, `suppress`, `closing`. Structure `try/except/else/finally` precisely. Chain exceptions with `raise ... from`. Define custom exception hierarchies. Have a principled catch-vs-propagate rule.

**Cluster:** Resource safety.

### Teaching

The `with` statement is Python's mechanism for *guaranteed* cleanup, not merely conventional cleanup. `with mgr as value: do_work(value)` desugars to: call `mgr.__enter__()`, bind its return to `value`, run the body in a `try`, and call `mgr.__exit__(exc_type, exc_val, exc_tb)` on the way out — with real exception info if the body raised, or `(None, None, None)` on success. That's the entire protocol: two method calls.

**`__exit__`'s return value controls suppression.** Return truthy and Python treats the exception as handled, swallowing it; return `None`/falsy (the default for any well-written manager) and the exception propagates normally. Suppressing accidentally is a serious, quiet bug — only return truthy when you deliberately intend to swallow specific errors.

Python's exception hierarchy matters for disciplined `except` clauses: `BaseException` sits above `SystemExit`, `KeyboardInterrupt`, `GeneratorExit`, and `Exception` (the branch you actually want — `RuntimeError`, `ValueError`, `TypeError`, `OSError` and its `FileNotFoundError`/`PermissionError` children, `LookupError` and its `KeyError`/`IndexError` children, and hundreds more). Catching `Exception` is reasonably wide; catching `BaseException` (or bare `except:`, which is equivalent) also catches Ctrl-C and `SystemExit` and is almost always wrong.

All four `try` clauses have distinct roles: `except` handles a specific failure; **`else`** runs *only* if the `try` body raised nothing — putting success-path code here (rather than inside `try`) keeps the `except` guard narrow, so you don't accidentally attribute an error from the success-path code to the risky operation you meant to guard; **`finally`** runs unconditionally — even through a `return`, an unmatched exception, or a `break`/`continue` — making it the correct place for unconditional cleanup.

**Exception chaining**: `raise NewError(...) from original_exc` sets `__cause__` explicitly and prints both exceptions with "the above exception was the direct cause of." An implicit chain (raising inside an `except` without `from`) sets `__context__` automatically — less deliberate but still informative. `raise NewError() from None` explicitly discards the chain when the original is genuinely an implementation detail.

`contextlib` gives you four everyday tools: `@contextmanager` turns a generator into a context manager — everything before `yield` is `__enter__`, everything after is `__exit__`, and the `yield` **must** be wrapped in `try/finally` or cleanup silently skips on exception; `ExitStack` composes a dynamic, unknown-at-write-time number of managers, exiting them in LIFO order even under exception (`stack.enter_context(...)` inside a comprehension is the idiom for "open N files, close all N safely even if the Mth fails"); `suppress(*exceptions)` is the deliberate, explicit way to ignore specific errors; `closing(thing)` wraps any object with a bare `.close()` method as a context manager.

**Workflow:** name the resource's acquire step, release step, and what release must do *differently* on failure (rollback vs commit, delete-temp vs keep-for-inspection) before writing any code. Write the class form first — it forces you to think through the three-arg `__exit__` signature explicitly — then optionally rewrite as a `@contextmanager` generator once the semantics are proven, testing both the success path and the exception path explicitly.

**Pitfalls:** forgetting `try/finally` inside a `@contextmanager` generator means the code after `yield` never runs if the body raises; returning `True` from `__exit__` accidentally, silently swallowing every exception; catching `Exception` too broadly *inside* `__exit__` itself (e.g. around a rollback call) hides rollback failures you need to know about; blanket `except Exception: result = default` everywhere instead of asking "what can actually go wrong here, and can I actually recover" — if you don't know, let it propagate rather than swallow it; conflating `from e` (explicit `__cause__`) with no-`from` (implicit `__context__`) — subtle but changes traceback clarity; assuming a context manager is safe to nest inside itself (`threading.Lock` deadlocks on re-entry; `threading.RLock` does not — know which you have); putting too much inside `try` so an `except` clause accidentally catches errors from code that ran *after* the risky operation succeeded — move that code into `else`.

**Prove it:** Build a context manager in both forms (class and `@contextmanager`) that acquires and guarantees release of a resource — for example a temp directory or a DB-style transaction that commits on success and rolls back on exception — and prove the cleanup fires even when the body raises.

---

## Level 7 — Type Hints, Generics, and Static Checking

**Capability:** Annotate all new code and run mypy (or equivalent) in strict mode. Use `Optional`/`Union`/`X | Y`. Write generics with `TypeVar`/`Generic`. Use `Protocol` for structural typing. Know `Callable`, `overload`, `Literal`, `TypedDict`. Treat hints as a refactoring safety net, understanding they're not runtime-enforced.

**Cluster:** Gradual typing.

### Teaching

Python annotations (`: int`, `-> str`) are syntactically part of the language but **semantically inert at runtime by default** — stored in `__annotations__`, never checked by the interpreter itself. A static checker (mypy, pyright) is a separate program that reads your source and reports inconsistencies without executing a line. This is **gradual typing**: annotate as little or as much as you like; unannotated code is treated as `Any`, compatible with everything — a deliberate escape hatch that `--strict` mode narrows considerably by flagging unannotated functions as errors.

`from __future__ import annotations` makes all annotations lazily-evaluated strings, sidestepping forward-reference `NameError`s and circular-import issues — put it at the top of every typed module as a habit, especially on Python ≤3.10.

**The type algebra**: `x: int` (exact type); `x: float | int` (union, 3.10+ syntax, equivalent to `Union[float, int]`); `x: Optional[str]` (shorthand for `str | None`) — annotating a possibly-`None` return forces every caller to guard before use, which is exactly the class of bug this catches; `x: list[int]` (parameterized container — bare `list` fails `--strict`'s `--disallow-any-generics`); `x: Sequence[float]` (structural, read-only); `x: Callable[[int, str], bool]` (a callable's shape).

**`TypeVar`** is a named placeholder resolved per call site: `def first(items: list[T]) -> T: return items[0]` — the checker infers `int` for a `list[int]` argument and `str` for a `list[str]` argument, without you writing two functions. You can constrain it (`TypeVar("T", int, float)`) or bound it (`TypeVar("T", bound=Comparable)`). **`Generic[T]`** lets a whole class be parameterized this way — `Stack[int]` and `Stack[str]` become distinct types the checker tracks separately.

**`Protocol`** (3.8+, PEP 544) is Python's structural typing formalized: declare the method shape you need (`class Closeable(Protocol): def close(self) -> None: ...`) and *any* object implementing that shape satisfies it — no inheritance, no registration. This matters enormously in real code: rather than typing a parameter as a specific concrete class (excluding valid duck-typed alternatives), you declare a Protocol with *only the methods you actually call* — smaller Protocols are more reusable and easier to satisfy with test fakes (this is "interface segregation" applied to typing).

**`@overload`** declares multiple signatures for a function whose return type genuinely depends on the input type — the checker picks the right overload per call site; the actual implementation is the fallback, checked only internally. **`Literal["left","right"]`** pins a value to specific constants, rejecting anything else. **`TypedDict`** gives a plain dict a named schema (specific keys, specific value types), checked statically while remaining a plain `dict` at runtime.

**mypy `--strict`** bundles a cluster of flags meaning "no escape hatches": every function must be fully annotated (`--disallow-untyped-defs`), bare generics are rejected (`--disallow-any-generics`), returning `Any` from a typed function is flagged (`--warn-return-any`), and implicit `Optional` via `x: str = None` is disallowed (`--no-implicit-optional`). Reaching zero errors under `--strict` means every path through the module has an internally consistent type-level specification.

**Type narrowing**: after a guard like `if val is None: return ""`, mypy knows the remaining code only sees the non-`None` branch — this also works with `isinstance` checks and assignment-based narrowing. Structural typing (Protocol) contrasts with nominal typing (class-name/inheritance-based identity).

**Pitfalls:** bare `list`/`dict` without a type parameter fails strict mode — always parameterize (`list[ScoreRecord]`); returning `None` from a function annotated to return `str` instead of `str | None` — and forgetting that every call site of an `Optional` return needs an explicit `is not None` guard before use; copying an entire concrete class's interface into a Protocol instead of only the methods your function actually calls; reaching for `cast()` or `# type: ignore` reflexively rather than investigating why the checker is unhappy (usually an untyped upstream dependency missing stubs — install `types-*` packages first); forgetting that narrowing requires an explicit guard — `val.upper()` on a `str | None` parameter fails until you've written the `if val is None:` check; using a `TypeVar` inconsistently, e.g. `def bad(x: T, y: T) -> T: return x + y` with no guarantee `T` supports `+` — bound it to a Protocol defining `__add__`, or drop to concrete types if generality isn't needed; assuming `@runtime_checkable` makes `isinstance(obj, MyProtocol)` check method *signatures* — it only checks for attribute *existence*, never rely on it for real type safety.

**Prove it:** Add type hints to an untyped module, define a `Protocol` to type a duck-typed dependency, and get mypy in strict mode to pass with zero errors — then deliberately introduce a type mismatch and show the checker catches it before runtime.

---

## Level 8 — Concurrency: the GIL and Choosing Among Threads, Processes, and Async

**Capability:** Explain the GIL — what it prevents and doesn't. Use CPU-bound vs I/O-bound as the primary axis for choosing threading, multiprocessing, or asyncio. Use `concurrent.futures` as the unified executor API. Reason about pickling and shared-state hazards. Know free-threaded builds are an active, still-experimental area.

**Cluster:** Concurrency models.

### Teaching

The **Global Interpreter Lock** is a mutex in CPython ensuring only one thread executes Python bytecode at a time within a process. It exists because CPython's reference-counting memory management isn't thread-safe at the object level — incrementing/decrementing a refcount isn't atomic on most hardware, so without the GIL two threads could race a refcount to zero and double-free memory. The GIL is a blunt but effective fix: serialize bytecode execution and refcounting becomes automatically safe. Key facts: it's **released** during I/O, `time.sleep()`, and C extensions that explicitly drop it (NumPy's compute routines do); it's **not** released during pure-Python computation (loops, arithmetic, string work); it operates at the bytecode-interpreter level, switching threads periodically or when one voluntarily yields; and it's a property of CPython specifically, not the language (PyPy, Jython have different models).

Picture a kitchen with one master key (the GIL): CPU-bound work (butchering a steak) keeps whoever holds the key constantly busy — other cooks (threads) get nothing done, so you want a second kitchen (a process) with its own key. I/O-bound work (waiting for a delivery) means the cook sets the key down while waiting, letting another cook grab it — multiple threads stay productive because their *waiting* overlaps.

**Threading** (`threading`, `ThreadPoolExecutor`): all threads share memory and one GIL. Cheap to create, no serialization needed for shared state. Excellent for I/O-bound work; for CPU-bound work offers almost no parallelism and can even be *slower* than single-threaded due to GIL contention and scheduling overhead.

**Multiprocessing** (`multiprocessing`, `ProcessPoolExecutor`): each process gets its own interpreter, own GIL, own memory — true parallelism across cores. Cost: fork/spawn overhead at startup, and all inter-process data must be **pickled**. Excellent for CPU-bound, embarrassingly-parallel work; poor when workers need to share a large, frequently-mutated structure (the serialization round-trip dominates).

**Async I/O** (Level 9): one thread, one process, one GIL, but a cooperative event loop switching between coroutines at `await` points. Zero parallelism but excellent I/O concurrency — thousands of connections in-flight on one thread. Trade-off: everything must be explicitly written as a coroutine; you can't call an opaque blocking function without freezing the whole loop (threads tolerate opaque blocking calls; async does not).

Decision table:

| Workload | Threads | Processes | Async |
|---|---|---|---|
| CPU-bound (pure Python) | bad (GIL) | good | bad |
| CPU-bound (GIL-releasing C ext) | good | good | bad |
| I/O-bound, many tasks | good | wasteful | best |
| I/O-bound, few tasks, blocking libs | good | wasteful | n/a |

The GIL protects CPython's *internals*, not your application data — two threads can still interleave badly on a shared list/dict at the operation level even though individual bytecodes are atomic (`counter += 1` compiles to multiple bytecodes: a data race across threads without a `Lock`). Cross-process sharing options: `Queue`/`Pipe` (pickles automatically, safe but slow for large objects), `multiprocessing.shared_memory`/`Value`/`Array` (raw bytes, no pickling, requires manual synchronization), Manager objects (flexible proxies, slow). Not everything is picklable — lambdas, locally-defined functions, file handles, sockets can't cross a process boundary; define worker functions at module level instead, or rebuild un-picklable objects inside the worker.

**`concurrent.futures`** unifies both models behind one API: `ThreadPoolExecutor`/`ProcessPoolExecutor`, both with `.map()` (blocks until all results ready) and `.submit()` (returns a `Future` immediately, `.result()` blocks later) plus `as_completed()` for completion-order iteration. Swapping thread↔process is a one-word change, which is exactly why benchmarking both is cheap.

**Free-threaded ("no-GIL") CPython**, available experimentally from 3.13 (`--disable-gil`, PEP 703), removes the GIL in favor of per-object fine-grained locking, enabling true thread parallelism for CPU-bound Python. As of this writing it is *not* the default build, some C extensions assume the GIL and break without it, and the ecosystem is still adapting — check current docs for status rather than treating any fixed characterization as durable.

**Pitfalls:** using threads for CPU-bound work and being surprised it's not faster (profile first, confirm CPU-bound, switch to processes); forgetting `if __name__ == "__main__":` guarding `ProcessPoolExecutor` startup on Windows/macOS (which use `spawn`, re-importing the module in each child) — without the guard you get a fork bomb; passing lambdas or locally-defined functions to a process pool (`PicklingError`) — define workers at module level, use `functools.partial` for bound context; assuming the GIL makes shared mutable state automatically safe — it doesn't, `counter += 1` is a multi-bytecode race, use `threading.Lock`; using process pools for workloads needing heavy shared mutable state — rethink the data flow toward stateless workers instead; ignoring process-startup overhead when benchmarking short-lived tasks — batch small tasks (use `chunksize`) before concluding multiprocessing is slower; reaching for threads at very high I/O concurrency (thousands of simultaneous connections) instead of async — OS thread limits and memory pressure bite first.

**Prove it:** Take one CPU-bound workload and one I/O-bound workload, run each under threads and processes, benchmark all four combinations, and write up which model wins for which workload and why — explicitly attributing the threaded CPU result to the GIL.

---

## Level 9 — asyncio and Structured Concurrency

**Capability:** Understand the event loop, coroutines, `async`/`await` mechanically. Schedule with `gather`/`TaskGroup`. Handle cancellation and timeouts correctly. Write async context managers/iterators. Never block the loop — offload via executor. Implement backpressure. Explain the colored-function problem and when async genuinely pays off.

**Cluster:** Event-loop concurrency.

### Teaching

Picture one very attentive waiter serving fifty tables: rather than one waiter per table (threads) or standing frozen at one table until food arrives (blocking sync I/O), the good waiter submits an order, moves to the next table while the kitchen works, checks back later, and delivers when ready — never idle, never running two things at literally the same instant. `asyncio` is that waiter: one thread, one **event loop** continuously servicing a queue of ready work. There's no parallelism here — the win is **latency hiding**: when work is bottlenecked on round-trip time rather than CPU, hundreds of requests pipeline over one thread as efficiently as many threads would, without thread stack memory or synchronization hazards. The one non-negotiable discipline: **never block the event loop** — a synchronous blocking call inside a coroutine (`time.sleep()`, sync file I/O, heavy computation) freezes the *entire process*, starving every other coroutine.

`asyncio.run(main())` creates a fresh loop, runs `main` to completion, closes the loop. Internally the loop registers file descriptors with the OS (`epoll`/`kqueue`/IOCP depending on platform) and wakes when they're ready — which is why network sockets fit naturally.

An `async def` function, called, returns a **coroutine object** that hasn't run yet — you drive it by `await`-ing it (suspends the caller until done) or wrapping it in a **Task** via `asyncio.create_task()` (schedules it to run *concurrently* with whatever's already running). `await fetch(url)` sequentially awaits one thing; `t1 = create_task(fetch(url1)); t2 = create_task(fetch(url2)); await gather(t1, t2)` runs both concurrently. An **awaitable** is anything you can `await`: coroutines, Tasks, or **Futures** (low-level placeholders resolved by library machinery — you rarely create them yourself).

**`asyncio.gather`** schedules all awaitables concurrently, returning ordered results; by default, if one raises, the others keep running as orphans (`return_exceptions=True` changes this, but then you must inspect each result manually). **`asyncio.TaskGroup`** (3.11+) is the **structured concurrency** primitive: an async context manager where, on exit — normal or exceptional — the group waits for all child tasks, and if any raises, cancels the rest and re-raises as an `ExceptionGroup` (handled with `except*`). This guarantees no task ever silently outlives its lexical scope.

**Cancellation**: `task.cancel()` injects `CancelledError` (a `BaseException` subclass — `except Exception` won't accidentally catch it) at the coroutine's next `await`. Correct handling: never swallow it silently; if you must catch it for cleanup, re-raise afterward. `asyncio.timeout(seconds)` (3.11+) or the older `asyncio.wait_for(coro, timeout=...)` deadline-bound an awaitable, cancelling it and raising `TimeoutError` on expiry.

**Bounded concurrency**: launching 10,000 coroutines at once is syntactically fine but may hammer a downstream server. `asyncio.Semaphore(n)` allows at most `n` concurrent acquirers; `async with sem:` suspends (non-blockingly) additional callers until a slot frees. This is asyncio's mechanism for **backpressure**.

**Async context managers/iterators** mirror sync ones: `async with` calls `__aenter__`/`__aexit__` (both coroutines), letting setup/teardown do async I/O; `async for` calls `__anext__` (a coroutine), letting you stream data that arrives asynchronously.

**Not blocking the loop** has three patterns: use async-native libraries (`aiohttp` not `requests`, `aiofiles` not `open()`); offload sync work to a thread pool via `await loop.run_in_executor(None, sync_fn, arg)`; offload CPU-heavy work to a process pool via `run_in_executor(ProcessPoolExecutor(), ...)`, bridging back to Level 8's model and bypassing the GIL entirely.

**The colored function problem**: any `await` must live inside an `async def`, so calling an async function forces its caller to be async too, propagating all the way to `asyncio.run()`. This "coloring" is the honest, unavoidable price of the model's guarantees — when retrofitting async into a sync codebase, you either restructure the call chain or call `asyncio.run()` at well-chosen boundaries.

**Pitfalls:** creating a new `ClientSession` per request instead of one shared session for the run's lifetime — destroys connection reuse and can exhaust file descriptors; swallowing `CancelledError` with an over-broad `except` and not re-raising, breaking the cancellation contract; calling blocking code directly inside a coroutine without an executor — freezes everyone; forgetting `gather`'s default doesn't cancel siblings on failure (use `TaskGroup` for automatic sibling cancellation, or `return_exceptions=True` and check manually); the late-binding closure bug recurring inside a loop of task creation — capture the loop variable as a default argument or via a properly parameterized function, not a bare closure; calling `asyncio.run()` from inside an already-running loop (`RuntimeError`) — just `await` directly instead; forgetting to also set a connector-level limit (e.g. `aiohttp.TCPConnector(limit=N)`) alongside an application-level semaphore, since pooled/reused connections can interact non-obviously with semaphore-only bounding; misreading a lack of speedup as "async is slow" when the real bottleneck is CPU-heavy post-response processing serializing on the single thread — profile before concluding.

**Prove it:** Build an async client that fetches many endpoints concurrently with a bounded concurrency limit (semaphore or task group), handles per-task timeouts and cancellation cleanly, and demonstrably outperforms the sequential version on I/O-bound work without ever blocking the event loop.

---

## Level 10 — Packaging, Performance, and Testing as a System

**Capability:** Manage venvs and author `pyproject.toml` correctly. Use lockfiles for reproducible installs. Profile before optimizing — always. Distinguish algorithmic improvements from micro-optimizations; know the caching/vectorization/C-extension ladder. Maintain a real pytest suite (fixtures, parametrize, mocking, coverage) wired into CI.

**Cluster:** Shippable projects.

### Teaching

A script solves a problem once; a project solves it reliably, repeatedly, verifiably, for people who are not you. Five practices compose into that reliability: packaging (installable in one command), dependency isolation/locking (same inputs → same build months later), testing (behavior specified in executable form), profiling (know *which* code is actually slow before touching anything), and optimization (change the identified hotspot, re-measure, ship only if the numbers confirm it). Skip profiling and you optimize blind; skip locking and CI is unreliable; skip tests and optimization is unsafe.

**Virtual environments** solve the collision problem: the system Python's `sys.path` includes shared site-packages across every project on the machine. `python -m venv .venv` creates an isolated directory with its own interpreter and private `site-packages`; activating it prepends the venv's `bin/` to `PATH`. The OS Python is never touched.

**`pyproject.toml`** (PEP 517/518) replaced the old executable `setup.py` with a declarative, static file naming the build backend (Hatchling, Flit, setuptools, PDM), project metadata, dependencies, console-script entry points, and tool configuration all in one place. `pip install -e .` (editable install) resolves imports directly from your source tree so edits are visible immediately without reinstalling.

**Lockfiles** express *facts* (`rich==13.7.1`, exact resolved hash) where `pyproject.toml` expresses *constraints* (`rich>=13`) — constraints are for humans, lockfiles are for machines and CI reproducibility. Without one, `pip install` can resolve to a different transitive version on Monday vs Friday, breaking CI for reasons unrelated to your code. `pip-tools` (`pip-compile` → `requirements.lock`) or `uv` (`uv lock`/`uv sync`) are the two common ecosystems; commit the lockfile, `.gitignore` the venv itself.

**pytest** discovers `test_*.py`/`*_test.py` files and `test_*` functions, using bare `assert` with rich failure introspection. **Fixtures** (`@pytest.fixture`) are dependency-injected setup/teardown, scoped `function`/`class`/`module`/`session`; a test declares a fixture by naming it as a parameter. **Parametrize** (`@pytest.mark.parametrize("x,expected", [...])`) runs one test body across many input/expected pairs, eliminating copy-paste duplication and making edge cases cheap to add. **Mocking** (`unittest.mock.patch`/`Mock`/`MagicMock`) swaps a real dependency for a controlled stand-in — reserve it for the boundary of your control (external HTTP, the clock, randomness), not internal logic you own; mocking everything tests only that you called your mocks correctly, not that the real code works. **Coverage** (`pytest --cov`) measures which lines executed — a floor, not a ceiling; below roughly 80% you're flying largely blind, but 100% says nothing about untested edge-case *values*.

**CI** (e.g. a GitHub Actions workflow) checks out the repo fresh, installs from `pyproject.toml`, and runs the suite on a machine that's never seen your code before — that's what makes "green" mean something beyond "works on my machine."

**Profiling: never optimize before it.** This is not stylistic advice — programmers reliably misidentify bottlenecks by intuition; profilers are almost always surprising. Three tools at three scopes: `cProfile` (function-level call counts and cumulative time, low overhead, always run first — `python -m cProfile -s cumulative script.py`, sorted by `cumtime` to surface real culprits including callees); `line_profiler`/`kernprof` (line-by-line time inside a function you've already identified as slow, higher overhead, narrows further); `memory_profiler` (line-by-line memory growth, highest overhead, for leaks/unnecessary allocation).

**The optimization ladder**, applied top-down, stopping as soon as measurements satisfy you: (1) algorithmic — O(n²)→O(n log n) beats any implementation trick; (2) data structure — `list` membership → `set`, repeated lookups → `dict`; (3) stdlib/builtins — `str.join` over concatenation, `Counter` over manual counting, `itertools` over hand-rolled loops; (4) caching — `functools.lru_cache`/`cache` for pure functions with repeated inputs; (5) vectorized libraries — NumPy/Pandas when data is numeric and regular; (6) C extensions — `re`/`json`/`hashlib` are already C, or reach for `ujson`/`orjson`-class libraries for hot-path serialization; (7) native code — Cython/cffi/hand-written C extension, only after all Python-level options are exhausted and the profiler *still* shows the hotspot. Recall from Level 8: the GIL means threading never helps a CPU-bound hotspot — multiprocessing or a GIL-releasing extension does.

**Benchmarking is a separate discipline from profiling** — a profiler tells you *where* time goes, a benchmark tells you *how much faster* you got. `pytest-benchmark` runs a function many times, computes statistics, and supports saving/comparing baselines (`--benchmark-save=before`, `--benchmark-compare=before`); a single timing run includes OS scheduling noise and isn't a benchmark, and a speedup within the measured std-dev is noise, not a real improvement — investigate before claiming victory, and always compare before/after on the *same* machine since absolute timing varies by hardware.

A concrete worked pattern from the lesson: profiling a naive word-counter reveals `str.lower()` on the whole document eating half the runtime because it allocates a full-size new string on every call; the fix — call `.lower()` per-match inside the regex loop instead of pre-lowercasing the whole text — avoids that allocation entirely. This is the shape of every real optimization: profile, find the specific line, apply the narrowest fix that addresses it, re-measure, and let the still-green test suite prove behavior didn't change.

**Pitfalls:** installing packages with the system Python active instead of an activated venv, silently polluting or conflicting with OS-level tooling; committing the `.venv/` directory (OS/version-specific binaries, often 100MB+, non-portable) instead of the lockfile; still using legacy `setup.py` for new projects instead of `pyproject.toml` with a modern backend; skipping the `src/` layout, which lets `import mypackage` succeed even without installation and masks import errors that will bite downstream users; writing tests after the fact purely to hit a coverage number — they test what the code currently does, not what it *should* do; optimizing before profiling — the single most expensive mistake in this whole lesson; trusting a single timing run as a benchmark; comparing benchmark numbers across different machines and treating a 2x local speedup as meaningful in a different CI environment; mocking so much that a test passes even when the real code is broken; treating CI as optional for "small" changes.

**Prove it:** Take a script and turn it into a properly packaged, pip-installable project (`pyproject.toml` + isolated venv + pinned deps) with a parametrized `pytest` suite running in CI, then profile it, identify the true hotspot, optimize it, and show a measured speedup with the test suite still green.

---

## Glossary

**ABC (Abstract Base Class)** — a class from the `abc` module declaring abstract methods that concrete subclasses must implement or Python raises `TypeError` at instantiation; `isinstance`/`issubclass` also work via registration. **Abstract Method** — a method marked `@abstractmethod` inside an ABC with no required body; forces subclasses to implement it. **`__all__`** — module-level list controlling what `from module import *` exports; a convention, not enforcement. **Annotation** — a `:`/`->` type label, stored in `__annotations__`, not evaluated/enforced at runtime by default. **`*args`** — variadic positional parameter collecting extras into a tuple. **`asyncio`** — stdlib framework for cooperative-multitasking concurrent I/O: event loop, coroutines, tasks, futures. **`async def`** — declares a coroutine function; calling it returns a coroutine object, not an executed result. **`async for`** / **`async with`** — async counterparts of `for`/`with`, using `__aiter__`/`__anext__` and `__aenter__`/`__aexit__` (all coroutines). **Attribute** — a dot-accessed name on an object, from the instance `__dict__`, class `__dict__`, or a descriptor.

**Backpressure** — mechanism by which a slow consumer signals a fast producer to slow down (e.g. `asyncio.Queue(maxsize=...)`). **`bytes`/`bytearray`** — immutable/mutable byte sequences for binary data. **Bound Method** — a function retrieved from an instance with `self` pre-bound. **`breakpoint()`** — built-in that drops into the debugger (default `pdb`) at the call site.

**Callable** — anything callable with `()`: functions, methods, lambdas, `__call__`-implementing objects. **Cancellation** — requesting a running asyncio Task stop via `.cancel()`, injecting `CancelledError` at the next `await`. **`cProfile`** — stdlib deterministic profiler reporting call counts and cumulative time. **Class Method (`@classmethod`)** — receives the class (`cls`) as first argument; used for alternative constructors. **Closure** — a function retaining references to enclosing-scope variables after that scope has returned. **`collections`** — stdlib module: `deque`, `Counter`, `defaultdict`, `OrderedDict`, `namedtuple`, `ChainMap`. **Comprehension** — concise eager syntax for building list/set/dict from an iterable, with its own scope. **`concurrent.futures`** — high-level unified API over `ThreadPoolExecutor`/`ProcessPoolExecutor`. **Context Manager** — object with `__enter__`/`__exit__` used via `with`. **`contextlib`** — stdlib helpers: `@contextmanager`, `suppress`, `ExitStack`, `asynccontextmanager`. **Coroutine** — object from calling `async def`; suspends at `await`, driven by an event loop. **CPU-bound** — bottlenecked on computation, not I/O; GIL prevents thread parallelism here.

**Data Class (`@dataclass`)** — auto-generates `__init__`/`__repr__`/`__eq__` (and `__hash__` with `frozen=True`) from field annotations. **Data Model** — Python's dunder-method system hooking user types into built-in operations. **Decorator** — a callable wrapping another callable/class, applied with `@`. **Default Argument** — evaluated once at definition time; mutable defaults are a classic gotcha. **Descriptor** — object customizing attribute access via `__get__`/`__set__`/`__delete__`; underlies `property`/`classmethod`/`staticmethod`. **Duck Typing** — suitability determined by supported operations, not type/inheritance. **Dunder Method** — double-underscore special method dispatched to implicitly by the interpreter.

**EAFP** — "Easier to Ask Forgiveness than Permission": try, catch on failure, over pre-checking. **Ellipsis (`...`)** — placeholder singleton, used in stubs and type hints. **`enumerate`** — wraps an iterable yielding `(index, value)`. **Event Loop** — asyncio's scheduler; resumes coroutines cooperatively at `await` points, one at a time. **Exception** — an error-condition object; **Exception Chaining** — `raise X from Y` linking causally via `__cause__`/`__context__`. **`ExitStack`** — dynamically composes N context managers, exiting LIFO.

**f-string** — `f"..."` literal evaluating embedded expressions at runtime. **Fixture (pytest)** — `@pytest.fixture`-decorated setup/teardown provider, injected by parameter name. **First-Class Function** — a function treated as an ordinary value. **`functools`** — `partial`, `reduce`, `lru_cache`, `wraps`, `total_ordering`, `cached_property`. **`functools.lru_cache`** — memoizes return values by argument, LRU-bounded. **`functools.wraps`** — copies wrapped function's metadata onto a decorator's wrapper. **Future** — low-level not-yet-available-result object.

**Generator** — a function with `yield`; calling it returns a lazy iterator without running the body. **Generator Expression** — `(expr for x in it)`, the lazy counterpart of a list comprehension. **GIL** — CPython mutex serializing bytecode execution across threads; released during I/O, not during pure-Python compute. **Gradual Typing** — optional, incrementally-adoptable static types; unannotated code is `Any`.

**`hashable`** — has a `__hash__` consistent with `__eq__`; required for dict keys/set members. **Higher-Order Function** — accepts and/or returns functions.

**`if __name__ == "__main__"`** — guards code to run only when the file executes directly. **Immutability** — value cannot change after creation (`int`, `str`, `tuple`, etc.). **Import System** — resolves/caches modules via `sys.path`/`sys.modules`. **I/O-bound** — bottlenecked on waiting (network/disk/DB), not CPU. **`isinstance`/`issubclass`** — type-membership checks respecting inheritance/ABCs. **Iterable** — implements `__iter__` (or legacy `__getitem__`). **Iterator** — implements `__iter__` + `__next__`, raising `StopIteration` when exhausted. **Iterator Protocol** — the `__iter__`/`__next__` contract underlying `for`.

**`__init__.py`** — marks a directory as a regular package (namespace packages since 3.3 don't require it).

**`**kwargs`** — variadic keyword parameter collecting extras into a dict.

**Late Binding** — closures/defaults look up free variables at call time, not definition time — the loop-variable capture gotcha. **Lazy Evaluation** — deferring computation until needed (generators, `map`/`filter`). **LBYL** — "Look Before You Leap": check-then-act; less idiomatic than EAFP, prone to TOCTOU races. **List Comprehension** — eager `[expr for x in it if cond]`. **Lockfile** — pins exact resolved dependency versions for reproducible installs.

**`map`** — lazily applies a function across an iterable. **Metaclass** — a class whose instances are classes; default is `type`. **MRO** — the C3-computed linear search order across an inheritance chain. **Mocking** — substituting controlled fakes for real dependencies in tests. **Module** — an importable `.py` file with its own namespace, executed once, cached. **`multiprocessing`** — spawns separate OS processes, each with its own interpreter/GIL, for true CPU parallelism. **Mutability** — value can change in place after creation. **mypy** — the reference Python static type checker.

**Namespace** — a name→object mapping; LEGB governs lookup order (Local, Enclosing, Global, Built-in). **`None`** — the null singleton; compare with `is`, not `==`. **`nonlocal`** — makes an enclosing (non-global) variable writable from an inner function.

**`object`** — the root base class of every Python class. **`Optional[T]`** — shorthand for `T | None`.

**Package** — a directory of related modules, importable and nestable. **Parametrization (pytest)** — one test run across many input/expected pairs via `@pytest.mark.parametrize`. **Pickling** — Python's object-serialization format (`pickle`); not safe on untrusted input. **`property`** — descriptor turning a method into a computed attribute. **Protocol (typing)** — declares a structural interface satisfiable without inheritance. **`pyproject.toml`** — PEP 517/518 standard project config, replacing `setup.py`. **pytest** — the dominant Python test framework.

**`raise`** — triggers an exception; bare `raise` inside `except` re-raises preserving traceback. **REPL** — interactive read-eval-print session. **`repr` vs `str`** — unambiguous/developer-facing vs readable/user-facing string representations.

**Semaphore** — concurrency-limiting counter (`asyncio.Semaphore`, `threading.Semaphore`). **Sentinel** — a unique marker object distinguishing "no value" from `None`. **`__slots__`** — replaces per-instance `__dict__` with a fixed compact layout. **Static Method (`@staticmethod`)** — takes neither instance nor class implicitly. **Structural Typing** — compatibility via shape (methods/attributes present), not inheritance. **`super()`** — proxy continuing MRO lookup past the current class.

**Task (asyncio)** — a coroutine scheduled to run concurrently, created via `create_task()`. **Task Group (`asyncio.TaskGroup`)** — structured-concurrency context manager; cancels siblings and raises `ExceptionGroup` on child failure. **Threading** — OS threads sharing memory within one GIL-bound process. **`threading.Lock`** — mutex for a critical section. **Traceback** — the printed call-stack snapshot of an unhandled exception, read bottom-up for cause. **Truthiness** — an object's implicit boolean value via `__bool__`/`__len__`. **Type Alias** — a name for a type expression, documentation-only for the checker. **Type Hint** — an annotation expressing an expected type, unenforced by the interpreter itself. **`TypedDict`** — a dict with a statically-checked fixed key/value schema. **`TypeVar`** — a placeholder type variable resolved per call site in generics.

**`Union[A, B]`** — "either type A or B" (`A | B` in 3.10+). **Unpacking** — `*`/`**` spreading an iterable/dict into arguments, or destructuring an assignment.

**Variable Annotation** — `name: Type` at any scope, stored in `__annotations__`. **Virtual Environment** — isolated interpreter + `site-packages` directory for dependency isolation.

**Walrus Operator (`:=`)** — assignment expression usable inline, e.g. inside a `while` condition or comprehension. **`with` Statement** — guarantees `__enter__`/`__exit__` around a block regardless of exceptions.

**`yield`** — pauses a generator function, emits a value, resumes on next `next()`. **`yield from`** — delegates iteration (and `send()`/`throw()`) to a sub-iterable.

**`zip`** — aggregates parallel iterables into tuples, stopping at the shortest (`itertools.zip_longest` pads instead).

---

*Verify version-specific behavior, exact flag names, and library APIs against current official documentation (docs.python.org and each library's docs) before relying on any particular detail in production — the concepts above are durable; specifics shift between releases.*
