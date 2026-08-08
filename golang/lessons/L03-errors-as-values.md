# Errors as Values

> **Errors are just data**: Go treats failures as ordinary returned values, forcing you to confront them at every call site — and rewarding you with a call stack you can actually read.

**Tier:** Novice  ·  **Lesson handle:** Build a function chain that wraps errors with context down the call stack, then write code that uses `errors.Is`/`errors.As` to branch on a specific underlying cause across the wrap chain.

---

## Intuition

Most languages hide failures in a side channel. You call a function, it either returns a value or it throws — and the throw leaps invisibly up the call stack until something catches it. The problem is that this invisibility is a lie: failures are not exceptional. A file that does not exist, a network connection that times out, a record that was not found — these are routine. Making them invisible means you forget to handle them, and when they surface they arrive with no context about what your program was actually trying to do when things went wrong.

Go's designers made a different bet. An error is just a value — a concrete thing you hold in your hand, inspect, pass around, and return. The canonical signature for a Go function that can fail looks like this:

```go
func doSomething(input string) (Result, error)
```

You receive two values. You decide what to do with both. The compiler enforces nothing — you are technically allowed to ignore the error — but the convention is so pervasive that linters flag any ignored error, and every Go programmer you will ever work with will expect you to check.

The mental model that makes this click: **imagine a courier service that always hands you both a package and a delivery note**. The note is either blank ("no problems") or filled in ("the package got wet at the Memphis depot"). You can open the package anyway if you want, but you have a clear record of what went wrong and where. Panics, by contrast, are when the courier van catches fire. That is not a delivery problem you process at the door — it is a genuine emergency that shuts everything down.

---

## What's actually happening

### The error interface

`error` is a built-in interface defined as:

```go
type error interface {
    Error() string
}
```

That is the entire definition. Any type with an `Error() string` method satisfies it. The standard library ships a few concrete implementations, and you will write your own.

The zero value of any interface is `nil`. When a function succeeds it returns `nil` for the error. The canonical check is:

```go
result, err := doSomething(input)
if err != nil {
    // handle it
}
```

This pattern repeats thousands of times in a real Go codebase. It feels verbose to newcomers; experienced Go programmers find it clarifying because every failure is explicit and local.

### errors.New and fmt.Errorf

The two most common ways to create errors:

```go
import "errors"

var ErrNotFound = errors.New("not found")
```

`errors.New` returns a pointer to a small struct whose `Error()` method returns the string you gave it. Each call to `errors.New` creates a distinct value; two calls with the same string are not equal.

`fmt.Errorf` lets you format a message:

```go
return fmt.Errorf("user %d: %w", userID, ErrNotFound)
```

The `%w` verb is the crucial detail. It does not just embed the string of the wrapped error — it wraps the error value itself, preserving it inside the new error so it can be unwrapped later. Using `%v` instead of `%w` gives you the message string but throws away the cause, breaking the unwrap chain.

### Sentinel errors

A sentinel error is a package-level variable that callers compare against:

```go
var ErrNotFound = errors.New("not found")
var ErrPermission = errors.New("permission denied")
```

Callers check them by identity, not by string. You never compare `err.Error() == "not found"` — that is brittle because the string can change. You compare with `errors.Is`.

### Wrapping and the unwrap chain

When you wrap with `%w`, `fmt.Errorf` returns a value whose `Unwrap() error` method returns the wrapped error. `errors.Is` and `errors.As` traverse this chain recursively.

```
loadUser error
  └─ wrapped: queryDB error
       └─ wrapped: ErrNotFound  ← the sentinel lives here
```

`errors.Is(loadUser_err, ErrNotFound)` returns `true` even though the sentinel is three layers deep.

### errors.Is vs errors.As

`errors.Is(err, target)` answers: "is the target value anywhere in the unwrap chain?" It uses `==` for comparison by default, but a type can define its own `Is(target error) bool` method to customize matching.

`errors.As(err, &target)` answers: "is there a value of target's concrete type anywhere in the chain?" It finds the first matching value and copies it into `target`. This is how you get the concrete struct out so you can read its fields.

```go
var notFound *NotFoundError
if errors.As(err, &notFound) {
    fmt.Println("missing ID:", notFound.ID)
}
```

### Custom error types

When a string is not enough — when you need to carry structured data — you define a struct:

