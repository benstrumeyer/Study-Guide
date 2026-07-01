# Generics, the Standard Library, and Modules
> **Type-safe reuse**: Write abstractions that work across many types without sacrificing compile-time safety or reaching for `interface{}`.

**Tier:** Expert  ·  **Lesson handle:** Write a small generic, type-safe utility (a typed set) with an appropriate constraint, publish it as a versioned module with a clean `go.mod`, and explain why a generic API was the right call over `interface{}` here.

---

## Intuition

Before Go 1.18, if you wanted a function that worked on "any slice of things," you had two options, and both were uncomfortable.

**Option A — copy-paste.** Write `SumInts`, `SumFloat64s`, `SumInt32s`. They are identical except for the type name. Now you have three functions to maintain forever.

**Option B — reach for `interface{}`** (or `any`, its alias). Write one function that accepts `[]any`, stuff your concrete values in, do the operation, and type-assert the results back out. The compiler stops helping you the moment the values enter that function. A typo that puts a string into your numeric slice compiles fine and explodes at runtime.

Generics — called *type parameters* in Go's spec — give you **Option C**: write the function once, parameterize over the type, and let the compiler instantiate a concrete, type-safe version for each call site. No copies, no runtime assertions, no surprise panics.

The mental model that sticks best: **a type parameter is a placeholder that the compiler fills in at compile time.** Think of it like a function parameter, but instead of holding a value, it holds a *type*. When you write `func Map[T, U any](s []T, f func(T) U) []U`, you are saying: "Give me a slice of T-things and a function that turns a T into a U, and I will give you a slice of U-things — whatever T and U turn out to be."

The other half of the intuition is *constraints*. A naked type parameter `T` is almost useless — you cannot call any methods on it, you cannot compare it with `==`, you cannot order it with `<`. Constraints are interfaces that declare what operations a type parameter must support. The standard library ships a small `constraints` package (and `cmp`, `slices`, `maps` packages) with pre-built constraints. You can write your own by embedding types or methods into an interface used as a constraint.

---

## What's Actually Happening

### Type parameters and instantiation

A generic function or type has a *type parameter list* in square brackets, immediately after the name:

```go
func Filter[T any](s []T, keep func(T) bool) []T { ... }
```

`T` is the type parameter. `any` is its constraint (the loosest possible — every type satisfies it). At a call site, the compiler *instantiates* the generic: it substitutes the concrete type for `T` and type-checks the resulting code as though you had written a concrete function. If the substitution violates the constraint, you get a compile error — not a runtime panic.

Instantiation can be explicit:

```go
Filter[int](nums, func(n int) bool { return n > 0 })
```

Or implicit via *type inference*, which the compiler performs by looking at the concrete argument types:

```go
Filter(nums, func(n int) bool { return n > 0 }) // inferred T=int
```

Type inference works in the vast majority of practical cases. Explicit instantiation is mainly useful when inference is ambiguous or for documentation clarity.

### Constraints are interfaces

A constraint is just an interface, but it may contain *type elements* — sets of concrete types — in addition to (or instead of) method requirements. The syntax uses `~` for underlying types:

```go
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
    ~float32 | ~float64 |
    ~string
}
```

This says: "T must have an underlying type that is one of these." The `~` prefix means "including any named type whose underlying type is X," so a custom `type Celsius float64` satisfies `~float64`.

The two built-in constraint shortcuts:
- `any` — every type satisfies it (equivalent to `interface{}`).
- `comparable` — every type that supports `==` and `!=`. Used as the key constraint for maps.

