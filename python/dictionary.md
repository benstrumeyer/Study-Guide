# Python — Language and Ecosystem: Dictionary

> Exhaustive alphabetical glossary of Python terms of art. Each entry is plain-language, 1–3 sentences, with a brief example where it aids understanding. Version-specific limits or numeric thresholds are described qualitatively; verify current figures in the official docs.

---

## A

**Abstract Base Class (ABC)**
A class defined via the `abc` module that declares one or more abstract methods; any concrete subclass must implement those methods or Python raises `TypeError` at instantiation. ABCs let you enforce an interface without requiring inheritance, and `isinstance` / `issubclass` checks work with registered classes too. Example: `collections.abc.Mapping` is an ABC that lists, dicts, and custom mappings can satisfy.

**Abstract Method**
A method decorated with `@abstractmethod` inside an ABC; it has no body (or a body that subclasses may call via `super()`) and forces every non-abstract subclass to provide an implementation.

**`__all__`**
A module-level list of strings that controls which names are exported when a consumer does `from module import *`. Names not in `__all__` are still importable by explicit name; `__all__` is a convention, not enforcement.

**Annotation**
A syntactic label attached to a variable, parameter, or return value with `:` or `->`. Annotations are stored in `__annotations__` and are not evaluated at runtime by default (see *lazy annotation evaluation*). They are the foundation of type hints but can hold any expression.

**`args` / `*args`**
The conventional name for a variadic positional parameter that collects extra positional arguments into a tuple. Any name works; the `*` is the actual syntax. Example: `def f(*args)` lets you call `f(1, 2, 3)`.

**`asyncio`**
The standard-library framework for writing concurrent I/O code using cooperative multitasking. It provides an event loop, coroutines, tasks, futures, streams, locks, queues, and subprocess support. Code written with `async`/`await` runs inside `asyncio`'s event loop without OS threads.

**`async def`**
The syntax for declaring a coroutine function; calling it returns a coroutine object rather than executing its body. The body may use `await`, `async for`, and `async with`.

**`async for`**
Iterates over an asynchronous iterable — an object implementing `__aiter__` and `__anext__` — suspending at each `await` instead of blocking the event loop.

**`async with`**
The async counterpart of `with`; uses an async context manager implementing `__aenter__` and `__aexit__`, both of which are coroutines.

**`async/await`**
The two keywords that mark suspension points in asynchronous code. `await expr` yields control back to the event loop until `expr` completes; the event loop can run other tasks in the meantime. Together they make asynchronous code read like sequential code.

**Attribute**
Any name bound on an object and accessed with dot notation (`obj.name`). Attributes may live in the instance's `__dict__`, the class's `__dict__`, or be synthesized by a descriptor.

---

## B

**Backpressure**
The mechanism by which a slow consumer signals a fast producer to slow down, preventing unbounded memory growth. In asyncio, `asyncio.Queue` with a `maxsize` applies backpressure: a producer that calls `await queue.put(item)` blocks until space is available.

**Binary Protocol / `bytes`**
Python's immutable sequence of integers in 0–255; the raw data type for network I/O, file reading in binary mode, and serialization. Distinct from `str` (Unicode text). Use `bytearray` for a mutable equivalent.

**Boolean Evaluation**
See *truthiness*.

**Bound Method**
A function retrieved from an instance that has the instance pre-bound as its first argument. `obj.method` is a bound method; calling it automatically passes `obj` as `self`.

**`breakpoint()`**
A built-in (added in Python 3.7) that drops into the debugger at the call site. By default it invokes `pdb`, but the `PYTHONBREAKPOINT` environment variable can redirect it to any debugger.

**`bytearray`**
A mutable sequence of bytes, analogous to `bytes` but allowing in-place modification. Useful when you need to build binary data incrementally without repeated allocation.

---

## C

**Callable**
Any object that can be called with `()`. Functions, methods, lambdas, classes, and objects implementing `__call__` are all callables. `callable(obj)` returns `True` if `obj` has `__call__`.

**Cancellation**
In asyncio, the act of requesting that a running task stop via `task.cancel()`. This injects a `CancelledError` at the next `await` point; the coroutine can catch it to perform cleanup but should generally re-raise it. Proper cancellation handling is essential for clean shutdown.

