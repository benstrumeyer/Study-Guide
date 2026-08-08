# Slices, Maps, and Strings Internals

> **Hidden shared state**: Go's value semantics are a thin shell over reference-like internals — understanding what lives in the header and what lives in the heap is the difference between subtle bugs and confident code.

**Tier:** Intermediate  ·  **Lesson handle:** Demonstrate (with a short program) a real append aliasing bug where two slices share backing storage, then fix it with `copy` or a three-index slice, and correctly iterate a multibyte UTF-8 string by rune.

---

## Intuition

Imagine a whiteboard (the backing array) and two sticky notes pinned to different spots on it (the slice headers). Each sticky note records three things: where on the whiteboard you start reading, how many squares you're allowed to read right now (length), and how many squares are there before the whiteboard ends (capacity). Two people can hold different sticky notes that point at overlapping regions of the same whiteboard. If person A erases and rewrites square 4, person B — who thought she owned her own private whiteboard — silently sees the change. That is the append aliasing bug.

The key insight is that **a slice is a value — a small struct — but it contains a pointer**. When you pass a slice to a function, assign it to another variable, or take a sub-slice, you copy the struct. The pointer inside still points at the same memory. Both copies see every write through that pointer.

Maps have a similar story. A map variable is just a pointer to a runtime hash-table structure. Assigning `m2 := m1` gives you two pointers to one table. There is no "map header" algebra like slice headers, but the invisibility of the pointer makes it just as easy to alias accidentally.

Strings look similar but behave differently because they are **immutable**. A string header holds a pointer and a length. You can slice a string freely and take as many sub-strings as you like — no aliasing bugs arise because no one can write through the pointer. The catch is that "characters" and bytes are not the same thing once you leave ASCII, which means iterating over a string byte-by-byte is often wrong.

---

## What's Actually Happening

### Arrays: the foundation

Arrays in Go are value types. `var a [4]int` allocates four integers on the stack (or inline in a struct). Assigning `b := a` copies all four integers. Arrays are rarely used directly because their length is part of their type: `[4]int` and `[5]int` are different types.

### The slice header

A slice is a three-field struct defined in the runtime as something like:

```go
type SliceHeader struct {
    Data uintptr // pointer to first element in the backing array
    Len  int     // number of elements accessible through this slice
    Cap  int     // number of elements from Data to end of backing array
}
```

(The actual `reflect.SliceHeader` type exists in the standard library if you need to inspect it, though direct use is rare.)

When you write:

```go
s := []int{10, 20, 30, 40, 50}
```

Go allocates a backing array of five ints on the heap and gives you a slice header where `Data` points to `10`, `Len = 5`, `Cap = 5`.

When you take a sub-slice:

```go
t := s[1:3]  // [20, 30]
```

`t` gets a new header: `Data` points to `20`, `Len = 2`, `Cap = 4` (four elements remain from `20` to end of the original array). No data was copied. Both `s` and `t` share the same backing array.

```mermaid
flowchart LR
    subgraph Array["Backing array (heap)"]
        E0["10"] --- E1["20"] --- E2["30"] --- E3["40"] --- E4["50"]
    end
    S["s header<br/>Data, Len=5, Cap=5"] --> E0
    T["t header<br/>Data, Len=2, Cap=4"] --> E1
```

*`s` and `t` are separate header values, but both point into the same five-element array — a write through one is visible through the other.*

### append and growth

`append` extends a slice by adding elements after `Len`. If `Len < Cap`, it writes into the existing backing array and returns a new header with `Len` incremented. **The old slice header's backing array has been mutated.** This is the aliasing trap.

If `Len == Cap`, `append` must allocate a new, larger backing array, copy the old data in, and return a header pointing at the new memory. After this growth, the old slice and the new slice no longer share storage. Growth is the one moment when aliasing breaks — which makes the bug intermittent and hard to reproduce.

The growth factor the runtime uses is not contractually specified; treat it as "roughly doubles for small slices, smaller factor for large ones." Do not write code that depends on a precise multiplier.

### The three-index slice expression

The full slice expression `s[low:high:max]` controls not just length but capacity:

```go
t := s[1:3:3]  // Len=2, Cap=2
```

