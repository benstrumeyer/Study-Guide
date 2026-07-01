# Your First Program and the Toolchain
> **Start with the machine, not the language**: Before writing real Go, understand the toolchain that enforces its style.

**Tier:** Beginner  ·  **Lesson handle:** Write, format, vet, and build a small CLI that takes input and prints formatted output, then explain why gofmt has no options and what each toolchain command does.

---

## Intuition

Imagine you join a kitchen with ten chefs. Each one plates the same dish differently — different garnish position, different sauce placement, different font on the label. Every time a new chef checks a plate, they spend ten seconds re-orienting before they can actually judge the food. Now imagine the kitchen installs a single plating robot that every dish must pass through before it leaves. The dish comes out identical every time. Nobody debates plating style. Everyone spends one hundred percent of their review energy on what matters: does it taste good?

That robot is `gofmt`.

Go's designers made a deliberate bet: a single, mandatory, no-options formatter eliminates an entire class of human argument. You don't configure it. You don't argue about it. You run it, and your code looks like everyone else's Go code, forever. This is not a footnote — it is a foundational design decision that shapes the entire Go ecosystem, and the lesson starts here because every tool you will use for the next ten rungs assumes your code is already gofmt-clean.

The second piece of intuition you need is that Go programs are not files — they are **packages**, and packages live in **modules**. A file is a physical artifact. A package is a logical unit of code that the compiler reasons about. A module is a versioned collection of packages that the module system can fetch, cache, and reproduce. Understanding this three-layer structure (file → package → module) early prevents a whole category of confusion later.

The third and final intuition for this rung: Go's type system is **explicit about zero**. Every variable in Go has a well-defined starting value the moment it is declared, even if you never assign one. There is no null, no undefined, no uninitialized memory garbage. This sounds small, but it means you can read Go code and always know what a variable holds before the first assignment — a property that makes the language dramatically easier to reason about.

---

## What's Actually Happening

### The package and main structure

Every `.go` file begins with a `package` declaration. This is not optional and is not a comment — it is load-bearing syntax. The compiler uses it to group files into compilation units.

There are exactly two categories of package:

- **Executable packages** declare `package main` and must contain a function named `main()` with no parameters and no return value. The `main` function is the entry point the operating system calls.
- **Library packages** declare any other name. They export symbols (functions, types, variables, constants) whose names start with a capital letter, and they cannot be run directly.

A minimal executable program:

```go
package main

import "fmt"

func main() {
    fmt.Println("hello, world")
}
```

Four things are happening here:

1. `package main` — this file belongs to the executable package.
2. `import "fmt"` — we pull in the standard library's `fmt` package (short for "format"). Unused imports are a **compile error** in Go, not a warning. This is intentional: it keeps import lists honest.
3. `func main()` — the entry point.
4. `fmt.Println(...)` — a call to an exported function in the `fmt` package. Capital `P` = exported.

### Modules and go.mod

Modern Go uses the **module system** for dependency management. A module is defined by a `go.mod` file at the root of a directory tree. When you run `go mod init`, Go creates this file and assigns your module a **module path** — typically a domain-prefixed path like `github.com/yourname/yourproject`, or just `example.com/hello` for local experiments.

The `go.mod` file records:
- The module path
- The minimum Go version the module requires
- Any external dependencies (empty for a fresh project)

You do not edit `go.mod` directly in most workflows — `go get`, `go mod tidy`, and similar commands maintain it. But you should be able to read it.

A minimal `go.mod`:

```
module example.com/hello

go 1.22
```

### The toolchain commands

Go ships a single binary — `go` — that is a meta-command for the entire workflow. The subcommands you need at this rung:

**`go run <file.go>` or `go run .`**
Compiles and immediately executes. No binary is written to disk (well, one is created in a temp directory and then cleaned up). Use this during development for fast feedback loops. The `.` form runs the package in the current directory.

**`go build`**
Compiles the package and writes a binary to disk. For `package main` in a directory called `hello`, this produces an executable named `hello` (or `hello.exe` on Windows). Run `go build ./...` to build everything in the module tree and catch compile errors without producing binaries.

**`go fmt` / `gofmt`**
`gofmt` is the standalone formatter binary. `go fmt` is a thin wrapper that calls `gofmt -l -w` on the package. Both rewrite your source files in place. The output is deterministic: run it once, run it again — same result. There are no flags to control indentation style, brace placement, or line length. This is the design. Canonical Go uses tabs, not spaces.

