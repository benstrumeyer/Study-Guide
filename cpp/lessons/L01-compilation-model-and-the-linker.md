# The Compilation Model and the Linker
> **The compiler never sees your program**: it sees one file at a time, in total isolation, and a separate tool staples the results together afterward.

**Tier:** Beginner  ·  **Lesson handle:** Build a three-file program (a header, its implementation, and a `main`) by hand with explicit `g++ -c` and link steps, then deliberately break it four ways — missing definition, duplicate definition, missing header guard, mismatched signature — and explain from the error text alone which phase failed and why.

---

## Intuition

Imagine a publishing house producing a technical manual. Twenty authors each write one chapter, working from home. They never meet. They never read each other's chapters.

Every author needs to refer to things defined elsewhere — "as described in the Widget Protocol (see Appendix B)." So the house sends every author the same set of **reference cards**: one-line summaries stating that the Widget Protocol exists and what its shape is. The card does not contain the protocol; it just promises that someone, somewhere, wrote it down. An author photocopies the cards they need and staples them to the front of their manuscript before writing.

Each author mails in a finished chapter. Every cross-reference is a **blank slot**: "insert page number for Widget Protocol here." The chapter is internally complete but full of holes.

Finally, a **binder** collects all twenty chapters, builds one master index of everything that was actually written, and fills in every blank slot by looking up the index. The binder does exactly two things badly, and they are the only two errors it can report:

- A slot references something no chapter ever wrote → **"undefined reference."**
- Two chapters both wrote the same section → **"multiple definition."**

Map it:

| Publishing house | C++ |
|---|---|
| One author's manuscript | One `.cpp` file |
| Reference card | A **declaration**, in a header |
| The actual written section | A **definition** |
| Photocopying cards onto the front | `#include` — literal text substitution |
| Manuscript + all stapled cards | A **translation unit** |
| Finished chapter with blank slots | An **object file** (`.o`) |
| The master index | The **symbol table** |
| The binder | The **linker** |
| "Exactly one chapter writes each section" | The **One Definition Rule** |

Two consequences fall straight out of the analogy, and they are the two things that confuse everyone arriving from C# or TypeScript:

1. **An author can be wrong about a card.** If your reference card says the Widget Protocol takes two pages by value but the author who wrote it wrote a version taking references, nobody notices until the binder can't find a match. Both manuscripts were internally consistent. The error appears at binding time, not writing time.
2. **The house re-photocopies every card for every author, every print run.** Twenty authors × the same 400 pages of reference cards = 8,000 pages parsed to produce twenty chapters. This is why C++ builds are slow.

---

## What's actually happening

### The four phases

Running `g++ main.cpp -o app` looks like one step. It is four, and each consumes and produces something different:

| Phase | Tool (GCC) | Input | Output | Sees |
|---|---|---|---|---|
| 1. Preprocess | `cpp` | `.cpp` + headers | One expanded `.cpp` (the TU) | Text only |
| 2. Compile | `cc1plus` | Translation unit | Assembly (`.s`) | One TU |
| 3. Assemble | `as` | Assembly | Object file (`.o`) | One TU |
| 4. Link | `ld` | All `.o` + libraries | Executable | All symbols, no types |

You can stop after any phase:

```
g++ -E main.cpp -o main.i     # preprocess only  -> the translation unit, as text
g++ -S main.cpp -o main.s     # stop after compile -> assembly
g++ -c main.cpp -o main.o     # stop after assemble -> object file
g++ main.o geometry.o -o app  # link only
```

Run `g++ -E` on a file that includes `<iostream>` and count the lines. It is well over 30,000. That is what the compiler actually parses to build a "hello world."

The critical property: **phase 2 runs once per `.cpp` file, in complete isolation.** The compiler compiling `main.cpp` has no idea `geometry.cpp` exists. It cannot look. This is the single structural fact that explains everything else in this lesson.

### The translation unit

A translation unit (TU) is one `.cpp` file *after* the preprocessor has recursively pasted in the full text of every header it includes. It is the unit of compilation. The compiler's entire universe.

```
        main.cpp                geometry.h              <cmath>
           |                        |                      |
           +----------- #include ---+---------- #include --+
           |
           v
    [ PREPROCESSOR ]  <- pastes text, recursively, no C++ understanding
           |
           v
   TRANSLATION UNIT (main.i) -- ~40,000 lines of pure text
           |
           v
    [ COMPILER ]  <- parses, type-checks, optimizes. Sees ONLY this TU.
           |
           v
       main.o
   +---------------------------+
   | SYMBOL TABLE              |
   |  T main                   |  T = defined here (in .text)
   |  U distance(Point const&, |  U = UNDEFINED: "someone else must supply this"
   |      Point const&)        |
   +---------------------------+
           |
           |    geometry.o
           |   +---------------------------+
           |   | SYMBOL TABLE              |
           |   |  T distance(Point const&, |
           |   |      Point const&)        |
           +---+---------------------------+
           |
           v
    [ LINKER ]  <- matches every U to exactly one T, across all .o files
           |          errors: unmatched U  -> "undefined reference"
           |                  two Ts       -> "multiple definition"
           v
        app (executable)
```