```go
type NotFoundError struct {
    Resource string
    ID       int64
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with id %d not found", e.Resource, e.ID)
}
```

Return it as a pointer: `return nil, &NotFoundError{Resource: "user", ID: id}`. The pointer receiver is important for `errors.As` to match correctly (see Pitfalls).

### defer, panic, and recover

`defer` schedules a function call to run when the surrounding function returns, regardless of how it returns — normally, by returning an error, or via a panic. It is primarily used for cleanup:

```go
f, err := os.Open(path)
if err != nil {
    return err
}
defer f.Close()
```

`panic` unwinds the call stack, running deferred functions as it goes, until either the goroutine terminates (crashing the program) or a `recover()` call inside a deferred function catches it. `recover` returns the value passed to `panic` and halts the unwinding.

```go
func safeDiv(a, b int) (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered from panic: %v", r)
        }
    }()
    return a / b, nil
}
```

**When is panic appropriate?** Almost never for library code. The Go standard library uses panic internally in a few places — notably the `encoding/json` and `text/template` packages use it as an internal flow-control device that is always recovered before returning to the caller. Appropriate uses:

- A programming error that cannot be expressed as a return value (e.g., calling a function with a nil argument that is documented as required)
- Initialization-time failures in `init()` or `main()` that make the program nonsensical to run
- Test helpers (`t.Fatal` is the usual tool, but sometimes a helper panics to avoid threading `t` everywhere)

Panic is **not** appropriate for I/O errors, network errors, user input errors, or anything a caller might reasonably expect to handle.

---

## The workflow (copy this)

1. **Return `error` as the last return value** from any function that can fail. If it cannot fail, do not add an error return.

2. **Check every error immediately** at the call site. Do not stash it in a variable and check it later.

3. **Wrap with context as you go up the stack.** Each layer adds what it knows:
   ```go
   return fmt.Errorf("loadUser %d: %w", id, err)
   ```
   Good wrapping message: the operation name + the key parameter. Bad wrapping message: `"error: %w"` (adds nothing) or `"failed to load user: %w"` (verbose, pick one style and keep it).

4. **Use `%w`, not `%v`**, whenever you want callers to be able to inspect the cause.

5. **Define sentinel errors** for conditions callers might need to branch on:
   ```go
   var ErrNotFound = errors.New("not found")
   ```

6. **Define custom error types** when you need to carry structured data alongside the message.

7. **Use `errors.Is`** to branch on sentinel errors. **Use `errors.As`** to extract a custom error type.

8. **Use `defer` for cleanup**, not for error transformation (with rare exceptions).

9. **Reserve `panic`** for bugs (invalid state that should not exist) and startup failures, never for expected runtime failures.

---

## Produce the artifact

Build this three-layer call chain. Each layer wraps the error from the layer below it. The top-level caller uses `errors.Is` and `errors.As` to inspect the cause.

```go
package main

import (
	"errors"
	"fmt"
)

// --- Sentinel and custom error types ---

// ErrNotFound is the sentinel callers check with errors.Is.
var ErrNotFound = errors.New("not found")

// RecordError carries structured information about which record was missing.
type RecordError struct {
	Table string
	ID    int64
}

func (e *RecordError) Error() string {
	return fmt.Sprintf("record missing: table=%s id=%d", e.Table, e.ID)
}

// Unwrap lets errors.Is/As traverse through RecordError to its cause.
// Only needed if RecordError wraps another error; here it is the root,
// so we omit Unwrap — but we make it satisfy the sentinel via Is.
func (e *RecordError) Is(target error) bool {
	return target == ErrNotFound
}

// --- Layer 1: lowest level — database query ---

func queryDB(table string, id int64) (string, error) {
	// Simulate a missing record.
	if id == 0 {
		return "", &RecordError{Table: table, ID: id}
	}
	return fmt.Sprintf("row from %s/%d", table, id), nil
}

// --- Layer 2: mid level — repository ---

func fetchUser(id int64) (string, error) {
	row, err := queryDB("users", id)
	if err != nil {
		// Wrap with context: what were we trying to do?
		return "", fmt.Errorf("fetchUser %d: %w", id, err)
	}
	return row, nil
}

// --- Layer 3: top of the domain layer --- 

func loadProfile(id int64) (string, error) {
	user, err := fetchUser(id)
	if err != nil {
		// Wrap again: one more layer of context.
		return "", fmt.Errorf("loadProfile: %w", err)
	}
	return "profile for " + user, nil
}

// --- Caller: inspect the wrapped chain ---

func main() {
	_, err := loadProfile(0) // 0 triggers the missing-record path
	if err == nil {
		fmt.Println("no error, done")
		return
	}

	// Print the full wrapped message — all three layers visible.
	fmt.Println("full error:", err)

	// Branch on the sentinel — works even though it is three levels deep.
	if errors.Is(err, ErrNotFound) {
		fmt.Println("-> handled: record not found, returning 404")
	}

	// Extract the concrete type to read structured fields.
	var re *RecordError
	if errors.As(err, &re) {
		fmt.Printf("-> detail: table=%s id=%d\n", re.Table, re.ID)
	}
}
```