**`go vet`**
A static analyzer that catches a specific set of likely bugs that are syntactically valid but semantically wrong. Examples: calling `fmt.Printf` with a format string that doesn't match the arguments, using `sync.Mutex` by value instead of pointer, or unreachable code after a `return`. `go vet` passes silently on clean code and prints diagnostics with file:line references when it finds something. Run it before every commit.

**`go mod tidy`**
Adds any missing `require` directives to `go.mod` and removes any that are no longer needed. Run this whenever you add or remove an import. At this rung your projects have no external dependencies, but build the habit now.

**`go test`**
Runs tests. Files ending in `_test.go` are test files. We will not write tests in this lesson, but know the command exists and that it is first-class in the toolchain.

### Variables: var vs :=

Go has two syntaxes for declaring variables.

**`var` declaration** — explicit type annotation, can appear at package scope or function scope:

```go
var name string
var age int = 30
var pi float64 = 3.14159
```

**Short variable declaration** (`:=`) — infers the type from the right-hand side, only valid inside a function:

```go
name := "Alice"
age := 30
pi := 3.14159
```

The `:=` operator declares and assigns in one step. It requires at least one new variable on the left side (you cannot use it to reassign an existing variable alone).

The assignment operator `=` is for reassignment only — the variable must already exist.

```go
x := 10   // declare and assign
x = 20    // reassign — note: just =, not :=
```

**When to use which:**
- Use `:=` for most local variables inside functions. It is idiomatic and concise.
- Use `var` when you want the zero value (declaring without initializing), when you are at package scope, or when you want to be explicit about the type for readability.

```go
var buf bytes.Buffer  // zero value: empty buffer, ready to use
```

### Basic types and zero values

Go's primitive types and their zero values:

| Type | Description | Zero value |
|---|---|---|
| `bool` | true/false | `false` |
| `int` | platform-width signed integer | `0` |
| `int8`, `int16`, `int32`, `int64` | fixed-width signed | `0` |
| `uint`, `uint8`, `uint16`, `uint32`, `uint64` | unsigned variants | `0` |
| `float32`, `float64` | IEEE 754 floating point | `0.0` |
| `complex64`, `complex128` | complex number | `0+0i` |
| `string` | immutable UTF-8 byte sequence | `""` |
| `byte` | alias for `uint8` | `0` |
| `rune` | alias for `int32`, represents a Unicode code point | `0` |

`int` is the idiomatic integer type. Use it unless you have a specific reason (binary protocol, cgo, storing a Unicode code point) to use a sized variant.

`rune` and `byte` deserve special attention. A Go string is a sequence of bytes, not a sequence of characters. When you range over a string, you iterate runes (Unicode code points), not bytes. This matters for any non-ASCII content. Lesson L05 covers this deeply; for now, know the distinction exists.

### Constants and iota

Constants are declared with `const`. They are evaluated at compile time and cannot be the result of a function call.

```go
const Pi = 3.14159
const AppName = "greeter"
const MaxRetries = 3
```

A `const` block with `iota` generates a sequence of related integer constants. `iota` resets to `0` at each `const` block and increments by one for each constant in that block:

```go
const (
    Sunday = iota  // 0
    Monday         // 1
    Tuesday        // 2
    Wednesday      // 3
    Thursday       // 4
    Friday         // 5
    Saturday       // 6
)
```

You can use `iota` in expressions:

```go
const (
    _  = iota       // skip 0
    KB = 1 << (10 * iota)  // 1 << 10 = 1024
    MB                      // 1 << 20
    GB                      // 1 << 30
)
```

### Control flow

**if**

Go's `if` does not require parentheses around the condition (and `gofmt` removes them if you add them). Braces are mandatory.

```go
if x > 10 {
    fmt.Println("big")
} else if x > 5 {
    fmt.Println("medium")
} else {
    fmt.Println("small")
}
```

Go's `if` has a unique initializer form: you can run a short statement before the condition, and the variable it declares is scoped to the `if/else` block:

```go
if err := doSomething(); err != nil {
    fmt.Println("error:", err)
}
// err is not in scope here
```

This pattern appears constantly in idiomatic Go. You will write it hundreds of times.

**for**

Go has only one loop keyword: `for`. It covers every loop shape:

```go
// C-style three-clause loop
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// while-equivalent: condition only
n := 1
for n < 100 {
    n *= 2
}

// infinite loop
for {
    // break when needed
}

// range over a slice, map, string, or channel
words := []string{"foo", "bar", "baz"}
for i, word := range words {
    fmt.Printf("%d: %s\n", i, word)
}
```

Use `_` to discard an index or value you don't need:

```go
for _, word := range words {
    fmt.Println(word)
}
```

**switch**

Go's `switch` does not fall through by default — each `case` is independent. This removes the C-style bug of forgetting a `break`.

```go
switch day {
case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday":
    fmt.Println("weekday")
case "Saturday", "Sunday":
    fmt.Println("weekend")
default:
    fmt.Println("unknown")
}
```

A `switch` with no expression is equivalent to `switch true` and works like a chain of `if/else if`:

```go
switch {
case x < 0:
    fmt.Println("negative")
case x == 0:
    fmt.Println("zero")
default:
    fmt.Println("positive")
}
```

Use `fallthrough` explicitly if you actually need C-style fall-through (rare).

### fmt printing verbs

The `fmt` package uses format verbs similar to C's `printf` but with Go-specific additions:

| Verb | Meaning |
|---|---|
| `%v` | Default format — works for any type |
| `%+v` | Struct with field names |
| `%#v` | Go syntax representation |
| `%T` | Type of the value |
| `%d` | Integer, base 10 |
| `%f` | Floating point |
| `%.2f` | Floating point, 2 decimal places |
| `%s` | String |
| `%q` | Quoted string (adds `"` around it) |
| `%t` | Boolean |
| `%b`, `%o`, `%x` | Integer in binary, octal, hex |
| `%p` | Pointer address |

Key functions in `fmt`:
- `fmt.Println(...)` — prints with spaces between args, adds newline
- `fmt.Printf(format, args...)` — formatted print, no automatic newline
- `fmt.Sprintf(format, args...)` — returns formatted string (no print)
- `fmt.Fprintf(w, format, args...)` — writes to any `io.Writer`
- `fmt.Scan(...)` / `fmt.Scanln(...)` / `fmt.Scanf(...)` — read from stdin

---

## The Workflow (Copy This)

Follow these steps every time you start a new Go program. Build this muscle memory now.

**1. Create and enter a directory**
```
mkdir hello-go
cd hello-go
```

**2. Initialize a module**
```
go mod init example.com/hello
```
This creates `go.mod`. For local experiments, the module path can be anything — `example.com/hello` is a common placeholder. For real projects, use your actual repository path.

**3. Create your main file**
Create `main.go` in the directory. The file name can be anything — what matters is `package main` and `func main()`.

**4. Write code, then format**
```
go fmt .
```
Or save and let your editor run it automatically (most Go editors do). Never commit unformatted code.

**5. Vet**
```
go vet .
```
Fix anything it reports before moving on.

**6. Run**
```
go run .
```
Fast feedback. Use this constantly.

**7. Build (when ready)**
```
go build .
```
Produces a binary. On Unix: `./hello`. On Windows: `hello.exe`.

**Repeat steps 4–6 in a tight loop while developing.**

---

## Produce the Artifact

Build a small CLI that:
1. Prompts the user for their name and a temperature in Celsius
2. Converts Celsius to Fahrenheit
3. Prints a formatted greeting with both temperatures

This is your first gofmt-clean Go program. Write it yourself; the skeleton below has deliberate gaps you must fill.

```go
package main

import (
    "fmt"
)

// celsiusToFahrenheit converts a Celsius temperature to Fahrenheit.
// Formula: F = C * 9/5 + 32
func celsiusToFahrenheit(c float64) float64 {
    // TODO: implement
    return 0
}

func main() {
    // 1. Prompt for name
    fmt.Print("Enter your name: ")
    var name string
    fmt.Scan(&name)

    // 2. Prompt for temperature
    fmt.Print("Enter temperature in Celsius: ")
    var celsius float64
    // TODO: read celsius from stdin using fmt.Scan

    // 3. Convert
    // TODO: call celsiusToFahrenheit

    // 4. Print result
    // TODO: use fmt.Printf to print something like:
    //   Hello, Alice! 22.0°C is 71.6°F.
    // Hint: %.1f formats a float to one decimal place.
    // Hint: °  is the degree sign — you can paste it directly into a string literal.
}
```