Now `t`'s capacity is exactly 2. Any `append` to `t` that would exceed capacity immediately allocates a fresh backing array. This is the idiomatic way to hand off a sub-slice to code you don't fully control: you cap it so appends cannot silently clobber your array.

### Map internals (conceptual)

A map variable is a pointer to a runtime hash-table. The runtime manages buckets, load factor, and incremental rehashing. You do not have access to any of this; it is deliberately opaque. What you need to know:

- `m2 := m1` copies the pointer, not the table. Writes through `m2` are visible through `m1` and vice versa.
- Maps are not safe for concurrent reads and writes. Use a `sync.RWMutex` or `sync.Map` when goroutines share one (covered in L07).
- Map iteration order is randomized by design. The runtime deliberately shuffles the starting bucket on each range loop to prevent programs from accidentally depending on order.
- You cannot take the address of a map value: `&m[key]` is a compile error. The runtime may move values during rehashing, so stable addresses to map slots cannot be given out. Workaround: store pointers (`map[string]*MyStruct`) if you need addressable values.
- Reading a missing key returns the zero value for the value type; it does not panic. Use the two-result form `v, ok := m[key]` to distinguish "key present with zero value" from "key absent."

### Strings, bytes, and runes

A string in Go is an immutable sequence of bytes with a header containing a data pointer and a length (in bytes, not characters). String literals are UTF-8 encoded by the compiler. Most of the standard library assumes UTF-8, but the type system does not enforce it — a `string` can technically hold arbitrary bytes.

A **byte** (`uint8`) is a single octet. A **rune** (`int32`) is a Unicode code point. ASCII characters are one byte and one rune simultaneously. Most other scripts are not: the emoji "😀" is one rune (`U+1F600`) but four bytes in UTF-8.

Indexing a string by position gives you a **byte**:

```go
s := "café"
fmt.Println(s[3]) // prints 195, a UTF-8 byte, NOT 'é'
```

Ranging over a string gives you **runes**, and the loop variable `i` advances by the byte width of each rune, not by 1:

```go
for i, r := range "café" {
    fmt.Printf("byte offset %d: %c (U+%04X)\n", i, r, r)
}
// byte offset 0: c (U+0063)
// byte offset 1: a (U+0061)
// byte offset 2: f (U+0066)
// byte offset 3: é (U+00E9)   <- 2 bytes, so next offset is 5
```

The `strings` package operates on strings at the rune level where it matters (e.g., `strings.Count`, `strings.ContainsRune`) and at the byte level elsewhere (e.g., `strings.Index` returns a byte offset). Always check the docs for which level a function operates at.

`[]byte(s)` and `string(b)` each copy the underlying data (the compiler can elide the copy in some well-defined situations, but you should not depend on it). `strings.Builder` and `bytes.Buffer` exist to accumulate pieces without repeated allocation.

`strconv` handles conversions between string representations and numeric types. `strconv.Itoa`, `strconv.Atoi`, `strconv.FormatFloat`, `strconv.ParseFloat` are the workhorses. Prefer these over `fmt.Sprintf` when performance matters — `fmt.Sprintf` is allocating and reflective.

---

## The Workflow (copy this)

Follow these steps whenever you work with slices, maps, or strings and correctness of mutation matters:

1. **Ask: do I own this slice?** If it came from a sub-slice expression or was returned from a library function that might share storage, assume you do not. Use `copy` or a three-index expression before appending.

2. **Make aliasing visible with `cap` and `len` prints.** When debugging a suspected aliasing bug, add `fmt.Printf("len=%d cap=%d ptr=%p\n", len(s), cap(s), &s[0])`. If two slices print the same pointer, they share storage.

3. **Allocate with intention.** If you know the final size, pre-allocate:
   ```go
   s := make([]int, 0, knownSize)
   ```
   This avoids repeated growth copies and makes the intended capacity explicit to the next reader.

4. **For maps, always check existence explicitly.** Use `v, ok := m[key]` when a zero value would be meaningful. Document whether your functions can return the zero value for a missing key or whether they guarantee presence.

5. **Iterate strings with `range`, not index arithmetic.** If you need bytes explicitly, convert to `[]byte` first and document why.

6. **Use `strings.Builder` for string construction in a loop.** Concatenation with `+` inside a loop is O(n²) in allocations. Builder amortizes them.

