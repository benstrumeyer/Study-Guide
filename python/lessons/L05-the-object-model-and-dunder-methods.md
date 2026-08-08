# The Object Model and Dunder Methods
> **Everything is an object**: Python's "magic" is just the data model dispatching to methods you write yourself — make your types feel built-in.

**Tier:** Intermediate  ·  **Lesson handle:** Implement a custom immutable `Vector` type whose instances behave like native objects — correct `__repr__`, value equality with a consistent `__hash__`, indexing/len, arithmetic operators — and verify it works correctly as a dict key and inside a set.

---

## Intuition

Think about how Python's `+` operator works on integers. When you write `2 + 3`, Python does not have a special integer-addition instruction buried deep in the interpreter that only ints get to use. Instead, it looks up `int.__add__` and calls it. The operator is just a shorthand — a dispatch mechanism — that asks the object on the left "do you know how to do this?"

This means you can teach your own classes to respond to operators, to indexing with `[]`, to `len()`, to `repr()`, and to `in` — all by writing methods whose names start and end with double underscores. Those are dunder methods (short for "double underscore"), also called special methods or magic methods.

The vivid analogy: dunders are the **electrical outlets** in a building. Python defines the shape of the outlet — `__add__` for addition, `__len__` for length, `__hash__` for hashing. Your class supplies the plug. Once connected, every operator and built-in function that needs "something with a length" will happily accept your object, because it fits the outlet shape. Nothing else is required — no registration, no base class, no declaration. Just implement the method.

This is Python's entire object model in one sentence: **Python dispatches operator and built-in function calls to methods whose names are fixed by convention.** The standard library calls these hooks the *data model*. Understanding the data model means you stop seeing Python as a language with special built-in types and start seeing it as a protocol system where you are a first-class participant.

---

## What's actually happening

### Everything is an object, and objects are instances of classes

In CPython (the standard implementation), every value — integers, strings, functions, classes themselves — is a C struct with a pointer to its type. The type holds a table of function pointers that map to dunder methods. When the interpreter needs to hash a value, it looks up `tp_hash` in that table; when it needs to add two values, it looks up `tp_as_number->nb_add`. Python-level dunder methods like `__hash__` and `__add__` map directly to those slots.

For a class you write yourself, CPython builds that table dynamically from the methods in your class body. Defining `__add__` slots your function into the right entry. This is why dunders must have exactly the right name — the interpreter is looking for a specific slot, not a convention.

### The data model reference methods

These are the slots you care about most as an intermediate programmer:

**Identity and representation**
- `__repr__(self)` — the unambiguous string representation, used in the REPL and by `repr()`. Should ideally be something that could reconstruct the object.
- `__str__(self)` — the user-facing string, used by `print()` and `str()`. Falls back to `__repr__` if absent.

**Equality and hashing**
- `__eq__(self, other)` — called by `==`. If you define `__eq__`, Python automatically makes your class unhashable (sets `__hash__ = None`) unless you also define `__hash__`.
- `__hash__(self)` — must return an int, must be consistent: objects that compare equal must have the same hash. Two unequal objects *can* have the same hash (a collision) — that's fine, just slower.
- The golden rule: **`a == b` implies `hash(a) == hash(b)`**. Violate this and dicts/sets break silently.

**Container protocol**
- `__len__(self)` — called by `len()`. Must return a non-negative int.
- `__getitem__(self, key)` — called by `obj[key]`. For sequences, `key` is typically an int or a `slice`.
- `__contains__(self, item)` — called by `in`. Falls back to iterating if absent.
- `__iter__(self)` — called by `iter()` and for loops. Returns an iterator.

**Arithmetic operators**
- `__add__(self, other)`, `__sub__`, `__mul__`, `__truediv__`, `__floordiv__`, `__mod__`, `__pow__` — binary left-hand operators.
- `__radd__(self, other)`, `__rsub__`, etc. — reflected (right-hand) versions, called when the left operand doesn't know how to handle the operation.
- `__neg__(self)`, `__pos__`, `__abs__` — unary operators.

**Type conversion**
- `__bool__(self)` — called by `bool()` and truthiness checks. Falls back to `__len__` (zero-length is falsy) if absent.
- `__int__`, `__float__`, `__complex__` — explicit conversions.

