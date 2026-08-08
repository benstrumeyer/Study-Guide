# Interfaces and the Type System
> **Implicit contracts**: Go interfaces are satisfied structurally — if your type has the methods, it implements the interface, no declaration required.

**Tier:** Novice  ·  **Lesson handle:** Design a small interface with two concrete implementations, swap them at a call site without changing the consumer, and explain the nil-interface gotcha with a concrete example.

---

## Intuition

Think about an electrical outlet. A wall outlet does not care whether you plug in a lamp, a phone charger, or a hair dryer. It exposes two (or three) holes of a specific shape. Any device that has a plug of that shape works. The outlet and the device were manufactured independently; they just happen to fit.

Go interfaces work exactly the same way. You define a *shape* — a set of method signatures — and any type that exposes those methods fits the interface automatically. The type does not have to announce "I implement Outlet." It just has to have the right holes.

This is called **structural typing** or **duck typing with compile-time checking**. It is the opposite of Java or C# interfaces, where you must explicitly write `implements` or `: IFoo`. In Go, the relationship is inferred, not declared.

The practical payoff is enormous:

- You can write an interface *after the fact*, against types that already exist (including types from packages you do not control).
- Implementations stay decoupled from the abstraction. A library author never needs to import your interface package.
- Small, focused interfaces compose freely and are easy to satisfy.

The Go standard library's `io.Reader` is the canonical demonstration: one method, `Read(p []byte) (n int, err error)`, and the entire I/O ecosystem — files, network connections, HTTP bodies, in-memory buffers, gzip streams, crypto hashers — slots in without any of those types knowing `io.Reader` exists.

---

## What's actually happening

### The interface value is a two-word struct

Under the hood, an interface value is a pair of pointers:

```
┌──────────────┬────────────────┐
│  *type info  │  *data / value │
└──────────────┴────────────────┘
   (itab)          (concrete value or pointer to it)
```

- The **type word** (often called the *itab* or *type descriptor*) records the dynamic type — the concrete type that was stored in the interface — along with a method dispatch table.
- The **data word** points to the concrete value (or, for small values, may hold the value directly).

Both words must be non-nil for an interface value to be considered non-nil. This is the source of the most infamous Go gotcha, covered in detail in the Pitfalls section.

### Method sets control what satisfies what

Go's specification defines a **method set** for every type:

| Type | Method set |
|---|---|
| `T` (value) | Methods declared with receiver `T` |
| `*T` (pointer) | Methods declared with receiver `T` **and** `*T` |

The rule that trips people: a value of type `T` cannot call methods with pointer receivers through an interface, even if the compiler can usually synthesize the pointer call in ordinary code. The interface enforces the method set strictly.

```go
type Stringer interface {
    String() string
}

type Point struct{ X, Y int }

// Pointer receiver
func (p *Point) String() string {
    return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

var s Stringer = &Point{1, 2}  // OK: *Point has String()
var s2 Stringer = Point{1, 2}  // COMPILE ERROR: Point does not have String()
```

The fix is always the same: either store a pointer in the interface, or change the receiver to a value receiver.

### Interface satisfaction is checked at assignment

The compiler verifies that a concrete type satisfies an interface at the point of assignment (or function call). There is a common idiom to force this check explicitly:

```go
var _ io.Reader = (*MyReader)(nil)
```

This line does nothing at runtime — it assigns a typed nil to a blank identifier. But it fails to compile if `*MyReader` does not implement `io.Reader`. Teams use this as a compile-time guard at the top of an implementation file.

### Type assertions and type switches

You can recover the concrete type from an interface value using a **type assertion**:

```go
var r io.Reader = os.Stdin

// Single-return form — panics if wrong type
f := r.(*os.File)

// Two-return form — safe, never panics
f, ok := r.(*os.File)
if ok {
    // f is *os.File here
}
```

When you need to branch on multiple possible types, use a **type switch**:

```go
func describe(v any) string {
    switch x := v.(type) {
    case int:
        return fmt.Sprintf("integer: %d", x)
    case string:
        return fmt.Sprintf("string: %q", x)
    case fmt.Stringer:
        return fmt.Sprintf("stringer: %s", x.String())
    default:
        return fmt.Sprintf("unknown: %T", x)
    }
}
```

Note: `any` is an alias for `interface{}` introduced in Go 1.18. The two are interchangeable; `any` is preferred in modern code for readability.

### The empty interface

`any` (or `interface{}`) has no methods, so every type satisfies it. It is Go's escape hatch for truly generic containers before generics existed — think `json.Unmarshal(data, &v)` where `v` is `any`.

