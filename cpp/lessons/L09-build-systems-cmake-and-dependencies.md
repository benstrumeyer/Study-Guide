# Build Systems, CMake, and Dependencies
> **Targets carry their own requirements**: a C++ build is a graph of targets that each declare what their consumers need, and every bug in this layer comes from a requirement that leaked or a flag that did not match.

**Tier:** Expert  ·  **Lesson handle:** Build a CMake project with a library target and a consuming executable, get the `PUBLIC`/`PRIVATE` boundary right (prove it by making a header-only dependency correctly propagate), pull in one third-party dependency, and set up `ccache` plus a warnings-as-errors CI configuration.

---

## Intuition

Think about a commercial kitchen supply company that builds custom equipment. You order a proofing cabinet. It arrives, and taped to the crate are three kinds of paperwork.

The first is **installation requirements**: this cabinet needs a 240V circuit and 30 inches of clearance. You, the customer, must satisfy these. They are part of the deal — if you ignore them, nothing works. That is `PUBLIC`.

The second is a set of **internal build notes**: the welder used a particular brand of stainless steel, and the wiring harness came from a specific supplier. You do not care. You will never see the harness. Requiring you to stock that steel would be absurd. That is `PRIVATE`.

The third is a **spec sheet for a bracket** the company designs but does not itself install: "if you mount this, use M8 bolts." They impose the requirement without consuming it themselves. That is `INTERFACE`.

Now the failure mode. Suppose the supply company, instead of taping requirements to each crate, mails a single memo to the whole industrial park: "everyone rewire to 240V." Every business in the park is now affected by a decision that belonged to one cabinet. That is what `include_directories()` and `add_definitions()` do — directory-scoped commands that broadcast into every target defined below them, including third-party code you pulled in and did not write.

And the failure mode that actually kills you: two crates arrive, both labeled "proofing cabinet, model 7." One was built to the 2019 spec, one to the 2024 spec. The bolt patterns differ by 2mm. They fit together well enough to bolt down. Six months later the frame cracks. Nobody who assembled it did anything visibly wrong. That is an **ODR violation from mismatched flags** — the single most common cause of C++ crashes that make no sense.

Map it:

- **Crate** → a CMake target (`add_library` / `add_executable`).
- **Installation requirements** → `PUBLIC` usage requirements (include dirs, compile definitions, linked libraries).
- **Internal build notes** → `PRIVATE`.
- **Bracket spec sheet** → `INTERFACE`.
- **Park-wide memo** → directory-scoped legacy commands.
- **Two model-7s built to different specs** → two translation units compiled with different `-std`, `-D`, or standard library, linked without complaint.

---

## What's actually happening

### Why there is no `npm install`

Be honest about this: C++ has no standard package manager, no standard build system, and no standard ABI. This is a real, structural cost of the language. It is not a gap in your knowledge that will close once you learn the trick. There is no trick.

Compare what you already know:

| | Node / npm | .NET / NuGet | C++ |
|---|---|---|---|
| Standard package manager | yes (npm/pnpm/yarn, one registry) | yes (NuGet) | **none** |
| Standard build tool | `npm run` + tsc/bundler | `dotnet build` (MSBuild) | **none** (CMake is de facto, not de jure) |
| Package artifact | source / JS | portable IL, one build | **platform + compiler + flags + stdlib specific** |
| Resolves transitive deps | yes | yes | **no** (CMake does not fetch anything by itself) |
| Binary compatibility across compilers | n/a | guaranteed by the CLR | **no such guarantee** |

The last row is the load-bearing one. A NuGet package ships IL that any conforming .NET runtime executes. A C++ binary package is pinned to a compiler, a compiler version, a set of flags, a standard library implementation, and a platform — and there is no metadata in the linker that checks any of it. That is precisely **why vcpkg and Conan build from source by default**: shipping prebuilt C++ binaries that work everywhere is not a solved problem, and mostly not a solvable one.

Also worth internalizing coming from C#: C# has no headers, no One Definition Rule, and no linker in this sense. The C# compiler sees your whole assembly. The C++ compiler sees one translation unit and nothing else, and a separate program staples the results together on trust.

### Targets and usage requirements

Modern CMake has exactly one idea, and everything else follows from it: **a target is a node in a graph, and it carries the requirements its consumers inherit.**

```cmake
add_library(geo_distance distance.cpp)

target_include_directories(geo_distance PUBLIC  include)      # consumers need this
target_compile_definitions(geo_distance PUBLIC  GEO_HAS_HAVERSINE=1)
target_link_libraries(geo_distance      PRIVATE fmt::fmt)     # consumers do not
target_compile_features(geo_distance    PUBLIC  cxx_std_20)   # our header needs C++20
```

The three keywords answer one question: **who needs this — me, my consumers, or both?**

| Keyword | Applies to the target itself | Propagates to consumers | Use when |
|---|---|---|---|
| `PRIVATE` | yes | no | implementation detail — only your `.cpp` mentions it |
| `PUBLIC` | yes | yes | your **header** mentions it, so consumers need it too |
| `INTERFACE` | no | yes | you do not compile anything (header-only libs, flag bundles) |

The mechanical rule that gets it right nearly every time: **if the type, macro, or include appears in your public header, it is `PUBLIC`. If it appears only in your `.cpp`, it is `PRIVATE`.**

Propagation is transitive and computed at generate time. If `app` links `geo_distance`, and `geo_distance` declares `PUBLIC` include dirs, `app` gets those `-I` flags without ever naming them. If `geo_distance` links `fmt::fmt` `PRIVATE`, `app` gets *no* fmt include dirs — but it still links `libfmt.a`, because a static library does not contain its dependencies; the final link needs those symbols. CMake models this by propagating the private dependency wrapped in `$<LINK_ONLY:...>`. Compile requirements stop at the boundary; link requirements do not. That distinction is the single subtlest thing in this lesson, and we return to it below.

### Why the legacy directory-scoped commands are traps

