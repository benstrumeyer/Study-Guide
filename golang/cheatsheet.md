# Go Cheatsheet

## The one screen

```go
// types & zero values
var i int        // 0
var f float64     // 0.0
var s string      // ""
var b bool         // false
var p *int          // nil
var sl []int          // nil (len 0, cap 0, safe to range/append)
var m map[string]int   // nil (read-safe, panics on write)
x := 5             // := infers type, only inside a function

// arrays vs slices
a := [3]int{1, 2, 3}         // fixed size, value type — copied on assign/pass
sl2 := []int{1, 2, 3}        // slice: header{ptr, len, cap} over a backing array
sl3 := sl2[1:3]              // shares backing array with sl2 — aliasing!
sl3 = append(sl3, 99)        // may overwrite sl2's tail if cap allows — the trap
cp := make([]int, len(sl2)); copy(cp, sl2)   // safe independent copy

// structs & embedding
type Animal struct{ Name string }
func (a Animal) Speak() string { return a.Name + " makes a sound" }
type Dog struct { Animal; Breed string }   // embedding: Dog gets Speak() promoted
d := Dog{Animal{"Rex"}, "Lab"}

// methods: pointer vs value receiver
func (a *Animal) Rename(n string) { a.Name = n }  // mutates — needs pointer receiver
func (a Animal) String() string { return a.Name } // read-only — value receiver ok

// interfaces — implicit satisfaction, no "implements" keyword
type Speaker interface{ Speak() string }
var s2 Speaker = d   // Dog satisfies Speaker because it has Speak()

// errors
if err != nil { return fmt.Errorf("doing thing: %w", err) }  // wrap
var pathErr *fs.PathError
if errors.As(err, &pathErr) { ... }
if errors.Is(err, io.EOF) { ... }

// defer / panic / recover
func safe() (err error) {
    defer func() { if r := recover(); r != nil { err = fmt.Errorf("recovered: %v", r) } }()
    panic("boom")
}

// goroutines & channels
ch := make(chan int)       // unbuffered — send blocks until received
bch := make(chan int, 3)   // buffered — send blocks only when full
go func() { ch <- 1 }()
select {
case v := <-ch: fmt.Println(v)
case <-time.After(time.Second): fmt.Println("timeout")
}
close(ch)                  // only the sender closes; v, ok := <-ch

// generics
func Map[T, U any](xs []T, f func(T) U) []U {
    out := make([]U, len(xs))
    for i, x := range xs { out[i] = f(x) }
    return out
}
```

**Three answers that separate senior from junior:** slicing shares memory with the original array — `append` on a sub-slice can silently corrupt data the caller still holds; a nil pointer wrapped in an interface is a non-nil interface (`err != nil` can be true even though the pointer is nil), so return `nil` directly, not a typed nil; and unbuffered channels are a synchronization point, not a queue — a send blocks until *something* receives, and forgetting that is the #1 source of goroutine deadlocks.

---

*Full reference below.*

## Types & zero values

| Type | Zero value |
|---|---|
| numeric (`int`, `float64`, ...) | `0` / `0.0` |
| `bool` | `false` |
| `string` | `""` |
| pointer, func, interface, chan | `nil` |
| slice | `nil` (len 0, cap 0) |
| map | `nil` (readable, panics on write) |
| struct | zero value of every field |

```go
var x int          // declared, zero value
x := 5              // declared + initialized, type inferred
const Pi = 3.14159  // compile-time constant
```

## Arrays vs slices

```go
var arr [3]int              // array: fixed size is part of the TYPE
arr2 := arr                 // copies the whole array (value semantics)

sl := []int{1, 2, 3}        // slice: {pointer, length, capacity}
sl2 := sl                   // copies the header, NOT the backing array
sl2[0] = 99                 // sl[0] is also 99 — same backing array

sub := sl[1:2]               // len 1, cap 2 (shares sl's backing array)
sub = append(sub, 100)       // fits in cap → overwrites sl[2]!
grown := append(sl, 1, 2, 3) // exceeds cap → new backing array, no longer aliased
```

**The aliasing trap:** `append` only allocates a new array when capacity is exceeded. Reslicing (`s[a:b]`) never copies — mutating the result can mutate the original. `copy(dst, src)` is the escape hatch.

## Maps

```go
m := map[string]int{"a": 1}
m["b"] = 2
v, ok := m["c"]         // ok == false, v == zero value — the safe lookup pattern
delete(m, "a")
for k, v := range m {}  // iteration order is randomized on purpose
len(m)
```

A nil map can be read (returns zero value) but panics on write. Always `make(map[K]V)` or use a literal before writing.

## Structs & embedding

```go
type Point struct { X, Y int }
p := Point{X: 1, Y: 2}
p2 := p                       // struct is a value type — copied on assign

type Base struct{ ID int }
func (b Base) Describe() string { return fmt.Sprintf("id=%d", b.ID) }
type User struct {
    Base            // embedded — anonymous field, methods & fields promoted
    Name string
}
u := User{Base{1}, "Ben"}
u.ID              // promoted field
u.Describe()      // promoted method
```

Embedding is composition, not inheritance — there's no dynamic dispatch through the embedded type.

## Methods: pointer vs value receivers

```go
type Counter struct{ n int }
func (c Counter) Value() int   { return c.n }   // value receiver: gets a copy
func (c *Counter) Inc()        { c.n++ }         // pointer receiver: mutates original

c := Counter{}
c.Inc()          // Go auto-takes &c since c is addressable
c.Value()        // works on either receiver type
```

Rule of thumb: if any method needs a pointer receiver (to mutate, or the struct is large), make **all** methods pointer receivers for consistency.