```mermaid
sequenceDiagram
    participant Main
    participant loadProfile
    participant fetchUser
    participant queryDB
    Main->>loadProfile: call loadProfile(0)
    loadProfile->>fetchUser: call fetchUser(0)
    fetchUser->>queryDB: call queryDB("users", 0)
    queryDB-->>fetchUser: return RecordError, table=users id=0
    fetchUser-->>loadProfile: return wrapped error, fetchUser 0 record missing
    loadProfile-->>Main: return wrapped error, loadProfile fetchUser 0 record missing
    Main->>Main: errors.Is and errors.As walk the chain
```

*Each layer wraps the error returned by the one below it, so the sentinel and the custom type are still reachable three calls up.*

**Expected output:**

```
full error: loadProfile: fetchUser 0: record missing: table=users id=0
-> handled: record not found, returning 404
-> detail: table=users id=0
```

Read the first line carefully. It is a breadcrumb trail assembled from the bottom up: the root cause at the right, the outermost context at the left. That is the entire goal of error wrapping.

### Extension exercises

1. Add a fourth layer — an HTTP handler that calls `loadProfile` — and wrap the error again. Confirm `errors.Is` still works across four layers.
2. Change the `queryDB` call to use `fmt.Errorf("db: %w", &RecordError{...})` so `RecordError` is itself wrapped. Remove the custom `Is` method and verify `errors.As` still finds `RecordError`.
3. Write a `safeLoadProfile` that uses `defer` + `recover` to catch any panic and return it as an error. Trigger the panic by adding a nil-pointer dereference inside `queryDB` behind a flag.

---

## Pitfalls

### Pitfall 1: using `%v` instead of `%w`

```go
// WRONG — breaks the unwrap chain
return fmt.Errorf("fetchUser %d: %v", id, err)

// RIGHT
return fmt.Errorf("fetchUser %d: %w", id, err)
```

With `%v` you get the error message in the string, but `errors.Is` and `errors.As` cannot see through it. The cause is gone.

### Pitfall 2: returning a typed nil

This is one of the most common Go bugs. Suppose you have:

```go
func mayFail() error {
	var e *MyError = nil
	if someCondition {
		return e // BUG
	}
	return nil
}
```

The caller checks `err != nil` and gets `true`, even though `e` is nil. Why? Because the `error` interface holds two words: a type pointer and a value pointer. When you return the typed nil `e`, the interface value has a non-nil type pointer (`*MyError`) and a nil value pointer. The interface itself is not nil.

**Fix:** never return a typed nil as an error. If you have a concrete error variable, only return it when it is actually set. The safe pattern:

```go
func mayFail() error {
	if someCondition {
		return &MyError{...}
	}
	return nil // always return the untyped nil directly
}
```

### Pitfall 3: errors.As needs a pointer to a pointer

```go
var re RecordError   // WRONG — not a pointer
errors.As(err, &re) // will not match *RecordError
```

If your error type uses a pointer receiver (as it should), `errors.As` needs `**RecordError`:

```go
var re *RecordError  // pointer
errors.As(err, &re) // &re is **RecordError — correct
```

### Pitfall 4: panicking for expected errors

```go
// WRONG — the caller has no way to handle this
func parseConfig(path string) Config {
	data, err := os.ReadFile(path)
	if err != nil {
		panic(err) // forces every caller to recover or crash
	}
	...
}

// RIGHT
func parseConfig(path string) (Config, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return Config{}, fmt.Errorf("parseConfig %s: %w", path, err)
	}
	...
}
```

### Pitfall 5: sentinel errors in internal packages