**Context managers** (covered in L06, mentioned here for completeness)
- `__enter__` and `__exit__` — the `with` statement protocol.

### Consistency requirements Python enforces (and doesn't)

Python enforces very little at definition time. It *does* automatically nullify `__hash__` when you define `__eq__` without `__hash__`. Beyond that, it trusts you. The contracts — "equal objects have equal hashes", "a < b and b < a are mutually exclusive" — are your responsibility. Violating them produces bugs that are extremely hard to diagnose because they corrupt data structures silently.

### `__slots__`

By default every instance of a Python class carries a `__dict__` — a dictionary that maps attribute names to values. That dictionary is flexible (you can add arbitrary attributes at runtime) but costs memory: roughly 200–400 bytes per instance even before you store anything.

If you declare `__slots__ = ('x', 'y')` at class body level, Python replaces the per-instance dict with a compact C array. Attribute access is slightly faster; memory per instance drops dramatically. The trade-off: you cannot set attributes not listed in `__slots__`, and some introspection patterns break. Use `__slots__` for value types or classes you'll instantiate in the millions.

### `dataclasses`

`@dataclass` is a class decorator (available since Python 3.7) that auto-generates `__init__`, `__repr__`, and `__eq__` from field annotations you declare in the class body. With `frozen=True` it also generates `__hash__`. It does not eliminate dunders — it generates the boring ones for you so you can focus on the interesting ones.

### Duck typing and protocols

Python's type system is *structural*, not *nominal*. You don't need to inherit from `Sequence` to be a sequence; you need `__len__` and `__getitem__`. A function that calls `len(x)` and `x[0]` works on lists, strings, tuples, numpy arrays, and your `Vector` — because they all implement the same outlet shapes. This is duck typing: if it walks like a duck and quacks like a duck, it is a duck.

`typing.Protocol` (L07 subject) formalizes this: you can declare the shape of an outlet explicitly and get static-analysis checking on top of the runtime flexibility.

### MRO and `super()`

When Python resolves an attribute on an instance, it searches a linearized list of classes called the **Method Resolution Order (MRO)**, computed by the C3 algorithm. For single inheritance (`class Child(Parent)`), the MRO is `[Child, Parent, object]` — predictable. For multiple inheritance (`class C(A, B)`), C3 guarantees a consistent linearization that respects each class's own MRO and avoids looking up a class before one of its subclasses.

`super()` returns a proxy that starts the MRO search *after* the current class. In `__init__`, calling `super().__init__()` ensures every class in the MRO gets to initialize itself. Skipping `super()` in cooperative multiple inheritance is the source of mysterious "attribute not initialized" bugs.

For `Vector`, MRO is trivial (`Vector → object`). The concepts matter when you build mixin hierarchies or inherit from built-in types like `tuple`.

---

## The workflow (copy this)

1. **Sketch the semantics on paper first.** Before writing any code, answer: What values does an instance hold? Should it be mutable or immutable? What operations make sense? What should `repr()` produce? What makes two instances "equal"?

2. **Write `__init__` and `__repr__`.** These unlock the REPL feedback loop immediately. Every time you add a dunder, test it interactively.

3. **Add `__eq__` and `__hash__` together.** Never one without the other on an immutable type. Verify that two instances with the same data are equal and that `{v1, v2}` has length 1.

4. **Add container protocol methods** (`__len__`, `__getitem__`) if the type has a natural size and indexing semantics.

5. **Add arithmetic operators.** Implement `__add__` first; add `__radd__` if you want commutativity across types (e.g., `3 * v` as well as `v * 3`). Return a new instance, not `self` — immutability.

6. **Add any unary operators** (`__neg__`, `__abs__`) that make sense.

7. **Harden with `__slots__`** if the type is intended to be a lightweight value type. This also prevents accidental mutation via attribute assignment.

8. **Write a test block** (or a `doctest`) that exercises: REPL display, equality, hashing, set membership, dict key usage, indexing, and each operator.

9. **Consider `@dataclass(frozen=True)`** as an alternative if your type is mostly a named container without custom operator logic. See when it's not enough: custom `__hash__` logic, custom operator semantics, inheritance from built-ins.

---

## Produce the artifact

Below is the complete `Vector` implementation. Read through it fully before running it — every dunder has a comment explaining *why*, not just *what*.