**`cProfile`**
The standard-library deterministic profiler. Run it as `python -m cProfile -s cumulative script.py` or wrap code with `cProfile.Profile()`. It reports call counts and cumulative time per function, helping identify hot spots. For sampling-based profiling with lower overhead, see third-party tools like `py-spy`.

**Class**
A blueprint for creating objects, defined with `class`. It bundles state (attributes) and behavior (methods) and supports inheritance. In Python, classes are themselves objects of type `type`.

**Class Method (`@classmethod`)**
A method that receives the class (`cls`) as its first argument instead of the instance. Useful for alternative constructors. Example: `datetime.fromisoformat(...)` is a classmethod.

**Closure**
A function that captures variables from its enclosing lexical scope even after that scope has finished executing. The captured variables live in the function's `__closure__`. Example: `def make_adder(n): return lambda x: x + n` — the returned lambda closes over `n`.

**Code Object**
The compiled bytecode representation of a function, class, or module, stored as a `types.CodeType` instance. Accessible via `func.__code__`. Contains constants, variable names, and bytecode instructions.

**`collections` Module**
Standard library module providing specialized container types: `deque`, `Counter`, `defaultdict`, `OrderedDict`, `namedtuple`, `ChainMap`. These are often more efficient or expressive than plain dicts and lists for their intended use cases.

**Comprehension**
A concise, readable syntax for building a list, set, dict, or generator from an iterable with optional filtering. Examples: `[x*2 for x in range(10) if x % 2 == 0]` (list), `{k: v for k, v in d.items()}` (dict), `{x for x in items}` (set). Comprehensions are implemented as implicit nested functions and have their own scope.

**`concurrent.futures`**
A high-level standard-library API for running callables in a pool of threads (`ThreadPoolExecutor`) or processes (`ProcessPoolExecutor`). Returns `Future` objects and supports `as_completed` and `wait`. Simpler than using `threading` or `multiprocessing` directly.

**Context Manager**
An object implementing `__enter__` and `__exit__` (or `__aenter__`/`__aexit__` for async). Used with the `with` statement to guarantee setup and teardown. Common examples: file handles, locks, database connections.

**`contextlib`**
Standard library module with utilities for building and combining context managers. Key helpers: `@contextmanager` (turn a generator into a context manager), `suppress` (swallow specified exceptions), `ExitStack` (compose a dynamic number of context managers), `asynccontextmanager`.

**Coroutine**
An object produced by calling an `async def` function. It is a specialized generator that can suspend execution at `await` expressions and be driven by an event loop. Coroutines are not threads; only one runs at a time per event loop.

**`cProfile`** — see entry above.

**CPU-bound**
Describes a task whose performance is limited by processor speed rather than I/O wait time. Python's GIL means CPU-bound work in pure Python cannot be parallelized with threads; use `multiprocessing` or a compiled extension instead.

---

## D

**Data Class (`dataclass`)**
A class decorated with `@dataclasses.dataclass` that auto-generates `__init__`, `__repr__`, and `__eq__` from its field annotations. Options like `frozen=True` (immutability) and `order=True` (comparison methods) are available. Reduces boilerplate for plain data-holding classes.

**Data Model**
Python's system of special methods (dunders) that hooks user-defined objects into built-in language operations. By implementing methods like `__len__`, `__getitem__`, `__add__`, a class becomes indistinguishable from a built-in type in the eyes of the interpreter. The data model is documented exhaustively in the Python language reference.

**Decorator**
A callable that wraps another callable (or class) to extend or modify its behavior, applied with `@syntax` at definition time. `@decorator` above `def f()` is equivalent to `f = decorator(f)`. Decorators are a first-class pattern in Python; the standard library ships many (`@property`, `@classmethod`, `@staticmethod`, `@functools.wraps`, etc.).

**Default Argument**
A parameter value specified in the function signature used when the caller omits that argument. Mutable defaults (lists, dicts) are evaluated once at function definition and shared across all calls — a common gotcha; use `None` with an `if` guard instead.

**Descriptor**
An object that customizes attribute access by implementing `__get__`, `__set__`, and/or `__delete__`. When a descriptor instance is stored as a class attribute, the interpreter calls these methods instead of returning/setting the raw value. `property`, `classmethod`, and `staticmethod` are all built on descriptors.