```cmake
# DO NOT DO THIS
include_directories(${CMAKE_SOURCE_DIR}/include)
add_definitions(-DNDEBUG -DUSE_FAST_PATH)
link_libraries(pthread)
add_compile_options(-Werror)
```

These do not attach to a target. They attach to the **current directory and every directory added below it**, and they apply to every target created after the call. Three consequences:

1. **They leak into third-party code.** `add_compile_options(-Werror)` at the top level means the fmt you pulled in via `FetchContent` is now built with your warning settings. A new fmt release with one benign warning breaks your build, in code you do not own.
2. **They are invisible in the target definition.** Nothing in `add_library(geo_distance ...)` tells a reader that `-DUSE_FAST_PATH` is on. You have to go read every ancestor `CMakeLists.txt`.
3. **They do not export.** A consumer installing your library gets none of it, so your library works in-tree and fails everywhere else.

The modern replacement for "flags I want on all *my* targets" is an `INTERFACE` library used as a bundle:

```cmake
add_library(geo_options INTERFACE)
target_compile_options(geo_options INTERFACE -Wall -Wextra -Werror)
# then, explicitly, per target you own:
target_link_libraries(geo_distance PRIVATE geo_options)
```

Now `-Werror` reaches exactly the targets you opted in, and fmt builds with its own flags.

### Generator expressions, briefly

CMake runs in two phases: **configure** (your `CMakeLists.txt` executes, once) and **generate** (per-configuration build files are written). Generator expressions are `$<...>` snippets evaluated at generate time, which is the only point where the compiler, the configuration (`Debug`/`Release`), and the consumer are all known.

```cmake
target_compile_options(geo_options INTERFACE
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wall;-Wextra;-Wpedantic>
  $<$<CXX_COMPILER_ID:MSVC>:/W4>
)
target_compile_definitions(app PRIVATE $<$<CONFIG:Debug>:GEO_VERBOSE=1>)
```

An `if(CMAKE_BUILD_TYPE STREQUAL "Debug")` in your `CMakeLists.txt` is **wrong for multi-config generators** (Visual Studio, Ninja Multi-Config), because at configure time the configuration is not chosen yet. `$<CONFIG:Debug>` is right. This is a real bug, not a style preference.

The other one you will see constantly:

```cmake
target_include_directories(geo_distance PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
```

The header path is different in the build tree than after `install`. This expresses both without hardcoding either.

### Static vs shared libraries, and what an ABI actually is

A **static library** (`.a`, `.lib`) is an archive of object files. The linker pulls out the members it needs and copies their code into your executable. No runtime dependency; larger binary; a rebuild of the library requires relinking everything.

A **shared library** (`.so`, `.dll`, `.dylib`) is loaded at runtime by the dynamic loader. One copy in memory across processes; you can ship a fix without relinking consumers — and that last property is the entire reason ABI matters.

An **ABI** (Application Binary Interface) is the set of machine-level contracts that two separately-compiled pieces of code must agree on:

- how names are mangled (`_ZN3geo12haversine_kmENS_5PointES1_`)
- how arguments are passed (registers vs stack), and how values are returned
- struct layout: field offsets, padding, alignment
- vtable layout and where the vptr lives
- exception unwinding tables
- and, crucially, the layout of every standard library type you pass across the boundary

Nothing checks any of this at link time. The linker matches **mangled names**. If two TUs agree on the name and disagree on the layout, it links, and it corrupts memory at runtime.

### Symbol visibility

By default on ELF platforms (Linux), every non-static symbol in a shared library is exported. That is the opposite of the Windows default (`__declspec(dllexport)` opt-in), and it is bad:

- link time grows with the size of the dynamic symbol table
- a symbol you never intended as API becomes one people depend on
- two libraries that both export `helper()` can interpose on each other — the first one loaded wins, silently

The fix:

```cmake
set_target_properties(geo_shared PROPERTIES
  CXX_VISIBILITY_PRESET hidden
  VISIBILITY_INLINES_HIDDEN ON)
```

which passes `-fvisibility=hidden -fvisibility-inlines-hidden`. Then you opt symbols back in explicitly with `__attribute__((visibility("default")))`, usually via a generated export header (`include(GenerateExportHeader)`). This makes ELF behave like Windows, which is what you wanted all along.

### ODR violations and ABI breaks from mismatched flags

This is the part of the lesson that earns the Expert tier. Read it twice.

The One Definition Rule says: exactly one definition of each entity across the program, and all definitions must be **token-for-token identical with the same meaning**. Violating it is undefined behavior, and — this is the killer — **no diagnostic is required**.

Here is the concrete, real, extremely common instance. libstdc++ has carried a dual ABI since GCC 5. The macro `_GLIBCXX_USE_CXX11_ABI` selects between the old copy-on-write `std::string` and the C++11-conforming SSO `std::string`. These have **different sizes and different layouts**.

Now consider:

```cpp
// config.hpp  — shared header, compiled into both TUs
struct Config {
    std::string name;   // layout depends on _GLIBCXX_USE_CXX11_ABI
    int         retries;
};
Config load(const char* path);
```

Build `libconfig.a` with `-D_GLIBCXX_USE_CXX11_ABI=0` (because some vendor blob required it), and build your application with the default `=1`.

What you might hope happens: a link error.

What actually happens: **it links**. `std::string` itself gets a different mangled name in the two ABIs (`std::__cxx11::basic_string` vs `std::basic_string`), so *direct* uses of `std::string` in a signature do produce the friendly `undefined reference to ... std::__cxx11::basic_string ...` error. But `Config` is your type. Its mangled name is `3Config` under both ABIs. The signature `_Z4loadPKc` matches. The linker is satisfied.

At runtime, the library writes `retries` at offset 32 and the application reads it at offset 8. You get a garbage retry count, or a heap corruption several function calls later, in code that is obviously correct. The stack trace points at the victim, never the culprit.

The same failure comes from every one of these mismatches:

| Mismatch | Why it breaks | Symptom |
|---|---|---|
| `_GLIBCXX_USE_CXX11_ABI` 0 vs 1 | `std::string` layout differs | corruption in any struct with a string member |
| `-D_GLIBCXX_DEBUG` on some TUs | debug containers are **different types with different layout** | corruption whenever a container crosses the boundary |
| `_GLIBCXX_ASSERTIONS` on some TUs | changes inline function bodies → ODR violation on those inlines | linker picks one arbitrarily; checks silently vanish or misfire |
| `-DNDEBUG` on some TUs | `assert` and any `#if NDEBUG` member vanish; class layout can change | classic "release-only" crash |
| Different `-std=` versions | layout/semantics of stdlib types changed between standards | works until it does not |
| libstdc++ linked with libc++ | entirely different implementations of every type | usually link errors, sometimes worse |
| Different `-O` levels | *usually fine* — optimization is not part of the ABI | not this one; do not chase it |

Note the last row. Optimization level is not an ABI break. Flags that change **declarations, macros, or types** are. That is the discriminator.

The defense is process, not vigilance:

1. One toolchain, one standard, one standard library, one set of ABI-relevant defines for the **entire** dependency graph, including third-party.
2. Build dependencies from source with your flags (this is what vcpkg and Conan do, and now you know why).
3. Put ABI-relevant defines on an `INTERFACE` target that every target links, so they cannot drift.
4. Do not accept prebuilt C++ binaries whose build flags you cannot state.

### Dependency management: the real tradeoff

There is no right answer. There is a right answer *for your constraints*.

| Approach | How it works | Pros | Cons | Reach for it when |
|---|---|---|---|---|
| **`find_package` + system packages** (apt, brew) | distro ships headers + prebuilt `.so`; CMake locates it | zero build cost; distro handles security updates | version is whatever the distro pinned; not reproducible; nonexistent on Windows; flags are the distro's, not yours | you target one distro and the dep is boring and stable (zlib, OpenSSL) |
| **`FetchContent`** | CMake clones a git repo at configure time and `add_subdirectory`s it | no extra tooling; dep builds with *your* compiler; trivially reproducible via a pinned tag | rebuilds from source per build tree; explodes on deps with bad CMake or deep transitive graphs; no version resolution | small dependency count, deps with decent modern CMake, you want zero tool install |
| **vcpkg** | manifest (`vcpkg.json`) + a port registry; builds from source into a triplet-specific tree; integrates via a CMake toolchain file | huge catalog; binary caching; strong Windows/MSVC story; deps built consistently | ports lag upstream; a version pin means pinning the whole registry commit; the triplet model is its own vocabulary | Windows or cross-platform, want breadth and low ceremony |
| **Conan** | `conanfile.py/txt`; real dependency resolver with per-package settings/options; generates CMake toolchain + config files | genuine version resolution and conflict handling; per-package options; good binary caching; usable for your *own* internal packages | most complexity and the steepest learning curve; recipe quality varies | large graphs, internal package registry, multiple configurations |
| **Vendoring (git submodule / copy)** | dependency source lives in your repo | maximum control; hermetic; you can patch it | you own updates and CVE tracking forever; submodules are a well-documented source of team pain | deps you must patch, or air-gapped/regulated builds |
| **Prebuilt binary blobs** | someone hands you a `.so` and a header | fast | you cannot state its flags — see the ODR table above | a vendor forces it; treat it as a liability and isolate it behind a C ABI |

Practical default for a new project in 2026: **`FetchContent` if you have a handful of well-behaved dependencies; vcpkg manifest mode if you have more than a handful or you ship on Windows; Conan when the graph gets political.** Whatever you pick, pin exact versions/commits, and never mix two of them for the same dependency.

### Toolchain files and cross-compilation

A toolchain file is a plain CMake script passed at the very first configure, before compiler detection:

```bash
cmake -S . -B build --toolchain cmake/aarch64-linux.cmake
```

```cmake
# cmake/aarch64-linux.cmake
set(CMAKE_SYSTEM_NAME      Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)
set(CMAKE_C_COMPILER   aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)
set(CMAKE_SYSROOT      /opt/sysroots/aarch64)
# look for programs on the host, but libs/headers only in the sysroot
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM BEFORE)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

Setting `CMAKE_SYSTEM_NAME` is what tells CMake it is cross-compiling (`CMAKE_CROSSCOMPILING` becomes true). The `FIND_ROOT_PATH_MODE` settings exist to stop CMake finding your host's `/usr/include` and producing an x86 header with an ARM compiler. vcpkg's integration is itself a toolchain file, which is why you chain it via `VCPKG_CHAINLOAD_TOOLCHAIN_FILE` rather than passing two.

### Why C++ builds are slow, and what actually fixes it

Two causes, and they compound:

1. **Textual inclusion.** `#include <vector>` is not an import; it is a paste. Every TU that includes it re-parses and re-semantically-analyzes the whole thing, plus everything it includes. A single `.cpp` including `<iostream>`, `<string>`, `<vector>`, and `<map>` is routinely a few hundred thousand lines *after* preprocessing. Multiply by every TU. Check it yourself: `g++ -E foo.cpp | wc -l`.
2. **Template instantiation.** `std::vector<Widget>` generates fresh machine code per type per TU. The linker later throws most of the duplicates away. You paid to produce them anyway.

What actually helps, roughly in order of leverage:

| Technique | What it does | Cost |
|---|---|---|
| **`ccache` / `sccache`** | caches preprocessed-input → object-file. A clean rebuild after a branch switch becomes ~free | none; wire it up today |
| **Forward declarations** | `class Widget;` in a header instead of `#include "widget.hpp"` — works whenever you only need a pointer/reference | discipline; you still include in the `.cpp` |
| **PIMPL** | move private members behind an opaque pointer so the header stops naming their types; consumers stop rebuilding when internals change | one heap allocation + one indirection per object; disables inlining across the boundary |
| **Precompiled headers** (`target_precompile_headers`) | parse the stable header set once, reuse the compiler's serialized AST | PCH invalidation rebuilds everything; hides missing includes from other build configs |
| **Unity builds** (`CMAKE_UNITY_BUILD`) | concatenate N `.cpp` files into one TU — parse headers once instead of N times | breaks on name collisions in anonymous namespaces; destroys incremental build granularity |
| **Modules** | actually fix the root cause: parse once, import a compiled artifact | see below |