```python
"""
vector.py — An immutable, hashable n-dimensional vector.

Demonstrates: __repr__, __eq__, __hash__, __len__, __getitem__,
              __add__, __sub__, __mul__, __rmul__, __neg__, __abs__,
              __bool__, __iter__, __slots__.
"""

from __future__ import annotations
import math
from typing import Iterable


class Vector:
    """Immutable n-dimensional numeric vector.

    Behaves like a built-in: prints sensibly, compares by value,
    hashes correctly, supports indexing, and works as a dict key
    or set member.
    """

    # Replace per-instance __dict__ with a compact C array.
    # We store components in a tuple (already immutable).
    __slots__ = ("_components",)

    def __init__(self, *components: float) -> None:
        # Store as a tuple so components are immutable by construction.
        object.__setattr__(self, "_components", tuple(float(c) for c in components))

    # ------------------------------------------------------------------ #
    # Representation                                                        #
    # ------------------------------------------------------------------ #

    def __repr__(self) -> str:
        # Should look like valid Python that reconstructs the object.
        # e.g. Vector(1.0, 2.0, 3.0)
        args = ", ".join(repr(c) for c in self._components)
        return f"Vector({args})"

    def __str__(self) -> str:
        # More human-friendly; used by print().
        # e.g. <1.0, 2.0, 3.0>
        inner = ", ".join(str(c) for c in self._components)
        return f"<{inner}>"

    # ------------------------------------------------------------------ #
    # Equality and hashing — always define both together for immutable types
    # ------------------------------------------------------------------ #

    def __eq__(self, other: object) -> bool:
        if isinstance(other, Vector):
            return self._components == other._components
        # Returning NotImplemented lets Python try the reflected operation
        # on `other` before falling back to identity comparison.
        return NotImplemented

    def __hash__(self) -> int:
        # Hash the tuple of components; tuples are already hashable.
        # Contract: if a == b then hash(a) == hash(b).
        # Tuples of equal floats hash equally, so this is correct.
        return hash(self._components)

    # ------------------------------------------------------------------ #
    # Prevent mutation — __slots__ handles attribute assignment;
    # this covers anyone trying to reach inside.
    # ------------------------------------------------------------------ #

    def __setattr__(self, name: str, value: object) -> None:
        raise AttributeError(f"{type(self).__name__!r} is immutable")

    # ------------------------------------------------------------------ #
    # Container protocol                                                    #
    # ------------------------------------------------------------------ #

    def __len__(self) -> int:
        return len(self._components)

    def __getitem__(self, key: int | slice) -> float | Vector:
        result = self._components[key]
        if isinstance(result, tuple):
            return Vector(*result)
        return result

    def __iter__(self):
        return iter(self._components)

    def __contains__(self, item: object) -> bool:
        return item in self._components

    # ------------------------------------------------------------------ #
    # Truthiness                                                            #
    # ------------------------------------------------------------------ #

    def __bool__(self) -> bool:
        # A zero vector is falsy; any nonzero component makes it truthy.
        return any(c != 0.0 for c in self._components)

    # ------------------------------------------------------------------ #
    # Arithmetic — always return new Vector, never mutate                  #
    # ------------------------------------------------------------------ #

    def _check_same_dim(self, other: Vector) -> None:
        if len(self) != len(other):
            raise ValueError(
                f"Vector dimension mismatch: {len(self)} vs {len(other)}"
            )

    def __add__(self, other: object) -> Vector:
        if isinstance(other, Vector):
            self._check_same_dim(other)
            return Vector(*(a + b for a, b in zip(self._components, other._components)))
        return NotImplemented

    def __sub__(self, other: object) -> Vector:
        if isinstance(other, Vector):
            self._check_same_dim(other)
            return Vector(*(a - b for a, b in zip(self._components, other._components)))
        return NotImplemented

    def __mul__(self, scalar: object) -> Vector:
        # Scalar multiplication: Vector * number
        if isinstance(scalar, (int, float)):
            return Vector(*(c * scalar for c in self._components))
        return NotImplemented

    def __rmul__(self, scalar: object) -> Vector:
        # Reflected: number * Vector — Python tries this when the left
        # operand's __mul__ returns NotImplemented.
        return self.__mul__(scalar)

    def __truediv__(self, scalar: object) -> Vector:
        if isinstance(scalar, (int, float)):
            if scalar == 0:
                raise ZeroDivisionError("Cannot divide vector by zero")
            return Vector(*(c / scalar for c in self._components))
        return NotImplemented

    def __neg__(self) -> Vector:
        return Vector(*(-c for c in self._components))

    def __pos__(self) -> Vector:
        return Vector(*self._components)  # Return a fresh copy

    def __abs__(self) -> float:
        # Euclidean magnitude.
        return math.sqrt(sum(c * c for c in self._components))

    # ------------------------------------------------------------------ #
    # Convenience methods (not dunders, but complete the type)             #
    # ------------------------------------------------------------------ #

    def dot(self, other: Vector) -> float:
        self._check_same_dim(other)
        return sum(a * b for a, b in zip(self._components, other._components))

    def normalize(self) -> Vector:
        magnitude = abs(self)
        if magnitude == 0:
            raise ValueError("Cannot normalize the zero vector")
        return self / magnitude


# ------------------------------------------------------------------ #
# Verification block — run with: python vector.py                     #
# ------------------------------------------------------------------ #

if __name__ == "__main__":
    v1 = Vector(1, 2, 3)
    v2 = Vector(4, 5, 6)
    v3 = Vector(1, 2, 3)   # same as v1

    print("=== Representation ===")
    print(repr(v1))        # Vector(1.0, 2.0, 3.0)
    print(str(v1))         # <1.0, 2.0, 3.0>
    print(v1)              # <1.0, 2.0, 3.0>  (print calls __str__)

    print("\n=== Equality and identity ===")
    print(v1 == v3)        # True  (same components)
    print(v1 is v3)        # False (different objects)
    print(v1 == v2)        # False

    print("\n=== Hashing and set membership ===")
    s = {v1, v2, v3}
    print(len(s))          # 2 — v1 and v3 are the same logical value
    print(v1 in s)         # True
    print(Vector(9, 9) in s)  # False

    print("\n=== Dict key ===")
    d = {v1: "origin direction", v2: "another direction"}
    print(d[v3])           # "origin direction" — v3 == v1 so same key

    print("\n=== Container protocol ===")
    print(len(v1))         # 3
    print(v1[0])           # 1.0
    print(v1[1:3])         # Vector(2.0, 3.0)
    print(list(v1))        # [1.0, 2.0, 3.0]
    print(2.0 in v1)       # True

    print("\n=== Arithmetic ===")
    print(v1 + v2)         # <5.0, 7.0, 9.0>
    print(v2 - v1)         # <3.0, 3.0, 3.0>
    print(v1 * 3)          # <3.0, 6.0, 9.0>
    print(3 * v1)          # <3.0, 6.0, 9.0>  (__rmul__)
    print(v2 / 2)          # <2.0, 2.5, 3.0>
    print(-v1)             # <-1.0, -2.0, -3.0>
    print(abs(v1))         # 3.7416... (sqrt(14))

    print("\n=== Dot product and normalize ===")
    print(v1.dot(v2))              # 32.0
    print(v1.normalize())          # unit vector

    print("\n=== Immutability ===")
    try:
        v1.x = 99
    except AttributeError as e:
        print(f"Blocked: {e}")

    print("\n=== Truthiness ===")
    print(bool(v1))                # True
    print(bool(Vector(0, 0, 0)))   # False
```