Use it sparingly. Every time you reach for `any`, you lose type safety. You will need type assertions to get a useful value back, and those can panic. Prefer concrete types or well-defined interfaces.

### Accept interfaces, return structs

This is the single most important design heuristic in idiomatic Go:

- **Accept interfaces**: parameters should be the narrowest interface that satisfies your needs. This makes your function easy to test and easy to call.
- **Return structs** (or concrete pointer types): callers get the full concrete type, with all its methods, and are not forced into an interface they may not want.

Returning an interface hides information and forces callers to work through the abstraction even when they don't need to. It also creates the nil-interface trap. Return the concrete type; let the caller decide whether to widen it to an interface.

---

## The workflow (copy this)

1. **Identify the behavior you want to abstract.** Ask: "What does my consumer *actually* need to do with this dependency?" If it only calls two methods, your interface has two methods — not ten.

2. **Write the interface near the consumer, not the implementation.** In Go, interfaces belong to the package that *uses* them, not the package that implements them. This is the opposite of Java. Define the interface in your package so you control its shape.

3. **Write your first concrete implementation.** Make it the "real" one. Let the compiler tell you if it satisfies the interface at the point of assignment.

4. **Write a second implementation for testing.** This is usually a mock, a stub, or an in-memory fake. Because Go interfaces are implicit, you do not need any framework — just a struct with the required methods.

5. **Swap at the call site, not inside functions.** The function that uses the interface should not know or care which implementation it receives. Wire up the real vs. fake implementation in `main` or a test setup function.

6. **Add the compile-time guard.** For any non-trivial implementation, add `var _ YourInterface = (*YourConcreteType)(nil)` near the top of the implementation file.

7. **Watch for the nil-interface trap.** If your function can return an error or interface that might be nil, return the untyped `nil` literal directly — never return a typed nil stored in a variable of concrete type.

---

## Produce the artifact

The scenario: you are building a notification system. Consumers call `Notify(msg string)`. In production you send an email; in tests you record the messages in memory so you can assert on them.

### Step 1 — define the interface (in the consumer's package)

```go
package notify

// Notifier sends a message to some destination.
// One method: small interface, easy to satisfy.
type Notifier interface {
    Notify(msg string) error
}
```

### Step 2 — first concrete implementation: EmailNotifier

```go
package notify

import (
    "fmt"
    "net/smtp"
)

// EmailNotifier sends notifications via SMTP.
type EmailNotifier struct {
    Addr string // e.g. "smtp.example.com:587"
    From string
    To   string
}

// Compile-time check: *EmailNotifier must satisfy Notifier.
var _ Notifier = (*EmailNotifier)(nil)

func (e *EmailNotifier) Notify(msg string) error {
    body := fmt.Sprintf("Subject: Notification\r\n\r\n%s", msg)
    return smtp.SendMail(e.Addr, nil, e.From, []string{e.To}, []byte(body))
}
```

### Step 3 — second concrete implementation: RecordingNotifier (for tests)

```go
package notify

import "sync"

// RecordingNotifier stores every message it receives.
// It never touches the network and is safe for concurrent test use.
type RecordingNotifier struct {
    mu       sync.Mutex
    Messages []string
}

// Compile-time check.
var _ Notifier = (*RecordingNotifier)(nil)

func (r *RecordingNotifier) Notify(msg string) error {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.Messages = append(r.Messages, msg)
    return nil
}
```

### Step 4 — the consumer: accepts the interface, knows nothing about implementations

```go
package notify

import "fmt"

// AlertService is the consumer. It holds a Notifier, not a concrete type.
type AlertService struct {
    notifier Notifier
}

func NewAlertService(n Notifier) *AlertService {
    return &AlertService{notifier: n}
}

func (a *AlertService) Alert(level, detail string) error {
    msg := fmt.Sprintf("[%s] %s", level, detail)
    return a.notifier.Notify(msg)
}
```

### Step 5 — wiring it up (main and test)

```go
// cmd/server/main.go — production wiring
package main

import "yourmodule/notify"

func main() {
    n := &notify.EmailNotifier{
        Addr: "smtp.example.com:587",
        From: "system@example.com",
        To:   "ops@example.com",
    }
    svc := notify.NewAlertService(n)
    _ = svc.Alert("CRITICAL", "disk usage above 95%")
}
```

