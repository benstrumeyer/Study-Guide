# Context Managers, Resource Safety, and Error Discipline
> **Airtight cleanup**: guarantee that every resource you acquire gets released — even when the code that uses it blows up.

**Tier:** Advanced  ·  **Lesson handle:** Build a context manager (class form and `@contextmanager` generator form) that acquires a resource and guarantees release under both the success path and the exception path, with correct commit/rollback semantics.

---

## Intuition

Think of a database transaction at a bank. The moment you withdraw $500 and transfer it to another account, you are holding the system in a half-finished state. Two things must be true no matter what happens next:

1. If everything succeeds, the changes **commit** — both accounts updated, books balance.
2. If anything fails mid-transfer — power cut, network error, assertion failure — everything **rolls back** to where you started. No money is conjured or destroyed.

The bank does not rely on the clerk "remembering" to roll back. The transaction is a formal envelope: you open it, you do your work inside, and the envelope itself — not the clerk — guarantees either a clean commit or a clean rollback when the envelope closes.

Python's `with` statement is that envelope. A **context manager** wraps a block of code with guaranteed setup (enter) and guaranteed teardown (exit) logic. "Guaranteed" is the key word. Even if the body raises an unhandled exception, even if someone calls `sys.exit()`, the exit logic runs.

This is the difference between *hoping* your code cleans up and *knowing* it does.

---

## What's Actually Happening

### The `with` statement desugars to two calls

When you write:

```python
with some_manager as value:
    do_work(value)
```

Python executes exactly this:

```python
mgr = some_manager          # evaluate the expression once
value = mgr.__enter__()     # set up; bind the return value to `as`
try:
    do_work(value)
except:
    # __exit__ receives the exception type, value, and traceback
    if not mgr.__exit__(*sys.exc_info()):
        raise               # re-raise if __exit__ returned falsy
else:
    mgr.__exit__(None, None, None)  # success path
```

Two method calls: `__enter__` (setup, returns the resource) and `__exit__` (teardown, receives exception info). That is the entire protocol.

```mermaid
sequenceDiagram
    participant Caller
    participant Manager as context manager
    participant Body as with-block body

    Caller->>Manager: __enter__()
    Manager-->>Caller: resource
    Caller->>Body: run body with resource
    alt body raises
        Body-->>Caller: exception
        Caller->>Manager: __exit__(exc_type, exc_val, exc_tb)
        Manager-->>Caller: return False, re-raise
    else body completes
        Caller->>Manager: __exit__(None, None, None)
        Manager-->>Caller: return
    end
```
*The `with` statement always calls `__exit__`, but passes different arguments depending on which path the body took.*

### `__exit__` return value controls suppression

`__exit__` receives three arguments: `exc_type`, `exc_val`, `exc_tb`. If no exception occurred, all three are `None`. If it returns a **truthy** value, Python treats the exception as handled and does not re-raise it. If it returns `None` or `False`, the exception propagates normally.

**Suppress with care.** Returning `True` from `__exit__` silently swallows exceptions — a powerful capability that should be used deliberately, never by accident. This is why the default behavior of every well-written context manager is to return `None` (falsy) unless it explicitly intends to suppress.

### The exception hierarchy

Python's exception tree matters for disciplined `except` clauses:

```
BaseException
├── SystemExit
├── KeyboardInterrupt
├── GeneratorExit
└── Exception          ← catch "application errors" here
    ├── RuntimeError
    ├── ValueError
    ├── TypeError
    ├── OSError
    │   ├── FileNotFoundError
    │   └── PermissionError
    ├── LookupError
    │   ├── KeyError
    │   └── IndexError
    └── ... (hundreds more)
```

Catching `Exception` is wide but reasonable for "anything my code might raise." Catching `BaseException` is very wide — it catches `KeyboardInterrupt` and `SystemExit`, which almost always propagate through. Catching a bare `except:` is the same as `BaseException` and is almost always wrong.

### try / except / else / finally — all four clauses

Most code uses only `try/except`. All four clauses exist and each has a distinct role:

```python
try:
    result = risky_operation()
except SomeError as e:
    handle_it(e)       # runs only if SomeError (or subclass) was raised
else:
    use(result)        # runs only if NO exception was raised
finally:
    cleanup()          # runs ALWAYS — success, exception, even return
```

The `else` clause is underused and valuable. Putting success-path code inside `try` means you might accidentally catch errors it raises, attributing them to `risky_operation()`. Putting that code in `else` keeps the guard narrow: `except` only defends against what `risky_operation()` raises.