Run this file and verify every assertion yourself. If any output surprises you, that surprise is exactly what you should dig into before moving on.

---

## Pitfalls

### 1. Defining `__eq__` without `__hash__`

```python
class Bad:
    def __eq__(self, other):
        return self.x == other.x

b = Bad()
b.x = 1
{b}   # TypeError: unhashable type: 'Bad'
```

When you define `__eq__`, Python sets `__hash__ = None` automatically. You must define `__hash__` explicitly on any class you want to use as a dict key or set member.

**Fix:** always define them together. The easy form for immutable types: `hash(tuple_of_defining_fields)`.

---

### 2. `__hash__` that violates the contract

```python
class Broken:
    def __init__(self, x):
        self.x = x
    def __eq__(self, other):
        return self.x == other.x
    def __hash__(self):
        return id(self)   # WRONG: uses identity, not value
```

`Broken(1) == Broken(1)` is `True`, but their hashes differ. A dict lookup `d[Broken(1)]` will fail even if `Broken(1)` was used as a key because the hash puts it in a different bucket.

**Fix:** derive hash from the same fields that determine equality.

---

### 3. Returning `None` instead of `NotImplemented`

```python
def __add__(self, other):
    if isinstance(other, Vector):
        ...
    # Forgot to return NotImplemented — implicitly returns None
```