If you define `ErrNotFound` in an internal package and then wrap it with `%w` in your public API, callers outside your module can check for it using `errors.Is` — but only if they import your package. Do not define sentinels in `internal/` if callers need to compare against them from outside. Put shared sentinels in a package your callers can import.

### Pitfall 6: wrapping too aggressively or not at all

Two failure modes:

- **Under-wrapping:** you return `err` bare from every layer. The error message says `"not found"` with no context. Where? Doing what?
- **Over-wrapping:** every layer wraps with a redundant prefix and the message becomes `"service: usecase: repository: db: record missing"` where every word is obvious from the package names.

A good rule: wrap with the operation name and the key input parameter at each layer where the caller genuinely adds context. Skip the wrap at trivially thin adapter layers.

### Pitfall 7: recovering from panics in goroutines

`recover` only works in the goroutine where `panic` happened. If you launch a goroutine and it panics without its own `recover`, the entire program crashes — your outer `defer recover` cannot catch it.

```go
go func() {
	defer func() {
		if r := recover(); r != nil {
			log.Printf("goroutine panicked: %v", r)
		}
	}()
	riskyWork()
}()
```

Every goroutine that can panic must carry its own recovery.

---

## Terms used

**error interface** — the built-in two-method interface `{ Error() string }` that all Go errors satisfy. The zero value is `nil`, which signals success.

**sentinel error** — a package-level `var` created with `errors.New` that callers compare against using `errors.Is`. Identity-based, not string-based.

**wrapping** — storing one error inside another using `fmt.Errorf("...: %w", err)`, creating a chain that preserves the original cause while adding context.

**`%w` verb** — the `fmt.Errorf` format verb that wraps an error value (preserving it for `Unwrap`) rather than just formatting its string.

**`errors.Is(err, target)`** — traverses the unwrap chain checking whether any error in the chain equals `target`. Supports custom `Is` methods.

**`errors.As(err, &target)`** — traverses the unwrap chain looking for the first error assignable to `target`'s type, then copies it into `target`.

**`Unwrap() error`** — the optional method a custom error type implements to expose its wrapped cause. `errors.Is` and `errors.As` call this to walk the chain.

**custom error type** — a struct with an `Error() string` method, used when a failure needs to carry structured data beyond a message string.

**defer** — a statement that schedules a function call to execute when the surrounding function returns, used primarily for cleanup (close, unlock, flush).

**panic** — a runtime signal that unwinds the call stack, running deferred functions along the way. Appropriate for programming bugs and initialization failures; not for expected runtime failures.

**recover** — a built-in called inside a deferred function that catches a panic and returns the value passed to `panic`, stopping the unwind. Effective only in the goroutine that panicked.

**typed nil** — a nil pointer stored in an interface variable. The interface is not `nil` because it holds a non-nil type descriptor, which causes the notorious `err != nil` false-positive bug.

---

## Going deeper

**Rung 4 preview — Interfaces and the Type System.** This rung used `errors.Is` and `errors.As` as black boxes. Rung 4 opens the box: what does it mean for a value to satisfy an interface implicitly? How does Go dispatch a method call on an interface value? What is the typed-nil-in-interface trap at a mechanical level, and why does it appear here in error handling as well as everywhere else? Understanding method sets and interface mechanics will also explain why `errors.As` needs a pointer-to-pointer, a thing that now works but perhaps still feels like magic.

Topics to explore before moving on:

- Read the `errors` package source — it is short and teaches the pattern immediately. Look at how `errors.Is` is implemented: it is a loop, not recursion, though recursion would work too.
- Read the Go blog post "Error handling and Go" (go.dev/blog/error-handling-and-go) for the authoritative first-person account of the design intent.
- Read "Working with Errors in Go 1.13" (go.dev/blog/go1.13-errors) for the motivation behind `%w`, `errors.Is`, and `errors.As` — they were added in Go 1.13, and the blog post explains exactly what problem they solved and what you had to do before them.
- Look at `github.com/pkg/errors` to understand the historical alternative: a library that added stack traces to errors. Go 1.13 absorbed the wrapping concept into the standard library; the stack-trace debate continues and is worth understanding.
- Practice: take any function you have written in a previous exercise, add a realistic failure mode, and propagate the error up through at least two callers with proper wrapping. Then write a test that triggers the failure and uses `errors.Is` to assert on the cause.