### `#include` is text substitution, and nothing more

This is not an import. It is not a module reference. The preprocessor opens the named file and pastes its bytes at that line. That is the whole feature.

```cpp
#include "geometry.h"   // search project dirs first, then system dirs
#include <cmath>        // search system dirs only
```

Because it is textual, `#include` is order-sensitive, it can be conditionally compiled, and pasting the same header twice pastes the same declarations twice — which is an error for anything that can only be declared once, like a `struct`.

**Coming from C#/TS:** In C#, `using System.Text;` does not copy anything; it tells the compiler which namespace to search in metadata it has already loaded. In TypeScript, `import { foo } from './bar'` creates a real module edge the compiler resolves and type-checks across. C++ has neither. There is no project-wide pass, no metadata, no module graph. `#include` is `cat`. C++20 added real modules, and six years later the ecosystem still has not moved to them (see L09) — the header model is what you will work in.

### Header guards

Since headers include other headers, the same header often gets pasted into one TU several times through different paths. A guard makes the second and later pastes expand to nothing:

```cpp
#ifndef GEOMETRY_H          // if this macro is not yet defined...
#define GEOMETRY_H          // ...define it, and include the body

struct Point { double x; double y; };

#endif                      // second paste: GEOMETRY_H is defined, body skipped
```

`#pragma once` does the same thing in one line. It is not in the standard but is supported by GCC, Clang, and MSVC, and works on file identity rather than a macro name — which means it cannot break from a name collision, but can theoretically confuse itself across symlinks or duplicated files. Both are fine. Pick one and be consistent; the codebase you join will have picked already.

Note what a guard protects: **one TU**. It does nothing across TUs. Every `.cpp` in your project gets its own fresh copy of the header. This is exactly why a definition in a header still causes a duplicate-symbol error at link time even with a perfect guard — a point that catches almost everyone.

### Declaration vs. definition

A **declaration** introduces a name and its type. A **definition** additionally supplies the thing itself: the body, the storage, the layout.

```cpp
// Declarations -- promise something exists elsewhere. Repeat freely.
double distance(const Point& a, const Point& b);
extern int g_counter;
class Widget;                          // forward declaration: "Widget is a class"

// Definitions -- produce the entity. Exactly one, program-wide.
double distance(const Point& a, const Point& b) { return 0.0; }   // has a body
int g_counter = 0;                                                // allocates storage
class Widget { int x; };                                          // gives the layout
```

The rule that follows: **headers carry declarations, `.cpp` files carry definitions.** Every violation of that rule needs a reason (and `inline`, below, is the reason).

Class definitions are the exception that looks like a contradiction. `class Widget { ... };` in a header *is* a definition, and it appears in every TU that includes it. This is legal: the ODR permits class definitions to be repeated across TUs as long as every copy is token-for-token identical — which the shared header guarantees. Member functions written inside the class body are implicitly `inline`, which is why they are legal there too.

### Forward declarations

If you only need to know a type *exists* — to declare a pointer or reference to it — you do not need its definition:

```cpp
class Widget;                  // forward declaration; layout unknown

class Engine {
    Widget* w_;                // fine: a pointer is 8 bytes regardless of Widget
    void use(Widget& x);       // fine: a reference needs no layout either
    // Widget  by_value_;      // ERROR: needs sizeof(Widget) -> needs the definition
};
```

You need the full definition to: create an object, know `sizeof`, access a member, or inherit. You do not need it to declare pointers/references or to name it in a function signature. Preferring forward declarations to `#include` in headers is one of the two cheapest ways to speed up a C++ build (the other is PIMPL; both in L09).

### The One Definition Rule

The contract that makes isolated compilation work:

1. Any TU may **declare** an entity any number of times.
2. A TU may **define** a given entity at most once.
3. The **whole program** must contain exactly one definition of every non-`inline` function and variable that is used.
4. Classes, `inline` functions, and templates may be defined in multiple TUs, but every definition must be **identical**. If they differ, the program is ill-formed **no diagnostic required** — the compiler and linker are allowed to say nothing and emit a broken binary.

Point 4 is where C++ hurts. Compile two `.cpp` files with different `-std` versions, different `-DNDEBUG`, or different optimization flags that alter a struct's layout, and each TU has a self-consistent but *different* idea of what a class looks like. They link without complaint. The program corrupts memory in production. This is the single most common cause of C++ crashes that make no sense, and it is why the whole codebase gets built with one flag set (L09).