Returning `None` from a dunder silently produces `None` as the result of the operation. Returning `NotImplemented` tells Python "I don't know how to do this; ask the other operand." Python will then try `other.__radd__(self)`. If you return `None`, that reflected call never happens.

**Fix:** always end binary dunders with `return NotImplemented`, not `return None` and not just falling off the end.

```mermaid
flowchart TD
    A["a + b evaluated"] --> B["Call a.__add__(b)"]
    B --> C{"Returned NotImplemented?"}
    C -->|No| D["Use that result"]
    C -->|Yes| E["Call b.__radd__(a)"]
    E --> F{"Returned NotImplemented?"}
    F -->|No| D
    F -->|Yes| G["Raise TypeError"]
```
*Python's fallback for binary operators: only after both sides decline does the interpreter give up.*

---

### 4. Mutating `self` inside arithmetic dunders

```python
def __add__(self, other):
    self._components = ...   # WRONG: mutates the original
    return self
```

If `Vector` is supposed to be immutable, `v1 + v2` should not change `v1`. Return a new instance every time.

**Fix:** `return Vector(*(a + b for a, b in zip(...)))`.

---

### 5. `__slots__` and inheritance pitfalls

If a parent class doesn't define `__slots__`, its instances have a `__dict__`, and the child's `__slots__` only adds named slots *on top of* the inherited `__dict__`. You don't get the full memory savings.

Also: if you define `__slots__` in a class and a subclass does *not* define `__slots__`, the subclass gets a `__dict__` again and the parent's compact layout is partially wasted.

**Fix:** either all classes in the hierarchy declare `__slots__`, or none do (and you accept the dict overhead). For a leaf value type like `Vector`, inheriting only from `object` (which has no user-visible dict by default when slots are defined) is fine.

---

### 6. Accidentally shadowing `__repr__` with `__str__` only

If you only define `__str__`, the REPL will show the default `<__main__.Vector object at 0x...>` — because the REPL calls `repr()`, not `str()`. `__str__` falls back to `__repr__` if `__str__` is absent, but the reverse is not true.

**Fix:** always define `__repr__`. Define `__str__` only if you want a *different* format for human output.

---

### 7. `__eq__` that crashes on wrong types

```python
def __eq__(self, other):
    return self._components == other._components  # AttributeError if other is a string
```

**Fix:** guard with `isinstance` and return `NotImplemented` for unknown types. Do not raise `TypeError` yourself; returning `NotImplemented` lets Python handle the fallback gracefully.

---

### 8. Forgetting that `@dataclass(frozen=True)` generates a hash based on all fields

`@dataclass(frozen=True)` is excellent for simple value types, but the generated `__hash__` hashes *all* fields. If some fields should not contribute to equality (e.g., a cached computed value), you need to write a custom `__hash__` and set `eq=False` or `unsafe_hash=True`. Know what the decorator generates before relying on it.

---

### 9. `__setattr__` and `__slots__` together — infinite recursion

```python
class Vector:
    __slots__ = ("_components",)

    def __init__(self, *components):
        self._components = tuple(components)   # calls __setattr__ → recursion!

    def __setattr__(self, name, value):
        raise AttributeError("immutable")
```

`self._components = ...` calls `__setattr__`, which raises immediately, so `__init__` can never set anything.

**Fix:** in `__init__`, bypass your override by calling the parent's `__setattr__` directly:

```python
object.__setattr__(self, "_components", tuple(float(c) for c in components))
```

This is exactly what the artifact above does.

---

## Terms used

**Data model**
The specification in the Python language reference describing how the interpreter calls dunder methods when operators and built-in functions are applied to objects. The data model is *the* canonical document for understanding dunders.

**Dunder method** (special method, magic method)
A method whose name is surrounded by double underscores — `__init__`, `__repr__`, etc. Python dispatches operator and built-in function calls to these. "Magic" is a misnomer; they are entirely explicit and inspectable.