`finally` is the unconditional cleanup slot. It runs even if:
- The `try` body executes a `return` statement.
- An exception propagates through an unmatched `except`.
- `break` or `continue` exits a loop inside the `try`.

### Exception chaining: `raise ... from ...`

When you catch one exception and raise another, Python can record the causal chain:

```python
except OSError as e:
    raise DatabaseError("could not open WAL file") from e
```

Now the traceback shows both exceptions and the phrase "The above exception was the direct cause of the following exception." This is invaluable for debugging: you see both what went wrong underneath *and* the higher-level interpretation your code assigned to it.

Using `raise NewError() from None` explicitly suppresses the chain, telling Python "the original exception is an implementation detail; don't show it."

### `contextlib` — the batteries-included layer

`contextlib` gives you four tools you will reach for constantly:

| Tool | What it does |
|---|---|
| `@contextmanager` | Turn a generator function into a context manager |
| `ExitStack` | Dynamically compose a variable number of context managers |
| `suppress(*exceptions)` | Context manager that silently ignores listed exceptions |
| `closing(thing)` | Wrap any object with a `.close()` method as a context manager |

---

## The Workflow (copy this)

### Step 1 — identify the resource and its lifecycle

Before writing any code, name three things:

1. **Acquire**: what operation gives you the resource? (`open()`, `connect()`, `mkdir()`, `lock.acquire()`)
2. **Release**: what must run to free it? (`file.close()`, `conn.rollback()` / `conn.commit()`, `rmtree()`, `lock.release()`)
3. **Failure condition**: when does release need to do something *different* than success? (rollback vs commit; delete temp dir vs keep it for inspection)

### Step 2 — write the class form first

The class form forces you to think explicitly about the three-arg `__exit__` signature. Do this first even if you will later rewrite it as a generator.

```python
class ManagedResource:
    def __enter__(self):
        # acquire; return the thing the `as` clause binds
        ...
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            # success path
            ...
        else:
            # exception path
            ...
        return False  # don't suppress the exception
```

### Step 3 — prove both paths

Write two short scripts — or two test functions — one that completes successfully and one that raises inside the `with` block. Instrument the manager to print which path it takes. Run both. Read the output.

### Step 4 — rewrite as a generator (optional, often cleaner)

```python
from contextlib import contextmanager

@contextmanager
def managed_resource(...):
    # setup
    resource = acquire(...)
    try:
        yield resource            # body of the `with` block runs here
    except SomeSpecificError:
        handle_it()
        raise                     # re-raise unless you intentionally suppress
    else:
        commit(resource)          # success-only logic
    finally:
        release(resource)         # unconditional cleanup
```

The `yield` is the pivot: everything before it is `__enter__`, everything after is `__exit__`. Wrap the `yield` in `try/finally` to guarantee cleanup even if the body raises.

### Step 5 — tighten your `except` clauses

Review every `except` in your codebase:

- Is the caught type as **narrow** as possible?
- Does the handler actually **recover** or just print and continue? (If the latter, ask if catching is the right choice at all.)
- Are you swallowing exceptions you should be propagating?
- Should you chain with `raise ... from`?

### Step 6 — use `ExitStack` for dynamic composition

When you do not know at write time how many resources you will hold:

```python
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(p)) for p in paths]
    # if any open() fails, all already-opened files are closed
    process(files)
```

---

## Produce the Artifact

Here is a complete, runnable example: a DB-style transaction manager in both class form and generator form. It simulates a connection that can commit or rollback, and proves both paths.