**Completed reference** (try it yourself before reading this):

```go
package main

import (
    "fmt"
)

func celsiusToFahrenheit(c float64) float64 {
    return c*9/5 + 32
}

func main() {
    fmt.Print("Enter your name: ")
    var name string
    fmt.Scan(&name)

    fmt.Print("Enter temperature in Celsius: ")
    var celsius float64
    fmt.Scan(&celsius)

    fahrenheit := celsiusToFahrenheit(celsius)

    fmt.Printf("Hello, %s! %.1f°C is %.1f°F.\n", name, celsius, fahrenheit)
}
```

**Checklist before you call it done:**
- [ ] `go fmt .` produces no changes (the file is already formatted)
- [ ] `go vet .` prints nothing
- [ ] `go run .` compiles and runs
- [ ] Input of `Alice` and `100` produces `Hello, Alice! 100.0°C is 212.0°F.`
- [ ] Input of `Bob` and `0` produces `Hello, Bob! 0.0°C is 32.0°F.`
- [ ] Input of `Carol` and `-40` produces `Hello, Carol! -40.0°C is -40.0°F.`

The third test case (`-40`) is where Celsius and Fahrenheit intersect — a good sanity check for the formula.

**Extended challenge:** Add a `const` block with `iota` that defines three temperature categories (Cold, Comfortable, Hot) and print which category the input falls into. Use a `switch` with no expression.

---

## Pitfalls

### Pitfall 1: Unused imports cause compile errors

```go
import (
    "fmt"
    "os"   // imported but never used
)
```

```
./main.go:4:2: "os" imported and not used
```

**Fix:** Remove the import. If you need `os` later, add it back. Your editor's Go plugin will manage this automatically via `goimports`, but understand the rule.

### Pitfall 2: Unused variables cause compile errors

```go
func main() {
    x := 10  // declared but never used
    fmt.Println("hello")
}
```

```
./main.go:2:2: x declared and not used
```

**Fix:** Use the variable, remove the declaration, or assign to `_` if you genuinely need to discard it. Go enforces this at compile time, not as a lint warning. This prevents entire categories of bugs.

### Pitfall 3: := vs = confusion

```go
x := 10
x := 20  // error: no new variables on left side of :=
```

```
./main.go:3:4: no new variables on left side of :=
```

**Fix:** Use `=` for reassignment. `:=` is for declaration. The rule: if the variable already exists in the current scope, use `=`.

The tricky case: `:=` is allowed when at least one variable on the left is new:

```go
x := 10
x, y := 20, 30  // ok: y is new
```

### Pitfall 4: Integer division loses the decimal

```go
result := 9 / 5  // result is 1, not 1.8
```

Both operands are untyped integer constants, so Go performs integer division. The decimal is truncated, not rounded.

**Fix:** Use `float64` operands:

```go
result := 9.0 / 5.0  // result is 1.8
// or
c := 22.0
result := c * 9 / 5 + 32  // ok: c is float64, so 9 and 5 are promoted
```

In the temperature formula `c*9/5 + 32`, if `c` is `float64`, the multiplication promotes `9` to `float64`, and then `5` and `32` follow. The formula works correctly as written.

### Pitfall 5: fmt.Scan stops at whitespace

`fmt.Scan` tokenizes on whitespace. This means a name like `Alice Smith` will only read `Alice` — `Smith` will be left in stdin for the next `Scan` call, silently breaking your program.

**Fix:** For multi-word input, use `bufio.NewReader` and `reader.ReadString('\n')`. For this rung, single-word inputs are fine — just know the limitation.

### Pitfall 6: Forgetting \n in fmt.Printf

```go
fmt.Printf("hello, world")
fmt.Printf("next line")
// Output: hello, worldnext line
```

`Printf` does not add a newline. `Println` does.

**Fix:** Add `\n` at the end of your format string, or use `Println` for simple cases. For formatted output, always end with `\n` unless you specifically want the cursor to stay on the same line (rare).

### Pitfall 7: gofmt and tabs

If you come from JavaScript or Python, you may instinctively use spaces. `gofmt` will convert them to tabs. Do not fight this. Configure your editor to display tabs at your preferred visual width (the Go community commonly uses a display width of 4 or 8), but let gofmt control what is actually in the file.

### Pitfall 8: Assuming zero value is nil

