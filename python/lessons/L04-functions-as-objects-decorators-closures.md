# Functions as First-Class Objects: Closures and Decorators
> **Functions are values**: you can store them, pass them, return them, and wrap them — and decorators are just functions that do exactly that.

**Tier:** Intermediate  ·  **Lesson handle:** Write a parameterized retry decorator (configurable attempts and backoff) that preserves the wrapped function's name and docstring via `functools.wraps`, plus a timing decorator, and stack them on a flaky function to demonstrate correct ordering.

---

## Intuition

Imagine a hotel concierge. You walk up and say, "I need someone to handle my luggage." The concierge does not carry the luggage themselves — instead, they hand that job to a porter. Tomorrow you might ask the same concierge to handle a meal order instead, and they'll hand that job to a waiter. The concierge is a *higher-order person*: they take a task (a function), wrap it with logistics (timing, retry, logging), and hand back a shinier version.

That is a decorator.

In most languages, functions are instructions you execute. In Python, functions are **objects** — values with the same citizenship as integers or strings. You can stick a function in a list, pass it to another function as an argument, return it from a function, and assign it to a variable. Once you internalize that, decorators stop feeling magical and start feeling obvious.

The mental model in one sentence: **a decorator is a function that takes a function, wraps it in another function, and returns the wrapper.**

```
original_fn  →  decorator  →  wrapped_fn
```

The caller sees `wrapped_fn`, but every call flows through the decorator's logic first (and sometimes after).

---

## What's actually happening

### Functions are first-class objects

Every `def` statement creates a function object and binds it to a name in the current scope. That name is just a variable.

```python
def greet(name):
    return f"Hello, {name}"

# greet is a variable holding a function object
say_hello = greet          # another name for the same object
print(say_hello("Alice"))  # Hello, Alice
print(greet is say_hello)  # True — same object
```

You can pass that object around freely:

```python
def apply(fn, value):
    return fn(value)

apply(greet, "Bob")   # "Hello, Bob"
apply(str.upper, "x") # "X"
```

### Closures and captured variables

When a function is defined *inside* another function, it can reference variables from the enclosing scope — even after that outer function has returned. This is a **closure**: the inner function *closes over* the variables it needs and carries them with it.

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor   # `factor` is captured from the enclosing call
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)

double(10)  # 20
triple(10)  # 30
```

`double` and `triple` are two separate function objects. Each one captured a different value of `factor` at the moment `make_multiplier` was called. After `make_multiplier` returns, `factor` lives on inside the closure.

You can inspect what a closure captured:

```python
double.__closure__[0].cell_contents  # 2
```

#### The late-binding gotcha

Closures capture **variables**, not **values**. The variable is looked up when the inner function is *called*, not when it is *defined*. This bites newcomers most often in loops:

```python
# BUG: every function returns 3
funcs = [lambda: i for i in range(3)]
funcs[0]()  # 2  — not 0!
funcs[1]()  # 2
funcs[2]()  # 2
```

All three lambdas share the same `i` variable. By the time you call any of them, the loop has finished and `i` is `2`.

Fix: freeze the value at definition time with a default argument:

```python
# CORRECT
funcs = [lambda i=i: i for i in range(3)]
funcs[0]()  # 0
funcs[1]()  # 1
funcs[2]()  # 2
```

Default argument values are evaluated when the `def`/`lambda` executes, not when the function is called — so they snapshot the current value.

### *args and **kwargs for argument forwarding

A wrapper function must accept whatever arguments the original accepts — without knowing in advance what those are. Python's `*args` and `**kwargs` syntax collects arbitrary positional and keyword arguments into a tuple and dict respectively, and the splat operators `*` and `**` unpack them again.

```python
def wrapper(*args, **kwargs):
    print("before")
    result = original(*args, **kwargs)   # forward everything unchanged
    print("after")
    return result
```

This pattern is so central to decorators that you will write it dozens of times. Read `*args, **kwargs` as "whatever you got, I'll pass it through."

### The decorator syntax

This:

```python
@my_decorator
def some_function():
    ...
```

is exactly equivalent to:

```python
def some_function():
    ...