7. **Verify after append.** If a function appends to a passed-in slice and returns it, the caller must use the returned value. Document this in the function signature style: `func appendFoo(s []int) []int`.

---

## Produce the Artifact

The deliverable is a single runnable Go file that:

1. **Demonstrates the aliasing bug** — two slices share backing storage; an append through one silently changes what the other sees.
2. **Fixes the bug** two ways — once with `copy`, once with a three-index slice expression.
3. **Iterates a multibyte UTF-8 string correctly** — shows the difference between byte indexing and rune ranging.

Save this as `slices_demo.go` and run it with `go run slices_demo.go`.

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

// --- Part 1: The aliasing bug ---

func aliasingBug() {
	fmt.Println("=== Aliasing Bug ===")

	original := []int{1, 2, 3, 4, 5}
	// sub is a sub-slice sharing the same backing array.
	// len=3, cap=4 (elements from index 1 to end of array).
	sub := original[1:4]

	fmt.Printf("original: %v  ptr=%p\n", original, &original[0])
	fmt.Printf("sub:      %v  ptr=%p\n", sub, &sub[0])

	// Append to sub. cap(sub)==4, len(sub)==3, so there is room.
	// append does NOT allocate a new array — it writes into original's backing array.
	sub = append(sub, 99)

	fmt.Println("\nAfter append(sub, 99):")
	fmt.Printf("original: %v  (original[4] was silently overwritten!)\n", original)
	fmt.Printf("sub:      %v\n", sub)
}

// --- Part 2a: Fix with copy ---

func fixWithCopy() {
	fmt.Println("\n=== Fix: copy ===")

	original := []int{1, 2, 3, 4, 5}
	raw := original[1:4]

	// Make an independent slice of exactly the right size.
	independent := make([]int, len(raw))
	copy(independent, raw)

	independent = append(independent, 99)

	fmt.Printf("original:    %v  (unchanged)\n", original)
	fmt.Printf("independent: %v\n", independent)
}

// --- Part 2b: Fix with three-index slice ---

func fixWithThreeIndex() {
	fmt.Println("\n=== Fix: three-index slice ===")

	original := []int{1, 2, 3, 4, 5}
	// [low : high : max] — cap is capped at max-low.
	// cap(capped) == 3-1 == 2, same as len. Any append forces a new allocation.
	capped := original[1:3:3]

	fmt.Printf("capped before append: len=%d cap=%d ptr=%p\n",
		len(capped), cap(capped), &capped[0])

	capped = append(capped, 99) // cap exceeded → new backing array

	fmt.Printf("capped after append:  len=%d cap=%d ptr=%p\n",
		len(capped), cap(capped), &capped[0])
	fmt.Printf("original: %v  (unchanged)\n", original)
	fmt.Printf("capped:   %v\n", capped)
}

// --- Part 3: UTF-8 string iteration ---

func utf8Demo() {
	fmt.Println("\n=== UTF-8 String Iteration ===")

	s := "café résumé"

	fmt.Printf("len(s) in bytes: %d\n", len(s))
	fmt.Printf("rune count:      %d\n", utf8.RuneCountInString(s))

	fmt.Println("\nByte-by-byte (WRONG for non-ASCII):")
	for i := 0; i < len(s) && i < 6; i++ { // only first 6 bytes to show the problem
		fmt.Printf("  s[%d] = %d (0x%02X)\n", i, s[i], s[i])
	}

	fmt.Println("\nRange over runes (correct):")
	for i, r := range s {
		fmt.Printf("  byte offset %2d: %c  U+%04X  (%d bytes)\n",
			i, r, r, utf8.RuneLen(r))
	}

	fmt.Println("\nstrings package examples:")
	fmt.Println("  ToUpper:", strings.ToUpper(s))
	fmt.Println("  Contains 'café':", strings.Contains(s, "café"))
	fmt.Println("  Fields:", strings.Fields(s))
}

func main() {
	aliasingBug()
	fixWithCopy()
	fixWithThreeIndex()
	utf8Demo()
}
```

Expected output (abbreviated):

```
=== Aliasing Bug ===
original: [1 2 3 4 5]  ptr=0xc0000b4000
sub:      [2 3 4]       ptr=0xc0000b4008