### `inline`

`inline` does **not** mean "inline this function." It never really did; that decision belongs to the optimizer, which ignores your hint. What `inline` actually means is: **"this entity may be defined in multiple TUs; linker, pick one and discard the rest."**

It is an ODR modifier, not a performance modifier.

```cpp
// In a header, included by many .cpp files:
inline double square(double x) { return x * x; }   // OK: one copy per TU, linker merges
double cube(double x) { return x * x * x; }        // LINK ERROR: multiple definition
```

Since C++17 the same keyword works on variables, which finally made header-only globals practical:

```cpp
inline constexpr double kPi = 3.14159265358979323846;   // C++17: safe in a header
```

The linker merges duplicates by placing each `inline` entity in its own COMDAT/section group and keeping one. If the copies differ (because you compiled TUs with different flags), it keeps an arbitrary one and says nothing. ODR violation, no diagnostic.

### Object files, symbols, and name mangling

An object file is machine code plus a symbol table. Each symbol is either **defined** here or **undefined** (needed from elsewhere). `nm` prints it; `-C` demangles:

```
$ nm -C main.o | grep distance
                 U distance(Point const&, Point const&)     <- U: I need this

$ nm -C geometry.o | grep distance
0000000000000000 T distance(Point const&, Point const&)     <- T: I have this
```

Common codes: `T` text (defined function), `D` initialized data, `B` uninitialized data (BSS), `U` undefined, `W` weak (an `inline`/template instantiation — mergeable).

The linker works on **strings**. It does not know C++. It does not type-check. It matches `U` entries to `T` entries by exact name and reports failure. That is the whole job.

Which raises the question: C++ allows overloading. `add(int,int)` and `add(double,double)` are different functions with the same name. How does a string-matching linker keep them apart?

**Name mangling.** The compiler encodes the full signature into the symbol name. Under the Itanium C++ ABI (GCC and Clang on Linux/macOS), these are the actual mangled names — verified with `clang++ --target=x86_64-pc-linux-gnu` and `llvm-cxxfilt`:

| Source declaration | Mangled symbol |
|---|---|
| `int add(int, int)` | `_Z3addii` |
| `double add(double, double)` | `_Z3adddd` |
| `double distance(const Point&, const Point&)` | `_Z8distanceRK5PointS1_` |
| `double distance(Point, Point)` | `_Z8distance5PointS_` |
| `Point midpoint(const Point&, const Point&)` | `_Z8midpointRK5PointS1_` |
| `extern "C" int c_add(int, int)` | `c_add` |

Read `_Z8distanceRK5PointS1_`: `_Z` marks a mangled name, `8distance` is an 8-character identifier, `RK5Point` is Reference-to-Konst-`Point`, and `S1_` is a back-reference substitution for the identical second parameter. The return type is *not* encoded for ordinary functions — which is exactly why you cannot overload on return type alone.

**This is the answer to "why can C++ overload but C cannot."** It is not a parser limitation. C emits `add` for a function named `add`, so two `add`s are two identical strings and the linker cannot distinguish them. C++ emits a different string per signature, so the linker separates them for free. Overloading is a *linker-level* feature enabled by mangling.

MSVC uses a completely different scheme (`?distance@@YANAEBUPoint@@0@Z` for the const-ref version — verified above with `llvm-nm`). Mangling is not standardized, which is a large part of why a library built with MSVC cannot link against one built with GCC.

### `extern "C"`

Mangling is also why C++ cannot call C directly without help. `libcurl` defines `curl_easy_init` and the symbol in the `.so` is literally `curl_easy_init`. If your C++ code declares it normally, the compiler emits a request for `_Z14curl_easy_initv` and the link fails.

`extern "C"` tells the compiler: use C linkage — do not mangle, use the C calling convention.

```cpp
extern "C" {
    int c_add(int a, int b);       // symbol emitted/requested as exactly "c_add"
}
```

This is why every C header meant for C++ consumers has the guard:

```c
#ifdef __cplusplus
extern "C" {
#endif
    /* ... C declarations ... */
#ifdef __cplusplus
}
#endif
```

The consequences follow directly: an `extern "C"` function **cannot be overloaded** (there would be one symbol name for two functions), and `extern "C"` is how you export a stable ABI — it is the mechanism behind every FFI boundary you have used, including .NET's `[DllImport]` and Node's N-API.

### Static vs. shared libraries

A library is just a bundle of object files.