`ccache` costs you one line and is a strict win:

```bash
cmake -S . -B build -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
```

### The honest state of C++20 modules in 2026

The facts, without spin:

- Modules are standardized (C++20) and implemented by GCC, Clang, and MSVC.
- CMake has had **non-experimental** support for C++20 named modules since **3.28**. All three major compilers implement P1689R5, the standardized dependency-scanning format that makes module builds tractable for a build system at all.
- `import std;` — the standard library as a named module, added in C++23 — is **still experimental in CMake as of 4.4**, gated behind `CMAKE_EXPERIMENTAL_CXX_IMPORT_STD` and the `CXX_MODULE_STD` target property.
- Adoption remains low. The reason is not compiler quality; it is that **the third-party library ecosystem has not shipped module interfaces**. If your dependency only offers headers, your build is a mixed build, and a mixed build keeps re-parsing those headers — so you pay the migration cost and keep most of the compile time.

The honest position for a new project in 2026: know the model, do not bet the build on it, and revisit when the libraries you actually depend on ship `.cppm` interfaces. The header model is not fixed yet. Saying otherwise is the kind of claim a C++ engineer will correct in one sentence.

### `compile_commands.json`

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

This writes a **compilation database**: a JSON array of `{directory, command, file}` for every TU. It is what `clangd` reads to know your include paths and defines, and what `clang-tidy` and `include-what-you-use` consume. Without it, `clangd` guesses, gets your flags wrong, and shows you red squiggles on correct code — which is the actual reason most "my C++ editor is useless" complaints exist.

Supported by the Makefile and Ninja generators. Symlink it to the source root so tools find it:

```bash
ln -sf build/compile_commands.json .
```

---

## The workflow (copy this)

1. **Start from targets, not directories.** Every `CMakeLists.txt` should be readable as: here are my targets, here is what each needs, here is what each gives its consumers. If a reader has to look upward to know a target's flags, you have already lost.

2. **Decide `PUBLIC` vs `PRIVATE` per requirement with the header test.** Named in my public header → `PUBLIC`. Named only in my `.cpp` → `PRIVATE`. No compiled sources at all → `INTERFACE`.

3. **Bundle your own flags in an `INTERFACE` target** (`geo_options`) and link it `PRIVATE` into targets you own. Never `add_compile_options` at directory scope.

4. **Pin every dependency to an exact tag or commit.** Add `SYSTEM` to `FetchContent_Declare` so the dependency's headers come in as `-isystem` and its warnings never trip your `-Werror`.

5. **Turn on `CMAKE_EXPORT_COMPILE_COMMANDS` and `ccache` on day one.** Both are one line. Both pay immediately.

6. **Make warnings errors in CI, not necessarily locally.** `-Wall -Wextra -Wpedantic` plus `-Werror` behind an option that CI sets. Locally, a warning you can build through is better than a wall you must edit around.

7. **Add a sanitizer build option, not a sanitizer build directory you edit by hand.** `-DGEO_SANITIZE=ON` in a separate build tree. Sanitizer flags must reach *every* TU in the link — this is the same "flags must match" rule as the ODR section.

8. **Write down the ABI contract for the project.** One compiler, one `-std`, one standard library, one set of ABI defines. If a dependency cannot meet it, isolate it behind a C ABI (`extern "C"`) or a subprocess.

---

## Produce the artifact

A complete, working project: a library target, a consuming executable, a `FetchContent` dependency, warnings-as-errors, a sanitizer option, and `compile_commands.json`. Every file is shown in full.

### Directory tree

```
geo/
├── CMakeLists.txt
├── app/
│   ├── CMakeLists.txt
│   └── main.cpp
└── src/
    ├── CMakeLists.txt
    ├── distance.cpp
    └── include/
        └── geo/
            └── distance.hpp
```

### `CMakeLists.txt` (top level)

```cmake
cmake_minimum_required(VERSION 3.28)
project(geo VERSION 0.1.0 LANGUAGES CXX)

# clangd / clang-tidy read this. Ninja and Makefile generators write it.
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Single-config generators default CMAKE_BUILD_TYPE to empty, which means
# "no optimization flags and no -g" -- almost never what anyone wants.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Build type" FORCE)
endif()

option(GEO_WERROR   "Treat warnings as errors"        OFF)
option(GEO_SANITIZE "Build with ASan + UBSan"         OFF)

# ---------------------------------------------------------------------------
# Third-party dependency, pinned to an exact tag.
# SYSTEM (CMake 3.25+) marks fmt's include dirs as -isystem, so fmt's own
# warnings can never trip our -Werror. This is why we do NOT use
# add_compile_options() at directory scope: it would inflict our flags on fmt.
# ---------------------------------------------------------------------------
include(FetchContent)
FetchContent_Declare(fmt
  GIT_REPOSITORY https://github.com/fmtlib/fmt.git
  GIT_TAG        12.2.0
  GIT_SHALLOW    TRUE
  SYSTEM)
FetchContent_MakeAvailable(fmt)

# ---------------------------------------------------------------------------
# Flag bundle. An INTERFACE library compiles nothing; it exists purely to
# carry usage requirements. Targets we own link it PRIVATE, so these flags
# reach exactly the code we wrote and nothing else.
# ---------------------------------------------------------------------------
add_library(geo_options INTERFACE)

target_compile_options(geo_options INTERFACE
  $<$<CXX_COMPILER_ID:GNU,Clang,AppleClang>:-Wall;-Wextra;-Wpedantic;-Wshadow>
  $<$<AND:$<CXX_COMPILER_ID:GNU,Clang,AppleClang>,$<BOOL:${GEO_WERROR}>>:-Werror>
  $<$<CXX_COMPILER_ID:MSVC>:/W4>
  $<$<AND:$<CXX_COMPILER_ID:MSVC>,$<BOOL:${GEO_WERROR}>>:/WX>)

if(GEO_SANITIZE)
  if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    # These must reach EVERY translation unit in the final link, and the link
    # step itself. Half-sanitized binaries fail in confusing ways -- the same
    # "flags must match across TUs" rule that causes ODR/ABI breaks.
    target_compile_options(geo_options INTERFACE
      -fsanitize=address,undefined -fno-omit-frame-pointer -g)
    target_link_options(geo_options INTERFACE
      -fsanitize=address,undefined)
  else()
    message(WARNING "GEO_SANITIZE is only wired for GCC/Clang; ignoring.")
  endif()
endif()

add_subdirectory(src)
add_subdirectory(app)
```