**Dict Comprehension**
A comprehension that produces a dictionary: `{key_expr: val_expr for item in iterable}`. Like list comprehensions, supports an optional `if` clause.

**Duck Typing**
The Python style of checking whether an object supports the required operations rather than checking its type. "If it walks like a duck and quacks like a duck, it's a duck." Enables polymorphism without formal inheritance; any object with the right methods will work.

**Dunder Method**
Informal name for Python's double-underscore special methods (`__init__`, `__repr__`, `__len__`, etc.). They hook into the interpreter's built-in operations. "Dunder" stands for "double-underscore." Prefer calling them via built-in functions (`len(x)`) rather than directly (`x.__len__()`).

---

## E

**EAFP (Easier to Ask Forgiveness than Permission)**
A Python coding style that attempts an operation and catches exceptions if it fails, rather than pre-checking conditions. Idiomatic Python prefers EAFP because it avoids redundant checks and handles race conditions more cleanly. Example: `try: val = d[key] except KeyError: val = default` instead of `if key in d: val = d[key]`.

**Ellipsis (`...`)**
A built-in singleton of type `Ellipsis`, often used as a placeholder (like `pass`) in stubs, type hints (`Callable[..., int]`), and NumPy slicing. Also appears in stub files (`.pyi`) to indicate "body not shown."

**`enumerate`**
A built-in that wraps an iterable and yields `(index, value)` pairs. More Pythonic than manual counter variables. Example: `for i, val in enumerate(items):`.

**Event Loop**
The core of asyncio: a loop that continually checks for I/O readiness, timer expirations, and completed futures, then resumes the appropriate coroutines. Only one coroutine runs per event loop tick; concurrency is cooperative, not preemptive.

**Exception**
An object representing an error or unexpected condition, raised with `raise` and caught with `except`. All exceptions inherit from `BaseException`; most user-visible ones inherit from `Exception`. Python exceptions carry a message, a traceback, and optionally a chained cause.

**Exception Chaining**
The mechanism for linking exceptions using `raise NewError(...) from original_error` (explicit chain) or the implicit chain preserved when a new exception is raised inside an `except` block. The `__cause__` (explicit) and `__context__` (implicit) attributes store the original exception, making tracebacks more informative.

**`ExitStack`**
A `contextlib` utility that lets you compose a dynamic or unknown number of context managers at runtime. Resources pushed onto the stack are exited in LIFO order when the `with` block ends, even if exceptions occur.

---

## F

**f-string (Formatted String Literal)**
A string prefixed with `f` or `F` that evaluates embedded Python expressions at runtime: `f"Hello, {name}!"`. Supports format specifiers (`f"{val:.2f}"`) and arbitrary expressions inside `{}`. More readable and often faster than `%`-formatting or `.format()`.

**Fixture (pytest)**
A function decorated with `@pytest.fixture` that provides a resource or piece of data to test functions that declare it as a parameter. Fixtures support setup/teardown via `yield`, scoping (function, class, module, session), and dependency injection. They are the primary mechanism for sharing test state in pytest.

**First-Class Function**
A function that is treated as an ordinary value: it can be assigned to variables, stored in data structures, passed as arguments, and returned from other functions. Python functions are first-class objects.

**`functools` Module**
Standard library module with higher-order function utilities: `partial` (partial application), `reduce`, `lru_cache`, `wraps`, `total_ordering`, `cached_property`, and more.

**`functools.lru_cache`**
A decorator that memoizes the return values of a function keyed by its arguments, using a Least Recently Used cache of configurable size (`maxsize`). Calls with the same arguments return the cached result without re-execution. Use `@lru_cache(maxsize=None)` (or `@cache` in Python 3.9+) for an unbounded cache.

**`functools.wraps`**
A decorator applied inside a decorator to copy the wrapped function's `__name__`, `__doc__`, `__annotations__`, and other attributes onto the wrapper. Without it, decorated functions lose their identity, breaking introspection and documentation.

**Future**
A low-level asyncio (or `concurrent.futures`) object representing a computation whose result is not yet available. Coroutines and tasks internally resolve futures; user code rarely creates them directly but may `await` them.

---

## G