| | Static (`.a`, `.lib`) | Shared (`.so`, `.dll`, `.dylib`) |
|---|---|---|
| What it is | An archive of `.o` files (`ar`) | A linkable image with its own symbol table |
| Link time | Needed members copied into your binary | Only a reference recorded |
| Load time | Nothing to do | Dynamic loader resolves symbols |
| Binary size | Larger | Smaller |
| Startup | Faster | Loader work per shared object |
| Ship a fix | Relink and redeploy everything | Drop in a new `.so` |
| ABI risk | Frozen at link time | Must stay compatible forever |
| Failure mode | Build-time error | Runtime error, on a customer's machine |

```
g++ -c geometry.cpp -o geometry.o
ar rcs libgeometry.a geometry.o                 # static archive
g++ main.o -L. -lgeometry -o app                # -l NAME finds libNAME.a / libNAME.so

g++ -shared -fPIC geometry.cpp -o libgeometry.so   # shared object
```

One gotcha with real consequences: for static libraries, **link order matters**. Traditional Unix linkers process the command line left to right, keeping a running set of undefined symbols, and only pull an archive member if it resolves something *currently* undefined. So `g++ -lgeometry main.o` fails where `g++ main.o -lgeometry` succeeds — at the point the linker read the archive, nothing needed it yet. Libraries go **after** the objects that use them. This trips up everyone once.

ClickHouse and much of Google's internal build link statically on purpose: it eliminates the "wrong `.so` on the deploy host" class of failure entirely, at the cost of binary size. Most Linux distributions do the opposite, because a security fix in one shared library patches every consumer at once.

### Why C++ builds are slow

Four compounding causes, in rough order of impact:

1. **Textual re-parsing.** Every TU re-preprocesses and re-parses every header it touches. 200 `.cpp` files each pulling in 40,000 lines of headers is 8 million lines parsed per clean build. There is no cached module metadata as in C#.
2. **Template instantiation.** Templates are code *patterns* stamped out per type argument at every instantiation site, and the work is repeated per TU before the linker throws away the duplicates (L04).
3. **Optimization.** Real inlining and codegen are expensive at `-O2`, and LTO defers still more work to link time.
4. **Linking itself.** Single-threaded in traditional `ld`, resolving millions of symbols. (`lld` and `mold` are dramatically faster and are drop-in.)

The fixes are all about cutting the textual graph: forward declarations, PIMPL, precompiled headers, `ccache`, and eventually modules. L09 covers each.

---

## The workflow (copy this)

1. **Put declarations in the header.** Function signatures, class definitions, `extern` variable declarations, `inline` functions, templates.
2. **Guard every header.** `#pragma once` or `#ifndef`/`#define`/`#endif`. No exceptions.
3. **Put definitions in the `.cpp`.** Function bodies, variable storage. If a definition must live in a header, mark it `inline`.
4. **Forward declare instead of including**, whenever you only need a pointer or reference.
5. **Compile each `.cpp` to a `.o` separately**, with `-c`. This is what your build system parallelizes.
6. **Link all `.o` files together**, libraries last.
7. **Read the error prefix first.** `error:` with a file and line number is the compiler — a syntax or type problem inside one TU. `undefined reference` / `multiple definition` from `ld` is the linker — a symbol problem across TUs. These are different failures with different causes, and telling them apart instantly is the skill this lesson is for.
8. **When a linker error makes no sense, look at the symbols.** `nm -C the_file.o | grep the_name` on both sides. Compare what is `U` against what is `T`. The mismatch is always visible.

```mermaid
flowchart TD
    A["Build failed"] --> B{"Error has a file:line<br/>and starts with 'error:'?"}
    B -->|"yes"| C["Compiler failure, one TU<br/>syntax, type, or redefinition<br/>(break 3)"]
    B -->|"no — mentions 'ld' or 'collect2'"| D{"Message says<br/>'undefined reference'?"}
    D -->|"yes"| E["Missing definition<br/>(breaks 1 and 4)<br/>check: .cpp in the build?<br/>-l flag present and AFTER the .o?<br/>signature matches the definition exactly?"]
    D -->|"no — says 'multiple definition'"| F["Duplicate strong symbol<br/>(break 2)<br/>check: non-inline function<br/>defined in a header?"]
```

*Which phase failed, read from the error text alone.*

---

## Produce the artifact

Three files. Build them by hand, then break them four ways.

**`geometry.h`** — declarations only, guarded.

```cpp
#ifndef GEOMETRY_H
#define GEOMETRY_H

// A class definition. Legal in a header and repeated in every TU that
// includes it -- the ODR allows this because every copy is token-identical.
struct Point { double x; double y; };

// A DECLARATION. No body. Promises that some other TU defines this.
// Compiling main.cpp against this emits an undefined symbol 'U'.
double distance(const Point& a, const Point& b);

// A DEFINITION in a header -- legal ONLY because of `inline`, which tells
// the linker "expect copies of this in many object files; keep one."
// Drop the `inline` and the link fails with 'multiple definition'.
inline Point midpoint(const Point& a, const Point& b) {
    return Point{(a.x + b.x) / 2.0, (a.y + b.y) / 2.0};
}

#endif  // GEOMETRY_H
```