### `src/CMakeLists.txt`

```cmake
add_library(geo_distance distance.cpp)

# Namespaced alias: consumers write geo::distance. If they typo it, CMake
# errors at configure time, because a name with :: cannot be a bare filename.
add_library(geo::distance ALIAS geo_distance)

# PUBLIC: our header lives here, so consumers need this on their include path.
# The two generator expressions give the right answer in the build tree and
# after install(), which are different directories.
target_include_directories(geo_distance PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)

# PUBLIC: distance.hpp is compiled into every consumer, so if the header needs
# C++20, consumers need C++20. (If only distance.cpp needed it: PRIVATE.)
target_compile_features(geo_distance PUBLIC cxx_std_20)

# PUBLIC: main.cpp tests this macro with #if, so it must reach main.cpp.
target_compile_definitions(geo_distance PUBLIC GEO_HAS_HAVERSINE=1)

# PRIVATE: only distance.cpp includes <fmt/format.h>. Nothing in our header
# mentions fmt, so no consumer should ever see fmt's include path.
target_link_libraries(geo_distance PRIVATE fmt::fmt)

# PRIVATE: our warning/sanitizer choices are ours. We do not inflict -Werror
# on anyone who links us.
target_link_libraries(geo_distance PRIVATE geo_options)
```

### `src/include/geo/distance.hpp`

```cpp
#pragma once

#include <string>

namespace geo {

struct Point {
    double lat_deg;
    double lon_deg;
};

// Great-circle distance between two points, in kilometres.
double haversine_km(Point a, Point b);

// Renders a distance for humans, e.g. "5570.2 km".
// Note: the return type is std::string, NOT anything from fmt. That is what
// makes fmt a PRIVATE dependency -- the header does not leak it.
std::string format_km(double km);

}  // namespace geo
```

### `src/distance.cpp`

```cpp
#include <geo/distance.hpp>

#include <fmt/format.h>  // the PRIVATE dependency, used only here

#include <cmath>

namespace geo {
namespace {

constexpr double kEarthRadiusKm = 6371.0088;  // IUGG mean radius
constexpr double kPi = 3.14159265358979323846;

constexpr double to_rad(double deg) { return deg * kPi / 180.0; }

}  // namespace

double haversine_km(Point a, Point b) {
    const double dlat = to_rad(b.lat_deg - a.lat_deg);
    const double dlon = to_rad(b.lon_deg - a.lon_deg);
    const double lat1 = to_rad(a.lat_deg);
    const double lat2 = to_rad(b.lat_deg);

    const double sin_dlat = std::sin(dlat / 2.0);
    const double sin_dlon = std::sin(dlon / 2.0);

    const double h = sin_dlat * sin_dlat
                   + std::cos(lat1) * std::cos(lat2) * sin_dlon * sin_dlon;

    return 2.0 * kEarthRadiusKm * std::asin(std::sqrt(h));
}

std::string format_km(double km) {
    return fmt::format("{:.1f} km", km);
}

}  // namespace geo
```

### `app/CMakeLists.txt`

```cmake
add_executable(geo_cli main.cpp)

# Linking geo::distance gives us, transitively and for free:
#   - the include dir       (PUBLIC target_include_directories)
#   - GEO_HAS_HAVERSINE=1   (PUBLIC target_compile_definitions)
#   - cxx_std_20            (PUBLIC target_compile_features)
# It does NOT give us fmt's include dir (PRIVATE), but it DOES still link
# libfmt.a, because a static archive does not contain its dependencies.
target_link_libraries(geo_cli PRIVATE geo::distance geo_options)
```

### `app/main.cpp`

```cpp
#include <geo/distance.hpp>  // works: the include dir propagated PUBLIC

#include <cstdio>

// #include <fmt/format.h>   // UNCOMMENT TO PROVE THE PRIVATE BOUNDARY:
//                           // "fatal error: fmt/format.h: No such file or
//                           // directory" -- fmt is PRIVATE to geo_distance,
//                           // so its include path never reached this target.

int main() {
#if defined(GEO_HAS_HAVERSINE)  // propagated PUBLIC compile definition
    const geo::Point nyc{40.7128, -74.0060};
    const geo::Point lnd{51.5074, -0.1278};
    std::puts(geo::format_km(geo::haversine_km(nyc, lnd)).c_str());
#else
    std::puts("haversine unavailable");
#endif
    return 0;
}
```

### Building it

```bash
# Normal build, with ccache and the compilation database
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
cmake --build build -j
ln -sf build/compile_commands.json .
./build/app/geo_cli
# => 5570.2 km

# What CI runs
cmake -S . -B build-ci -DCMAKE_BUILD_TYPE=Release -DGEO_WERROR=ON
cmake --build build-ci -j

# Sanitizer build, in its own tree
cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug -DGEO_SANITIZE=ON
cmake --build build-asan -j
./build-asan/app/geo_cli

# Inspect the graph you actually built
cmake --build build --target help
cmake -S . -B build --graphviz=deps.dot
```

### Step-by-step trace