```python
"""
L06 artifact: transaction context manager — class form and generator form.
Proves cleanup fires on both success and exception paths.
"""

from __future__ import annotations
import contextlib
import logging

logging.basicConfig(level=logging.INFO, format="%(message)s")
log = logging.getLogger(__name__)


# ---------------------------------------------------------------------------
# Simulated "database connection" — not a real DB, just enough to demonstrate
# ---------------------------------------------------------------------------

class FakeConnection:
    """Stand-in for any resource that has commit/rollback semantics."""

    def __init__(self, name: str):
        self.name = name
        self._open = True
        log.info(f"[conn:{name}] opened")

    def execute(self, sql: str) -> None:
        if not self._open:
            raise RuntimeError("Connection already closed")
        log.info(f"[conn:{self.name}] execute: {sql!r}")

    def commit(self) -> None:
        log.info(f"[conn:{self.name}] COMMIT")

    def rollback(self) -> None:
        log.info(f"[conn:{self.name}] ROLLBACK")

    def close(self) -> None:
        if self._open:
            self._open = False
            log.info(f"[conn:{self.name}] closed")


# ---------------------------------------------------------------------------
# Custom exception hierarchy
# ---------------------------------------------------------------------------

class TransactionError(Exception):
    """Base for all transaction-level errors in this module."""


class DeadlockError(TransactionError):
    """Raised when the simulated DB detects a deadlock."""


# ---------------------------------------------------------------------------
# Class-form context manager
# ---------------------------------------------------------------------------

class Transaction:
    """
    Wraps a FakeConnection in a transaction.
    Commits on clean exit; rolls back and closes on any exception.
    Never suppresses exceptions.
    """

    def __init__(self, conn: FakeConnection) -> None:
        self._conn = conn

    def __enter__(self) -> FakeConnection:
        log.info("[txn] begin")
        return self._conn

    def __exit__(self, exc_type, exc_val, exc_tb) -> bool:
        if exc_type is None:
            # Success path
            self._conn.commit()
        else:
            # Exception path — roll back, then let the exception propagate
            log.warning(f"[txn] exception {exc_type.__name__!r} — rolling back")
            self._conn.rollback()
        self._conn.close()
        return False  # never suppress; caller decides what to do


# ---------------------------------------------------------------------------
# Generator-form context manager (equivalent semantics)
# ---------------------------------------------------------------------------

@contextlib.contextmanager
def transaction(conn: FakeConnection):
    """
    Same semantics as Transaction above, written as a generator.
    The try/except/else/finally maps directly onto __enter__/__exit__.
    """
    log.info("[txn-gen] begin")
    try:
        yield conn
    except Exception:
        log.warning("[txn-gen] exception — rolling back")
        conn.rollback()
        raise           # re-raise: we handled cleanup, not the error
    else:
        conn.commit()   # only if no exception
    finally:
        conn.close()    # always


# ---------------------------------------------------------------------------
# Proof: success path
# ---------------------------------------------------------------------------

def demo_success_class() -> None:
    print("\n=== class form — SUCCESS PATH ===")
    conn = FakeConnection("class-ok")
    with Transaction(conn) as c:
        c.execute("INSERT INTO accounts VALUES (1, 500)")
        c.execute("UPDATE accounts SET balance = balance - 500 WHERE id = 1")
    print("Body completed without error.\n")


def demo_success_generator() -> None:
    print("=== generator form — SUCCESS PATH ===")
    conn = FakeConnection("gen-ok")
    with transaction(conn) as c:
        c.execute("INSERT INTO accounts VALUES (2, 1000)")
    print("Body completed without error.\n")


# ---------------------------------------------------------------------------
# Proof: exception path
# ---------------------------------------------------------------------------

def demo_failure_class() -> None:
    print("=== class form — EXCEPTION PATH ===")
    conn = FakeConnection("class-fail")
    try:
        with Transaction(conn) as c:
            c.execute("DELETE FROM accounts WHERE id = 99")
            raise DeadlockError("simulated deadlock on row 99")
    except DeadlockError as e:
        print(f"Caught at call site: {e}\n")


def demo_failure_generator() -> None:
    print("=== generator form — EXCEPTION PATH ===")
    conn = FakeConnection("gen-fail")
    try:
        with transaction(conn) as c:
            c.execute("UPDATE accounts SET balance = -9999 WHERE id = 1")
            raise ValueError("negative balance not allowed")
    except ValueError as e:
        print(f"Caught at call site: {e}\n")


# ---------------------------------------------------------------------------
# Proof: ExitStack with multiple resources
# ---------------------------------------------------------------------------

def demo_exitstack() -> None:
    print("=== ExitStack — two connections, one fails mid-way ===")
    connections = [FakeConnection("stack-a"), FakeConnection("stack-b")]
    # Use closing() so FakeConnection is managed even without __enter__/__exit__
    try:
        with contextlib.ExitStack() as stack:
            managed = [stack.enter_context(Transaction(c)) for c in connections]
            managed[0].execute("SELECT 1")
            raise RuntimeError("something went wrong after acquiring both")
    except RuntimeError as e:
        print(f"Caught: {e} — both connections were rolled back and closed.\n")


# ---------------------------------------------------------------------------
# Proof: suppress for genuinely ignorable errors
# ---------------------------------------------------------------------------

def demo_suppress() -> None:
    print("=== suppress — ignoring FileNotFoundError on optional cleanup ===")
    import os
    with contextlib.suppress(FileNotFoundError):
        os.remove("/tmp/nonexistent-l06-artifact.txt")
    print("No crash — FileNotFoundError was suppressed intentionally.\n")


# ---------------------------------------------------------------------------
# Exception chaining demo
# ---------------------------------------------------------------------------

class StorageError(Exception):
    """High-level error surfaced to callers."""


def read_wal_file(path: str) -> bytes:
    try:
        with open(path, "rb") as f:
            return f.read()
    except OSError as e:
        raise StorageError(f"WAL file unavailable: {path}") from e


def demo_chaining() -> None:
    print("=== exception chaining ===")
    try:
        read_wal_file("/nonexistent/wal.bin")
    except StorageError as e:
        print(f"StorageError: {e}")
        print(f"Caused by: {e.__cause__}\n")


# ---------------------------------------------------------------------------
# Main
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    demo_success_class()
    demo_success_generator()
    demo_failure_class()
    demo_failure_generator()
    demo_exitstack()
    demo_suppress()
    demo_chaining()
```