**`geometry.cpp`** — the definition.

```cpp
#include "geometry.h"   // this TU sees the declaration it is about to satisfy
#include <cmath>

// THE definition of distance(). Exactly one of these exists program-wide.
// Emits a defined symbol 'T' into geometry.o.
double distance(const Point& a, const Point& b) {
    const double dx = a.x - b.x;
    const double dy = a.y - b.y;
    return std::sqrt(dx * dx + dy * dy);
}
```

**`main.cpp`** — the consumer.

```cpp
#include "geometry.h"   // pasted here verbatim. main.cpp has NO idea geometry.cpp exists.
#include <cstdio>

int main() {
    const Point a{0.0, 0.0};
    const Point b{3.0, 4.0};

    const Point m = midpoint(a, b);   // inline: body is right here in this TU

    // distance() is only DECLARED here. The compiler type-checks the call
    // against the declaration, emits a call to an undefined symbol, and
    // trusts the linker to find the body. It never verifies that it exists.
    std::printf("distance = %.3f\n", distance(a, b));
    std::printf("midpoint = (%.3f, %.3f)\n", m.x, m.y);
    return 0;
}
```

**Build it by hand, one phase at a time:**

```
$ g++ -std=c++17 -Wall -Wextra -c geometry.cpp -o geometry.o
$ g++ -std=c++17 -Wall -Wextra -c main.cpp     -o main.o
$ g++ geometry.o main.o -o app
$ ./app
distance = 5.000
midpoint = (1.500, 2.000)
```

*(Verified: this compiles clean and produces exactly this output. The error text below is GNU `ld` as produced by `g++` on Linux; Clang/`lld` and MSVC word the same failures differently but the mechanism and the phase are identical.)*

### Step-by-step trace

1. `g++ -c geometry.cpp` preprocesses: `geometry.h` and `<cmath>` are pasted in, producing a TU of ~30,000 lines.
2. It compiles that TU alone, emitting `geometry.o` with `T distance(Point const&, Point const&)` defined. `midpoint` may also appear, as a **weak** symbol (`W`) because it is `inline`.
3. `g++ -c main.cpp` does the same independently. `main.o` gets `T main`, plus `U distance(Point const&, Point const&)` — undefined. `midpoint` was inlined or emitted weakly; either way `main.o` is self-sufficient for it.
4. Neither compiler invocation checked the other. Both would have succeeded even if `distance` were never defined anywhere.
5. `g++ geometry.o main.o -o app` runs the linker. It builds the master symbol table, finds `main.o`'s `U distance(...)`, matches it to `geometry.o`'s `T distance(...)` — byte-identical mangled strings — and patches the call site with the real address.
6. The two weak `midpoint` copies are merged; one survives.
7. The C runtime startup object and `libstdc++` are linked in automatically, `_start` is wired to call `main`, and the executable is written.

### Break it 1: missing definition (LINK phase)

Link `main.o` alone, without `geometry.o`:

```
$ g++ main.o -o app
/usr/bin/ld: main.o: in function `main':
main.cpp:(.text+0x2f): undefined reference to `distance(Point const&, Point const&)'
collect2: error: ld returned 1 exit status
```

**Which phase:** the linker (`ld` in the prefix, `collect2` at the end, no line number in *your* source). **Why:** `main.o` has `U distance(...)` and nothing supplies a `T`. The demangled signature in the message tells you exactly which overload is missing. In real life this is almost always: you forgot to add the `.cpp` to your build, you forgot a `-l` for a library, or you declared a function and never wrote it.

### Break it 2: duplicate definition (LINK phase)

Delete `inline` from `midpoint` in the header:

```
$ g++ geometry.o main.o -o app
/usr/bin/ld: main.o: in function `midpoint(Point const&, Point const&)':
main.cpp:(.text+0x0): multiple definition of `midpoint(Point const&, Point const&)';
  geometry.o:geometry.cpp:(.text+0x0): first defined here
collect2: error: ld returned 1 exit status
```

**Which phase:** the linker again. **Why:** the header was pasted into two TUs, so each emitted a strong `T midpoint`. Two `T`s for one name violates the ODR. **Note what the header guard did not do:** it worked perfectly — it just only protects *within* one TU. This is the error that teaches the difference between "included twice in one file" and "included by two files," and it is the reason `inline` exists.

### Break it 3: missing header guard (COMPILE phase)

Strip the guard and include the header twice in one file:

```
$ g++ -std=c++17 -c b3.cpp -o b3.o
In file included from b3.cpp:2:
geometry.h:3:8: error: redefinition of 'struct Point'
    3 | struct Point { double x; double y; };
      |        ^~~~~
In file included from b3.cpp:1:
geometry.h:3:8: note: previous definition of 'struct Point'
```

**Which phase:** the compiler — `error:` with a file, line, column, and a source caret. **Why:** the text was pasted twice into one TU, so the compiler read two definitions of `Point` in a single file. Note the contrast with break 2: this is the *same* conceptual mistake (two definitions) caught in a *different* phase, because it happened inside one TU rather than across two. "In file included from ..." is the include chain — read it bottom-up to find how the header got pasted twice.

### Break it 4: mismatched signature (LINK phase) — the subtlest correctness point

Change only the **declaration** in the header to take its parameters by value, leaving the definition in `geometry.cpp` taking `const&`:

```cpp
double distance(Point a, Point b);          // header now says: by value
// geometry.cpp still defines: double distance(const Point&, const Point&)
```

Both files still compile **completely clean, with no warning**:

```
$ g++ -std=c++17 -Wall -Wextra -c geometry.cpp -o geometry.o   # OK
$ g++ -std=c++17 -Wall -Wextra -c main.cpp     -o main.o       # OK
$ g++ geometry.o main.o -o app
/usr/bin/ld: main.o: in function `main':
main.cpp:(.text+0x2f): undefined reference to `distance(Point, Point)'
collect2: error: ld returned 1 exit status
```

The symbol tables show it exactly:

```
$ nm -C main.o | grep distance
                 U distance(Point, Point)                    <- what main WANTS
$ nm -C geometry.o | grep distance
0000000000000000 T distance(Point const&, Point const&)      <- what geometry HAS
```

**Which phase:** the linker. **Why this is the important one:** each TU was internally consistent, so neither compiler run had any basis to complain. `main.cpp` type-checked the call against the by-value declaration and emitted `_Z8distance5PointS_`. `geometry.cpp` defined `_Z8distanceRK5PointS1_`. Two different strings. The linker cannot know they were *meant* to be the same function — it does not know C++, only string matching.

The lesson generalizes: **a signature mismatch across TUs cannot be a compile error, structurally.** No phase ever sees both files. And note the tell — an `undefined reference` to a function you *know* you wrote means the signature you wrote is not the signature being requested. Read the demangled signature in the error character by character against your definition; the difference is always there (a missing `const`, `int` vs `size_t`, a missing `&`, the wrong namespace, or a member function you forgot to qualify with `ClassName::`).

This is also the mechanism behind the ODR violations of L09: mismatches that mangling *doesn't* catch (different `-std`, different `NDEBUG`) link silently and corrupt memory instead.

---

## Pitfalls

### 1. Defining a non-`inline` function in a header

**Symptom:** `multiple definition of 'foo()'; first defined here` — and only once a *second* `.cpp` includes the header. It builds fine until a colleague uses your header.

**What happens:** The header is pasted into every including TU, each emitting a strong definition of the same symbol. The ODR requires exactly one program-wide.

**Fix:** Move the body to a `.cpp`, or mark it `inline`. Member functions defined inside a class body are already implicitly `inline`, which is why those are fine. For `constexpr`/`const` globals in headers, use `inline constexpr` (C++17).

---

### 2. Reading `undefined reference` as a compile error

**Symptom:** You stare at the header, confirm the function is declared, and cannot understand what the compiler wants.

**What happens:** It is not the compiler. The declaration is fine — that is the point. The *definition* is missing from the link.

**Fix:** Read the prefix. `ld` / `collect2` / no source line = linker. Then check, in order: did you add the `.cpp` to the build; did you pass the `-l` for the library; does the definition's signature exactly match the declaration (break 4).

---

### 3. Library link order

**Symptom:** `undefined reference` to a library function you definitely linked, with the `-l` right there on the command line.

**What happens:** Traditional Unix linkers scan left to right and only extract an archive member if it resolves a *currently* undefined symbol. `-lfoo` placed before the object that needs it is read when nothing needs it yet, and discarded.

**Fix:** Put libraries **after** the objects that use them: `g++ main.o -lfoo`, never `g++ -lfoo main.o`. For mutually dependent static libraries, repeat them or use `-Wl,--start-group ... -Wl,--end-group`.

---

### 4. Include guard name collision

**Symptom:** A header's contents silently vanish; you get `error: 'Point' was not declared in this scope` for a type whose header you definitely included.

**What happens:** Two different headers used the same guard macro (`#ifndef UTILS_H` is a popular choice). The first one defines the macro; the second one's body is skipped entirely.

**Fix:** Use `#pragma once`, or make guard macros path-qualified and unique (`MYPROJECT_GEOMETRY_GEOMETRY_H`). This bug is nastier than it sounds because the error points at the *use* site, nowhere near the cause.