**`__repr__`**
The unambiguous string representation. Should ideally be valid Python that reconstructs the object. Called by `repr()` and displayed in the REPL.

**`__str__`**
The human-readable string representation. Called by `print()` and `str()`. Falls back to `__repr__` if not defined.

**`__eq__` / `__hash__` contract**
The invariant that objects comparing equal must have the same hash. Defining `__eq__` without `__hash__` makes a class unhashable. Always define them together for immutable types.

**`NotImplemented`**
A special singleton (not `NotImplementedError`) returned from a binary dunder when the operand type is not supported. Signals Python to try the reflected method on the other operand.

**Reflected operator**
`__radd__`, `__rmul__`, etc. Called on the right-hand operand when the left-hand operand's normal method returns `NotImplemented`. Enables `3 * vector` as well as `vector * 3`.

**`__slots__`**
A class-level declaration that replaces the per-instance `__dict__` with a fixed-size C array of named slots. Reduces memory per instance; prevents dynamic attribute assignment.

**Duck typing**
The Python philosophy that an object's suitability for a role is determined by whether it implements the required methods, not by its inheritance chain.

**Protocol (structural typing)**
An implicit contract defined by a set of method names and signatures. If an object implements the methods, it satisfies the protocol — no inheritance required. `typing.Protocol` makes this explicit for static analysis.

**MRO (Method Resolution Order)**
The linearized list of classes Python searches when looking up an attribute. Computed by the C3 algorithm. Guarantees consistent, deterministic resolution even in multiple-inheritance hierarchies.

**`super()`**
Returns a proxy that starts MRO lookup after the current class. Used in `__init__` and other overrides to cooperatively call parent implementations.

**`@dataclass`**
A class decorator that auto-generates `__init__`, `__repr__`, `__eq__`, and (with `frozen=True`) `__hash__` from field annotations. Does not prevent you from defining additional dunders manually.

**Immutable type**
A type whose instances cannot be changed after creation. Immutability and hashability go together: you can only safely hash something that cannot change, because a mutation could break the hash/equality contract.

---

## Going deeper

**The Python Data Model reference** — The official Python documentation chapter titled "Data Model" (docs.python.org) is the authoritative source. Every dunder is documented there with exact semantics. Read it the way you'd read a language spec.

**`functools.total_ordering`** — If you implement `__eq__` and one comparison operator (e.g., `__lt__`), this decorator fills in the other three (`__le__`, `__gt__`, `__ge__`). Useful for sortable value types. Note: it adds a small indirection cost and can mask errors, so know the trade-off.

**`collections.abc`** — Abstract base classes like `Sequence`, `Mapping`, `MutableSet` document *which dunders* an object must implement to be treated as that container type. Register your class with `Sequence.register(Vector)` and `isinstance(v, Sequence)` returns `True` without inheritance.

**`__class_getitem__` and generics** — When you write `list[int]` in Python 3.9+, Python calls `list.__class_getitem__(int)`. You can implement this on your own class to support generic subscript syntax.

**`typing.Protocol`** — The formal way to name a duck-typing contract and check it statically. Covered in L07. After building `Vector`, you'll find protocols feel obvious: `Protocol` just names the outlet shape you already understand.

**Inheriting from built-in types** — You can subclass `tuple`, `int`, `str`, and `list`. Subclassing `tuple` is a clean way to get immutability and hashing for free while adding your own behavior. The `__new__` method (not `__init__`) is the right hook for immutable built-in subclasses because `tuple.__init__` does nothing useful after the tuple is constructed.

**`dataclasses` module deeply** — Explore `field(default_factory=...)`, `__post_init__`, `InitVar`, and `KW_ONLY`. For L10's packaging work, dataclasses also interact cleanly with `__slots__` via `@dataclass(slots=True)` (Python 3.10+).

---

**Bridge to L06:** Now that your types feel built-in, the next question is: what happens to resources those types acquire — file handles, database connections, locks — when something goes wrong? L06 teaches context managers and the `with` statement: the mechanism by which Python guarantees cleanup and correct commit/rollback semantics even when exceptions interrupt the normal flow. After implementing `__enter__` and `__exit__`, you will see the data model used in anger against real failure scenarios.