After append(sub, 99):
original: [1 2 3 4 99]  (original[4] was silently overwritten!)
sub:      [2 3 4 99]

=== Fix: copy ===
original:    [1 2 3 4 5]  (unchanged)
independent: [2 3 4 99]

=== Fix: three-index slice ===
capped before append: len=2 cap=2 ptr=0xc0000b4008
capped after append:  len=3 cap=4 ptr=0xc0000c2000
original: [1 2 3 4 5]  (unchanged)
capped:   [2 3 99]

=== UTF-8 String Iteration ===
len(s) in bytes: 13
rune count:      11

Byte-by-byte (WRONG for non-ASCII):
  s[0] = 99  (0x63)   <- 'c'
  s[1] = 97  (0x61)   <- 'a'
  s[2] = 102 (0x66)   <- 'f'
  s[3] = 195 (0xC3)   <- first byte of 'é', NOT a printable character
  s[4] = 169 (0xA9)   <- second byte of 'é'
  s[5] = 32  (0x20)   <- ' '

Range over runes (correct):
  byte offset  0: c  U+0063  (1 bytes)
  byte offset  1: a  U+0061  (1 bytes)
  byte offset  2: f  U+0066  (1 bytes)
  byte offset  3: é  U+00E9  (2 bytes)
  byte offset  5:    U+0020  (1 bytes)
  ...