## Interfaces

```go
type Writer interface { Write(p []byte) (n int, err error) }
type Reader interface { Read(p []byte) (n int, err error) }
type ReadWriter interface { Reader; Writer }   // composition

// implicit satisfaction — no "implements" keyword, no declaration required
type MyBuf struct{}
func (b MyBuf) Write(p []byte) (int, error) { return len(p), nil }
var w Writer = MyBuf{}   // satisfies Writer automatically

var any interface{} = 5         // interface{} / any (Go 1.18+) — the empty interface
switch v := any.(type) {        // type switch
case int:    fmt.Println("int", v)
case string: fmt.Println("string", v)
default:     fmt.Println("other")
}
v, ok := any.(int)              // type assertion, safe form
```

## Errors

```go
var ErrNotFound = errors.New("not found")           // sentinel error
type ValidationError struct{ Field string }         // custom error type
func (e *ValidationError) Error() string { return "invalid: " + e.Field }

err := fmt.Errorf("loading config: %w", ErrNotFound) // %w wraps, preserves chain
errors.Is(err, ErrNotFound)                          // true — walks the chain
var ve *ValidationError
errors.As(err, &ve)                                  // true if any error in chain is *ValidationError
errors.Unwrap(err)                                   // one level up the chain
```

## defer, panic, recover

```go
func f() {
    defer fmt.Println("1")   // LIFO order — runs last
    defer fmt.Println("2")   // runs first, of the two defers
    // ... "2" then "1" printed on return
}

func g() (result int) {
    defer func() { result++ }()  // defers can modify named return values
    return 5                      // returns 6
}

func safe() (err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    panic("boom")
}
```

`recover()` only has effect when called directly inside a deferred function. A panic that crosses a goroutine boundary without recovery crashes the whole program.

## Goroutines

```go
go doWork()                      // starts, doesn't block, no way to get a return value directly
go func(x int) { fmt.Println(x) }(42)   // pass loop vars as args, don't capture

var wg sync.WaitGroup
for _, item := range items {
    wg.Add(1)
    go func(it Item) {
        defer wg.Done()
        process(it)
    }(item)                       // pre-Go-1.22: must pass item explicitly
}
wg.Wait()
```

## Channels

```go
ch := make(chan int)        // unbuffered: send blocks until a receiver is ready
bch := make(chan int, 5)    // buffered: send blocks only once the buffer is full

ch <- 1        // send
v := <-ch      // receive (blocks until a value is available)
v, ok := <-ch  // ok == false once the channel is closed AND drained

close(ch)      // only the SENDER closes a channel; sending on a closed channel panics
for v := range ch {} // ranges until the channel is closed

select {
case v := <-ch1:
case ch2 <- 5:
case <-time.After(2 * time.Second):   // timeout branch
default:                              // non-blocking select
}
```

Directional channel types in signatures: `func producer(out chan<- int)`, `func consumer(in <-chan int)`.

## sync primitives

```go
var mu sync.Mutex
mu.Lock(); defer mu.Unlock()

var rw sync.RWMutex
rw.RLock(); defer rw.RUnlock()   // many readers OR one writer

var once sync.Once
once.Do(func() { /* runs exactly once */ })

var wg sync.WaitGroup
wg.Add(1); go func() { defer wg.Done() }(); wg.Wait()

var val atomic.Int64
val.Add(1)                        // lock-free counter
```

## context

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()

func doWork(ctx context.Context) error {
    select {
    case <-ctx.Done():
        return ctx.Err()          // context.Canceled or context.DeadlineExceeded
    case result := <-work():
        return nil
    }
}

ctx = context.WithValue(ctx, key, "value")  // request-scoped values only, not optional params
```

First parameter by convention, named `ctx`, never stored in a struct.

## Generics

```go
func Map[T, U any](xs []T, f func(T) U) []U {
    out := make([]U, len(xs))
    for i, x := range xs { out[i] = f(x) }
    return out
}

type Number interface { ~int | ~int64 | ~float64 }   // ~ allows underlying-type matches
func Sum[T Number](xs []T) T {
    var total T
    for _, x := range xs { total += x }
    return total
}

type Stack[T any] struct { items []T }
func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }
```

`comparable` is a built-in constraint for `==`/`!=` and map keys.

## Gotchas

- **Loop variable capture (pre-1.22):** in Go < 1.22, `for _, v := range xs { go func(){ use(v) }() }` captures one shared variable — all goroutines may see the last value. Fix: `v := v` inside the loop, or pass as an arg. **Go 1.22+ fixes this** — each iteration gets a fresh variable.
- **Nil interface vs nil pointer:** a `*MyError` that is nil, assigned to an `error` interface, makes the interface non-nil (it has a type, just a nil value). `func f() error { var p *MyError; return p }` returns a non-nil error. Return `nil` literally, not a nil-valued typed variable.
- **Slice aliasing:** reslicing shares the backing array; `append` may or may not allocate depending on capacity. Never assume a sub-slice is independent — `copy()` explicitly when you need isolation.
- **Unbuffered channel deadlock:** `ch := make(chan int); ch <- 1` on the main goroutine with no receiver deadlocks forever (`fatal error: all goroutines are asleep`). A send and its matching receive must be on different goroutines, or the channel must be buffered enough to absorb it.
- **`range` over a slice copies each element** — mutating the loop variable doesn't mutate the slice; index into the slice (`xs[i].Field = ...`) instead.
- **Closing a channel twice, or sending on a closed channel, panics.** Only the sender should close, and only once.
- **Struct comparison (`==`) works only if all fields are comparable** (no slices, maps, or funcs) — otherwise it's a compile error.