1. **Configure begins.** `project()` runs compiler detection and populates `CMAKE_CXX_COMPILER_ID`.
2. **`FetchContent_MakeAvailable(fmt)`** clones the pinned tag into `build/_deps/fmt-src` and `add_subdirectory`s it. fmt's own `CMakeLists.txt` runs and defines the `fmt::fmt` target. Because `geo_options` does not exist yet — and because we never used `add_compile_options` — fmt is configured with fmt's flags, not ours.
3. **`geo_options` is defined.** Nothing is compiled. The `$<...>` strings are stored verbatim on the target; they are not evaluated yet.
4. **`add_subdirectory(src)`** defines `geo_distance` and records its usage requirements: `INTERFACE_INCLUDE_DIRECTORIES`, `INTERFACE_COMPILE_DEFINITIONS`, `INTERFACE_COMPILE_FEATURES` (the `PUBLIC` half), plus the private half on `COMPILE_*` properties.
5. **`add_subdirectory(app)`** defines `geo_cli` and records that it links `geo::distance` and `geo_options`.
6. **Generate.** CMake walks the link graph from `geo_cli`, unions the `INTERFACE_*` properties of everything reachable, and *now* evaluates the generator expressions with the compiler and configuration known. `$<CXX_COMPILER_ID:GNU,Clang,AppleClang>` collapses to `-Wall -Wextra -Wpedantic -Wshadow` on GCC and to nothing on MSVC.
7. **Compile `distance.cpp`** with: `-I src/include` (its own PUBLIC), `-isystem build/_deps/fmt-src/include` (private, `SYSTEM`), `-DGEO_HAS_HAVERSINE=1`, `-std=c++20`, and the warning flags.
8. **Compile `main.cpp`** with: `-I src/include`, `-DGEO_HAS_HAVERSINE=1`, `-std=c++20`, warning flags — **and no fmt include path at all**. That is the `PRIVATE` boundary, visible in `compile_commands.json`.
9. **Link `geo_cli`** against `libgeo_distance.a` **and** `libfmt.a`. fmt appears here despite being `PRIVATE`, because the archive needs its symbols resolved.

### The subtlest correctness point: `PRIVATE` stops compile requirements, not link requirements

Step 9 is the thing people get wrong, and the confusion is worth sitting with.

`target_link_libraries(geo_distance PRIVATE fmt::fmt)` means: *consumers of `geo_distance` do not need to know fmt exists at the source level.* They get no `-I`, no `-D`, no fmt types in any header.

But `libgeo_distance.a` is just an archive of `.o` files. It contains an unresolved reference to `fmt::v12::vformat`. Something must supply it, and the only "something" is the final link of `geo_cli`. So CMake propagates the dependency to the link line, wrapped in `$<LINK_ONLY:fmt::fmt>` — link requirements pass through, compile requirements do not.

Prove it to yourself two ways:

```bash
# 1. fmt is not on main.cpp's compile line:
grep -o '\-isystem[^ ]* [^ ]*fmt[^ ]*' build/compile_commands.json   # matches distance.cpp only

# 2. but fmt is on geo_cli's link line:
cmake --build build --target geo_cli -- -n 2>/dev/null | grep -o 'libfmt[^ ]*'
```

The consequence that bites in the real world: if `geo_distance` were a **shared** library, fmt's code would be baked into `libgeo_distance.so` at *its* link, and `geo_cli` would not need fmt at all. Switching a target from `STATIC` to `SHARED` therefore changes who links what, which is why "it built as static and broke as shared" is a common and initially baffling report. `BUILD_SHARED_LIBS=ON` flips this globally, so an innocent-looking cache variable changes your link topology.

---

## Pitfalls

### 1. `add_compile_options` / `include_directories` at directory scope

**Symptom:** A third-party dependency suddenly fails to build with your `-Werror` after you bumped its version. Or a target mysteriously has a `-D` you cannot find in its definition.

**What happens:** Directory-scoped commands apply to every target created afterward in this directory and all subdirectories — including code pulled in by `FetchContent`/`add_subdirectory`. They are invisible from the target's own definition and do not export to installed consumers.

**Fix:** Put every requirement on a target with `target_*` and an explicit `PUBLIC`/`PRIVATE`/`INTERFACE`. For flags you want across your own targets, use an `INTERFACE` "options" target and link it `PRIVATE`. Add `SYSTEM` to `FetchContent_Declare` so dependency headers can never trip your warnings.

---

### 2. Everything is `PUBLIC`

**Symptom:** Build times balloon. Changing a private implementation header rebuilds the whole tree. Consumers accidentally compile against your dependency's types and are now coupled to them forever.

**What happens:** `PUBLIC` is the path of least resistance — it always "works." But it welds your implementation details into your consumers' compile lines. Once a consumer starts including a header it only got by accident, removing the `PUBLIC` becomes a breaking change.

**Fix:** Default to `PRIVATE`. Promote to `PUBLIC` only when your public header genuinely names the thing. If the link fails after you demote, that is CMake telling you the header *does* name it — fix the header (forward declare, or PIMPL), not the keyword.

---

### 3. ODR violation from a flag mismatch

**Symptom:** Corruption, wrong field values, or a crash in code that is obviously correct. Reproduces in production, never in tests. Changing an unrelated line moves the symptom.

**What happens:** Two TUs saw different definitions of the same type or inline function because they were compiled with different `-D_GLIBCXX_USE_CXX11_ABI`, `-D_GLIBCXX_DEBUG`, `-DNDEBUG`, `-std=`, or standard library. Struct layouts diverge; mangled names still match; the linker is satisfied and picks one definition arbitrarily.

**Fix:** One toolchain, one standard, one stdlib, one set of ABI defines across the entire graph — build dependencies from source with your flags. Put ABI-relevant defines on one `INTERFACE` target everything links. Where a prebuilt blob forces a mismatch, isolate it behind a C ABI so no C++ type crosses the boundary. Add `-D_GLIBCXX_ASSERTIONS` **globally or not at all**.

---

### 4. `if(CMAKE_BUILD_TYPE STREQUAL "Debug")` in a multi-config generator

**Symptom:** Works with Ninja/Make, silently does nothing in Visual Studio or Ninja Multi-Config. Debug-only logging never appears; a Debug-only flag is missing.

**What happens:** Multi-config generators choose the configuration at *build* time. At configure time `CMAKE_BUILD_TYPE` is empty, so the `if()` is false and your branch never runs.