**Generator**
A function containing at least one `yield` statement; calling it returns a *generator object* (an iterator) without executing the body. The body executes lazily, pausing at each `yield` and resuming on the next `next()` call. Generators are memory-efficient because they produce values on demand.

**Generator Expression**
A comprehension enclosed in `()` that produces a generator object instead of a list: `(x*2 for x in range(1000))`. Like generators, it is lazy — values are computed only when iterated. Useful for pipelining transformations without materializing intermediate collections.

**GIL (Global Interpreter Lock)**
A mutex in CPython (the reference implementation) that allows only one thread to execute Python bytecode at a time. It simplifies memory management but prevents true CPU parallelism across threads. I/O-bound threads release the GIL while waiting, so threading is still useful there. The GIL is being phased out in newer CPython versions (see PEP 703); check current docs for status.

**Gradual Typing**
Python's approach to optional static types: you can annotate as much or as little as you like, and unannotated code is treated as `Any`. A project can adopt types incrementally without a big-bang rewrite. Tools like mypy enforce the annotated portions while ignoring the rest.

---

## H

**`hashable`**
An object is hashable if it has a `__hash__` method that returns an integer consistent with `__eq__`. Hashable objects can be used as dictionary keys and set members. Immutable types (ints, strings, tuples of hashables) are hashable by default; mutable types (lists, dicts) are not.

**Higher-Order Function**
A function that accepts other functions as arguments or returns a function. Examples: `map`, `filter`, `sorted(key=...)`, and any decorator. Higher-order functions are natural in Python because functions are first-class objects.

---

## I

**`if __name__ == "__main__"`**
A guard that runs a block of code only when the file is executed directly, not when it is imported as a module. Best practice for scripts that also expose importable functions.

**Immutability**
The property of an object whose value cannot be changed after creation. Immutable types in Python: `int`, `float`, `bool`, `str`, `bytes`, `tuple`, `frozenset`. Immutable objects are safe to share across threads and can be used as dict keys. Note: a tuple is immutable in its references, but those references may point to mutable objects.

**Import System**
The machinery Python uses to find, load, and initialize modules and packages. `import foo` triggers a search through `sys.path`, executes the module file once, and caches the result in `sys.modules`. Importlib provides hooks for customizing this behavior.

**I/O-bound**
Describes a task whose performance is limited by waiting for input/output (network, disk, database) rather than by CPU speed. Python threads are effective for I/O-bound work because the GIL is released during blocking I/O. `asyncio` is an alternative for high-concurrency I/O without the overhead of threads.

**`isinstance` / `issubclass`**
Built-ins that check type membership. `isinstance(obj, T)` returns `True` if `obj` is an instance of `T` or any subclass. Prefer these over `type(obj) == T` because they respect inheritance and ABCs.

**Iterable**
Any object Python can iterate over: it implements `__iter__` (returning an iterator) or `__getitem__` with integer indices. Lists, tuples, strings, dicts, sets, generators, and files are all iterables. An iterable is not necessarily an iterator.

**Iterator**
An object that implements the *iterator protocol*: `__iter__` (returns itself) and `__next__` (returns the next value or raises `StopIteration`). Once exhausted, an iterator is done; iterables can produce fresh iterators multiple times.

**Iterator Protocol**
The contract an object must satisfy to work in Python's iteration machinery: define `__iter__` returning an iterator and `__next__` that advances it. When `StopIteration` is raised, the `for` loop (or other consumer) stops. Generators implement this protocol automatically.

---

## J

**`__init__.py`**
A file (possibly empty) that marks a directory as a Python package, making it importable. In modern Python (3.3+), *namespace packages* allow directories without `__init__.py`, but regular packages still use it to run initialization code and control `__all__`.

---

## K

**`kwargs` / `**kwargs`**
The conventional name for a variadic keyword parameter that collects extra keyword arguments into a dict. Any name works; `**` is the syntax. Example: `def f(**kwargs)` lets you call `f(a=1, b=2)`.

---

## L

**Late Binding**
The Python behavior of closures and default arguments where variable names are looked up at call time, not at definition time. In a closure, if the closed-over variable changes before the closure is called, the closure sees the new value. Example: `[lambda: i for i in range(3)]` — all three lambdas return `2` because `i` is looked up late.