some_function = my_decorator(some_function)
```

The `@` line is syntactic sugar that applies the decorator immediately after the `def` and rebinds the name. Nothing more.

### functools.wraps — preserving metadata

When you replace `fn` with `wrapper`, you lose the original function's name, docstring, and other attributes. This breaks introspection, help(), logging, and some testing tools.

```python
def naive_decorator(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@naive_decorator
def add(a, b):
    """Add two numbers."""
    return a + b

add.__name__   # 'wrapper'  ← wrong
add.__doc__    # None       ← wrong
```

`functools.wraps` fixes this by copying the original's metadata onto the wrapper:

```python
import functools

def better_decorator(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@better_decorator
def add(a, b):
    """Add two numbers."""
    return a + b

add.__name__   # 'add'              ← correct
add.__doc__    # 'Add two numbers.' ← correct
```

Always use `@functools.wraps(fn)` inside every decorator you write. It costs nothing and prevents hard-to-diagnose bugs downstream.

### Parameterized decorators — the extra layer

A plain decorator takes one argument: the function. A *parameterized* decorator takes configuration arguments and returns a decorator. That means you need three levels of nesting:

```
@retry(attempts=3, backoff=2.0)
```

Python evaluates `retry(attempts=3, backoff=2.0)` first. That call must return a decorator (a callable that takes a function). Then Python applies that returned decorator to the function.

```python
def retry(attempts=3, backoff=2.0):          # level 1: takes config, returns decorator
    def decorator(fn):                        # level 2: takes function, returns wrapper
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):         # level 3: the actual replacement callable
            ...
        return wrapper
    return decorator
```

### Stacking decorators

You can stack multiple decorators:

```python
@decorator_a
@decorator_b
def fn():
    ...
```

This is equivalent to:

```python
fn = decorator_a(decorator_b(fn))
```

Order matters. The **bottom decorator is applied first** (closest to the function definition), the **top decorator is applied last** — but when calling the resulting function, execution flows **top to bottom**. The top decorator's wrapper code runs first.

Think of it as wrapping an onion: the last wrapper you put on is the outermost layer encountered first when you peel (call) it.

```mermaid
sequenceDiagram
    participant Caller
    participant timeit as timeit wrapper
    participant retry as retry wrapper
    participant fn as fetch_page

    Caller->>timeit: call fetch_page(url)
    timeit->>timeit: start timer
    timeit->>retry: call wrapper(url)
    loop up to N attempts
        retry->>fn: call fn(url)
        fn-->>retry: raise or return
    end
    retry-->>timeit: return result or raise
    timeit->>timeit: stop timer, print elapsed
    timeit-->>Caller: return result
```
*Execution flows top to bottom through stacked decorators: the outermost `@timeit` wraps every retry attempt, not just one.*

### functools.lru_cache and functools.partial

The standard library ships two heavily-used decorator-adjacent tools:

**`lru_cache`** memoizes a function's return values keyed by its arguments. Subsequent calls with the same arguments return the cached result without re-executing the function. The `maxsize` parameter (defaults to 128) caps memory use. Functions decorated with `lru_cache` must receive only hashable arguments.

```python
from functools import lru_cache

@lru_cache(maxsize=256)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)
```

**`partial`** is not a decorator, but it is first-class function usage: it fixes some arguments of a callable and returns a new callable with those arguments pre-filled.

```python
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)
cube   = partial(power, exponent=3)