**Fix:** Use `$<CONFIG:Debug>` generator expressions, which are evaluated per-configuration at generate time. Reserve `if(CMAKE_BUILD_TYPE ...)` for single-config-only logic, and gate it on `if(NOT CMAKE_CONFIGURATION_TYPES)`.

---

### 5. Sanitizer flags applied unevenly

**Symptom:** ASan reports nonsense, or the link fails with `undefined reference to __asan_report_load8`, or the binary runs but catches nothing.

**What happens:** `-fsanitize=address` was put on compile options but not link options, or on one target and not another. ASan instrumentation and its runtime must be present consistently across every TU in the link.

**Fix:** Carry sanitizer flags on a single `INTERFACE` target with both `target_compile_options` and `target_link_options`, and link it into every target you own. Use a separate build tree (`build-asan`), never a hand-edited flag in your normal one. This is the same invariant as pitfall 3, wearing a different hat.

---

### 6. Unpinned dependencies

**Symptom:** CI was green yesterday and red today. Nobody pushed anything. A dependency's `main` moved.

**What happens:** `GIT_TAG main` (or `master`, or a floating branch) means `FetchContent` resolves to whatever HEAD is at configure time. Your build is not reproducible, and a bad upstream commit is now your outage.

**Fix:** Pin an exact tag, or better, an exact commit SHA — tags can be force-moved. Pair it with `GIT_SHALLOW TRUE`. In vcpkg, pin the registry baseline; in Conan, pin the recipe revision. Then upgrade deliberately, as a reviewed commit.

---

### 7. Header-only dependency with no propagation

**Symptom:** `fatal error: nlohmann/json.hpp: No such file or directory` in a consumer, even though the library "obviously has" the header.

**What happens:** Someone wrote `add_library(myjson INTERFACE)` and then `target_include_directories(myjson PRIVATE include)`. An `INTERFACE` library compiles nothing, so `PRIVATE` on it is meaningless — the include path is attached to a compilation that never happens and never reaches consumers. On modern CMake this is a hard error; on older CMake it silently does nothing.

**Fix:** Every requirement on an `INTERFACE` target must use the `INTERFACE` keyword. That is the whole point of the keyword: "I do not use this; my consumers do."

---

### 8. Trusting the linker to catch an ABI mismatch

**Symptom:** "It links, so the types must match."

**What happens:** The linker matches mangled names, and mangled names encode the *spelling* of a type, not its layout. Your own `struct Config` mangles to `3Config` regardless of what its `std::string` member's layout is. Nothing in the ELF format records struct offsets for verification.

**Fix:** Do not treat a successful link as evidence of anything beyond "a symbol with that name exists." Enforce the ABI contract at the build-configuration level, where it is actually checkable, and be suspicious of any binary dependency whose exact build flags you cannot recite.

---

## Terms used

**translation unit (TU)**
One `.cpp` file plus the full recursive text of every header it `#include`s, after preprocessing. The compiler's entire universe. Nothing outside it exists as far as the compiler is concerned.

**target**
A CMake node produced by `add_library`, `add_executable`, or `add_custom_target`. Carries properties, including usage requirements, and forms a graph via `target_link_libraries`.

**usage requirement**
Something a target imposes on its consumers: an include directory, a compile definition, a compile feature, a compile option, or a linked library. Stored on `INTERFACE_*` properties and unioned transitively at generate time.

**`PUBLIC` / `PRIVATE` / `INTERFACE`**
Scope keywords answering "who needs this?". `PUBLIC` = me and my consumers. `PRIVATE` = only me. `INTERFACE` = only my consumers (the only legal keyword on an `INTERFACE` library).

**`INTERFACE` library**
A target with no sources. Used for header-only libraries and for bundling flags, since it exists purely to carry usage requirements.

**generator expression**
A `$<...>` construct evaluated at generate time, when the compiler, configuration, and consuming target are known. The correct way to express per-config and per-compiler differences.

**configure vs generate**
Configure runs your `CMakeLists.txt` once, producing the target graph. Generate walks that graph and writes build files, resolving generator expressions. `if()` runs at configure; `$<>` at generate.

**ABI (Application Binary Interface)**
The machine-level contract between separately-compiled code: name mangling, calling convention, struct layout and padding, vtable layout, unwind tables, and the layout of every standard library type crossing the boundary. Not checked by the linker.

**name mangling**
Encoding a C++ function's namespace, class, and parameter types into a single linker symbol so overloads coexist. Encodes the *spelling* of types, not their layout — which is why ABI mismatches link cleanly.

**One Definition Rule (ODR)**
Exactly one definition of each entity across the program, and all definitions must be identical in tokens and meaning. Violation is undefined behavior, and no diagnostic is required.

**`_GLIBCXX_USE_CXX11_ABI`**
libstdc++ macro selecting between the pre-C++11 copy-on-write `std::string` and the conforming SSO `std::string`. Different layouts; mixing values across TUs is the canonical real-world ODR/ABI break.

**symbol visibility**
Whether a symbol is exported from a shared library. ELF exports everything by default; `-fvisibility=hidden` (`CXX_VISIBILITY_PRESET hidden`) flips it to opt-in, shrinking the dynamic symbol table and preventing accidental interposition.

**static library**
An archive (`.a`/`.lib`) of object files. The linker copies needed members into the consumer. Does not contain its own dependencies — the final link must supply them.

**shared library**
A `.so`/`.dll`/`.dylib` loaded by the dynamic loader at runtime. Shared across processes and replaceable without relinking consumers, which is exactly why ABI stability matters for it.

**toolchain file**
A CMake script passed via `--toolchain` before compiler detection, setting the compiler, sysroot, and `CMAKE_SYSTEM_NAME`. Setting `CMAKE_SYSTEM_NAME` is what marks the build as cross-compiling.

**`FetchContent`**
A CMake module that downloads a dependency at configure time and `add_subdirectory`s it, so it builds with your compiler and flags. No extra tooling; no version resolution.