**Expected output (abbreviated):**

```
=== class form — SUCCESS PATH ===
[conn:class-ok] opened
[txn] begin
[conn:class-ok] execute: 'INSERT INTO accounts VALUES (1, 500)'
[conn:class-ok] execute: 'UPDATE accounts SET balance = balance - 500 WHERE id = 1'
[conn:class-ok] COMMIT
[conn:class-ok] closed
Body completed without error.

=== class form — EXCEPTION PATH ===
[conn:class-fail] opened
[txn] begin
[conn:class-fail] execute: 'DELETE FROM accounts WHERE id = 99'
[txn] exception 'DeadlockError' — rolling back
[conn:class-fail] ROLLBACK
[conn:class-fail] closed
Caught at call site: simulated deadlock on row 99
```

Notice what did **not** appear in the failure output: `COMMIT`. The resource was still closed. The exception still propagated. That is the guarantee.

---

## Pitfalls

### 1. Forgetting `try/finally` inside `@contextmanager`

```python
# WRONG — cleanup does not run if body raises
@contextmanager
def bad_manager():
    resource = acquire()
    yield resource
    release(resource)   # never reached on exception!

# RIGHT
@contextmanager
def good_manager():
    resource = acquire()
    try:
        yield resource
    finally:
        release(resource)
```

If the body raises, execution resumes after the `yield` only inside a `finally` block. Without it, `release()` is simply skipped.

### 2. Returning `True` from `__exit__` accidentally

```python
def __exit__(self, exc_type, exc_val, exc_tb):
    self._conn.close()
    # WRONG: implicit return None is fine, but...

def __exit__(self, exc_type, exc_val, exc_tb):
    self._conn.close()
    return True          # DANGER: swallows ALL exceptions silently
```

Only return `True` (or any truthy value) if you have a deliberate reason to suppress — for example, you are implementing something like `contextlib.suppress`. For a transaction manager, you almost never want to suppress: let the caller see the error.

### 3. Catching `Exception` too broadly inside `__exit__`

```python
def __exit__(self, exc_type, exc_val, exc_tb):
    try:
        self._conn.rollback()
    except Exception:
        pass   # BAD: hides rollback failures
```

If rollback itself fails, you want to know. At minimum, log it. Better: let it propagate (which means the original exception is lost — a genuine dilemma; document your choice).

### 4. Using bare `except:` or `except Exception:` everywhere

```python
# BAD — catches everything, hides bugs
try:
    result = compute()
except Exception:
    result = default_value
```

Ask: "What specific errors can `compute()` raise, and which ones can I actually recover from?" If the answer is "I don't know," the right response is *not* to catch everything — it's to let the error propagate until you understand it. Swallowing unknown exceptions leads to silent corruption and data loss.

### 5. Losing the original exception in a handler

```python
except OSError as e:
    raise RuntimeError("failed") from e    # GOOD: chain preserved
    # vs.
    raise RuntimeError("failed")           # OK but chain implicit (Python infers __context__)
    # vs.
    raise RuntimeError("failed") from None # OK if you intend to hide the cause
```

The difference between `from e` (explicit chain, `__cause__` set) and no `from` (implicit chain, `__context__` set) is subtle but matters in tracebacks. Use `from e` when the causal relationship is meaningful to the caller.

### 6. Context managers that are not re-entrant

`threading.Lock` is not re-entrant — acquiring it twice on the same thread deadlocks. `threading.RLock` is. Know whether your resource can be nested inside another `with` block for the same resource. Design your manager's re-entrancy contract explicitly and document it.

### 7. Cleanup logic that raises its own exception