---

### 5. Expecting the compiler to catch a cross-TU mismatch

**Symptom:** A signature, a class layout, or an enum's underlying type disagrees between two files, and nothing complains until link time — or, worse, never.

**What happens:** No phase ever sees two TUs at once. Mangling catches *function signature* mismatches at link time. It does not catch class-layout mismatches: if two TUs see different definitions of the same class (different `#define`s, different `-std`, a header edited but only one file rebuilt), they link cleanly and disagree about member offsets at runtime.

**Fix:** One source of truth per declaration — always a shared header, never a hand-copied declaration. Build the whole project with identical flags. Never hand-edit a build's object files; a stale `.o` against an updated header is exactly this bug (`make clean` when things get surreal).

---

### 6. Missing `extern "C"` on a C library

**Symptom:** `undefined reference to 'curl_easy_init()'` — with the C++-style parentheses in the demangled output — despite `-lcurl`.

**What happens:** You declared the C function yourself, or included a C header lacking the `__cplusplus` guard. The compiler mangled the name; the `.so` exports it unmangled. Different strings.

**Fix:** Wrap the include in `extern "C" { ... }`, or better, use the vendor header (proper C headers already have the guard). The demangled-looking name in the error is the tell: the linker demangled it for the message, which proves your side mangled it.

---

### 7. `inline` treated as a performance hint

**Symptom:** Someone sprinkles `inline` on everything to "make it fast," or removes it and gets link errors they cannot explain.

**What happens:** `inline` is an ODR modifier meaning "duplicate definitions across TUs are permitted; merge them." Any inlining hint is vestigial and ignored by modern optimizers, which decide from cost models. Conversely, a function *is* inlinable across TU boundaries only with LTO, regardless of the keyword.

**Fix:** Use `inline` when and only when a definition lives in a header. For actual inlining, put the body where the optimizer can see it (header or LTO) and measure (L10).

---

### 8. `#include` cycles and missing forward declarations

**Symptom:** `error: 'Engine' has not been declared`, or an incomplete-type error, in code that looks correct — often after adding one new include.

**What happens:** `a.h` includes `b.h` which includes `a.h`. The guard correctly stops the infinite recursion, but that means one of them gets a *partially expanded* version of the other, and whichever declaration you needed is not there yet.

**Fix:** Break the cycle with a forward declaration (`class Engine;`) and move the `#include` into the `.cpp`. If you need a member by value (which requires the full definition), you have a genuine design cycle; PIMPL (L09) is the standard escape.

---

## Terms used

**translation unit (TU)**
One `.cpp` file after preprocessing — the file plus the recursive text of every header it includes. The unit of compilation and the compiler's entire universe.

**preprocessor**
The text-substitution phase. Handles `#include`, `#define`, `#ifdef`. Understands no C++; it manipulates tokens.

**declaration**
Introduces a name and its type without producing the entity. May be repeated any number of times in a TU.

**definition**
Produces the entity: a function body, a variable's storage, a class's layout. Subject to the ODR.

**One Definition Rule (ODR)**
Exactly one definition of each non-`inline` function/variable across the program; class/`inline`/template definitions may repeat across TUs only if token-identical. Violations are often ill-formed *no diagnostic required*.

**header guard**
`#ifndef`/`#define`/`#endif` (or `#pragma once`) preventing a header's text from being pasted twice into a single TU. Has no effect across TUs.

**forward declaration**
Naming a type without defining it (`class Widget;`). Sufficient for pointers and references; not for by-value members, `sizeof`, member access, or inheritance.

**`inline`**
A linkage modifier permitting multiple identical definitions across TUs, of which the linker keeps one. Not a request to inline code. Applies to variables since C++17.

**object file (`.o`)**
Compiled machine code for one TU plus a symbol table of what it defines and what it needs. Not executable.

**symbol**
A named entry in an object file's table — a function or variable. Either defined (`T`/`D`/`B`/`W`) or undefined (`U`).

**symbol table**
The index of symbols in an object file or library. What `nm` prints and what the linker matches on.

**name mangling**
Encoding a function's full signature into its symbol name (`_Z3addii`). Enables overloading at the linker level. Not standardized — GCC/Clang use the Itanium ABI, MSVC uses its own.

**`extern "C"`**
Suppresses mangling and uses C calling conventions, so the symbol is emitted verbatim. Required to call C libraries; the mechanism behind every FFI boundary. Such functions cannot be overloaded.

**linker**
The program (`ld`, `lld`, `mold`) that matches every undefined symbol to exactly one definition across all objects and libraries, then produces an executable. Matches strings; does no type-checking.

**undefined reference**
Linker error: a symbol is needed but no object or library defines it. Means "declared but never defined, or you forgot to link the file that defines it."