square(5)  # 25
cube(5)    # 125
```

`partial` is useful when you need to pass a function somewhere but it requires more arguments than the API expects.

### When a decorator is the wrong tool

Decorators shine for cross-cutting concerns: timing, logging, retry, authentication, caching, rate limiting — things that wrap *any* function the same way without knowing its internals.

Reach for a regular function call instead when:
- The "wrapping" behavior is unique to one specific function.
- The wrapper needs to inspect or modify the function's arguments in non-generic ways.
- You want the logic visible at the call site, not hidden layers away.
- It makes the code harder to read for the next person.

Decorators applied everywhere "just in case" are an anti-pattern. Use them when you are genuinely separating a cross-cutting concern from business logic.

---

## The workflow (copy this)

1. **Identify the concern you're separating.** Retry logic? Timing? Auth check? Name it in plain English.

2. **Decide: plain decorator or parameterized?** If the behavior needs configuration (number of retries, timeout duration), you need the three-level pattern. If it's always the same, one level is enough.

3. **Write the outermost signature.** For parameterized: `def retry(attempts=3, backoff=2.0):`. For plain: `def timeit(fn):`.

4. **Write the decorator level (if parameterized).** `def decorator(fn):` inside the outer function.

5. **Write the wrapper.** Always: `@functools.wraps(fn)` on the line before `def wrapper(*args, **kwargs):`.

6. **Put the core logic inside the wrapper.** Call `fn(*args, **kwargs)`, capture the result, do your before/after work, return the result.

7. **Return inward-out.** Return `wrapper` from `decorator`, return `decorator` from the outermost function (or return `wrapper` directly for a plain decorator).

8. **Test metadata preservation.** After decorating, check `fn.__name__` and `fn.__doc__` to confirm `wraps` is working.

9. **Test stacking.** Apply two decorators and confirm both behaviors execute and the name/doc is still correct (the outermost `wraps` wins for `__name__`; in practice both should use `wraps`).

10. **Test the actual behavior.** For retry: simulate a flaky function that fails the first N calls. For timing: verify timing output appears. For stacking: confirm retry fires inside the timer (or outside — confirm your intended order).

---

## Produce the artifact

Below is the complete annotated implementation. Study it section by section, then run it.

```python
"""
L04 artifact: retry + timing decorators, stacked on a flaky function.

Run this file directly to see both decorators in action.
"""

import functools
import time
import random


# ─────────────────────────────────────────────────────────────
# 1. A plain decorator: @timeit
#    - One level of nesting (no configuration needed).
#    - Measures wall-clock time of any function call.
# ─────────────────────────────────────────────────────────────

def timeit(fn):
    """Decorator that prints how long the wrapped function took."""
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = fn(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"[timeit] {fn.__name__} finished in {elapsed:.4f}s")
        return result
    return wrapper


# ─────────────────────────────────────────────────────────────
# 2. A parameterized decorator: @retry(attempts, backoff)
#    - Three levels: factory → decorator → wrapper.
#    - Retries on any exception, with exponential backoff.
#    - Preserves name/docstring via functools.wraps.
# ─────────────────────────────────────────────────────────────