```

Work through the output until every number makes sense to you before moving on.

---

## Pitfalls

### 1. Appending to a sub-slice silently overwrites the parent

**Symptom:** a slice you thought was untouched has different values after code that only touched a different slice.

**Root cause:** the two slices share a backing array, and append found room without allocating.

**Fix:** use the three-index slice expression `s[low:high:high]` when handing out sub-slices, or `copy` into a fresh allocation on the receiving end. The three-index form is zero-cost at runtime (no allocation, no copy); it just restricts how far append can reach.

---

### 2. Assuming append always grows the slice you gave it

```go
func addOne(s []int) {
    s = append(s, 1) // modifies the local header copy — caller never sees the new element
}
```

The caller's `len` is unchanged. `append` returns the (possibly new) slice; if you don't return it and use the return value, the append is invisible to the caller.

**Fix:** always `return` the result of `append` and document in the function signature that the caller must reassign:

```go
func addOne(s []int) []int {
    return append(s, 1)
}
```

---

### 3. Ranging over a string by index for "characters"

```go
for i := 0; i < len(s); i++ {
    fmt.Println(s[i]) // bytes, not runes
}
```

For any string containing non-ASCII text this prints garbage code points and may split multibyte sequences. `len(s)` returns bytes, not characters.

**Fix:** use `for i, r := range s` to get rune values, or convert to `[]rune` if you need random access by character position. Understand that `[]rune(s)` allocates.

---

### 4. Typed nil in a map (wrong) vs. nil map (right distinction)

A nil map is safe to read from (returns zero values) but **panics on write**:

```go
var m map[string]int
_ = m["x"]   // fine, returns 0
m["x"] = 1   // panic: assignment to entry in nil map
```

Always initialize maps before writing: `m := make(map[string]int)` or a map literal.

---

### 5. Taking the address of a map value

```go
m := map[string]Point{"a": {1, 2}}
p := &m["a"]  // compile error: cannot take address of map index expression
```

The runtime may relocate values during rehashing. Store `*Point` instead if you need a stable reference:

```go
m := map[string]*Point{"a": {1, 2}}
p := m["a"]   // a pointer; stable across rehashes
p.X = 99      // fine
```

---

### 6. Depending on map iteration order

Map iteration is deliberately non-deterministic. Tests that sort map output and code that assumes keys come back in insertion or alphabetical order will fail intermittently.

**Fix:** if you need ordered iteration, collect keys into a `[]string`, sort with `sort.Strings`, then iterate the slice.

---

### 7. String concatenation in a loop

```go
var result string
for _, word := range words {
    result += word + " " // O(n²) allocations
}
```

Each `+=` allocates a new string. For n words this is O(n²) total bytes copied.

**Fix:**

```go
var b strings.Builder
for _, word := range words {
    b.WriteString(word)
    b.WriteByte(' ')
}
result := b.String()
```

`strings.Builder` grows geometrically and produces one final allocation.

---

### 8. Using `len` to count "characters" in a string

`len("café")` returns 5 (bytes), not 4 (characters). For character counts use `utf8.RuneCountInString(s)` from the `unicode/utf8` package, or convert to `[]rune` and take `len` of that.

---

### 9. Confusing `nil` slice with empty slice

```go
var s []int           // nil slice: s == nil is true, len=0, cap=0
s2 := []int{}         // empty slice: s2 == nil is false, len=0, cap=0
s3 := make([]int, 0) // empty slice: same as s2
```

Both `s` and `s2` behave identically for `append`, `range`, and `len`. The distinction matters only when you serialize to JSON (nil slice encodes as `null`, empty slice encodes as `[]`) or compare with `== nil`. Return `nil` from functions when "no results" is the semantics; return an empty slice when an empty collection is meaningful.

---

### 10. Forgetting that `copy` returns the number of elements copied

`copy(dst, src)` copies `min(len(dst), len(src))` elements and returns that count. It does not resize `dst`. If `dst` is too short, elements are silently dropped.

```go
dst := make([]int, 2)
src := []int{1, 2, 3, 4}
n := copy(dst, src) // n=2, dst=[1,2], src[2:] is NOT copied
```

Pre-size `dst` to `len(src)` when you want a full copy.

---

## Terms Used

**Backing array** — the contiguous block of memory that one or more slice headers point into. Allocated on the heap when a slice literal or `make` is used.

**Slice header** — the three-field value (pointer, length, capacity) that represents a slice. It is a value type; copying a slice copies the header, not the backing array.

**Length (`len`)** — the number of elements accessible through a slice right now.

**Capacity (`cap`)** — the number of elements from the start of the slice to the end of its backing array.

**append** — a built-in that returns a slice with new elements added. If the current capacity is sufficient it writes in place; otherwise it allocates a new backing array, copies, and returns a header pointing at the new memory.

**Three-index slice expression** — `s[low:high:max]`, which sets capacity to `max-low` rather than deriving it from the original slice's capacity. Used to prevent appends from clobbering adjacent data.

**Aliasing** — two or more variables sharing the same underlying memory, such that a write through one is visible through the others.

**Rune** — Go's alias for `int32`, used to represent a Unicode code point.

**UTF-8** — a variable-width encoding where ASCII characters are one byte and other Unicode code points are two to four bytes.

**`strings.Builder`** — a write-once, read-once type in the `strings` package for efficient string construction, using a single growing byte slice internally.

**`strconv`** — the standard library package for converting between string representations and numeric/boolean Go values.

**Map non-addressability** — the property that you cannot take the address of a map value (`&m[key]` is a compile error), because the runtime may relocate values during rehashing.

**Nil map** — a map variable that has been declared but not initialized. Safe to read (returns zero values) but panics on write.

---

## Going Deeper

- Read the [Go Blog post "Arrays, slices (and strings): The mechanics of 'append'"](https://go.dev/blog/slices-intro) — this is the canonical deep-dive written by Rob Pike and covers every edge case in the growth algorithm.
- Experiment with `reflect.SliceHeader` to see the raw pointer, length, and capacity values numerically. This makes the mental model concrete.
- Study the `unicode/utf8` package: `DecodeRuneInString`, `EncodeRune`, `ValidString` — these are the primitives the standard library is built on.
- For maps specifically, read the [Go source code comments in `runtime/map.go`](https://github.com/golang/go/blob/master/src/runtime/map.go) — you don't need to understand the implementation, but the top-level comments describe the design tradeoffs clearly.
- Practice: given a `[]byte` buffer returned from a network read, write a parser that advances through it one UTF-8 rune at a time using `utf8.DecodeRune` rather than range — this is how high-performance parsers avoid converting to string.

**Bridge to L06:** Now that you have an accurate model of how memory is shared through slice headers, you are ready to share data across goroutines. The next lesson introduces goroutines and channels — Go's approach to concurrency. The aliasing discipline you built here carries directly forward: a goroutine that appends to a slice it shares with another goroutine without synchronization produces a data race, and understanding why requires exactly the backing-array mental model you just built.