**Lazy Evaluation**
Deferring the computation of a value until it is actually needed. Generators, generator expressions, and `map`/`filter` in Python 3 are lazy. Contrast with eager evaluation, which computes everything upfront (as a list comprehension does).

**LBYL (Look Before You Leap)**
A coding style that checks preconditions before performing an operation. Common in languages with expensive exception handling, but less idiomatic in Python than EAFP. Example: `if key in d: val = d[key]`. LBYL can introduce TOCTOU (time-of-check-time-of-use) race conditions in concurrent code.

**List Comprehension**
A concise syntax for building a list: `[expr for var in iterable if condition]`. Runs in a private scope, is generally faster than an equivalent `for` loop building a list, and is idiomatic Python.

**Lockfile**
A file (e.g., `poetry.lock`, `pdm.lock`, `uv.lock`) that records the exact resolved versions of all dependencies (direct and transitive) so that installs are reproducible. Check lockfiles into version control for applications; typically omit them for libraries.

**`lru_cache`** — see `functools.lru_cache`.

---

## M

**`map`**
A built-in that applies a function to every item of an iterable lazily, returning a map object (iterator). `map(str, [1, 2, 3])` yields `"1"`, `"2"`, `"3"` on demand. Often replaced by generator expressions for readability.

**Metaclass**
A class whose instances are themselves classes. The default metaclass is `type`. Custom metaclasses intercept class creation to modify or validate the class. Metaclasses are a powerful but advanced feature; prefer ABCs or decorators for most use cases.

**Method Resolution Order (MRO)**
The linear order in which Python searches a class's inheritance chain for an attribute or method. Computed by the C3 linearization algorithm and accessible via `ClassName.__mro__`. Determines which `super()` call resolves to in multiple inheritance.

**Mocking**
Replacing real objects with controlled substitutes during testing to isolate the unit under test from external dependencies. `unittest.mock.Mock` and `MagicMock` create flexible stubs; `patch` (as a decorator or context manager) temporarily replaces names in a target module.

**Module**
A `.py` file that Python can import. It has its own namespace (`__dict__`), is executed once on first import, and cached in `sys.modules`. Modules are first-class objects and can be passed around, inspected, and modified at runtime.

**`multiprocessing`**
Standard library module that spawns separate OS processes (each with its own Python interpreter and GIL), enabling true CPU parallelism. Shares data via queues, pipes, or shared memory. Processes have higher startup cost than threads; best for CPU-bound tasks.

**Mutability**
The property of an object whose value can be changed in place after creation. Mutable types in Python: `list`, `dict`, `set`, `bytearray`, and most user-defined classes. Mutating shared mutable state across threads requires synchronization.

**mypy**
The most widely used static type checker for Python. It reads annotations and performs type inference to find type errors without running the code. Configured via `mypy.ini` or `pyproject.toml`. Mypy supports gradual typing — unannotated code is treated as `Any`.

---

## N

**Namespace**
A mapping from names to objects. Each module, class, function, and the built-in scope form separate namespaces. The LEGB rule governs name lookup: Local → Enclosing → Global → Built-in.

**`None`**
Python's null singleton; the return value of functions that return nothing explicitly. Its type is `NoneType`. Comparisons should use `is None` / `is not None`, not `== None`.

**`nonlocal`**
A keyword that declares a variable in an enclosing (but non-global) scope writable from an inner function. Without it, assignment in the inner scope creates a new local variable.

---

## O

**`object`**
The root base class of every Python class. Provides default implementations of `__repr__`, `__str__`, `__eq__`, `__hash__`, etc. All new-style classes (the only kind in Python 3) implicitly inherit from `object`.

**`Optional[T]`**
A type hint shorthand for `Union[T, None]` — the value is either of type `T` or `None`. In Python 3.10+, you can write `T | None` instead. Always annotate parameters that can be `None` with `Optional` or `| None` to catch `None`-dereference bugs early.

---

## P

**Package**
A directory containing an `__init__.py` (regular package) or a directory alone (namespace package) that groups related modules. Packages are importable and can be nested.

**Parametrization (pytest)**
The ability to run a single test function with multiple sets of inputs using `@pytest.mark.parametrize`. Reduces test duplication and makes it easy to add edge cases. Example: `@pytest.mark.parametrize("x,expected", [(2, 4), (3, 9)])`.