def retry(attempts=3, backoff=1.0):
    """
    Retry a function up to `attempts` times on failure.

    Args:
        attempts: Maximum number of calls before re-raising.
        backoff:  Seconds to wait after each failure. Doubles each retry
                  (exponential backoff). Pass 0 for no delay.
    """
    if attempts < 1:
        raise ValueError(f"attempts must be >= 1, got {attempts}")

    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            delay = backoff
            last_exc = None

            for attempt in range(1, attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except Exception as exc:
                    last_exc = exc
                    if attempt < attempts:
                        print(
                            f"[retry] {fn.__name__} failed "
                            f"(attempt {attempt}/{attempts}): {exc}. "
                            f"Retrying in {delay:.2f}s..."
                        )
                        time.sleep(delay)
                        delay *= 2          # exponential backoff
                    else:
                        print(
                            f"[retry] {fn.__name__} failed "
                            f"(attempt {attempt}/{attempts}): {exc}. "
                            f"Giving up."
                        )

            raise last_exc   # re-raise the last exception after exhausting attempts

        return wrapper
    return decorator


# ─────────────────────────────────────────────────────────────
# 3. A flaky function to decorate
#    - Fails on the first two calls, succeeds on the third.
#    - Uses a counter via a mutable default (a simple trick for
#      stateful behavior without a class).
# ─────────────────────────────────────────────────────────────

def make_flaky_service(fail_times=2):
    """Return a function that fails `fail_times` times before succeeding."""
    call_count = {"n": 0}

    def flaky_network_call(url):
        """Fetch data from a (simulated) unreliable endpoint."""
        call_count["n"] += 1
        if call_count["n"] <= fail_times:
            raise ConnectionError(f"Simulated network error on call {call_count['n']}")
        return f"<html from {url}>"

    return flaky_network_call


# ─────────────────────────────────────────────────────────────
# 4. Stack the decorators
#
#    @timeit          ← applied second (outermost wrapper)
#    @retry(...)      ← applied first (inner wrapper, closer to fn)
#    def fn(): ...
#
#    Execution order when called:
#      timeit wrapper starts timer
#        → retry wrapper tries fn up to N times
#           → fn() executes (possibly multiple times)
#        ← retry wrapper returns success or raises
#      timeit wrapper stops timer and prints elapsed
#
#    This is the right order: you want to time *all* the retry
#    attempts together, not just one individual call.
# ─────────────────────────────────────────────────────────────

fetch = make_flaky_service(fail_times=2)

@timeit
@retry(attempts=4, backoff=0.05)   # short backoff so the demo runs fast
def fetch_page(url):
    """Fetch a web page, retrying on transient errors."""
    return fetch(url)


# ─────────────────────────────────────────────────────────────
# 5. Demonstrate metadata preservation
# ─────────────────────────────────────────────────────────────

def check_metadata():
    print("=== Metadata check ===")
    print(f"  __name__ : {fetch_page.__name__!r}")
    print(f"  __doc__  : {fetch_page.__doc__!r}")
    # Should print 'fetch_page' and its docstring, not 'wrapper'
    print()


# ─────────────────────────────────────────────────────────────
# 6. Demonstrate the late-binding gotcha (and the fix)
# ─────────────────────────────────────────────────────────────

def late_binding_demo():
    print("=== Late-binding gotcha ===")
    broken = [lambda: i for i in range(3)]
    fixed  = [lambda i=i: i for i in range(3)]
    print(f"  broken: {[f() for f in broken]}")   # [2, 2, 2]
    print(f"  fixed:  {[f() for f in fixed]}")    # [0, 1, 2]
    print()


# ─────────────────────────────────────────────────────────────
# 7. Demonstrate functools.partial
# ─────────────────────────────────────────────────────────────

from functools import partial

def late_demo_partial():
    print("=== functools.partial ===")

    def power(base, exponent):
        return base ** exponent

    square = partial(power, exponent=2)
    cube   = partial(power, exponent=3)

    print(f"  square(5) = {square(5)}")   # 25
    print(f"  cube(5)   = {cube(5)}")     # 125
    print()


# ─────────────────────────────────────────────────────────────
# 8. Run everything
# ─────────────────────────────────────────────────────────────

if __name__ == "__main__":
    check_metadata()
    late_binding_demo()
    late_demo_partial()

    print("=== Main fetch (should retry twice then succeed) ===")
    try:
        result = fetch_page("https://example.com/api/data")
        print(f"  Result: {result!r}")
    except Exception as e:
        print(f"  All retries exhausted: {e}")
    print()

    # Now demonstrate exhausted retries
    print("=== Exhausted retries ===")
    fetch2 = make_flaky_service(fail_times=99)   # always fails

    @timeit
    @retry(attempts=3, backoff=0.01)
    def always_fails(url):
        """This always raises."""
        return fetch2(url)

    try:
        always_fails("https://example.com/broken")
    except ConnectionError as e:
        print(f"  Caught expected error: {e}")
```

### Expected output (abbreviated)

```
=== Metadata check ===
  __name__ : 'fetch_page'
  __doc__  : 'Fetch a web page, retrying on transient errors.'

=== Late-binding gotcha ===
  broken: [2, 2, 2]
  fixed:  [0, 1, 2]

=== functools.partial ===
  square(5) = 25
  cube(5)   = 125

=== Main fetch (should retry twice then succeed) ===
[retry] fetch_page failed (attempt 1/4): Simulated network error on call 1. Retrying in 0.05s...
[retry] fetch_page failed (attempt 2/4): Simulated network error on call 2. Retrying in 0.10s...
[timeit] fetch_page finished in 0.1523s
  Result: '<html from https://example.com/api/data>'

=== Exhausted retries ===
[retry] always_fails failed (attempt 1/3): Simulated network error on call 1. Retrying in 0.01s...
[retry] always_fails failed (attempt 2/3): Simulated network error on call 2. Retrying in 0.02s...
[retry] always_fails failed (attempt 3/3): Simulated network error on call 3. Giving up.
[timeit] always_fails finished in 0.0321s
  Caught expected error: Simulated network error on call 3
```

Notice:
- `fetch_page.__name__` is `'fetch_page'`, not `'wrapper'` — `functools.wraps` is doing its job through both decorator layers.
- The timer fires once and includes all retry attempts — because `@timeit` is the *outer* decorator.
- After exhausting retries, the last exception is re-raised; `timeit` still prints elapsed time because the exception propagates *after* the `timeit` wrapper's `fn(...)` call unwinds (you could `try/finally` around it if you want timing even on failure — that's a good extension exercise).

---

## Pitfalls

### 1. Forgetting `functools.wraps`

**Symptom:** `fn.__name__` returns `'wrapper'`; stack traces are confusing; `help(fn)` shows no docstring; some test frameworks misidentify the test.

**Fix:** Always put `@functools.wraps(fn)` on the line immediately before `def wrapper(...)` inside every decorator.

```python
# Bad
def my_decorator(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

# Good
def my_decorator(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper
```

---

### 2. Returning the wrapper call instead of the wrapper object

**Symptom:** `TypeError: 'NoneType' object is not callable` or the decorator runs at decoration time instead of call time.

```python
# Bad — calls wrapper immediately and returns None
def my_decorator(fn):
    def wrapper():
        return fn()
    return wrapper()   # ← BUG: () calls it right now

# Good
def my_decorator(fn):
    def wrapper():
        return fn()
    return wrapper     # ← no parentheses: return the object
```

---

### 3. Swallowing the return value

**Symptom:** The decorated function always returns `None` even though the original returns a value.

```python
# Bad
def my_decorator(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        fn(*args, **kwargs)   # ← result discarded
    return wrapper

# Good
def my_decorator(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)   # ← always return
    return wrapper
```

---

### 4. The late-binding gotcha in closures

**Symptom:** All closures produced in a loop return the same (final) value of the loop variable.

**Fix:** Freeze the current value as a default argument:

```python
# Bad
funcs = [lambda: i for i in range(5)]

# Good
funcs = [lambda i=i: i for i in range(5)]
```

---

### 5. Applying a parameterized decorator without calling it

**Symptom:** The function object is passed as the `attempts` argument (the config argument) instead of a function call; you see a `TypeError` or silent wrong behavior.

```python
# Bad — passes `fn` as the `attempts` argument to retry
@retry          # ← missing ()
def fetch(...): ...

# Good
@retry()        # ← with parentheses, even if using all defaults
def fetch(...): ...
```

If you want to support both `@retry` and `@retry(attempts=3)`, you need extra logic to detect which case you're in (check whether the first argument is callable). That pattern exists but adds complexity — for clarity, always require the parentheses.

---

### 6. Incorrect stacking order

**Symptom:** The outer behavior (e.g., timing) only covers one retry attempt rather than all of them, or rate limiting fires after — not before — the expensive call.

**Reminder:** The decorator closest to the `def` is applied first (innermost). The first decorator listed (topmost `@`) is the outermost wrapper and runs first on every call.

```python
@timeit          # outermost: starts timer, then calls retry wrapper
@retry(...)      # innermost: calls fn up to N times
def fn(): ...
```

If you wrote them in reverse, `timeit` would time only one individual attempt inside the retry loop.

---

### 7. Not re-raising the last exception in a retry decorator

**Symptom:** After exhausting retries, the function silently returns `None` instead of surfacing the error.

**Fix:** Capture `last_exc` and `raise last_exc` after the loop, or use `raise` bare inside the `except` block on the final attempt.

---

### 8. Using mutable default arguments in the wrong place

**Symptom:** State leaks between calls because a mutable object (list, dict) is shared across all invocations.

This is a general Python pitfall, but it intersects with closures in subtle ways. When you need per-call mutable state inside a wrapper, create the mutable inside the `wrapper` body (fresh each call), not in the `decorator` body (shared across all calls).

```python
# BUG: history is shared across ALL calls to fn
def history_decorator(fn):
    history = []   # ← created once when decorator is applied
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        history.append(args)
        return fn(*args, **kwargs)
    return wrapper

# OK if you WANT shared history (e.g., a call log):
# just be aware it's shared. If you want per-call fresh state,
# move the initialization inside wrapper.
```

---

## Terms used

**First-class object** — A value in the language that can be passed as an argument, returned from a function, assigned to a variable, and stored in data structures. In Python, functions are first-class objects.

**Higher-order function** — A function that takes a function as an argument, returns a function, or both. `map`, `filter`, `sorted(key=...)`, and decorators are all higher-order functions.

**Closure** — A function object that retains references to variables from the enclosing scope in which it was defined, even after that scope has returned. The retained variables are called *free variables* or *captured variables*.

**Free variable** — A variable used in a function body that is neither a local variable nor a parameter — it comes from an enclosing scope and is captured by the closure.

**Late binding** — Python's default behavior for closures: free variables are looked up at *call time*, not at *definition time*. The source of the loop-variable closure gotcha.

**Decorator** — A callable that takes a function (or class) and returns a replacement. Applied with `@decorator_name` syntax immediately before a `def` or `class` statement.

**Parameterized decorator** — A decorator that itself accepts configuration arguments. Requires three levels of nesting: factory function → decorator → wrapper.

**`functools.wraps`** — A decorator (from the standard library) that copies `__name__`, `__qualname__`, `__doc__`, `__annotations__`, `__dict__`, and `__module__` from the wrapped function onto the wrapper, preserving introspectability.

**`*args`** — Syntax that collects any number of positional arguments into a tuple.

**`**kwargs`** — Syntax that collects any number of keyword arguments into a dict.

**Argument forwarding** — Passing `*args, **kwargs` through a wrapper to the original function unchanged, so the wrapper is transparent to the caller's argument style.

**`functools.lru_cache`** — A decorator that memoizes a function's return values using an LRU (Least Recently Used) cache keyed by arguments. Requires hashable arguments.

**`functools.partial`** — A function that returns a new callable with some arguments of the original pre-filled. Not a decorator, but a higher-order function in the same conceptual family.

**Exponential backoff** — A retry strategy that doubles the wait time after each failure, giving overloaded services time to recover before the next attempt.

**Memoization** — Caching the return value of a function for a given set of arguments so that repeated calls with the same arguments skip re-execution.

**Stacking decorators** — Applying multiple `@decorator` lines to a single function. The bottom decorator is applied first (innermost); the top decorator is outermost and runs first on each call.

---

## Going deeper

**What to study next:**

- **`__wrapped__`**: `functools.wraps` also sets `__wrapped__` on the wrapper pointing to the original function. Tools like `inspect.unwrap()` use this to peel back decorator layers programmatically — useful for testing the unwrapped function directly.

- **Class-based decorators**: You can implement a decorator as a class with `__call__`. This is useful when the decorator needs to maintain more complex state between calls than a closure can cleanly express. Compare the closure approach with `__call__` and notice the tradeoffs.

  ```python
  class CountCalls:
      """Class-based decorator: __call__ makes instances callable."""
      def __init__(self, fn):
          functools.update_wrapper(self, fn)
          self.fn = fn
          self.calls = 0

      def __call__(self, *args, **kwargs):
          self.calls += 1
          return self.fn(*args, **kwargs)

  @CountCalls
  def greet(name):
      return f"Hello, {name}"

  greet("Alice")
  greet.calls  # 1 — state lives on the instance, not a closure variable
  ```

- **`functools.cache`** (Python 3.9+): An unbounded variant of `lru_cache`. Know when unbounded caching is safe (pure functions with a bounded input space) vs. dangerous (large or infinite input domains).

- **`contextlib.contextmanager`**: The next lesson's topic — but notice that it is itself a decorator that transforms a generator function into a context manager. You already understand the mechanism; L06 focuses on the *why* of resource safety.

- **Descriptor protocol**: When decorators are applied to methods inside classes, `self` forwarding and the descriptor protocol interact in non-obvious ways. Decorating methods requires understanding how Python binds `self` — that's part of the L05 object model lesson.

- **`typing.overload`**: Type-annotating decorated functions requires care (the wrapper obscures the original's signature from type checkers). The `ParamSpec` and `Concatenate` generics in `typing` solve this — covered in L07.

**Bridge to L05 — The Object Model and Dunder Methods:**

Decorators let you add behavior around a function without touching it. The next rung goes one level deeper: Python's object model uses the same dispatch principle — calling `len(x)`, using `+`, or iterating with `for` all secretly call *dunder methods* on your object. When you understand first-class functions, you are ready to understand that Python's entire syntax is just a clean API over a dunder protocol — and you can make your own types plug into that protocol to feel native.

---

*Lesson L04 of 10 — Python: Language and Ecosystem*