```go
// notify/alert_test.go — test wiring: swap without touching AlertService
package notify_test

import (
    "testing"
    "yourmodule/notify"
)

func TestAlert_RecordsMessage(t *testing.T) {
    rec := &notify.RecordingNotifier{}
    svc := notify.NewAlertService(rec)

    if err := svc.Alert("WARN", "high latency"); err != nil {
        t.Fatalf("unexpected error: %v", err)
    }

    if len(rec.Messages) != 1 {
        t.Fatalf("expected 1 message, got %d", len(rec.Messages))
    }
    want := "[WARN] high latency"
    if rec.Messages[0] != want {
        t.Errorf("got %q, want %q", rec.Messages[0], want)
    }
}
```

The consumer (`AlertService`) never changed. You swapped `EmailNotifier` for `RecordingNotifier` entirely from the outside. This is the interface payoff.

### Step 6 — type switch demo

Add a function that inspects what kind of `Notifier` it received and logs accordingly:

```go
func DescribeNotifier(n Notifier) string {
    switch v := n.(type) {
    case *EmailNotifier:
        return fmt.Sprintf("email notifier → %s", v.To)
    case *RecordingNotifier:
        return fmt.Sprintf("recording notifier, %d messages captured", len(v.Messages))
    default:
        return fmt.Sprintf("unknown notifier: %T", v)
    }
}
```

Notice that inside each `case` branch, `v` has the concrete type — no explicit assertion needed.

```mermaid
classDiagram
    class Notifier {
        <<interface>>
        +Notify(msg string) error
    }
    class EmailNotifier {
        +Addr string
        +From string
        +To string
        +Notify(msg string) error
    }
    class RecordingNotifier {
        +Messages []string
        +Notify(msg string) error
    }
    class AlertService {
        -notifier Notifier
        +Alert(level, detail string) error
    }
    Notifier <|.. EmailNotifier
    Notifier <|.. RecordingNotifier
    AlertService --> Notifier
```

*`AlertService` depends only on the `Notifier` shape; neither concrete type ever declares that it implements it.*

---

## Pitfalls

### Pitfall 1: the nil-interface vs nil-pointer trap

This is the single most-reported Go gotcha. Read it carefully.

```go
package main

import "fmt"

type MyError struct{ msg string }

func (e *MyError) Error() string { return e.msg }

// BAD: returns a typed nil
func mightFail(fail bool) error {
    var err *MyError  // typed nil: *MyError(nil)
    if fail {
        err = &MyError{"something went wrong"}
    }
    return err  // DANGER: wraps typed nil in interface
}

func main() {
    err := mightFail(false)
    if err != nil {
        fmt.Println("got error:", err)  // This prints! Bug!
    }
}
```

**Why it prints:** `mightFail` returns `err`, which is a `*MyError` with value `nil`. When this gets stored in the `error` interface, the interface value has:
- type word: `*MyError` (non-nil)
- data word: `nil`

An interface value is only `nil` if *both* words are nil. Because the type word is non-nil, `err != nil` is `true`.

**The fix: return the untyped nil literal directly.**

```go
// GOOD: return untyped nil when there is no error
func mightFail(fail bool) error {
    if fail {
        return &MyError{"something went wrong"}
    }
    return nil  // untyped nil: both interface words become nil
}
```

**The pattern to memorize:** Never store a concrete nil in a variable and then return it through an interface. Always return the `nil` literal directly.

---

### Pitfall 2: pointer receiver vs value receiver satisfaction

```go
type Stringer interface{ String() string }

type Counter struct{ n int }

// Pointer receiver — only *Counter satisfies Stringer
func (c *Counter) String() string { return fmt.Sprintf("%d", c.n) }

var s Stringer = Counter{42}  // COMPILE ERROR
var s2 Stringer = &Counter{42} // OK
```

**The fix:** Use a pointer receiver when the method needs to mutate state or when the struct is large. Otherwise, use a value receiver — it gives you more flexibility because both `T` and `*T` can satisfy an interface defined with value-receiver methods.

The rule of thumb: be consistent within a type. If any method needs a pointer receiver, make them all pointer receivers.

---

### Pitfall 3: fat interfaces

```go
// BAD: huge interface is hard to satisfy and tests need big mocks
type DataStore interface {
    Get(id string) (Record, error)
    Put(r Record) error
    Delete(id string) error
    List(prefix string) ([]Record, error)
    BeginTx() (Tx, error)
    // ... 12 more methods
}
```

If your function only reads data, it only needs `Get`. Declare a narrow interface:

```go
// GOOD: only ask for what you use
type RecordReader interface {
    Get(id string) (Record, error)
}

func processRecord(id string, store RecordReader) error { ... }
```

Tests only need to implement one method. Real implementations satisfy it automatically.

---

### Pitfall 4: ignoring the second return of a type assertion

```go
var v any = "hello"

n := v.(int)  // panics at runtime: interface holds string, not int
```