**compilation database (`compile_commands.json`)**
A JSON list of the exact compile command for every TU, emitted by `CMAKE_EXPORT_COMPILE_COMMANDS`. What `clangd` and `clang-tidy` read to see your real flags.

**PIMPL (pointer to implementation)**
Hiding private members behind an opaque pointer so the header stops naming their types. Cuts rebuild fan-out and stabilizes ABI, at the cost of a heap allocation, an indirection, and lost inlining.

**`ccache`**
A compiler cache keyed on preprocessed input plus flags. Wired in with `CMAKE_CXX_COMPILER_LAUNCHER=ccache`. Makes rebuilds after branch switches near-free.

---

## Going deeper

### Common misconceptions worth killing

- **"CMake is a build system."** It is a build system *generator*. It emits Ninja/Make/MSBuild files. This is why some errors surface at configure time and some at generate time, and why `-G Ninja` changes behavior around multi-config.
- **"CMake will download my dependencies."** It will not, on its own. `find_package` only *looks*. Fetching is `FetchContent`, vcpkg, or Conan — all bolted on.
- **"`find_package(fmt)` finds fmt."** It runs a `FindFmt.cmake` module or, more often now, a `fmt-config.cmake` that the *installed package* shipped. If nothing is installed, it fails. The good modern practice is `FetchContent_Declare` + `FIND_PACKAGE_ARGS`, which tries the system first and downloads as fallback.
- **"It links, so it's compatible."** Covered above. The most expensive false belief in this lesson.
- **"Modules will fix my build times."** Only once your dependencies ship module interfaces. In a mixed build you keep re-parsing their headers and keep the cost.
- **"`-O0` vs `-O2` is an ABI break."** It is not. Flags that change declarations, macros, or types break ABI. Optimization level does not.

### Where this shows up in real systems

`FetchContent` is how a lot of modern OSS bootstraps: it is the documented "get started" path for fmt and for Google Test. vcpkg came out of Microsoft and is the default answer when MSVC is in the picture. Conan is the one you see in large industrial codebases with an internal package registry. LLVM, Chromium, and Unreal each ended up with substantial custom build tooling — Chromium built GN specifically because it outgrew what a generic generator could do, which is itself worth knowing: at sufficient scale, everyone writes their own.

### Variations worth building

1. **Make `geo_distance` a shared library.** Add `-DBUILD_SHARED_LIBS=ON`, then run `nm -D --defined-only build/src/libgeo_distance.so | wc -l`. Add `CXX_VISIBILITY_PRESET hidden`, rebuild, and count again. Watch the dynamic symbol table collapse.
2. **Reproduce the ABI break on purpose.** Build `libconfig.a` with `-D_GLIBCXX_USE_CXX11_ABI=0` and the app with `=1`, with a `struct` holding a `std::string` and an `int` crossing the boundary. Observe that it links. Print the `int`. Then run it under ASan and read what it says.
3. **Add `install()` + `export()`** so another project can `find_package(geo)`. This is where `$<BUILD_INTERFACE>` and `$<INSTALL_INTERFACE>` stop being decoration.
4. **Measure the header cost.** `g++ -E -std=c++20 -Isrc/include src/distance.cpp | wc -l`, then try `-ftime-report` and `-ftime-trace` (Clang; view the JSON in `chrome://tracing` or Perfetto) to see where the time actually goes.
5. **Add a preset.** `CMakePresets.json` replaces the wall of `-D` flags with `cmake --preset ci`. This is what you want CI and local dev sharing.

### Further reading

- **[Professional CMake: A Practical Guide](https://crascit.com/professional-cmake/)** (Craig Scott) — the only comprehensive, current, and correct book on CMake; the author is a CMake co-maintainer, and it is kept in sync with releases. Worth buying because the free material on CMake is mostly a decade out of date and teaches the directory-scoped style this lesson tells you to avoid.
- **[CMake's own `cmake-buildsystem(7)` manual](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)** — the authoritative description of targets and usage requirements, and the one document that makes `PUBLIC`/`PRIVATE`/`INTERFACE` click. Short. Read it end to end.
- **[libstdc++ Dual ABI documentation](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html)** — the primary source for the `_GLIBCXX_USE_CXX11_ABI` break, including the crucial detail that a class with a `std::string` member mangles identically under both ABIs. This is the page you send someone who says "it links, so it's fine."
- **[Kitware's `import std` in CMake 3.30 post](https://www.kitware.com/import-std-in-cmake-3-30/)** and the **[`CXX_MODULE_STD` reference](https://cmake.org/cmake/help/latest/prop_tgt/CXX_MODULE_STD.html)** — read together, these give you the honest status of the modules story straight from the people implementing it, including why the experimental gate still exists.
- **[MaskRay: C++ standard library ABI compatibility](https://maskray.me/blog/2023-06-25-c++-standard-library-abi-compatibility)** — a deep, precise treatment of what actually breaks between libstdc++ and libc++ and across versions, from an LLVM linker maintainer. Read it when you need to reason about a mixed-stdlib situation rather than just forbid one.
- **[vcpkg](https://learn.microsoft.com/en-us/vcpkg/) and [Conan](https://docs.conan.io/2/) documentation** — read the *manifest* chapter of each, then decide. Both docs are honest about the tradeoffs in the table above, and the difference is easier to feel from their own getting-started flows than from any comparison article.

### Bridge to L10

You can now build a C++ project, control what propagates through it, and state the ABI contract it depends on. What you cannot yet do is answer the question that decides whether any of it was worth doing: **is this thing actually fast, and how do you know?**

L10 is the closer. It takes a measurably slow program and finds the real hotspot from `perf` data rather than intuition — because the C++ cost model is the one place your Node and .NET instincts invert hardest. In those runtimes the bottleneck is nearly always I/O, a GC pause, or an N+1 query, and CPU work is free by comparison. Here the expensive things are cache misses, allocations, and contention, and none of them are visible in the source. Then it makes the harder argument: designing APIs so lifetime bugs are hard to *write*, and knowing when C++ is the wrong answer entirely.

The leap from L09 to L10 is from *"I can build it correctly"* to *"I can tell whether it should exist."*