Zero values are real values. `var s string` gives you `""` — an actual empty string, not nil. `var n int` gives you `0`. You can use these variables immediately without checking for nil (there is no nil for value types). This is a feature; lean into it.

Nil applies to pointer types, slices, maps, channels, functions, and interfaces — all of which are covered in later lessons. For primitive types, zero means zero.

---

## Terms Used

**package** — A named group of `.go` files that are compiled together. The unit of code organization in Go.

**module** — A versioned collection of packages, defined by a `go.mod` file. The unit of dependency management.

**go.mod** — The module definition file. Records the module path, minimum Go version, and external dependencies.

**package main** — The special package declaration that marks an executable program. Must contain `func main()`.

**func main()** — The entry point of a Go executable. Takes no parameters, returns nothing.

**exported identifier** — A name that starts with a capital letter, making it visible outside the package. `fmt.Println` is exported; `fmt.internalHelper` would not be.

**unexported identifier** — A name that starts with a lowercase letter. Only accessible within the same package.

**`go run`** — Compile and execute without saving a binary to disk. For development iteration.

**`go build`** — Compile and write a binary to disk. For production artifacts.

**`go fmt` / `gofmt`** — The canonical formatter. Deterministic, no options, mandatory in idiomatic Go.

**`go vet`** — Static analysis for likely bugs. Passes silently on clean code.

**`go mod init`** — Initialize a new module, creating `go.mod`.

**`go mod tidy`** — Synchronize `go.mod` with the actual imports in the code.

**var declaration** — Explicit variable declaration. Valid at package scope and function scope.

**short variable declaration (`:=`)** — Infer-type declaration and assignment in one step. Only valid inside functions.

**zero value** — The value a variable holds when declared but not initialized. Always well-defined in Go: `0`, `""`, `false`, etc.

**`int`** — The idiomatic integer type. Platform-width (32 or 64 bits depending on the system).

**`float64`** — The idiomatic floating-point type. Double-precision IEEE 754.

**`string`** — An immutable sequence of bytes, encoding UTF-8 text by convention.

**`rune`** — Alias for `int32`. Represents a single Unicode code point.

**`byte`** — Alias for `uint8`. Represents a single raw byte of data.

**`bool`** — Boolean type. Values: `true` and `false`.

**`const`** — Compile-time constant. Cannot be the result of a function call.

**`iota`** — A counter that resets to 0 at each `const` block and increments with each constant in that block.

**format verb** — A placeholder in a `fmt.Printf` format string, like `%s`, `%d`, `%f`, `%.2f`, `%v`.

**`for`** — Go's only loop keyword. Covers traditional indexed loops, while-style loops, infinite loops, and range iteration.

**`range`** — Keyword that produces index/value pairs when iterating over slices, maps, strings, or channels.

**`switch`** — Multi-branch conditional. Does not fall through by default.

**`fallthrough`** — Explicit keyword to force fall-through in a `switch` case.

---

## Going Deeper

You now have the basic vocabulary: the file structure, the toolchain, the type system's primitives, and the three control-flow constructs. You can write, format, vet, and build a Go program from scratch.

**What to study to reinforce this rung:**

- The official Go Tour (`tour.golang.org`): the "Basics" section covers everything in this lesson interactively. Complete it; the exercises will catch any gaps.
- The `fmt` package documentation (`pkg.go.dev/fmt`): read through the full list of verbs and `Scan` variants. You will use this package constantly.
- `go help` in your terminal: run `go help run`, `go help build`, `go help fmt`. The built-in documentation is good.

**Practice exercises:**
1. Write a program that uses all seven basic types, prints each with `%v` and `%T`, and verifies the zero values match the table in this lesson.
2. Write a program that uses `iota` to define the days of the week, then uses a `switch` to print whether a given day number is a weekday or weekend.
3. Modify the temperature converter to also support Kelvin as an output format, selected by a command-line flag (look up `os.Args` to read arguments).

**Bridge to rung 2:**

Right now, your data (the temperature, the name) and your logic (the conversion function) are loose variables and free functions. The next rung introduces **structs** and **methods** — Go's way of grouping related data together and attaching behavior to it. You will take this CLI and refactor it so that a `Converter` struct holds the input and a method on that struct performs the conversion. That is where Go's object model begins.

---

*Rung 1 of 10 — Go: Language and Concurrency*