**`pass`**
A no-op statement used as a syntactic placeholder where a statement is required but nothing should happen (e.g., an empty class or except clause).

**Pickling**
Python's built-in object serialization format, implemented in the `pickle` module. `pickle.dumps(obj)` converts an object graph to bytes; `pickle.loads(data)` reconstructs it. Pickle is Python-specific and insecure against untrusted data — never unpickle data from an untrusted source.

**`property`**
A built-in descriptor that turns a method into a computed attribute accessed without `()`. Define a getter with `@property`, a setter with `@name.setter`, and an optional deleter. Properties enforce encapsulation while keeping a clean attribute-access API.

**Protocol (typing)**
A class decorated with `@runtime_checkable` (optional) and inheriting `typing.Protocol` that defines an interface purely by the methods and attributes it declares. Any class that happens to implement those members satisfies the protocol without inheriting from it — this is *structural typing*. Introduced in Python 3.8 (PEP 544).

**`pyproject.toml`**
The modern, PEP 517/518 standard configuration file for Python projects. Replaces `setup.py` and `setup.cfg`. It specifies build-system requirements, project metadata, dependencies, and tool configurations (mypy, pytest, ruff, etc.) in a single TOML file.

**pytest**
The dominant Python testing framework. Supports plain `assert` statements (with helpful failure diffs), fixtures, parametrization, plugins, and a rich plugin ecosystem. Discovered tests live in files matching `test_*.py` or `*_test.py`.

---

## R

**`raise`**
The statement that triggers an exception. `raise ExceptionType(msg)` raises a new exception; bare `raise` inside an `except` block re-raises the current exception preserving its traceback.

**REPL (Read-Eval-Print Loop)**
An interactive Python session (started with `python` or `python3`) that reads one expression or statement at a time, evaluates it, prints the result, and loops. Essential for exploration and debugging.

**`repr` vs `str`**
`__repr__` should return an unambiguous, developer-facing representation (ideally one that could recreate the object); `__str__` should return a readable, user-facing string. `repr()` and `str()` call them respectively. When only `__repr__` is defined, `str()` falls back to it.

---

## S

**Semaphore**
A synchronization primitive limiting the number of concurrent operations. `asyncio.Semaphore(n)` allows at most `n` coroutines to execute a guarded section simultaneously; others wait. Used to rate-limit concurrent requests or protect finite resource pools.

**Sentinel**
A unique object used as a default or end-of-sequence marker to distinguish "no value passed" from `None`. A common pattern: `_SENTINEL = object()` then `def f(x=_SENTINEL): if x is _SENTINEL: ...`.

**Set Comprehension**
`{expr for var in iterable if condition}` — like a list comprehension but produces a `set`, automatically deduplicating values.

**`__slots__`**
A class-level declaration that replaces the instance `__dict__` with a fixed set of slots, reducing per-instance memory by eliminating the dict overhead. Objects with `__slots__` cannot have arbitrary attributes; any attribute not listed in `__slots__` raises `AttributeError`.

**Static Method (`@staticmethod`)**
A method that receives neither the instance nor the class as its first argument. It is a plain function namespaced inside a class, used when behavior logically belongs to the class but doesn't need access to instance or class state.

**Structural Typing**
A typing approach where compatibility is determined by the presence of required attributes/methods, not by explicit inheritance. Python's `Protocol` implements structural typing; mypy checks structural compatibility statically. Contrast with *nominal typing* (where a class must explicitly inherit to be compatible).

**`super()`**
A built-in that returns a proxy object delegating method calls to the next class in the MRO. `super().method()` is the correct way to call a parent's method; it respects cooperative multiple inheritance. In Python 3, `super()` with no arguments works inside methods automatically.

---

## T

**Task (asyncio)**
A wrapper around a coroutine that schedules it to run on the event loop and tracks its completion. Created with `asyncio.create_task(coro)`. Tasks run concurrently with each other and with the code that created them.

**Task Group (`asyncio.TaskGroup`)**
A context manager (Python 3.11+) for spawning a group of tasks that are awaited together. If any task raises an exception, all others are cancelled and an `ExceptionGroup` is raised. Cleaner than manually managing `gather` and cancellation.