The `golang.org/x/exp/constraints` package (and increasingly the standard library's `cmp` package, added in Go 1.21) provides `Ordered`, `Integer`, `Float`, `Signed`, `Unsigned`, and `Complex`. Check current docs for what has graduated into stdlib vs. still living in `x/exp`.

### Generic types (not just functions)

You can parameterize types too, not just functions. This is how you build data structures:

```go
type Set[T comparable] struct {
    m map[T]struct{}
}

func NewSet[T comparable]() *Set[T] {
    return &Set[T]{m: make(map[T]struct{})}
}

func (s *Set[T]) Add(v T) { s.m[v] = struct{}{} }
func (s *Set[T]) Contains(v T) bool { _, ok := s.m[v]; return ok }
func (s *Set[T]) Len() int { return len(s.m) }
```

Notice: methods on a generic type do *not* re-declare the type parameter in square brackets after the method name — they just use `[T]` in the receiver type. This is a common source of confusion for people coming from other generic systems.

### The standard library's generic packages (Go 1.21+)

Go 1.21 graduated several important generic-aware packages into the standard library:

**`slices`** — type-safe slice operations: `slices.Sort`, `slices.Contains`, `slices.Index`, `slices.Compact`, `slices.Map` (added later), etc. These replace the old `sort.Slice` + `sort.Search` pattern for most use cases.

**`maps`** — `maps.Keys`, `maps.Values`, `maps.Clone`, `maps.Copy`, `maps.Equal`, etc.

**`cmp`** — `cmp.Compare` and the `cmp.Ordered` constraint. Also provides `cmp.Or` for nil-coalescing.

Before these packages existed, every Go codebase had its own `util/sliceutil` package full of the same helpers. Using stdlib generics eliminates that duplication.

### The module system

A Go *module* is the unit of versioning and dependency management. Every module has a `go.mod` file at its root that declares:

```
module github.com/yourname/yourmod

go 1.22

require (
    golang.org/x/exp v0.0.0-...  // pseudoversion for non-tagged dep
    github.com/some/lib v1.3.2
)
```

The companion `go.sum` file records the cryptographic hashes of every dependency tree. **Never edit `go.sum` by hand.** The toolchain maintains it.

**Semantic import versioning (SIV):** When a module releases a v2 or higher, the module path itself changes — `github.com/foo/bar/v2`. This is intentional: v1 and v2 can coexist in the same binary because their import paths are different. It's the solution to diamond dependency problems where two libraries need different major versions of the same upstream.

**Minimal version selection (MVS):** Go's dependency resolver does *not* fetch the newest compatible version; it fetches the *minimum* version that satisfies all `require` directives. This makes builds reproducible without a lock file (the `go.sum` hash file handles integrity, not pinning). Adding a new dependency never silently upgrades an existing one.

**`go.sum` and reproducibility:** `go mod download` fetches dependencies and validates their hashes against `go.sum`. CI that runs `go mod verify` or simply `go build` with the module cache populated will fail loudly if any dependency is tampered with.

**Vendoring:** `go mod vendor` copies all dependencies into a `vendor/` directory. Build with `go build -mod=vendor`. This is useful for environments that cannot reach the internet (air-gapped CI, Docker builds where you want the layer to be immutable). The tradeoff: the repo is larger and you must remember to re-vendor after updating deps.

**Workspaces (`go.work`):** When you have several related modules on disk that you want to develop simultaneously — say, a library and an application that uses it — `go work init` creates a `go.work` file that makes the toolchain use the local copies instead of the network-fetched ones. Workspaces are a development-time tool only; never commit `go.work` to a shared repository unless you intentionally want that behavior.

---

## High-leverage standard library tour

This rung is also about navigating the standard library fluently. Here is the short list of packages that appear in nearly every production Go program and what you must know about each.

### `io` and `bufio`

`io.Reader` and `io.Writer` are Go's most important interfaces. Everything that reads or writes bytes implements one or both. The power: every algorithm that works on `io.Reader` works on a file, an HTTP response body, an in-memory buffer, a gzip stream, a TLS connection — without any changes.

`bufio.Scanner` and `bufio.Reader` add buffering and line-oriented reading. The canonical pattern for reading a file line by line:

```go
scanner := bufio.NewScanner(f)
for scanner.Scan() {
    line := scanner.Text()
    // ...
}
if err := scanner.Err(); err != nil {
    return err
}
```

Don't use `ioutil.ReadFile` for large files — it loads everything into memory. Stream with `bufio.Scanner`.

### `context`

You already know `context` from L07. At the expert level, note: almost every `net/http`, `database/sql`, and gRPC call accepts a `context.Context` as its first argument. Passing the correct context — one that will be cancelled when the caller no longer needs the result — is the primary mechanism for propagating cancellation and deadlines across service boundaries.

Key discipline: **never store a context in a struct.** Pass it as the first argument of every function that does I/O or significant work. The linter `staticcheck` and `go vet` will warn on common violations.

### `encoding/json`

`json.Marshal` and `json.Unmarshal` use struct tags to map Go field names to JSON keys:

```go
type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
}
```

`omitempty` skips the field when it holds its zero value. Use `json:"-"` to exclude a field entirely.

For large payloads or streaming, prefer `json.NewDecoder(r).Decode(&v)` and `json.NewEncoder(w).Encode(v)` — they avoid materializing the entire JSON string in memory.

Expert-level gotcha: `interface{}` (or `any`) fields decoded from JSON become `map[string]interface{}` for objects, `[]interface{}` for arrays, `float64` for numbers, regardless of what you intended. If you need control, decode into a concrete struct or use `json.RawMessage` to defer decoding.

### `net/http`

The server side:

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", getUser) // pattern routing added in Go 1.22
srv := &http.Server{
    Addr:         ":8080",
    Handler:      mux,
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
log.Fatal(srv.ListenAndServe())
```

Always set timeouts on `http.Server`. The default has none, which means a slow client can hold a goroutine open indefinitely.

The client side: avoid `http.DefaultClient` in production — it has no timeouts either. Create a custom `http.Client` with `Timeout` set and reuse it (it is safe for concurrent use).

### `time`

`time.Duration` is a `int64` counting nanoseconds. Never do arithmetic like `3 * 60 * 1e9` — use the constants: `3 * time.Minute`. Parse durations from config with `time.ParseDuration("3m30s")`.

`time.Time` is timezone-aware. Comparing times: use `.Before`, `.After`, `.Equal` — not `==` on the struct (two `time.Time` values representing the same instant in different timezones are equal via `.Equal` but not via `==`).

### `sync` (and `sync/atomic`)

From L07 you know `Mutex`, `RWMutex`, `WaitGroup`, and `Once`. The expert addition: `sync.Map` is a concurrent map optimized for the read-heavy, key-stable access pattern (think: a cache where keys are written once and read many times). For write-heavy or unknown patterns, a `RWMutex` wrapping a plain map is often faster because `sync.Map` trades lock granularity for CPU cache unfriendliness on write-heavy paths.

`sync/atomic` gives you lock-free operations on integers and pointers. Use `atomic.Int64`, `atomic.Bool`, etc. (the typed wrappers added in Go 1.19) rather than the raw `atomic.AddInt64(&x, 1)` functions — they are harder to misuse.

### `slices` and `maps` (Go 1.21+)

```go
import "slices"
import "maps"

nums := []int{3, 1, 4, 1, 5, 9, 2, 6}
slices.Sort(nums)                       // in-place sort
idx := slices.Index(nums, 5)           // -1 if not found
deduped := slices.Compact(nums)        // removes adjacent duplicates post-sort

m := map[string]int{"a": 1, "b": 2}
keys := slices.Sorted(maps.Keys(m))    // sorted key slice
clone := maps.Clone(m)                 // shallow copy
```

These replace most utility functions people used to write by hand or pull from `golang.org/x/exp`.

---

## The workflow (copy this)

Follow these steps in order to produce this lesson's artifact: a typed-set generic package, published as a versioned module.

**1. Decide whether generics are warranted.**

Ask: does the same algorithm apply to many unrelated types, or is the type fixed? A `Set[T comparable]` is the canonical yes — the add/contains/remove logic is identical for `int`, `string`, `uuid.UUID`, etc. If you were writing a "users cache," the type would be fixed and an interface would suffice.

**2. Create the module.**

```bash
mkdir typedset && cd typedset
git init
go mod init github.com/yourname/typedset
```

Pick a module path that matches where you will host it. The path must be a valid import path — even if you never publish.

**3. Write `set.go`.**

```go
package typedset

// Set is an unordered collection of unique values of type T.
// T must be comparable so it can be used as a map key.
type Set[T comparable] struct {
    m map[T]struct{}
}

// New returns an empty Set.
func New[T comparable]() *Set[T] {
    return &Set[T]{m: make(map[T]struct{})}
}

// Of returns a Set pre-populated with the given values.
func Of[T comparable](vals ...T) *Set[T] {
    s := New[T]()
    for _, v := range vals {
        s.Add(v)
    }
    return s
}

// Add inserts v into the set. A no-op if v is already present.
func (s *Set[T]) Add(v T) {
    s.m[v] = struct{}{}
}

// Remove deletes v from the set. A no-op if v is absent.
func (s *Set[T]) Remove(v T) {
    delete(s.m, v)
}

// Contains reports whether v is in the set.
func (s *Set[T]) Contains(v T) bool {
    _, ok := s.m[v]
    return ok
}

// Len returns the number of elements in the set.
func (s *Set[T]) Len() int {
    return len(s.m)
}

// Slice returns the elements as a slice in unspecified order.
func (s *Set[T]) Slice() []T {
    out := make([]T, 0, len(s.m))
    for v := range s.m {
        out = append(out, v)
    }
    return out
}

// Union returns a new Set containing all elements from both s and other.
func (s *Set[T]) Union(other *Set[T]) *Set[T] {
    result := Of(s.Slice()...)
    for v := range other.m {
        result.Add(v)
    }
    return result
}

// Intersection returns a new Set containing only elements present in both.
func (s *Set[T]) Intersection(other *Set[T]) *Set[T] {
    result := New[T]()
    for v := range s.m {
        if other.Contains(v) {
            result.Add(v)
        }
    }
    return result
}
```

**4. Write `set_test.go`.**

```go
package typedset_test

import (
    "testing"
    "github.com/yourname/typedset"
)

func TestBasicOps(t *testing.T) {
    s := typedset.Of("apple", "banana", "cherry")
    if !s.Contains("apple") {
        t.Fatal("expected apple")
    }
    s.Remove("apple")
    if s.Contains("apple") {
        t.Fatal("apple should be removed")
    }
    if s.Len() != 2 {
        t.Fatalf("want len 2, got %d", s.Len())
    }
}

func TestUnion(t *testing.T) {
    a := typedset.Of(1, 2, 3)
    b := typedset.Of(3, 4, 5)
    u := a.Union(b)
    if u.Len() != 5 {
        t.Fatalf("want 5, got %d", u.Len())
    }
}

func TestIntersection(t *testing.T) {
    a := typedset.Of(1, 2, 3)
    b := typedset.Of(2, 3, 4)
    i := a.Intersection(b)
    if i.Len() != 2 {
        t.Fatal("want intersection of size 2")
    }
    if !i.Contains(2) || !i.Contains(3) {
        t.Fatal("want 2 and 3")
    }
}

func TestIntSet(t *testing.T) {
    s := typedset.New[int]()
    s.Add(42)
    s.Add(42) // duplicate — should still be len 1
    if s.Len() != 1 {
        t.Fatalf("want 1, got %d", s.Len())
    }
}
```

**5. Run tests.**

```bash
go test ./...
```

All tests should pass. Run `go vet ./...` and `gofmt -l .` as well.

**6. Tag a version and understand what that means.**

```bash
git add .
git commit -m "initial typed set implementation"
git tag v0.1.0
```

Convention: `v0.x.y` signals unstable API. Bump to `v1.0.0` when you are confident in the public interface. For a v2 major bump (breaking changes), you must update the module path in `go.mod` to `github.com/yourname/typedset/v2` and update all internal imports.

**7. Add a dependency and observe `go.sum`.**

```bash
go get golang.org/x/exp@latest
```

Inspect `go.mod` (a new `require` line appears) and `go.sum` (hash entries for the new module and its dependencies). Commit both files. If you run `go mod tidy`, it removes any deps that are no longer imported.

**8. Try a workspace (optional but instructive).**

If you have two related modules — say `typedset` and `myapp` that imports it — and you want to test local changes without pushing:

```bash
# from the parent directory
go work init ./typedset ./myapp
```

Now `myapp`'s `import "github.com/yourname/typedset"` resolves to your local disk copy. Check `go.work` — note it is *not* committed.

---

## Produce the artifact

Your deliverable is a directory that looks like this after completing the workflow:

```
typedset/
  go.mod          (module github.com/yourname/typedset; go 1.22)
  go.sum          (generated by toolchain)
  set.go          (generic Set[T comparable])
  set_test.go     (tests covering Add, Remove, Contains, Union, Intersection)
```

The code compiles without warnings, `go test ./...` is green, and `go vet ./...` produces no output. You can articulate — in a comment at the top of `set.go` or in a README — why `comparable` is the right constraint here (map keys must be comparable; you need nothing stronger, and nothing weaker would compile) and why generics beat `interface{}` (callers get a compile-time error if they mix types; no type assertions needed; IDE tooling gives accurate completions).

**Bonus:** Add a `MapFilter` free function to exercise a two-type-parameter generic:

```go
// MapFilter applies f to every element of s and returns a slice of results
// for which f returned (value, true). The result element type U need not
// be comparable.
func MapFilter[T comparable, U any](s *Set[T], f func(T) (U, bool)) []U {
    out := make([]U, 0, s.Len())
    for v := range s.m {
        if u, ok := f(v); ok {
            out = append(out, u)
        }
    }
    return out
}
```

This function lives at package level because it has a second type parameter `U` that is not part of `Set`'s definition — Go does not allow methods to introduce new type parameters beyond those on the receiver type.

---

## Pitfalls

### 1. Reaching for generics when an interface is cleaner

**Mistake:** Using a type parameter anywhere you need "one function that takes different types." If all callers pass the same kind of value (e.g., "some thing that can be written to a file"), an interface is simpler and more flexible — it allows types that don't exist yet.

**Fix:** The heuristic: use generics when the *algorithm* is the same and you need to preserve the concrete type in the return value or enforce homogeneity (like a `Set[T]` where all elements must be the same type). Use interfaces when you are abstracting over *behavior* and the concrete type is irrelevant to the caller.

### 2. Methods cannot introduce new type parameters

**Mistake:**
```go
// DOES NOT COMPILE
func (s *Set[T]) MapFilter[U any](f func(T) (U, bool)) []U { ... }
```

**Fix:** Make it a package-level function with both type parameters in the function signature, as shown in the `MapFilter` example above.

### 3. Forgetting `go.sum` in version control

**Mistake:** Adding `go.sum` to `.gitignore` because it "looks like a lock file and lock files are generated."

**Fix:** Always commit `go.sum`. It is the security and reproducibility guarantee. Without it, a compromised dependency server could silently swap the module content and your build would not notice.

### 4. Using `any` as a constraint when `comparable` is needed

**Mistake:**
```go
type Set[T any] struct { m map[T]struct{} }  // DOES NOT COMPILE
```

`any` allows types that are not comparable (e.g., slices, functions). The map key requires `comparable`.

**Fix:** Use `comparable`. If you want a set of slices, your callers need to convert to a hashable key type (e.g., a string representation) — you cannot use slices as map keys in Go regardless of generics.

### 5. Ignoring `go mod tidy`

**Mistake:** Deleting an import from your code but forgetting to run `go mod tidy`. The `go.mod` still lists the old dependency, which confuses reviewers and grows the build.

**Fix:** Make `go mod tidy && go test ./...` part of your pre-commit habit. Add it to CI.

### 6. Major version upgrades done wrong

**Mistake:** Bumping from v1 to v2 without updating the module path in `go.mod` and all internal imports. Callers will get the wrong version silently.

**Fix:** When releasing v2+, update `go.mod` to `module github.com/yourname/pkg/v2`, update every internal `import "github.com/yourname/pkg"` to `import "github.com/yourname/pkg/v2"`, tag `v2.0.0`, and document the breaking changes.

### 7. Committing `go.work`

**Mistake:** Checking `go.work` into a shared repository. Other developers (and CI) now resolve your workspace-local modules rather than the published versions — causing confusing "module not found" or "wrong version" errors.

**Fix:** Add `go.work` and `go.work.sum` to `.gitignore`. Workspaces are a local development tool.

### 8. Type inference surprises with multiple type parameters

**Mistake:** Expecting the compiler to infer `U` from a return type assignment that isn't in the argument list:

```go
// Compiler cannot always infer U here from arguments alone
result := MapFilter(mySet, myFunc)
```

In most cases inference works fine because `f func(T) (U, bool)` gives the compiler enough information. But when it fails, be explicit: `MapFilter[string, int](mySet, myFunc)`.

---

## Terms used

**Type parameter** — A placeholder for a concrete type, declared in square brackets after a function or type name. Filled in at compile time by the caller or by type inference.

**Constraint** — An interface used to restrict what types a type parameter may be. Can contain method requirements, type elements (`~T`), or both.

**Type element** — A concrete type listed inside a constraint interface. `~int | ~string` is a type element saying "underlying type must be int or string."

**`~T` (tilde prefix)** — In a type element, means "any named type whose underlying type is T." Allows custom types like `type Celsius float64` to satisfy `~float64`.

**`comparable`** — Built-in constraint satisfied by every type that supports `==` and `!=`. Required for map keys.

**`any`** — Alias for `interface{}`. As a constraint, it accepts every type but permits no operations beyond assignment.

**Type inference** — The compiler's ability to deduce type arguments from the concrete argument types at a call site, so callers do not have to write them explicitly.

**Instantiation** — The compile-time process of substituting concrete types for type parameters and generating (or verifying) the resulting concrete function or type.

**Module** — The unit of versioning in Go. Defined by a `go.mod` file at the root. A module has a path, a Go version requirement, and a set of dependencies.

**`go.mod`** — The manifest file for a module. Contains the module path, Go version directive, and `require`/`replace`/`exclude` directives.

**`go.sum`** — The integrity file for a module's dependencies. Contains cryptographic hashes. Maintained by the toolchain; never edited by hand.

**Semantic import versioning (SIV)** — The Go convention that module paths for v2+ must include the major version suffix (`/v2`, `/v3`, etc.), making incompatible versions co-installable.

**Minimal version selection (MVS)** — Go's dependency resolution algorithm that selects the *minimum* version satisfying all constraints, producing reproducible builds without a separate lock file.

**Pseudoversion** — A synthetic version string (`v0.0.0-20240101000000-abcdef012345`) used for modules that have no release tags, encoding the commit hash and timestamp.

**Vendoring** — Copying all dependency source code into a local `vendor/` directory, enabling offline and fully reproducible builds.

**Workspace (`go.work`)** — A development-time file that tells the Go toolchain to use local module directories instead of network-fetched versions when developing multiple related modules simultaneously.

**`slices` package** — Standard library package (Go 1.21+) providing generic, type-safe slice operations: sort, search, filter, deduplicate, etc.

**`maps` package** — Standard library package (Go 1.21+) providing generic utilities for maps: keys, values, clone, equal, etc.

**`cmp` package** — Standard library package (Go 1.21+) providing `cmp.Ordered` constraint and comparison utilities.

---

## Going deeper

**Generics:**
- Read the official proposal blog post ("An Introduction to Generics") and the spec section on type parameters — they are unusually readable.
- Study the `slices`, `maps`, and `cmp` standard library sources on `cs.opensource.google` to see idiomatic constraint design.
- Explore when *not* to use generics: the Go team's own blog post "When to use generics" is essential reading at this tier.

**Standard library:**
- Read the `net/http` source for `ServeMux` (especially post Go 1.22 enhanced routing patterns).
- Understand `io.Pipe`, `io.TeeReader`, and `io.MultiWriter` for composable streaming pipelines.
- Study `encoding/json`'s `Marshaler` and `Unmarshaler` interfaces for custom serialization.

**Modules:**
- Read `go help modules` in its entirety — it is comprehensive and accurate.
- Study the MVS paper by Russ Cox ("Minimal Version Selection") for the theoretical grounding.
- Explore `GONOSUMCHECK`, `GONOSUMDB`, `GOFLAGS`, and `GOPRIVATE` for enterprise environments with private module proxies.

**Bridge to Rung 10:** Once you can write reusable, type-safe abstractions and manage dependencies cleanly, the final question becomes: *does it perform well enough, and does it stay maintainable as the system grows?* Rung 10 answers both — you will profile real bottlenecks with `pprof`, understand escape analysis and allocation, and design package boundaries and APIs that hold up at scale.