If `__exit__` raises, that exception replaces the original. In Python 3, the original is attached as `__context__` on the new exception, but the traceback is confusing. Keep cleanup code minimal and defensively guarded.

### 8. Putting too much in `try` and catching errors from the wrong place

```python
try:
    conn = get_connection()   # can raise
    result = conn.query(sql)  # can raise
    process(result)           # can also raise, but you don't want to retry/rollback this
except QueryError:
    rollback()
```

The `except QueryError` here would catch a `QueryError` from `process(result)` too, which you probably do not want to rollback. Use the `else` clause:

```python
try:
    conn = get_connection()
    result = conn.query(sql)
except QueryError:
    rollback()
else:
    process(result)   # outside the except guard
```

---

## Terms Used

**context manager**
An object implementing `__enter__` and `__exit__` that pairs guaranteed setup with guaranteed teardown via the `with` statement.

**`__enter__`**
The setup method called at the start of a `with` block. Its return value is bound to the `as` target.

**`__exit__(exc_type, exc_val, exc_tb)`**
The teardown method called at the end of a `with` block, whether or not an exception occurred. Returns a truthy value to suppress the exception, falsy to let it propagate.

**`@contextmanager`**
A decorator from `contextlib` that turns a generator function into a context manager. The `yield` separates setup from teardown; wrapping it in `try/finally` guarantees cleanup.

**`ExitStack`**
A context manager from `contextlib` that acts as a dynamic stack of context managers, allowing you to push an arbitrary number at runtime and have all their `__exit__` methods called in reverse order.

**`suppress(*exceptions)`**
A `contextlib` context manager that silently ignores the listed exception types — the deliberate, explicit way to swallow specific errors.

**`finally` clause**
The block that runs unconditionally after `try`/`except`/`else`, regardless of whether an exception occurred, was caught, or propagated.

**`else` clause (on try)**
The block that runs only when the `try` body completes without raising. Keeps success-path code out of the `except` guard.

**exception chaining**
Recording the causal relationship between exceptions using `raise NewError() from original`. Sets `__cause__` on the new exception and surfaces both in the traceback.

**`__cause__`**
The explicitly chained exception set by `raise X from Y`. Indicates a deliberate "this caused that" relationship.

**`__context__`**
The implicitly chained exception Python sets automatically when a new exception is raised inside an `except` block. Less deliberate than `__cause__`.

**suppress chain (`from None`)**
`raise NewError() from None` explicitly discards the causal chain, treating the original exception as an implementation detail.

**re-entrant context manager**
A context manager safe to nest inside itself — e.g., `threading.RLock`. Contrast with non-re-entrant (`threading.Lock`).

**commit / rollback semantics**
The pattern where a resource is modified tentatively and either "committed" (made permanent) on success or "rolled back" (reverted) on failure — the transaction pattern.

**`BaseException`**
The root of Python's exception hierarchy. Includes `SystemExit`, `KeyboardInterrupt`, and `GeneratorExit`, which should rarely be caught. Prefer catching `Exception` for application errors.

---

## Going Deeper

**Master the full `contextlib` module.** Beyond the four tools covered here, `contextlib` provides `nullcontext` (a no-op manager useful for optional wrapping), `asynccontextmanager` (the async equivalent of `@contextmanager`), and `AbstractContextManager` / `AbstractAsyncContextManager` for building base classes. Read the stdlib docs end-to-end — it is short and every item earns its place.

**Study Python's exception hierarchy deeply.** The choice of which exception to raise is a design decision as important as any function signature. PEP 3151 redesigned the OS exception hierarchy in Python 3; understanding that history illuminates why `OSError`, `IOError`, and `EnvironmentError` are now the same class.

**Read PEP 343** — the PEP that introduced the `with` statement. It contains the exact desugaring rules and the rationale for the `__exit__` suppression contract. Reading PEPs for features you use daily deepens your mental model in a way that tutorials cannot.

**Practice error discipline audits.** Take an existing codebase (yours or open source) and read every `except` clause. For each one ask: is the type narrow enough? Does the handler recover or just log? Is the exception chained when re-raised? Is `finally` used instead of try-to-remember cleanup? This audit trains the instinct faster than any exercise.

**Bridge to L07 (Type Hints, Generics, and Static Checking).** The same discipline that makes your error handling deliberate — naming types, specifying contracts, eliminating surprises — applies directly to the type system. In L07 you will attach type annotations to functions like `__enter__` and `__exit__`, use `Generator[YieldType, SendType, ReturnType]` to annotate `@contextmanager` functions correctly, and let mypy catch misuse of your context managers at analysis time rather than at runtime.