Always use the two-return form unless you are absolutely certain of the type:

```go
n, ok := v.(int)
if !ok {
    // handle gracefully
}
```

Or use a type switch when you have multiple possibilities.

---

### Pitfall 5: implementing the wrong interface silently

Because satisfaction is implicit, you can satisfy an interface you did not intend to — or *think* you satisfy one and be wrong. The compile-time guard prevents the second case:

```go
var _ io.Writer = (*MyWriter)(nil)
```

If `*MyWriter` is missing the `Write` method or has the wrong signature, this line gives a clear compile error. Put it in the same file as the implementation.

---

### Pitfall 6: interfaces in return types hide concrete capability

```go
// BAD
func NewBuffer() io.Reader { return bytes.NewBuffer(nil) }
// Caller cannot call WriteTo, Reset, or any *bytes.Buffer-specific method.

// GOOD
func NewBuffer() *bytes.Buffer { return bytes.NewBuffer(nil) }
// Caller gets everything; they can widen to io.Reader themselves if needed.
```

The caller can always store a `*bytes.Buffer` in an `io.Reader` variable. They cannot go the other direction without a type assertion.

---

## Terms used

**Interface** — A named set of method signatures. Any type that implements all those methods satisfies the interface, with no explicit declaration.

**Structural typing** — Type compatibility determined by the shape (methods) of a type rather than by explicit inheritance or `implements` declarations.

**Method set** — The complete set of methods callable on a value of a given type. For `T`, this includes only value-receiver methods. For `*T`, it includes both value-receiver and pointer-receiver methods.

**Type assertion** — An expression of the form `x.(T)` that extracts the concrete value of type `T` from an interface value `x`. Panics on failure unless the two-return form is used.

**Type switch** — A `switch` statement using `x.(type)` that branches on the dynamic type of an interface value, binding the concrete value in each case.

**Dynamic type** — The actual concrete type stored inside an interface value at runtime, as opposed to the static interface type visible at compile time.

**Dynamic value** — The actual concrete value stored inside an interface value at runtime.

**Itab** — The internal runtime structure that pairs a concrete type with an interface type, holding type metadata and a method dispatch table.

**Empty interface / any** — `interface{}` (or its alias `any`), the interface with no methods. Every type satisfies it. Use sparingly.

**Nil interface** — An interface value where both the type word and the data word are nil. This is the only kind of interface value that compares equal to `nil`.

**Typed nil** — A nil pointer of a specific concrete type (e.g., `(*MyError)(nil)`). When stored in an interface, it makes the interface non-nil because the type word is set.

**Accept interfaces, return structs** — The idiomatic Go design heuristic: function parameters should be interfaces (for flexibility and testability); return values should be concrete types (to preserve full capability).

**Compile-time satisfaction check** — The idiom `var _ SomeInterface = (*ConcreteType)(nil)` that forces the compiler to verify interface satisfaction without any runtime cost.

**io.Reader / io.Writer** — The canonical one-method interfaces from the standard library that unify all byte-stream sources and sinks in Go's I/O ecosystem.

---

## Going deeper

**Explore next:**

1. **`io.Reader` and `io.Writer` in depth.** Read the `io` package documentation and then trace how `io.Copy`, `bufio.Scanner`, `gzip.NewReader`, and `http.ResponseWriter` all connect through these two interfaces. This single exercise will teach you more about interface design than any abstract reading.

2. **The `fmt.Stringer` and `error` interfaces.** Both are one-method interfaces in the standard library. Understanding how `fmt` detects and calls these dynamically gives you a concrete mental model of runtime dispatch.

3. **`encoding.TextMarshaler` / `encoding.TextUnmarshaler`.** These show how the standard library uses interfaces as extension points for serialization — your custom type can teach `json.Marshal` how to represent itself.

4. **Interface composition.** Go lets you embed interfaces in other interfaces (`io.ReadWriter` embeds both `io.Reader` and `io.Writer`). This is how you build larger contracts from smaller, reusable pieces.

5. **The reflect package.** When you need to inspect types and interface values dynamically at runtime, `reflect` is the tool. It is advanced and requires care, but understanding that it operates on the same two-word interface structure you learned here demystifies it considerably.

**Bridge to the next rung (L05 — Slices, Maps, and Strings Internals):**

You now understand Go's abstraction layer — how types are described and related. The next rung goes one level down: how the most-used composite types (slices and maps) are *actually laid out in memory*, why `append` sometimes shares a backing array and sometimes doesn't, and what a slice header really is. The bug you are most likely to hit in production Go code is a slice aliasing bug, and you need the internal model to understand it.