**Threading**
The standard library `threading` module provides OS threads within the same process and memory space. Useful for I/O-bound tasks and for running blocking calls alongside asyncio (via `loop.run_in_executor`). The GIL prevents true CPU parallelism in pure Python; use `multiprocessing` for that.

**`threading.Lock`**
A mutex that prevents multiple threads from executing a critical section simultaneously. Acquired with `lock.acquire()` / released with `lock.release()`, or more safely via `with lock:`.

**Traceback**
The call-stack snapshot printed when an exception propagates to the top level. Each frame shows file, line number, and source. Access programmatically via the `traceback` module or `sys.exc_info()`.

**Truthiness**
Python's rule for evaluating any object in a boolean context (`if obj:`, `while obj:`, `not obj`). An object is falsy if it defines `__bool__` returning `False` or `__len__` returning 0; otherwise it is truthy. Built-in falsy values: `False`, `None`, `0`, `0.0`, `""`, `b""`, `[]`, `()`, `{}`, `set()`.

**Type Alias**
A name assigned to a type expression for readability: `Vector = list[float]`. In Python 3.12+, `type Vector = list[float]` is the preferred syntax (PEP 695). Type aliases do not create new types; they are documentation and mypy hints.

**Type Hint**
An annotation expressing the expected type of a variable, parameter, or return value. Not enforced at runtime by default; tools like mypy, pyright, and IDEs use them for static analysis. Example: `def greet(name: str) -> str:`.

**`TypedDict`**
A `typing` construct that defines a dict with a fixed set of string keys each having a specific value type. Useful for describing JSON-like structures. Mypy checks that dicts constructed to satisfy the `TypedDict` shape have the right keys and value types.

**`TypeVar`**
A placeholder type variable used in generic function or class signatures. Example: `T = TypeVar("T")` lets you write `def first(items: list[T]) -> T:` — the return type is linked to the element type of the input. Mypy resolves `T` at each call site.

---

## U

**`Union[A, B]`**
A type hint meaning "this value is either type A or type B." In Python 3.10+, write `A | B`. Use `Optional[T]` (which is `Union[T, None]`) when `None` is a possible value.

**Unpacking**
The `*` and `**` operators used to spread an iterable or dict into positional or keyword arguments: `f(*args, **kwargs)`. Also used in assignment: `first, *rest = [1, 2, 3]`.

---

## V

**Variable Annotation**
`name: Type` or `name: Type = value` at module, class, or function scope. Stores the type in `__annotations__` without creating the variable if no value is assigned.

**Virtual Environment**
An isolated Python installation directory containing its own interpreter copy (or symlink) and site-packages. Created with `python -m venv env` or tools like `uv`, `virtualenv`, or `conda`. Prevents dependency conflicts between projects. Activated by sourcing an activation script or using the env's Python directly.

---

## W

**Walrus Operator (`:=`)**
Assignment expression (Python 3.8+) that assigns and returns a value in one step within an expression. Example: `if (n := len(data)) > 10: print(n)`. Useful inside `while` loops and comprehensions to avoid redundant computation.

**`with` Statement**
The syntax for using a context manager: `with expr as name:`. Calls `__enter__` on entry and `__exit__` on exit (even if an exception occurs). Guarantees resource cleanup without explicit try/finally.

---

## Y

**`yield`**
A statement inside a generator function that pauses execution, emits a value to the caller, and waits to be resumed. Each `next()` call on the generator resumes from the last `yield`. `yield from iterable` delegates to a sub-generator, forwarding values and exceptions.

**`yield from`**
Syntax that delegates iteration to a sub-generator or iterable. In generator functions it transparently forwards `send()` and `throw()` calls; in asyncio (pre-`await` era) it was used to chain coroutines. Prefer `await` for async code but `yield from` remains useful for composing generators.

---

## Z

**`zip`**
A built-in that aggregates elements from two or more iterables into tuples, stopping at the shortest. `zip([1,2,3], ["a","b","c"])` yields `(1,"a"), (2,"b"), (3,"c")`. Use `itertools.zip_longest` to pad to the longest iterable instead.

---

*Last updated: 2026-06-13. Verify version-specific behavior against the official Python documentation at docs.python.org.*