**multiple definition**
Linker error: two objects define the same strong symbol. Usually a non-`inline` definition in a header.

**static library (`.a`)**
An archive of object files. Members are copied into the executable at link time. Link order matters.

**shared library (`.so`/`.dll`)**
A separately loadable image whose symbols are resolved by the dynamic loader at startup. Smaller binaries, deferred failures, ABI obligations.

**ABI (Application Binary Interface)**
The binary contract: calling conventions, name mangling, class layout, exception mechanics. Mismatched ABIs link and then corrupt.

**weak symbol (`W`)**
A mergeable definition, emitted for `inline` functions and template instantiations. The linker keeps one copy and discards the rest.

---

## Going deeper

### The mental model to keep

The single sentence worth memorizing: **the compiler compiles one file at a time and knows nothing about any other file; the linker matches strings and knows nothing about C++.** Every confusing build error in this language is downstream of one of those two facts. When something makes no sense, ask which one it is.

### What C# and TypeScript gave you that is now gone

| | C# | TypeScript | C++ |
|---|---|---|---|
| Unit the compiler sees | Whole project (all files) | Module graph, type-checked across | One TU, in isolation |
| Reuse mechanism | `using` + assembly metadata | `import` (real module edges) | `#include` (text paste) |
| Duplicate symbols | Impossible by construction | Impossible by construction | Your problem (ODR) |
| Cross-file signature mismatch | Compile error | Compile error | Link error, or silent corruption |
| Build speed | Fast (metadata cached) | Fast | Slow (re-parse everything) |
| Overload resolution | Compiler + metadata | Compiler | Compiler + **linker via mangling** |

The one thing you gain for all this pain: because each TU is compiled to real machine code with full type knowledge, C++ has no runtime type metadata cost, no JIT warmup, and no reflection tax. The isolation that hurts is the same isolation that makes the output fast. That trade is the language in miniature.

### Try these

- Run `g++ -E main.cpp | wc -l` on a file that includes `<iostream>`. Then add `<vector>` and `<string>` and run it again. That growth is your build time.
- `nm -C` every `.o` in a project you have built and find one `U` you did not expect.
- `echo '_Z8distanceRK5PointS1_' | c++filt` — then try mangling a few signatures in your head and check yourself.
- Take a header in any C++ project, replace an `#include` with a forward declaration, and see if it still builds. Notice how often it does.

### Further reading

- [Ian Lance Taylor, "Linkers" (20-part series)](https://www.airs.com/blog/archives/38) — by the author of the gold linker. The definitive explanation of what linkers actually do, from someone who wrote one. Start here if any of this felt hand-wavy.
- [Itanium C++ ABI: mangling specification](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#mangling) — the actual grammar behind `_Z8distanceRK5PointS1_`. Skim the substitution rules and the mangled names stop looking like noise.
- [cppreference: The One Definition Rule](https://en.cppreference.com/w/cpp/language/definition) — the precise wording, including the exact conditions under which repeated definitions are permitted. Worth reading once carefully; almost everyone's mental model of the ODR is looser than the real rule.
- [Ulrich Drepper, "How To Write Shared Libraries"](https://www.akkadia.org/drepper/dsohowto.pdf) — long, dense, and the best explanation of what actually happens at load time, symbol visibility, and why `-fvisibility=hidden` matters. Read it when you hit L09.
- [cppreference: `inline` specifier](https://en.cppreference.com/w/cpp/language/inline) — confirms in the normative text that `inline` is about linkage rather than inlining, which is worth seeing in print given how universally the keyword is misread.
- [Matt Godbolt's Compiler Explorer](https://godbolt.org/) — paste any snippet and watch the assembly and symbol names appear. The fastest way to make mangling, `inline`, and codegen concrete. Use it constantly for the rest of this guide.

### Bridge to L02

You now know that the compiler sees one file at a time and that the linker staples the results together by name. That dismantles the fourth of the four false assumptions from the guide's intro — *that the compiler sees your whole program*. It does not.

L02 takes on the first and biggest: **that a variable is a handle to an object**. In C# and TypeScript, `auto a = b` on a class type gives you two names for one object. In C++ it gives you two objects, because a variable *is* the object — its bytes live where you declared them, and assignment copies every one of them, recursively, invoking copy constructors all the way down. That single inversion drives the language's performance model, its API conventions (`const&` everywhere), and its worst bugs (the dangling reference that compiles, runs, and returns the right answer on your machine).

You will instrument a class so it announces every copy, move, and destruction, then predict the exact output before running it — including the place where C++17's guaranteed copy elision removes a copy you were sure would happen.

The mental leap from L01 to L02 is from *"where does my code live"* to *"where does my data live, and who owns it."*
